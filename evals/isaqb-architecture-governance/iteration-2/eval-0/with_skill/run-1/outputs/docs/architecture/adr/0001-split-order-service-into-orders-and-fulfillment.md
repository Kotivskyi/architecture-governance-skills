# Architecture Decision Record

## Status

- Proposed / Accepted / Superseded / Deprecated: Accepted
- Date: 2026-05-06
- Decision owner: Orders lead, Fulfillment lead (joint), endorsed by Eng manager

## Context

- Problem: The current monolithic Order Service mixes the customer-facing **write path** (validate, charge, persist a new order) with the **warehouse-facing read path** (reserve inventory, request shipment, track status). The two paths have different change rates, different load profiles, and different failure tolerances. Today, a deploy from either concern blocks the other, and a warehouse-side failure at peak shows up as elevated checkout latency.
- Forces and constraints:
  - Order placement is conversion-critical and must be fast and resilient.
  - Warehouse integration is sync-only on the vendor side and the dominant source of tail latency.
  - Two teams (Orders, Fulfillment) want clear ownership; today they share a codebase.
  - Existing Kubernetes platform; no new orchestrator.
  - Platform-standard managed Kafka and managed Postgres available.
  - Team size is modest (~6 engineers); cannot maintain a sprawling microservice estate.
- Quality attributes affected: QS-001 (placement latency), QS-002 (consistency window), QS-003 (durability), QS-004 (Orders availability independent of Fulfillment), QS-006 (independent deploys).

## Decision

- Chosen option: Split the monolithic Order Service into two services along the **write/read boundary**: **Orders** owns order placement, payment, and durable persistence + event publication; **Fulfillment** owns event consumption, warehouse reservation, status fan-out, and read-side queries. They share no database tables; the only contract between them is the Kafka topic schema.

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Keep the monolith and only refactor internal modules | Lowest cost; no operational change | Doesn't solve coupled deploys, doesn't isolate warehouse latency from checkout, doesn't give clear ownership | Fails to meet QS-001, QS-004, QS-006 |
| Split into many fine-grained services (Orders, Payments, Reservation, Shipping, Status…) | Maximum decoupling | Operational and ownership cost too high for a 6-engineer team; many of those concerns are already external systems we don't own | Disproportionate to team size and current change pressure |
| Split write/read but keep them communicating synchronously over HTTP | Simpler than Kafka; strong consistency at the call boundary | Re-introduces the warehouse latency on the checkout path; couples Orders availability to Fulfillment availability | Fails QS-001 and QS-004; defeats the point of the split |
| Adopt CQRS + event sourcing inside a single deployable | Strong audit; clean separation of write/read models | Significant complexity; doesn't deliver independent deploys or load isolation | Disproportionate; doesn't address the team-ownership driver |

## Consequences

- Positive:
  - Independent deploys (QS-006); checkout-path changes can ship without warehouse-integration risk.
  - Order-placement latency is decoupled from warehouse latency (QS-001).
  - Orders remains available during Fulfillment / Kafka / warehouse outages (QS-004).
  - Clear ownership; reduces cross-team merge contention.
- Negative:
  - More moving parts: two services, two databases, an outbox relay, two Kafka topics, a dead-letter topic. Tracked as TD-001.
  - "Accepted" no longer implies "reserved"; consistency becomes a window, not a transaction. Tracked in ADR-0003.
  - Cross-service incident response now requires correlated tracing (QS-005) — investment in observability is no longer optional.
  - Strangler cut-over from the monolith is non-trivial; risk AR-007.
- Follow-up work:
  - ADR-0002 (sync vs async between the services).
  - ADR-0003 (consistency model).
  - ADR-0004 (transactional outbox).
  - Strangler cut-over plan (ticket; not an ADR — implementation detail of this decision).

## Links

- Related specs: `../architecture-vision.md`, `../context-view.md`, `../building-block-view.md`, `../runtime-view.md`, `../deployment-view.md`
- Related plans: Strangler cut-over plan (separate ticket)
- Related risks: AR-001, AR-007 in `../architecture-risks.md`; TD-001 (operational footprint)
- Related scenarios: QS-001, QS-002, QS-003, QS-004, QS-006 in `../quality-scenarios.md`
