# ADR-003: Replace the shared `admin` role for partner traffic with a least-privilege scope model

## Status

Accepted.

## Context

Today the API uses a single shared `admin` role for all internal callers. That model is fine for a VPC-internal trust boundary where every caller is implicitly trusted, but it's incompatible with exposing the API to a partner because:

- It gives every caller more privilege than they need.
- It makes per-caller attribution impossible (we cannot tell partner traffic from internal traffic at the role level).
- A compromised credential confers full admin privilege.

We could either retrofit per-caller roles across the entire API (expensive and out of scope for this work) or scope down only the partner-facing path.

## Decision

For the partner-facing path:

1. Define **OAuth2 scopes** per logical capability (e.g. `reports.read`, `users.read`, `audit.read`).
2. Maintain a **scope-to-endpoint matrix** at the gateway (default-deny, in source control, unit-tested — CTL-AUTHZ-01..02).
3. Create a single internal **`partner-edge` service principal** that the gateway uses (via mTLS) to call the internal API. This SP is granted only the union of permissions needed by the allowlisted endpoints — never the shared `admin` role.
4. The internal API independently re-checks that the requested endpoint is allowed for the calling SP (CTL-AUTHZ-03).

The shared `admin` role is **never** exposed to the gateway, the IdP, or the partner.

Internal callers continue to use the shared `admin` role unchanged. Their workstream is out of scope for this ADR.

## Consequences

Positive:

- The blast radius of a partner credential compromise is bounded by the granted scopes, not by `admin`.
- Per-caller attribution: the gateway sees `client_id` -> scopes; the internal API sees `partner-edge` SP + `request_id` headers; both are recorded in audit (CTL-AUD-01, CTL-AUD-05).
- Adding a new capability for the partner is a deliberate, reviewed change (matrix update + per-endpoint review CTL-DATA-01) rather than an implicit grant.
- Defense in depth: a bug in the matrix (gateway side) is caught by the internal API's independent allowlist check.

Negative:

- More moving parts: scopes (at IdP), matrix (at gateway), SP permissions (at internal API). Mitigated by CTL-AUTHZ-04 (single source of truth + drift detection).
- Slightly more friction when adding endpoints to the partner allowlist. We consider this friction a feature, not a bug.

Rejected alternatives:

- **Just give the partner the existing `admin` role with rate limits.** Rejected outright: collapses to "if you have any access, you have all access." Fails TM-IDP-01 (any credential compromise = full admin). Also fails the per-caller scoping requirement that motivates this whole exercise.
- **Two roles: `admin` (internal) and `partner` (external) with the same permission set.** Rejected: still no per-capability scoping, still gives the partner everything it might ever need, still an all-or-nothing compromise.
- **Per-partner roles inside the internal API.** Worth doing eventually for a multi-partner future, but a heavier change. The current design keeps the option open: a second partner would get a second SP with its own scope-to-endpoint matrix.
