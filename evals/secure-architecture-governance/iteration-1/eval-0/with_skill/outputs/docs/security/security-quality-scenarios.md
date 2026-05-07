# Security Quality Attribute Scenarios (iSAQB CPSA-F)

## Context

- System or feature: Internal Admin API — partner exposure release (v1).
- Owner: Platform Security Architecture
- Date: 2026-05-06
- Related S-ADRs and threat-model entries: S-ADR-001..005; threat model T-1..T-17.

## How to Use

For each security-relevant quality attribute (confidentiality, integrity, availability, authenticity, non-repudiation, accountability), describe one or more concrete scenarios using the iSAQB CPSA-F structure:

- **Source**: who or what triggers the stimulus
- **Stimulus**: the event the system must react to
- **Artefact**: the part of the system stimulated
- **Environment**: under which operating conditions
- **Response**: what the system does
- **Response Measure**: a measurable success criterion (latency, probability, threshold, count)

## Scenario Template

### Scenario S-01 — Cross-tenant access attempt is denied at both PEPs

- Quality attribute (C / I / A / Authenticity / Non-repudiation / Accountability): Confidentiality, Integrity
- Source: Partner client with a valid token for `tenant_id=A`.
- Stimulus: Issues a request whose body or path references `tenant_id=B`.
- Artefact: API gateway PEP and Admin API PEP.
- Environment: Production, normal load.
- Response: Gateway PEP rejects with 403 if the route is configured tenant-aware at that level; otherwise Admin API PEP rejects with 403 because `tenant_id` is derived from the token claim, not from the request. Audit event is emitted at high severity.
- Response Measure: 100% of cross-tenant attempts in CI test suite return 403. Gateway p99 decision latency ≤ 5 ms. Audit event for the deny is in the WORM sink within 30 s.
- Verification approach (test, audit, monitoring): Automated BOLA test suite in CI; SIEM detection on the 403-cross-tenant signal; quarterly pen-test.
- Verification evidence location: `docs/security/threat-model.md` (T-9, T-15); CI test report `tests/security/bola/`; SIEM rule `siem/rules/cross-tenant-deny.yaml`.

### Scenario S-02 — Confidentiality of secrets at rest and in transit

- Quality attribute: Confidentiality
- Source: An operator running a routine deploy or a CI pipeline.
- Stimulus: A push or build that would log, expose, or commit a secret value.
- Artefact: Logging library, CI secret scanner, secrets-store client.
- Environment: Any environment.
- Response: Logging library redacts the value; CI scanner fails the build; secrets-store client never returns secrets to a workload identity outside its policy.
- Response Measure: 0 secrets committed to default branch over a rolling 90-day window; 100% of synthetic secret CI fixtures detected by the scanner; redaction unit-test coverage for known secret-shaped fields ≥ 95%.
- Verification approach: CI metric on gitleaks findings; weekly full-history scan; quarterly red-team exercise that attempts to plant a synthetic secret.
- Verification evidence location: `docs/security/threat-model.md` (T-11); CI dashboard; S-ADR-005.

### Scenario S-03 — Integrity of the audit log under operator-level compromise

- Quality attribute: Integrity, Non-repudiation
- Source: A malicious or compromised operator with production-platform access.
- Stimulus: Attempts to delete or modify an audit event in the WORM sink.
- Artefact: Audit pipeline, WORM sink, hash chain, SIEM detection.
- Environment: Production.
- Response: Sink rejects mutate/delete (object lock); SIEM alert fires within 5 minutes if a chain break or unexpected gap is observed; SOC opens an incident.
- Response Measure: Tampering detection within ≤ 5 min p95; 0% successful deletion of audit events in chaos-engineering exercises.
- Verification approach: Quarterly tabletop and game-day attempting log tampering; automated chain-verification job runs hourly.
- Verification evidence location: S-ADR-004; SIEM rule `siem/rules/audit-chain-break.yaml`; game-day report archive.

### Scenario S-04 — Availability of internal admin operations under partner-induced load

- Quality attribute: Availability
- Source: A partner (legitimate or compromised) generating burst load 10× their negotiated steady-state.
- Stimulus: 10× burst over 5 minutes.
- Artefact: WAF, API gateway rate limiter, circuit breaker, Admin API.
- Environment: Production at typical baseline load.
- Response: Per-`client_id` token bucket throttles to negotiated burst; excess requests receive 429 with `Retry-After`; circuit breaker isolates partner backend pool from internal operator pool; Admin API SLO for internal operators is unaffected.
- Response Measure: Internal operator p99 latency stays within ±10% of pre-burst baseline; partner traffic gets ≥ negotiated burst, not more; 0 internal operator timeouts attributable to partner load.
- Verification approach: Load-test before go-live; monthly synthetic burst test in pre-prod; SRE runbook for live mitigation.
- Verification evidence location: S-ADR-004; load test report `tests/load/partner-burst.md`; SLO dashboard.

### Scenario S-05 — Authenticity of the partner identity on every call

- Quality attribute: Authenticity
- Source: An attacker on the public internet replays a token captured from a partner.
- Stimulus: Submits a previously-valid token to the gateway from an unrelated source IP.
- Artefact: Gateway token validator, replay (`jti`) cache, IP allowlist, optional `cnf` (mTLS-bound) check.
- Environment: Production.
- Response: Token rejected if expired; rejected if `aud`/`iss` mismatch; rejected if `jti` already seen within validity window; rejected if IP not on the partner's allowlist; rejected if `cnf` claim doesn't match presented client cert (when sender-constrained).
- Response Measure: Replay attempts in red-team exercise → 0% accepted; gateway rejection within ≤ 10 ms p99.
- Verification approach: Red-team replay testing; CI integration tests with crafted tokens; SIEM detection on rejected-token spikes.
- Verification evidence location: S-ADR-002; CI test suite `tests/security/token-validation/`.

### Scenario S-06 — Non-repudiation of partner-driven changes

- Quality attribute: Non-repudiation, Accountability
- Source: A partner who later disputes that a destructive admin action was made by them.
- Stimulus: Dispute filed referencing a specific change.
- Artefact: Audit log + request-ID correlation between gateway and Admin API.
- Environment: Post-event investigation.
- Response: SOC retrieves the audit chain entries by request ID, confirms the `client_id`, source IP, scope, decision, and resulting state change. The hash chain is verifiable end-to-end from a known anchor.
- Response Measure: 100% of partner calls have a request ID and a correlated audit pair (gateway + Admin API) within ≤ 30 s of the call; investigation time ≤ 30 min for a single dispute.
- Verification approach: Quarterly evidence-retrieval drill; spot-checks against random sampled requests.
- Verification evidence location: S-ADR-004; runbook `docs/security/runbooks/partner-dispute.md`.

### Scenario S-07 — Confidentiality under credential leakage

- Quality attribute: Confidentiality
- Source: Partner credentials leak (e.g. partner's CI logs are exposed).
- Stimulus: Attacker obtains a partner client secret.
- Artefact: Source-IP allowlist, anomaly detection on `client_id`, revocation runbook, AS.
- Environment: Production.
- Response: Allowlist blocks calls from the attacker's IP at the WAF/gateway; anomaly detection alerts on new IP / new UA / volume spike; SOC executes the offboarding runbook within 15 min.
- Response Measure: Time-to-revoke ≤ 15 min from incident declaration; ≥ 95% of leaked-credential abuse events would be detected by either allowlist or anomaly rule (red-team exercise metric).
- Verification approach: Quarterly tabletop with simulated credential leak; alert-rule unit tests.
- Verification evidence location: S-ADR-002, S-ADR-005; runbook `docs/security/runbooks/partner-revocation.md`.

## Suggested Coverage

- At least one Confidentiality scenario for any feature touching personal or restricted data: S-01, S-02, S-07.
- At least one Integrity scenario for any feature handling financial, configuration, or audit data: S-01, S-03.
- At least one Availability scenario for any feature on a critical user flow: S-04.
- At least one Authentication or Non-repudiation scenario for any feature handling identity or signed actions: S-05, S-06.

## Follow-Up

- Open quality scenarios:
  - Restricted-data scenario(s) deferred until a partner use case requires PII/PCI/PHI; if/when that happens, add at least one Confidentiality scenario keyed on data classification = restricted, plus DPIA linkage.
  - Recovery-time scenario for AS outage to be added once the AS topology is finalised (currently covered narratively in S-ADR-002 alternatives — token introspection on hot path discussion).
- Required architectural changes: see `threat-model.md` Follow-Up.
- Re-evaluation trigger: per-partner onboarding, per major release, per security incident, or annually.
