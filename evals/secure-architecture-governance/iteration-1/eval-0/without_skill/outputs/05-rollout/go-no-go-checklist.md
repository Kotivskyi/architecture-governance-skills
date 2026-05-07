# Go / No-Go Checklist — Partner Production Cutover

This is the final pre-cutover checklist for **Phase 1** (first partner traffic to production). Each item is either YES with evidence link, or it's a NO and we don't cut over.

## A. Architecture and trust boundaries

- [ ] Internal admin API has no public ingress and no public DNS (CTL-NET-07). Evidence: external port-scan output.
- [ ] Gateway is the only path from public internet to the partner-exposed endpoint subset.
- [ ] mTLS configured between gateway and internal API; cert sourced from KMS/HSM (CTL-NET-04). Evidence: config review.

## B. Authentication

- [ ] OAuth2 client registered at IdP for the partner with the agreed scope set (CTL-AUTHZ-05). Evidence: IdP config export.
- [ ] Token TTL <= 15 min, no refresh tokens (CTL-AUTH-03). Evidence: IdP config.
- [ ] Gateway validates `iss`, `aud`, `exp`, `nbf`, signature, allowed `alg` (CTL-AUTH-01..05). Evidence: CI test results.
- [ ] JWKS caching policy implemented and tested (CTL-AUTH-06). Evidence: failure-injection test result.

## C. Authorization

- [ ] Default-deny scope-to-endpoint matrix in source control, unit-tested for full coverage (CTL-AUTHZ-01..02).
- [ ] Partner-edge SP permissions exclude the shared `admin` role (CTL-AUTHZ-07). Evidence: automated check passes.
- [ ] Internal API independently re-checks the SP's allowlist (CTL-AUTHZ-03). Evidence: synthetic-attack test from non-allowlisted endpoint returns 403.
- [ ] Single-source-of-truth allowlist drift check is green (CTL-AUTHZ-04).

## D. Rate limiting

- [ ] Per-client, per-endpoint, and global quotas configured (CTL-RL-01..03). Evidence: load test results.
- [ ] Request size limits and timeouts configured (CTL-RL-04..05). Evidence: oversized request returns 413.
- [ ] Bulkhead test confirms internal SLO holds under partner-traffic spike (CTL-NET-03).

## E. Audit

- [ ] Per-request audit event emitted with the full required field set (CTL-AUD-01). Evidence: sample of 100 requests across status codes.
- [ ] Audit sink is WORM / object-lock; production-write IAM cannot delete (CTL-AUD-02). Evidence: deletion attempts fail.
- [ ] Retention policy >= 1 year configured at the storage layer (CTL-AUD-03).
- [ ] Audit pipeline failure causes partner traffic to fail closed (CTL-AUD-04). Evidence: failure-injection test.
- [ ] Internal API emits its own correlated audit row (CTL-AUD-05).
- [ ] Separation of duties on audit data (CTL-AUD-06, CTL-OPS-06). Evidence: IAM review.

## F. Data handling

- [ ] Per-endpoint review document exists for the in-scope endpoint(s) (CTL-DATA-01).
- [ ] Gateway response-field allowlist applied, defense-in-depth (CTL-DATA-02). Evidence: synthetic added field is dropped.
- [ ] 5xx responses are scrubbed, no stack traces or hostnames (CTL-DATA-03).
- [ ] No unbounded operations on the allowlist (CTL-DATA-04).

## G. Secrets

- [ ] Partner client auth method chosen and documented (CTL-SEC-01).
- [ ] Rotation playbook exists and emergency rotation tested in non-prod (CTL-SEC-02).
- [ ] No secret in source control / images / persisted env (CTL-SEC-03). Evidence: secret-scanner CI green.

## H. Operations

- [ ] Dashboard panels populated for >= 7 days from non-prod traffic (CTL-OPS-01).
- [ ] All alerts wired and each one has been triggered in a fire drill (CTL-OPS-02).
- [ ] Kill-switch drill executed end-to-end in <= 5 minutes (CTL-OPS-03).
- [ ] Production debug mode confirmed off (CTL-OPS-04).
- [ ] CI gate on response-shape change verified (CTL-OPS-05).
- [ ] Quarterly access review scheduled (CTL-OPS-08).
- [ ] All scenarios in the IR runbook (CTL-OPS-07) have a tabletop record.

## I. Threat model & sign-offs

- [ ] Threat model reviewed and signed off; high-residual-risk items (TM-IDP-01, TM-EDGE-06, TM-EDGE-02) have explicit mitigation plans active.
- [ ] All sign-offs in the matrix from `rollout-plan.md` recorded.
- [ ] Legal confirms DPA / partner contract is in force.

## J. Partner-side readiness

- [ ] Partner has acknowledged the kill-switch policy and the comms path.
- [ ] Partner has tested with their non-production credentials end-to-end at least once.
- [ ] Partner contact list (technical + security) is recorded and reachable out-of-band.

## Decision

If any box is unchecked: **NO-GO.** Document the gap, schedule a follow-up, do not allow partner traffic.

If all boxes are checked: **GO**, with the rollback plan in `rollout-plan.md` § "Rollback" pre-loaded for the on-call.
