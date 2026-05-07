# Building-Block View

> **Producer:** `isaqb-architecture-governance` skill
> (template: `building-block-view-template.md`).
> **Diagram:** Mermaid C4 Container, produced by `c4-architecture` skill,
> embedded inline (single source of truth — pointer file at
> `docs/architecture/diagrams/c4-containers.md`).

## Diagram — C4 Level 2 (Container)

```mermaid
C4Container
  title Container Diagram — Partner API

  Person_Ext(partnerApp, "Partner Application", "OAuth2 client_credentials")

  System_Ext(idp, "Identity Provider", "OAuth2 introspection")
  System_Ext(internalAdmin, "Internal Admin API", "Pre-existing admin platform")

  System_Boundary(partnerApiSystem, "Partner API system") {
    Container(edgeLb, "Edge Load Balancer", "L7 LB", "TLS termination, basic WAF, routing")
    Container(partnerApiSvc, "Partner API service", "JVM (Kotlin) / HTTP/JSON", "AuthN, rate limit, request routing, audit envelope")
    ContainerDb(rateLimitStore, "Rate-limit + idempotency store", "Redis", "Per-partner token buckets, idempotency keys, token introspection cache")
    Container(auditSidecar, "Audit spool drainer", "Sidecar process", "Drains local on-disk spool to Kafka; idempotent")
    Container(auditConsumer, "Audit consumer", "Stream processor", "Consumes partner.actions, writes to audit store, emits partner.audit")
    ContainerQueue(topicActions, "partner.actions", "Kafka topic", "Hot stream of partner action envelopes")
    ContainerQueue(topicAudit, "partner.audit", "Kafka topic (compacted, long retention)", "Canonical audit stream")
    ContainerDb(auditStore, "Audit Store", "Postgres / object store", "Long-retention partner audit data, queryable per-partner")
  }

  Rel(partnerApp, edgeLb, "HTTPS + Bearer token", "TLS 1.3")
  Rel(edgeLb, partnerApiSvc, "Forwards request", "HTTP/2 (mesh-internal)")
  Rel(partnerApiSvc, idp, "Introspects token (cached 60 s)", "HTTPS")
  Rel(partnerApiSvc, rateLimitStore, "INCR/EXPIRE bucket; idempotency key lookup", "Redis protocol")
  Rel(partnerApiSvc, internalAdmin, "Invokes admin op", "mTLS / HTTPS")
  Rel(partnerApiSvc, auditSidecar, "Writes envelope to local spool", "Filesystem")
  Rel(auditSidecar, topicActions, "Publishes", "Kafka producer")
  Rel(auditConsumer, topicActions, "Consumes", "Kafka consumer")
  Rel(auditConsumer, auditStore, "Writes audit row (idempotent on partner_id+action_id)", "JDBC")
  Rel(auditConsumer, topicAudit, "Publishes canonical audit event", "Kafka producer")
```

## Level 1 Overview

| Building block | Responsibility | Public interface | Owner |
|----------------|----------------|------------------|-------|
| Edge Load Balancer | TLS termination, basic WAF, routing | Public HTTPS endpoint | Platform/Edge |
| Partner API service | AuthN check, rate limit, request routing, audit envelope creation | HTTP/JSON, versioned `/v1` | Partner API team |
| Rate-limit + idempotency store (Redis) | Per-partner token bucket; idempotency-key cache; introspection cache | Redis protocol (internal) | Partner API team |
| Audit spool drainer (sidecar) | Drains on-disk audit spool to Kafka | None public; local FS + Kafka | Partner API team |
| Audit consumer | Consumes `partner.actions`, writes audit store, emits `partner.audit` | Kafka producer/consumer | Partner API team |
| `partner.actions` topic | Hot, fire-and-forget stream of action envelopes | Kafka topic | Partner API team |
| `partner.audit` topic | Compacted, canonical audit stream (long retention) | Kafka topic | Partner API team |
| Audit Store | Per-partner queryable audit | Internal RPC for `GET /v1/audit/me` | Partner API team |

## Level 2 Details

| Parent | Child block | Responsibility | Key dependencies |
|--------|-------------|----------------|------------------|
| Partner API service | `AuthFilter` | Validate bearer; cache introspection result | IdP, Redis |
| Partner API service | `RateLimitFilter` | Token-bucket check per `client_id`; rejects pre-mTLS | Redis |
| Partner API service | `IdempotencyFilter` | Lookup/store `Idempotency-Key` → response | Redis |
| Partner API service | `AdminClient` | mTLS HTTP client to internal admin API | Internal admin API, workload identity |
| Partner API service | `AuditEnvelopeWriter` | Append envelope to local spool (no PII) | Local FS, audit sidecar |
| Audit consumer | `EnrichStage` | Augment envelope with metadata (no PII) | — |
| Audit consumer | `SinkStage` | Idempotent write to audit store; emit to `partner.audit` | Postgres, Kafka |

A C4 Component diagram for the Partner API service internals is **not
produced** in v1. Per `c4-architecture` guidance ("Context + Container
diagrams are sufficient for most teams"), components above are
documented in this table only. A component diagram becomes worthwhile
the first time we add a second non-trivial entry (e.g. partner-scoped
policy engine).

## Coupling and Cohesion Notes

- The Partner API service is a **single deployable** but composes
  separable filters; this keeps the hot path easy to reason about
  for the latency budget.
- Redis is used for **three** orthogonal concerns (rate limit,
  idempotency, introspection cache). All are bounded-size, TTL-keyed,
  and tolerant of full cache loss (degrade modes documented per
  concern). One Redis cluster, three keyspaces.
- Audit is the only place where state durability matters. The local
  spool + sidecar pattern keeps the hot path independent of Kafka
  availability without losing audit events.

## Architecture Decisions

| Decision | Affected block | ADR reference |
|----------|----------------|---------------|
| Cache token introspection at the edge (60 s) | Partner API service / Redis | `ADR-0001` |
| Token bucket in Redis, fail-closed on Redis outage | RateLimitFilter / Redis | `ADR-0002` |
| Local on-disk audit spool + Kafka sidecar | AuditEnvelopeWriter / spool drainer | `ADR-0003` |
| OAuth2 `client_credentials` only in v1 | AuthFilter | `S-ADR-001` |
| mTLS on Partner API → Internal Admin API | AdminClient | `S-ADR-002` |
| Idempotent audit consumer keyed by `(partner_id, action_id)` | Audit consumer | `S-ADR-003` |
