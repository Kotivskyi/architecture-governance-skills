# ADR-0003 — Eventual consistency with the transactional outbox pattern

- **Status:** Accepted
- **Date:** 2026-05-06

## Context

ADR-0002 commits us to async events between Orders and Fulfillment. That
introduces the dual-write problem: Orders must both write the order to its DB
and publish an event to Kafka, and these two writes are not naturally atomic.

The team's main concern in this whole project is consistency between order
placement and inventory reservation. If we don't address the dual-write
problem, "place order" can succeed in the DB but never reach Fulfillment, or
vice versa.

## Decision

1. Use the **transactional outbox pattern** in Orders. The order row and an
   `outbox` row are written in the same DB transaction. A relay process
   (separate deployable, HA) reads outbox rows and publishes them to Kafka,
   then marks them published.
2. Configure the Kafka producer with `enable.idempotence=true` and
   `acks=all`.
3. Require Fulfillment to **dedupe by `event_id`** (transactional inbox or
   equivalent) and to use **idempotency keys on warehouse calls** so that
   redelivery is a no-op end-to-end.
4. Run a **daily reconciliation job** that compares orders in `state=placed`
   older than T minutes against Fulfillment's projection. Mismatches page.
5. Accept **eventual consistency** as the contract. Document the customer-visible
   semantics change ("placed" does not imply "reserved") with Product.

## Reasoning

- The outbox eliminates the case "DB committed but event never sent" without
  needing 2PC or distributed transactions.
- Idempotent producer + at-least-once delivery + consumer-side dedup =
  effectively-once processing without distributed-transaction overhead.
- The reconciliation job is the explicit safety net. It is cheap and catches
  the long-tail failures the primary path can't (e.g. permanent DLQ entries
  forgotten by humans).
- We considered Change Data Capture (Debezium) instead of an outbox table.
  CDC is also acceptable; we chose an explicit outbox table because (a) it is
  easier to reason about, (b) the team has done it before, (c) it doesn't
  require new infra. If operating the relay becomes painful, CDC is a clean
  follow-up swap behind the same contract.

## Alternatives considered

- **Two-phase commit across DB and Kafka.** Operationally awful, not supported
  by Kafka in any practical way. **Rejected.**
- **Saga with compensation.** Overkill for the current state machine; layered
  on top of choreography it would just be ceremony. **Deferred.**
- **Best-effort dual-write with retries.** Doesn't solve the lost-event case.
  **Rejected.**
- **Synchronous reservation in the placement request.** Sacrifices the
  availability goal. **Rejected** (see ADR-0002).

## Consequences

**Positive**

- No lost orders between Orders DB and the topic.
- Clear story for the team's main worry.
- Reconciliation gives ops a way to *prove* consistency, not just hope for it.

**Negative**

- Outbox is more code to maintain in Orders.
- Relay is a new component to operate.
- Eventual consistency is a real semantic change customers can observe (rare,
  bounded staleness) and Product/UX must adapt to it.

**Neutral**

- We commit to consumer-side idempotency as a hard rule for any consumer of
  this topic, not just Fulfillment.
