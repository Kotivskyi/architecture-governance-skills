# Security Architecture Decision Record (S-ADR)

> **Producer:** `secure-architecture-governance` skill
> (template: `adr-template.md`).
>
> **Why this is an S-ADR (not a general ADR):** the decision is
> primarily about the trust boundary `TB-3` and the threats it
> defends against (`T-2`, `T-7`, `T-11`). Confidentiality and
> authenticity on the internal hop are the dominant concerns; there
> is no general-architecture aspect that would warrant a separate
> ADR-0NNN.

## ID and Title

- ID: **S-ADR-002**
- Title: Mutual TLS (mTLS) between Partner API and Internal Admin API
- Status: **accepted**
- Date: 2026-05-06
- Author(s): Security + Platform team

## Context

The Internal Admin API was designed for trusted, network-internal
callers. Exposing it to a public-facing service (Partner API) flips
the implicit trust assumption. Network segmentation alone is not
sufficient — a future config change, sidecar bug, or service-mesh
misconfiguration could allow a non–Partner-API caller to dial the
internal admin API. We need an **identity-bound, transport-layer**
proof of who is calling.

## Decision

We will require **mutual TLS (mTLS)** on every request from the
Partner API service to the Internal Admin API. Both ends present
X.509 certificates issued by the workload-identity store; both ends
verify cert chain, SAN, and revocation status. The Internal Admin
API **refuses** any request whose client cert does not chain to the
Partner API workload identity. TLS 1.3 only; cipher suite policy
restricted to AEAD suites.

## Security and Architecture Implications

- **Trust boundaries:** Encodes `TB-3` (Partner API → Internal
  Admin API) at the transport layer. Identity is no longer derived
  from IP, hostname, or HTTP header alone.
- **Defense in depth:** Adds a transport-layer authentication on
  top of network policy and any application-layer auth the Internal
  Admin API may have. Three independent layers protect the internal
  admin asset.
- **Least privilege:** Workload identity is scoped to the
  Partner API's least-privilege internal admin role. The mTLS
  principal cannot reach other internal services that don't accept
  it.
- **Fail-safe defaults:** Handshake failure = call fails (502 to
  partner) rather than fall back to HTTPS-only. No insecure
  fallback path.
- **Attack surface reduction:** Cipher suites limited to TLS 1.3
  AEAD; no client-cert-optional mode.
- **Separation of concerns:** mTLS is enforced by the platform
  (service mesh / native TLS), not handcoded in the application.
  Cert rotation is the workload-identity layer's responsibility.
- **Secure configuration / secret handling:** Private keys never
  written to disk in clear; fetched from workload-identity at
  process start; rotated daily; rotation drill quarterly (`AR-006`).
- **Supply-chain implications:** TLS library pinned via lock file;
  CVEs tracked via Renovate; SBOM includes the exact TLS stack.

## Alternatives Considered

| Option | Security trade-offs | Reason for rejection |
|--------|---------------------|----------------------|
| HTTPS only + bearer token + IP allowlist | Cheaper, simpler | IP allowlists drift; one network-policy mistake bypasses authentication; no transport-bound identity |
| Service mesh with SPIFFE/SPIRE managing mTLS | Same end state, richer identity model | Acceptable; treated as the *implementation* of this decision when the mesh adopts SPIFFE. Not a different decision |
| Application-layer signed request with rotating HMAC | Works without mesh | Easy to misconfigure; doesn't authenticate the network endpoint, only the message; weaker than mTLS |
| No mutual auth, rely on network segmentation | Lowest friction | Single-misconfig blast radius is the entire internal admin API |

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PW.5 (use secure components), RV.1 | TLS-config policy + cipher-suite test |
| `CWE Top 25` | Y | CWE-295 (Improper Cert Validation), CWE-319 (Cleartext Transmission) | `threat-model.md` T-7, mTLS handshake test |
| `OWASP ASVS` (Level 1/2/3) | Y — **Level 2** | V9.1 (Communication security), V9.2 (Server communication) | `arc42-section-8-security.md` §8.3 |
| `SBOM` / `VEX` / `SLSA` | Y | SBOM enumerates TLS stack; VEX dispositions for any CVEs | CI artefact store |
| `OWASP SAMM` | Y | Design / Security Architecture | `samm-assessment-template.md` (not produced for v1; trigger at 6 months) |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 2 (secure comms regardless of network), 4 (dynamic policy), 6 (dynamic authn) | `zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y | Confidentiality of internal communications | `arc42-section-8-security.md` §8.3 |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | Secure system architecture and engineering principles; secure coding | This S-ADR + arc42 §8.3 |
| Other (name) | — | — | — |

## Consequences

- **Positive:**
  - Authenticated, encrypted transport for the highest-value internal
    boundary.
  - Mitigates `T-2`, `T-7`, partially `T-11`.
  - Compatible with Zero Trust tenet 2 (secure comms regardless of
    network location).
- **Negative / accepted trade-offs:**
  - Cert rotation is now an operational concern (`AR-006`).
  - Handshake adds ~5–10 ms on cold connections; mitigated by
    keep-alive HTTP/2 connections + pooling.
  - Local development needs a workload-identity emulator or dev
    cert pair (one-time tooling investment).
- **Required follow-up work:**
  - Quarterly cert rotation drill in staging.
  - Alerting on mTLS handshake failure rate (security signal).
- **Re-evaluation trigger:**
  - Adoption of full service mesh with SPIFFE identities (would
    supersede the implementation, not the decision)
  - Any incident touching `T-2`, `T-7`, `T-11`
  - Default cadence: 12 months

## Cross-References

- Related ADRs / S-ADRs: `S-ADR-001` (partner identity at TB-1)
- Threat model entries: `T-2`, `T-7`, `T-11`
- arc42 Section 8 sections affected: §8.3 Encryption in Transit,
  §8.8 Secrets and Configuration, §8.10 Deployment Security
