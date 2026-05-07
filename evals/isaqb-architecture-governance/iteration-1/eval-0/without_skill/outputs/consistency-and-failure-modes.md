# Consistency & Failure Modes

The team flagged consistency between **order placement** and **inventory
reservation** as the main risk in this split. This document addresses that head on.

## 1. The honest answer: we are giving up strict consistency on purpose

In the monolith, "place order" and "reserve inventory" can run in the same DB
transaction (or at least in the same process with tight coupling). After the
split, they cannot. We have explicitly chosen **eventual consistency** because
the alternative — a synchronous distributed transaction or a 2PC across
Orders / Fulfillment / warehouse — buys us strictness at the cost of the
availability goal that motivated the split (see ADR-0002).

What we get instead: **the order is durably accepted, and inventory reservation
will catch up, with the failure modes below made explicit and bounded.**

## 2. The two events we actually care about

| Event in the world | Who owns it | When is it durable? |
|---|---|---|
| Customer's order accepted | Orders | When the Orders DB transaction commits (which also writes the outbox row). |
| Inventory reserved at warehouse | Fulfillment | When Fulfillment receives a successful reservation response from the warehouse and writes its own DB row. |

These two are decoupled by design. Time between them: typically <1s, bounded by
Kafka lag + warehouse latency.

## 3. Mechanism: transactional outbox

Inside Orders, the order write and the event publication are joined via the
**outbox pattern**:

```
BEGIN
  INSERT INTO orders (...) VALUES (...);
  INSERT INTO outbox (event_id, payload, ...) VALUES (...);
COMMIT
```

A separate relay process polls (or CDC-tails) the `outbox` table and publishes
each row to Kafka, then marks it as published. Properties:

- If the DB commit succeeds, the event **will** be published — possibly more
  than once if the relay crashes between publish and mark-as-published.
- If the DB commit fails, the event is **not** published.
- We never have the inverse failure (event published but order not saved).

This eliminates the classic "dual write" problem. See ADR-0003.

## 4. Failure modes, enumerated

### 4.1 Orders DB writes, but relay is down

- Outbox row sits unsent until relay recovers.
- Customer sees order as accepted.
- Fulfillment is unaware until relay catches up.
- **Bound:** alert on outbox lag > 30s. Relay is HA (≥2 replicas, leader election).

### 4.2 Kafka is down

- Relay can't publish. Outbox grows.
- Orders is still accepting orders.
- Fulfillment falls behind.
- **Bound:** Kafka is treated as tier-1 infra by Platform. If it stays down past
  outbox-storage budget (~hours), order intake will eventually be throttled to
  protect the DB. This is an operational decision, not an architectural one.

### 4.3 Fulfillment consumer crashes mid-batch

- Offsets not committed. On restart, Kafka redelivers.
- Consumer dedupes by `event_id` and is idempotent end-to-end (same reservation
  request to warehouse with the same idempotency key).
- **Net effect:** at-least-once into Fulfillment, exactly-once effect on
  warehouse.

### 4.4 Warehouse rejects the reservation (out of stock)

- Fulfillment cannot complete the reservation.
- Two sub-cases:
  - **Recoverable** (e.g. transient warehouse 5xx): retry with backoff. Heartbeat
    keeps the consumer in the group. After N retries, route to DLQ and alert.
  - **Permanent** (e.g. SKU genuinely out of stock): emit a future
    `ReservationFailed` event (out of scope for v1; for v1 this case escalates
    to ops). Orders does **not** auto-cancel — the business may want to backorder.
- Customer-facing: the order shows as "placed" but with a status flag from
  Fulfillment of "awaiting stock." The UX team is aware.

### 4.5 Customer cancels after `OrderPlaced` but before reservation

- `OrderCancelled` is published, partitioned by the same `order_id`.
- Fulfillment processes events for that `order_id` strictly in order, so it
  sees `Placed` then `Cancelled`.
- If reservation already happened: Fulfillment releases it.
- If not: Fulfillment marks the projection cancelled and never reserves.

### 4.6 Duplicate event delivery

- Consumer dedupes by `event_id` (transactional inbox or idempotency key on
  warehouse calls).
- Result: no duplicate reservations.

### 4.7 Out-of-order delivery across orders

- Allowed and harmless: `OrderPlaced` for order A may overtake `OrderPlaced` for
  order B. Each order's processing is independent.

### 4.8 Out-of-order delivery within an order

- **Cannot happen** under our partitioning rules (single topic, partition key
  `order_id`, single producer per order). If it ever appeared to, that is a bug
  in producer/topic config, not a normal case to design around.

### 4.9 The split-brain case the team will worry about

> "What if Orders thinks the order is placed, but Fulfillment never reserves it?"

Two real sub-cases:

1. **Eventually reserves, after a delay.** This is the normal eventual-consistency
   case and is fine — we explicitly accept latency.
2. **Permanently never reserves** (event lost, consumer stuck on DLQ, etc.).
   This is the dangerous one. Mitigations:
   - Outbox + idempotent producer means events are not lost between Orders DB
     and Kafka.
   - DLQ has alerting; an event sitting in DLQ is an incident.
   - **Reconciliation job** (daily): compares orders in `state=placed` older
     than T minutes against Fulfillment's projection, and flags any missing.
     This is the safety net that catches anything the primary path missed.

## 5. What we explicitly do not do

- **Synchronous reservation in the order-placement request.** Tried in the
  monolith; warehouse outages took down checkout. Not doing it again.
- **Two-phase commit between Orders, Fulfillment, and the warehouse.** No.
- **Saga orchestration for v1.** The state machine is small enough (placed,
  cancelled) that a choreography-style flow is sufficient. If the workflow
  grows (returns, partial shipments, split orders), revisit with an ADR.

## 6. Customer-visible semantics

- "Order placed" means: payment authorized, order persisted, you'll see it in
  your order history within seconds. **It does not promise the warehouse has
  reserved stock yet.**
- The order detail page shows a separate "fulfillment status" field driven by
  Fulfillment, with values like `pending`, `reserved`, `preparing`, `shipped`.
- This wording change is owned by the product team and is a precondition for
  the cutover.
