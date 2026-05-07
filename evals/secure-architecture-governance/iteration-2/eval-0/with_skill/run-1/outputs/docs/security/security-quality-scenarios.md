# Security Quality Attribute Scenarios (iSAQB CPSA-F)

## Context

- System or feature: Internal Admin API — partner exposure (curated subset over public internet, OAuth2 client credentials).
- Owner: Admin API tech lead with Platform Security.
- Date: 2026-05-06.
- Related S-ADRs and threat-model entries: S-ADR-001, S-ADR-002, S-ADR-003; threat model `threat-model.md`.

## How to Use

For each security-relevant quality attribute (confidentiality, integrity,
availability, authenticity, non-repudiation, accountability), describe one
or more concrete scenarios using the iSAQB CPSA-F structure:

- **Source**: who or what triggers the stimulus
- **Stimulus**: the event the system must react to
- **Artefact**: the part of the system stimulated
- **Environment**: under which operating conditions
- **Response**: what the system does
- **Response Measure**: a measurable success criterion (latency,
  probability, threshold, count)

## Scenario Template

### Scenario S-01 — Partner is denied any operation outside its scope

- Quality attribute (C / I / A / Authenticity / Non-repudiation / Accountability): **Confidentiality** (and Authorisation correctness).
- Source: Partner machine client.
- Stimulus: Authenticated request to an admin route that is **not** in the partner's allowlist (e.g. an internal-only endpoint or another tenant's resource).
- Artefact: Edge gateway and admin API authorisation pipeline.
- Environment: Production, normal load, valid OAuth2 token.
- Response: Gateway returns 404 if the route is not in the allowlist; API returns 403 if scope is denied. The response carries only a stable error code and the request-id. An audit event records principal, route, scope, decision=DENY.
- Response Measure: 100% of out-of-scope requests denied; zero data bytes from the protected resource appear in the response payload (verified by integration tests covering every internal-only route plus a representative cross-tenant probe). Mean enforcement latency < 50 ms at gateway.
- Verification approach: Integration test suite that enumerates the negative route × scope matrix; periodic red-team probe.
- Verification evidence location: CI test report; quarterly red-team report (SecOps).

### Scenario S-02 — Audit log is provably tamper-evident

- Quality attribute: **Integrity** (Non-repudiation also).
- Source: Insider with admin access to the audit storage backend, or compromised service account.
- Stimulus: Attempt to delete or modify audit entries for partner-reachable operations.
- Artefact: Audit log sink and integrity verifier.
- Environment: Any environment where the audit sink runs.
- Response: Storage rejects update/delete (object-lock / WORM); if a tamper attempt occurs at a deeper layer, the daily integrity verifier detects a chain break and raises a paging alert to SecOps.
- Response Measure: Integrity verification runs at least daily; tamper detection within 24 hours, p95 ≤ 6 hours; zero successful in-place modifications observed in penetration tests of the storage path.
- Verification approach: Synthetic tamper-test in pre-production (writes to chain breaker); production verifier runs and surfaces metrics.
- Verification evidence location: Verifier dashboard; periodic synthetic-test results in SecOps reports.

### Scenario S-03 — Partner traffic does not starve internal callers

- Quality attribute: **Availability**.
- Source: Misbehaving or compromised partner client.
- Stimulus: Sustained request rate at or above the per-client quota for an extended period.
- Artefact: Edge gateway rate limiter and admin API.
- Environment: Production; internal callers operating at typical load.
- Response: Gateway throttles partner traffic (HTTP 429 with `Retry-After`); circuit breaker sheds excess partner traffic before admin API saturation; internal callers continue to be served.
- Response Measure: When partner offered load is 10× quota, internal-caller p95 latency stays within the SLO baseline ± 10%; partner success rate at the configured steady rate stays ≥ 99%.
- Verification approach: Load test prior to partner go-live; replay test on schedule.
- Verification evidence location: Load-test report attached to the release; SRE dashboards.

### Scenario S-04 — Forged or replayed token is rejected

- Quality attribute: **Authenticity**.
- Source: Internet attacker.
- Stimulus: Inbound request bearing a JWT that is (a) signed with `alg: none`, (b) signed with a key not in the pinned JWKS, (c) past `exp`, or (d) carrying the wrong audience.
- Artefact: Edge gateway token validator.
- Environment: Production, public ingress.
- Response: Request rejected at the gateway with 401 and a stable error code; an audit event with `auth.invalid_token` and reason is recorded; admin API never sees the request.
- Response Measure: 100% of negative-token cases rejected by the gateway in unit and integration tests; production rejection latency p95 ≤ 30 ms; zero forged tokens reach the admin API in periodic fuzz/replay tests.
- Verification approach: Token-validator unit tests; periodic fuzz suite covering JWT pitfalls; production assertion that admin API rejects any token failing internal envelope verification (defence in depth).
- Verification evidence location: CI test report; security test report.

### Scenario S-05 — Every partner action can be attributed to a specific client and key

- Quality attribute: **Non-repudiation** (and Accountability).
- Source: Partner disputes performing an admin action; or SecOps investigates an anomaly.
- Stimulus: Request for the audit trail of a specific request-id, or for all actions by a specific client over a window.
- Artefact: Audit log sink and SIEM.
- Environment: Production.
- Response: Returns a verifiable record that includes timestamp, client-id, key-id, route, scope, decision, outcome, and request-id; integrity proof (chain position and verification status) accompanies the record.
- Response Measure: 100% of partner-reachable requests have a corresponding audit record (verified by end-of-day reconciliation against gateway access logs); a record can be retrieved by request-id within 5 minutes during business hours.
- Verification approach: Daily reconciliation job; periodic restore-and-verify drill from immutable backups.
- Verification evidence location: Reconciliation job dashboard; drill results in SecOps reports.

### Scenario S-06 — Operator sees who did what, when, with which scope (Accountability)

- Quality attribute: **Accountability**.
- Source: Operator (SRE/SecOps) responding to an incident.
- Stimulus: Need to enumerate all actions by a given partner client during a stated time window, including denied attempts.
- Artefact: SIEM dashboards backed by the audit sink.
- Environment: Production; incident response.
- Response: A pre-built dashboard query returns the timeline of authentications, scope decisions, rate-limit decisions, and successful operations for that client within the window, with links to the canonical audit records.
- Response Measure: Time from operator query to first usable view ≤ 60 seconds for a 24-hour window; coverage matches Scenario S-05's 100% reconciliation.
- Verification approach: Tabletop incident exercise quarterly; dashboard load metric.
- Verification evidence location: Tabletop exercise report; SIEM dashboard.

## Suggested Coverage

- At least one Confidentiality scenario for any feature touching personal or restricted data — **S-01** (partner cannot read out-of-scope data).
- At least one Integrity scenario for any feature handling financial, configuration, or audit data — **S-02** (audit-log tamper evidence).
- At least one Availability scenario for any feature on a critical user flow — **S-03** (partner does not starve internal callers).
- At least one Authentication or Non-repudiation scenario for any feature handling identity or signed actions — **S-04** (forged token rejection), **S-05** (per-action attribution).

## Follow-Up

- Open quality scenarios:
  - A future scenario for partner write-capability (currently read-only) once that scope is added.
  - A scenario for cross-region failover of the gateway / authorisation server — applicable when multi-region partner traffic is in scope.
- Required architectural changes:
  - None beyond what S-ADR-001/002/003 already capture; scenarios are verifications of those decisions.
- Re-evaluation trigger:
  - Any new partner.
  - Any new scope or write-capable route.
  - Any change to the OAuth2 issuer or audit-log backend.
  - Annual review otherwise.
