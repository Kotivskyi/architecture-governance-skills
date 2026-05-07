# OWASP SAMM Assessment

## Context

- Team or project: Internal Admin API (with partner exposure release as the change driver).
- Reviewer: Platform Security Architecture
- Date: 2026-05-06
- SAMM version used: SAMM 2.0

This is a focused assessment scoped to what is relevant to the partner exposure release. It is **not** a full quarterly programme review; the next full review remains scheduled per the team cadence. Levels recorded reflect the state expected once the partner exposure work in S-ADR-001..005 has shipped.

## Maturity Snapshot

For each business function, record the current maturity level (0–3) of each security practice and a one-line evidence pointer.

### Governance

| Practice | Current level (0–3) | Evidence | Gap |
|----------|---------------------|----------|-----|
| Strategy & Metrics | 1 | Security goals named (CIA, non-repudiation) in `arc42-section-8.md`; basic SLO metrics on partner path. | No quantified security KPI dashboard yet. |
| Policy & Compliance | 1 | This S-ADR set; mapping to ASVS L2, NIST SSDF, ISO 27002, EU CRA. | No formal exception process documented. |
| Education & Guidance | 1 | Partner integration guide planned; engineering brown-bag on the new threat model planned. | No recurring secure-design training cadence. |

### Design

| Practice | Current level (0–3) | Evidence | Gap |
|----------|---------------------|----------|-----|
| Threat Assessment | 2 | STRIDE×CIA threat model with CAPEC references in `threat-model.md`; mitigations bound to S-ADRs. | Threat-modeling not yet a routine per-feature practice across the broader codebase. |
| Security Requirements | 2 | ASVS L2 baseline declared; per-route partner allowlist as policy. | No automated traceability from requirements to tests yet. |
| Security Architecture | 2 | S-ADR set, arc42 §8, Zero Trust note. | Broader platform Zero Trust plan still in roadmap (deferred). |

### Implementation

| Practice | Current level (0–3) | Evidence | Gap |
|----------|---------------------|----------|-----|
| Secure Build | 2 | SBOM, cosign signing, SLSA Build L3 target, lock files committed, isolated runners. | SLSA L3 not yet fully proven end-to-end. |
| Secure Deployment | 2 | GitOps with signed commits/manifests; admission-controller signature verification; runtime hardening (read-only FS, dropped caps, network policies). | Production change-control evidence retention needs a longer audit window. |
| Defect Management | 2 | Dependency-Track + Renovate; VEX disposition policy. | Coordinated vulnerability disclosure (CVD) process not yet partner-facing. |

### Verification

| Practice | Current level (0–3) | Evidence | Gap |
|----------|---------------------|----------|-----|
| Architecture Assessment | 2 | This S-ADR set + threat model + arc42 §8 + Zero Trust note. | No periodic external architecture review yet. |
| Requirements-driven Testing | 1 | BOLA tests, token-validation tests, redaction tests in CI. | Coverage matrix tying ASVS controls to specific tests is incomplete. |
| Security Testing | 2 | Pre-go-live external pen-test scheduled; load tests for rate limits; quarterly TLS scan; gitleaks; SIEM rule unit tests. | DAST is ad hoc; not yet integrated in CI. |

### Operations

| Practice | Current level (0–3) | Evidence | Gap |
|----------|---------------------|----------|-----|
| Incident Management | 2 | Runbooks for partner credential compromise, gateway compromise, audit pipeline failure, AS outage; PagerDuty rotation. | Quarterly tabletop programme starting with this release; not yet matured. |
| Environment Management | 2 | Build platform isolated; signing/verification; KMS-backed secrets. | TLS scan + dependency-status dashboard exists but is not yet a single posture view. |
| Operational Management | 1 | SOC owns SIEM detections; SLOs defined for partner path. | Routine partner-traffic abuse-pattern review is new and not yet a steady cadence. |

## Improvement Targets

| Practice | Current → Target | Action | Owner | Target date |
|----------|------------------|--------|-------|-------------|
| Strategy & Metrics | 1 → 2 | Publish a security KPI dashboard covering token-rejection rate, audit-chain health, gitleaks finding rate, dependency CVE backlog, partner-rate-limit utilisation. | Security Eng | 2026-Q3 |
| Education & Guidance | 1 → 2 | Add quarterly secure-design training; partner-integration guide published before go-live. | Platform Sec | 2026-Q3 |
| Threat Assessment | 2 → 3 | Make STRIDE+CIA threat-modeling a routine per-feature practice (template + CI checklist) across the Admin API team, not just for partner exposure. | API Platform Lead | 2026-Q4 |
| Requirements-driven Testing | 1 → 2 | Build an ASVS-control → test-case traceability matrix; gate releases on partner-path coverage ≥ 90%. | Security Eng | 2026-Q4 |
| Security Testing | 2 → 3 | Integrate DAST into CI for the gateway and AS surface; recurring external pen-test annually. | Security Eng | 2027-Q1 |
| Secure Build | 2 → 3 | Prove SLSA Build Level 3 end-to-end (provenance attestation + verification at deploy). | Build Platform | 2026-Q4 |
| Operational Management | 1 → 2 | Establish recurring (monthly) partner-traffic abuse-pattern review; codify findings into SIEM rules. | SOC Lead | 2026-Q3 |
| Incident Management | 2 → 3 | Run quarterly tabletop covering: partner credential leak, audit tampering attempt, AS outage, gateway compromise. | SOC Lead | recurring quarterly from 2026-Q3 |

## Cross-References

- Related S-ADRs: S-ADR-001..005.
- Related Zero Trust applicability note: `docs/security/zero-trust-applicability.md`.
- Related supply-chain evidence: `docs/security/arc42-section-8.md` §8.9; SBOM/VEX artefacts in artefact registry.

## Follow-Up

- Open gaps: see Improvement Targets.
- Re-assessment trigger (date, scope change, regulatory change): next full SAMM review at 2026-Q3 boundary; ad-hoc re-assessment on (a) any P0/P1 security incident, (b) any regulatory change such as EU CRA enforcement milestones, (c) any new partner with materially different security posture.
