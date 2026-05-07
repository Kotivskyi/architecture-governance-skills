# Architecture Vision

## Purpose

- System / feature: Split of the monolithic Order Service into **Orders** (write side, accepts new orders) and **Fulfillment** (reads orders, integrates with the warehouse).
- Stakeholders: Orders team (owns write side), Fulfillment team (owns read side + warehouse integration), Platform/SRE (Kafka + Kubernetes), Product (customer-visible order placement & status), Warehouse Ops (inventory accuracy).
- Date: 2026-05-06
- Author: Architecture working group (Orders + Fulfillment leads)

## Architecture Goals

| Goal | Rationale | Success indicator |
|------|-----------|-------------------|
| Independent deployability of Orders and Fulfillment | Decouple release cadence; today a warehouse-integration change blocks order-placement deploys | Each service deploys independently with no shared release branch |
| Predictable order-placement latency under peak load | Order-placement UX is the conversion-critical path; warehouse calls today add tail latency | QS-001 met (p99 < 800 ms at 1000 concurrent orders) |
| No silent loss of accepted orders | Customer trust + revenue accounting; today an in-process warehouse failure can drop an order | QS-003 met (zero accepted orders un-published; outbox lag < 5 s p99) |
| Bounded inventory inconsistency | Async integration means temporary divergence; bound it so the business can rely on it | QS-002 met (95 % of reservations within 2 s of order acceptance, 100 % within 30 s) |
| Clear ownership boundary between teams | The current monolith has shared code paths that cause cross-team rework | One team listed as `Owner` per building block; no shared write path to the same table |

## Constraints

| Constraint | Source | Impact |
|------------|--------|--------|
| Must run on existing Kubernetes platform | Platform team standard | No new orchestrator; deployment view limited to k8s nodes |
| Must use existing managed Kafka cluster | Platform team standard; cost | Broker choice fixed; topic design must fit existing partition/retention defaults unless justified |
| Warehouse system exposes only a synchronous HTTP API with no idempotency keys | Vendor system; out of our control | Fulfillment must implement idempotency externally (dedupe table) |
| Postgres is the team's standard relational store | Existing DBA support, backup tooling | Each service uses its own Postgres schema; no cross-service joins |
| No downtime migration window from the monolith | Business continuity (24/7 sales) | Strangler-style cut-over required; legacy Order Service runs in parallel until traffic-shifted |
| Team size: ~6 engineers across both services | Org reality | Documentation must be proportional; we cannot maintain heavy ceremonial docs |

## Quality Attribute Priorities

| Quality attribute | Priority | Scenario reference |
|-------------------|----------|--------------------|
| Performance (order-placement latency) | High | QS-001 |
| Consistency (inventory reservation timeliness) | High | QS-002 |
| Durability (no order loss across the split) | High | QS-003 |
| Availability (Orders accepts during Fulfillment outage) | High | QS-004 |
| Observability of cross-service flow | Medium | QS-005 |
| Maintainability (independent deploys) | Medium | QS-006 |

## Out of Scope

- Multi-region active/active. Both services run in a single region.
- Splitting the customer-facing checkout UI. Only the back-end service boundary moves.
- Replacing the warehouse vendor system or its synchronous HTTP API.
- Order **cancellation/refund** flows. The split's first cut covers placement and reservation only; cancellation will be a follow-up ADR.
- Reporting/analytics consumers of order events. They can subscribe later; not in the initial topic-contract scope.

## Security Boundary

- No security-driven decision in this change set. Security implications are minor/routine: Kafka authn (mTLS via existing platform defaults), service-to-service traffic stays inside the cluster mesh, no new external trust boundary, no new PII flow beyond what the monolith already handles. Captured inline in `adr/0002-async-kafka-events-for-orders-to-fulfillment.md` Consequences. No `docs/security/adr/` entry created. Re-evaluate if a future change adds an external consumer of the Kafka topic or a new auth model.
