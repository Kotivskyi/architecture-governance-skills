# Deployment View

## Environments

| Environment | Purpose | Runtime / platform | Owner |
|-------------|---------|--------------------|-------|
| `dev` | Developer integration; ephemeral data | Shared Kubernetes cluster, shared Kafka cluster (dev tier), Postgres per service (small) | Order Service team |
| `staging` | Pre-prod integration with WMS sandbox; load testing target for QS scenarios | Kubernetes (staging), Kafka (staging tier), Postgres (staging) | Order Service team |
| `prod` | Production order intake and fulfillment | Kubernetes (prod), Kafka (prod tier, 3+ brokers, replication factor 3), Postgres (prod, HA) | Order Service team + Platform / SRE |

## Deployment Nodes

| Node | Runs | Dependencies | Scaling / availability note |
|------|------|--------------|-----------------------------|
| `orders-api` (Deployment) | Orders HTTP API + outbox writer (in-process) | Orders Postgres | Horizontally scaled; stateless. Min 3 replicas in prod for availability. |
| `orders-outbox-publisher` (Deployment) | Background outbox-to-Kafka publisher | Orders Postgres, Kafka | Single active instance per partition of work via leader election (or a small fixed pool with row-level locking). Restart-safe. |
| `orders-status-consumer` (Deployment) | Consumer of `fulfillment.events.v1` for the read model | Kafka, Orders Postgres | One consumer per topic partition; horizontally scaled up to partition count. |
| `fulfillment-consumer` (Deployment) | Kafka consumer for `orders.events.v1` + reservation orchestrator | Kafka, Fulfillment Postgres, WMS network egress | Scaled to topic partition count. WMS rate limit is the practical ceiling — see AR-002. |
| `fulfillment-outcome-publisher` (Deployment) | Outbox publisher for `fulfillment.events.v1` | Fulfillment Postgres, Kafka | Same pattern as `orders-outbox-publisher`. |
| `orders-postgres` | System of record for orders + outbox table | — | HA primary + standby. Backup as today. Owned by Order Service team. |
| `fulfillment-postgres` | System of record for fulfillment state + idempotency + outbox | — | HA primary + standby. New cluster — provisioned as part of this change. |
| Kafka cluster (platform) | `orders.events.v1`, `fulfillment.events.v1`, DLQ topics | — | Platform-managed; this team consumes capacity. Topic config (partitions, retention, replication) defined in IaC and reviewed at cutover. |

## Configuration and Operations

- **Configuration sources:**
  - Service config via the platform's standard config service (env-specific overlays).
  - Kafka topic config (partitions, retention, replication) defined in IaC alongside the service repos and reviewed by Platform at PR time.
  - WMS endpoint, credentials, and timeouts come from the platform secrets store; rotated on the platform's standard cadence.
- **Operational constraints:**
  - Kafka topics for this domain require `min.insync.replicas >= 2` and producer `acks=all` to satisfy QS-003.
  - Consumer groups are named `orders.<service>.<purpose>` for ownership clarity in lag dashboards.
  - WMS calls are bounded by an outbound timeout (e.g. 5 s) and a circuit breaker; the values are in service config, not hard-coded, so they can be tuned without redeploy.
  - **No cross-service DB access** — enforced by network policy and by separate DB credentials per service.
- **Backup / restore assumptions:**
  - Each Postgres cluster is backed up independently. The outbox tables are part of the regular backup; restoring a service restores its outbox state.
  - Kafka topic retention (default 7 days, see context-view open question) bounds replay capability for incident response.
- **Monitoring assumptions:**
  - Standard platform metrics: request rate / error / latency for Orders API; consumer lag for both consumer groups; outbox publisher backlog; WMS call latency / error rate / circuit-breaker state; DLQ message count.
  - SLO dashboards are built before cutover; without them QS-001, QS-002, QS-005 cannot be validated. This is a cutover gate.
  - Alerts: consumer lag > threshold (see QS-005), DLQ message count > 0, outbox backlog age > threshold, WMS error rate sustained > threshold.

## Deployment Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Kafka outage in prod | Order intake stays available (by design — ADR-0002), but reservation pipeline halts; outbox publisher backs up. | Multi-broker prod cluster (RF=3); outbox publisher backoff + alerting; documented runbook for prolonged outage including bound on customer impact. |
| Topic mis-configuration at creation (wrong partition count, wrong retention) | Hard to change later (repartitioning is disruptive); may break ordering guarantee. | Topic config in IaC, reviewed by Platform at PR; partition count chosen with explicit headroom; documented in this view. |
| Consumer group rebalance storms during deploys | Fulfillment latency spike; could breach QS-001 transiently. | Use cooperative-sticky rebalance assignor; rolling deploy with surge=1 per partition; document in runbook. |
| WMS unavailability cascading into Fulfillment back-pressure | Outbox / topic backlog grows; possible disk pressure on Fulfillment DB. | Bounded retry → DLQ; circuit breaker on WMS adapter; alert on DLQ depth and on Fulfillment DB outbox table size. Tracked as AR-002. |
| Schema drift between producer and consumer | Silent data loss or poison-pill messages. | Versioned topic name (`v1`); additive-only schema changes; CI test that consumer can decode last-N producer fixtures. Adopt schema registry as TD-001 repayment. |
| First-time Kafka operations for the team | Slow incident response; mis-tuned thresholds. | Pre-cutover runbook drills; on-call rotation includes Platform liaison for the first 30 days post-cutover. |
