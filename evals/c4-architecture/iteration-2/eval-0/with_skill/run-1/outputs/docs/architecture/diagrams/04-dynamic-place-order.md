# 04 — Dynamic Diagram: Place Order Flow

**Audience:** every engineer on the platform — this is the flow most
likely to confuse during onboarding and the one most likely to be touched
by a feature change.
**Goal:** show the actual runtime sequence when a customer places an
order, including the asynchronous fan-out to Payments and Inventory and
the eventual confirmation.

We deliberately keep this at **container granularity** so the diagram
matches [02-container.md](02-container.md). Inside the Orders service the
saga (described in [03-component-orders.md](03-component-orders.md)) is
what owns step 9.

## Diagram

```mermaid
C4Dynamic
  title Dynamic Diagram — Customer places an order

  Person(customer, "Customer", "Logged in via Auth0")

  Container(spa, "Storefront SPA", "TypeScript", "Browser app")
  Container(gateway, "API Gateway", "Edge gateway", "Authn / routing")
  Container(orders, "Orders Service", "Spring Boot", "Order lifecycle + saga")
  ContainerDb(ordersDb, "Orders DB", "PostgreSQL", "Order state")
  Container(payments, "Payments Service", "Node.js", "Stripe wrapper")
  System_Ext(stripe, "Stripe", "Payment processor")
  Container(inventory, "Inventory Service", "Go", "Stock reservations")

  ContainerQueue(ordersTopic, "orders.events", "Kafka", "")
  ContainerQueue(paymentsTopic, "payments.events", "Kafka", "")
  ContainerQueue(inventoryTopic, "inventory.events", "Kafka", "")

  Rel(customer, spa, "1. Clicks 'Place order'")
  Rel(spa, gateway, "2. POST /orders (with JWT)", "JSON / HTTPS")
  Rel(gateway, orders, "3. Forwards request", "JSON / HTTPS")
  Rel(orders, ordersDb, "4. INSERT order (status = PENDING)", "JDBC")
  Rel(orders, ordersTopic, "5. Publish order.created", "Kafka")
  Rel(orders, spa, "6. 202 Accepted with order id", "JSON / HTTPS")

  Rel(ordersTopic, payments, "7a. Consume order.created", "Kafka")
  Rel(payments, stripe, "8a. Charge card", "REST / HTTPS")
  Rel(payments, paymentsTopic, "9a. Publish payment.authorised", "Kafka")

  Rel(ordersTopic, inventory, "7b. Consume order.created", "Kafka")
  Rel(inventory, inventoryTopic, "8b. Publish stock.reserved", "Kafka")

  Rel(paymentsTopic, orders, "10. Consume payment.authorised", "Kafka")
  Rel(inventoryTopic, orders, "11. Consume stock.reserved", "Kafka")
  Rel(orders, ordersDb, "12. UPDATE order (status = CONFIRMED)", "JDBC")
  Rel(orders, ordersTopic, "13. Publish order.confirmed", "Kafka")
```

## Narrative — happy path

1. **Customer clicks Place order** in the SPA. The SPA already holds an
   Auth0 JWT obtained at sign-in.
2. **SPA → Gateway:** `POST /orders` over HTTPS, JWT in the
   `Authorization` header.
3. **Gateway → Orders:** the gateway validates the JWT against Auth0's
   JWKS and forwards the request.
4. **Orders writes a `PENDING` order** to its Postgres DB. This is the
   only DB write at this point — payment and stock are not yet known.
5. **Orders publishes `order.created`** to the `orders.events` Kafka
   topic.
6. **Orders responds `202 Accepted`** to the SPA with the order id. The
   customer sees an "Order received — confirming…" page. The synchronous
   path ends here; everything below is async.

   *(Steps 7-9 happen concurrently in two branches — `a` is the payments
   branch, `b` is the inventory branch.)*

7. **Both Payments and Inventory consume `order.created`** independently.
   Neither knows about the other.
8. **Payments → Stripe:** charge the saved payment method.
8b. **Inventory** decrements the relevant stock document in MongoDB.
9. **Each service publishes its outcome** on its own topic
   (`payment.authorised`, `stock.reserved`).
10-11. **Orders consumes both events.** The saga (component-level,
    described in [03-component-orders.md](03-component-orders.md)) tracks
    that this order is waiting on both. Once both are in and both are
    successful, it triggers step 12.
12. **Orders updates the row** in Postgres to `CONFIRMED`.
13. **Orders publishes `order.confirmed`** so any downstream consumers
    (notifications, analytics, fulfilment) can react. The SPA, which has
    been polling or listening over a websocket, now shows
    "Order confirmed".

## Failure paths (not drawn — kept as text on purpose)

Drawing the unhappy paths on the same diagram would push it past the
"~20 elements" guideline and obscure the happy path. The rules are:

- **Payment fails (`payment.failed`):** Orders saga marks the order
  `CANCELLED_PAYMENT` and publishes `order.cancelled`. Inventory listens
  for `order.cancelled` and releases any reservation it had made.
- **Stock unavailable (`stock.rejected`):** Orders saga marks the order
  `CANCELLED_STOCK`, publishes `order.cancelled`, and Payments listens
  for `order.cancelled` to refund the charge if it had already been
  authorised.
- **One side never responds:** the saga has a timeout (default 30s);
  after that it cancels and emits `order.cancelled` with reason
  `TIMEOUT`. The other side is responsible for cleanup on receipt of
  `order.cancelled` — same pattern as the explicit-failure cases.

If/when these flows become non-trivial (multi-stage compensation,
external partners involved), each one earns its own dynamic diagram in
this directory.
