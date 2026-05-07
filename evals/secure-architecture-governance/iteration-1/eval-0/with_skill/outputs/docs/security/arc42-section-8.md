# Security Architecture Cross-Cutting Concepts (arc42 Section 8)

## Context

- System or release: Internal Admin API — partner exposure release (v1).
- Owner: Platform Security Architecture
- Date: 2026-05-06
- Related S-ADRs: S-ADR-001, S-ADR-002, S-ADR-003, S-ADR-004, S-ADR-005.
- Related threat model entries: see `docs/security/threat-model.md` (T-1 through T-17).

## 8.1 Authentication

- User authentication mechanism (password + MFA, OIDC, SAML, mTLS, …): No human end-users on the partner path. Internal operators continue to authenticate to the Admin API via the existing internal IdP (federated SSO + MFA) over the VPC; partner-bound code paths reject operator identities (audience mismatch).
- Service-to-service authentication (mTLS, signed tokens, workload identity):
  - Partner → AS: OAuth2 client credentials with `private_key_jwt` preferred, `client_secret_basic` as transitional fallback (S-ADR-002).
  - Gateway → Admin API: **mTLS** (client cert issued by internal CA) plus a signed internal JWT carrying partner claims (S-ADR-001).
  - Workloads → vault, AS → JWKS publication: cloud workload identity (S-ADR-005).
- Credential storage (where; rotation policy): All runtime secrets in KMS-backed vault. Rotation cadences defined in S-ADR-005 (TLS ≤90 d; JWKS 90 d with overlap; audit signing 180 d; partner client secrets 90 d).
- Session establishment and revocation: No partner sessions in the bearer sense; OAuth2 access tokens are short-lived (≤15 min). Revocation = disable `client_id` at AS; immediate effect for new tokens, ≤15 min for outstanding tokens.

## 8.2 Authorisation

- Access control model (RBAC, ABAC, ReBAC, capability-based): Per-partner RBAC at the route/scope level, with mandatory tenant scoping (claim-driven) on data access. ABAC/ReBAC kept on roadmap (see S-ADR-003 alternatives).
- Policy decision point and policy enforcement point: Centralised PDP library; **first PEP** at the API gateway (rejects unknown routes/scopes early), **second PEP** at the Admin API (re-checks because TB-2 is a trust boundary in its own right).
- Privilege boundaries (least privilege application): Each partner's role contains only the routes/actions/scopes its contract requires. The shared admin role is retired for partner-reachable routes before partner go-live; phased migration for internal callers continues thereafter (S-ADR-003).
- Administrative-action approval flow: Production policy changes require four-eyes review and CI gating; emergency revocation (single-partner offboarding) follows the runbook owned by SOC and IAM.

## 8.3 Encryption in Transit

- Transport protocols and minimum versions (e.g. TLS 1.2+): Public surface accepts **TLS 1.2 minimum, TLS 1.3 preferred**; modern cipher allowlist; HSTS with `max-age` ≥ 6 months on the gateway hostnames; quarterly external TLS scan.
- Certificate management and rotation: Public certificates auto-renewed via ACME (e.g. Let's Encrypt or commercial ACME-compatible CA), certificate transparency logged. Internal mTLS certificates auto-renewed via internal CA; lifetime ≤ 90 days (S-ADR-005).
- Inter-service encryption boundaries: All hops in the partner request path use TLS or mTLS. No plaintext hop. The audit pipeline uses authenticated TLS to the WORM sink.
- Mutual TLS where required: Gateway ↔ Admin API; gateway ↔ AS (where supported by AS); workload ↔ vault per platform-default. Partner ↔ gateway mTLS is optional (used to bind tokens via RFC 8705 where partner supports it).

## 8.4 Encryption at Rest

- Storage encryption (database, object store, message queue, file system): All at-rest stores use platform default encryption with customer-managed keys. The audit log sink is encrypted and **WORM-locked**.
- Key management (KMS / HSM / Key Vault / Keychain): Cloud KMS backing the vault; envelope encryption for application-level encryption. JWKS signing keys and audit HMAC keys held in KMS; never extractable by application code.
- Key rotation cadence: KMS keys: at least annual rotation; JWKS 90 d (with overlap); audit signing 180 d; database encryption keys per platform default.
- Backup encryption: All backups encrypted with KMS-managed keys; backup retention separate from primary retention; quarterly restore drill.

## 8.5 Input Validation and Output Encoding

- Validation strategy at trust boundaries (allowlists, schema validation): JSON-schema validation at the gateway (TB-1) **and** at the Admin API (TB-2); deny unknown fields; tenant identifier always derived from token claims, never from request bodies.
- Output encoding strategy (HTML, JS, URL, SQL, shell): API responses are JSON only; the existing Admin API uses parameterised queries (no string-concatenation SQL); existing patterns confirmed via code review for partner-exposed endpoints.
- Centralised validation library or pattern (separation of concerns): Shared schema definitions consumed by both gateway and Admin API to keep validation symmetric; one source of truth per route.

## 8.6 Error Handling and Resilience

- Error categorisation (user-facing vs internal): Two error vocabularies — public (sanitised, generic codes + correlation ID) and internal (detailed, in audit + SIEM only). The gateway enforces the public vocabulary regardless of what the Admin API returns (T-10).
- No internal state, stack traces, or connection strings exposed externally: Enforced by the gateway error-handling middleware; verified by automated tests that probe failure paths.
- Fail-safe default behaviour: Auth/authz errors → deny; policy load failure → fail closed for partner traffic; audit-sink unavailability → buffered and bounded, then reject (S-ADR-004); circuit breaker opens before the Admin API saturates.
- Circuit-breaker, retry, timeout policies: Gateway → Admin API timeout 5 s (configurable per route); circuit breaker opens on sustained 5xx or latency breach; retries only on idempotent methods with bounded attempts and jittered backoff.

## 8.7 Logging and Monitoring

- Log categories (audit, security, application, access): Audit (mandatory, tamper-evident, WORM); security (auth/authz decisions, including denies); application (existing); access (gateway access logs).
- Log retention and integrity: Audit ≥ 12 months on WORM sink; HMAC-chained event records; SOC SIEM detects chain breaks and audit silence (S-ADR-004).
- Sensitive-data handling in logs (no secrets, no full PII): Logging library default-redacts known secret-shaped fields; redaction tests in CI with synthetic secrets; partner request bodies are **not** logged in cleartext beyond metadata.
- Alerting and incident escalation paths: SOC owns the partner-traffic SIEM detection set: anomalous `client_id` usage, IP allowlist breach, rate-limit thresholds, audit chain anomalies, AS errors, TLS scan regressions. PagerDuty rotation; runbook in `docs/security/runbooks/`.

## 8.8 Secrets and Configuration

- Secret store (Azure Key Vault, AWS Secrets Manager, macOS Keychain, Windows Credential Manager, HashiCorp Vault): Cloud KMS-backed vault; specific product per platform decision but all four candidates meet the criteria (S-ADR-005).
- Secret-injection mechanism (env vars, sidecar, mounted file): Workload identity → vault SDK at startup (and on rotation); short-lived in-memory only; no env vars, no mounted files for runtime secrets.
- Configuration tiering (default / per-environment / per-tenant): Default → per-environment overrides → per-partner overlay (rate limits, scopes, IP allowlist). All in versioned config; secrets referenced by name, never embedded.
- No secrets in source or Git-tracked config: Enforced by gitleaks in CI on PR, push, and weekly full-history scan. PR push protection blocks new commits introducing secrets.

## 8.9 Dependencies and Supply Chain

- Verified registries used: Internal Artifactory mirror of approved public registries (npm, PyPI, container registry, Maven). Direct public-registry pulls disabled in production builds.
- Lock files committed: Yes, all language ecosystems have lock files committed and CI-verified to match the resolved tree.
- Dependency-scanning automation (Renovatebot/Dependabot, Dependency Track, Scorecard): Renovate for PR-driven updates; OWASP Dependency-Track for ongoing CVE matching; OpenSSF Scorecard checks on critical OSS dependencies.
- Build provenance and SBOM artefact location: SBOM (CycloneDX) generated for the gateway image and the Admin API image at build; signed with cosign; stored alongside artefacts in the registry. Target SLSA Build Level 3 for the gateway and the Admin API.
- VEX disposition policy for known vulnerabilities: VEX statements published per known CVE; no release with unaddressed High/Critical CVEs in the partner exposure path; Medium/Low triaged within 30 days.

## 8.10 Deployment Security

- Build platform isolation: Builds run in ephemeral, isolated runners; no shared mutable state; secrets injected via OIDC short-lived tokens, not stored in CI variables.
- Artefact signing and verification: Cosign-signed images; admission controller verifies signatures and rejects unsigned images in production clusters.
- Deployment authentication (workload identity, OIDC tokens, signed manifests): GitOps deployment with signed commits and signed manifests; production deploys gated on review + green CI + signature verification.
- Runtime hardening (read-only file systems, dropped capabilities, network policies): Containers run non-root with read-only root filesystem; capabilities dropped to the minimum; seccomp/AppArmor profiles applied; network policies restrict egress to required dependencies (gateway → Admin API + AS + audit + vault; Admin API similarly bounded).
- Rollback and incident-response posture: Blue-green or canary deploys; rollback ≤ 5 min; incident runbooks for: partner credential compromise, gateway compromise, audit pipeline failure, AS outage. Incident commander rota active.

## Cross-References

- ASVS verification (with Level): Target **OWASP ASVS v4.0.3 Level 2** for the partner-exposed surface (V1 architecture, V2 authentication, V3.5 token-based session, V4 access control, V7 error handling and logging, V8 data protection, V9 communications, V10 malicious code, V11 business logic, V13 API and web service, V14 configuration).
- Zero Trust applicability note: `docs/security/zero-trust-applicability.md`.
- SAMM assessment entry: `docs/security/samm-assessment.md`.
