# Deployment View

> **Producer:** `isaqb-architecture-governance` skill
> (template: `deployment-view-template.md`).
> **Diagram:** Mermaid C4 Deployment, produced by `c4-architecture` skill,
> embedded inline.

## Diagram — C4 Deployment (Production)

```mermaid
C4Deployment
  title Deployment Diagram — Partner API Production

  Deployment_Node(partnerNet, "Partner network", "External")  {
    Container(partnerApp, "Partner Application", "Partner-controlled", "OAuth2 client_credentials")
  }

  Deployment_Node(cloud, "Cloud (single region, multi-AZ)", "AWS / equivalent") {
    Deployment_Node(publicEdge, "Public Edge", "AZ a/b/c") {
      Container(edgeLb, "Edge LB", "L7 LB / WAF", "TLS 1.3 termination")
    }

    Deployment_Node(k8s, "Kubernetes cluster", "EKS / GKE-equivalent") {
      Deployment_Node(partnerApiPod, "Partner API pod", "Deployment, HPA min=6, multi-AZ") {
        Container(partnerApiSvc, "Partner API container", "Kotlin", "Hot path")
        Container(auditSidecar, "Audit sidecar container", "Sidecar", "Drains local spool")
        ContainerDb(spool, "On-disk audit spool", "EBS-backed PVC, bounded 1 GB", "Local-only durability")
      }
      Deployment_Node(consumerPod, "Audit consumer pod", "Deployment, HPA min=2") {
        Container(auditConsumer, "Audit consumer", "Stream processor", "Idempotent sink")
      }
    }

    Deployment_Node(redisCluster, "Redis cluster", "Managed, multi-AZ") {
      ContainerDb(redis, "Redis", "Redis 7", "Token cache, buckets, idempotency keys")
    }

    Deployment_Node(kafka, "Kafka cluster", "Managed, multi-AZ") {
      ContainerQueue(topicActions, "partner.actions", "Kafka topic", "Hot stream")
      ContainerQueue(topicAudit, "partner.audit", "Kafka topic, compacted, long retention", "Canonical audit stream")
    }

    Deployment_Node(rds, "Audit DB", "Managed Postgres, multi-AZ") {
      ContainerDb(auditStore, "Audit Store", "Postgres", "Per-partner audit rows")
    }

    Deployment_Node(internalAdmin, "Internal Admin API deployment", "Existing platform") {
      Container(adminSvc, "Internal Admin API", "Existing", "mTLS endpoint")
    }
  }

  Deployment_Node(idpDeploy, "Identity Provider", "Managed / shared") {
    Container(idp, "IdP", "OAuth2", "Issues + introspects tokens")
  }

  Deployment_Node(secrets, "Secret store", "AWS Secrets Manager / Vault") {
    Container(workloadIdentity, "Workload identity", "Cert + secret rotation", "Issues mTLS client certs daily")
  }

  Rel(partnerApp, edgeLb, "HTTPS")
  Rel(edgeLb, partnerApiSvc, "Mesh-internal HTTP/2")
  Rel(partnerApiSvc, redis, "Redis protocol, TLS")
  Rel(partnerApiSvc, idp, "HTTPS introspection")
  Rel(partnerApiSvc, adminSvc, "mTLS")
  Rel(partnerApiSvc, spool, "FS append")
  Rel(auditSidecar, spool, "FS read + truncate")
  Rel(auditSidecar, topicActions, "Kafka producer")
  Rel(auditConsumer, topicActions, "Kafka consumer")
  Rel(auditConsumer, auditStore, "JDBC")
  Rel(auditConsumer, topicAudit, "Kafka producer")
  Rel(partnerApiSvc, workloadIdentity, "Fetches mTLS client cert")
```

## Environments

| Environment | Purpose | Runtime / platform | Owner |
|-------------|---------|--------------------|-------|
| `dev` | Engineer self-service | Kubernetes, single AZ, in-cluster Redis/Kafka | Partner API team |
| `staging` | Partner integration testing, load tests | Kubernetes, multi-AZ, managed Redis/Kafka | Partner API team |
| `prod` | Production, single region multi-AZ | Kubernetes, multi-AZ, managed Redis/Kafka, managed Postgres | Partner API team / SRE |

## Deployment Nodes

| Node | Runs | Dependencies | Scaling / availability note |
|------|------|--------------|-----------------------------|
| Edge LB | TLS termination, WAF, routing | Kubernetes ingress | Multi-AZ; managed |
| Partner API pod | Partner API container + audit sidecar + on-disk spool PVC | Redis, IdP, Internal Admin API, Kafka | HPA min 6 across 3 AZ; PodDisruptionBudget = 50% |
| Audit consumer pod | Audit consumer | Kafka, Audit Store | HPA min 2; consumer-group lag-driven scaling |
| Redis cluster | Token cache, rate-limit buckets, idempotency keys | — | Managed multi-AZ; failover < 30 s |
| Kafka cluster | `partner.actions` (3-way replicated, 7 d retention), `partner.audit` (compacted, 7 y retention) | — | Managed multi-AZ |
| Audit DB | Audit store | — | Managed Postgres, multi-AZ |
| Internal Admin API | Existing platform | — | Owned by platform team |
| IdP | Token issuance + introspection | — | Managed / shared |
| Secret store | mTLS client cert + secret rotation | — | Managed |

## Configuration and Operations

- **Configuration sources:** environment-tiered config in cluster
  ConfigMaps; secrets only in Secret Store. **No secrets in Git.**
- **Operational constraints:**
  - On-disk audit spool PVC must be retained on pod termination
    (`persistentVolumeReclaimPolicy: Retain` for audit spools).
  - Audit consumer is the only writer to `partner.audit`.
  - Redis is **not** a system of record; full-cluster loss is a
    degraded mode with documented behaviour (`ADR-0002`).
- **Backup / restore assumptions:**
  - Audit Store: managed daily snapshots, PITR.
  - Kafka topics: 3-way replicated; restore from replicas, not
    backup, unless full-cluster loss.
  - Redis: not backed up (rebuilt from live traffic).
- **Monitoring assumptions:**
  - Hot-path latency p50/p95/p99 per endpoint.
  - Spool size per pod; alert on > 50% bound.
  - Consumer-group lag for the audit consumer.
  - Token-introspection cache hit ratio (target ≥ 99%).
  - mTLS handshake failures (security signal — also feeds the threat
    model T-7 detection).

## Deployment Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Single-region deployment | Region outage = partner edge down | Accepted in v1; documented as `AR-001` with re-evaluation trigger |
| Workload identity / cert rotation glitch breaks mTLS | Partner API → Internal Admin API outage | Cert TTL > rotation cadence × 2; pre-rotation drill in staging |
| Audit spool PVC loss with unflushed records | Audit loss of in-flight records | PVC `Retain` policy + write-then-ack semantics; documented as `AR-004` |
| Kafka compaction misconfigured for `partner.audit` | Audit loss | Topic config code-reviewed and pinned via Terraform; alert on retention drift |
