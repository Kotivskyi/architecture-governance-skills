# Security Quality Attribute Scenarios (iSAQB CPSA-F)

> **Producer:** `secure-architecture-governance` skill
> (template: `security-quality-scenarios-template.md`).
>
> **Scope:** *Security-relevant* quality attributes only —
> Confidentiality, Integrity, Availability-as-security-DoS,
> Authenticity, Non-repudiation, Accountability. **General**
> performance / availability / reliability scenarios live in
> `../architecture/quality-scenarios.md` with IDs `QS-NNN`. See
> `COMPOSITION.md` for the split rule.
>
> Note: Availability shows up in *both* QS and S sets but with
> different framings — `QS-004` is the SLA-driven availability
> scenario; `S-04` is the DoS-resilience security scenario. They
> are distinct, not duplicates.

## Context

- System or feature: Partner API v1
- Owner: Security + Partner API team
- Date: 2026-05-06
- Related S-ADRs: `S-ADR-001`, `S-ADR-002`, `S-ADR-003`
- Related threat-model entries: `T-1`..`T-12` in `threat-model.md`

## How to use

For each security-relevant quality attribute, scenarios use the
iSAQB CPSA-F shape: Source, Stimulus, Artefact, Environment,
Response, Response Measure, Verification.

## Scenario Catalogue

### Scenario S-01 — Authenticity of partner identity at the edge

- Quality attribute: **Authenticity**
- Source: Attacker on the public internet
- Stimulus: Presents a forged, expired, or replayed bearer token
- Artefact: Partner API service `AuthFilter` + IdP introspection
- Environment: Production, normal load
- Response: Request rejected with 401 before any internal admin
  call; security log entry emitted
- Response Measure: 100% of forged/expired tokens rejected within
  the same hot-path budget as a valid request (no time-based
  oracle); security log latency ≤ 1 s
- Verification approach: Black-box auth test suite covering
  forged, expired, malformed, and revoked tokens; chaos test of
  IdP unreachability
- Verification evidence location: `staging/security-tests/auth-suite.md`
- Threats addressed: `T-1`, `T-10`
- Related S-ADR: `S-ADR-001`

### Scenario S-02 — Confidentiality on the internal admin hop

- Quality attribute: **Confidentiality**
- Source: Adversary with cluster-network observation capability
  (compromised neighbour pod, packet capture in misconfigured node)
- Stimulus: Attempts to read or modify Partner API → Internal Admin
  API traffic
- Artefact: mTLS channel between Partner API service and Internal
  Admin API
- Environment: Production
- Response: Request fails with handshake error on either tampering
  or non-allowlisted client; alert emitted; no plaintext fallback
- Response Measure: 100% of non-mTLS-authenticated calls rejected;
  TLS 1.3 with AEAD ciphers only; mTLS handshake failure rate
  alerted within 1 minute
- Verification approach: Negative test (call internal admin with
  no client cert / wrong CA) in staging; cipher-suite policy test;
  mTLS handshake failure alert dry-run
- Verification evidence location: `staging/security-tests/mtls-suite.md`
- Threats addressed: `T-2`, `T-7`, `T-11`
- Related S-ADR: `S-ADR-002`

### Scenario S-03 — Non-repudiation of partner actions

- Quality attribute: **Non-repudiation** (with Integrity
  reinforcement)
- Source: Partner disputing an action they performed (e.g.
  contractual or regulatory dispute)
- Stimulus: Request to produce the canonical record of all actions
  by `partner_id` in a date range
- Artefact: `partner.audit` topic + Audit Store + signed envelopes
- Environment: Audit query path; at any time after the action
- Response: Canonical, tamper-evident record returned; envelope
  hash verifies; idempotency on `(partner_id, action_id)` ensures
  exactly-one row per logical action
- Response Measure:
  - **Zero** silent audit loss observed in fault-injection drills.
  - **100%** of returned audit rows have valid envelope hash.
  - Audit retention ≥ partner contract requirement (≥ 7 years).
- Verification approach: Audit-replay drill (annual); envelope
  hash regression test; tamper-injection test verifies DLQ path
- Verification evidence location: `runbooks/audit-replay-drill.md`,
  `runbooks/audit-pipeline-degradation-drill.md`
- Threats addressed: `T-3`, `T-5`
- Related S-ADR: `S-ADR-003`; complements `ADR-0003` (general
  reliability)

### Scenario S-04 — Availability under DoS (security framing)

- Quality attribute: **Availability** (security DoS resilience —
  distinct from `QS-004` SLA framing)
- Source: One partner (or compromised partner credentials) attempts
  a sustained traffic burst at 100× normal volume
- Stimulus: Sustained burst over 10 minutes
- Artefact: Edge LB + Partner API service `RateLimitFilter` + Redis
- Environment: Production, all partners active
- Response: Excess traffic rejected at the edge with 429 before any
  internal admin call; other partners unaffected; internal admin API
  load increment ≤ that partner's budget
- Response Measure:
  - 100% of over-budget requests rejected with 429.
  - Internal admin API request rate from Partner API does not
    exceed the sum of all partner budgets, within ±5%.
  - Other partners' p99 unchanged within ±10% (matches `QS-002`).
- Verification approach: Multi-tenant load test with one tenant at
  100× budget; assert other tenants' p99 unchanged; assert internal
  admin request rate cap
- Verification evidence location: `staging/load-tests/partner-rate-limit-fairness.md`
- Threats addressed: `T-8`, indirectly `T-11`
- Related S-ADR: leverages `ADR-0002` (rate-limit fail-closed)

## Suggested Coverage check

- **Confidentiality** scenario for any feature touching personal or
  restricted data: covered by `S-02` for confidential data on the
  internal hop. **No PII in v1**, so no confidentiality scenario for
  PII storage is produced; this is recorded as an explicit
  invariant. Trigger `AR-002` to add one when PII enters scope.
- **Integrity** scenario for any feature handling configuration or
  audit data: covered by `S-03`.
- **Availability** scenario for critical user flow: covered by
  `S-04` (security DoS framing) and `QS-004` (SLA framing).
- **Authentication / Non-repudiation** scenario for identity-bearing
  features: `S-01` (authenticity) and `S-03` (non-repudiation).

## Follow-Up

- **Open quality scenarios:** none silent.
- **Required architectural changes:** none. All scenarios map to
  controls already in S-ADR-001..003 and `ADR-0002`/`ADR-0003`.
- **Re-evaluation trigger:** any new endpoint; any incident touching
  the threat model; PII introduction (`AR-002`); 6-month default
  cadence aligned with threat-model review.
