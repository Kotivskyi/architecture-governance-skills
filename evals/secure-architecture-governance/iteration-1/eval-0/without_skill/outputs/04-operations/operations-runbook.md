# Operations Runbook — Partner-Facing Admin API

This runbook covers day-2 operations for the partner edge. Pair it with the controls in `../03-controls/controls-catalogue.md` (each section here references the `CTL-*` IDs that drive it).

## 1. Ownership

| Concern | Primary owner | Secondary |
| --- | --- | --- |
| Gateway and edge | Platform team | SRE |
| Internal API | Existing API team | Platform |
| IdP / OAuth2 client lifecycle | IAM team | Security ops |
| Audit pipeline + sink | Security ops | Platform |
| Partner relationship + comms | Partner program owner | Security ops |
| On-call for partner edge | SRE rotation (extended to cover partner SLO) | Platform |

The on-call **must** be paged for any partner-facing 5xx spike, audit-pipeline backlog, or rate-limit-exhaustion alert. Partner-facing 4xx spikes are paged only above a configured threshold (false-positive budget).

## 2. Monitoring (CTL-OPS-01)

Dashboard panels — minimum set:

1. Partner request rate, broken down by `client_id` and by `endpoint`.
2. Response status distribution (2xx/4xx/5xx) by `endpoint`.
3. Latency p50/p95/p99 at the gateway and at the internal API, with the delta highlighted.
4. JWT-validation-failure rate (split by `auth_result` enum: `invalid_signature`, `expired`, `wrong_audience`, `insufficient_scope`, `revoked`, `not_in_allowlist`).
5. Rate-limit rejection rate, split by tier (per-client, per-endpoint, global).
6. Audit pipeline: enqueue rate, sink write success rate, queue depth, oldest-event age.
7. mTLS cert expiry (days remaining) and JWKS last-successful-fetch age.
8. Internal API SLO health, with a separate series for traffic attributable to the partner-edge SP, so you can see whether partner load is the cause of any SLO regression.

## 3. Alerts (CTL-OPS-02)

Each alert must include: severity, paging policy, first-action link to this runbook, and recent dashboard view.

| Alert | Trigger | Severity | First action |
| --- | --- | --- | --- |
| `partner_5xx_spike` | 5xx rate > 1% of partner requests for 5 min | P1, page on-call | §6.1 |
| `partner_401_spike` | 401 rate > 5x baseline for 5 min | P2, page during business hours | §6.2 (suspected token compromise or partner outage) |
| `audit_backlog` | Gateway audit queue depth > N for 2 min, OR oldest event > 60 s | P1, page on-call | §6.3 |
| `audit_sink_unwritable` | Sink write failure rate > 1% | P1, page on-call | §6.3 |
| `rate_limit_global_hit` | Global cap reached | P2 | §6.4 |
| `jwks_stale` | JWKS last successful fetch > 1 h ago | P1 | §6.5 |
| `mtls_expiry` | Cert expires within 14 days | P3, ticket | §6.6 |
| `partner_sp_drift` | Partner-edge SP permissions differ from declared-as-code state | P1 | §6.7 |
| `internal_slo_regression_correlated` | Internal API p95 regressed AND partner traffic > 50% of cap | P1 | §6.8 |

## 4. Capacity

- Global cap on partner traffic forwarded to internal API: **set at <= 20% of internal API headroom at peak** (re-tune after phase 1, see `../05-rollout/rollout-plan.md`).
- Per-client default: start conservative; published in the partner contract; can be raised on request after observation.
- Per-endpoint quotas: write/admin-action endpoints get a strictly lower quota than read endpoints (CTL-RL-02).

Any quota change is a code change (CTL-AUTHZ-05) and goes through review.

## 5. Routine operations

### 5.1 Onboarding a new partner client

(Outside the current scope — we only have one partner — but documented for completeness.)

1. Partner program owner files an onboarding ticket with: partner identity, intended use case, requested scopes, requested rate-limit tier.
2. Security review approves scope set against the matrix.
3. IAM team registers the OAuth2 client at the IdP. Prefer `private_key_jwt` (CTL-SEC-01).
4. Platform updates the gateway client-config and quotas (PR, reviewed).
5. Audit dashboard filter is added for the new `client_id`.
6. Smoke test from partner's environment to a non-production gateway endpoint, then production.

### 5.2 Rotating partner credentials (CTL-SEC-02)

Routine rotation, target every 90 days:

1. IAM team coordinates a rotation window with the partner.
2. New credentials issued in parallel; old credentials remain valid for the overlap window.
3. Partner cuts over.
4. Old credentials deactivated at IdP.
5. Audit log confirms only new `kid`/`client_assertion_iss` is in use.

Emergency rotation: see §6.2.

### 5.3 Rotating gateway -> internal API mTLS cert (CTL-NET-05)

1. Issue new cert from internal PKI, install on gateway alongside existing.
2. Trust new cert at internal API listener.
3. Switch gateway to use new cert.
4. Verify successful traffic.
5. Remove old cert trust.
6. Update calendar reminder.

### 5.4 Adding an endpoint to the partner allowlist

1. Endpoint-owning team writes the per-endpoint review (CTL-DATA-01) covering request schema, response schema, side effects, scope, rate-limit tier, and field-level data classification.
2. Security review approves.
3. PR updates the **single source of truth** allowlist (CTL-AUTHZ-04). CI verifies the four artifacts (gateway routes, scope matrix, partner-edge SP permissions, partner-facing docs) all agree.
4. Deploy to non-prod, test.
5. Deploy to prod.

### 5.5 Quarterly access review (CTL-OPS-08)

Reviewed: partner client's registered scopes, partner-edge SP permissions, endpoint allowlist, scope-to-endpoint matrix. Output: a recorded review with sign-off and any change tickets opened.

## 6. Incident response

### 6.1 Partner 5xx spike

1. Check internal API health first. If the internal API itself is unhealthy, this is not a partner-edge incident.
2. Check gateway logs for the predominant `auth_result`/error reason.
3. If errors are downstream-driven, follow internal-API IR.
4. If errors are gateway-driven, consider rolling back the most recent gateway config change.
5. Communicate status to partner via the agreed channel; quote `request_id`s.

### 6.2 Suspected partner credential compromise

1. Page security ops.
2. Engage the kill-switch (CTL-OPS-03):
   - At the IdP: deactivate the affected `client_id`.
   - At the gateway: push `client_id` to the deny-list. Also push token `jti` deny-list entries if you have a list of suspect tokens from the audit log.
3. Verify in audit log that no new requests succeed for that client_id.
4. Notify partner via the agreed contact path. Confirm out-of-band.
5. Begin investigation: pull audit log entries for the client_id over the suspect window. Look for anomalous source IPs, scope-mix, time-of-day, endpoints touched.
6. Coordinate emergency credential rotation (§5.2 with the overlap window collapsed).
7. Post-incident: review what made detection late and tighten alerts.

### 6.3 Audit pipeline degraded

1. Confirm: is the queue backing up, or is the sink unwritable?
2. If sink unwritable: partner traffic is already failing closed (CTL-AUD-04). Escalate to storage owner.
3. If queue backing up but sink fine: this is a gateway-side bottleneck. Scale out, or temporarily reduce partner global cap (§4) to relieve pressure.
4. After recovery, audit for any dropped events (queue should never drop — it should fail-closed before that), and reconcile with the internal API's audit row (CTL-AUD-05) using `request_id`.
5. Communicate downtime to partner if their traffic was rejected.

### 6.4 Global rate-limit cap hit

Two cases:

- **Legitimate growth:** partner program owner and SRE decide whether to raise the cap (with a code change) or push back to partner about traffic shaping.
- **Anomalous burst:** treat as suspected compromise (§6.2) until disproven.

### 6.5 JWKS stale / unfetchable

1. Check IdP availability.
2. Within the 1-hour grace window, partner traffic continues using last-known-good. Beyond that, partner traffic fails closed (CTL-AUTH-06).
3. Engage IdP team / vendor.
4. Once recovered, force a JWKS refresh and confirm traffic resumes.

### 6.6 mTLS cert expiry approaching

P3 — schedule rotation per §5.3 well before expiry. If an alert fires inside 7 days, escalate to P2 and prioritize.

### 6.7 Partner-edge SP drift

1. Pull the diff between live and declared state.
2. If drift is the result of a recent legitimate change that wasn't merged: backport the change to the declared-as-code source. Audit the actor who made the live change.
3. If drift is unexplained: treat as a security incident — revert immediately to declared state, investigate.

### 6.8 Internal API SLO regression correlated with partner traffic

1. Verify the bulkhead (CTL-NET-03) is intact.
2. Reduce partner global cap to relieve pressure.
3. Investigate which endpoint or pattern is responsible. Likely candidates: a query becoming expensive at scale, a missing index, a long-tail endpoint that should not have been on the allowlist.
4. Decide: tighten per-endpoint quota, drop the endpoint from the allowlist (revert), or fix the underlying internal API issue.

## 7. Decommissioning a partner

When the partner relationship ends:

1. Set the partner client to inactive at the IdP.
2. Add `client_id` to the gateway deny-list as a permanent entry.
3. Revoke the partner-edge SP permissions (or leave the SP in place but with no scopes mapped to it, depending on whether other partners might be onboarded later).
4. Confirm in audit log that no requests succeed for the client_id over a 24-hour observation window.
5. Retain audit data for the contractual retention period (CTL-AUD-03).
6. Close the partner-specific dashboard filter and any partner-specific alerts.

## 8. Drills

A drill cadence (target: quarterly) covering:

- Emergency credential rotation (§5.2 emergency path).
- Kill-switch (CTL-OPS-03).
- Audit pipeline outage (§6.3).
- Tabletop on partner credential compromise (§6.2).

Record drill outcomes; failed drills are treated as control regressions and tracked to closure.
