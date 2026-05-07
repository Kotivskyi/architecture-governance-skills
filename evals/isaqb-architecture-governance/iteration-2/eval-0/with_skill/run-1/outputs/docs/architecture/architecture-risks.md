# Architecture Risks and Technical Debt

## Risks

| ID | Risk | Impact | Probability | Mitigation | Owner | Review trigger |
|----|------|--------|-------------|------------|-------|----------------|
| AR-001 | Inventory reservation lag exceeds QS-002 bounds during peak (e.g. consumer can't keep up with surge) | Customer sees "confirmed" much later than expected; over-selling risk if catalogue UI relies on stale stock | Medium | Partition count = 12 sized for 4× current peak; HPA on Fulfillment Consumer; load-test before each peak event; alarm on consumer lag per partition | Fulfillment lead | Before next forecasted peak (Black-Friday-class event) **or** consumer-lag alarm fires twice in a 7-day window |
| AR-002 | Outbox Relay misconfigured to zero replicas after a platform change | Orders look healthy but no events reach Fulfillment; silent SLO breach for QS-002/QS-003 | Low–Medium | PodDisruptionBudget; explicit alert on `relay.replicas < 1`; runbook step on every Orders deploy; CI check on Helm values | Orders lead | Any incident where outbox lag > 5 min **or** quarterly review |
| AR-003 | Warehouse API has no idempotency keys, so a duplicate consumer call double-reserves stock | Over-reserved inventory, customer-visible cancellations | Medium without mitigation; Low with dedupe table | Dedupe table in Fulfillment DB is load-bearing; insert-then-call pattern in saga; integration test asserts second delivery is no-op | Fulfillment lead | Any post-incident review involving duplicate reservation **or** when warehouse vendor changes API |
| AR-004 | Kafka topic schema change breaks consumer | Reservation pipeline halts; sagas stuck | Medium | Schema registry in backward-compatible mode for v1; producer-vs-consumer contract test in CI; documented v2 procedure for breaking changes | Orders + Fulfillment leads (joint) | Any consumer-side schema-error alert **or** before any change to the Avro schema |
| AR-005 | Postgres PITR restore re-publishes outbox rows already consumed | Without dedupe, double reservations and double notifications | Low (DR rare) | Dedupe table protects warehouse; documented post-restore runbook step to inform downstream consumers; idempotent notification sender | SRE | Next DR drill **or** any production restore |
| AR-006 | Cross-service tracing breaks (correlation id dropped at a hop) | Operator can't follow a single order through the system; QS-005 fails | Medium during initial rollout | Contract test in CI for correlation-id propagation; explicit propagation in Kafka headers; dashboard panel showing % of traces with all expected spans | Platform / observability | First post-launch sev-2 incident **or** at 30-day post-launch review |
| AR-007 | Strangler cut-over leaves residual traffic on the legacy monolith path | Two write-paths to the same business state, divergence in Orders DB schema | Medium | Cut-over plan with traffic-shift gates (1 % → 10 % → 50 % → 100 %); legacy path read-only after 50 %; decommission ticket scheduled | Orders lead + Eng manager | Cut-over to 100 % completed **or** 60 days after first traffic shift, whichever first |

## Technical Debt

| ID | Debt item | Reason accepted | Impact | Repayment plan | Owner |
|----|-----------|-----------------|--------|----------------|-------|
| TD-001 | Operational footprint (extra service, two topics, outbox relay, dedupe table, dead-letter topic) | Necessary cost of decoupling; cannot reduce while the warehouse API stays sync-only | More on-call surface, more dashboards, more runbooks than monolith | Revisit only if the warehouse vendor adds idempotency keys or async API; meanwhile keep ops cost down with shared platform tooling | SRE + both team leads |
| TD-002 | Cancellation / refund flow not yet designed across the split | Out of scope for first cut; placement is the priority | Cancellations currently still flow through the legacy path; growing pressure to migrate | ADR within the next quarter once placement is stable in production | Orders lead |
| TD-003 | Notification Service still consumes from a legacy bridge in addition to `fulfillment.status.v1` | Notification team capacity; cannot migrate in this change | Two paths to maintain temporarily; risk of duplicate notifications if not deduped | Notifications team to retire the legacy bridge once `fulfillment.status.v1` proven stable; tracked in their backlog | Notification lead |
| TD-004 | No multi-region strategy | Existing platform single-region; out of scope | Regional outage takes both Orders and Fulfillment down; same as today | Reassess once business demand for cross-region exists; not a near-term ask | Eng manager |
| TD-005 | Manual replay endpoint, not a self-service tool | Saved scope; admin endpoint sufficient for low volume | Operators need engineering on-call to replay sagas at scale | Build a self-service replay UI if dead-letter ingress rate grows beyond ~5/week | Fulfillment lead |

## Accepted Trade-Offs

| Trade-off | Benefit | Cost | Review date / trigger |
|-----------|---------|------|-----------------------|
| Eventual consistency between order acceptance and warehouse reservation (instead of synchronous, transactionally consistent reservation) | Order placement is fast and resilient to warehouse outages; QS-001 and QS-004 met | Customer-visible "confirmed" status may lag by seconds; over-selling possible if downstream UIs use stale stock data | Re-evaluate if customer-support tickets about "ordered but not confirmed" exceed 0.5 % of orders, **or** at 90-day post-launch review |
| At-least-once delivery (instead of exactly-once) | Simpler producer + broker config; lower latency; well-understood semantics | Consumer must dedupe; dedupe table is load-bearing for warehouse correctness | Re-evaluate if dedupe-related incidents occur, **or** when migrating off Kafka (none planned) |
| Per-order partition ordering (instead of global ordering) | High throughput at QS-001; trivial parallelism | No cross-order ordering guarantees; downstream consumers must not assume any | Re-evaluate if a future consumer needs cross-order ordering — that consumer must not be added to these topics |
| Async-only integration to Fulfillment (no synchronous "reserve before responding to customer") | QS-001 and QS-004; clean ownership boundary | Customers cannot be told at checkout that stock is locked; "accepted" ≠ "reserved" | Re-evaluate if business demands at-checkout reservation guarantee — that would require a new ADR superseding ADR-0002 |

## Review Log

| Date | Reviewer | Outcome |
|------|----------|---------|
| 2026-05-06 | Architecture working group | Initial creation; risks AR-001..AR-007 logged; trade-offs ratified; review triggers set |
