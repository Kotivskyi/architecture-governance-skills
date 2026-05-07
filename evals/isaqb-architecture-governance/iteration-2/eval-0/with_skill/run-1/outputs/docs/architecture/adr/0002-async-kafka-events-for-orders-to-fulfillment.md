# Architecture Decision Record

## Status

- Proposed / Accepted / Superseded / Deprecated: Accepted
- Date: 2026-05-06
- Decision owner: Orders lead, Fulfillment lead (joint)

## Context

- Problem: Given the split (ADR-0001), how do Orders and Fulfillment communicate? The choice has major consequences for latency, availability, ordering, and ops surface.
- Forces and constraints:
  - QS-001: placement latency must be low and predictable; the warehouse call cannot be on this path.
  - QS-004: Orders must accept orders during Fulfillment / warehouse outages.
  - Existing managed Kafka cluster on the platform — no new broker to introduce.
  - Per-order ordering is required for the saga; cross-order ordering is not.
  - Schema evolution must be supported (the team will iterate on the event payload).
  - We must avoid silent loss of accepted orders (QS-003).
- Quality attributes affected: QS-001, QS-002, QS-003, QS-004, QS-005.

## Decision

- Chosen option: **Asynchronous, Kafka-based** integration. Orders publishes `OrderAccepted` events to topic `orders.accepted.v1`, partition key = `order_id`, Avro-encoded, schema-registry-managed, RF=3, `acks=all`, `min.insync.replicas=2`. Fulfillment consumes at-least-once from this topic and is responsible for idempotent processing.

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Synchronous HTTP from Orders to Fulfillment | Simpler conceptually; immediate confirmation possible | Re-introduces warehouse-tail latency on checkout; couples Orders availability to Fulfillment; need our own retry/durability layer | Fails QS-001 and QS-004 |
| Async via a database-backed queue table polled by Fulfillment | Avoids new infrastructure; single-store transaction semantics | Doesn't scale partition-wise; cross-service coupling on a shared DB; no native ordering or fan-out | Couples the two services through a shared DB, defeating ADR-0001's clean boundary |
| Async via a different broker (e.g. RabbitMQ, SQS) | Different feature set | We already have managed Kafka with platform support; adding another broker is operational debt for no proven gain | Disproportionate; no driver to deviate from platform standard |
| Event-sourcing with the topic as the system of record (no Postgres for Orders) | Strong audit; one source of truth | Major rewrite; team is not ready; doesn't address the immediate problem; loses well-understood OLTP semantics for placement | Disproportionate to the change |

## Consequences

- Positive:
  - QS-001 met: placement no longer waits on the warehouse.
  - QS-004 met: Orders is independent of Fulfillment availability.
  - QS-003 supportable in combination with the outbox pattern (ADR-0004).
  - Observability is naturally per-order via partition key.
  - Schema registry gives forward-compatible evolution for `v1`; breaking changes get a `v2` topic — well-understood pattern.
- Negative:
  - Eventual consistency: "accepted" is no longer "reserved" (handled in ADR-0003).
  - At-least-once delivery means consumers must dedupe (handled in ADR-0003 + ADR-0004).
  - Operating Kafka is now a launch blocker for Orders' SLO (mitigated by outbox: see ADR-0004 — the API path itself does not depend on Kafka being up at the moment of acceptance).
  - **Security implications (minor / routine):** Kafka authn is mTLS via the existing platform automation; topic ACLs are scoped to the producing/consuming service identities; no new external trust boundary. No PII is added to the topic payload beyond what the monolith already handles. No separate S-ADR is warranted; if a future consumer outside the cluster mesh subscribes, re-evaluate via the secure-architecture skill.
- Follow-up work:
  - ADR-0003 (consistency / saga model).
  - ADR-0004 (transactional outbox).
  - Schema-registry compatibility CI check.
  - Topic ACL configuration with the platform team.

## Links

- Related specs: `../context-view.md` (interfaces table), `../building-block-view.md` (topics as ContainerQueue), `../runtime-view.md`
- Related plans: schema-registry CI ticket; ACL setup ticket
- Related risks: AR-004 (schema drift) in `../architecture-risks.md`
- Related scenarios: QS-001, QS-002, QS-003, QS-004, QS-005 in `../quality-scenarios.md`
- Supersedes: —
- Superseded by: —
