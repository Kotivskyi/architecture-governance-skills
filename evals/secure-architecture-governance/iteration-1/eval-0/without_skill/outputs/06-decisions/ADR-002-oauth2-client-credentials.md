# ADR-002: OAuth2 client_credentials with short-lived JWTs; mTLS internally

## Status

Accepted.

## Context

The integration is service-to-service: the partner's backend calls our API. There are no end users at the partner whose identities we need to represent in the call.

We must pick:

1. The auth flow at the public edge.
2. The auth between the gateway and the internal API.

For (1), the candidates were: OAuth2 `client_credentials`, mTLS-only (no token), API keys, OAuth2 `authorization_code` (rejected immediately — wrong shape; no end users). For (2): mTLS, network-only trust, signed-headers-only, OAuth2 service-to-service.

## Decision

**Public edge (partner -> gateway):** OAuth2 `client_credentials` grant. The partner authenticates to **our IdP** with either a `client_secret` or, preferably, `private_key_jwt` (CTL-SEC-01) and receives a short-lived JWT (TTL <= 15 min, no refresh tokens). Tokens carry scopes that map to the endpoint allowlist.

**Internal hop (gateway -> internal API):** mTLS using a certificate from internal PKI, with the gateway acting as a dedicated `partner-edge` service principal. The gateway also signs a small set of forwarded headers (e.g. `client_id`, `request_id`, presented scopes) so the internal API has verifiable context without re-validating the JWT.

## Rationale

- `client_credentials` is the standardised pattern for machine-to-machine. It gives us scopes, a clean revocation story, and integrates with our existing IdP rather than us building bespoke key management.
- Short-lived tokens limit the window in which a leaked token is useful. We pair this with a gateway-level deny-list (CTL-OPS-03) for sub-TTL revocation.
- `private_key_jwt` is preferred over a shared `client_secret` because the partner's private key never has to be transmitted to us.
- mTLS on the internal hop gives the internal API a strong, transport-level guarantee that the caller is the partner edge (and not anyone else who can route to the VPC). Combined with the partner-edge SP's restricted permissions, an attacker who somehow gets onto the network still cannot use this path to call the shared `admin` role.
- Signing forwarded headers (rather than re-validating the JWT at the internal API) keeps the trust boundary clean: the gateway is the single place that understands public OAuth2, and the internal API only ever has to understand internal identities and signed gateway headers.

## Consequences

Positive:

- Standards-based, auditable, well-supported by tooling and IdPs.
- Clean separation: the IdP is the place where partner identity and scopes live; the gateway is the place where they're enforced; the internal API is unchanged structurally.
- Revocation works at multiple layers (IdP for new tokens, gateway deny-list for in-flight tokens, mTLS cert revocation as a worst-case backstop).

Negative:

- We depend on an IdP being available to issue tokens. Mitigated: token TTL allows the partner to cache for nearly the full TTL, smoothing IdP unavailability blips. If the IdP is down for >= 15 min, partner traffic is interrupted; that's acceptable for a partner integration.
- mTLS adds operational overhead (cert lifecycle). Mitigated: rotation playbook (CTL-NET-05) and HSM-backed keys (CTL-NET-04).

Rejected alternatives:

- **API keys only:** rejected. No standardised scoping, no built-in TTL, harder to rotate, no signature so any system that stores or logs them effectively holds a credential.
- **mTLS-only at the public edge:** rejected. Workable in principle but loses the scope mechanism. Partner would need a cert per "scope-equivalent" which is awkward; revocation is heavier; integration with our IdP-based identity is poor.
- **OAuth2 + no mTLS internally:** rejected. The internal API would either trust gateway-supplied identity headers blindly (TM-API-03) or have to re-validate the public JWT, which leaks the public trust model into the internal service.
