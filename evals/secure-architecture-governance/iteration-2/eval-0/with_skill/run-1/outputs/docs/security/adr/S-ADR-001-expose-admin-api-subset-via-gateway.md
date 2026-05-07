# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-001
- Title: Expose only a curated subset of the admin API via a dedicated edge gateway in a DMZ
- Status: proposed
- Date: 2026-05-06
- Author(s): Platform Security, Admin API tech lead

## Context

The admin API was designed for callers inside the corporate VPC. We now need to expose a defined subset of its operations to a single partner company over the public internet. The decision of **how** the API is reached from the internet — directly, via an existing reverse proxy, or via a dedicated edge gateway in a DMZ — is load-bearing on every other security decision in this change:

- It defines the new trust boundary (TB-1, TB-2 in the threat model).
- It determines where token validation, rate limiting, and route allowlisting happen.
- It determines whether the admin API has to absorb internet-grade attack traffic directly.

The admin API today binds to a private network, has no rate limiting, no audit-quality logging, and assumes any caller is already authenticated as an internal admin. Pointing the public internet at it without a forward layer would amplify every other gap.

## Decision

We will expose **only a named, curated subset** of admin API operations to the partner, and **only via a dedicated edge gateway** placed in a DMZ subnet. The admin API itself will keep its private binding and only accept traffic from the gateway's workload identity over **mutual TLS**, with a signed internal request envelope carrying the partner principal. The gateway enforces TLS termination, OAuth2 token validation, route allowlist, rate limiting, request-shape limits, and emits the canonical audit event for the call.

## Security and Architecture Implications

- **Trust boundaries:** Creates TB-1 (internet → DMZ gateway) and TB-2 (DMZ gateway → admin API). Both are explicit, named, validated, and policed at a single chokepoint.
- **Defense in depth:** Two independent layers — gateway authn/route-allowlist, then API authn re-validation + scope check — protect every partner-reachable operation. Threats T-1, T-3, T-4, T-7 all gated twice.
- **Least privilege:** The partner reaches only the allowlisted routes; the gateway's identity is the only thing the admin API trusts from outside; the admin API's own service account scope-down is in progress (see T-12 follow-up).
- **Fail-safe defaults:** Gateway and API both deny by default. Unknown route → 404 at gateway, never forwarded. Unknown scope → 403 at API. TLS handshake failure → connection dropped, never falls back to plaintext.
- **Attack surface reduction:** Public ingress is one URL prefix on one gateway, not the whole admin API. Internal-only routes remain unreachable from the internet.
- **Separation of concerns:** Authentication, rate limiting, route allowlisting, and ingress logging are concentrated in the gateway, not scattered into the admin API code. The API keeps its existing concerns; the gateway is the cross-cutting policy point.
- **Secure configuration / secret handling:** Gateway TLS keys, mTLS key pairs, JWKS pin, and partner client metadata live in the platform secret store; rotated on a documented cadence; never committed to source.
- **Supply-chain implications:** Adds one component (gateway) to the SBOM. Image must be signed; provenance verified at deploy. Gateway is a known-quantity managed gateway product or hardened OSS deployment, not a bespoke proxy.

## Alternatives Considered

1. **Expose the admin API directly to the internet behind a generic load balancer.**
   - *Security trade-offs:* No place to enforce route allowlist, OAuth2 introspection, or rate limiting outside the API itself; would require retrofitting all of those into the API; would expose the entire API surface, including internal-only routes, to anyone who can probe.
   - *Reason for rejection:* Maximises attack surface (T-7, T-9, T-11) and concentrates risk inside the existing application. Violates separation of concerns and attack-surface reduction.

2. **Reuse the existing internal reverse proxy that fronts other VPC services.**
   - *Security trade-offs:* Internal proxy is not in a DMZ, has no OAuth2 introspection, and shares its policy plane with internal-only traffic — a misconfiguration would expose more than intended. No clear blast-radius separation.
   - *Reason for rejection:* Couples partner-facing policy to internal traffic policy; one bad rule change risks exposing internal routes. Trust boundary becomes implicit, which the threat model explicitly forbids.

3. **Per-partner sidecar in the admin API pod doing token validation in-process.**
   - *Security trade-offs:* Brings internet-grade attack traffic to the same compute as the admin API; rate-limit memory shared with API workload; harder to reason about TB-1/TB-2 separation; complicates blue/green of policy independently of the API.
   - *Reason for rejection:* Loses the chokepoint property; complicates incident response (cannot black-hole partner traffic without touching the API).

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PW.1 (design for security), PW.4 (reuse secure components), PO.5 (protect software) | This S-ADR; gateway deployment manifests; arc42 §8.10. |
| `CWE Top 25` | Y | CWE-284 (Improper Access Control), CWE-200 (Information Exposure), CWE-668 (Exposure of Resource to Wrong Sphere) | Threat model T-7, T-8, T-11. |
| `OWASP ASVS` (Level 1/2/3) | Y (Level 2) | V1.1, V1.4 (architecture & trust boundaries), V13 (API) | Threat model + arc42 §8. |
| `SBOM` / `VEX` / `SLSA` | Y | SBOM for gateway image; SLSA build provenance level ≥ 2 | CI artefact store; release notes. |
| `OWASP SAMM` | Partial | Design — Threat Assessment, Security Architecture | Deferred to next quarterly SAMM review (see README). |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 1, 2, 3, 4 | `zero-trust-applicability.md`. |
| `EU CRA` (Reg. 2024/2847) | Y | Annex I §1 (security by design); Annex I §2 (vulnerability handling supports re-evaluation triggers) | This S-ADR + threat model. |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.8.27 (secure system architecture and engineering principles), A.8.28 (secure coding) | This S-ADR (architecture); secure-coding governance (out of scope here). |
| Other | N/A — no further frameworks apply to this decision. | | |

## Consequences

- Positive:
  - Single, explicit chokepoint for partner traffic policy.
  - Admin API stays a private service; internal callers' threat model is largely unchanged by this work.
  - Route allowlist makes it impossible to "accidentally" expose new admin endpoints — a positive forcing function.
- Negative / accepted trade-offs:
  - One new component to operate (gateway) and to keep patched.
  - Two TLS hops (internet→gateway, gateway→API); slightly higher latency. Accepted: admin operations are not latency-critical.
  - Adds a deploy dependency: changes to allowlisted routes require a gateway config change in addition to API code.
- Required follow-up work:
  - Stand up DMZ subnet + gateway; mTLS between gateway and admin API.
  - Lock admin API to accept only the gateway's workload identity at the network layer.
  - Define the canonical "ingress audit event" emitted by the gateway and consumed by the audit log sink (see S-ADR-003).
  - Complete admin API service-account scope-down (mitigation for T-12) by end of Q3 2026.
- Re-evaluation trigger:
  - New partner onboarded (consider per-partner gateway tenancy vs shared).
  - Any change to the curated route subset.
  - Any incident involving the gateway or its policy plane.
  - Annual review otherwise.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-002 (authn / authz model that the gateway enforces), S-ADR-003 (rate limiting + audit log that the gateway emits).
- Threat model entries: TB-1, TB-2; T-3, T-4, T-7, T-8, T-10, T-12.
- arc42 Section 8 sections affected: 8.1, 8.2, 8.3, 8.6, 8.7, 8.10.
