# Quality Scenarios

## Scenario Catalogue

| ID | Quality attribute | Stimulus | Environment | Response | Measure |
|----|-------------------|----------|-------------|----------|---------|
| QS-001 | Performance (order-placement latency) | 1000 concurrent customers submit checkout via Storefront → Orders API | Production, peak hour, Kafka and warehouse healthy | Order accepted, persisted, outbox row written, response returned | p95 < 400 ms, p99 < 800 ms, error rate < 0.1 %; warehouse latency excluded from this path |
| QS-002 | Consistency (inventory reservation timeliness) | Order accepted by Orders API | Production, all dependencies healthy | Warehouse reservation completes and Fulfillment publishes `ReservationConfirmed` | 95 % of orders reserved within 2 s of acceptance; 99.9 % within 30 s; 100 % within 5 min (excluding business-failure outcomes like out-of-stock) |
| QS-003 | Durability (no order loss across the split) | Orders API returns 201 to Storefront | Any environment, including Kafka/Fulfillment/warehouse outage | The corresponding `OrderAccepted` event is eventually delivered to Kafka with no manual intervention | Zero accepted orders un-published over any 30-day window; outbox lag p99 < 5 s under normal ops, < 10 min during a 1-hour Kafka outage |
| QS-004 | Availability (Orders independence) | Fulfillment, Kafka, or warehouse fully unavailable | Production | Orders API continues to accept orders; outbox accumulates safely | Orders API success rate ≥ 99.9 % during any single-dependency outage of up to 1 hour; no shared SLO with Fulfillment |
| QS-005 | Observability of cross-service flow | Operator investigates a customer complaint citing `order_id` | Any environment | Trace shows every step from `POST /orders` through warehouse reservation and notification | 100 % of orders have a single `order_id` correlation id traversing all spans; saga state queryable in Fulfillment API within 1 s |
| QS-006 | Maintainability (independent deploys) | Orders or Fulfillment team merges and deploys a change to their service | Any environment | Other service is unaffected and requires no co-deploy | Zero shared release branches; topic schema changes follow registry compatibility rules; ≥ 90 % of deploys in a quarter touch only one of the two services |
| QS-007 | Recoverability (poison message / stuck saga) | A reservation request hits the warehouse retry ceiling | Production | Event is moved to the dead-letter topic; saga state = `STUCK`; on-call alerted | Dead-letter ingress alarms within 1 min; admin replay endpoint can re-drive the saga without code change; no orphaned saga rows after replay |

## Prioritisation

| Scenario | Priority | Rationale |
|----------|----------|-----------|
| QS-001 | High | Order-placement latency is conversion-critical and was the original motivator for moving the warehouse call off the synchronous path. |
| QS-002 | High | The team's stated worry: bound the inventory inconsistency window so the business can rely on it. |
| QS-003 | High | Losing accepted orders is unacceptable to the business and the original consistency concern; dictates the outbox pattern. |
| QS-004 | High | The whole point of the split is that Orders does not depend on Fulfillment availability. |
| QS-005 | Medium | Necessary for incident response across the boundary, but not a launch blocker. |
| QS-006 | Medium | Long-term maintainability driver; some violations acceptable in early weeks. |
| QS-007 | Medium | Manual operator intervention is acceptable for rare poison messages; must be possible, not necessarily fast. |

## Validation Approach

| Scenario | Verification method | Evidence path |
|----------|---------------------|---------------|
| QS-001 | k6 / Locust load test against staging Orders API at 1000 concurrent users; recorded latency histogram | Load-test report attached to release ticket; SLO dashboard panel in production |
| QS-002 | End-to-end trace histogram in production: time from `OrderAccepted` ingest to `ReservationConfirmed` publish; SLO panel + alert | Production observability dashboard `order-domain/e2e-reserve-latency` |
| QS-003 | (a) Chaos test in staging: kill Kafka brokers for 10 min while load is running; assert outbox drains and zero events lost. (b) Production SLI: `outbox.unpublished_age_seconds` panel + alert at > 60 s | Chaos-test report; production alert config |
| QS-004 | Chaos test in staging: scale Fulfillment to 0 replicas while Orders takes load; assert Orders SLO holds, outbox grows, and recovers when Fulfillment returns | Chaos-test report; production alert config |
| QS-005 | Trace inspection on a sampled `order_id`; correlation-id propagation contract test in CI | OTel dashboard; CI job |
| QS-006 | Quarterly review of release log; count of cross-service co-deploys; schema-registry compatibility report | Release log; registry CI report |
| QS-007 | Game-day exercise: inject a poisoned event in staging, walk through dead-letter handling and admin replay; document recovery time | Game-day report |

## Trade-Offs

- **Bounded eventual consistency, not transactional consistency.** QS-002 is a window, not a guarantee that reservation happens before the API returns. Accepted because the warehouse cannot be transactionally enrolled. See ADR-0003.
- **At-least-once delivery, not exactly-once.** Achieves QS-003 cheaply; we pay with a dedupe table in Fulfillment and with the load-bearing assumption that the dedupe table is durable. See ADR-0004.
- **Per-order ordering, not global ordering.** Partitioning by `order_id` gives ordering where it matters (one order's saga steps) but not across orders. Acceptable because no business rule depends on cross-order ordering.
- **QS-001 measure excludes warehouse latency by design.** That is the whole point of the split; do not let later changes accidentally re-introduce a synchronous warehouse call.
- **Operational footprint grows.** Two services + Kafka topics + outbox relay + dedupe table is more moving parts than the monolith. Accepted in exchange for QS-004 and QS-006; tracked as TD-001.
