# Architecture Overview — Orders / Fulfillment Split

## 1. Context

Today, a single **Order Service** monolith handles:

1. Receiving orders from the storefront / API clients.
2. Validating payment and customer data.
3. Persisting the order.
4. Talking to the warehouse system to reserve inventory and trigger shipment.
5. Reporting fulfillment status back to customers.

Concerns driving the split:

- The fulfillment-side code (warehouse integration, retries, status polling) has
  very different operational characteristics from order intake (low latency, high
  throughput, customer-facing).
- A warehouse outage currently degrades order intake. That is not acceptable.
- Two teams want to work on the two halves independently.

## 2. Target architecture (high level)

```
                +-----------+        +-------------------+
   client  --> |  Orders   | --(1)->|  orders DB        |
                |  service  |        +-------------------+
                +-----+-----+
                      |
                      | (2) outbox -> Kafka producer
                      v
              +-----------------------+
              | Kafka topic           |
              |  orders.events.v1     |
              +-----------+-----------+
                          |
                          v (3) consumer group: fulfillment
                +---------------+         +-------------------+
                | Fulfillment   | <----> |  warehouse system |
                | service       |  (4)    +-------------------+
                +-------+-------+
                        |
                        v
                +-------------------+
                |  fulfillment DB   |
                +-------------------+
```

1. Orders writes the order to its own DB **and** a transactional outbox row in the
   same local transaction.
2. A relay process publishes outbox rows to Kafka. Exactly-once-into-Kafka via
   idempotent producer; at-least-once delivery to consumers.
3. Fulfillment consumes events, deduplicates by `event_id`, and persists its own
   projection of the order plus a reservation record.
4. Fulfillment is the **only** service that talks to the warehouse system.

See [`event-contract.md`](./event-contract.md) for the topic and event schemas, and
[`consistency-and-failure-modes.md`](./consistency-and-failure-modes.md) for why
this shape addresses the consistency concern.

## 3. Service responsibilities

### 3.1 Orders (write side)

- Owns: `Order` aggregate, customer-facing order APIs, payment authorization handoff.
- Source of truth for: whether an order has been *accepted* (placed).
- **Not** responsible for: inventory state, shipment state, warehouse health.
- Publishes: `OrderPlaced`, `OrderCancelled` events.
- Database: PostgreSQL (existing), reused. Schema migrated to drop fulfillment
  tables (see migration plan).

### 3.2 Fulfillment (read side + warehouse integration)

- Owns: inventory reservations, shipment lifecycle, warehouse-system integration.
- Source of truth for: whether an order is *being fulfilled* / *shipped*.
- Maintains its own projection of orders (id, line items, ship-to). It does **not**
  call back into Orders synchronously.
- Consumes: `orders.events.v1`.
- Publishes (later, out of scope for v1): `ShipmentDispatched`, `OrderFulfilled`.
- Database: PostgreSQL (new), separate cluster.

### 3.3 What both services share

- A common event schema repository (see ADR-0004).
- The same Kafka cluster.
- Nothing else. No shared database, no shared library beyond the event-schema
  package, no synchronous calls between them.

## 4. Key runtime flows

### 4.1 Happy path: place an order

1. Client `POST /orders` to Orders.
2. Orders validates, charges/authorizes payment, writes `Order` + outbox row in
   one DB transaction. Returns `201 Created` with `order_id`.
3. Outbox relay publishes `OrderPlaced` to Kafka.
4. Fulfillment consumes, writes its own order projection, calls warehouse to
   reserve inventory.
5. Customer sees order as "placed" immediately. Fulfillment status ("preparing",
   "shipped") arrives asynchronously and is queryable via Fulfillment's API.

### 4.2 Cancellation

1. Client `POST /orders/{id}/cancel` to Orders.
2. If order is still in `placed` state, Orders marks it `cancelled`, writes
   outbox row.
3. `OrderCancelled` event fires.
4. Fulfillment consumes; if reservation exists, releases it via warehouse API.
   If shipment already dispatched, emits a compensating `CancellationFailed` event
   (post-v1) and Orders moves the order back to `awaiting_return`.

### 4.3 Failure: warehouse is down

- Orders is **unaffected**. New orders are still accepted.
- Fulfillment buffers via Kafka consumer lag. When warehouse recovers, it drains
  the lag. SLO and alerting on lag are part of operations, not architecture.

## 5. Quality goals (in priority order)

1. **Availability of order placement.** Orders must accept new orders even when
   Fulfillment or the warehouse is down. This is the main reason for the split.
2. **No lost orders.** Every accepted order eventually reaches Fulfillment. Outbox
   + Kafka durability provide this.
3. **Bounded staleness.** Fulfillment's view of an order is at most a few seconds
   behind Orders under normal load. Not strict; eventual is fine.
4. **Independent deployability.** Either team can deploy without coordinating, as
   long as event-schema rules (ADR-0004) are followed.

## 6. Constraints and assumptions

- We already run Kafka in production for other workloads. No new infra category.
- Both services run on the existing Kubernetes platform.
- "Async event-driven" is a deliberate choice over saga/orchestrator or
  synchronous HTTP. See ADR-0002.
- Warehouse system exposes a synchronous HTTP API with no events. We cannot
  change this.

## 7. Open questions / deferred

- Do we need a read-side query API on Orders that joins fulfillment status?
  *Decision deferred*: for v1, clients query Fulfillment directly for shipment
  status. If the UX team needs a unified view, we add a thin BFF later, not a
  cross-service join.
- Schema registry choice (Confluent vs. Apicurio): Platform team to decide,
  doesn't affect the architecture.
