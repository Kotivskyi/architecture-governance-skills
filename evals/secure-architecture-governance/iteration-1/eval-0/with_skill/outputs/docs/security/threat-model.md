# Threat Model

## Scope

- System or feature: Partner-facing exposure of a subset of the internal Admin API over the public internet, authenticated via OAuth2 client credentials.
- Owner: Platform Security Architecture (security-arch@example.com)
- Date: 2026-05-06
- Reviewers: API platform lead, Identity & Access Management lead, SRE on-call lead, Partner Engineering lead, Security Operations Center (SOC).
- Related S-ADRs: S-ADR-001 (Public exposure pattern via API gateway + reverse proxy DMZ), S-ADR-002 (OAuth2 client credentials flow with per-partner scopes), S-ADR-003 (Per-partner least-privilege role replacing shared admin role), S-ADR-004 (Tamper-evident audit log + rate limiting + WAF), S-ADR-005 (Secret storage and partner credential lifecycle).

## Architecture Snapshot

- Components in scope:
  - Internal Admin API (existing service, currently VPC-internal only).
  - New API Gateway / Reverse Proxy in a public DMZ (terminates TLS, enforces auth, rate limits, request validation).
  - OAuth2 Authorization Server (issues partner client-credential tokens with scopes).
  - Partner Allowlist / Policy Decision Point (PDP) — maps `client_id` → tenant, scopes, rate-limit class, allowed source IPs.
  - Audit Log Pipeline (append-only store: gateway → log aggregator → WORM-class retention).
  - Web Application Firewall (WAF) in front of the gateway.
  - Secrets store (cloud KMS-backed vault) for client secrets / signing keys.
  - SIEM and alerting (consumes audit + WAF + gateway logs).
- External actors and systems:
  - Partner backend services (programmatic clients only; no end users in this flow).
  - Internal operators (existing admin users — unchanged path through the VPC).
  - Threat actors on the public internet (opportunistic and targeted).
  - Compromised partner: legitimate credentials misused by an attacker who has compromised the partner's environment.
- Data classifications handled (public, internal, confidential, restricted):
  - Admin API resources today carry **internal** and **confidential** data (configuration, tenant metadata, operational controls). At least one endpoint subset that the partner needs returns **confidential** data (partner-tenant configuration). No **restricted** data (PII/PCI/PHI) is in scope; if a partner endpoint would return restricted data it is excluded from the partner-exposed subset (see Follow-Up).

## Trust Boundaries

| ID | Boundary | Crossing direction | Data classification | Validation point |
|----|----------|--------------------|---------------------|------------------|
| TB-1 | Public internet → DMZ (WAF + API Gateway) | Inbound | Confidential (request body may carry tenant identifiers); responses may carry confidential data | WAF (L7 signatures, anomaly), TLS 1.2+ termination at gateway, OAuth2 token validation, schema validation, rate limit, IP allowlist |
| TB-2 | DMZ (API Gateway) → Internal Admin API (VPC) | Inbound to VPC | Confidential | mTLS between gateway and Admin API, signed internal JWT carrying partner identity + scopes, per-route authorisation check, request schema re-validation |
| TB-3 | API Gateway → OAuth2 Authorization Server | Bidirectional (token introspection / JWKS fetch) | Internal | mTLS, JWKS pin, network policy restricts egress |
| TB-4 | API Gateway / Admin API → Audit Log Pipeline | Outbound | Confidential (request metadata, partner identity) | Authenticated, integrity-protected (HMAC or signed events), append-only sink |
| TB-5 | Partner backend → OAuth2 Authorization Server (token endpoint) | Inbound | Confidential (client secret in transit) | TLS 1.2+, client-credential authentication (preferably `private_key_jwt` rather than `client_secret_post`), rate limit on `/token`, IP allowlist |
| TB-6 | Operators / build pipelines → Secrets store | Outbound (read) | Restricted (secrets) | Workload identity, KMS-backed access policy, full audit |

## STRIDE × CIA Matrix

For each STRIDE category, list the identified threats and mark the CIA impact (C / I / A — one or more) and a coarse risk score (Low / Medium / High / Critical).

| ID | STRIDE category | Threat | C | I | A | Risk |
|----|-----------------|--------|---|---|---|------|
| T-1 | Spoofing | Attacker forges partner identity by stealing or guessing OAuth2 client secret (e.g. exfiltrated from partner CI logs) and calls the Admin API as a legitimate partner. | C | I |   | High |
| T-2 | Spoofing | Attacker spoofs the gateway → Admin API hop because the Admin API still trusts in-VPC traffic without strong service identity (today there is no mTLS between the gateway and Admin API). | C | I |   | High |
| T-3 | Spoofing | OAuth2 token replay across audiences / environments (token issued for `partner-X` reused against an endpoint `partner-X` should not reach). | C | I |   | High |
| T-4 | Tampering | Attacker tampers with request payloads to mutate admin resources outside the partner's scope (e.g. tenant ID swap, mass-assignment) because partners share the single admin role. | C | I |   | Critical |
| T-5 | Tampering | In-flight request modification across the public internet if TLS is mis-configured (mixed-version proxies, downgraded ciphers). | C | I |   | Medium |
| T-6 | Tampering | Audit log tampering — attacker (or insider) deletes or rewrites events to hide abuse, given that today's logging is application-level only (no audit trail). | C | I | A | High |
| T-7 | Repudiation | Partner denies having issued a destructive admin call because there is no per-caller-bound, tamper-evident audit trail today. | C | I |   | High |
| T-8 | Repudiation | Internal operators repudiate actions because the existing shared admin role makes per-actor attribution impossible across the new partner traffic and existing internal traffic. |   | I |   | Medium |
| T-9 | Information disclosure | Over-exposed endpoints: the partner-allowed subset accidentally includes endpoints that return data outside the partner's tenant (broken object-level authorisation / BOLA). | C |   |   | Critical |
| T-10 | Information disclosure | Verbose error messages, stack traces, or internal hostnames returned to internet callers reveal infrastructure topology and aid follow-on attacks. | C |   |   | Medium |
| T-11 | Information disclosure | Secrets (client secrets, signing keys) leaked via mis-configured logs, environment dumps, or Git history. | C | I |   | High |
| T-12 | Denial of service | Volumetric or low-and-slow request flood from the internet exhausts Admin API resources (no rate limiting today), affecting internal operators as well as partners. |   |   | A | Critical |
| T-13 | Denial of service | Expensive-query abuse: legitimate-shape requests that trigger costly database operations (e.g. unbounded list endpoints) exhaust the backend. |   |   | A | High |
| T-14 | Denial of service | Authorization Server outage or token-introspection latency cascades into Admin API unavailability if introspection is on the hot path without caching. |   |   | A | Medium |
| T-15 | Elevation of privilege | Partner uses the shared admin role to perform actions outside its agreed scope because authorisation is role-based (single role) rather than scope/tenant-based. | C | I | A | Critical |
| T-16 | Elevation of privilege | Token scope confusion / scope upgrade — partner obtains a token whose scopes are broader than agreed (mis-configuration of the AS or scope mapping). | C | I | A | High |
| T-17 | Elevation of privilege | Lateral movement from a compromised Admin API host into other VPC services because the API still runs with broad in-VPC trust (network-level least privilege gap). | C | I | A | High |

## CAPEC References

For the highest-risk threats, reference the matching CAPEC attack patterns and note any pattern-specific mitigations.

| Threat ID | CAPEC ID(s) | Pattern name | Notes |
|-----------|-------------|--------------|-------|
| T-1 | CAPEC-560, CAPEC-600 | Use of Known Domain Credentials / Credential Stuffing | Rotate client secrets; prefer `private_key_jwt` (asymmetric) over shared client secret; bind tokens to source IP allowlist; alert on anomalous `client_id` usage. |
| T-3 | CAPEC-141, CAPEC-272 | Cache Poisoning / Protocol Manipulation (token replay variants) | Enforce `aud` and `iss` claim checks at the gateway and at the Admin API; short token lifetimes (≤15 min); reject tokens missing partner-bound `cnf` (mTLS-bound) where feasible; nonce/`jti` cache for replay window. |
| T-4 | CAPEC-153, CAPEC-39 | Input Data Manipulation / Manipulating Web Input to File-System Calls | Strict JSON-schema validation at the gateway and re-validation at the Admin API; deny unknown fields; tenant ID derived from token claims, never from request body. |
| T-6 | CAPEC-93, CAPEC-268 | Log Injection-Tampering-Forging / Audit Log Manipulation | Append-only / WORM-class log store; signed log records (HMAC chain or hash-chained log); separate write path from operator path; SIEM alert on log gaps. |
| T-7 | CAPEC-93 | Log Injection-Tampering-Forging | Same controls as T-6, plus include immutable per-call request ID returned to partner so disputes can be reconciled. |
| T-9 | CAPEC-1, CAPEC-122 | Accessing Functionality Not Properly Constrained by ACLs / Privilege Abuse (BOLA) | Per-tenant scoping derived from token; deny-by-default route allowlist per partner; contract tests that assert cross-tenant access returns 403. |
| T-12 | CAPEC-125, CAPEC-227 | Flooding / Sustained Client Engagement | Multi-tier rate limiting (per-IP, per-`client_id`, per-route); WAF anti-bot; circuit breaker between gateway and Admin API to protect internal callers. |
| T-13 | CAPEC-227, CAPEC-147 | Sustained Client Engagement / XML-style resource exhaustion (analogue) | Pagination caps, query-cost budgets, request-body size limits, timeout on backend calls. |
| T-15 | CAPEC-122, CAPEC-233 | Privilege Abuse / Privilege Escalation | Replace shared admin role with per-partner principal scoped to a least-privilege role; PDP/PEP enforces scope + tenant on every request. |
| T-16 | CAPEC-77 | Manipulating User-Controlled Variables (scope manipulation) | Scopes are server-issued only; no client-requested scope wins beyond the partner's pre-registered set; AS configuration reviewed in S-ADR-002. |
| T-17 | CAPEC-233, CAPEC-560 | Privilege Escalation / Use of Known Domain Credentials | Network policies restrict Admin API egress; workload identity for any backend calls; remove implicit VPC trust. |

## Mitigations

| Threat ID | Mitigation / accepted risk / deferral | Owner | Re-evaluation trigger |
|-----------|---------------------------------------|-------|-----------------------|
| T-1 | Mitigation: `private_key_jwt` client authentication preferred; if `client_secret` is used, rotate every 90 days, store only in partner's HSM/secret manager, IP allowlist per partner, anomaly alerting on `client_id` use (new IP / new UA / volume spike). See S-ADR-002, S-ADR-005. | IAM lead | Any partner credential incident; ≥6 months. |
| T-2 | Mitigation: mTLS between API Gateway and Admin API, signed internal JWT with `aud=admin-api` and partner-bound claims; Admin API rejects requests not bearing the gateway's client cert. See S-ADR-001. | API platform lead | Change to gateway topology; ≥12 months. |
| T-3 | Mitigation: short-lived tokens (≤15 min), `aud` + `iss` validation at both gateway and Admin API, `jti` replay cache for replay window, environment-segregated AS issuers. See S-ADR-002. | IAM lead | Any token-handling change; ≥12 months. |
| T-4 | Mitigation: tenant ID derived from token claims only; JSON-schema validation rejecting unknown fields; contract tests for cross-tenant write attempts; per-partner role denies any non-listed route. See S-ADR-003. | API platform lead | Any new partner-exposed route; per release. |
| T-5 | Mitigation: TLS 1.2+ minimum (1.3 preferred), HSTS, modern cipher suite allowlist, automated certificate rotation; quarterly TLS scan. | SRE lead | TLS scan finding; quarterly. |
| T-6 | Mitigation: append-only audit log to a WORM-class sink; per-event HMAC chained with previous event hash; SOC alert on hash-chain breaks or log-gap intervals. See S-ADR-004. | SOC lead | Any audit pipeline change; ≥6 months. |
| T-7 | Mitigation: every partner request gets an immutable request ID returned in the response; audit record links request ID, `client_id`, scope, source IP, decision; retention ≥12 months. See S-ADR-004. | SOC lead | Legal/contractual change; ≥12 months. |
| T-8 | Mitigation: replace shared admin role for internal callers with named workload identities + per-user identities; deferred for full internal rollout but **must** be in place before partner go-live for the partner code path. See S-ADR-003. | IAM lead | Partner go-live; ≥6 months thereafter. |
| T-9 | Mitigation: explicit allowlist of partner-exposed routes at the gateway; per-route authorisation in the Admin API checks tenant claim against resource owner; automated BOLA tests in CI; pen-test before go-live. See S-ADR-003. | API platform lead | New partner-exposed route; before each release. |
| T-10 | Mitigation: error-handling middleware sanitises responses for external callers (generic message + correlation ID); detailed errors only in audit/SIEM; banner/header scrubber removes `Server`, `X-Powered-By`, internal hostnames. See arc42 §8.6. | API platform lead | Any error-handling change; ≥12 months. |
| T-11 | Mitigation: secrets only in cloud KMS-backed vault; CI secret-scanning (gitleaks) on PR and on push; logging library has redaction allowlist; periodic secret-rotation drill. See S-ADR-005, arc42 §8.8. | Security Eng | Any leak incident; ≥6 months. |
| T-12 | Mitigation: multi-tier rate limit (per-IP at WAF, per-`client_id` and per-route at gateway), budget alerts, circuit breaker isolating partner traffic from internal traffic, autoscaling caps to bound blast radius. See S-ADR-004. | SRE lead | Capacity event; quarterly. |
| T-13 | Mitigation: pagination cap (e.g. 100 items), max request size, server-side timeout (e.g. 5 s) per partner call, per-route cost budget; expensive-query endpoints excluded from the partner subset by default. | API platform lead | New partner route; per release. |
| T-14 | Mitigation: cache token introspection results within `exp`/`nbf`; prefer signed JWT validation via cached JWKS over remote introspection; AS multi-AZ with health checks. | SRE lead | AS topology change; ≥12 months. |
| T-15 | Mitigation: replace single shared admin role with per-partner principal mapped to a least-privilege role; PDP/PEP enforces (tenant, scope, route) on every call; deny-by-default. See S-ADR-003. | IAM lead | New partner; per partner onboarding. |
| T-16 | Mitigation: scopes are server-side configured per `client_id`; client-requested scopes intersected with allowed set; AS configuration covered by automated test; quarterly review of issued scopes. See S-ADR-002. | IAM lead | AS configuration change; quarterly. |
| T-17 | Mitigation: VPC network policies restrict Admin API egress to required dependencies; workload identity for backend calls; **deferred** broader internal lateral-movement hardening to the platform Zero Trust roadmap (re-evaluation trigger: 2026-Q4 review, or any incident involving lateral movement). See Zero Trust applicability note. | Platform Sec | 2026-Q4; any related incident. |

No threat is left without a mitigation, accepted-risk note, or deferral.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001, S-ADR-002, S-ADR-003, S-ADR-004, S-ADR-005.
- arc42 Section 8 sections affected: 8.1 (auth), 8.2 (authorisation), 8.3 (TLS/mTLS), 8.5 (input validation), 8.6 (error handling), 8.7 (audit/log), 8.8 (secrets), 8.10 (deployment hardening).
- ASVS controls and Level (web/API): targeting **OWASP ASVS v4.0.3 Level 2** for the partner-exposed surface. Specifically: V2 (Authentication), V3 (Session/Token, esp. V3.5 for tokens), V4 (Access Control, esp. V4.1 / V4.2 / V4.3 BOLA controls), V7 (Error Handling and Logging), V8 (Data Protection), V9 (Communications, TLS), V10 (Malicious Code / supply chain), V13 (API and Web Service).
- Supply-chain evidence entries: SBOM for gateway image and Admin API image, signed with cosign; VEX for any open CVE in the partner exposure path.

## Follow-Up

- Open threats:
  - T-17 lateral-movement hardening is deferred beyond partner go-live — explicitly accepted risk, tracked in the platform Zero Trust roadmap.
  - Restricted-data endpoints are excluded from the partner subset for v1; if a future partner use case needs PII/PCI/PHI, this threat model must be re-run with restricted-data classifications and an updated DPIA.
- Required architectural changes (must ship before partner go-live):
  - API Gateway in DMZ with WAF, TLS termination, OAuth2 token validation, rate limiting, route allowlist.
  - mTLS between gateway and Admin API.
  - Per-partner principal + per-partner least-privilege role; removal of partner traffic from the shared admin role.
  - Tamper-evident audit log pipeline with WORM-class retention and SIEM alerting.
  - Secrets store integration for partner credentials; rotation runbook.
  - Error-handling middleware sanitising external responses.
  - Pen-test of the partner-exposed surface (external + authenticated).
- Next threat-model review trigger: (a) any new partner onboarded with new endpoints, (b) any change to OAuth2 flow or AS, (c) addition of restricted-data endpoints, (d) at minimum, every 12 months, (e) any related security incident.
