# Security Architecture Decision Record (S-ADR)

> **Producer:** `secure-architecture-governance` skill
> (template: `adr-template.md`).
>
> **Why this is an S-ADR (not a general ADR):** the decision is
> primarily about authentication of partner identity at a trust
> boundary (TB-1), with explicit security-principle implications and
> compliance evidence. The latency-driven introspection-cache
> trade-off is general and lives in `ADR-0001`; this S-ADR focuses
> on the security framing.

## ID and Title

- ID: **S-ADR-001**
- Title: OAuth2 client_credentials with cached introspection at the
  partner edge
- Status: **accepted**
- Date: 2026-05-06
- Author(s): Security + Partner API team

## Context

Partners are software clients (no human users); v1 has no end-user
delegation. We need machine-to-machine authentication that is
industry-standard, supports per-partner identity (for rate limit and
audit), and works with our existing IdP. The auth flow crosses
trust boundary `TB-1` (public internet → partner edge).

## Decision

We will use **OAuth2 client_credentials** as the only partner
authentication flow in v1. Each partner is issued a `client_id` and a
`client_secret` (or, where supported, a key-pair private key).
Partners obtain short-lived opaque bearer tokens from the IdP and
present them on every request. The Partner API service validates
each token via IdP **introspection** (cached in Redis for 60 seconds,
keyed by SHA256 of the token).

## Security and Architecture Implications

- **Trust boundaries:** Defines the partner identity at TB-1.
  Identity is established **only** by introspection of an
  IdP-issued token; never from request body or headers under
  partner control.
- **Defense in depth:** (1) TLS 1.3 transport, (2) bearer token,
  (3) introspection / signature check at the IdP, (4) per-partner
  rate-limit gate before any internal call, (5) curated endpoint
  allowlist, (6) internal admin's own RBAC.
- **Least privilege:** Each partner's IdP scope grants only the
  curated subset they are entitled to; internal admin still runs
  its own RBAC against the Partner API's mTLS principal.
- **Fail-safe defaults:** Missing or malformed token = 401. IdP
  introspection failure on cache miss = 503 (fail closed) rather
  than allowing the request.
- **Attack surface reduction:** Only the token endpoint and
  curated `/v1/admin/...` endpoints are exposed. No password,
  no MFA UI, no session cookies — strictly machine-to-machine.
- **Separation of concerns:** Authentication is enforced in a
  dedicated `AuthFilter` separate from rate limit, idempotency,
  and audit; each filter is independently testable.
- **Secure configuration / secret handling:** Partner secrets live
  only in the IdP. The Partner API service holds **no** partner
  secrets. mTLS client cert (for the internal hop) lives in the
  workload-identity store and rotates daily.
- **Supply-chain implications:** OAuth2 client libraries pinned in
  lock file; SBOM published; Renovate-tracked.

## Alternatives Considered

| Option | Security trade-offs | Reason for rejection |
|--------|---------------------|----------------------|
| API keys (long-lived static) | Simple to issue, but no built-in rotation, no scopes, indistinguishable from a stolen key | Inadequate revocation and scope semantics |
| mTLS for partner authentication (no OAuth2) | Strongest binding of identity to private key | Requires every partner to manage CSR/cert lifecycle; high partner-side friction; not idiomatic for partner B2B APIs |
| OIDC with end-user delegation | Stronger when there is an end user | No end-user identity in v1 surface (`AR-002` triggers re-evaluation if PII enters scope) |
| Signed JWT access tokens (no introspection) | No introspection RTT; faster cache-cold path | IdP doesn't issue JWTs today (`TD-001`); revocation needs a separate denylist; deferred |

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PW.4 (verify code), PS.1 (secure software config), RV.1 (vuln tracking) | CI policy + lockfile + SBOM |
| `CWE Top 25` | Y | CWE-287 (Improper Authentication), CWE-294 (Authentication Bypass by Capture-Replay) | `threat-model.md` T-1, T-10 |
| `OWASP ASVS` (Level 1/2/3) | Y — **Level 2** | V2.1, V2.2 (token-based authentication), V2.10 (service authentication) | `threat-model.md` cross-ref + `arc42-section-8-security.md` §8.1 |
| `SBOM` / `VEX` / `SLSA` | Y | SLSA L2 build provenance | CI artefact store |
| `OWASP SAMM` | Y | Design / Threat Assessment, Design / Security Requirements | `threat-model.md` |
| `Zero Trust` (NIST SP 800-207) | Y — partial | Tenets 2 (secured comms), 3 (per-session access), 6 (dynamic authn) | `zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y | Authentication of all access; logging of partner actions | `arc42-section-8-security.md` §§8.1, 8.7 |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | Secure system architecture and engineering principles | This S-ADR + threat model |
| Other (name) | — | — | — |

## Consequences

- **Positive:**
  - Industry-standard partner authentication; partners onboard with
    familiar tooling.
  - Per-partner identity → enables per-partner rate limit (`QS-002`)
    and audit (`S-03`).
  - Token revocation is centralised in the IdP.
- **Negative / accepted trade-offs:**
  - Up to **60 s** of revocation lag from cached introspection
    (mirrors `ADR-0001`). Acceptable in v1 because no PII is
    exposed and curated operations are reversible.
  - Adds a hot-path Redis dependency (mitigated via fail-closed
    semantics and the `AuthFilter`'s own circuit breaker).
- **Required follow-up work:**
  - Track IdP migration to JWT issuance as a future option (could
    supersede this S-ADR + `ADR-0001`; tracked as `TD-001`).
  - Define partner secret-rotation playbook (IdP-side).
- **Re-evaluation trigger:**
  - Any new endpoint introducing PII (`AR-002`)
  - Any incident matching threat T-1
  - IdP capability change (e.g. JWT support landing)
  - Default cadence: with the threat-model 6-month review

## Cross-References

- Related ADRs / S-ADRs: `../../architecture/adr/0001-cache-token-introspection-at-edge.md`
- Threat model entries: `T-1`, `T-10`
- arc42 Section 8 sections affected: §8.1 Authentication, §8.5 Input
  validation (token shape), §8.7 Logging (auth events), §8.8 Secrets
