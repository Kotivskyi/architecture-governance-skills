---
c4_level: 2
title: Container Diagram — E-commerce Platform
audience: Technical leads, new engineers
---

# Container Diagram — E-commerce Platform

The container view zooms inside the platform. Each container is independently deployable. This is the diagram you should be able to draw on a whiteboard from memory by the end of your first week.

## Diagram

```mermaid
C4Container
  title Container Diagram — E-commerce Platform

  Person(customer, "Customer", "Places orders")

  System_Ext(auth0, "Auth0", "Identity provider")
  System_Ext(stripe, "Stripe", "Payment processor")

  Container(spa, "Web SPA", "JavaScript / SPA", "Customer-facing storefront")
  Container(gateway, "API Gateway", "Shared gateway", "Single ingress; authn, routing, rate limiting")

  System_Boundary(services, "Backend Services") {
    Container(orders, "Orders Service", "Java, Spring Boot", "Owns order lifecycle")
    ContainerDb(ordersDb, "Orders DB", "PostgreSQL", "Orders, line items, status")

    Container(payments, "Payments Service", "Node.js", "Charges cards via Stripe; tracks payment state")

    Container(inventory, "Inventory Service", "Go", "Stock levels, reservations")
    ContainerDb(inventoryDb, "Inventory DB", "MongoDB", "SKU stock and reservations")
  }

  System_Boundary(kafka, "Kafka — Event Bus") {
    ContainerQueue(topicOrderCreated, "order.created", "Kafka topic", "Emitted when an order is accepted")
    ContainerQueue(topicPaymentCompleted, "payment.completed", "Kafka topic", "Emitted on successful charge")
    ContainerQueue(topicPaymentFailed, "payment.failed", "Kafka topic", "Emitted on declined / errored charge")
    ContainerQueue(topicInventoryReserved, "inventory.reserved", "Kafka topic", "Emitted when stock is held for an order")
    ContainerQueue(topicInventoryRejected, "inventory.rejected", "Kafka topic", "Emitted when stock is insufficient")
  }

  Rel(customer, spa, "Uses", "HTTPS")
  Rel(customer, auth0, "Signs in with", "OIDC")
  Rel(spa, gateway, "Calls platform APIs", "JSON / HTTPS, Bearer JWT")
  Rel(gateway, auth0, "Validates JWTs against", "JWKS / OIDC")

  Rel(gateway, orders, "Routes order requests to", "JSON / HTTPS")
  Rel(gateway, inventory, "Routes stock queries to", "JSON / HTTPS")

  Rel(orders, ordersDb, "Reads / writes", "JDBC")
  Rel(inventory, inventoryDb, "Reads / writes", "Mongo wire protocol")
  Rel(payments, stripe, "Charges cards via", "HTTPS / Stripe API")

  Rel(orders, topicOrderCreated, "Publishes to")
  Rel(payments, topicOrderCreated, "Subscribes to")
  Rel(inventory, topicOrderCreated, "Subscribes to")

  Rel(payments, topicPaymentCompleted, "Publishes to")
  Rel(payments, topicPaymentFailed, "Publishes to")
  Rel(orders, topicPaymentCompleted, "Subscribes to")
  Rel(orders, topicPaymentFailed, "Subscribes to")

  Rel(inventory, topicInventoryReserved, "Publishes to")
  Rel(inventory, topicInventoryRejected, "Publishes to")
  Rel(orders, topicInventoryReserved, "Subscribes to")
  Rel(orders, topicInventoryRejected, "Subscribes to")
```

## Containers

### Edge

| Container | Tech | Responsibility |
| :--- | :--- | :--- |
| **Web SPA** | JavaScript single-page app | Customer-facing storefront. Talks to Auth0 directly for sign-in and to the API gateway for everything else. Holds no business logic the backend trusts. |
| **API Gateway** | Shared gateway | Single ingress for the SPA. Validates Auth0 JWTs (against the JWKS endpoint), enforces rate limits, and routes to backend services. Backend services trust the gateway's identity assertions. |

### Backend services

| Container | Tech | Owns |
| :--- | :--- | :--- |
| **Orders Service** | Java, Spring Boot | The order lifecycle: creation, status transitions (`PENDING` -> `PAID` / `REJECTED`), and the orchestration of payment + inventory through events. |
| **Payments Service** | Node.js | Talks to Stripe. Owns payment intents and the success/failure outcome. The only container with Stripe credentials. |
| **Inventory Service** | Go | Stock levels and reservations. Holds or releases stock in response to order events. |

### Data stores

| Store | Tech | Owner |
| :--- | :--- | :--- |
| **Orders DB** | PostgreSQL | Orders Service (sole writer) |
| **Inventory DB** | MongoDB | Inventory Service (sole writer) |

The Payments Service has no dedicated store in this diagram. State of in-flight charges is tracked in Stripe (payment intent status) and reflected back into the Orders Service via `payment.completed` / `payment.failed`. If durable local payment history is needed (e.g., for reconciliation), add a Payments DB container — open question.

### Kafka topics

The skill is explicit that Kafka should be modeled as individual topics, not a single "Kafka" box, because each topic has its own contract, producers, and consumers. The platform currently uses five:

| Topic | Producer | Consumers | Meaning |
| :--- | :--- | :--- | :--- |
| `order.created` | Orders | Payments, Inventory | A new order has been accepted; downstream services should act. |
| `payment.completed` | Payments | Orders | Stripe charge succeeded. |
| `payment.failed` | Payments | Orders | Stripe charge declined or errored. |
| `inventory.reserved` | Inventory | Orders | Stock has been held for the order. |
| `inventory.rejected` | Inventory | Orders | Stock was insufficient; order cannot be fulfilled. |

## Key invariants

1. **One writer per database.** Only the owning service writes to its store. Other services read state by subscribing to events, not by querying another service's database.
2. **Async by default for cross-service work.** Synchronous calls between backend services are avoided; coordination flows through Kafka. This keeps each service deployable on its own and bounds blast radius.
3. **The gateway is the only authn boundary.** Backend services do not re-validate Auth0 tokens; they trust headers asserted by the gateway. Treat anything bypassing the gateway (e.g., direct port access) as untrusted.
4. **Stripe credentials live only in Payments.** No other service holds them, and no other service talks to Stripe.

## See also

- [context.md](context.md) — the level above this one.
- [flows/place-order.md](flows/place-order.md) — how these containers cooperate on the most important flow.
