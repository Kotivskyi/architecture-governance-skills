# Architecture Governance Decision

## Change Under Review
Login button color change from blue to green for accessibility reasons. Implemented as a CSS-only update via the existing design tokens package.

## Decision
**No security architectural documentation required.** No ADR, no threat-model update, no security review.

## Rationale
This change does not touch any of the dimensions that make a change architecturally or security-significant:

1. **Authentication / authorization logic unchanged.** The login flow's behavior, endpoints, credential handling, session management, MFA, rate limiting, lockout, and error semantics are all untouched. Only the visual fill color of the existing button changes.
2. **No new attack surface.** No new inputs, routes, dependencies, network calls, storage, secrets, permissions, or trust boundaries. CSS does not execute privileged code paths.
3. **No data classification or data flow change.** No PII, credentials, or tokens move differently.
4. **No cryptography, identity, or access-control change.** Nothing in the security architecture (identity provider, token format, key management, RBAC, tenant isolation) is affected.
5. **Uses an established, governed mechanism.** The change goes through the design tokens package, which is the sanctioned, reviewed channel for visual styling. It is a parameter update inside an existing abstraction, not a new abstraction.
6. **Reversible and low blast radius.** A token value flip can be reverted in one commit with no migration, no data backfill, and no downstream coordination.
7. **Accessibility is the stated driver.** Contrast/color choices for a11y are a UX/design concern. They should be validated against WCAG contrast ratios (e.g. 4.5:1 for normal text, 3:1 for UI components and graphical objects), but that is design QA, not security governance.

## What Is Appropriate (lightweight, non-architectural)
- **Design / a11y check:** Confirm the new green meets WCAG 2.1 AA contrast against the button background and surrounding surface, in both default and hover/focus/disabled states. Verify focus ring remains visible.
- **Color semantics check:** Make sure green is not already reserved in the design system for a conflicting meaning (e.g. "success" state) in a way that would confuse users on the login screen. If it is, coordinate with design.
- **Visual regression:** Run the standard visual regression / screenshot tests if the project has them.
- **Standard PR review:** Normal code review on the token change. No additional sign-off needed.

## What Would Have Triggered Architectural Review
For reference, the same login-button task *would* require architectural / security review if it included any of:
- Changing the login form's fields, validation, or submission target.
- Adding/removing MFA, CAPTCHA, SSO, passkeys, or social login.
- Touching session/cookie/token handling, CSRF, CORS, or CSP.
- Introducing a new third-party script, SDK, or analytics tag on the login page.
- Altering error messages in a way that changes information disclosure.
- Modifying rate limiting, lockout, or audit logging on login.

None of those apply here.

## Conclusion
Proceed with the token change through the normal design + code review path. No ADR, no threat model delta, no security architecture documentation needed.
