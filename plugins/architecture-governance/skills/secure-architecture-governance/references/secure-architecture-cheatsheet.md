# Secure-Architecture Cheatsheet

A single-page refresher on every framework this skill operationalises. Read when you need to remember what each acronym means, not when you just need to fill a template.

## The eight architectural security principles

| # | Principle | Operative question |
|---|-----------|--------------------|
| 1 | Trust boundaries | Where does data cross from one trust zone to another? Who validates it there? |
| 2 | Defense in depth | If layer N fails, what stops the attack? |
| 3 | Least privilege | Could this component do its job with fewer permissions? |
| 4 | Fail-safe defaults | When something errors, does the system default to allow or deny? |
| 5 | Attack surface reduction | Are there endpoints, services, or features still on that no production user needs? |
| 6 | Separation of concerns | Are auth/authz/logging/validation centralised, or sprinkled into business logic? |
| 7 | Secure configuration | Where are secrets stored? Could anything sensitive end up in source/Git/logs? |
| 8 | Supply-chain security | Do we trust the registry, the build, the lockfile, the SBOM? |

These are the lens you walk every change through during S-ADR review.

## STRIDE — base threat-modeling framework

| Letter | Threat | Inverse property |
|--------|--------|------------------|
| **S** | Spoofing | Authentication |
| **T** | Tampering | Integrity |
| **R** | Repudiation | Non-repudiation |
| **I** | Information disclosure | Confidentiality |
| **D** | Denial of service | Availability |
| **E** | Elevation of privilege | Authorisation |

Apply per-component or per-data-flow across each trust boundary.

## CIA — impact axis

Every threat is tagged with which of **Confidentiality / Integrity / Availability** it impacts. Multi-impact threats often cluster at the highest risk levels. Authenticity, non-repudiation, and accountability are usually folded into the CIA axes when scoring.

## Risk scoring

Use a coarse 4-point scale unless the project mandates otherwise:

- **Low** — limited impact, mitigations already strong.
- **Medium** — meaningful impact or weak mitigations.
- **High** — material exposure on confidentiality/integrity/availability.
- **Critical** — direct path to data loss, full compromise, or production outage.

Resist false precision. The point of the score is to triage, not to compute.

## CAPEC — attack pattern catalogue

[Common Attack Pattern Enumeration and Classification](https://capec.mitre.org/) — MITRE's catalogue of *how* attacks happen, complementary to CWE (which is about what's broken). For your highest-risk STRIDE entries, look up the relevant CAPEC IDs and reference them — pattern-specific mitigations are often documented inline in the CAPEC entry.

## NIST SP 800-207 — Zero Trust tenets

The seven tenets your `zero-trust-applicability-template.md` walks:

1. All data sources and computing services are resources.
2. All communication is secured regardless of network location.
3. Access to individual resources is granted on a per-session basis.
4. Access is determined by dynamic policy (identity, asset, attributes).
5. Asset integrity and security posture are monitored.
6. Authentication and authorisation are dynamic and strictly enforced.
7. As much information as possible is collected for posture improvement.

Triggers that make Zero Trust applicable:

- distributed services
- remote access
- cross-organisational identity
- cloud-near or third-party-managed components
- sensitive data crossing trust boundaries

If none apply, "Not applicable" is a valid recorded outcome — but it must include a reason.

## OWASP SAMM — 15 security practices across 5 business functions

| Function | Practices |
|----------|-----------|
| **Governance** | Strategy & Metrics; Policy & Compliance; Education & Guidance |
| **Design** | Threat Assessment; Security Requirements; Security Architecture |
| **Implementation** | Secure Build; Secure Deployment; Defect Management |
| **Verification** | Architecture Assessment; Requirements-driven Testing; Security Testing |
| **Operations** | Incident Management; Environment Management; Operational Management |

Maturity levels: 0 (not started) → 3 (optimised). For each practice you record current level, evidence pointer, gap, target.

## arc42 Section 8 — security cross-cutting concepts

The ten subsections in `arc42-security-template.md`:

| # | Section | Key questions |
|---|---------|---------------|
| 8.1 | Authentication | Mechanism, credential storage, session lifecycle |
| 8.2 | Authorisation | Access model (RBAC/ABAC/ReBAC), PDP/PEP, admin approvals |
| 8.3 | Encryption in transit | TLS minimum, cert rotation, mTLS where required |
| 8.4 | Encryption at rest | Where, KMS/HSM, key rotation, backup encryption |
| 8.5 | Input validation & output encoding | Allowlists, schema validation, encoding strategy, central library |
| 8.6 | Error handling & resilience | Categorisation, no leakage, fail-safe default, circuit breakers |
| 8.7 | Logging & monitoring | Categories, retention, integrity, no secrets/PII, alerting |
| 8.8 | Secrets & configuration | Secret store, injection mechanism, no secrets in source/Git |
| 8.9 | Dependencies & supply chain | Verified registries, lockfiles, scanning, SBOM, VEX |
| 8.10 | Deployment security | Build isolation, signing, workload identity, runtime hardening, rollback |

## Quality-attribute scenario shape (security flavour)

Same Bass/Clements/Kazman shape as general iSAQB, with security-specific attributes:

```
Source     — who/what triggers it (a user, a system, an attacker)
Stimulus   — the security event (failed auth, injection attempt, leaked credential)
Artefact   — the part of the system being stimulated
Environment— normal / peak / under attack / degraded
Response   — what the system must do (block, log, alert, contain)
Measure    — how we'll know it worked (probability, threshold, time-to-detect)
```

Attributes you should cover when applicable: **Confidentiality, Integrity, Availability, Authenticity, Non-repudiation, Accountability**.

**Bad scenario:** "The system should be secure."
**Good scenario:** "Stimulus: attacker submits 1000 credential-stuffing attempts in 60 s from a single IP. Environment: production. Response: requests rate-limited and logged; account locked after 5 failures. Measure: lockout triggered within 5 attempts, no successful login from blocked IP, alert fires within 30 s."

## Compliance frameworks the S-ADR template lists

You don't need to opine on every one for every decision — the template asks **applies (Y/N)** so most rows will be `N/A — out of scope`. The point of the table is to make scope deliberate.

| Framework | What it is |
|-----------|------------|
| **NIST SSDF (SP 800-218)** | Secure Software Development Framework — practices for secure SDLC. |
| **CWE Top 25** | Most dangerous software weaknesses (e.g. CWE-79 XSS, CWE-89 SQLi). |
| **OWASP ASVS** | Application Security Verification Standard, with Level 1/2/3 maturity. |
| **SBOM / VEX / SLSA** | Software Bill of Materials / Vulnerability Exploitability eXchange / Supply-chain Levels for Software Artefacts. |
| **OWASP SAMM** | See above. |
| **Zero Trust (NIST SP 800-207)** | See above. |
| **EU CRA (Reg. 2024/2847)** | EU Cyber Resilience Act — cybersecurity requirements for digital products in the EU. |
| **ISO 27001/27002** | Information security management; A.8.27 secure system architecture, A.8.28 secure coding. |

## Evidence layout (default)

```
docs/security/
├── threat-model.md           (or threat-models/ if many)
├── arc42-security.md
├── security-quality-scenarios.md
├── zero-trust-applicability.md
├── samm-assessment.md
└── adr/
    ├── S-ADR-001-...md
    ├── S-ADR-002-...md
    └── ...
```

S-ADRs are numbered with the `S-ADR-` prefix to disambiguate from general ADRs (which the iSAQB skill numbers `0001-`, `0002-`).

## Common pitfalls

- **Generating all six templates because the skill exists.** Don't. Match templates to the change.
- **Threats without mitigations.** A threat is incomplete until it has a mitigation, an accepted-risk note, or a deferral with re-evaluation trigger.
- **S-ADRs without alternatives or compliance evidence.** Skip those sections and the S-ADR is just a memo.
- **Treating "secure" / "protected" / "encrypted" as quality goals.** Make them scenarios with measures.
- **Saying "Zero Trust applies" without naming the tenets and gaps.** Equally bad: saying "Zero Trust does not apply" without a reason.
- **SAMM as a one-time exercise.** It's a baseline + improvement plan; revisit periodically.
- **Mixing this skill with secure-coding rules.** Code-level rules belong in a separate `security-governance` skill; this one stops at architecture.

## Further reading

- arc42 reference: <https://docs.arc42.org/>
- iSAQB CPSA-F curriculum: <https://www.isaqb.org/certifications/cpsa-certifications/cpsa-foundation-level/>
- STRIDE (Microsoft): <https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats>
- CAPEC: <https://capec.mitre.org/>
- NIST SP 800-207 (Zero Trust): <https://csrc.nist.gov/publications/detail/sp/800-207/final>
- OWASP SAMM: <https://owaspsamm.org/>
- OWASP ASVS: <https://owasp.org/www-project-application-security-verification-standard/>
- NIST SSDF (SP 800-218): <https://csrc.nist.gov/publications/detail/sp/800-218/final>
- Michael Nygard — *Documenting Architecture Decisions* (the original ADR essay)
