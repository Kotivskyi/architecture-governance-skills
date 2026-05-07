# Architecture Decision Record

> **Producer:** `isaqb-architecture-governance` skill
> (template: `architecture-decision-template.md`).
>
> **Why this is an ADR (not an S-ADR):** the *primary* driver is the
> latency budget (`QS-001`). The decision has a security side-effect
> (revocation lag), which is documented but is not the determinant.
> The security framing of the same trade-off — and the explicit
> walk through the eight security principles — lives in `S-ADR-001`,
> which references this ADR.

## Status

- Proposed / Accepted / Superseded / Deprecated: **Accepted**
- Date: 2026-05-06
- Decision owner: Partner API tech lead

## Context

- **Problem:** OAuth2 token introspection adds an HTTPS round-trip to
  the IdP on every partner request. The IdP RTT alone consumes a
  large share of the 80 ms hot-path budget (`QS-001`).
- **Forces and constraints:**
  - p99 added by the partner edge must be < 80 ms (`QS-001`).
  - Partners are machine clients with stable `client_id`s; tokens
    are short-lived.
  - Token revocation must be possible, but does not need to be
    sub-second for v1.
- **Quality attributes affected:** `QS-001` (latency), `QS-004`
  (availability — fewer external calls = fewer failure modes),
  and security side-effect on revocation immediacy (see `S-ADR-001`).

## Decision

- **Chosen option:** Cache OAuth2 token introspection results at the
  Partner API edge keyed by SHA256(token) for **60 seconds**, with
  short negative-cache TTL on `inactive`. Token TTL itself is short
  (≤ 15 min) so cached entries naturally bound the maximum stale
  window.

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Introspect every request | Strongest revocation immediacy | Adds full IdP RTT to every request | Blows the 80 ms p99 budget |
| Use signed JWT access tokens (verify locally) | No introspection RTT at all | Requires JWT issuance from IdP; revocation needs a separate denylist; current IdP issues opaque tokens | Out of scope for v1 (IdP change) — listed as a future follow-up |
| Cache 60 s (chosen) | Predictable hot-path cost; bounded stale window | Up to 60 s of revocation lag | — |

## Consequences

- **Positive:**
  - Hot-path budget for token validation drops to a Redis lookup
    (~1 ms typical).
  - Cache hit ratio target ≥ 99% means IdP RTT is exercised only on
    cache cold-start and after expiry.
  - Reduces IdP load, decoupling Partner API availability from
    short IdP blips.
- **Negative:**
  - Up to 60 s revocation lag for a compromised token.
  - Cache poisoning risk if introspection result is malformed —
    mitigated by strict schema validation before insertion.
- **Follow-up work:**
  - Track IdP migration to JWT issuance as a future option (would
    supersede this ADR).
  - Re-evaluate the 60 s window if any partner flow handles
    sensitive scopes (currently none in v1).

## Links

- Related specs: `docs/architecture/design/01-system-design.md` §DD-1
- Related plans: load test plan for `QS-001`
- Related risks: `AR-002` (PII expansion would tighten the trade-off)
- Related security ADR: `S-ADR-001` (security framing of the same
  decision)
