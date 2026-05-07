# Architecture Decision Record

> **Producer:** `isaqb-architecture-governance` skill
> (template: `architecture-decision-template.md`).
>
> **Why this is an ADR (not an S-ADR):** the storage and failure-mode
> choice is driven by performance/availability/fairness (`QS-002`,
> `QS-004`). It has security consequences (DoS protection of the
> internal admin API) noted in §Security side-effects, but rate
> limiting is fundamentally a capacity-management decision, not a
> trust-boundary one — so it stays in the general ADR series.

## Status

- Proposed / Accepted / Superseded / Deprecated: **Accepted**
- Date: 2026-05-06
- Decision owner: Partner API tech lead

## Context

- **Problem:** Per-partner rate limits must be enforced at the edge,
  before any internal admin call, to (a) keep one partner from
  starving others (`QS-002`) and (b) cap blast radius on the
  internal admin API.
- **Forces and constraints:**
  - High cardinality (one bucket per `client_id`).
  - Decision must complete within ~1 ms in the hot path.
  - Multiple Partner API pods must share the same view of bucket
    state (otherwise enforcement is per-pod, not per-partner).
  - Redis is already required for the introspection cache and
    idempotency keys — adding one more keyspace is cheap.

## Decision

- **Chosen option:** Use Redis as the rate-limit store with a token-
  bucket algorithm (`INCR <bucket-key>` + `EXPIRE` on first
  increment per window). On Redis unreachability, **fail closed**:
  return 503 to the partner rather than allow uncounted traffic to
  reach the internal admin API.

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| In-memory per-pod buckets | Zero external dependency in hot path | Per-pod bucket = enforcement scales with pod count = unfair | Violates `QS-002` |
| Redis + fail-open | Higher availability when Redis is down | Internal admin API unprotected during Redis outage | Unacceptable blast-radius risk |
| Redis + fail-closed (chosen) | Predictable enforcement; protects internal admin API | Redis outage = partner edge outage | — |
| Edge gateway (Kong/Envoy) handles rate limit | Offload from app | Adds a new product to the stack in v1 | Tracked as future option (`AR-003`) |

## Consequences

- **Positive:**
  - Single source of truth for bucket state across all pods.
  - Internal admin API protected from misbehaving partners.
  - Fairness `QS-002` directly satisfied.
- **Negative:**
  - Redis becomes a hot-path dependency. Mitigated by managed
    multi-AZ Redis with sub-30 s failover and a circuit breaker
    that converts cluster-loss into the explicit 503 path rather
    than cascading timeouts.
  - Fail-closed turns a Redis outage into a partner-visible 503
    spike. This is the deliberate trade in `QS-004` vs blast-radius
    protection.
- **Follow-up work:**
  - Capacity plan: one bucket key per `client_id`; estimate keyspace
    growth quarterly.
  - Add per-partner adaptive limits (post-v1).

### Security side-effects

- **DoS resistance** for the internal admin API improves: rate-limit
  rejection happens *before* mTLS handshake, so an abusive partner
  cannot drive load on the internal admin API.
- See `S-ADR-002` (mTLS) and threat-model entry `T-5` (DoS) for the
  security view.

## Links

- Related specs: `docs/architecture/design/01-system-design.md` §DD-2
- Related quality scenarios: `QS-002`, `QS-004`
- Related risks: `AR-003` (edge-gateway product as future option)
- Threat model: `T-5` (DoS)
