# Security Architecture Documentation — Partner Exposure of the Internal Admin API

This directory contains the security-architecture evidence required before the Admin API can be exposed to a partner over the public internet (OAuth2 client credentials), per the `secure-architecture-governance` skill.

## Change being governed

Expose a subset of the internal Admin API to a partner over the public internet. Today the API:

- Has no rate limiting.
- Logs only at the application level (no audit trail).
- Uses a single shared admin role for all internal callers.
- Runs inside the corporate VPC, designed for trusted internal traffic.

These four gaps each map to specific threats and S-ADRs in the artefacts below. None of them can be left as-is at partner go-live.

## Step 1 — Triage of the security architectural surface

(From `references/architecture-applicability.md`. Each item gets a concrete answer or `N/A — reason`.)

- **MSL feasibility constraints**: `N/A — runtime/platform language choice is unchanged by this feature; this is an integration/exposure change, not a runtime substitution.`
- **Trust boundaries created/changed**: Yes — TB-1 (public internet → DMZ) is **new**; TB-2 (DMZ → Admin API in VPC) becomes a **first-class** boundary (was implicit VPC trust); TB-4 (audit pipeline), TB-5 (partner→AS), TB-6 (workload→vault) are introduced or formalised. See `threat-model.md`.
- **Data flows across boundaries; classifications**: Confidential admin/tenant configuration data crosses TB-1 in both directions. No restricted (PII/PCI/PHI) data is in scope for v1; restricted-data endpoints are explicitly excluded from the partner subset.
- **STRIDE+CIA threat-model entry needed**: Yes — full new threat model with CAPEC references for highest-risk paths. See `threat-model.md` (T-1..T-17).
- **S-ADRs needed**: Yes — five: public exposure pattern, OAuth2 token model, per-partner authorisation, rate limiting + audit, secrets/credential lifecycle. See `adr/S-ADR-001..005`.
- **arc42 §8 update**: Yes — all 10 subsections (8.1–8.10) have material changes. See `arc42-section-8.md`.
- **Security quality-attribute scenarios**: Yes — confidentiality, integrity, availability, authenticity, non-repudiation, accountability scenarios with measurable response criteria. See `security-quality-scenarios.md`.
- **Zero Trust applicability**: Yes — evaluated as **Partial** (applied to the partner exposure path; broader platform-wide ZT is a separate, deferred roadmap). See `zero-trust-applicability.md`.
- **OWASP SAMM impact**: Yes — focused snapshot recorded with improvement targets; full quarterly review is on cadence. See `samm-assessment.md`.

Nothing in this checklist is silently omitted.

## Artefacts in this directory

| File | Purpose | Why it's here |
|------|---------|---------------|
| `threat-model.md` | STRIDE × CIA threat model with CAPEC patterns and per-threat mitigation | The exposure introduces multiple new trust boundaries and crossing flows; this is the shared analysis the S-ADRs build on. Every threat has a mitigation, accepted risk, or a tracked deferral. |
| `adr/S-ADR-001-public-exposure-via-dmz-gateway.md` | Architectural decision: front the API with a DMZ gateway + WAF, not direct internet exposure | Records the topology choice, alternatives (direct exposure, VPN, BFF), and compliance evidence. |
| `adr/S-ADR-002-oauth2-client-credentials-token-model.md` | Decision: OAuth2 client credentials with `private_key_jwt`, short-lived audience-bound JWTs, per-partner scopes | Defines the partner authentication model, addressing T-1, T-3, T-15, T-16. |
| `adr/S-ADR-003-per-partner-least-privilege-authorisation.md` | Decision: replace the shared admin role with per-partner principals + centralised PDP/PEP | Closes the critical privilege-escalation and BOLA threats (T-4, T-9, T-15) that block partner go-live. |
| `adr/S-ADR-004-rate-limiting-and-tamper-evident-audit.md` | Decision: multi-tier rate limiting + WORM/hash-chained audit log | Closes the two operational gaps stated in the change request (no rate limit, no audit trail), addressing T-6, T-7, T-8, T-12, T-13. |
| `adr/S-ADR-005-secrets-and-partner-credential-lifecycle.md` | Decision: KMS-backed vault, workload identity, rotation cadences, partner onboarding/offboarding runbook | Required because partner exposure adds new secret material classes; mitigates T-11 and underpins all four other S-ADRs. |
| `arc42-section-8.md` | Cross-cutting security concepts (8.1 auth … 8.10 deployment) | Living navigation aid that ties controls to the standard ten arc42 §8 subsections, with cross-references back to S-ADRs and threats. |
| `security-quality-scenarios.md` | Seven measurable iSAQB CPSA-F scenarios across C / I / A / Authenticity / Non-repudiation / Accountability | Turns the abstract goals into testable response measures (e.g. "100% of cross-tenant attempts return 403", "audit chain break detected ≤ 5 min"). |
| `zero-trust-applicability.md` | NIST SP 800-207 seven-tenet assessment with explicit Partial decision | Required because the change is distributed, cross-organisational, cloud-near, and crosses multiple trust zones. Out-of-scope items are stated, not omitted. |
| `samm-assessment.md` | Focused OWASP SAMM 2.0 snapshot + improvement targets | Captures current maturity in the practices touched by this change and the explicit improvement plan with owners and dates. |

## Reading order

1. `threat-model.md` — the shared analysis everything else references.
2. `adr/S-ADR-001..005` — the five decisions, in numeric order; each one is self-contained.
3. `arc42-section-8.md` — how the decisions land across the ten cross-cutting concepts.
4. `security-quality-scenarios.md` — measurable success criteria.
5. `zero-trust-applicability.md` — explicit Zero Trust scope decision.
6. `samm-assessment.md` — programme-level maturity and follow-up actions.

## Cross-reference map

- Threats → S-ADRs:
  - T-1, T-3, T-11, T-14, T-15, T-16 → S-ADR-002, S-ADR-005
  - T-2, T-9, T-10, T-12, T-13, T-17 → S-ADR-001
  - T-4, T-7, T-8, T-9, T-15, T-16, T-17 → S-ADR-003
  - T-6, T-7, T-8, T-12, T-13, T-14 → S-ADR-004
- All S-ADRs → arc42 §8 subsections noted in each S-ADR's Cross-References.
- Zero Trust note and SAMM assessment reference the S-ADR set.

## Status and next steps

- All five S-ADRs are in **proposed** status. They are immutable once accepted; subsequent changes will be made by writing a superseding S-ADR.
- Required architectural changes that **must ship before partner go-live** are listed in `threat-model.md` Follow-Up.
- The next threat-model review trigger and the next SAMM re-assessment trigger are documented in their respective files.
