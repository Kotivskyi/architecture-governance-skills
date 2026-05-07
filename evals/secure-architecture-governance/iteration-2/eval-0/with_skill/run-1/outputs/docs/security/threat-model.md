# Threat Model

## Scope

- System or feature: Internal Admin API — partner exposure (curated subset over public internet, OAuth2 client credentials).
- Owner: Platform Security / Admin API maintainers.
- Date: 2026-05-06.
- Reviewers: Platform Security, Admin API tech lead, Partner Integrations, SRE, Compliance.
- Related S-ADRs: S-ADR-001, S-ADR-002, S-ADR-003.

## Architecture Snapshot

- Components in scope:
  - **Edge Gateway (new):** API gateway in a DMZ subnet, terminates TLS, enforces OAuth2 introspection, rate limiting, request/response shape allowlist, and forwards a small whitelisted route set to the admin API over mTLS.
  - **Authorisation Server (existing or new managed):** OAuth2 issuer for client-credentials grants. Owns the partner client registration and signing keys.
  - **Admin API (existing):** Currently runs inside the corporate VPC. Will receive a new authentication adapter that accepts the partner principal and a new scoped role.
  - **Audit Log Sink (new or upgraded):** Append-only, tamper-evident store for security and audit events (write-once / hash-chained / object-lock equivalent).
  - **Rate-limit and quota store:** Per-client counters used by the edge gateway (e.g. Redis or gateway-native).
  - **Internal callers:** Other corporate services that already use the admin API with the shared admin role. Unchanged data path; their authorisation model is tightened as a side effect (see S-ADR-002).
- External actors and systems:
  - **Partner application** (machine client) — only legitimate external caller.
  - **Public internet attackers** — unauthenticated and authenticated-but-malicious.
  - **Compromised partner credentials** — separate threat actor profile.
  - **Insider with shared-admin-role access** — pre-existing risk made more acute by audit gap.
- Data classifications handled (public, internal, confidential, restricted):
  - Admin operation requests/responses → **confidential**.
  - OAuth2 client secret, signing keys, mTLS private keys → **restricted**.
  - Audit log content → **confidential** (may include identifiers, request metadata).
  - Rate-limit counters and operational telemetry → **internal**.

## Trust Boundaries

| ID | Boundary | Crossing direction | Data classification | Validation point |
|----|----------|--------------------|---------------------|------------------|
| TB-1 | Public internet → Edge Gateway (DMZ) | Inbound only | Confidential (request) | TLS termination, OAuth2 token validation (JWT signature + introspection), schema allowlist, rate-limit check, WAF rules. |
| TB-2 | Edge Gateway (DMZ) → Admin API (corporate VPC) | Inbound (gateway → API) | Confidential | Mutual TLS between gateway and API; principal carried as signed internal token (audience-bound) re-validated at API; route allowlist re-applied. |
| TB-3 | Partner principal → scoped-role authorisation inside Admin API | Logical, in-process | Confidential | Policy enforcement point (PEP) in API: rejects any operation outside the partner-scoped role; cannot fall back to shared admin role. |
| TB-4 | Admin API → Audit Log Sink | Outbound | Confidential | Authenticated write (workload identity); content schema validated; sink rejects updates/deletes (append-only). |

## STRIDE × CIA Matrix

| ID | STRIDE category | Threat | C | I | A | Risk |
|----|-----------------|--------|---|---|---|------|
| T-1 | Spoofing | Attacker forges OAuth2 access token (weak signing key, accepted alg `none`, JWKS poisoning) and impersonates the partner client. | C | I | | High |
| T-2 | Spoofing | Stolen partner client secret used from arbitrary IP — no proof-of-possession, no IP allowlist, no mTLS to the authorisation server. | C | I | | High |
| T-3 | Spoofing | Internal caller bypasses gateway by reaching admin API directly inside VPC and replays a partner token (or vice versa). | C | I | | Medium |
| T-4 | Tampering | Request manipulation between gateway and admin API (no mTLS, plaintext intra-VPC) alters parameters of a privileged operation. | | I | | High |
| T-5 | Tampering | Audit log entries modified or deleted to hide misuse — current log infrastructure is application-level, mutable, no integrity protection. | | I | | Critical |
| T-6 | Repudiation | Partner denies performing a destructive admin action; system cannot prove which client and which key invoked it because today's logs lack principal, request id, and integrity. | | I | | Critical |
| T-7 | Information disclosure | Curated subset is too broad; partner reads admin endpoints that return data about other tenants/customers (current shared admin role grants broad read). | C | | | Critical |
| T-8 | Information disclosure | Verbose error responses (stack traces, internal hostnames, query fragments) leak internal topology to the partner / internet. | C | | | Medium |
| T-9 | Denial of service | Unbounded request rate from partner (or partner credential compromise) exhausts admin API thread pool / database connections — there is currently no rate limiting. | | | A | High |
| T-10 | Denial of service | Slowloris / large-body / deeply nested JSON attacks on the public ingress consume gateway resources and starve legitimate internal traffic. | | | A | Medium |
| T-11 | Elevation of privilege | Partner principal mapped to the existing shared admin role and acquires write/destructive endpoints never intended for external use. | C | I | A | Critical |
| T-12 | Elevation of privilege | Compromised partner credential pivots from admin API into corporate VPC (lateral movement) because the API runs as a high-privilege service account with broad east-west reach. | C | I | A | High |

## CAPEC References

| Threat ID | CAPEC ID(s) | Pattern name | Notes |
|-----------|-------------|--------------|-------|
| T-1 | CAPEC-593, CAPEC-475 | Session Hijacking; Signature Spoofing by Improper Validation | Enforce strong asymmetric signing (`RS256`/`ES256`); reject `alg: none`; pin JWKS source; introspect short-lived tokens at the gateway. |
| T-2 | CAPEC-560, CAPEC-555 | Use of Known Domain Credentials; Remote Services with Stolen Credentials | Bind partner client to mTLS or DPoP / private-key-jwt; restrict by source IP/ASN; short token TTL; alert on geo/ASN anomalies. |
| T-5 | CAPEC-268, CAPEC-81 | Audit Log Manipulation; Web Logs Tampering | Append-only sink with object-lock or hash-chained entries; out-of-band integrity verification; logger has write-only credentials. |
| T-6 | CAPEC-93 | Log Injection-Tampering-Forging | Structured logging with server-set fields (principal, request-id, decision); reject client-controlled log fields; sign log batches. |
| T-7 | CAPEC-122, CAPEC-1 | Privilege Abuse; Accessing Functionality Not Properly Constrained by ACLs | Replace shared admin role with explicit partner scope; route allowlist at gateway; deny-by-default at API. |
| T-9 | CAPEC-125, CAPEC-227 | Flooding; Sustained Client Engagement | Per-client and per-route token-bucket; burst caps; circuit breaker into admin API; quotas enforced at gateway and re-checked at API. |
| T-11 | CAPEC-233, CAPEC-122 | Privilege Escalation; Privilege Abuse | Authorization decisions on every request, deny-by-default, no role inheritance from internal callers; explicit partner audience claim required. |
| T-12 | CAPEC-115, CAPEC-233 | Authentication Bypass; Privilege Escalation | Reduce admin API service account to least privilege; egress filtering; network policies isolating admin API from sensitive east-west targets. |

## Mitigations

| Threat ID | Mitigation / accepted risk / deferral | Owner | Re-evaluation trigger |
|-----------|---------------------------------------|-------|-----------------------|
| T-1 | **Mitigation.** Authorisation server enforces `RS256`/`ES256` only; gateway pins JWKS endpoint and verifies `iss`, `aud`, `exp`, `nbf`; introspection on every request for the partner client; token TTL ≤ 10 min. (S-ADR-002) | Auth Platform | Any change to issuer; any token-format change; annual review. |
| T-2 | **Mitigation.** Partner client uses `private_key_jwt` client authentication (not shared secret), plus IP allowlist on the token endpoint, plus mTLS terminating at the gateway. Anomaly alerts on geo/ASN drift. (S-ADR-002) | Auth Platform | Partner network change; suspected credential compromise. |
| T-3 | **Mitigation.** Network policy: admin API only accepts traffic from edge gateway service identity. Internal callers migrated to their own scoped roles in a separate work item; until then their tokens carry an `aud=internal` claim and the API rejects partner tokens reaching it via internal paths and vice versa. (S-ADR-001, S-ADR-002) | SRE + Admin API | Internal-caller migration plan slips beyond Q3; any incident of cross-audience token use. |
| T-4 | **Mitigation.** mTLS gateway↔API; signed internal request envelope carrying caller identity and request id; API verifies envelope signature on every call. (S-ADR-001) | Admin API | Cert-rotation tooling change; any in-cluster MITM finding. |
| T-5 | **Mitigation.** Tamper-evident audit log: append-only sink with object-lock / hash-chain; logger has write-only credentials; integrity verifier runs daily and alerts on chain breaks. (S-ADR-003) | SRE + SecOps | Storage-backend change; any failed integrity verification run. |
| T-6 | **Mitigation.** Every request gets a server-issued request-id, principal (client id + key id), authorisation decision, route, and outcome captured in the audit log. Response carries the request-id so the partner can quote it; the system can prove or disprove an action. (S-ADR-003) | Admin API + SecOps | Schema change to audit events; any dispute that cannot be resolved from logs. |
| T-7 | **Mitigation.** Explicit route allowlist at the gateway (only the curated subset is reachable). API-side authorisation re-checks that the route belongs to the partner scope; queries are constrained to the partner's tenant scope where applicable; broad list endpoints either get a tenant filter or are excluded. (S-ADR-001, S-ADR-002) | Admin API + Partner Integrations | Any new route requested by partner; quarterly route review. |
| T-8 | **Mitigation.** Gateway maps internal errors to a stable external error vocabulary (code + request-id, no internal detail). API stack-trace logging stays internal-only. (arc42 §8.6) | Admin API | New error class added; any leaked-detail finding. |
| T-9 | **Mitigation.** Per-client token-bucket at the gateway (steady rate + burst); per-route quotas; circuit breaker that sheds partner traffic before internal traffic; quotas re-enforced at the API as defense in depth. (S-ADR-003) | SRE | Partner traffic profile change; any near-saturation incident. |
| T-10 | **Mitigation.** Edge gateway enforces request-size, header-size, body-depth, and idle-timeout limits; WAF rules for known abuse shapes. | SRE | WAF ruleset change; new abuse pattern observed. |
| T-11 | **Mitigation.** Dedicated `partner.readonly.<scope>` role; partner principal can never resolve to the shared admin role. Authorisation policy is deny-by-default; route → required-scope mapping is unit-tested. (S-ADR-002) | Admin API | New endpoint added; role-mapping change. |
| T-12 | **Partial mitigation + deferred.** Admin API service account scope-down to required east-west targets begins immediately; full network-policy lockdown deferred to next quarter. **Re-evaluation trigger:** end of Q3 2026, or any lateral-movement finding in red-team exercise. (S-ADR-001) | SRE + SecOps | Q3 2026 review; any lateral-movement finding. |

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001, S-ADR-002, S-ADR-003.
- arc42 Section 8 sections affected: 8.1, 8.2, 8.3, 8.5, 8.6, 8.7, 8.8, 8.10.
- ASVS controls and Level: target **ASVS Level 2** for the partner-exposed surface — V1 (Architecture), V2 (Authentication), V3 (Session/Token), V4 (Access Control), V7 (Error/Logging), V8 (Data Protection), V11 (Business Logic / Anti-Automation), V13 (API).
- Supply-chain evidence entries: gateway and any new SDKs added to the project SBOM; signed images for gateway and API; dependency scan must be clean before partner go-live (see arc42 §8.9).

## Follow-Up

- Open threats:
  - T-12 lateral-movement scope-down only partial at go-live; full network-policy lockdown tracked to Q3 2026.
  - Internal callers still on the shared admin role — migration to per-caller scoped roles is a separate work item; tracked, not blocking partner go-live, but increases blast radius if T-3 is exploited.
- Required architectural changes:
  - Stand up edge gateway in DMZ; introduce mTLS between gateway and admin API.
  - Stand up tamper-evident audit log sink and migrate security/audit events off the application logger.
  - Introduce per-client rate-limit and quota enforcement.
  - Introduce the `partner.readonly.<scope>` role and the route → scope policy.
- Next threat-model review trigger:
  - Any new partner onboarded.
  - Any new route added to the partner allowlist.
  - Any change to the OAuth2 issuer or client-authentication method.
  - Any security incident on the partner-exposed path.
  - Otherwise, annual review.
