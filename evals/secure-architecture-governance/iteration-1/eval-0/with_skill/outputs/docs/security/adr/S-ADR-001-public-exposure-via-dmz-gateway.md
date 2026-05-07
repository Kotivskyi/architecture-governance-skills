# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-001
- Title: Expose the partner-allowed Admin API subset via a DMZ API Gateway with WAF, not by exposing the Admin API directly
- Status: proposed
- Date: 2026-05-06
- Author(s): Platform Security Architecture

## Context

The internal Admin API was designed for VPC-internal callers only. We need to expose a subset of its endpoints to a partner over the public internet. The Admin API today has no rate limiting, no audit trail, a single shared admin role, and assumes implicit network trust. Putting it directly on the internet would simultaneously enlarge the attack surface (TB-1 in the threat model) and weaken the existing internal-only assumptions for current operators.

Trust boundaries affected: TB-1 (public internet → DMZ), TB-2 (DMZ → Admin API in VPC). Data flows crossing TB-1 carry confidential admin data. Regulatory framing: ISO 27001/27002 A.8.20–A.8.23 (network security), EU CRA Annex I where applicable to commercial product exposure.

## Decision

We will introduce a dedicated API Gateway in a public DMZ, fronted by a Web Application Firewall, that terminates TLS, validates OAuth2 tokens, enforces rate limits, applies a per-partner route allowlist, and forwards requests over **mTLS** to the Admin API inside the VPC. The Admin API will not be reachable from the public internet; all external traffic must traverse the gateway. The gateway is treated as a security-critical component with its own deployment pipeline, hardening baseline, and incident-response runbook.

## Security and Architecture Implications

- Trust boundaries: introduces an explicit DMZ trust boundary (TB-1) and re-establishes a service-identity boundary (TB-2) via mTLS, replacing implicit VPC trust.
- Defense in depth: WAF → gateway auth/rate-limit → mTLS → Admin API per-route auth → per-tenant authorisation. At least three independent layers protect every critical asset.
- Least privilege: gateway can only call the partner-allowed routes; outbound network policy from the gateway permits only the Admin API and the AS/JWKS endpoints.
- Fail-safe defaults: route allowlist is deny-by-default; any unrecognised route returns 404 at the gateway without reaching the Admin API; gateway fails closed if WAF is unhealthy (configurable, default closed for partner traffic).
- Attack surface reduction: Admin API stays VPC-internal; only the gateway is internet-facing, with a minimal public attack surface (TLS, OAuth-validated routes only).
- Separation of concerns: authentication, rate limiting, audit emission, and request validation are concentrated at the gateway, not scattered through the Admin API codebase.
- Secure configuration / secret handling: gateway TLS and mTLS certificates managed by the platform PKI / KMS; no secrets in the gateway image or Git-tracked config.
- Supply-chain implications: gateway is a new dependency surface — image must be from a verified registry, SBOM-published, signed with cosign, and tracked in the dependency inventory.

## Alternatives Considered

- **Direct internet exposure of the Admin API behind only OAuth2.** Trade-off: lowest infra cost; fastest to ship. Rejected: combines the largest attack surface change with the weakest defense-in-depth, leaves rate limiting, WAF, and per-route allowlisting to be retrofitted into the Admin API codebase, and contaminates the Admin API's threat model for both internal and external callers.
- **VPN / IPsec tunnel to the partner instead of public exposure.** Trade-off: keeps all traffic VPC-internal; eliminates internet-facing surface. Rejected: does not match the partner's stated requirement (public OAuth2 client credentials over HTTPS); creates per-partner network operations burden that does not scale; still leaves the shared-admin-role and audit-trail gaps unaddressed.
- **Backend-for-Frontend (BFF) — a new dedicated partner API service that calls the Admin API internally.** Trade-off: maximum isolation; per-partner contract surface explicit. Rejected for v1 due to engineering cost and time-to-market; **kept as the v2 evolution path** if more than one or two partners are onboarded or if endpoint shapes diverge from internal-admin shapes. Re-evaluation trigger noted below.

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PO.5, PW.4, PW.7, PS.1 | `docs/security/arc42-section-8.md` §8.10; CI pipeline config |
| `CWE Top 25` | Y | CWE-285 (improper authz), CWE-200 (info exposure), CWE-770 (resource exhaustion) | `docs/security/threat-model.md` (T-9, T-10, T-12) |
| `OWASP ASVS` (Level 1/2/3) | Y — Level 2 | V1.5, V4, V7, V9, V13 | `docs/security/arc42-section-8.md` |
| `SBOM` / `VEX` / `SLSA` | Y | SBOM (CycloneDX) for gateway and Admin API images; cosign-signed; SLSA Build Level 3 target | Artefact registry; `docs/security/arc42-section-8.md` §8.9 |
| `OWASP SAMM` | Y | Design → Security Architecture (Stream A); Operations → Environment Management | `docs/security/samm-assessment.md` |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 1, 2, 4, 6 | `docs/security/zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y (if product is in scope) | Annex I §1(b), §1(d), §2 — secure-by-default, minimised attack surface | `docs/security/arc42-section-8.md` |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.8.20 (network security), A.8.21 (security of network services), A.8.22 (segregation), A.8.23 (web filtering), A.8.27 (secure system architecture), A.8.28 (secure coding) | This S-ADR + `docs/security/arc42-section-8.md` |
| Other (name) | N/A | N/A | N/A |

## Consequences

- Positive: Admin API stays VPC-internal; partner exposure is bounded to a small, specifically-hardened component; rate-limiting/WAF/audit/allowlist are now first-class architectural concerns rather than per-endpoint hacks.
- Negative / accepted trade-offs: one extra hop (latency budget impact ~10–20 ms p95); a new operational surface to maintain (gateway upgrades, certificate rotation, WAF rule tuning).
- Required follow-up work: deploy gateway and WAF in DMZ; provision PKI for mTLS to Admin API; integrate with audit log pipeline (S-ADR-004); load-test rate limits; pen-test the public surface before partner go-live.
- Re-evaluation trigger (date, scope change, incident): (a) onboarding of a third partner or any partner with materially different endpoint shapes — re-evaluate BFF alternative; (b) any incident affecting the gateway; (c) annual review.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-002 (token model), S-ADR-003 (per-partner authorisation), S-ADR-004 (rate limiting + audit), S-ADR-005 (secrets).
- Threat model entries: T-2, T-9, T-10, T-12, T-13, T-17.
- arc42 Section 8 sections affected: 8.1, 8.2, 8.3, 8.6, 8.7, 8.10.
