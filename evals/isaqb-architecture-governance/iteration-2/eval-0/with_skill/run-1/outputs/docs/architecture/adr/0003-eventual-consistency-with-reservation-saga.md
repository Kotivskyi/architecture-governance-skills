# Architecture Decision Record

## Status

- Proposed / Accepted / Superseded / Deprecated: Accepted
- Date: 2026-05-06
- Decision owner: Fulfillment lead (with Orders lead concurrence)

## Context

- Problem: The team is explicitly worried about consistency between order placement and inventory reservation. The chosen async integration (ADR-0002) means we cannot make these two writes atomic in one transaction — the warehouse is an external system with a sync-only HTTP API and **no idempotency keys**. We need an explicit, written-down consistency model that bounds the inconsistency window and guards against duplicate reservations.
- Forces and constraints:
  - The warehouse is the source of truth for stock; we cannot keep an authoritative copy.
  - The warehouse API has no idempotency keys; a duplicate POST = double reservation.
  - Kafka delivery semantics are at-least-once; consumer reprocessing is normal (rebalance, restart, replay).
  - Per-order ordering is preserved by partition key (`order_id`); we may rely on it.
  - QS-002 requires a measurable upper bound on the inconsistency window.
  - QS-003 requires no order loss — once accepted, the saga must eventually run.
- Quality attributes affected: QS-002, QS-003, QS-007.

## Decision

- Chosen option: **Bounded eventual consistency via a reservation saga in Fulfillment**, with an idempotency/dedupe table as the load-bearing mechanism for exactly-once **effect** at the warehouse. Mechanics:
  1. On consume, Fulfillment Consumer **first** inserts a row into `processed_events` (PK = Kafka event id) **in the same DB transaction** that initialises the saga to state `RESERVING`. A duplicate insert means "already handled" and the consumer returns without calling the warehouse.
  2. Only after that transaction commits does the consumer call the warehouse API.
  3. On warehouse success, saga → `RESERVED` with the warehouse reference; on transient failure, retry with bounded exponential backoff; on business failure (e.g. out of stock), saga → `RESERVATION_FAILED`; on max retries exceeded, send to dead-letter topic and alert.
  4. Per-order ordering of saga steps is guaranteed by partition key; the saga is single-actor per `order_id` within the consumer group.

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Synchronous distributed transaction (2PC) across Orders DB and warehouse | Strong consistency | Warehouse vendor does not support it; 2PC is operationally toxic anyway | Not technically possible; not desirable |
| Make the reservation synchronous from Orders before responding to the customer (no async) | "Accepted" implies "reserved" | Defeats ADR-0001 / ADR-0002; fails QS-001 and QS-004 | Reverses the primary architectural choice |
| At-least-once with **no** dedupe table; rely on warehouse to ignore duplicates | Less code in Fulfillment | Warehouse has no idempotency keys; duplicates = double reservation; AR-003 | Unsafe; would violate business correctness |
| Use Kafka's transactional / exactly-once semantics end-to-end | Removes some duplicate scenarios | Doesn't help against the warehouse side (external HTTP); still need dedupe; adds producer/consumer complexity for no gain at the boundary that actually matters | Disproportionate; doesn't solve the actual risk |
| Outbox-style pattern in Fulfillment too: write the warehouse-call intent to a table, have a separate worker call the warehouse | Same durability story as Orders | Adds another moving part; the saga + dedupe + retry already give the same guarantees because the consumer is itself driven by Kafka (durable) | Disproportionate; not necessary while the consumer runs continuously |

## Consequences

- Positive:
  - Bounded eventual consistency: QS-002 has a measurable target (95 % within 2 s, 99.9 % within 30 s) and the saga state is queryable, so support staff can answer "where is this order?".
  - Exactly-once **effect** at the warehouse via the dedupe table — duplicates are silently absorbed, AR-003 mitigated.
  - Stuck reservations have a defined home (dead-letter topic) and a defined recovery (admin replay) — QS-007.
  - Saga state in a dedicated DB is auditable and survives consumer restarts.
- Negative:
  - The dedupe table is **load-bearing** — if it's lost or its writes don't share the saga transaction, double reservation becomes possible. Captured as AR-005 and called out in the deployment-view runbook.
  - "Accepted ≠ reserved" must be communicated to product/UX (the Storefront response semantics are documented).
  - Out-of-stock cases that surface only at the warehouse step require a refund/cancellation path — the *placement* path returned 201 already. Cancellation/refund design is deliberately out of scope here; tracked as TD-002.
  - Operational complexity: another state machine to monitor; saga-state dashboard required.
- Follow-up work:
  - ADR-0004 (outbox in Orders — paired pattern).
  - Cancellation/refund ADR (TD-002).
  - Saga-state dashboard panel and alarms (covered by QS-005, QS-007).

## Links

- Related specs: `../runtime-view.md` (failure paths), `../building-block-view.md` (Fulfillment DB)
- Related plans: dedupe table migration; saga-state dashboard
- Related risks: AR-001, AR-003, AR-005 in `../architecture-risks.md`; TD-002 (cancellation flow)
- Related scenarios: QS-002, QS-003, QS-007 in `../quality-scenarios.md`
- Supersedes: —
- Superseded by: —
