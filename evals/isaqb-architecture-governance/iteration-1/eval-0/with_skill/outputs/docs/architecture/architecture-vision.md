# Architecture Vision

## Purpose

- System / feature: Order Service split into **Orders** (write-side order intake) and **Fulfillment** (warehouse-integration read-side), communicating via async Kafka events.
- Stakeholders: Order Service team (owners), Warehouse Integration team (downstream consumer of fulfillment outcomes), Platform / SRE team (Kafka operations), Customer Support (visibility into order status), Product (commercial commitments on order acceptance latency and fulfillment SLA).
- Date: 2026-05-06
- Author: Order Service team (first-time architecture artefact)

## Architecture Goals

| Goal | Rationale | Success indicator |
|------|-----------|-------------------|
| Independent deployability of Orders and Fulfillment | The two halves change for different reasons (intake UX vs warehouse protocol drift). Coupling them through one deploy cycle is the main pain today. | Each service ships on its own pipeline; a Fulfillment release does not block Orders, and vice versa. Tracked via deploy-frequency metric per service. |
| Order intake stays available when warehouse / Fulfillment is degraded | Customer-visible order acceptance must not depend on warehouse availability. This is the primary motivation for the split and for async events. | QS-002: Orders accepts and acknowledges new orders even when Fulfillment or the warehouse system is unavailable. |
| Bounded, observable consistency between order placement and inventory reservation | The team's stated concern. We accept eventual consistency but do not accept *unbounded* or *invisible* consistency lag. | QS-001: 99 % of accepted orders reach an inventory-reserved (or rejected-for-stock) state within 30 seconds; lag is monitored. |
| No lost orders across the service boundary | An accepted order must always result in *exactly one* fulfillment attempt (success, rejection, or compensating action). | QS-003: Zero order loss under normal operation; bounded duplicate rate handled idempotently in Fulfillment. |
| Documentation is proportional and survives team turnover | This is the first written architecture; future contributors must be able to safely change the system without re-deriving decisions from code. | ADRs cover the three significant decisions; views cross-reference scenarios; risks have review triggers. |

## Constraints

| Constraint | Source | Impact |
|------------|--------|--------|
| Kafka is the team's only sanctioned async messaging substrate | Platform / SRE standard | Forces the choice of Kafka over alternatives (RabbitMQ, SNS/SQS, NATS) for the inter-service channel. |
| Warehouse system exposes a synchronous REST API only | Vendor system, not under our control | Fulfillment must adapt async events to a sync downstream call; retries and back-pressure become Fulfillment's problem, not Orders'. |
| Existing Postgres database is shared by the current monolith | Legacy state | The split must define how each service owns its data; a shared DB across services is explicitly disallowed (see ADR-0001). |
| No prior architecture documentation exists | Project history | We document the delta this change introduces; we do not retroactively document the entire monolith. |
| Team has no existing operational experience running Kafka consumers at scale | Team capability | Operational risk (AR-002); drives investment in lag monitoring, DLQ, and runbooks before cutover. |

## Quality Attribute Priorities

| Quality attribute | Priority | Scenario reference |
|-------------------|----------|--------------------|
| Availability of order intake | High | QS-002 |
| Consistency (bounded eventual) between order and reservation | High | QS-001 |
| Reliability — no lost orders | High | QS-003 |
| Performance / latency of order intake | Medium | QS-004 |
| Operability of Kafka pipeline (lag, DLQ, replay) | Medium | QS-005 |
| Maintainability — independent deployability | Medium | (covered by goal above; not a runtime scenario) |

Performance is intentionally Medium: the bottleneck today is not order-intake latency, and over-optimising for it would compromise the higher-priority availability and consistency goals.

## Out of Scope

- Customer-facing UI changes. The split is invisible to API consumers; the public Orders API contract is preserved.
- Migration plan for in-flight orders at cutover. Tracked separately as an operational runbook, not an architecture artefact.
- Re-platforming the warehouse system. Fulfillment adapts to it as-is.
- Multi-region / disaster-recovery topology. Single-region deployment continues; DR is a separate future change with its own ADR.
- Full arc42 documentation of the legacy monolith. Only the delta introduced by this change is documented.

## Security Boundary

- N/A for the dedicated **secure-architecture** skill, with rationale: the split does not change external trust boundaries, does not introduce new authentication or authorisation flows, and Kafka is internal-only on the platform's private network. Service-to-service auth on Kafka uses the platform's existing mTLS/SASL standard. If a later change exposes Fulfillment events outside the internal trust zone, or introduces a new external consumer of the Kafka topic, the secure-architecture skill must be re-applied.
