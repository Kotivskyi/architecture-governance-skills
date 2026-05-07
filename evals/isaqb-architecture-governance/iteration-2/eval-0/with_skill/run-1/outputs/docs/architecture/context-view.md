# Context View

## Diagram

```mermaid
C4Context
  title System Context — Orders + Fulfillment (post-split)

  Person(customer, "Customer", "Places orders via the storefront")
  System_Ext(storefront, "Storefront / Checkout API", "Existing customer-facing app; calls Orders to place an order")
  System_Ext(warehouse, "Warehouse System", "Vendor system; synchronous HTTP API for inventory reservation and shipment")
  System_Ext(payments, "Payment Gateway", "Authorises payment before order acceptance (existing integration, unchanged)")
  System_Ext(notifications, "Notification Service", "Sends order-status email/SMS to customer (existing, consumes order events post-split)")

  System_Boundary(order_domain, "Order Domain") {
    System(orders, "Orders Service", "Write side: validates, persists, and publishes accepted orders")
    System(fulfillment, "Fulfillment Service", "Read side: consumes order events, reserves inventory in warehouse, tracks shipment")
  }

  Rel(customer, storefront, "Places order", "HTTPS")
  Rel(storefront, orders, "POST /orders", "HTTPS / JSON")
  Rel(orders, payments, "Authorise payment", "HTTPS / JSON")
  Rel(orders, fulfillment, "Publishes OrderAccepted events", "Kafka topic: orders.accepted.v1")
  Rel(fulfillment, warehouse, "Reserve inventory, request shipment", "HTTPS / JSON")
  Rel(fulfillment, notifications, "Publishes OrderFulfillmentStatus events", "Kafka topic: fulfillment.status.v1")
```

## System Context

- System / feature: The Order Domain inside the storefront platform, after splitting the monolithic Order Service into Orders (write) and Fulfillment (read).
- Scope boundary: Everything from "Storefront calls POST /orders" through "Warehouse reservation acknowledged + customer notified". Excludes the storefront UI, the payment gateway internals, the warehouse system internals, and the notification rendering pipeline.
- External actors: Customer (indirectly, via storefront).
- External systems:
  - Storefront / Checkout API (upstream caller, owned by Storefront team)
  - Payment Gateway (synchronous dependency of Orders)
  - Warehouse System (synchronous dependency of Fulfillment)
  - Notification Service (downstream consumer of fulfillment events)

## External Interfaces

| Interface | Direction | Data / protocol | Owner | Stability |
|-----------|-----------|-----------------|-------|-----------|
| `POST /orders` (Storefront → Orders) | Inbound to Orders | HTTPS / JSON; idempotency-key header | Orders team | Stable; existing contract preserved from monolith |
| Payment authorise call (Orders → Payment Gateway) | Outbound from Orders | HTTPS / JSON | Payments team (external) | Stable; unchanged from monolith |
| `orders.accepted.v1` Kafka topic (Orders → Fulfillment) | Outbound from Orders, inbound to Fulfillment | Kafka; Avro schema, registry-managed; partition key = `order_id` | Orders team (producer); contract co-owned | New; v1 freezes after first production publish, breaking changes require `v2` topic |
| Warehouse reservation API (Fulfillment → Warehouse) | Outbound from Fulfillment | HTTPS / JSON, no idempotency keys | Warehouse vendor (external) | Stable contract but no idempotency — Fulfillment must dedupe (see ADR-0003) |
| `fulfillment.status.v1` Kafka topic (Fulfillment → Notifications + others) | Outbound from Fulfillment | Kafka; Avro; partition key = `order_id` | Fulfillment team (producer) | New; v1 contract |

## Context Decisions

| Decision | Rationale | ADR reference |
|----------|-----------|---------------|
| Split Order Service into Orders + Fulfillment | Independent deploys, isolated load, clear ownership | ADR-0001 |
| Async Kafka between Orders and Fulfillment (not synchronous HTTP) | Order placement must not depend on warehouse availability | ADR-0002 |
| Eventual consistency with a reservation saga | Warehouse API is sync-only and the source of truth for stock; cannot transactionally enrol it | ADR-0003 |
| Transactional outbox in Orders for event publication | No order may be accepted without its event being durably queued | ADR-0004 |

## Open Questions

- Does the Storefront need a synchronous "reservation confirmed" signal, or is the existing "order accepted" response sufficient with async status updates? Current assumption: existing response is sufficient; revisit if customer-support tickets indicate confusion.
- Will the Notification Service migrate to consume `fulfillment.status.v1` directly, or do we need a temporary adapter? Out of scope for this change set; tracked in Notifications team backlog.
- Long-term: should `orders.accepted.v1` be exposed to analytics/reporting consumers, and if so under what governance? Defer until a concrete consumer exists.
