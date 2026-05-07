# Architecture Documentation — Order Service Split

This directory holds the architecture evidence for splitting the existing
monolithic Order Service into two microservices: **Orders** (write side)
and **Fulfillment** (read side, integrates with the warehouse). The two
services communicate asynchronously over a Kafka topic.

This is the first time the team is writing down the architecture, so the
set is intentionally proportional to the change: enough to support
review, onboarding, and the next change — no more.

## Index

| File | Purpose |
|------|---------|
| `architecture-vision.md` | Goals, constraints, quality priorities, scope boundary. |
| `context-view.md` | External actors, systems, and interfaces around the split. |
| `building-block-view.md` | Containers: Orders, Fulfillment, Kafka topic, datastores. |
| `runtime-view.md` | Order placement → event publish → inventory reservation flow, including failure paths. |
| `deployment-view.md` | Kubernetes deployment with Kafka cluster, per-service Postgres, monitoring. |
| `quality-scenarios.md` | Consistency, latency, durability, availability scenarios with measures. |
| `architecture-risks.md` | Risks, technical debt, accepted trade-offs from the split. |
| `adr/0001-split-order-service-into-orders-and-fulfillment.md` | Decision to split the monolith. |
| `adr/0002-async-kafka-events-for-orders-to-fulfillment.md` | Sync vs async integration choice. |
| `adr/0003-eventual-consistency-with-reservation-saga.md` | Consistency model between order placement and inventory reservation. |
| `adr/0004-orders-outbox-pattern-for-event-publication.md` | Atomic write + publish via transactional outbox. |

## Conventions

- arc42-aligned section headings; do not restructure the templates.
- ADRs are numbered sequentially; status flows
  `Proposed → Accepted → Superseded/Deprecated`.
- Quality scenarios use IDs `QS-NNN`; risks `AR-NNN`; debt `TD-NNN`.
- ADRs cross-link to scenario IDs and affected building blocks.

## Scope

This set covers **general architecture** of the split. Security
implications (Kafka authn/authz, network boundaries) are minor/routine
for this change and are captured inline in the relevant ADR
Consequences section. No separate S-ADR is created. If a future change
introduces a security-driven decision (new trust boundary, auth model
change, compliance gap), route it through the secure-architecture skill
under `docs/security/adr/`.
