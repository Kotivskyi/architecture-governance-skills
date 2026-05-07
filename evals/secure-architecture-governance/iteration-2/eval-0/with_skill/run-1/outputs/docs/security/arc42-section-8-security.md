# Security Architecture Cross-Cutting Concepts (arc42 Section 8)

## Context

- System or release: Internal Admin API — partner exposure release.
- Owner: Admin API tech lead (with Platform Security as co-owner for this release).
- Date: 2026-05-06.
- Related S-ADRs: S-ADR-001, S-ADR-002, S-ADR-003.
- Related threat model entries: TB-1…TB-4; T-1…T-12 (`threat-model.md`).

## 8.1 Authentication

- User authentication mechanism (password + MFA, OIDC, SAML, mTLS, …):
  - **Partner (machine):** OAuth2 client credentials grant with `private_key_jwt` (RFC 7523) client authentication. Tokens are JWTs (`RS256`/`ES256`), TTL ≤ 10 minutes, audience `aud=admin-api-partner`, scope claim names the partner role. mTLS between partner and edge gateway is required as an independent layer (S-ADR-002).
  - **Internal callers (existing):** Unchanged in this release — token-based, mapped to the shared admin role. Migration to per-caller scoped roles is tracked separately (target Q3 2026).
- Service-to-service authentication (mTLS, signed tokens, workload identity):
  - **Edge gateway → admin API:** mutual TLS plus a signed internal request envelope carrying the resolved partner principal, request id, and authorisation context. The admin API verifies the envelope signature on every call (S-ADR-001).
  - **Admin API → audit log sink:** workload-identity-based authenticated write; sink only accepts append (S-ADR-003).
- Credential storage (where; rotation policy):
  - Authorisation server keys, partner public key, JWKS pin, mTLS keys, audit-logger workload credentials → platform secret store. Documented rotation cadence per material type; rotation runbook tested.
  - **No credentials in source or Git-tracked config.**
- Session establishment and revocation:
  - No interactive sessions. Token lifetime ≤ 10 min keeps the revocation window short. Authorisation server supports token revocation and client suspension; gateway introspection picks up revocation within the cache TTL (≤ 60 s).

## 8.2 Authorisation

- Access control model (RBAC, ABAC, ReBAC, capability-based):
  - RBAC with explicit, route-keyed scopes. Partner principal is bound to `partner.<partner-id>.<capability>` (initially `partner.acme.readonly`). Tenant-scoped queries are constrained to the partner's tenant where applicable.
- Policy decision point and policy enforcement point:
  - **PDP:** policy module inside the admin API; route → required-scope mapping is code, version-controlled, unit-tested.
  - **PEPs:** edge gateway (route allowlist + scope precondition) and admin API (authoritative scope check, deny-by-default).
- Privilege boundaries (least privilege application):
  - Partner principal **cannot** resolve to the shared admin role; mapping is structurally impossible (different audience claim, different role table).
  - Admin API service account is being scoped down to its required east-west targets (mitigation for T-12; full network-policy lockdown by Q3 2026).
- Administrative-action approval flow:
  - For the partner-reachable subset, no admin actions are exposed in the initial release (read-only scope). If a write capability is added later, it triggers a new threat-model entry, an S-ADR amendment, and review of approval requirements.

## 8.3 Encryption in Transit

- Transport protocols and minimum versions (e.g. TLS 1.2+):
  - TLS 1.2 minimum, TLS 1.3 preferred at all hops. Cipher suite policy follows the platform baseline; weak suites disabled.
- Certificate management and rotation:
  - Public-facing TLS certs from the platform's automated issuance pipeline (short-lived, auto-renewed). Internal mTLS certs from the workload-identity issuer; rotation cadence per platform standard.
- Inter-service encryption boundaries:
  - Internet → gateway (TLS), gateway → admin API (mTLS), admin API → audit log sink (TLS, mutually authenticated where the sink supports it). No plaintext hop on the partner-reachable path.
- Mutual TLS where required:
  - Required between partner and edge gateway (in addition to OAuth2), and between gateway and admin API.

## 8.4 Encryption at Rest

- Storage encryption (database, object store, message queue, file system):
  - Platform default at-rest encryption applies to the admin API's database and to the audit log sink's underlying storage. No new data store is introduced by this release that bypasses that default.
- Key management (KMS / HSM / Key Vault / Keychain):
  - Platform KMS; per-environment key per data store. Audit log sink uses a separate key from the operational database to limit blast radius of a key compromise.
- Key rotation cadence:
  - Per platform standard. OAuth2 signing-key rotation triggers a JWKS refresh policy review in the gateway.
- Backup encryption:
  - Backups inherit at-rest encryption keys; backup access is audited; audit log backups go to a WORM tier.

## 8.5 Input Validation and Output Encoding

- Validation strategy at trust boundaries (allowlists, schema validation):
  - At the gateway: route allowlist; per-route request schema validation (e.g. JSON Schema / OpenAPI-derived). At the API: re-validation of request shape and authorisation, deny-by-default.
- Output encoding strategy (HTML, JS, URL, SQL, shell):
  - JSON responses; framework-managed encoding for any in-payload structured fields; parameterised queries for any database access on the partner-reachable code paths (existing project standard, re-asserted as a precondition for go-live).
- Centralised validation library or pattern (separation of concerns):
  - Schema validation library used uniformly at gateway and API; route-specific schemas live alongside the route definitions.

## 8.6 Error Handling and Resilience

- Error categorisation (user-facing vs internal):
  - External (partner-facing) errors are mapped to a stable code vocabulary (`auth.invalid_token`, `auth.scope_denied`, `rate.exceeded`, `request.invalid`, `server.error`). Each carries the server-issued request-id; nothing else internal.
- No internal state, stack traces, or connection strings exposed externally:
  - Gateway strips upstream error bodies and substitutes the stable code. Stack traces and internal hostnames are logged internally only (T-8 mitigation).
- Fail-safe default behaviour:
  - Unknown route → 404 at gateway (never forwarded). Authorisation indeterminate → deny. Audit-log write failure → request fails closed (alert raised); the partner is not silently served if audit cannot be recorded.
- Circuit-breaker, retry, timeout policies:
  - Gateway → API timeouts shorter than gateway → partner timeouts; partner cannot hold gateway resources by stalling the upstream. Circuit breaker on partner → API path sheds partner traffic before internal (S-ADR-003).

## 8.7 Logging and Monitoring

- Log categories (audit, security, application, access):
  - **Audit (canonical, WORM):** ingress event (gateway), authorisation decision (API), authentication failures, rate-limit decisions, key/policy administrative changes.
  - **Security telemetry:** anomaly signals (geo/ASN drift on partner client, repeated 401/403, near-quota patterns).
  - **Application/operational:** existing channel; not the system of record for audit.
- Log retention and integrity:
  - Audit retention ≥ longer of partner-contract requirement and project compliance baseline. Append-only sink; daily out-of-band integrity verification with alerting (S-ADR-003).
- Sensitive-data handling in logs (no secrets, no full PII):
  - Schema is server-set and field-allowlisted: client-id, key-id, route, scope, decision, outcome code, request-id, timing. Tokens, secrets, request bodies, and full PII are not logged. Redaction-on-write enforced.
- Alerting and incident escalation paths:
  - Page SecOps on integrity-chain failure, sustained authentication failures from partner client, scope-denied bursts (possible misconfig or probing), and rate-limit saturation. Standard SRE escalation otherwise.

## 8.8 Secrets and Configuration

- Secret store (Azure Key Vault, AWS Secrets Manager, macOS Keychain, Windows Credential Manager, HashiCorp Vault):
  - Platform-standard secret store used for OAuth2 keys, mTLS material, partner public key, audit-logger credentials.
- Secret-injection mechanism (env vars, sidecar, mounted file):
  - Workload-identity-based fetch at startup; rotated material picked up on rotation (gateway) or scheduled refresh (API). No secrets in container images.
- Configuration tiering (default / per-environment / per-tenant):
  - Per-environment values for issuer, JWKS, gateway address. Per-partner block for client-id, scope, rate-limit profile, IP allowlist.
- No secrets in source or Git-tracked config:
  - Enforced by repository scanning and pre-commit hooks; verified before partner go-live.

## 8.9 Dependencies and Supply Chain

- Verified registries used:
  - Platform-internal package proxy / verified upstream registries only.
- Lock files committed:
  - Yes (existing project standard); re-asserted as a go-live gate.
- Dependency-scanning automation (Renovatebot/Dependabot, Dependency Track, Scorecard):
  - Existing automation extended to cover the gateway image and any new OAuth2/JWT and audit-pipeline libraries.
- Build provenance and SBOM artefact location:
  - SBOM and SLSA provenance (≥ Level 2 target) attached to each release artefact in the CI artefact store. Gateway image must be signed.
- VEX disposition policy for known vulnerabilities:
  - Standing policy: any high/critical CVE in a partner-reachable component blocks release until mitigated or formally VEX-dispositioned.

## 8.10 Deployment Security

- Build platform isolation:
  - Existing hardened build pipeline; no privileged build steps; reproducible where supported.
- Artefact signing and verification:
  - All container images signed; deploy admission verifies signatures and provenance for partner-reachable workloads.
- Deployment authentication (workload identity, OIDC tokens, signed manifests):
  - Workload identity for deploy; manifests reviewed and approved through the standard change process; gateway config changes (especially route allowlist) require a documented reviewer.
- Runtime hardening (read-only file systems, dropped capabilities, network policies):
  - Gateway and admin API run with read-only root, dropped Linux capabilities, non-root users. Network policies restrict admin API ingress to the gateway's workload identity. Egress filtering on admin API is being scoped down (T-12 follow-up; full lockdown by Q3 2026).
- Rollback and incident-response posture:
  - Gateway can black-hole partner traffic without redeploying the API. Admin API can be rolled back independently. Incident runbook treats the audit log sink as the canonical timeline source.

## Cross-References

- ASVS verification (with Level): target **ASVS Level 2** for the partner-exposed surface — V1, V2, V3, V4, V7, V8, V11, V13.
- Zero Trust applicability note: see `zero-trust-applicability.md` (decision: **Partial — applicable, with documented gaps and dated planned actions**).
- SAMM assessment entry: deferred to next quarterly SAMM review; this release is an input to that review.
