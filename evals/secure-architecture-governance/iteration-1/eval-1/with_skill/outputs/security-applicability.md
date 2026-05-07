# Security Architecture Applicability — Login Button Color Change

**Change:** Recolor the login button from blue to green for accessibility (contrast). CSS-only, delivered via the existing design-tokens package — no new dependency, no markup change, no behavioural change.

**Conclusion:** **Not a security architectural change.** No secure-architecture evidence (threat model, S-ADR, arc42 Section 8 update, security quality scenario, Zero Trust review, SAMM update) is required for this change.

This note itself is the required record — per the skill's "`N/A` is allowed; silent omission is not" rule, the applicability decision is documented even when the answer is "nothing to produce."

## Applicability checklist (`references/architecture-applicability.md`)

| # | Question | Answer |
|---|---|---|
| 1 | Runtime / hardware / platform constraint affecting memory-safe-language choice? | N/A — pure CSS token change; no runtime, language, or platform surface touched. |
| 2 | Trust boundaries created, removed, or changed? | No — the login UI, the auth endpoint, and every boundary between them are unchanged. Only a colour value is updated. |
| 3 | Data flows across boundaries / data classifications affected? | No — no new data, no changed flow, no classification change. |
| 4 | STRIDE + CIA threat-model entry to add or update (with CAPEC for high-risk paths)? | No — no new threat surface. Spoofing/Tampering/Repudiation/Information-disclosure/DoS/Elevation-of-privilege are all unaffected by the colour token; CIA impact is none. |
| 5 | S-ADR (Security Architecture Decision Record) needed? | No — colour is not an architecturally significant security decision. |
| 6 | arc42 Section 8 security cross-cutting concepts update (8.1 authn / 8.2 authz / 8.3 encryption-in-transit / 8.4 encryption-at-rest / 8.5 input validation / 8.6 error handling / 8.7 logging / 8.8 secrets / 8.9 dependencies / 8.10 deployment)? | No — none of the ten subsections is touched. The design-tokens package is already an approved dependency; no version bump or registry change is implied by a value edit. |
| 7 | Security quality-attribute scenarios (Confidentiality / Integrity / Availability / Authenticity / Non-repudiation / Accountability)? | No — accessibility (contrast / WCAG) is a quality attribute, but it is a *general* architecture concern (usability / accessibility), not a security quality attribute. It belongs to the `isaqb-architecture-governance` surface, not this skill. |
| 8 | Zero Trust (NIST SP 800-207) review needed? | No — no change to identities, devices, sessions, network segments, policy enforcement, or telemetry. |
| 9 | OWASP SAMM improvement plan affected? | No — no change to Governance, Design, Implementation, Verification, or Operations practices. |
| 10 | Justified `N/A` decisions recorded? | Yes — this document. |

## Eight architectural security principles — quick walk

1. **Trust boundaries** — unchanged. N/A.
2. **Defense in depth** — unchanged. N/A.
3. **Least privilege** — unchanged. N/A.
4. **Fail-safe defaults** — unchanged. N/A.
5. **Attack surface reduction** — unchanged. The button continues to perform the same action with the same handler; only its colour token is swapped.
6. **Separation of concerns** — unchanged. Styling remains in the design-tokens package; auth logic is untouched.
7. **Secure configuration** — unchanged. No secrets, no environment-tier change.
8. **Supply chain** — unchanged. Same design-tokens package, same version pinning, same lock file. (If this change *did* require bumping the design-tokens package version, the supply-chain principle would warrant a one-line note; a value edit inside the existing version does not.)

## Caveats / sanity checks for the implementer

These are not security-architecture concerns; they are reasonable hygiene the reviewer should confirm before approving:

- **Diff is genuinely CSS-only.** Confirm the PR touches only the colour token (and any tests/snapshots that pin colour). If the change quietly alters the button's `onClick`, target route, `type`, ARIA role, or form submission, the triage above no longer applies and a security review *is* needed (phishing-/clickjacking-adjacent risk, CAPEC-103 Clickjacking, CAPEC-148 Content Spoofing).
- **Accessibility validation.** Verify the new green meets the WCAG contrast ratio against its background and that the change doesn't reduce contrast in dark mode. This is an `isaqb-architecture-governance` concern (usability quality attribute), not a security one.
- **Brand / phishing-resemblance check (cosmetic, not architectural).** Confirm the new green isn't easily confused with a known third-party login (e.g. another vendor's brand green) in a way that could aid future credential-harvesting lookalikes. Low-risk, but a five-second check.

## Output

Per the skill's "Stop when proportional" guidance, no template was instantiated. This single applicability note is the complete required output.
