# Threat Model — Partner-Facing Admin API

## 1. Method

STRIDE-per-element on the components in `../01-architecture/target-architecture.md`, plus an explicit abuse-case list. Risk is rated as `Likelihood x Impact` on a 1-5 scale; the residual rating assumes the controls in `../03-controls/controls-catalogue.md` are in place.

## 2. Assets

| ID | Asset | Why it matters |
| --- | --- | --- |
| A1 | Data accessible via the in-scope admin endpoints | Confidential; disclosure or tampering directly harms us or our customers. |
| A2 | Admin actions exposed via in-scope endpoints | Unauthorised execution = privilege escalation, data corruption, or service disruption. |
| A3 | The partner's client credentials | Compromise = attacker impersonates the partner. |
| A4 | The IdP signing keys | Compromise = attacker forges any token. Highest-blast-radius asset. |
| A5 | The mTLS keypair between gateway and internal API | Compromise = attacker can call the internal API as the partner-edge SP. |
| A6 | Audit log integrity | Without it, we cannot detect or investigate compromise. |
| A7 | Availability of the admin API for internal callers | Partner traffic must not degrade internal use of the same backend. |

## 3. Actors

| ID | Actor | Capability assumption |
| --- | --- | --- |
| T1 | External, opportunistic attacker | Can scan, fuzz, run credential stuffing, run DDoS. No prior knowledge. |
| T2 | External, targeted attacker | Knows the partner relationship exists, may social-engineer the partner, may obtain leaked tokens. |
| T3 | Compromised partner backend | Attacker has full control of legitimate partner credentials and can issue valid tokens. |
| T4 | Malicious partner insider | Same as T3 plus institutional knowledge of how the partner uses the API. |
| T5 | Malicious or careless internal user | Can misuse the shared admin role, exfiltrate via the partner edge, or weaken controls. |
| T6 | Compromised internal infrastructure | Attacker on our network attempts to reach the internal API or the audit sink. |

## 4. STRIDE table

Format: `ID | Element | STRIDE | Threat | Inherent risk | Mitigations | Residual risk`.

### Partner Edge / Gateway

| ID | STRIDE | Threat | Inherent | Mitigations | Residual |
| --- | --- | --- | --- | --- | --- |
| TM-EDGE-01 | S | Attacker presents a forged JWT (no/invalid signature, alg=none). | 5x5 | CTL-AUTH-01 (verify sig against IdP JWKS), CTL-AUTH-02 (pin allowed `alg`), CTL-AUTH-04 (verify `iss`, `aud`, `exp`, `nbf`). | 1x5 |
| TM-EDGE-02 | S | Token replay after expiry or after revocation. | 4x4 | CTL-AUTH-03 (short TTL), CTL-OPS-03 (gateway deny-list / token blocklist), CTL-AUTH-05 (clock skew bound). | 2x4 |
| TM-EDGE-03 | T | Request smuggling / header injection between client, gateway, and origin. | 3x4 | CTL-NET-02 (gateway normalises headers, strips/overrides `X-Forwarded-*`, signs internal headers), keep gateway and origin HTTP parsers aligned. | 1x4 |
| TM-EDGE-04 | R | Partner denies they made a destructive call. | 4x4 | CTL-AUD-01 (per-request audit with client_id, scope, endpoint, body hash, request_id), CTL-AUD-02 (append-only sink), CTL-AUD-03 (retention). | 1x4 |
| TM-EDGE-05 | I | Sensitive data leaks via verbose error pages, stack traces, or unfiltered response bodies. | 3x4 | CTL-DATA-02 (response shaping / allowlist of fields), CTL-DATA-03 (generic error responses on 5xx), CTL-OPS-04 (no debug mode in prod). | 1x4 |
| TM-EDGE-06 | D | Volumetric / L7 DDoS against the partner edge takes down internal admin API. | 5x5 | CTL-NET-01 (WAF/DDoS protection), CTL-RL-01..03 (multi-tier rate limits), CTL-NET-03 (gateway and internal API are isolated; internal API has its own connection pool budget for partner-edge SP — bulkhead). | 2x4 |
| TM-EDGE-07 | E | Bug in scope mapping lets a token with `reports.read` call a write endpoint. | 4x5 | CTL-AUTHZ-01 (default-deny scope-to-endpoint matrix), CTL-AUTHZ-02 (matrix is data-driven and unit-tested), CTL-AUTHZ-04 (internal API independently re-checks against allowlist). | 1x5 |

### Internal Admin API

| ID | STRIDE | Threat | Inherent | Mitigations | Residual |
| --- | --- | --- | --- | --- | --- |
| TM-API-01 | S | Anyone on the corporate network calls the internal API as the partner-edge SP using a stolen mTLS cert. | 3x5 | CTL-NET-04 (mTLS cert in HSM/KMS, not on disk), CTL-NET-05 (cert rotation), CTL-AUTHZ-03 (internal API checks SP and rejects partner-edge SP for non-allowlisted endpoints). | 1x5 |
| TM-API-02 | E | Partner-edge SP gets accidentally granted broader permissions over time (privilege creep). | 4x5 | CTL-AUTHZ-05 (SP permissions defined as code, peer-reviewed, periodically attested), CTL-AUTHZ-06 (drift detection alerts). | 1x4 |
| TM-API-03 | T | Internal API trusts gateway-supplied caller identity headers without verification. | 4x5 | CTL-NET-02 (gateway-signed headers, internal API verifies signature), strip any incoming `X-Partner-*` headers at the edge before forwarding. | 1x5 |
| TM-API-04 | I | A partner-exposed endpoint accidentally returns fields meant for internal callers only. | 4x4 | CTL-DATA-01 (endpoint is in scope only after explicit response-schema review), CTL-DATA-02 (gateway response shaping as a defense-in-depth), CTL-OPS-05 (response-shape diff alarms in CI). | 1x4 |
| TM-API-05 | D | Long-running or expensive admin endpoints are exposed and become a DoS vector. | 4x4 | CTL-DATA-04 (endpoint allowlist excludes any unbounded/expensive operation by default), CTL-RL-02 (per-endpoint quotas), timeouts at gateway and origin. | 2x3 |

### IdP / Token issuance

| ID | STRIDE | Threat | Inherent | Mitigations | Residual |
| --- | --- | --- | --- | --- | --- |
| TM-IDP-01 | S | Compromise of partner's `client_secret`. | 4x5 | CTL-SEC-01 (prefer `private_key_jwt`), CTL-SEC-02 (rotation), CTL-OPS-03 (revocation playbook), CTL-AUD-01 (anomaly detection on token use patterns). | 2x4 |
| TM-IDP-02 | S | Compromise of IdP signing key. | 1x5 | IdP-vendor controls (HSM-backed keys, key-rotation), out-of-band key rollover playbook, JWKS endpoint with caching boundaries (CTL-AUTH-06). | 1x5 |
| TM-IDP-03 | E | Misconfiguration grants partner client unintended scopes. | 3x5 | CTL-AUTHZ-05 (client-to-scope mapping defined as code), peer-reviewed, change-controlled. | 1x4 |

### Audit pipeline

| ID | STRIDE | Threat | Inherent | Mitigations | Residual |
| --- | --- | --- | --- | --- | --- |
| TM-AUD-01 | T | Attacker tampers with audit log to hide actions. | 4x5 | CTL-AUD-02 (append-only / WORM sink), separate IAM (only the audit pipeline writes; SREs can only read), object-lock retention. | 1x5 |
| TM-AUD-02 | R | Insider with both prod and audit access deletes evidence. | 3x5 | CTL-AUD-02, separation of duties: prod-write IAM and audit-admin IAM are disjoint (CTL-OPS-06). | 1x4 |
| TM-AUD-03 | D | Audit sink unavailable -> system either drops events or stalls. | 3x4 | CTL-AUD-04 (fail-closed for partner traffic on audit pipeline failure; internal traffic unaffected), buffered queue with bounded size and alerting. | 2x3 |

## 5. Abuse cases (narrative)

These are scenarios we explicitly designed against. Each maps to STRIDE rows above but is written as a story so reviewers can sanity-check the controls land where they need to.

1. **Stolen partner credentials.** Partner's secret is leaked in a public repo. Attacker mints valid tokens. We need: (a) detection from anomalous source-IP/scope-mix patterns in the audit log, (b) a kill-switch that does not require waiting for a token to expire, (c) keys we can rotate without an outage. Covered by TM-IDP-01, CTL-OPS-03, CTL-AUD-01.

2. **Bypass via direct-to-internal call.** Attacker on our corporate network tries to call the internal admin API directly, claiming to be the partner. Covered by TM-API-01/03: internal API only trusts `partner-edge` SP via mTLS, never trusts client-supplied identity headers, and the SP can only call allowlisted endpoints.

3. **Scope confusion / privilege escalation via the gateway.** Partner has `reports.read` and tries `POST /admin/users/{id}/disable`. Covered by TM-EDGE-07: scope-to-endpoint matrix is default-deny and the internal API independently rechecks.

4. **DoS amplification.** Partner (legitimately or compromised) hits a paginated endpoint with `limit=10000000`, or hammers a write endpoint. Covered by TM-EDGE-06 / TM-API-05: rate limits per endpoint, response-size limits, request-time-budget at gateway and origin.

5. **Repudiation in a customer-impacting event.** Something destructive happened; partner says it wasn't them. Covered by TM-EDGE-04: every request is recorded with client_id, request_id, scope, endpoint, body hash, source IP, response status. Append-only.

6. **Silent data-shape drift.** A new field is added to an internal API response, and that response is now reachable via the partner-exposed endpoint. The new field happens to be sensitive. Covered by TM-API-04: gateway has explicit response-field allowlist; CI alarms on response-shape change.

7. **Audit blinding.** Attacker compromises an SRE account and tries to delete audit log entries before exfiltrating. Covered by TM-AUD-01/02: WORM storage with object-lock; SRE accounts cannot delete; audit-admin and prod-admin are separated.

## 6. Highest-residual-risk items going into rollout

Even with all controls, these need active monitoring and a clearly owned response playbook:

- **TM-IDP-01** (partner credential compromise) — residual 2x4. Mitigation depends on detection signals in the audit pipeline; review during phase-1 rollout to confirm the signals work in practice.
- **TM-EDGE-06** (volumetric DoS) — residual 2x4. Depends on the chosen WAF/DDoS provider and the rate-limit tuning. Tune in phase-2.
- **TM-EDGE-02** (token replay between revocation and TTL) — residual 2x4. Mitigated by short TTL + deny-list, but the deny-list is a new operational primitive and needs a tested runbook (CTL-OPS-03).

These three items are explicit go-live questions in `../05-rollout/go-no-go-checklist.md`.
