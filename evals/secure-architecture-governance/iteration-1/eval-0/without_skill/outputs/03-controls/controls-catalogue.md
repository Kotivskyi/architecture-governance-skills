# Controls Catalogue

This catalogue is the **gate**. Every control listed here must be implemented and verified before partner traffic is allowed in production. Each control has:

- An ID (stable, referenced from threat model and rollout plan).
- A statement of what must be true.
- An acceptance test (how we prove it).
- An owner role.
- A failure mode (what should happen if the control is degraded).

Where a control's failure mode is "fail closed for partner traffic," that means the gateway must reject partner requests with a 5xx until the control is healthy again. Internal traffic is unaffected.

---

## CTL-AUTH-* — Authentication

### CTL-AUTH-01 — JWT signature verification

- **Statement:** The gateway verifies every inbound bearer JWT against the IdP's published JWKS. No exceptions, no bypass flag.
- **Acceptance test:** A token signed with a key not in the JWKS is rejected with 401. A token with `alg=none` is rejected. A token with a valid signature but for the wrong issuer is rejected.
- **Owner:** Platform / API gateway team.
- **Failure mode:** If JWKS cannot be fetched, gateway uses last-known-good for a bounded window (see CTL-AUTH-06), then fail-closed for partner traffic.

### CTL-AUTH-02 — Allowed-algorithms allowlist

- **Statement:** Only `RS256` (or the IdP-recommended asymmetric alg) is accepted. `none`, `HS*` and any symmetric alg are explicitly rejected.
- **Acceptance test:** Negative tests in CI: tokens with `alg=none`, `alg=HS256` (signed with the public key as secret), and `alg=RS512` (if not allowlisted) all return 401.
- **Owner:** Platform.
- **Failure mode:** N/A; static configuration.

### CTL-AUTH-03 — Token TTL bound

- **Statement:** Access tokens issued to the partner have a TTL of <= 15 minutes. No refresh tokens for client_credentials.
- **Acceptance test:** IdP configuration review; token introspection test confirms `exp - iat <= 900s`.
- **Owner:** IAM team.
- **Failure mode:** N/A.

### CTL-AUTH-04 — Claim validation

- **Statement:** Gateway validates `iss`, `aud`, `exp`, `nbf`, and `iat` on every request. `aud` must match the partner-API audience identifier; tokens not intended for this audience are rejected even if otherwise valid.
- **Acceptance test:** Negative tests for each missing/wrong claim return 401.
- **Owner:** Platform.
- **Failure mode:** Fail-closed.

### CTL-AUTH-05 — Clock skew bound

- **Statement:** Maximum accepted clock skew on `exp`/`nbf` is 60 seconds.
- **Acceptance test:** Configuration review.
- **Owner:** Platform.
- **Failure mode:** N/A.

### CTL-AUTH-06 — JWKS caching policy

- **Statement:** JWKS is cached at the gateway with a max-age <= 10 minutes. On JWKS fetch failure, last-known-good may be used for up to 1 hour, after which partner traffic fails closed.
- **Acceptance test:** Inject JWKS endpoint failure; confirm fail-closed behavior at the documented boundary.
- **Owner:** Platform.
- **Failure mode:** Fail-closed after the bounded grace period.

---

## CTL-AUTHZ-* — Authorization

### CTL-AUTHZ-01 — Default-deny scope-to-endpoint matrix

- **Statement:** A scope-to-endpoint matrix exists, is checked into source control, is the only thing that grants access at the gateway, and is default-deny. Endpoints not in the matrix are not reachable via the partner edge.
- **Acceptance test:** Calls to any endpoint not in the matrix return 404 (not 403). Adding a new endpoint requires a code change and review.
- **Owner:** Platform + Security review.
- **Failure mode:** If the matrix file is unavailable, fail-closed.

### CTL-AUTHZ-02 — Matrix is unit-tested

- **Statement:** CI runs a test that, for every (scope, endpoint) cell, asserts the expected allow/deny.
- **Acceptance test:** Matrix test runs on every PR. Coverage is 100% of cells.
- **Owner:** Platform.

### CTL-AUTHZ-03 — Internal API independently authorizes

- **Statement:** The internal API, on receiving a call from the `partner-edge` service principal, checks that the requested endpoint is in the partner-edge SP's permission set. Defense in depth — does not rely on the gateway alone.
- **Acceptance test:** Synthetic test: partner-edge SP attempts a non-allowlisted endpoint via mTLS direct call; returns 403.
- **Owner:** Internal API team.
- **Failure mode:** N/A; policy is local to the internal API.

### CTL-AUTHZ-04 — Endpoint allowlist is the single source of truth

- **Statement:** The list of partner-exposed endpoints is one artifact, used by (a) the gateway routing config, (b) the scope-to-endpoint matrix, (c) the partner-edge SP permission set, (d) the API documentation given to the partner. Drift between these is detected in CI.
- **Acceptance test:** Drift-detection job fails the build if the four artifacts disagree.
- **Owner:** Platform.

### CTL-AUTHZ-05 — Permissions as code

- **Statement:** The partner-edge SP's permissions, the OAuth2 client's registered scopes, and the gateway's scope-to-endpoint matrix are all defined as code, peer-reviewed, and change-controlled. No console/UI-only changes.
- **Acceptance test:** Audit of last 30 days of changes shows 100% via reviewed PRs.
- **Owner:** IAM + Platform.

### CTL-AUTHZ-06 — Drift detection on the partner-edge SP

- **Statement:** A scheduled job compares the live partner-edge SP permissions against the declared-as-code state and alerts on drift.
- **Acceptance test:** Manual drift induced in non-prod; alert fires within 1 hour.
- **Owner:** Security ops.

### CTL-AUTHZ-07 — Shared `admin` role is never in the partner path

- **Statement:** The shared internal `admin` role/identity is not used by the gateway, is not granted to the partner-edge SP, and is not bound to any partner-issued token.
- **Acceptance test:** Configuration review + automated check that the shared admin identity is not referenced in any partner-edge config.
- **Owner:** Security review.

---

## CTL-RL-* — Rate limiting

### CTL-RL-01 — Per-client rate limit

- **Statement:** Every partner client has a per-client request-per-second and burst budget enforced at the gateway.
- **Acceptance test:** Load test exceeding the configured RPS returns 429 with `Retry-After`.
- **Owner:** Platform.
- **Failure mode:** If the rate limiter store (e.g. Redis) is unavailable, the gateway either uses a per-instance fallback at a strict limit or fails closed for partner traffic.

### CTL-RL-02 — Per-endpoint rate limit

- **Statement:** Write/admin-action endpoints have a separate, lower limit than read endpoints. Configured per-endpoint.
- **Acceptance test:** Load test on a write endpoint hits 429 at the configured threshold even if the per-client total is not yet hit.
- **Owner:** Platform.

### CTL-RL-03 — Global / circuit breaker

- **Statement:** The gateway enforces a global cap on partner traffic forwarded to the internal API, sized so that internal callers always have headroom even at peak partner traffic. Above the cap, partner requests are 429'd.
- **Acceptance test:** Synthetic load shows internal callers maintain SLO during a partner traffic spike.
- **Owner:** Platform + SRE.

### CTL-RL-04 — Request size limits

- **Statement:** Maximum request body size, max URL length, max header size, and max pagination `limit` parameter are all enforced at the gateway.
- **Acceptance test:** Oversized request returns 413.
- **Owner:** Platform.

### CTL-RL-05 — Timeouts

- **Statement:** Gateway has a request timeout (e.g. 30s) and the internal API has its own (shorter or equal) timeout. Long-running endpoints are not in the partner allowlist.
- **Acceptance test:** Synthetic slow upstream returns 504 at the configured boundary.
- **Owner:** Platform.

---

## CTL-AUD-* — Audit

### CTL-AUD-01 — Per-request audit event

- **Statement:** Every partner-originated request produces a structured audit event containing at minimum: timestamp, request_id, client_id, scopes presented, endpoint, HTTP method, source IP, response status, latency, bytes_in, bytes_out, request body SHA-256 (not body), and `auth_result` enum.
- **Acceptance test:** Sample 100 requests across happy-path, 401, 403, 404, 429, 5xx; confirm one event per request with all fields populated.
- **Owner:** Platform + Security ops.
- **Failure mode:** See CTL-AUD-04.

### CTL-AUD-02 — Append-only / WORM sink

- **Statement:** The audit sink is append-only or WORM-equivalent (e.g. S3 with Object Lock in Compliance mode, or equivalent). Production-write IAM cannot delete or modify entries.
- **Acceptance test:** Attempt to delete an entry as the gateway's IAM identity, the audit-pipeline IAM identity, and a typical SRE IAM identity — all should fail.
- **Owner:** Security ops.

### CTL-AUD-03 — Retention

- **Statement:** Audit events are retained for at least 1 year (or longer if contractual/regulatory requirements apply). Retention is enforced by the storage layer, not by application config.
- **Acceptance test:** Storage policy review.
- **Owner:** Security ops.

### CTL-AUD-04 — Fail-closed on audit pipeline degradation

- **Statement:** If the gateway cannot enqueue an audit event (sink unavailable, buffer full beyond bounded threshold), partner traffic is rejected with 503. Internal traffic is unaffected.
- **Acceptance test:** Inject sink failure; confirm partner traffic returns 503 and internal callers see no change.
- **Owner:** Platform.

### CTL-AUD-05 — Internal API also emits its audit row

- **Statement:** The internal API emits its own audit row for any call originating from the partner-edge SP, correlated by `request_id`. This catches cases where the gateway and internal API disagree.
- **Acceptance test:** Mismatched events (gateway audit shows "200" but internal-API audit shows "denied") trigger an alert.
- **Owner:** Internal API team + Security ops.

### CTL-AUD-06 — Separation of duties on audit access

- **Statement:** No single role can both write to production AND modify/delete audit data. Audit-admin and prod-admin IAM groups are disjoint and reviewed quarterly.
- **Acceptance test:** IAM policy review.
- **Owner:** Security ops.

---

## CTL-NET-* — Network and transport

### CTL-NET-01 — WAF and DDoS protection at the edge

- **Statement:** A WAF is in front of the gateway with a baseline ruleset (OWASP CRT or vendor equivalent) and managed-rules subscriptions enabled. DDoS protection (vendor-managed) is on.
- **Acceptance test:** WAF logs show rule evaluations on synthetic SQLi/XSS probes; DDoS protection is documented as enabled.
- **Owner:** Platform.

### CTL-NET-02 — Header hygiene

- **Statement:** Gateway strips all `X-Forwarded-*`, `X-Partner-*`, and `X-Internal-*` headers from incoming partner requests before adding its own. Internal-trust headers (e.g. forwarded client_id, request_id) are signed by the gateway and verified at the internal API.
- **Acceptance test:** Synthetic request with spoofed `X-Internal-Caller` header is observed to be stripped before reaching the internal API.
- **Owner:** Platform.

### CTL-NET-03 — Bulkhead between partner and internal traffic

- **Statement:** The internal API's connection budget for the partner-edge SP is capped, and partner traffic shares no resource pool with internal traffic that would let it starve internal callers.
- **Acceptance test:** Stress test confirms internal callers' p99 latency does not regress beyond SLO during a partner traffic spike.
- **Owner:** Internal API team + SRE.

### CTL-NET-04 — mTLS between gateway and internal API

- **Statement:** The gateway authenticates to the internal API with a client certificate issued by internal PKI. Private key lives in a KMS/HSM, not on disk.
- **Acceptance test:** Configuration review; key never appears in any artifact, environment variable, or log.
- **Owner:** Platform + Security ops.

### CTL-NET-05 — mTLS rotation

- **Statement:** mTLS certificates are rotated on a documented schedule (max 1 year, target 90 days), and a rotation has been performed and observed end-to-end before go-live.
- **Acceptance test:** Successful rotation in non-prod with no traffic impact, runbook updated.
- **Owner:** Security ops.

### CTL-NET-06 — TLS configuration

- **Statement:** TLS 1.2 minimum (1.3 preferred) on the partner-facing listener; weak ciphers disabled; HSTS enabled.
- **Acceptance test:** SSL Labs (or equivalent internal scanner) returns A or A+.
- **Owner:** Platform.

### CTL-NET-07 — Internal API remains VPC-only

- **Statement:** The internal API has no public ingress and no public DNS record. Only the gateway (via the private network path) can reach it.
- **Acceptance test:** External port scan of the internal API's hostname returns no open ports.
- **Owner:** Network / SRE.

---

## CTL-DATA-* — Data handling

### CTL-DATA-01 — Endpoint-by-endpoint review

- **Statement:** Every endpoint added to the partner allowlist has a documented review covering: request schema, response schema, side effects, expected scope, expected rate-limit tier, and PII/sensitive-data classification of every response field.
- **Acceptance test:** Review document attached to each endpoint's PR; PR cannot merge without it.
- **Owner:** Endpoint-owning team + Security review.

### CTL-DATA-02 — Response shaping at the gateway

- **Statement:** The gateway applies a per-endpoint response-field allowlist, dropping fields not explicitly listed. Defense in depth against the internal API silently widening a response.
- **Acceptance test:** Add a new field to the internal response in non-prod; confirm gateway drops it until the allowlist is updated.
- **Owner:** Platform.

### CTL-DATA-03 — Generic error responses

- **Statement:** 5xx responses to the partner contain no stack traces, no internal hostnames, no library version strings. The body is a generic error code plus the request_id.
- **Acceptance test:** Force a 5xx in non-prod; confirm response body matches the documented schema.
- **Owner:** Platform.

### CTL-DATA-04 — No unbounded operations on the partner allowlist

- **Statement:** Endpoints with unbounded result sets, long-running compute, file uploads of arbitrary size, or admin actions affecting many records at once are excluded from the partner allowlist by default; inclusion requires explicit security review.
- **Acceptance test:** Allowlist review.
- **Owner:** Security review.

---

## CTL-SEC-* — Secrets and key management

### CTL-SEC-01 — Prefer asymmetric client auth

- **Statement:** The partner client authenticates to the IdP using `private_key_jwt` if supported. Shared `client_secret` is permitted only with documented justification and additional monitoring.
- **Acceptance test:** Onboarding ticket records the choice and justification.
- **Owner:** IAM.

### CTL-SEC-02 — Rotation playbook

- **Statement:** A documented playbook exists for rotating: partner client credentials, gateway -> internal API mTLS certs, IdP signing keys, gateway signing keys for internal headers. Each has a target rotation cadence and an emergency-rotation path.
- **Acceptance test:** Playbook reviewed; emergency rotation tested in non-prod.
- **Owner:** Security ops.

### CTL-SEC-03 — Secret storage

- **Statement:** No secret is stored in source control, in container images, in environment variables persisted at rest, or in plain config files. All secrets come from a secret manager / KMS at runtime.
- **Acceptance test:** Secret-scanning CI passes; runtime config review.
- **Owner:** Platform + Security ops.

---

## CTL-OPS-* — Operations

### CTL-OPS-01 — Monitoring dashboard

- **Statement:** A dashboard exists showing, at minimum: partner request rate (per client, per endpoint), 4xx/5xx rate, p50/p95/p99 latency, rate-limit-rejection rate, JWT-validation-failure rate, audit-pipeline backlog, internal API SLO impact attributable to partner traffic.
- **Acceptance test:** Dashboard linked from the runbook; populated for >= 7 days of non-prod traffic before go-live.
- **Owner:** SRE + Security ops.

### CTL-OPS-02 — Alerts

- **Statement:** Alerts fire on (a) sudden spike in 401/403 rate, (b) audit-pipeline backlog crossing threshold, (c) partner traffic exceeding global cap, (d) JWKS fetch failure, (e) drift detected on partner-edge SP, (f) mTLS cert nearing expiry, (g) internal API latency regression correlated with partner traffic.
- **Acceptance test:** Each alert has been triggered in a fire drill.
- **Owner:** SRE + Security ops.

### CTL-OPS-03 — Kill-switch / token deny-list

- **Statement:** Operators can revoke a partner client end-to-end in <= 5 minutes: deactivate at the IdP AND push the client_id (and optionally a token jti) to the gateway deny-list. Runbook exists.
- **Acceptance test:** Drill executed in non-prod end-to-end.
- **Owner:** Security ops.

### CTL-OPS-04 — No debug mode in production

- **Statement:** Production gateway and internal API have debug logging, verbose error responses, and request-body echo disabled.
- **Acceptance test:** Configuration review.
- **Owner:** Platform.

### CTL-OPS-05 — CI gate on response-shape change

- **Statement:** Any change to a partner-exposed endpoint's response schema fails the build until the per-endpoint review (CTL-DATA-01) is updated.
- **Acceptance test:** Synthetic response-shape change in CI fails the build.
- **Owner:** Platform.

### CTL-OPS-06 — Separation of duties

- **Statement:** Roles are separated such that: (a) the IAM admin who manages partner client registration cannot also modify audit data; (b) the SRE on-call for the gateway cannot single-handedly grant new scopes; (c) emergency break-glass actions are recorded with two-person authorization.
- **Acceptance test:** IAM policy review documenting each separation.
- **Owner:** Security ops.

### CTL-OPS-07 — Incident response runbook

- **Statement:** A runbook covers: suspected partner credential compromise, suspected mTLS key compromise, audit pipeline outage, partner-induced DoS, response-shape leak. Each has named owner, first-response steps, and a customer/partner communication template.
- **Acceptance test:** Each scenario has been tabletop-exercised once before go-live.
- **Owner:** Security ops.

### CTL-OPS-08 — Quarterly access review

- **Statement:** The partner client's registered scopes, the partner-edge SP's permissions, the endpoint allowlist, and the gateway scope-to-endpoint matrix are reviewed quarterly. Reviews are recorded.
- **Acceptance test:** First review scheduled before go-live; recurring calendar entry exists.
- **Owner:** Security ops + Partner program owner.

---

## Coverage matrix (controls vs. threats)

| Threat | Controls |
| --- | --- |
| TM-EDGE-01 | CTL-AUTH-01, CTL-AUTH-02, CTL-AUTH-04 |
| TM-EDGE-02 | CTL-AUTH-03, CTL-AUTH-05, CTL-OPS-03 |
| TM-EDGE-03 | CTL-NET-02 |
| TM-EDGE-04 | CTL-AUD-01, CTL-AUD-02, CTL-AUD-03 |
| TM-EDGE-05 | CTL-DATA-02, CTL-DATA-03, CTL-OPS-04 |
| TM-EDGE-06 | CTL-NET-01, CTL-RL-01..05, CTL-NET-03 |
| TM-EDGE-07 | CTL-AUTHZ-01, CTL-AUTHZ-02, CTL-AUTHZ-03 |
| TM-API-01  | CTL-NET-04, CTL-NET-05, CTL-AUTHZ-03 |
| TM-API-02  | CTL-AUTHZ-05, CTL-AUTHZ-06 |
| TM-API-03  | CTL-NET-02 |
| TM-API-04  | CTL-DATA-01, CTL-DATA-02, CTL-OPS-05 |
| TM-API-05  | CTL-DATA-04, CTL-RL-02, CTL-RL-05 |
| TM-IDP-01  | CTL-SEC-01, CTL-SEC-02, CTL-OPS-03, CTL-AUD-01 |
| TM-IDP-02  | (IdP vendor controls) + CTL-AUTH-06 |
| TM-IDP-03  | CTL-AUTHZ-05 |
| TM-AUD-01  | CTL-AUD-02 |
| TM-AUD-02  | CTL-AUD-02, CTL-AUD-06, CTL-OPS-06 |
| TM-AUD-03  | CTL-AUD-04 |

Every threat is covered by at least one control; most by several (defense in depth). Any future threat addition that does not have a corresponding control row is a sign-off blocker.
