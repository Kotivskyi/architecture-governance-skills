# Partner API — System Design (HelloInterview 4-stage framework)

> **Producer:** `system-design` skill. This document captures the upstream
> design reasoning (Requirements, Core Entities, API, High-Level Design,
> Deep Dives) that the iSAQB and secure-architecture artefacts then
> formalise. It is the **single source of truth for the design rationale**.
> Downstream views/ADRs reference scenario IDs, building-block names, and
> NFR numbers from here. They do not re-derive them.

- **System / feature:** Partner API (public-facing, partner-integration capability)
- **Date:** 2026-05-06
- **Author:** Architecture
- **Stage:** Pre-implementation, v1 surface

## Stage 1 — Requirements

### Functional (prioritized)

1. Authenticated partners can invoke a curated subset of internal admin
   operations over HTTPS (read + a small set of state-changing commands,
   to be enumerated in the API contract).
2. Every partner action is recorded to a per-partner audit trail
   asynchronously via Kafka (`partner.actions` → `partner.audit`).
3. Per-partner rate limits are enforced at the edge before any internal
   call is made.

### Non-functional (quantified)

| ID seed | NFR | Number |
|---------|-----|--------|
| latency | p99 added by the partner edge | < 80 ms |
| availability | Partner API monthly availability | 99.95% (≤ ~22 min/month) |
| audit-retention | Audit retention | full retention, no drop on hot path |
| audit-degrade | Graceful degradation if audit pipeline is down | API stays up; audit buffered, never lost |
| privacy | PII surface in v1 | none |

CAP positioning: **AP for the audit pipeline** (we keep serving, buffer
audit), **CP for authentication and rate-limit decisions** (we do not
serve a partner if we cannot authenticate or budget them).

These NFRs are formalised as quality scenarios in
`docs/architecture/quality-scenarios.md` (`QS-001..QS-005`) and
`docs/security/security-quality-scenarios.md` (`S-01..S-04`). The split
rule is in `COMPOSITION.md`.

## Stage 2 — Core Entities

| Entity | Purpose |
|--------|---------|
| `Partner` | The OAuth2 client; owns rate-limit budget and audit stream |
| `PartnerCredential` | OAuth2 `client_id` + `client_secret` (hashed, in IdP) |
| `AccessToken` | Short-lived bearer token from client_credentials flow |
| `PartnerAction` | One curated admin op invocation; primary audit unit |
| `RateLimitBucket` | Per-partner token-bucket counter (Redis) |

The full entity model lives here; the iSAQB Building-Block View
references these names rather than redefining them.

## Stage 3 — API design

- **Style:** REST/JSON over HTTPS, versioned (`/v1`).
- **Auth:** OAuth2 `client_credentials` grant. Bearer tokens, short TTL
  (≤ 15 min), opaque (introspection at edge). Identity comes **only**
  from the verified token, never from request body.
- **Idempotency:** All non-GET endpoints accept `Idempotency-Key` header;
  edge stores key→response for 24 h in Redis (cache-aside).
- **Rate limit headers:** `X-RateLimit-Limit`, `X-RateLimit-Remaining`,
  `X-RateLimit-Reset` on every response.
- **Endpoints (illustrative; full enumeration is the API contract):**
  - `POST /v1/oauth/token` — token endpoint (delegated to IdP)
  - `GET  /v1/admin/<resource>` — curated read
  - `POST /v1/admin/<resource>/<action>` — curated state-change
  - `GET  /v1/audit/me?cursor=…` — partner reads their own audit trail

## Stage 4 — Data flow

Pipeline-shaped for the audit path (the partner-action processing path
is request/response, no separate diagram needed).

```
1. Partner → Partner API (HTTPS + bearer token)
2. Partner API → IdP introspection (cache, 60 s)
3. Partner API → Redis (rate-limit bucket; INCR + EX)
4. Partner API → Internal Admin API (mTLS)
5. Partner API → Kafka topic partner.actions (fire-and-forget; local
   spool buffer if Kafka unreachable)
6. Audit Consumer reads partner.actions → enriches → writes to
   partner.audit (compacted, long retention) + audit store
7. Partner API → Partner (response)
```

Steps 1–4 and 7 are the **hot path** (counted in the < 80 ms p99).
Steps 5–6 are async and excluded from the p99 measure.

## Stage 5 — High-Level Design

The boxes-and-arrows view is rendered as a **C4 Container diagram**
(produced by the `c4-architecture` skill) and lives, with narrative
context, in `docs/architecture/views/building-block-view.md`. The
iSAQB Building-Block View is the canonical structural document; this
section names the rationale.

Walking the API endpoint by endpoint:

- **`POST /v1/admin/<resource>/<action>`**
  1. Partner edge load balancer terminates TLS, forwards to Partner
     API pod.
  2. Token validated (introspection cache).
  3. Rate-limit check (Redis token bucket).
  4. Mutating call to Internal Admin API over mTLS (cert from
     workload identity; rotated daily).
  5. Audit envelope (no PII) appended to local spool, flushed to
     Kafka `partner.actions`.
  6. Response returned to partner with rate-limit headers.

The exact step-by-step interaction is captured as a numbered C4 Dynamic
diagram in `docs/architecture/views/runtime-view.md`.

## Stage 6 — Deep dives

Each deep dive is anchored to one or more NFR scenarios.

### DD-1 — How do we hold p99 < 80 ms at the edge? (`QS-001`)

Budget breakdown for one mutating request, hot path:

| Step | Budget | Notes |
|------|--------|-------|
| TLS terminate + LB | ≤ 5 ms | Layer-7 LB in same VPC |
| Token introspect (cache hit) | ≤ 1 ms | Redis lookup |
| Rate-limit check | ≤ 1 ms | Redis `INCR` + `EX` |
| Internal admin mTLS hop | ≤ 60 ms | dominant; same region |
| Audit append (local spool, async) | ≤ 1 ms | not on critical path |
| Serialization + return | ≤ 5 ms | |
| **Sum** | **~73 ms** | leaves ~7 ms headroom |

Token introspection cache is **per-token** with 60 s TTL; token TTL is
short, so cache invalidation is naturally bounded by token lifetime.
Cache miss cost is the IdP RTT and is excluded from the steady-state
p99 by setting cache hit ratio target ≥ 99% (verified by metric).

Trade-off: caching introspection weakens immediate-revocation
semantics. Documented as `ADR-0001`.

### DD-2 — How is per-partner rate limiting enforced? (`QS-002`)

Token-bucket per `client_id` in Redis. Algorithm: `INCR <bucket-key>`
with `EXPIRE` on first increment per window. Decision: **reject at the
edge with HTTP 429** before any mTLS call to the internal admin API
(saves blast radius and downstream cost).

- Storage: a single Redis cluster shared across Partner API pods.
- Sharding: by `client_id` (high cardinality, low skew per partner).
- Failure mode: if Redis is unreachable, fail **closed** (return 503)
  rather than fail open and let a partner overload the internal admin
  API. Documented as `ADR-0002`.

### DD-3 — Graceful degradation if the audit pipeline is down (`QS-003`, `QS-004`)

The audit pipeline must not block partner traffic, but no audit
events may be lost.

Pattern (see `system-design/patterns/long-running-tasks.md` for the
underlying idea):

1. Partner API writes the audit envelope to a **local on-disk spool**
   on the pod (bounded size, e.g. 1 GB; oldest-wins eviction is
   **forbidden**).
2. A sidecar drains the spool to Kafka `partner.actions`.
3. If Kafka is unreachable, spool grows; if it approaches the bound,
   the pod **stops accepting state-changing requests** (returns 503;
   reads continue). This converts an audit-pipeline outage into a
   bounded write outage rather than silent audit loss.
4. The audit consumer is idempotent on `(partner_id, action_id)` —
   replaying the spool is safe.

Documented as `ADR-0003` (general degradation pattern) and
`S-ADR-003` (audit integrity, non-repudiation; security framing).

### DD-4 — Why mTLS on the internal hop, not just bearer tokens?

Trust boundary between partner edge and internal admin API. The edge
is exposed to the public internet; we don't want the internal admin
API to trust a network-level path alone. mTLS gives us mutual proof of
identity at the transport layer, independent of any application-level
header rewriting that a future change might break.

Documented as `S-ADR-002`.

### DD-5 — Where does PII enter? (`S-01`)

In v1: nowhere. The curated subset of admin operations is deliberately
scoped to non-PII surfaces. This is a v1 constraint, recorded as a
risk (`AR-002`) because future expansion is likely. Re-evaluation is
mandatory when any new endpoint is added.

## Anti-pattern scan (HelloInterview)

Run against `system-design/reference/anti-pattern-checklist.md`:

- [x] NFRs quantified.
- [x] Auth from token, not body.
- [x] Rate-limit storage justified by measured/expected throughput.
- [x] Cache strategy documents key, structure, eviction, invalidation.
- [x] Queue (Kafka) not used to hide a permanent capacity problem;
      it's used for audit, an inherently async concern.
- [x] No long-held interactive DB locks.
- [x] No unjustified WebSockets.
- [x] Idempotent sink for the audit consumer.
- [x] Failure mode for each external dependency named explicitly.

## Cross-references

- iSAQB views (formal building-block / runtime / deployment):
  `docs/architecture/views/`
- C4 diagrams: embedded in those views; pointer files in
  `docs/architecture/diagrams/`
- General quality scenarios: `docs/architecture/quality-scenarios.md`
- Security quality scenarios: `docs/security/security-quality-scenarios.md`
- General ADRs: `docs/architecture/adr/0001..0003`
- Security ADRs (S-ADR): `docs/security/adr/S-ADR-001..003`
- Threat model: `docs/security/threat-model.md`
- Risks register: `docs/architecture/architecture-risks.md`
