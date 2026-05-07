# Architecture Decision Record

> **Producer:** `isaqb-architecture-governance` skill
> (template: `architecture-decision-template.md`).
>
> **Why this is an ADR (not an S-ADR):** the *primary* driver is
> general reliability of the audit pipeline and graceful degradation
> when Kafka is unreachable (`QS-003`, `QS-004`). The audit-integrity
> security framing — including non-repudiation, tamper detection at
> the consumer, and STRIDE-Repudiation mitigation — lives in
> `S-ADR-003`, which references this ADR.

## Status

- Proposed / Accepted / Superseded / Deprecated: **Accepted**
- Date: 2026-05-06
- Decision owner: Partner API tech lead

## Context

- **Problem:** Audit must be complete (no silent loss), but the
  audit pipeline (Kafka + consumer) must not block partner traffic
  on the hot path. These two goals conflict during a Kafka outage:
  if we drop audit on Kafka unavailability we lose evidence; if we
  block on Kafka producer success we couple partner-edge availability
  to Kafka availability.
- **Forces and constraints:**
  - p99 < 80 ms (`QS-001`) — synchronous Kafka publish is too slow
    on cold paths and unbounded under broker stress.
  - Zero audit-event loss (`QS-003`).
  - Partner edge availability 99.95% (`QS-004`).

## Decision

- **Chosen option:** Each Partner API pod writes audit envelopes to
  a **bounded, on-disk spool** (PVC, e.g. 1 GB). A sidecar drains the
  spool to the `partner.actions` Kafka topic asynchronously. **No
  oldest-wins eviction.** When spool occupancy crosses a high-water
  mark (e.g. 80%), the pod **stops accepting state-changing
  requests** (returns 503 on POST/PUT/DELETE; reads continue) until
  the sidecar drains.

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Synchronous Kafka publish on hot path | Simple; no spool | Couples partner availability to Kafka; blows latency budget under broker latency spikes | Violates `QS-001`, `QS-004` |
| In-memory queue per pod, drop on overflow | Lowest latency overhead | Audit loss on pod restart or Kafka outage | Violates `QS-003` |
| On-disk spool, drop oldest on overflow | Bounded disk use, simple | Silent audit loss | Violates `QS-003` |
| On-disk spool, refuse writes near bound (chosen) | Bounded disk use; zero audit loss; explicit failure semantics | Reduces partner write availability during prolonged Kafka outage | Accepted as a deliberate `QS-003` over `QS-004` trade-off |

## Consequences

- **Positive:**
  - Hot path decoupled from Kafka availability.
  - Zero audit loss in normal operation and bounded outages.
  - Failure mode is explicit and observable (spool size + 503 rate).
- **Negative:**
  - During a prolonged Kafka outage, partner *write* traffic is
    refused before audit loss. Reads stay available. This is the
    accepted `QS-003 > QS-004` trade-off.
  - Adds a stateful element (PVC) to the otherwise stateless Partner
    API pods. PVC reclaim policy must be `Retain` to avoid data loss
    on pod termination (see `AR-004`).
- **Follow-up work:**
  - Define spool retention semantics (envelopes durably acknowledged
    only after Kafka producer ack; sidecar truncates only after ack).
  - Document the drill that exercises this path
    (`runbooks/audit-pipeline-degradation-drill.md`).

## Links

- Related specs: `docs/architecture/design/01-system-design.md` §DD-3
- Related quality scenarios: `QS-003`, `QS-004`
- Related risks: `AR-004` (PVC loss with unflushed records)
- Related security ADR: `S-ADR-003` (audit integrity & non-repudiation
  framing)
