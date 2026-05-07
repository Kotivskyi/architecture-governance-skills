# ADR-005: Multi-tier rate limiting at the gateway

## Status

Accepted.

## Context

The API has no rate limiting today. That's defensible inside a VPC where every caller is known and capacity-planned. It is **not** defensible once the API is reachable from the public internet, where a single misbehaving (or compromised) partner client can:

- Exhaust internal API capacity, breaking SLO for internal callers.
- Trigger expensive operations at high frequency.
- Drive up costs (compute, downstream service quotas).
- Mask attack patterns inside legitimate traffic.

We can rate-limit at multiple layers (WAF, gateway, internal API). They solve different problems and are not substitutes for each other.

## Decision

Rate limits are enforced at the **gateway** in three tiers, plus structural protections elsewhere:

1. **Per-client (per `client_id`)**: a request-per-second budget plus a burst budget. Default starts conservatively and is published in the partner contract; can be raised on request after observed evidence (CTL-RL-01).
2. **Per-endpoint**: write/admin-action endpoints have a strictly lower limit than read endpoints, regardless of the client's overall budget (CTL-RL-02).
3. **Global cap on partner traffic**: the gateway will not forward more than a configured RPS to the internal API in aggregate. Sized so internal callers always have headroom even at peak partner traffic (CTL-RL-03).

In addition:

- **Request-shape limits** at the gateway: max body size, max URL length, max header size, max pagination `limit` (CTL-RL-04).
- **Timeouts** at gateway and internal API (CTL-RL-05).
- **Bulkhead** at the internal API: connection budget for the partner-edge SP is capped, so partner traffic cannot starve internal callers' connection pool (CTL-NET-03).
- **WAF / DDoS protection** in front of the gateway absorbs volumetric attacks before per-client logic engages (CTL-NET-01).

## Rationale

- **Why three tiers, not one:**
  - A per-client limit alone doesn't protect a single endpoint from being hammered (e.g. a costly write).
  - A per-endpoint limit alone lets one client consume an endpoint's full budget, starving any other client (relevant if we go multi-partner).
  - A global cap alone doesn't give us per-client fairness or per-endpoint protection.
  - Together, the three tiers compose: we get per-caller fairness, per-resource protection, and a hard cap on impact to internal users.

- **Why at the gateway, not the internal API:**
  - Centralising the limiter at the gateway keeps the internal API simple (it does not need to grow a partner-aware rate-limit feature).
  - The gateway can return clean 429s with `Retry-After`, including the limit dimension that was hit, which is part of the partner contract.
  - The bulkhead and timeouts at the internal API are still needed as a backstop in case the gateway misbehaves — defense in depth.

- **Why separate read vs. write quotas:** writes have a much higher impact-per-request than reads. Sizing both at the same rate either over-protects reads or under-protects writes. Splitting them lets us be appropriately conservative on writes without throttling normal partner read traffic.

- **Why a global cap:** the foundational invariant is that a partner traffic surge must never break SLO for internal callers. A global cap is the cleanest way to make that invariant true regardless of how many clients we eventually have.

## Consequences

Positive:

- Predictable behavior under load, including under abuse / compromise (TM-EDGE-06).
- Clear, contractable numbers in the partner SLA.
- 429s give the partner a recoverable signal (with `Retry-After`), instead of timeouts or silent failures.
- The internal API team gets to reason about partner traffic as a bounded extra workload, not an open question.

Negative:

- More tuning surface area. Mitigated by phase-1 observation period (rollout-plan.md).
- Rate-limit state usually lives in a shared store (e.g. Redis); that store becomes a dependency of the partner edge. Mitigated by CTL-RL-01's failure-mode policy: per-instance fallback at strict limit, or fail-closed for partner traffic if even that is unsafe.

Rejected alternatives:

- **Single per-client limit, nothing else.** Rejected — does not protect specific expensive endpoints and gives no global guarantee for internal callers.
- **Rely on WAF rate limiting only.** Rejected — WAF rate limits are usually IP-based, which is the wrong dimension when one partner runs many backend instances behind a NAT or a small set of egress IPs.
- **Rate-limit at the internal API.** Rejected as the *primary* mechanism — it grows partner-awareness into the internal service. Reasonable as a backstop only.
