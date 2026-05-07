# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-002
- Title: OAuth2 client credentials with `private_key_jwt`, short-lived audience-bound JWTs, and per-partner scopes for partner Admin API access
- Status: proposed
- Date: 2026-05-06
- Author(s): IAM Lead, Platform Security Architecture

## Context

The partner authenticates using OAuth2 client credentials. We must define how clients authenticate to the Authorization Server (AS), what tokens look like, what claims they carry, where they are validated, and how scopes map to Admin API capabilities. Today the Admin API has a single shared admin role and no token-based identity at all (TB-1, TB-2, T-1, T-3, T-15, T-16 in the threat model).

## Decision

We will use the **OAuth2 client credentials grant (RFC 6749 §4.4)** with the following properties:

1. Client authentication to the AS uses **`private_key_jwt`** (RFC 7523) as the preferred method; partners that cannot support asymmetric client auth in the v1 timeline may use `client_secret_basic` over TLS, with mandatory rotation every 90 days, and must migrate to `private_key_jwt` within 12 months.
2. Tokens are **signed JWTs (RS256 or ES256)** validated by the gateway against a cached, periodically refreshed JWKS. The Admin API re-validates `iss`, `aud=admin-api`, `exp`, `nbf`, and partner-specific claims using the same JWKS. The gateway and Admin API use a `jti` cache to reject replay within the validity window.
3. Token lifetime is **≤15 minutes**. No refresh tokens (client credentials grant does not use them).
4. Each partner is registered as a distinct `client_id` with a fixed, server-side-configured set of scopes. Client-requested scopes are intersected with the configured set; broader scopes are ignored. Scopes follow `partner:<route-group>:<action>` (e.g. `partner:tenant-config:read`).
5. Tokens carry `tenant_id` (or equivalent partner-scope identifier) as a custom claim. Tenant identity used by the Admin API is **always derived from the token**, never from request bodies or path parameters that the client can manipulate.
6. Where the platform supports it, tokens are bound to the partner's mTLS client certificate (`cnf`/x5t#S256, RFC 8705) to prevent bearer-token theft. Where mTLS to the partner is not yet feasible, token theft is mitigated by short lifetimes and source-IP allowlisting (S-ADR-005).

## Security and Architecture Implications

- Trust boundaries: TB-5 (partner → AS) is hardened by `private_key_jwt` (no shared-secret transmission). TB-1 and TB-2 enforce token validation independently.
- Defense in depth: validation at the gateway and re-validation at the Admin API; replay cache; short lifetime; audience and issuer pinning; optional sender-constrained tokens.
- Least privilege: per-`client_id` scopes; client cannot inflate scope; tenant scoping enforced from claim, not from request input.
- Fail-safe defaults: missing/invalid token → 401; invalid `aud` or unknown scope → 403; AS unreachable but JWKS cached and token still valid → continue (graceful), unknown signing key → fail closed.
- Attack surface reduction: no refresh tokens, no implicit/authorization-code paths exposed for partner; only `/token` is partner-facing on the AS.
- Separation of concerns: token issuance is owned by the AS; validation is centralised at the gateway; authorisation (scope/tenant) is centralised in a PDP module shared between gateway and Admin API.
- Secure configuration / secret handling: partner public keys stored in the AS configuration (Git-tracked is acceptable for **public** keys only); private keys stay on the partner side; any AS-issued client secrets are stored in the secrets store (S-ADR-005).
- Supply-chain implications: depends on the AS product/library — must be a maintained, verified component with regular CVE updates; SBOM tracked.

## Alternatives Considered

- **Static API keys (long-lived, opaque tokens).** Trade-off: simplest to implement; works for any HTTP client. Rejected: long lifetimes amplify credential-theft impact (T-1, T-11), no standard scope/`aud` model, no replay protection, hard to rotate at scale, weak audit-trail correlation.
- **mTLS-only (no OAuth tokens).** Trade-off: strong cryptographic identity; no bearer-token theft. Rejected for v1: partner has explicitly asked for OAuth2 client credentials; mTLS-only would push PKI burden onto partners that may not be ready; we still adopt mTLS as a *binding* mechanism for tokens (RFC 8705) where supported.
- **`client_secret_basic` only (no `private_key_jwt`).** Trade-off: simplest partner integration. Rejected as the long-term default: shared-secret transmission to the AS is more vulnerable to leakage (T-1, T-11); allowed as a transitional option only.
- **Opaque tokens with introspection on every request.** Trade-off: trivial revocation. Rejected for hot path: introspection latency and AS availability become coupled to Admin API SLOs (T-14). Mitigated by signed JWT + short lifetime + JWKS caching; introspection used only for revocation events (out-of-band).

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PW.7, PW.8 (auth design) | `docs/security/arc42-section-8.md` §8.1 |
| `CWE Top 25` | Y | CWE-287 (improper auth), CWE-862 (missing authz), CWE-863 (incorrect authz) | `docs/security/threat-model.md` (T-1, T-3, T-15, T-16) |
| `OWASP ASVS` (Level 1/2/3) | Y — Level 2 | V2 (Authentication), V3.5 (Token-based session), V4 (Access control), V13.2 (RESTful web service) | `docs/security/arc42-section-8.md` §8.1, §8.2 |
| `SBOM` / `VEX` / `SLSA` | Y | SBOM for AS and validator libraries | Artefact registry |
| `OWASP SAMM` | Y | Design → Security Requirements; Implementation → Secure Build (validator libs) | `docs/security/samm-assessment.md` |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 3, 4, 6 (per-session, dynamic policy, dynamic authn/authz) | `docs/security/zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y | Annex I §1(b), §1(d) — protection from unauthorised access | This S-ADR |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.5.15 (access control), A.5.16 (identity management), A.8.5 (secure authentication) | This S-ADR |
| Other (name) | N/A | N/A | N/A |

## Consequences

- Positive: standards-based, auditable identity for every partner call; replay-resistant; revocation possible via `client_id` disable + JWKS rotation; foundation for per-partner least-privilege authorisation (S-ADR-003).
- Negative / accepted trade-offs: partners must manage a private key (for `private_key_jwt`) or rotate secrets every 90 days; JWKS must be highly available; AS becomes a critical dependency.
- Required follow-up work: configure AS clients per partner; document partner integration guide; build replay (`jti`) cache; build JWKS cache with refresh policy; load-test token validation latency.
- Re-evaluation trigger (date, scope change, incident): (a) any token-handling library CVE; (b) any partner credential incident; (c) move to v2 (BFF) per S-ADR-001; (d) annual review.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001, S-ADR-003, S-ADR-005.
- Threat model entries: T-1, T-3, T-11, T-14, T-15, T-16.
- arc42 Section 8 sections affected: 8.1, 8.2, 8.7, 8.8.
