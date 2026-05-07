# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-002
- Title: Partner authenticates via OAuth2 client credentials with `private_key_jwt`; partner principal is bound to a dedicated scoped role (not the shared admin role)
- Status: proposed
- Date: 2026-05-06
- Author(s): Auth Platform, Admin API tech lead, Platform Security

## Context

The admin API currently uses a single shared admin role for every internal caller. There is no notion of a partner principal, no notion of scopes, and no externally-facing authentication flow. Two security-architectural choices have to be made together:

1. **How the partner authenticates.** OAuth2 client credentials is mandated by the integration spec; the open question is what client-authentication method to use (shared secret vs `private_key_jwt` vs mTLS) and what token shape to require.
2. **What the partner is allowed to do once authenticated.** Mapping the partner principal to the existing shared admin role would re-introduce every elevation-of-privilege threat we are trying to eliminate (T-11). The partner needs a distinct authorisation surface.

These are inseparable: a perfectly authenticated partner with an admin role is still catastrophically over-privileged. Documented together.

## Decision

We will:

1. **Authentication.** Use OAuth2 client credentials grant (RFC 6749 §4.4) with **`private_key_jwt`** client authentication (RFC 7523) — partner holds a private key, authorisation server holds the public key; no shared secret in the long term. Tokens are JWTs signed with `RS256` or `ES256`; lifetime ≤ 10 minutes; audience claim `aud=admin-api-partner`; scope claim names the partner scope. The gateway pins the JWKS endpoint and validates `iss`, `aud`, `exp`, `nbf`, `alg`, signature, and revocation via introspection on every request. mTLS between partner and gateway provides an independent second factor.
2. **Authorisation.** Introduce a new role `partner.<partner-id>.<capability>` (initially `partner.acme.readonly`) with an explicit allowlist of operations matching the curated subset. The partner principal **cannot** resolve to the shared `admin` role. The route → required-scope mapping is a deny-by-default policy enforced inside the admin API (PEP), unit-tested, and reviewed on every route addition. Tenant-scoped queries are constrained to the partner's tenant where applicable.

## Security and Architecture Implications

- **Trust boundaries:** Provides the authentication primitive that polices TB-1 and the authorisation primitive that defines TB-3 (partner principal → scoped operations).
- **Defense in depth:** Two independent authentications (mTLS to gateway + JWT signature) and two independent authorisations (route allowlist at gateway + scope check at API) — compromise of any single element does not yield access.
- **Least privilege:** Partner role is constructed from the curated route list; nothing else is reachable. Internal callers continue on the shared admin role for now (separate migration), but the partner principal cannot inherit it.
- **Fail-safe defaults:** Deny by default at PEP. Missing/expired/wrong-audience token → 401. Unknown scope → 403. No silent fall-through to "trusted internal".
- **Attack surface reduction:** Long-lived shared client secrets eliminated by `private_key_jwt`; reduces credential-theft blast radius and makes rotation a key-rollover instead of a co-ordinated secret swap.
- **Separation of concerns:** Authentication concentrated at the authorisation server + gateway; authorisation policy lives next to the API as code, version-controlled. Neither concern is sprinkled into business logic.
- **Secure configuration / secret handling:** Partner public key, JWKS, signing keys, and mTLS material in the platform secret store. No client secret in source. Partner private key never leaves the partner.
- **Supply-chain implications:** Adds dependency on the authorisation server (existing managed product or new managed instance). Choice of OAuth2 library at the gateway/API must be a maintained, audited library; included in SBOM and dependency scans.

## Alternatives Considered

1. **OAuth2 client credentials with `client_secret_basic` / `client_secret_post` (shared secret).**
   - *Security trade-offs:* Simpler to bootstrap; widely supported. But a stolen secret is sufficient on its own; rotation is co-ordinated and disruptive; secret-in-rest at the partner becomes a high-value target.
   - *Reason for rejection:* For a partner with privileged admin access, the absence of proof-of-possession is unacceptable. Combined with mTLS would help, but `private_key_jwt` already gives proof-of-possession with cleaner rotation.

2. **mTLS-only authentication (no OAuth2 token).**
   - *Security trade-offs:* Strong proof-of-possession; no token forging surface. But ties identity to certificates, complicates short-lived authorisation context (no `scope` claim), and ties access decisions to PKI lifecycle rather than to a flexible policy engine.
   - *Reason for rejection:* Loses scope-bearing tokens that the API uses for authorisation; the integration spec also calls for OAuth2.

3. **Re-use the existing shared admin role with a partner-tagged client.**
   - *Security trade-offs:* Smallest implementation cost. Catastrophic blast radius — every existing admin endpoint becomes partner-reachable.
   - *Reason for rejection:* Directly enables T-11 (elevation of privilege) and T-7 (information disclosure). Non-negotiable rejection.

4. **Per-user delegated access via OAuth2 authorization-code (partner staff log in).**
   - *Security trade-offs:* Stronger accountability per human action; richer audit. But the integration is machine-to-machine, partner staff are not enumerated in our IdP, and human-in-the-loop is not a fit for the planned automated workflows.
   - *Reason for rejection:* Wrong grant for the use case; would have to be revisited if the partner integration evolves to user-driven flows.

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PW.4, PS.1 (protect software/credentials), PW.7 (review designs) | This S-ADR; arc42 §8.1, §8.2, §8.8. |
| `CWE Top 25` | Y | CWE-287 (Improper Authentication), CWE-285 (Improper Authorization), CWE-798 (Hard-coded Credentials), CWE-269 (Improper Privilege Management) | Threat model T-1, T-2, T-7, T-11. |
| `OWASP ASVS` (Level 1/2/3) | Y (Level 2) | V2 (Authentication), V3 (Session/Token), V4 (Access Control), V13 (API) | Threat model + arc42 §8.1–§8.2. |
| `SBOM` / `VEX` / `SLSA` | Y | OAuth2/JWT libraries declared in SBOM; VEX disposition policy applies to library CVEs | CI artefact store; arc42 §8.9. |
| `OWASP SAMM` | Partial | Design — Security Requirements, Security Architecture; Implementation — Secure Build (for token-handling libs) | Deferred to next SAMM review. |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 3, 4, 6 (per-session access, dynamic policy, dynamic authn/authz) | `zero-trust-applicability.md`. |
| `EU CRA` (Reg. 2024/2847) | Y | Annex I §1 (security by design — least privilege & secure authentication) | This S-ADR. |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.8.27 (secure architecture); also relates to A.5.16 (identity management) and A.5.18 (access rights) | This S-ADR + arc42 §8.1, §8.2. |
| Other | N/A | | |

## Consequences

- Positive:
  - Strong, rotatable, proof-of-possession authentication for the partner.
  - Partner blast radius is bounded by an explicit, code-reviewed scope; cannot quietly grow.
  - Forces the project to acquire a real PEP/PDP, which benefits internal-caller scope-down later.
- Negative / accepted trade-offs:
  - More moving parts: authorisation server, JWKS, key rotation tooling.
  - Partner integration cost is higher than shared-secret; documented and accepted.
  - Until internal callers migrate off the shared admin role, the *internal* threat surface remains as before — but is now visibly inferior to the partner surface, creating useful pressure to migrate.
- Required follow-up work:
  - Define partner role and route → scope mapping; unit-test the policy.
  - Document partner key-rotation runbook and revocation procedure.
  - Internal-caller migration to per-caller scoped roles tracked separately, target end of Q3 2026.
- Re-evaluation trigger:
  - Any new partner.
  - Any change to the OAuth2 issuer or supported alg/grant.
  - Any change to the curated route subset (re-derives the scope).
  - Suspected partner-credential compromise.
  - Annual review otherwise.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001 (gateway, the enforcement point), S-ADR-003 (audit log, which records the principal/scope/decision).
- Threat model entries: T-1, T-2, T-3, T-7, T-11; TB-1, TB-3.
- arc42 Section 8 sections affected: 8.1, 8.2, 8.7, 8.8.
