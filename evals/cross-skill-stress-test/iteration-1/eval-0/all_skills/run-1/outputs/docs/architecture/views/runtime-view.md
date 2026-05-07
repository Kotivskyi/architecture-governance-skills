# Runtime View

> **Producer:** `isaqb-architecture-governance` skill
> (template: `runtime-view-template.md`).
> **Diagram:** Mermaid C4 Dynamic, produced by `c4-architecture` skill,
> embedded inline.

## Runtime Scenario — Partner mutating call (happy path)

- Scenario name: Partner mutating call (`POST /v1/admin/<resource>/<action>`)
- Trigger: Partner application calls Partner API with valid bearer
  token, fresh `Idempotency-Key`, and a payload within rate-limit
  budget.
- Primary actors / systems: Partner App, Partner API service, Redis,
  IdP, Internal Admin API, audit sidecar, Kafka
- Expected outcome: Internal admin op executed, response returned to
  partner with rate-limit headers; audit envelope durably spooled and
  asynchronously published to `partner.actions`.

## Diagram — C4 Dynamic (numbered request flow)

```mermaid
C4Dynamic
  title Dynamic — Partner mutating call

  Person_Ext(partnerApp, "Partner Application")

  Container(edgeLb, "Edge LB", "L7 LB", "TLS termination")
  Container(partnerApiSvc, "Partner API service", "Kotlin", "Hot path")
  ContainerDb(redis, "Redis", "Redis", "Tokens, buckets, idempotency")
  System_Ext(idp, "IdP", "Token introspection")
  System_Ext(internalAdmin, "Internal Admin API", "mTLS")
  Container(auditSidecar, "Audit sidecar", "Sidecar", "Drains spool")
  ContainerQueue(topicActions, "partner.actions", "Kafka topic")

  Rel(partnerApp, edgeLb, "1. POST /v1/admin/...", "HTTPS, Bearer")
  Rel(edgeLb, partnerApiSvc, "2. Forward", "HTTP/2 mesh")
  Rel(partnerApiSvc, redis, "3. Introspection cache lookup", "Redis")
  Rel(partnerApiSvc, idp, "3a. (cache miss only) Introspect", "HTTPS")
  Rel(partnerApiSvc, redis, "4. Rate-limit INCR + EXPIRE", "Redis")
  Rel(partnerApiSvc, redis, "5. Idempotency-Key lookup", "Redis")
  Rel(partnerApiSvc, internalAdmin, "6. Invoke admin op", "mTLS")
  Rel(partnerApiSvc, auditSidecar, "7. Append envelope to local spool", "Filesystem")
  Rel(auditSidecar, topicActions, "8. (async) Publish", "Kafka producer")
  Rel(partnerApiSvc, partnerApp, "9. 200 OK + rate-limit headers", "HTTPS")
```

## Interaction Flow

| Step | Actor / component | Action | Data exchanged |
|------|-------------------|--------|----------------|
| 1 | Partner App → Edge LB | HTTPS POST with Bearer token, Idempotency-Key, payload | TLS 1.3 |
| 2 | Edge LB → Partner API service | Forward decrypted request | HTTP/2 mesh |
| 3 | Partner API → Redis | Token introspection cache lookup | Cache key = SHA256(token) |
| 3a | Partner API → IdP (only on miss) | Token introspection | OAuth2 introspection JSON |
| 4 | Partner API → Redis | Token-bucket `INCR` + `EXPIRE` per `client_id` | Bucket key, TTL |
| 5 | Partner API → Redis | Idempotency-Key lookup; replay if hit | Key hash |
| 6 | Partner API → Internal Admin API | mTLS request to admin op | JSON payload |
| 7 | Partner API → local spool (audit sidecar) | Append audit envelope (no PII) | JSON envelope |
| 8 | Audit sidecar → Kafka `partner.actions` | Async publish | Kafka record |
| 9 | Partner API → Partner App | 200 OK + rate-limit headers | JSON response |

Hot-path latency budget (p99 < 80 ms) covers steps 1–6 and 9. Step 7
is on-pod append (~1 ms). Step 8 is off the hot path.

## Failure and Recovery Paths

| Failure | Detection | Recovery | User-visible impact |
|---------|-----------|----------|---------------------|
| Bearer token invalid / expired | IdP returns inactive on miss; cache poisons negative result for short TTL | 401 Unauthorized | 401 to partner; no internal admin call |
| Rate-limit exceeded | Token bucket would underflow | 429 with `Retry-After` and rate-limit headers; **no internal admin call** | 429 to partner |
| Redis unreachable (introspection / bucket / idempotency) | Connection error + circuit breaker | Fail closed → 503 (`ADR-0002`) | 503 to partner; protects internal admin API from unbounded traffic |
| Internal Admin API failure (5xx / timeout) | HTTP status / timeout | Surface as 502/504 with `request_id`; do **not** retry mutating ops automatically | Partner sees 5xx; idempotency key allows safe partner-side retry |
| mTLS handshake failure | TLS error | 502 + alert; rotate cert via workload identity | 502 to partner; security event logged |
| Audit sidecar drain stuck (Kafka unreachable) | Spool size growth alarm | Spool grows to bound; before bound, **stop accepting state-changing requests** (503 on POST, 200 on GET) (`ADR-0003`) | Reads keep working; writes refused before audit loss |
| Audit consumer lag | Consumer-group lag metric | Auto-scale consumers; idempotent sink → safe replay | None visible to partner |

## Quality Attributes Exercised

- **Performance:** `QS-001` (p99 < 80 ms hot path).
- **Reliability:** `QS-003` (zero audit loss), `QS-004` (99.95%
  availability of partner edge).
- **Performance/fairness:** `QS-002` (per-partner rate-limit fairness).
- **Security — confidentiality:** `S-02` (mTLS confidentiality on
  internal hop).
- **Security — non-repudiation:** `S-03` (audit non-repudiation).
- **Security — authenticity:** `S-01` (OAuth2 client_credentials
  authenticity).
- **Maintainability:** filter-chain composition keeps the hot path
  inspectable; each filter has a documented degrade mode.
- **Other (operability):** every external dependency has an explicit
  failure path documented above; no "happy path only" runbook.
