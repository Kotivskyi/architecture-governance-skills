# Building-Block View

## Level 1 Overview

| Building block | Responsibility | Public interface | Owner |
|----------------|----------------|------------------|-------|
| Orders service | Accept new orders, validate, persist, emit `OrderPlaced` events. Serve order-status reads. Owns the orders database. | `POST /orders`, `GET /orders/{id}`; produces to Kafka topic `orders.events.v1`. | Order Service team |
| Fulfillment service | Consume order events, call WMS to reserve inventory, emit `OrderReserved` / `OrderRejected` outcome events, retry on transient WMS failures, route hard failures to DLQ. Owns the fulfillment database. | Consumes from `orders.events.v1`; produces to `fulfillment.events.v1`; outbound REST calls to WMS. | Order Service team |
| Kafka topic `orders.events.v1` | Durable, ordered (per `orderId` key) channel between Orders and Fulfillment. | Kafka topic, partitioned by `orderId`. | Order Service team owns the contract; Platform team owns the cluster. |
| Kafka topic `fulfillment.events.v1` | Outcome stream consumed by Orders (to update order status) and by downstream subscribers (CS tooling, analytics). | Kafka topic, partitioned by `orderId`. | Order Service team owns the contract. |
| Orders database (Postgres) | System of record for accepted orders and the **outbox** table that backs reliable event publishing. Private to Orders. | Internal only — not accessed by Fulfillment. | Order Service team |
| Fulfillment database (Postgres) | System of record for fulfillment state machine per order, idempotency keys for WMS calls, retry / DLQ bookkeeping. Private to Fulfillment. | Internal only — not accessed by Orders. | Order Service team |

## Level 2 Details

| Parent | Child block | Responsibility | Key dependencies |
|--------|-------------|----------------|------------------|
| Orders | API layer | HTTP handlers for `POST /orders`, `GET /orders/{id}`; request validation; idempotency on client request id. | Domain layer |
| Orders | Domain / order-aggregate | Business rules for order acceptance (price totals, basic stock-hint validation, currency, etc.). Decides accept / reject. | Orders database |
| Orders | Outbox writer | In the same DB transaction that persists the order, writes an event row to the `outbox` table. No direct Kafka call from the request path. | Orders database |
| Orders | Outbox publisher | Background worker that polls the outbox table and publishes to Kafka with retry; marks rows as published. Implements ADR-0003. | Orders database, Kafka |
| Orders | Status read model | Materialised view of latest order + fulfillment status, fed by consuming `fulfillment.events.v1`. | Kafka, Orders database |
| Fulfillment | Event consumer | Kafka consumer for `orders.events.v1`. Manual commit after state transition. | Kafka, Fulfillment database |
| Fulfillment | Reservation orchestrator | Per-order state machine (`Pending → Reserving → Reserved` / `Rejected` / `Failed`). Drives WMS calls and retries. | Fulfillment database, WMS adapter |
| Fulfillment | WMS adapter | Sync REST client to the warehouse system; circuit breaker; bounded retry; surfaces classification (transient vs permanent failure). | WMS REST API |
| Fulfillment | Outcome publisher | Emits `OrderReserved` / `OrderRejected` to `fulfillment.events.v1` via the same outbox pattern as Orders. | Fulfillment database, Kafka |
| Fulfillment | DLQ handler | Routes events that exceed retry budget to a dead-letter topic with full context for operator action. | Kafka |

## Coupling and Cohesion Notes

- **Database boundary is hard.** Each service owns its database; cross-service joins are forbidden. This is the rule that the modular-monolith alternative could not enforce, and it is the single most load-bearing structural rule in this design.
- **Coupling is one-way through the event contract.** Orders does not know Fulfillment exists; it only writes to its outbox. Fulfillment knows the event schema, not the Orders code. The event schema is the contract — see ADR-0002 for versioning policy.
- **The outbox pattern intentionally couples event publishing to the local DB transaction** (high cohesion: "an order is accepted *and* its event is recorded" is a single atomic concept). It deliberately avoids the dual-write coupling between DB and Kafka — see ADR-0003 and AR-004.
- **Idempotency is owned by the consumer.** Fulfillment must tolerate duplicate `OrderPlaced` events (Kafka is at-least-once). Idempotency keys live in the Fulfillment database, not in Orders.
- **No shared library between the two services for event types.** Each service owns its serialization code, generated from the topic schema. This prevents "deploy one, break the other" coupling at build time. (If schema-registry adoption happens — TD-001 — this can be revisited.)

## Architecture Decisions

| Decision | Affected block | ADR reference |
|----------|----------------|---------------|
| Two services with private databases (vs one monolith / modular monolith with shared DB) | Orders, Fulfillment, both databases | ADR-0001 |
| Async Kafka events as the inter-service channel (vs sync REST) | Kafka topic `orders.events.v1`, Fulfillment event consumer | ADR-0002 |
| Outbox pattern for reliable event publishing (vs dual-write to DB and Kafka, vs CDC) | Orders outbox writer + publisher, Fulfillment outcome publisher | ADR-0003 |
