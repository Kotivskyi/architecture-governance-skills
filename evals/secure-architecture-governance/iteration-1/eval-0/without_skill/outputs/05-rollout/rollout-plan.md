# Rollout Plan

## Principles

1. **Fail closed at every phase.** A control gap means partner traffic doesn't ship; it does not mean a temporary exemption.
2. **Internal API risk is unchanged at every phase.** No phase requires repointing or weakening the internal API.
3. **Reversibility.** Each phase has a documented rollback that takes <= 15 minutes.
4. **Earned trust.** Capacity, quotas, and endpoint scope expand only after observed evidence in the prior phase.

## Phases

### Phase 0 — Foundations (no partner traffic)

- IdP can issue OAuth2 client_credentials tokens with custom scopes and short TTL.
- Gateway is deployed with WAF/DDoS, TLS, JWT validation, scope-to-endpoint matrix (CTL-AUTHZ-01..04), rate limits (CTL-RL-*), audit emit (CTL-AUD-01..05), header hygiene (CTL-NET-02).
- Internal API: partner-edge SP exists with **read-only** allowlist (single endpoint, lowest-risk available).
- Audit sink is provisioned with WORM/object-lock and IAM separation (CTL-AUD-02, CTL-AUD-06).
- Monitoring dashboards and alerts configured (CTL-OPS-01..02).
- Runbook (`../04-operations/operations-runbook.md`) reviewed by SRE.
- Drills (kill-switch, audit outage) executed in non-prod.

**Exit criteria:** All `CTL-*` controls' acceptance tests pass in non-prod. Threat model sign-off recorded. ADRs merged.

### Phase 1 — Partner pilot, read-only, non-production data path

- Partner is given credentials.
- Partner calls a **single read-only endpoint** in production with **production data** (or a staging environment if production data is too sensitive for first contact).
- Tight per-client and per-endpoint quotas. Global cap set conservatively (e.g. 5% of internal API headroom).
- Daily review of audit log, dashboards, and any 4xx/5xx spikes for the first 2 weeks.

**Exit criteria:** 14 consecutive days of clean operation. Zero unexplained 5xx. No SLO regression on internal traffic. At least one drill (kill-switch) executed in production at low scale.

**Rollback:** Revoke partner client at IdP + gateway deny-list. Restore previous gateway config. Internal API is untouched.

### Phase 2 — Expand allowlist (read-only)

- Add additional read-only endpoints from the originally-agreed subset, **one per change window**.
- Each addition follows §5.4 of the runbook (per-endpoint review, single-source-of-truth update).
- Per-endpoint quotas tuned based on phase-1 data.

**Exit criteria:** All read-only endpoints in the agreed subset are in production for at least 7 days each with no incidents.

### Phase 3 — Add write/admin-action endpoints (if in agreed subset)

- Each write/admin-action endpoint is enabled individually with:
  - Stricter per-endpoint quota.
  - Internal API independently re-checks SP permissions (CTL-AUTHZ-03) — verified before enabling.
  - First 7 days: every write call audited and reviewed manually.
- Idempotency, request-id, and request-body hash captured in the audit row (CTL-AUD-01).

**Exit criteria:** Each write endpoint runs cleanly for 14 days at production scale.

### Phase 4 — Steady state

- Quarterly access review (CTL-OPS-08) becomes the operating rhythm.
- Drills are scheduled.
- Capacity is re-tuned if the partner's traffic profile changes.

## Sign-off matrix

The following sign-offs are recorded in the rollout ticket. Each sign-off is per-phase.

| Sign-off | Phase 0 | Phase 1 | Phase 2 | Phase 3 |
| --- | --- | --- | --- | --- |
| Security review (threat model + controls) | required | required | required | required |
| Platform / API gateway lead | required | required | required | required |
| Internal API team lead | required | required | required | required |
| IAM lead | required | required | not required | required (if scopes change) |
| SRE on-call lead | required | required | required | required |
| Partner program owner | not required | required | required | required |
| Legal / contracts (DPA in place) | required | required | not required | required (if data classes change) |

## Rollback

All phases roll back the same way:

1. Push partner `client_id` to the gateway deny-list (immediate stop).
2. Deactivate the partner client at the IdP.
3. Revert the most recent gateway config / allowlist PR.
4. Verify in audit log that no partner traffic is succeeding.
5. Communicate with partner per the agreed comms path.

Rollback never modifies the internal API. The internal API's exposure to the partner is, at every moment, mediated entirely by the gateway and the partner-edge SP — both of which are owned and revertible by us.
