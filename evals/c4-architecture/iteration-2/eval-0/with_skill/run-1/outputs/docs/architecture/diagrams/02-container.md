# 02 — Container Diagram

**Level:** C4 Level 2 (Containers)
**Audience:** technical leads and every engineer on the platform.
**Goal:** show the deployable / runnable pieces of the platform, the
technology they're built in, and how they communicate. This is the diagram
new engineers should keep open during their first two weeks.

## Diagram

```mermaid
C4Container
  title Container Diagram — E-commerce Platform

  Person(customer, "Customer", "Places orders via the web storefront")

  System_Ext(auth0, "Auth0", "Identity provider")
  System_Ext(stripe, "Stripe", "Payment processor")

  Container(spa, "Storefront SPA", "JavaScript / TypeScript", "Customer-facing single-page app")
  Container(gateway, "API Gateway", "Shared edge gateway", "Routes / authenticates / rate-limits external traffic")

  System_Boundary(services, "E-commerce Platform — services") {
    Container(orders, "Orders Service", "Java, Spring Boot", "Owns order lifecycle; orchestrates payments and stock checks")
    ContainerDb(ordersDb, "Orders DB", "PostgreSQL", "Orders, order lines, status history")

    Container(payments, "Payments Service", "Node.js", "Wraps Stripe; tracks payment state per order")

    Container(inventory, "Inventory Service", "Go", "Stock levels and reservations")
    ContainerDb(inventoryDb, "Inventory DB", "MongoDB", "Catalogue + stock documents")
  }

  Boundary(kafka, "Kafka — event backbone") {
    ContainerQueue(ordersTopic, "orders.events", "Kafka topic", "order.created, order.confirmed, order.cancelled")
    ContainerQueue(paymentsTopic, "payments.events", "Kafka topic", "payment.authorised, payment.failed")
    ContainerQueue(inventoryTopic, "inventory.events", "Kafka topic", "stock.reserved, stock.rejected")
  }

  Rel(customer, spa, "Uses", "HTTPS")
  Rel(customer, auth0, "Signs in", "OIDC")
  Rel(spa, auth0, "Obtains JWT", "OIDC / PKCE")
  Rel(spa, gateway, "Calls platform APIs", "JSON / HTTPS")

  Rel(gateway, orders, "Routes order requests", "JSON / HTTPS")
  Rel(gateway, inventory, "Routes catalogue / stock reads", "JSON / HTTPS")
  Rel(gateway, auth0, "Validates JWTs", "JWKS")

  Rel(orders, ordersDb, "Reads / writes", "JDBC")
  Rel(inventory, inventoryDb, "Reads / writes", "Mongo wire")
  Rel(payments, stripe, "Charges cards", "REST / HTTPS")

  Rel(orders, ordersTopic, "Publishes", "Kafka")
  Rel(payments, ordersTopic, "Subscribes — reacts to order.created", "Kafka")
  Rel(inventory, ordersTopic, "Subscribes — reacts to order.created", "Kafka")

  Rel(payments, paymentsTopic, "Publishes", "Kafka")
  Rel(orders, paymentsTopic, "Subscribes", "Kafka")

  Rel(inventory, inventoryTopic, "Publishes", "Kafka")
  Rel(orders, inventoryTopic, "Subscribes", "Kafka")
```

## Narrative

### The deployable pieces

| Container | Tech | Owns |
|-----------|------|------|
| **Storefront SPA** | JS / TS in the browser | Catalogue browsing, cart, checkout UI. Talks to Auth0 directly for login, then to the gateway for everything else. |
| **API Gateway** | Shared edge gateway | Single ingress for the SPA. Validates JWTs against Auth0 (JWKS), rate-limits, and routes to the right service. |
| **Orders Service** | Java + Spring Boot | Order lifecycle: create / confirm / cancel. Source of truth for "what did the customer order". Orchestrates the async dance with Payments and Inventory. |
| **Orders DB** | PostgreSQL | Relational order data — orders, order lines, status history. |
| **Payments Service** | Node.js | Thin wrapper around Stripe. Tracks payment state per order. Has no own database in this iteration; durable state lives in Stripe + the `payments.events` topic. |
| **Inventory Service** | Go | Stock levels, reservations, catalogue reads. |
| **Inventory DB** | MongoDB | Catalogue documents and stock counters. |

### The event backbone

Kafka is **not** modelled as a single black box. Each topic the platform
relies on is its own `ContainerQueue`, because publishers and subscribers
are different sets and confusing them is the most common onboarding
mistake on this platform.

| Topic | Publisher | Subscribers | Example events |
|-------|-----------|-------------|----------------|
| `orders.events` | Orders | Payments, Inventory | `order.created`, `order.confirmed`, `order.cancelled` |
| `payments.events` | Payments | Orders | `payment.authorised`, `payment.failed` |
| `inventory.events` | Inventory | Orders | `stock.reserved`, `stock.rejected` |

### Synchronous vs asynchronous communication

- **Sync (HTTPS / JSON, via the gateway):** customer-driven reads and the
  initial "create order" command. The customer is waiting on a response,
  so the call must complete in tens of milliseconds.
- **Async (Kafka):** everything that happens *after* the order is created
  — payment authorisation and stock reservation. These can be retried,
  reordered, or replayed without the customer noticing, which is exactly
  why we don't make Orders block on them.

The runtime sequence is shown in
[04-dynamic-place-order.md](04-dynamic-place-order.md).

### Why Orders is the orchestrator

Of the three domain services, **Orders** is the only one that needs the
others' results to finish a transaction. It listens to both
`payments.events` and `inventory.events` and decides whether to confirm or
cancel the order. Payments and Inventory don't talk to each other — they
each react to `order.created` independently and report back via their own
topic. This keeps each service's failure mode contained.

The internal structure of the Orders service is in
[03-component-orders.md](03-component-orders.md).
