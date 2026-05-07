# ADR-001: Introduce a partner edge in front of the internal admin API

## Status

Accepted.

## Context

The internal admin API today lives inside the corporate VPC and trusts callers based on network position. We need to expose a defined subset of it to a partner over the public internet.

There are roughly three shapes this could take:

1. **Repoint the internal API to also have a public listener**, with auth bolted on.
2. **Build a new partner-specific service** that re-implements the in-scope endpoints in a public-facing process and calls down to internal stores.
3. **Put a dedicated partner edge (API gateway) in a DMZ**, in front of the existing internal API. The internal API stays VPC-only.

## Decision

Option 3: a dedicated partner edge in a DMZ / public subnet, in front of the existing internal API.

The internal admin API's network exposure does not change. Every partner request enters via the gateway, which performs TLS termination, OAuth2 validation, scope enforcement, rate limiting, and audit emission, then re-issues the request to the internal API over mTLS as a dedicated service principal.

## Consequences

Positive:

- Internal API's threat model is largely unchanged. The "designed for VPC-only" assumption that the existing implementation bakes in remains valid.
- Security controls (authn, authz, rate limit, audit, header hygiene) live in one place and can be reasoned about as a unit.
- Rollback is trivial: revert the gateway config, partner is gone. No surgery on the internal API.
- We can swap or upgrade the gateway without touching the internal API, and vice versa.

Negative:

- One more component to operate and patch.
- Latency is slightly higher than a direct call (one extra hop within our infrastructure).
- We have to be careful about feature drift: the gateway's view of an endpoint and the internal API's behavior must stay in sync (covered by CTL-AUTHZ-04, CTL-DATA-02, CTL-OPS-05).

Rejected alternatives:

- **Option 1 (public listener on the internal API)** rejected: the internal API was never threat-modelled for public traffic; co-locating the public attack surface with the existing trust assumptions is the highest-risk choice.
- **Option 2 (separate partner service)** rejected for now: doubles the implementation effort, introduces drift between two implementations of the same logic, and is unnecessary for a single-partner integration. Could be revisited if we ever go multi-partner with diverging requirements.
