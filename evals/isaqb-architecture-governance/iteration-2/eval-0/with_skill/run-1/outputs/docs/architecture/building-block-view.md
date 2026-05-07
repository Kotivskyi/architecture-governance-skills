# Building-Block View

## Diagram

```mermaid
C4Container
  title Building Blocks — Orders + Fulfillment

  Person(customer, "Customer")
  System_Ext(storefront, "Storefront API")
  System_Ext(warehouse, "Warehouse System", "External vendor HTTP API")
  System_Ext(payments, "Payment Gateway")
  System_Ext(notifications, "Notification Service")

  Container_Boundary(orders_b, "Orders Service") {
    Container(orders_api, "Orders API", "HTTP service", "Validates order, calls payments, writes Order + Outbox in one transaction")
    ContainerDb(orders_db, "Orders DB", "PostgreSQL", "Orders, line items, outbox table")
    Container(orders_relay, "Outbox Relay", "Worker", "Reads outbox, publishes to Kafka, marks rows published")
  }

  Container_Boundary(ful_b, "Fulfillment Service") {
    Container(ful_consumer, "Fulfillment Consumer", "Kafka consumer", "Consumes orders.accepted.v1, drives reservation saga")
    Container(ful_api, "Fulfillment API", "HTTP service", "Read-only status queries + admin/replay endpoints")
    ContainerDb(ful_db, "Fulfillment DB", "PostgreSQL", "Saga state, idempotency / dedupe table, fulfillment status")
  }

  ContainerQueue(topic_accepted, "orders.accepted.v1", "Kafka topic", "Order accepted events; partition key = order_id")
  ContainerQueue(topic_status, "fulfillment.status.v1", "Kafka topic", "Reservation/shipment status events; partition key = order_id")

  Rel(customer, storefront, "Places order", "HTTPS")
  Rel(storefront, orders_api, "POST /orders", "HTTPS")
  Rel(orders_api, payments, "Authorise", "HTTPS")
  Rel(orders_api, orders_db, "Write Order + Outbox row (single tx)", "SQL")
  Rel(orders_relay, orders_db, "Read unpublished outbox rows", "SQL")
  Rel(orders_relay, topic_accepted, "Publish OrderAccepted", "Kafka")
  Rel(ful_consumer, topic_accepted, "Subscribe", "Kafka")
  Rel(ful_consumer, ful_db, "Persist saga + dedupe", "SQL")
  Rel(ful_consumer, warehouse, "Reserve inventory", "HTTPS")
  Rel(ful_consumer, topic_status, "Publish status", "Kafka")
  Rel(notifications, topic_status, "Subscribe", "Kafka")
  Rel(ful_api, ful_db, "Read", "SQL")
  Rel(storefront, ful_api, "GET /orders/{id}/fulfillment", "HTTPS")
```

## Level 1 Overview

| Building block | Responsibility | Public interface | Owner |
|----------------|----------------|------------------|-------|
| Orders Service | Accept and durably persist new orders; authorise payment; publish `OrderAccepted` events | `POST /orders`, `GET /orders/{id}` | Orders team |
| Fulfillment Service | Consume `OrderAccepted`; reserve inventory in warehouse; publish status; serve fulfillment-status reads | Kafka subscription on `orders.accepted.v1`; `GET /orders/{id}/fulfillment`; admin replay endpoints | Fulfillment team |
| `orders.accepted.v1` Kafka topic | Durable, ordered-per-order channel between write and read sides | Avro schema in registry; partition key = `order_id` | Orders team (producer-owned contract) |
| `fulfillment.status.v1` Kafka topic | Status fan-out to downstream consumers (notifications, future analytics) | Avro schema; partition key = `order_id` | Fulfillment team |
| Orders DB (Postgres) | Source of truth for placed orders + outbox | SQL (internal to Orders Service only) | Orders team |
| Fulfillment DB (Postgres) | Saga state + idempotency/dedupe + materialised fulfillment status | SQL (internal to Fulfillment Service only) | Fulfillment team |

## Level 2 Details

| Parent | Child block | Responsibility | Key dependencies |
|--------|-------------|----------------|------------------|
| Orders Service | Orders API | HTTP entry point; validation; payment call; transactional write of Order + outbox row | Orders DB, Payment Gateway |
| Orders Service | Outbox Relay | Background worker; polls outbox; publishes to Kafka; marks rows published; retries with backoff | Orders DB, Kafka |
| Orders Service | Orders DB | `orders`, `order_items`, `outbox` tables; outbox row written in same tx as order | — |
| Fulfillment Service | Fulfillment Consumer | Kafka consumer; idempotent handler; drives reservation saga; publishes status | Kafka, Fulfillment DB, Warehouse |
| Fulfillment Service | Fulfillment API | Read-only status queries + admin endpoints (replay a single order, requeue dead-letters) | Fulfillment DB |
| Fulfillment Service | Fulfillment DB | `fulfillment_saga`, `processed_events` (dedupe), `reservation_attempts`, `dead_letters` | — |

## Coupling and Cohesion Notes

- Orders and Fulfillment **share no database tables**. The only inter-service coupling is the `orders.accepted.v1` topic schema — that schema is the contract.
- The Outbox Relay is logically part of Orders but is a **separate process** so that publish failures cannot block the API request path. It can be scaled and restarted independently.
- The dedupe table in Fulfillment is the only protection against duplicate warehouse reservations because the warehouse API has no idempotency keys (see ADR-0003). Treating it as load-bearing: it lives on the same DB as saga state so its writes share the saga transaction.
- Topic-per-event-kind (not topic-per-service): keeps consumer subscriptions targeted and avoids the "firehose topic" anti-pattern that couples unrelated consumers.
- `order_id` as partition key on both topics preserves per-order ordering, which the saga relies on.

## Architecture Decisions

| Decision | Affected block | ADR reference |
|----------|----------------|---------------|
| Split into Orders + Fulfillment | All | ADR-0001 |
| Async Kafka between the two | Orders → Topic → Fulfillment | ADR-0002 |
| Eventual consistency via reservation saga | Fulfillment Consumer, Fulfillment DB | ADR-0003 |
| Transactional outbox in Orders | Orders API, Orders DB, Outbox Relay | ADR-0004 |
