# Quality Scenarios

Scenarios are concrete, measurable expressions of the quality
priorities in `architecture-vision.md`. Every ADR and view in this
folder cross-links to these IDs.

## Scenario Catalogue

| ID | Quality attribute | Stimulus | Environment | Response | Measure |
|----|-------------------|----------|-------------|----------|---------|
| QS-001 | Consistency (bounded eventual) | An order is accepted by Orders. | Production, normal operation, Kafka and WMS healthy. | The order's inventory is reserved (or the order is rejected for stock reasons) and the order's status reflects the outcome. | 99 % of accepted orders reach a terminal reservation state (Reserved or Rejected) within **30 seconds**; 99.9 % within **2 minutes**. End-to-end consistency lag is exposed as a metric and alerted at the 30-second threshold over a 5-minute window. |
| QS-002 | Availability of order intake | Fulfillment service or WMS is unavailable for up to 1 hour. | Production, partial degradation. Kafka itself is healthy. | Orders continues to accept new orders, persists them, and writes outbox rows. No customer-visible failure on `POST /orders`. | `POST /orders` success rate stays >= 99.5 % during the degradation window. Order acceptance does **not** depend on Fulfillment / WMS health. Reservation latency (QS-001) is allowed to breach during this window, but order intake is not. |
| QS-003 | Reliability — no order loss | An order is accepted (HTTP `201` returned to the client). | Production, including normal pod restarts, broker failovers, consumer rebalances. | Exactly one fulfillment outcome (Reserved, Rejected, or RESERVATION_FAILED-with-DLQ) is eventually produced for that order. | Zero orders accepted by Orders without a corresponding terminal fulfillment state, measured over a rolling 30-day window. Duplicate event deliveries are tolerated by Fulfillment idempotency and do not produce duplicate WMS reservations (verified by integration test against WMS sandbox). |
| QS-004 | Performance — order intake latency | An API client submits a valid order. | Production, peak hour, healthy dependencies. | Orders validates, persists, writes outbox row, and returns `201 Created`. | p50 < 80 ms, p95 < 200 ms, p99 < 300 ms for `POST /orders`, measured at the service ingress. |
| QS-005 | Operability — Kafka pipeline observability | Consumer lag begins to grow on `orders.events.v1` (Fulfillment consumer group) or DLQ depth becomes non-zero. | Production. | An on-call engineer is alerted within 5 minutes; lag and DLQ depth are visible on a default dashboard linked from the runbook. | Alerts fire when consumer lag > 5 minutes wall-clock for > 5 consecutive minutes, or when DLQ depth > 0 for > 1 minute. Mean time to detection ≤ 5 minutes; runbook contains documented remediation steps. |

## Prioritisation

| Scenario | Priority | Rationale |
|----------|----------|-----------|
| QS-001 | High | Directly addresses the team's stated concern. The whole consistency model is judged against this. |
| QS-002 | High | The availability isolation is the primary business reason to split the monolith. If we lose this, the split is not justified. |
| QS-003 | High | An accepted order that never reaches fulfillment is the worst customer outcome possible; non-negotiable. |
| QS-004 | Medium | Intake latency matters but is not the bottleneck today; we accept slightly higher latency from the outbox transaction in return for QS-003. |
| QS-005 | Medium | Without observability the other High scenarios cannot be validated in production; must exist before cutover, but the scenario itself is a means, not an end. |

## Validation Approach

| Scenario | Verification method | Evidence path |
|----------|---------------------|---------------|
| QS-001 | Continuous metric in production: time from `OrderPlaced` produce timestamp to `OrderReserved` / `OrderRejected` produce timestamp, exposed as a histogram. Pre-cutover: load test in staging against WMS sandbox. | SLO dashboard `orders/consistency-lag`; load-test report attached to cutover plan. |
| QS-002 | Game-day in staging: kill Fulfillment deployment and the WMS sandbox endpoint for 60 minutes; observe `POST /orders` success rate. Repeat quarterly. | Game-day report; SLO dashboard `orders/intake-availability`. |
| QS-003 | Integration test that injects pod kills, broker failover, and duplicate deliveries; reconciliation job in production that compares accepted-order count vs terminal-fulfillment-state count daily. | CI test suite `tests/reliability/`; reconciliation report `ops/reports/order-fulfillment-recon-*`. |
| QS-004 | Existing API latency SLO (already measured today on the monolith); verified post-cutover. | SLO dashboard `orders/api-latency`. |
| QS-005 | Verified by the dashboard / alert configuration itself; tested by injecting lag in staging and confirming the alert fires within target. | Dashboard `orders/kafka-pipeline`; alert config in IaC. |

## Trade-Offs

- QS-001 (bounded eventual consistency) intentionally weakens the read-your-write guarantee that the legacy monolith offered (where order acceptance and reservation happened in one DB transaction). This is the explicit cost of QS-002 (availability isolation). Recorded as an accepted trade-off in `architecture-risks.md`.
- QS-004 latency budget includes the outbox-table write, which is a small overhead vs writing to Kafka directly. We accept this overhead because it eliminates the dual-write hazard between DB and Kafka — see ADR-0003.
- QS-005 alert thresholds (5-minute lag) are coupled to the QS-001 30-second target with a deliberate buffer. If QS-001 is tightened in future, QS-005 thresholds must be re-derived; this dependency is called out so it is not forgotten.
