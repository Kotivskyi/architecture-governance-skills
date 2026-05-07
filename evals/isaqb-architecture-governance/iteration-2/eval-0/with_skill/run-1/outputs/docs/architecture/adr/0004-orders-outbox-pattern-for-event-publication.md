# Architecture Decision Record

## Status

- Proposed / Accepted / Superseded / Deprecated: Accepted
- Date: 2026-05-06
- Decision owner: Orders lead

## Context

- Problem: Once an order is committed to the Orders DB, the corresponding `OrderAccepted` event **must** eventually reach Kafka — otherwise we have an order in the database that Fulfillment will never see, violating QS-003 (no silent loss of accepted orders). Naïvely "write to DB then publish to Kafka" is the dual-write problem: the process can crash between the two, the DB commit can succeed while the Kafka publish fails, and so on. We need a pattern that guarantees the event is published exactly when (and after) the order is committed.
- Forces and constraints:
  - The Orders API request path must remain fast (QS-001) — it cannot wait for a slow Kafka publish in the worst case.
  - QS-003 forbids silent loss of accepted orders.
  - We are using managed Postgres (transactional) and managed Kafka (not transactionally enrolled with Postgres).
  - At-least-once is acceptable because Fulfillment dedupes (ADR-0003).
- Quality attributes affected: QS-001, QS-003.

## Decision

- Chosen option: **Transactional outbox pattern** in Orders. The Orders API writes the order rows **and** an `outbox` row (containing the event payload, dedupe key, partition key) **in a single Postgres transaction**. A separate **Outbox Relay** process polls (or tails via logical decoding) the `outbox` table, publishes each unpublished row to Kafka with `acks=all`, and on broker ack marks the row published. The Outbox Relay runs at least 2 replicas with row-claim locking (`SELECT … FOR UPDATE SKIP LOCKED`) so two pods don't publish the same row.

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Direct publish from the API after DB commit (no outbox) | Simplest; no extra process | Dual-write problem — crash between commit and publish loses the event; violates QS-003 | Unsafe |
| Publish before DB commit | Order is in Kafka before it might fail to commit | Phantom orders that are downstream-known but never persisted; worse than the inverse | Worse than the problem it solves |
| Change Data Capture (CDC) on the `orders` table itself (e.g. Debezium) | No outbox table needed | Couples the topic schema to the physical table schema; breaks every time we refactor a column; harder to control event payload | Operationally fragile; trades one coupling for a worse one |
| Kafka transactions / idempotent producer alone | Idempotency on the broker side | Doesn't bridge the DB↔Kafka boundary; the dual-write problem is unchanged | Doesn't address the actual risk |
| Outbox via logical decoding (read WAL) instead of polling | Lower lag; no polling load on DB | Adds a runtime dependency on logical-replication slot management; platform team supports logical decoding but with caveats | Acceptable as a future optimisation; defer until polling lag is shown to be a bottleneck |

## Consequences

- Positive:
  - QS-003 met: an accepted order's event is durably queued in the same transaction that persists the order. Crash recovery republishes from the outbox; nothing is lost.
  - QS-001 preserved: the API path does a single local DB commit; the slow Kafka publish is off the request path.
  - Pairs cleanly with ADR-0003: at-least-once delivery is fine because Fulfillment dedupes.
  - Outbox table is a useful audit/debug surface (you can see exactly what was queued and when it was published).
- Negative:
  - Extra moving part: the Outbox Relay process. **Must** run with ≥ 1 replica; running it at 0 replicas silently halts the event flow. Captured as AR-002, with PodDisruptionBudget and an alert.
  - Outbox lag is a new SLI; must be monitored (panel + alarm).
  - Storage growth on the outbox table; needs a published-row archive/cleanup job.
  - On a Postgres PITR restore, already-published outbox rows can be re-published — covered by Fulfillment dedupe (AR-005), but documented in the runbook.
- Follow-up work:
  - Outbox cleanup job (move rows older than N days to an archive partition or delete).
  - Outbox-lag dashboard and alarm (≥ 60 s warns; ≥ 5 min pages).
  - Decide later whether to migrate from polling to logical decoding once steady-state load is known.

## Links

- Related specs: `../building-block-view.md` (Outbox Relay block), `../runtime-view.md` (steps 3, 5, 6), `../deployment-view.md` (Outbox Relay node)
- Related plans: outbox cleanup job; lag-alarm config
- Related risks: AR-002 (relay zero-replica), AR-005 (PITR re-publish)
- Related scenarios: QS-001, QS-003 in `../quality-scenarios.md`
- Supersedes: —
- Superseded by: —
