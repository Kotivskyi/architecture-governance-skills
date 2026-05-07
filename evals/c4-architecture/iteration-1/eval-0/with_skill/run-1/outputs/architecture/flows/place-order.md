---
c4_level: dynamic
title: Place Order Flow
audience: Technical leads, new engineers
---

# Place Order Flow

The single most load-bearing flow on the platform. When a customer clicks **Place order** in the SPA, this is what happens. New engineers should be able to walk through this from memory before shipping their first change.

## Happy path

```mermaid
C4Dynamic
  title Place Order — Happy Path

  Person(customer, "Customer", "Submits an order")

  Container(spa, "Web SPA", "JavaScript", "Storefront")
  Container(gateway, "API Gateway", "Shared", "Ingress + JWT validation")
  Container(orders, "Orders Service", "Spring Boot", "Order lifecycle")
  ContainerDb(ordersDb, "Orders DB", "PostgreSQL", "Orders")
  Container(payments, "Payments Service", "Node.js", "Stripe integration")
  Container(inventory, "Inventory Service", "Go", "Stock + reservations")
  ContainerDb(inventoryDb, "Inventory DB", "MongoDB", "Stock")
  System_Ext(stripe, "Stripe", "Payments")

  ContainerQueue(topicOrderCreated, "order.created", "Kafka", "Order accepted")
  ContainerQueue(topicPaymentCompleted, "payment.completed", "Kafka", "Charge succeeded")
  ContainerQueue(topicInventoryReserved, "inventory.reserved", "Kafka", "Stock held")

  Rel(customer, spa, "1. Clicks Place Order")
  Rel(spa, gateway, "2. POST /orders with cart + Bearer JWT", "JSON / HTTPS")
  Rel(gateway, orders, "3. Forwards request after JWT validation", "JSON / HTTPS")
  Rel(orders, ordersDb, "4. Persists order as PENDING", "JDBC")
  Rel(orders, topicOrderCreated, "5. Publishes order.created")
  Rel(orders, spa, "6. Returns 202 Accepted with order id")

  Rel(payments, topicOrderCreated, "7a. Consumes order.created")
  Rel(payments, stripe, "8a. Creates payment intent / charges card", "HTTPS")
  Rel(payments, topicPaymentCompleted, "9a. Publishes payment.completed")

  Rel(inventory, topicOrderCreated, "7b. Consumes order.created")
  Rel(inventory, inventoryDb, "8b. Reserves stock for SKUs", "Mongo")
  Rel(inventory, topicInventoryReserved, "9b. Publishes inventory.reserved")

  Rel(orders, topicPaymentCompleted, "10. Consumes payment.completed")
  Rel(orders, topicInventoryReserved, "11. Consumes inventory.reserved")
  Rel(orders, ordersDb, "12. Transitions order to PAID", "JDBC")
```

### Walkthrough

1. The customer clicks **Place order** in the SPA.
2. The SPA sends `POST /orders` to the API gateway with a Bearer JWT issued by Auth0 and the cart contents.
3. The gateway validates the JWT (against Auth0's JWKS) and forwards the request to the Orders Service.
4. Orders Service writes a row to the Orders DB with status `PENDING`. This is the durable record of intent — even if every downstream step fails, we know the customer asked.
5. Orders Service publishes `order.created` to Kafka. **This is the commit point** of the synchronous part of the flow.
6. Orders Service returns `202 Accepted` to the SPA with the order id. The SPA shows a "processing" state.
7. **In parallel**, two services consume `order.created`:
    - **7a.** Payments Service picks up the event.
    - **7b.** Inventory Service picks up the event.
8. **In parallel**:
    - **8a.** Payments Service creates a Stripe payment intent and charges the card.
    - **8b.** Inventory Service reserves the SKUs in MongoDB.
9. **In parallel**:
    - **9a.** Payments Service publishes `payment.completed`.
    - **9b.** Inventory Service publishes `inventory.reserved`.
10. Orders Service consumes `payment.completed`.
11. Orders Service consumes `inventory.reserved`.
12. Once both have arrived for the same order id, Orders Service transitions the order to `PAID` in the Orders DB. The SPA, polling or via push, then sees the final status.

### Why async between services

Steps 7 onward are deliberately not synchronous HTTP calls from Orders to Payments and Inventory. Async via Kafka means:

- Orders Service can return `202` to the customer before payment or stock is confirmed — better latency and a clear "intent recorded" semantics.
- Payments and Inventory can fail, retry, and recover independently without dragging the customer-facing request down.
- Each service can be deployed and scaled independently.

## Failure branches

The happy path ignores two important failure cases. Both are handled by Orders Service consuming the negative-outcome topics:

- **Payment fails.** Payments Service publishes `payment.failed` instead of `payment.completed`. Orders Service transitions the order to `PAYMENT_REJECTED` and emits a compensating event so Inventory releases any stock it had reserved (compensation event design — see open questions).
- **Inventory insufficient.** Inventory Service publishes `inventory.rejected` instead of `inventory.reserved`. Orders Service transitions the order to `OUT_OF_STOCK` and asks Payments to refund / void the charge if one happened.

## Things to watch out for

- **The order is only `PAID` when both `payment.completed` AND `inventory.reserved` have been observed for the same order id.** Treating either alone as success is a bug.
- **`order.created` is the source of truth for "an order exists and downstream work should happen."** Do not bypass it by calling Payments or Inventory directly from a new service — subscribe to the topic instead.
- **Idempotency.** Consumers (Payments, Inventory, Orders) must tolerate redelivery of any event. Kafka guarantees at-least-once, not exactly-once.
- **Ordering.** Per-order ordering is preserved if the producer keys events by order id. If you add a new topic, key it by order id unless you have a specific reason not to.

## See also

- [../containers.md](../containers.md) — the static structure these messages flow through.
