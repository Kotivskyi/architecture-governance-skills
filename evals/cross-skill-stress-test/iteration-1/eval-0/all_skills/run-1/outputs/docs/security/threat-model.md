# Threat Model — Partner API

> **Producer:** `secure-architecture-governance` skill
> (template: `threat-model-template.md`).

## Scope

- System or feature: Partner API (v1)
- Owner: Security + Partner API team
- Date: 2026-05-06
- Reviewers: AppSec, Partner API tech lead, SRE
- Related S-ADRs: `S-ADR-001`, `S-ADR-002`, `S-ADR-003`

## Architecture Snapshot

- **Components in scope:** Edge LB, Partner API service, Redis
  (introspection / rate-limit / idempotency), Audit sidecar, Audit
  consumer, `partner.actions` and `partner.audit` Kafka topics,
  Audit Store, mTLS path to Internal Admin API.
- **External actors and systems:** Partner Application, Identity
  Provider (IdP), Internal Admin API.
- **Data classifications handled:**
  - **Internal** — partner action metadata (action name, partner_id,
    request_id, timestamps, status code, response size).
  - **Confidential** — OAuth2 access tokens (in transit + cache),
    mTLS client certificates, internal admin response bodies.
  - **Restricted** — none in v1 (no PII in v1 surface; this is an
    invariant — see `S-04`).

For the system snapshot diagram, see
`../architecture/views/context-view.md` and
`../architecture/views/building-block-view.md`.

## Trust Boundaries

| ID | Boundary | Crossing direction | Data classification | Validation point |
|----|----------|--------------------|---------------------|------------------|
| TB-1 | Public internet → Partner edge LB | Inbound | Confidential (token), Internal (request payload) | TLS 1.3 termination at LB; WAF basic rules; OAuth2 bearer + introspection at Partner API service |
| TB-2 | Partner API service → IdP | Outbound | Confidential (token introspection request) | TLS 1.3 to IdP; IdP-issued cert; allowlist |
| TB-3 | Partner API service → Internal Admin API | Outbound | Confidential (admin request payload + response) | **mTLS** with workload-identity-issued client cert; both sides authenticate (`S-ADR-002`) |
| TB-4 | Partner API pod → Kafka cluster | Outbound | Internal (audit envelopes) | TLS + SASL; topic-level ACL scoped to producer principal |
| TB-5 | Audit consumer → Audit Store (Postgres) | Outbound | Internal (audit rows) | TLS to Postgres; principal scoped to write-only on audit table |
| TB-6 | Operator / on-call → any component (out-of-band) | Inbound (admin) | Confidential | SSO + MFA; audited; out of v1 traffic surface but documented for completeness |

## STRIDE × CIA Matrix

| ID | STRIDE category | Threat | C | I | A | Risk |
|----|-----------------|--------|---|---|---|------|
| T-1 | Spoofing | Attacker presents stolen / replayed OAuth2 access token | Y | – | – | High |
| T-2 | Spoofing | Attacker spoofs Partner API to reach Internal Admin API directly (bypass) | Y | Y | – | High |
| T-3 | Tampering | In-flight tampering of audit envelopes between pod and Kafka | – | Y | – | Medium |
| T-4 | Tampering | Tampering of cached introspection result in Redis (cache poisoning) | Y | Y | – | Medium |
| T-5 | Repudiation | Partner denies having performed an action (audit gap or loss) | – | Y | – | High |
| T-6 | Information disclosure | Internal admin response body leaks beyond the curated allowlist | Y | – | – | High |
| T-7 | Information disclosure | mTLS misconfiguration causes plaintext or weakly-authenticated traffic on internal hop | Y | – | – | High |
| T-8 | Denial of service | One partner overloads the partner edge (or via it, the internal admin API) | – | – | Y | High |
| T-9 | Denial of service | Audit pipeline (Kafka) outage stalls partner traffic | – | – | Y | Medium |
| T-10 | Elevation of privilege | Partner reaches an admin op outside their entitled curated subset | Y | Y | – | High |
| T-11 | Elevation of privilege | Compromised Partner API pod abuses internal admin mTLS principal | Y | Y | Y | High |
| T-12 | Information disclosure | PII inadvertently introduced into v1 surface (scope creep) | Y | – | – | Medium |

## CAPEC References

For the highest-risk threats:

| Threat ID | CAPEC ID(s) | Pattern name | Notes |
|-----------|-------------|--------------|-------|
| T-1 | CAPEC-60 | Reusing Session IDs (aka Session Replay) | Mitigated by short token TTL + introspection (cached) + TLS-only transport |
| T-2 | CAPEC-94 | Adversary in the Middle | Mitigated by mTLS (`S-ADR-002`); internal admin refuses non-mTLS clients |
| T-5 | CAPEC-93 | Log Injection-Tampering-Forging | Mitigated by structured envelopes, idempotent consumer keyed by `(partner_id, action_id)`, compacted long-retention `partner.audit` |
| T-6 | CAPEC-118 / CAPEC-150 | Collect and Analyze Information / Collect Data from Common Resource Locations | Mitigated by curated allowlist at the edge; response filtering for any field marked Confidential at the contract layer |
| T-8 | CAPEC-227 | Sustained Client Engagement | Mitigated by per-partner rate limit at the edge (`ADR-0002`) and WAF |
| T-10 | CAPEC-122 | Privilege Abuse | Mitigated by edge allowlist + IdP scope claims + internal admin's own RBAC |
| T-11 | CAPEC-115 | Authentication Bypass | Mitigated by minimal mTLS principal scope + workload-identity rotation + runtime hardening |

## Mitigations

| Threat ID | Mitigation / accepted risk / deferral | Owner | Re-evaluation trigger |
|-----------|---------------------------------------|-------|-----------------------|
| T-1 | Short token TTL (≤ 15 min); introspection (cached 60 s) on every request; TLS-only; bind cache key to SHA256(token); negative-cache for `inactive` | Partner API team | Tighten cache window when PII enters surface (`AR-002`) |
| T-2 | mTLS on internal hop (`S-ADR-002`); internal admin API refuses requests without valid client cert; network policy restricts who can dial it | Platform + Partner API | Quarterly drill on cert rotation (`AR-006`) |
| T-3 | TLS + SASL on Kafka; envelope schema version + producer-side hash; consumer rejects malformed | Partner API team | After first Kafka schema change |
| T-4 | Strict schema validation before insertion into Redis cache; short TTL; cache value not used for authorisation decisions beyond active/inactive flag | Partner API team | After first Redis incident |
| T-5 | On-disk spool + bounded write-refusal (`ADR-0003`); idempotent consumer on `(partner_id, action_id)`; compacted `partner.audit` topic; long retention in Audit Store; non-repudiation scenario `S-03` | Partner API + SRE | Annual audit-pipeline drill |
| T-6 | Allowlist of curated operations + response-field allowlist; integration tests assert no non-allowlisted field is returned | Partner API team | Every new endpoint PR |
| T-7 | mTLS (`S-ADR-002`); strict cipher suite policy; cert chain verification on both sides; alerting on handshake failures; staging mTLS-fail tests | Platform + Partner API | Quarterly |
| T-8 | Per-partner rate limit (`ADR-0002`) — fail-closed on Redis outage; WAF basic protections; LB connection limits | Partner API + Edge | Quarterly load test |
| T-9 | `ADR-0003` — bounded spool, write-refusal before audit loss; reads stay available; documented runbook | SRE | Annual drill |
| T-10 | Edge allowlist + IdP scopes per `client_id` + internal admin RBAC as defence-in-depth | Partner API + Identity | Every new endpoint PR |
| T-11 | Pod-level workload identity scoped to least-privilege internal admin role; runtime hardening (read-only FS, dropped caps); image signing; NetworkPolicy restricts egress | Platform | Quarterly review |
| T-12 | **Accepted risk + active control**: v1 contract bans PII; per-PR threat-model gate (`AR-002`) for any new endpoint | Partner API tech lead | Any new endpoint PR; v1.1 planning |

No threat is silent: every row above has an entry.

## Cross-References

- Related ADRs / S-ADRs:
  - `../architecture/adr/0001-cache-token-introspection-at-edge.md`
  - `../architecture/adr/0002-redis-rate-limit-fail-closed.md`
  - `../architecture/adr/0003-on-disk-audit-spool-with-bounded-write-refusal.md`
  - `adr/S-ADR-001-oauth2-client-credentials.md`
  - `adr/S-ADR-002-mtls-on-internal-admin-hop.md`
  - `adr/S-ADR-003-audit-integrity-and-non-repudiation.md`
- arc42 Section 8 sections affected: 8.1, 8.2, 8.3, 8.6, 8.7, 8.8,
  8.9, 8.10 — see `arc42-section-8-security.md`
- ASVS controls and Level: target **OWASP ASVS L2** (B2B API surface,
  no PII in v1). Specific controls referenced in S-ADR compliance
  tables: V2 (Authentication), V3 (Session Management — limited;
  bearer tokens stateless), V4 (Access Control), V8 (Data
  Protection), V9 (Communications), V11 (Business Logic — rate
  limit), V14 (Configuration).
- Supply-chain evidence entries: SBOM in CI artefacts; lock files in
  Git; Renovate enabled; SLSA Level 2 build provenance target.

## Follow-Up

- **Open threats:** none silent. T-12 is "active control"; trigger
  is any v2 endpoint PR.
- **Required architectural changes:** none. All mitigations are in
  the design.
- **Next threat-model review trigger:**
  - Any new partner-facing endpoint
  - Any change introducing PII (`AR-002`)
  - Any incident touching `T-1`, `T-2`, `T-7`, `T-10`, or `T-11`
  - Default cadence: every 6 months
