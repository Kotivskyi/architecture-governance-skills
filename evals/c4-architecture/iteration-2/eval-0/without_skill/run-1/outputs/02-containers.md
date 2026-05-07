# Level 2 — Containers

## What it shows

The deployable units inside the platform, the data they own, and the protocols they use to talk to each other. This is the diagram you should be able to draw on a whiteboard from memory after a week.

## Diagram

```mermaid
flowchart TB
    customer["<b>Customer</b><br/><i>[Person]</i>"]
    auth0["<b>Auth0</b><br/><i>[External]</i><br/>OIDC IdP"]
    stripe["<b>Stripe</b><br/><i>[External]</i><br/>Payments"]
    email["<b>Email Provider</b><br/><i>[External]</i>"]

    subgraph platform["E-Commerce Platform"]
        spa["<b>Web SPA</b><br/><i>[Container: TypeScript / React]</i><br/>Customer-facing UI.<br/>Static assets served from CDN."]
        gw["<b>API Gateway</b><br/><i>[Container: e.g. Kong / Envoy]</i><br/>Single ingress. JWT verification,<br/>rate limiting, routing,<br/>request/response logging."]

        orders["<b>Orders Service</b><br/><i>[Container: Java / Spring Boot]</i><br/>Owns the order lifecycle.<br/>Source of truth for orders."]
        ordersDb[("<b>Orders DB</b><br/><i>[Postgres]</i><br/>Orders, line items,<br/>order state machine")]

        payments["<b>Payments Service</b><br/><i>[Container: Node.js]</i><br/>Charges cards via Stripe,<br/>handles webhooks, emits<br/>payment events."]

        inventory["<b>Inventory Service</b><br/><i>[Container: Go]</i><br/>Stock levels and<br/>reservations."]
        inventoryDb[("<b>Inventory DB</b><br/><i>[MongoDB]</i><br/>SKUs, stock,<br/>reservation holds")]

        kafka[["<b>Kafka</b><br/><i>[Message Broker]</i><br/>Topics:<br/>• orders<br/>• payments<br/>• inventory"]]
    end

    %% sync edges
    customer -->|"HTTPS"| spa
    spa -->|"OIDC login redirect<br/>[HTTPS]"| auth0
    spa -->|"REST + JWT<br/>[HTTPS / JSON]"| gw

    gw -->|"Verifies tokens<br/>[JWKS]"| auth0
    gw -->|"REST<br/>[HTTP/JSON]"| orders
    gw -->|"REST<br/>[HTTP/JSON]"| payments
    gw -->|"REST<br/>[HTTP/JSON]"| inventory

    orders --> ordersDb
    inventory --> inventoryDb

    payments -->|"Charge / refund<br/>[HTTPS]"| stripe
    stripe -.->|"Webhooks<br/>[HTTPS]"| gw

    %% async edges
    orders -.->|"publish<br/>order.created"| kafka
    kafka -.->|"consume<br/>order.created"| payments
    kafka -.->|"consume<br/>order.created"| inventory

    payments -.->|"publish<br/>payment.authorized<br/>payment.failed"| kafka
    inventory -.->|"publish<br/>inventory.reserved<br/>inventory.rejected"| kafka

    kafka -.->|"consume payment.*<br/>and inventory.*"| orders

    orders -.->|"order.confirmed →<br/>email worker"| email

    classDef person fill:#08427B,stroke:#052E56,color:#fff
    classDef container fill:#438DD5,stroke:#2E6295,color:#fff
    classDef db fill:#438DD5,stroke:#2E6295,color:#fff
    classDef external fill:#999,stroke:#666,color:#fff
    classDef bus fill:#7AA3CC,stroke:#2E6295,color:#000

    class customer person
    class spa,gw,orders,payments,inventory container
    class ordersDb,inventoryDb db
    class auth0,stripe,email external
    class kafka bus
```

Solid arrows = synchronous request/response. Dashed arrows = asynchronous events.

## Containers

### Web SPA
- **Tech:** TypeScript + React (assumed; brief says "web SPA").
- **Deployment:** static bundle on a CDN.
- **Talks to:** Auth0 (login redirect), API Gateway (everything else).
- **Does not talk to:** any backend service directly. All traffic flows through the gateway.

### API Gateway
- **Tech:** assumed Kong / Envoy / AWS API Gateway — pick one and document. The role matters more than the product.
- **Responsibilities:**
  - JWT verification against Auth0 JWKS. No request reaches a service without a verified token (or an explicit public allowlist, e.g. Stripe webhooks).
  - Rate limiting and basic abuse protection.
  - Routing `/orders/*`, `/payments/*`, `/inventory/*` to the right service.
  - Request/response logging and trace propagation (W3C `traceparent`).
- **Does not:** transform business payloads, hold state, or enforce business rules. Keep it dumb.

### Orders Service
- **Tech:** Java 21, Spring Boot 3.
- **Owns:** orders, order lines, order state machine (`PENDING → AWAITING_PAYMENT → AWAITING_STOCK → CONFIRMED | FAILED | CANCELLED`).
- **Datastore:** Postgres (`orders` DB).
- **Sync API:** create order, get order, list my orders.
- **Async:**
  - Publishes `order.created`, `order.confirmed`, `order.cancelled` to `orders` topic.
  - Consumes `payment.authorized`, `payment.failed` from `payments` topic.
  - Consumes `inventory.reserved`, `inventory.rejected` from `inventory` topic.
- **Why it's the orchestrator:** the brief says orders trigger payments and inventory checks. Orders is the only service that needs to know all three concerns intersected — so it owns the saga.

### Payments Service
- **Tech:** Node.js (LTS), TypeScript.
- **Datastore:** none of its own. Stripe is the source of truth for charges; payment state derived from Stripe + Kafka events. (If audit / dispute history grows, give it its own Postgres.)
- **Sync API:** initiate checkout session, get payment status (mostly internal; SPA may also use Stripe Elements directly).
- **Async:**
  - Consumes `order.created` to start a charge.
  - Publishes `payment.authorized`, `payment.failed`, `payment.refunded` to `payments` topic.
- **External:** Stripe API (outbound charges/refunds), Stripe webhooks (inbound, via gateway, signature-verified).

### Inventory Service
- **Tech:** Go.
- **Datastore:** MongoDB.
- **Owns:** SKU stock levels, reservation holds.
- **Sync API:** get stock for SKU(s), admin adjustments (likely a future surface).
- **Async:**
  - Consumes `order.created` → attempts to reserve stock.
  - Publishes `inventory.reserved`, `inventory.rejected`, `inventory.released` to `inventory` topic.
  - Consumes `order.cancelled` → releases reservation.

### Kafka
- **Role:** async backbone. Decouples Orders from Payments and Inventory so a slow downstream doesn't block checkout.
- **Topics (initial):**
  - `orders` — domain events from the Orders service.
  - `payments` — domain events from the Payments service.
  - `inventory` — domain events from the Inventory service.
- **Conventions (proposed):** topic-per-aggregate, key = aggregate id (order id / payment id / SKU), JSON envelope with `eventId`, `eventType`, `occurredAt`, `traceparent`. Use a schema registry once we have more than one consumer for any topic.

### Auth0 (external)
- Sole identity provider. SPA does the OIDC dance directly with Auth0 and forwards the JWT to the gateway. Services trust the gateway's verification and re-verify the signature defensively.

### Stripe (external)
- Only the Payments service has Stripe credentials. Webhooks come back through the gateway on a public path with Stripe signature verification.

### Email Provider (external)
- Triggered by an Orders consumer of `order.confirmed`. Could be a tiny worker inside Orders or a dedicated Notifications service later.

## Cross-cutting concerns

- **AuthN/AuthZ:** JWT at the edge (gateway), services receive verified principal. Service-to-service is on a private network; if zero-trust is required, add mTLS or short-lived service tokens.
- **Observability:** structured logs with `traceparent` propagated from gateway through Kafka headers. OpenTelemetry across all services.
- **Idempotency:** event consumers must be idempotent (Kafka redelivers). Use the `eventId` as a dedupe key in each consumer's local store.
- **Failure handling:** dead-letter topic per consumer (`orders.dlq`, `payments.dlq`, `inventory.dlq`).
