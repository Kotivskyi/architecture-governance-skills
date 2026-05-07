# Deployment View

## Diagram

```mermaid
C4Deployment
  title Deployment — Production (single region, Kubernetes)

  Deployment_Node(region, "Cloud region (existing)") {
    Deployment_Node(k8s, "Kubernetes cluster (shared platform)") {
      Deployment_Node(ns_orders, "Namespace: orders") {
        Container(orders_api_p, "Orders API", "Deployment, HPA min=3", "")
        Container(orders_relay_p, "Outbox Relay", "Deployment, replicas=2 (active/active with row-lock claim)", "")
      }
      Deployment_Node(ns_ful, "Namespace: fulfillment") {
        Container(ful_consumer_p, "Fulfillment Consumer", "Deployment, replicas=N (≥ partition count)", "")
        Container(ful_api_p, "Fulfillment API", "Deployment, HPA min=2", "")
      }
      Deployment_Node(ns_obs, "Namespace: observability (existing)") {
        Container(otel, "OTel collector + metrics/log pipeline", "Existing platform service", "")
      }
    }
    Deployment_Node(rds, "Managed Postgres (existing)") {
      ContainerDb(orders_db_p, "orders_db", "Postgres 15", "Owned by Orders team")
      ContainerDb(ful_db_p, "fulfillment_db", "Postgres 15", "Owned by Fulfillment team")
    }
    Deployment_Node(kafka, "Managed Kafka cluster (existing)") {
      ContainerQueue(topic_accepted_p, "orders.accepted.v1", "12 partitions, RF=3, retention=7d", "")
      ContainerQueue(topic_status_p, "fulfillment.status.v1", "12 partitions, RF=3, retention=7d", "")
      ContainerQueue(dlq_p, "fulfillment.deadletter.v1", "3 partitions, RF=3, retention=30d", "")
    }
    Deployment_Node(ext, "External (outside our cluster)") {
      System_Ext(warehouse_p, "Warehouse System", "Vendor SaaS, HTTPS")
      System_Ext(payments_p, "Payment Gateway", "Existing vendor")
    }
  }

  Rel(orders_api_p, orders_db_p, "SQL", "TLS")
  Rel(orders_relay_p, orders_db_p, "SQL", "TLS")
  Rel(orders_relay_p, topic_accepted_p, "Produce", "Kafka mTLS")
  Rel(ful_consumer_p, topic_accepted_p, "Consume", "Kafka mTLS")
  Rel(ful_consumer_p, ful_db_p, "SQL", "TLS")
  Rel(ful_consumer_p, warehouse_p, "HTTPS", "")
  Rel(ful_consumer_p, topic_status_p, "Produce", "Kafka mTLS")
  Rel(ful_consumer_p, dlq_p, "Produce on max-retry exceeded", "Kafka mTLS")
  Rel(orders_api_p, payments_p, "HTTPS", "")
```

## Environments

| Environment | Purpose | Runtime / platform | Owner |
|-------------|---------|--------------------|-------|
| `dev` | Per-engineer ephemeral or shared dev; relaxed quotas | Existing k8s cluster (dev), shared dev Kafka, dev Postgres | Platform |
| `staging` | Pre-prod soak, contract tests, schema-registry compatibility tests | Existing k8s (staging), staging Kafka, staging Postgres | Platform |
| `prod` | Production traffic, single region | Existing k8s (prod), managed Kafka, managed Postgres | Platform / SRE |

## Deployment Nodes

| Node | Runs | Dependencies | Scaling / availability note |
|------|------|--------------|-----------------------------|
| `orders` namespace / Orders API pods | HTTP service | `orders_db`, Payment Gateway | HPA on CPU + RPS; min 3 replicas; PodDisruptionBudget = 1 unavailable; survive single-AZ loss |
| `orders` namespace / Outbox Relay pods | Background worker | `orders_db`, Kafka | 2 replicas with row-claim locking (SELECT … FOR UPDATE SKIP LOCKED) so two pods don't publish the same row; safe to run more, never fewer than 1 |
| `fulfillment` namespace / Fulfillment Consumer pods | Kafka consumer | Kafka, `fulfillment_db`, Warehouse | Replicas ≥ partition count (12) for full parallelism; rolling restarts must respect consumer-group rebalance budget |
| `fulfillment` namespace / Fulfillment API pods | Read API + admin endpoints | `fulfillment_db` | HPA min 2; admin replay endpoint protected by RBAC |
| Managed Postgres / `orders_db` | Orders + outbox tables | — | Multi-AZ, automated backups (existing platform default), PITR retention 7 days |
| Managed Postgres / `fulfillment_db` | Saga + dedupe + status | — | Multi-AZ, same backup policy |
| Managed Kafka / `orders.accepted.v1` | Cross-service event channel | — | 12 partitions, RF=3, min.insync.replicas=2, producer acks=all, retention 7 days |
| Managed Kafka / `fulfillment.status.v1` | Status fan-out | — | 12 partitions, RF=3, retention 7 days |
| Managed Kafka / `fulfillment.deadletter.v1` | Stuck reservations for human review | — | 3 partitions, retention 30 days; alarm on any non-zero ingest |
| External / Warehouse System | Vendor reservation API | Public internet egress | Out of our SLO control; rate-limit + circuit-breaker in Fulfillment Consumer |

## Configuration and Operations

- Configuration sources: existing platform conventions — Helm values per environment, secrets in the platform vault, Kafka credentials issued by platform mTLS automation, schema-registry URLs per environment.
- Operational constraints:
  - Outbox Relay must run in **at least one** replica at all times (otherwise events accumulate and QS-002/QS-003 SLOs breach).
  - Fulfillment Consumer rolling deploys must keep total replicas ≥ partition count where possible to avoid a single consumer holding all partitions during a restart.
  - Schema changes to either Kafka topic must go through the registry's **backward-compatible** mode for `v1`. Breaking changes require a `v2` topic and a migration plan.
  - The dead-letter topic must be alarmed on any message; it is the operator-intervention channel for stuck sagas.
- Backup / restore assumptions:
  - Postgres PITR (existing platform default) is sufficient. Restoring Orders DB also restores the outbox, so on restore we may re-publish events that consumers already processed — Fulfillment dedupe protects against re-reservation. Document this in the runbook.
  - Kafka retention is **not** a backup. We rely on Postgres outbox + saga state for durability, never on topic replay alone.
- Monitoring assumptions: existing OTel pipeline. New SLI dashboards: outbox lag, consumer lag per partition, saga-state distribution, dead-letter ingress rate, warehouse-API error rate / latency, end-to-end "accepted → reserved" time histogram (validates QS-002).

## Deployment Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Kafka cluster outage | Reservation pipeline halts; Orders keeps accepting (degraded) | Producer is the Outbox Relay, not the API; orders accumulate in outbox safely. Alarm on outbox lag and consumer lag. |
| Schema drift between producer and consumer | Consumer halts, reservations stall | Schema registry in compatibility mode; CI contract test runs producer-payload against consumer schema in staging |
| Warehouse vendor outage | Sagas stay in `RESERVING`, retries pile up | Circuit breaker; bounded retry; dead-letter on max retries; status visible to customer service via Fulfillment API |
| Outbox Relay deployed with zero replicas (operator error) | Silent stop of event flow; orders look fine but Fulfillment hears nothing | PodDisruptionBudget + alert on `replicas < 1`; runbook check on every Orders deploy |
| Postgres restore re-publishes already-processed events | Without dedupe, double reservations | Dedupe table is load-bearing — covered in runbook and in ADR-0003 Consequences |
| Cross-namespace network policy blocks Kafka mTLS after a platform change | Producer/consumer can't connect | Mesh policy regression tests in staging; alert on auth-error rate |
