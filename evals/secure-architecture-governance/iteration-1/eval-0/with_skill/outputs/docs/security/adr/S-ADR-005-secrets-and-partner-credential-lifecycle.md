# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-005
- Title: Secrets storage and partner credential lifecycle for the Admin API exposure
- Status: proposed
- Date: 2026-05-06
- Author(s): Security Engineering, IAM Lead

## Context

Exposing the Admin API to a partner adds two new classes of secret material to the system:

- **Partner credentials**: client secrets (where used) and the partner's public keys for `private_key_jwt`.
- **Internal trust material**: gateway TLS certificate, gateway↔Admin API mTLS certificates, audit signing keys, JWKS signing keys for the AS.

Today the Admin API runs in a VPC and treats internal service identity as implicit. There is no defined secret-rotation cadence for any of the new material, no documented partner credential lifecycle, and no automated detection for accidental secret commits.

## Decision

We will adopt the following:

1. **Single secrets store**: a cloud KMS-backed vault (e.g. AWS Secrets Manager / Azure Key Vault / HashiCorp Vault — choice deferred to platform decision but **must** be KMS-backed and audited). All runtime secrets, signing keys, and partner client secrets are stored there. **Never** in source, environment files committed to Git, or configuration repos.
2. **Workload identity for retrieval**: gateway, Admin API, AS, and audit pipeline retrieve secrets at startup (and on rotation events) using cloud-native workload identity (IAM role / managed identity). No long-lived static credentials are deployed alongside the workloads.
3. **Rotation cadences**:
   - TLS certificates (public-facing and mTLS): automated, short-lived (≤90 days) via ACME/internal CA.
   - JWKS signing keys: rotated every 90 days; overlapping JWKS exposure for at least one full token lifetime (≥15 min) to avoid validation gaps.
   - Audit HMAC / signing keys: rotated every 180 days; previous key retained for verification of historical events.
   - Partner client secrets (where used instead of `private_key_jwt`): rotated every 90 days, with a 7-day grace overlap; partners notified ≥14 days in advance.
   - Partner public keys (for `private_key_jwt`): partner-driven rotation; we accept and verify a partner-provided rotation announcement signed with the previous key (or via an out-of-band, contractually agreed channel).
4. **Onboarding**: partner onboarding registers a `client_id`, scopes, source-IP allowlist, rate-limit class, and either an uploaded public key or an issued client secret. The onboarding ticket is the documented evidence; the secret value itself is delivered to the partner via a one-time-secret link and immediately stored in our vault (write-only path; we keep only the hash needed to verify, where the AS supports that — otherwise the encrypted secret with strict access policy).
5. **Offboarding / revocation**: a single tested runbook revokes a partner end-to-end: disable `client_id` at the AS, rotate audit chain key (optional, only if compromise suspected), purge partner secret from vault, fence partner IPs at the WAF. Target: under 15 minutes from incident declaration.
6. **Secret-scanning in CI**: gitleaks or equivalent runs on every PR and on every push to protected branches. Push protection blocks commits introducing secrets. A periodic full-history scan runs weekly. A policy-violation finding is a release blocker.
7. **Logging redaction**: the logging library has a redaction allowlist (claims, headers, fields) configured by default; secret-shaped values are redacted; we test the redaction in CI with a fixture that includes synthetic secrets.

## Security and Architecture Implications

- Trust boundaries: TB-6 (workloads → secrets store) is an explicit, audited boundary; TB-5 (partner→AS) credentials are now lifecycle-managed.
- Defense in depth: vault access is workload-identity-only **and** access-policy-restricted **and** audited; secret leakage to logs is mitigated by redaction; secret leakage to Git is mitigated by scanning.
- Least privilege: each workload identity reads only the secrets it needs; no shared "admin" secret-fetching identity.
- Fail-safe defaults: missing secret at startup → service refuses to start; expired/about-to-expire secret → automated alert; CI secret-scan failure → PR blocked.
- Attack surface reduction: removes any historic patterns of secrets in env files, config repos, or CI variables.
- Separation of concerns: secret retrieval is a single library / sidecar pattern; not duplicated per workload.
- Secure configuration / secret handling: explicit subject of this S-ADR.
- Supply-chain implications: vault client libraries and gitleaks are dependencies — SBOM-tracked, CVE-monitored.

## Alternatives Considered

- **Environment variables only, deployed via CI variable store.** Trade-off: simplest. Rejected: CI variable stores are not KMS-backed in the way required; no rotation automation; no per-workload least privilege; long history of secrets-in-env incidents in similar systems.
- **Per-workload local key files mounted from a config store.** Trade-off: simple ops. Rejected: config stores typically lack KMS backing and fine-grained audit; rotation is manual; secrets at rest on workload disks expand the attack surface (T-11).
- **Hardware HSM for all signing keys.** Trade-off: maximum cryptographic assurance. Considered acceptable as the *backing* of the KMS for high-value keys (audit signing, JWKS) but not required at v1; we accept KMS-with-FIPS-validated-HSM-backing as equivalent for current threat level. Re-evaluation if regulatory environment changes.

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PS.1, PS.2, PS.3, PW.1 | `docs/security/arc42-section-8.md` §8.8 |
| `CWE Top 25` | Y | CWE-798 (hard-coded credentials), CWE-321 (hard-coded crypto key), CWE-522 (insufficiently protected credentials) | `docs/security/threat-model.md` (T-11) |
| `OWASP ASVS` (Level 1/2/3) | Y — Level 2 | V2.10 (service authentication), V6 (Stored Cryptography), V8 (Data Protection), V14.1.1 (build pipeline secrets), V14.3 (configuration) | `docs/security/arc42-section-8.md` §8.8 |
| `SBOM` / `VEX` / `SLSA` | Y | SBOM for vault clients and secret-scanner; SLSA build provenance for signing tooling | Artefact registry |
| `OWASP SAMM` | Y | Implementation → Secure Build, Secure Deployment | `docs/security/samm-assessment.md` |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 1, 4, 6 (resources, dynamic policy, dynamic authn/authz) | `docs/security/zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y | Annex I §1(j) (no exploitable known vulnerabilities); §2 (handle reported vulnerabilities) | This S-ADR |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.5.17 (authentication information), A.8.5 (secure authentication), A.8.24 (use of cryptography), A.8.31 (separation of dev/test/prod) | This S-ADR |
| Other (name) | N/A | N/A | N/A |

## Consequences

- Positive: predictable, auditable handling of all credential and key material; partner onboarding/offboarding is bounded and tested; secret leakage is detected before release.
- Negative / accepted trade-offs: vault is a critical dependency at startup time; partners that can only support `client_secret` add operational rotation work; build pipeline complexity grows slightly.
- Required follow-up work: choose specific vault product; implement onboarding/offboarding runbooks and rehearse them; integrate gitleaks into CI; document partner integration including key/secret lifecycle.
- Re-evaluation trigger (date, scope change, incident): (a) any secret-leakage incident; (b) any partner credential compromise; (c) regulatory change requiring HSM; (d) annual review.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001, S-ADR-002, S-ADR-004.
- Threat model entries: T-1, T-11.
- arc42 Section 8 sections affected: 8.1, 8.3, 8.4, 8.7, 8.8, 8.9, 8.10.
