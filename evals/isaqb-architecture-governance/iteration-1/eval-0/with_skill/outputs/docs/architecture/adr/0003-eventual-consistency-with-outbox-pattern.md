# Architecture Decision Record

## Status

- Proposed / Accepted / Superseded / Deprecated: **Accepted**
- Date: 2026-05-06
- Decision owner: Order Service team lead

## Context

- Problem: Once we accept ADR-0001 (split) and ADR-0002 (async Kafka), we must decide *how* Orders and Fulfillment publish events reliably and *what consistency guarantee* we offer between an order's persisted state and its corresponding Kafka event. The team's stated worry — consistency between order placement and inventory reservation — lands here. The naive approach (write to DB and then write to Kafka in two steps) is the classic dual-write hazard: a crash between the two writes can lose a message or produce a phantom order.
- Forces and constraints:
  - Orders DB is Postgres; same for Fulfillment.
  - Kafka cannot participate in a Postgres transaction (no XA in this stack and no appetite to introduce one).
  - We must satisfy QS-003 (no order loss) under realistic failure modes (pod kill, network partition, broker failover).
  - The team has no existing CDC infrastructure (Debezium etc.); introducing one is possible but adds an operational tier.
  - We accept eventual consistency (QS-001) but require it to be *bounded* and *observable*.
- Quality attributes affected: QS-001, QS-003, QS-005, maintainability.

## Decision

- Chosen option: **Use the transactional outbox pattern in both Orders and Fulfillment. In the same DB transaction that mutates business state, the service inserts a row into an `outbox` table. A separate background publisher process polls the outbox and publishes to Kafka with retries, marking rows as published on success. Consumers (Fulfillment, the Orders status read model) are responsible for idempotency, keyed on `eventId`. This delivers exactly-once *effects* on top of Kafka's at-least-once delivery, without distributed transactions.**

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Dual-write: write to DB, then write to Kafka, in application code | Simplest to implement. | Classic dual-write hazard: a crash between the two writes either loses the event (DB committed, Kafka write lost) or creates a phantom (Kafka written, DB rollback). Cannot satisfy QS-003. | Fails the primary reliability requirement under realistic failure modes. |
| Kafka transactions / "exactly-once" producer + DB write outside transaction | Familiar Kafka feature. | Kafka transactions cover producer-to-broker idempotency, **not** the cross-system DB↔Kafka atomicity we actually need. Misunderstanding this is the most common production-incident root cause for this kind of split. | Solves the wrong problem. |
| Change Data Capture (Debezium reading Postgres WAL) | Strong guarantees; no application-level outbox table; battle-tested. | New operational tier (Kafka Connect cluster); team has no CDC experience; ties Kafka schema to the DB schema by default, which couples consumers to internal storage. | Too much new operational surface for the team's current stage. Reasonable to revisit later if the outbox table becomes a hotspot — see Follow-up work. |
| Outbox pattern (chosen) | No distributed transactions; uses only Postgres + Kafka, both already in use; well-documented; clear failure semantics; idempotency on the consumer side is straightforward with `eventId`. | Adds a polling tier; small per-request DB write overhead; outbox table needs a cleanup/archival job; if the publisher lags, QS-001 is at risk. | — |
| Saga / process-manager with compensating actions in Orders | Strong business-level consistency model. | We do not have multi-step distributed business transactions here — only one downstream step (reservation). A saga is overkill and would complicate the state machine. | YAGNI. |

## Consequences

- Positive:
  - No dual-write hazard: the event is durably recorded in the same transaction as the business state change. If the service crashes immediately after commit, the publisher will pick up the row on restart.
  - QS-003 (no order loss) becomes achievable with standard, well-understood mechanisms.
  - Failure semantics are explicit and easy to reason about (see runtime-view failure paths).
  - Both services use the same pattern; reviewers and operators see the same shape on both sides.
- Negative:
  - Per-request DB write overhead (small; absorbed by QS-004 budget).
  - Outbox table grows; needs a cleanup job (small operational task; runbook item).
  - Publisher lag is now an SLI. If the publisher goes down silently, QS-001 is breached. Hence QS-005 / AR-001.
  - At-least-once delivery means **consumers must be idempotent** — non-negotiable, enforced in code review and integration tests.
  - Two new components to operate (publishers in each service).
- Follow-up work:
  - Publisher-lag and outbox-backlog metrics added before cutover (gates QS-001 / QS-005).
  - Outbox cleanup / archival job specified in the operational runbook.
  - Idempotency table design in Fulfillment documented in the service's internal docs (not architecture-level).
  - Re-evaluate CDC vs application-level outbox after 6 months of production data — review trigger on AR-001.

## Links

- Related specs: `runtime-view.md` (failure paths use this ADR's guarantees), `building-block-view.md` (Outbox writer / publisher blocks)
- Related plans: `quality-scenarios.md`
- Related risks: AR-001 (eventual-consistency window breach), AR-004 (outbox publisher silent failure), TD-001 (schema registry)
- Related scenarios: QS-001, QS-003, QS-005
