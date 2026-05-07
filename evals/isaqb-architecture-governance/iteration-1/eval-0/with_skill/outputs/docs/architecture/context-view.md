# Context View

## System Context

- System / feature: Orders + Fulfillment (the post-split Order Service).
- Scope boundary: Everything between the public Orders API and the warehouse system's REST API. Includes the Kafka topic that connects the two services. Excludes the customer-facing storefront, the payment gateway (called upstream of order acceptance), and the warehouse system itself.
- External actors:
  - **Storefront / API clients** — submit new orders via the public Orders REST API.
  - **Customer Support tooling** — reads order status (via the existing read API on Orders).
  - **Operations / SRE** — monitor Kafka lag, DLQ, and service health.
- External systems:
  - **Warehouse Management System (WMS)** — vendor system, sync REST. Receives reservation requests from Fulfillment, returns reservation outcome.
  - **Payment service** — already called by upstream code before the order reaches Orders; no change.
  - **Kafka cluster** — platform-managed; new dependency from the perspective of the Order Service team.
  - **Identity provider** — issues service-to-service credentials for Kafka (mTLS / SASL); no change to flow.

```
                 +----------------------+
   API clients --| Public Orders REST  |
                 |       API           |
                 +----------+-----------+
                            |
                            v
                    +---------------+              +-----------------------+
                    |    Orders     |---publish--->|   Kafka topic         |
                    |  (write side) |              |   orders.events.v1    |
                    +---------------+              +-----------+-----------+
                                                               |
                                                               v
                                                    +-----------------+   sync REST    +-----+
                                                    |  Fulfillment    |--------------->| WMS |
                                                    |  (read side)    |<---------------|     |
                                                    +-----------------+                +-----+
```

## External Interfaces

| Interface | Direction | Data / protocol | Owner | Stability |
|-----------|-----------|-----------------|-------|-----------|
| Public Orders REST API (`POST /orders`, `GET /orders/{id}`) | Inbound to Orders | JSON over HTTPS, existing contract | Order Service team | Stable — preserved across the split |
| Kafka topic `orders.events.v1` | Orders → Fulfillment (internal) | Avro or JSON Schema event payload over Kafka, key = `orderId` | Order Service team (producer + consumer both internal) | New — versioned topic name; schema evolution via additive fields only |
| WMS Reservation API | Fulfillment → WMS (outbound, sync) | JSON / REST | WMS vendor | External — out of our control; rate-limited; can be unavailable |
| WMS callbacks (if any) | WMS → Fulfillment | TBD with vendor; assume polling for now | WMS vendor | External — assume worst case |
| Service-to-service auth on Kafka | Both services → Kafka | mTLS / SASL via platform IdP | Platform team | Stable — existing standard |

## Context Decisions

| Decision | Rationale | ADR reference |
|----------|-----------|---------------|
| Split into two services, not modular monolith | Independent deployability and isolation of warehouse-integration availability are the primary goals; modular monolith does not solve the latter. | ADR-0001 |
| Inter-service channel is async Kafka events, not sync REST between Orders and Fulfillment | Decouples Orders availability from Fulfillment / WMS availability; matches the "intake stays up when warehouse is down" goal. | ADR-0002 |
| Public API contract is preserved | The split is an internal refactor; clients should not see a breaking change. | (no ADR; constraint, not a decision) |
| WMS integration moves entirely into Fulfillment | Concentrates the unstable external dependency behind one service boundary. | ADR-0001 |
| Kafka topic is versioned in the name (`orders.events.v1`) | Forces an explicit, breaking-change-aware migration if the contract ever changes incompatibly. | ADR-0002 |

## Open Questions

- Does WMS support webhooks for reservation outcome, or must Fulfillment poll? Affects QS-001 latency and AR-001 review trigger. Owner: Fulfillment lead, due before cutover.
- Schema registry: do we adopt the platform's Confluent-compatible registry now, or rely on application-level schema validation until v2 of the topic? Tracked as TD-001 in `architecture-risks.md`.
- Retention policy on `orders.events.v1`: 7 days (default) sufficient, or extend to 30 days to support replay during incident response? Owner: Platform/SRE liaison.
