# Security Architecture Applicability Note

**Change:** Login button color blue → green (accessibility), CSS-only, via the design tokens package.
**Date:** 2026-05-06
**Decision:** **Not a security-architectural change. No S-ADR, threat model, arc42 §8 update, Zero Trust review, or SAMM action required.**

This note exists because the `secure-architecture-governance` skill mandates an explicit answer for every applicability question — silent omission is not allowed (SKILL.md, "`N/A` is allowed; silent omission is not"). The skill itself flags that tiny changes "with no meaningful security surface" should be skipped, but the skip decision must be recorded.

## Step 1 — Applicability checklist (`references/architecture-applicability.md`)

| # | Question | Answer |
|---|----------|--------|
| 1 | Runtime / hardware / platform constraints affecting memory-safe language choice? | **N/A** — change is a CSS token value; no runtime, language, or platform implication. |
| 2 | Trust boundaries created, removed, or changed? | **N/A** — no boundary touched. The button is rendered client-side; the login flow, origin, CSP, and cross-domain posture are unchanged. |
| 3 | Data flows crossing trust boundaries; classifications affected? | **N/A** — no data flow added, removed, or reclassified. No request, payload, header, or storage path changes. |
| 4 | STRIDE + CIA threat-model entry to add or update? CAPEC patterns? | **N/A** — color is not an attacker-controlled input nor an authentication/authorisation factor. No Spoofing / Tampering / Repudiation / Information disclosure / Denial of service / Elevation of privilege threat is introduced or altered. CIA impact: none. |
| 5 | S-ADR needed? | **N/A** — no architecturally significant security decision. Decision routing per SKILL.md §"Relationship to other skills": this is a visual-design choice, not a load-bearing security decision. If anything, the design-tokens team may keep this as a routine design/UX change record outside `docs/security/`. |
| 6 | arc42 Section 8 security cross-cutting concepts (8.1 authn … 8.10 deployment) — any subsection affected? | **N/A** — none of the ten subsections (Authentication, Authorisation, Encryption in transit, Encryption at rest, Input validation, Error handling, Logging, Secrets, Dependencies, Deployment) is touched by a color token change. |
| 7 | Security quality-attribute scenarios (C / I / A / Authenticity / Non-repudiation / Accountability)? | **N/A** — no measurable security quality attribute changes. (Accessibility / WCAG colour-contrast is a *usability/accessibility* quality attribute, not a security one — it belongs in the iSAQB general-architecture skill if formally tracked.) |
| 8 | Zero Trust (NIST SP 800-207) applicability review? | **N/A** — no change to identity, device, network, resource access, or session policy. None of the seven tenets is affected. |
| 9 | OWASP SAMM improvement-plan impact? | **N/A** — no SAMM practice (Governance / Design / Implementation / Verification / Operations) is affected by a token swap. |

## Eight architectural security principles — sanity sweep

| # | Principle | Affected? |
|---|-----------|-----------|
| 1 | Trust boundaries | No |
| 2 | Defense in depth | No |
| 3 | Least privilege | No |
| 4 | Fail-safe defaults | No |
| 5 | Attack surface reduction | No |
| 6 | Separation of concerns | No |
| 7 | Secure configuration | No |
| 8 | Supply-chain security | No (assumes the design-tokens package is already a trusted, lock-pinned internal/first-party dependency; if a *new* third-party token package were being introduced this answer would change to "evaluate registry trust + lockfile + SBOM" — confirm with the design-tokens maintainer if uncertain) |

## Minor non-blocking observation (informational only)

A *login* button is a security-sensitive UI element in that users rely on its visual identity to recognise the legitimate sign-in surface (anti-phishing / anti-spoofing cue). A colour change is not a security architectural decision, but the design-tokens / UX team should:

- Confirm the new green still meets WCAG AA contrast against its background (accessibility — the change's stated goal).
- Ensure the colour is rolled out atomically across all login surfaces (web, mobile web, embedded) so users don't see an inconsistent button that could be mistaken for a phishing variant during the transition.

These are UX / release-coordination concerns, not threat-model entries. No security artefact is required.

## Conclusion

No security architectural documentation is produced for this change. This applicability note is the sole evidence and exists only to satisfy the "no silent omission" mandate. Filed under the design-tokens / UI change record, not under `docs/security/`.

**Re-evaluate if any of these become true:**

- The change expands beyond color to button behaviour, target URL, form fields, or token/cookie handling.
- A new third-party design-tokens dependency is pulled in (supply-chain trigger).
- The login surface is being moved, embedded in an iframe, or exposed on a new origin (trust-boundary trigger).
