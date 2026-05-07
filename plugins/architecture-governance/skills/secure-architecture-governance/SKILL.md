---
name: secure-architecture-governance
description: Apply secure-architecture governance to design work — trust boundaries, STRIDE+CIA threat modeling with CAPEC references, Security Architecture Decision Records (S-ADRs), arc42 Section 8 security cross-cutting concepts, security quality-attribute scenarios, Zero Trust applicability (NIST SP 800-207), and OWASP SAMM. Use whenever the user is making a security-relevant architecture change, asks for a threat model or S-ADR, talks about authentication/authorisation/encryption/secrets/supply chain, mentions trust boundaries, STRIDE, CAPEC, Zero Trust, OWASP SAMM, ASVS, NIST SSDF, mTLS, KMS, RBAC, or designs an integration, multi-service interaction, or system handling sensitive data. Even when the user does not name those frameworks, invoke this skill when their request crosses a trust boundary, introduces or changes data flows with security impact, or affects authentication, authorisation, encryption, logging, secrets handling, dependency surface, or deployment hardening.
---

# Secure Architecture Governance

This skill makes **secure architecture** an explicit, lightweight work product — separate from secure-coding tactics. It covers the architecture-level disciplines that secure code alone cannot replace: trust boundaries, threat modeling, S-ADRs, arc42 Section 8 security concepts, security quality-attribute scenarios, Zero Trust, and OWASP SAMM.

The six evidence templates in `templates/` are preserved verbatim from the [spec-kit-preset-architecture-governance](https://github.com/hindermath/spec-kit-preset-architecture-governance) preset by Thorsten Hindermann (MIT). Existing teams will see the exact section structure they expect.

## When to use this skill

Apply when a change involves any of:

- **Trust boundaries** — new boundary, removed boundary, or changed crossing direction.
- **Data flows across boundaries** — especially with sensitive data classifications (internal / confidential / restricted).
- **Authentication or authorisation** — new identity flows, role changes, service-to-service authn, session/token handling.
- **Encryption** — at rest (KMS, key rotation) or in transit (TLS, mTLS).
- **Input validation, error handling, logging** — at the cross-cutting level (not single-field tweaks).
- **Secrets / configuration** — secret stores, secret injection, environment tiering.
- **Supply chain** — dependency surface changes, registry trust, SBOM/VEX, build provenance.
- **Deployment security** — runtime hardening, artefact signing, network policies, workload identity.
- **Distributed / cloud-near / remote-access systems** — Zero Trust applicability triggers.
- **Long-lived projects** — maturity reviews via OWASP SAMM.

**Skip** for tiny scripts or throwaway prototypes with no meaningful security surface.

## Relationship to other skills

- **`isaqb-architecture-governance`** covers *general* software architecture (goals, context, building blocks, runtime, deployment, quality scenarios, ADRs, risks, technical debt). When a change has both general and security architectural impact, **use both skills** — they compose.

  **Decision routing — when do I write an S-ADR vs a general ADR?** An S-ADR (this skill, `docs/security/adr/S-ADR-NNN-*.md`) is for decisions whose **load-bearing reason is security**: threat-model findings, trust-boundary changes, auth/authz model, compliance gaps, Zero Trust outcomes, key/secret handling. A general ADR (iSAQB skill, `docs/architecture/adr/NNNN-*.md`) is for decisions driven by cost/performance/maintainability/team fit, **even when those decisions touch security** — in that case capture the security implications inline in the general ADR's Consequences section and cross-reference the threat-model entry. Don't write two ADRs for the same decision. Only escalate to an S-ADR when the security analysis would dominate the general ADR (multi-framework compliance mapping, full STRIDE walk, NIST 800-207 tenet decisions).
- **Secure-coding** lives elsewhere. This skill is deliberately **architecture-level**: it does not duplicate code-level rules (input sanitisation idioms, language-specific secure coding). Code-level rules belong in a `security-governance` skill if you maintain one.
- **Memory-safe language (MSL) feasibility** is referenced here only as an architectural runtime constraint. The primary MSL governance surface is code-level.

## The core mandate

(Full text in `references/architecture-principles.md`. Distilled here.)

### Architectural security principles

Every change should be evaluated against these eight principles:

1. **Trust boundaries** — define them explicitly; validate and sanitise everything that crosses one.
2. **Defense in depth** — at least two independent layers protect every critical asset.
3. **Least privilege** — components, services, processes operate with the minimum permissions needed.
4. **Fail-safe defaults** — deny by default, grant explicitly; error paths fall back to safe state.
5. **Attack surface reduction** — remove or disable unused endpoints, services, debug features before release.
6. **Separation of concerns** — authentication, authorisation, logging, validation as cross-cutting concerns; not scattered ad hoc.
7. **Secure configuration** — secrets in platform-appropriate stores (Key Vault / Secrets Manager / Keychain / Credential Manager). **Never** in source code or Git-tracked config.
8. **Supply-chain security** — verified registries, committed lock files, replace known-vulnerable dependencies before release.

### Threat modeling and risk

- Use **STRIDE** (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) as the base.
- Map every threat to **CIA** (Confidentiality, Integrity, Availability) impact.
- For the highest-risk attack paths, reference **CAPEC** patterns.
- Every identified threat **must** have an explicit mitigation, an accepted-risk rationale, or a deferral with a re-evaluation trigger.

### Documentation

- Architecturally significant security decisions → **S-ADRs** (`templates/adr-template.md`).
- Each project should maintain an **arc42 Section 8** security cross-cutting concepts document (`templates/arc42-security-template.md`).
- Long-lived projects should record **security quality-attribute scenarios** (iSAQB CPSA-F, `templates/security-quality-scenarios-template.md`).

### Zero Trust and SAMM

- **Zero Trust** (NIST SP 800-207) applicability **must** be evaluated explicitly for distributed, service-based, cloud-near, or remotely managed systems (`templates/zero-trust-applicability-template.md`).
- Long-lived projects should use **OWASP SAMM** to inform improvement plans across Governance, Design, Implementation, Verification, Operations (`templates/samm-assessment-template.md`).

### `N/A` is allowed; silent omission is not

Every applicability question gets an answer — even if it's `N/A — reason here`. Silence is not a valid answer.

## Workflow

### Step 1 — Triage the security architectural surface

Before touching code, walk the **applicability checklist** in `references/architecture-applicability.md`:

- Trust boundaries created / removed / changed?
- Data flows crossing boundaries; what data classifications?
- STRIDE+CIA threat-model entry to add or update?
- S-ADR needed?
- arc42 Section 8 security concept to update (auth, authz, encryption in transit / at rest, validation, error handling, logging, secrets, dependencies, deployment)?
- Security quality-attribute scenarios?
- Zero Trust review needed?
- OWASP SAMM impact?

Each item gets a concrete answer or `N/A — reason`.

### Step 2 — Plan the architecture work

`references/architecture-planning-checks.md` has the planning rubric — what evidence to update, owners, ordering of S-ADR / threat-model / arc42 / Zero Trust / SAMM work. Break that plan into concrete tasks using `references/architecture-task-checklist.md`.

### Step 3 — Produce only the evidence the change needs

Default evidence location: **`docs/security/`**. S-ADRs go in **`docs/security/adr/`**, one file per decision (e.g. `adr/S-ADR-007-mtls-between-services.md`).

| Change involves... | Template |
|---|---|
| Threats around new/changed boundaries or flows | `templates/threat-model-template.md` |
| Architecturally significant security decision | `templates/adr-template.md` (one S-ADR file per decision) |
| Auth, authz, encryption, validation, logging, secrets, supply chain, deployment posture | `templates/arc42-security-template.md` |
| Security quality attributes (C / I / A / Authenticity / Non-repudiation / Accountability) | `templates/security-quality-scenarios-template.md` |
| Distributed, service-based, cloud-near, or remote-access systems | `templates/zero-trust-applicability-template.md` |
| Long-lived project maturity review | `templates/samm-assessment-template.md` |

Templates use specific section structures — STRIDE×CIA matrix, NIST SP 800-207 tenets, SAMM business functions. Don't restructure; fill rows.

### Step 4 — Threat modeling discipline

Threat modeling is the highest-leverage activity in this skill. The shape:

1. **Architecture snapshot** — components in scope, external actors, data classifications.
2. **Trust boundaries** — list each boundary, crossing direction, data classification, validation point. (Table `TB-1`, `TB-2`, …)
3. **STRIDE × CIA matrix** — for each STRIDE category, list threats; mark C / I / A impact and a Low / Medium / High / Critical risk score. (Table `T-1`, `T-2`, …)
4. **CAPEC references** — for the highest-risk threats, link the matching CAPEC attack patterns and any pattern-specific mitigations.
5. **Mitigations** — every threat gets one of: a mitigation, an accepted-risk note, or a deferral with re-evaluation trigger. **No silent threats.**
6. **Cross-references** — to S-ADRs, arc42 sections, ASVS controls, supply-chain evidence.
7. **Follow-up** — open threats, required architectural changes, next review trigger.

A threat without a mitigation/accepted-risk/deferral entry is a bug in the model, not a finding.

### Step 5 — S-ADRs (Security Architecture Decision Records)

For each architecturally significant security decision, write an S-ADR using `templates/adr-template.md`. The hard-to-skip parts:

- **Security and architecture implications** — explicitly walk the eight principles (trust boundaries, defense in depth, least privilege, fail-safe defaults, attack surface, separation of concerns, secure config, supply chain). Each gets a one-line note or `N/A — reason`.
- **Alternatives considered** — at least two; with security trade-offs and reason for rejection.
- **Compliance evidence table** — name which standards/frameworks apply (NIST SSDF, CWE Top 25, OWASP ASVS with Level, SBOM/VEX/SLSA, OWASP SAMM, Zero Trust, EU CRA, ISO 27001/27002 A.8.27/A.8.28, others). For each: applies (Y/N), control IDs, evidence location.
- **Re-evaluation trigger** — date, scope change, or incident type that should reopen the decision.

S-ADRs are immutable once **Accepted**. To change, write a new S-ADR that **Supersedes** the old one.

### Step 6 — arc42 Section 8 maintenance

The `arc42-security-template.md` covers ten cross-cutting concepts (8.1 Authentication … 8.10 Deployment Security). Treat it as a living document: update the relevant subsection whenever a change touches it. Keep it concise — it should be a navigation aid, not a textbook.

### Step 7 — Zero Trust applicability

For distributed, service-based, cloud-near, or remote-access systems, fill in `templates/zero-trust-applicability-template.md`:

- Walk the seven NIST SP 800-207 tenets; record current state, gap, planned action.
- Decide: **Applicable / Partial / Not applicable** with rationale.
- "Not applicable" is acceptable but **must** include reasoning. The whole point is to make the choice deliberate.

### Step 8 — OWASP SAMM maturity (long-lived projects)

For projects expected to live more than ~6 months, use `templates/samm-assessment-template.md` to record current maturity (0–3) across the 15 SAMM practices and define improvement targets with owners and dates.

This is a periodic activity (e.g. quarterly), not per-feature.

## How to apply this skill — concise rubric

1. **Identify the security surface.** Walk the eight principles + applicability checklist. Anything `N/A` gets a one-line reason.
2. **Pick only the templates the change needs.** Don't generate unused boilerplate.
3. **Copy templates verbatim into `docs/security/`** (S-ADRs into `docs/security/adr/`). Preserve headings.
4. **Fill in concretely.** Threats → STRIDE+CIA+risk score+mitigation. Decisions → at least two alternatives, compliance evidence, re-evaluation trigger. Quality attributes → measurable scenarios.
5. **Cross-link.** Threat-model entries reference S-ADRs and arc42 sections. S-ADRs reference threats and arc42 sections. Zero Trust and SAMM reference S-ADRs.
6. **Stop when proportional.** Documentation that no future reader will use is debt, not value.

## Why this matters

Secure code in an insecure architecture is theatre. A correctly-implemented input validator behind a trust boundary that no one knew was a trust boundary is no defence. The disciplines in this skill — naming boundaries, modeling threats, recording decisions — exist because architecture-level errors are silently expensive: every later code-level fix re-litigates a decision no one wrote down, every incident discovers a flow no one mapped, every audit asks for evidence no one produced. The cost of producing the artefact once is small; the cost of *not* producing it compounds with every future change.

## Project agent-instruction file

If the project keeps an `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` and you want every future agent invocation to inherit this discipline, append the contents of `references/agent-guidance.md` to that file.

## Reference material

Loaded only when needed:

- `references/architecture-principles.md` — full mandate text (the "constitution"-level statement: principles, threat-modeling rules, evidence locations).
- `references/architecture-applicability.md` — Step 1 checklist for triaging the security surface of a change.
- `references/architecture-planning-checks.md` — Step 2 planning rubric.
- `references/architecture-task-checklist.md` — Step 2 breakdown into concrete tasks.
- `references/agent-guidance.md` — short summary suitable for appending to a project's agent-instruction file.
- `references/secure-architecture-cheatsheet.md` — one-page summary of STRIDE, CIA, CAPEC, the eight principles, NIST SP 800-207 tenets, and SAMM practices. Read when you need a refresher on any of those frameworks.

## Provenance

The six evidence templates in `templates/` and the five guidance documents in `references/` (other than `secure-architecture-cheatsheet.md`) are preserved verbatim — content unchanged — from [spec-kit-preset-architecture-governance v0.2.0](https://github.com/hindermath/spec-kit-preset-architecture-governance) (MIT, © Thorsten Hindermann). Filenames in `references/` were renamed from their original `*-addendum.md` form to neutral names suitable for standalone use; their content is byte-identical to upstream. The skill wrapper, workflow narrative, and `secure-architecture-cheatsheet.md` are additions.
