# Quality Scenarios

> **Producer:** `isaqb-architecture-governance` skill
> (template: `quality-scenarios-template.md`).
>
> **Scope:** *General* (non-security) quality attributes only:
> performance, availability, reliability of the audit pipeline,
> per-partner fairness. Security-related quality attributes
> (confidentiality, integrity, authenticity, non-repudiation,
> accountability) live in `docs/security/security-quality-scenarios.md`
> with IDs `S-NN`. The split rule is in `COMPOSITION.md`.

## Scenario Catalogue

| ID | Quality attribute | Stimulus | Environment | Response | Measure |
|----|-------------------|----------|-------------|----------|---------|
| QS-001 | Performance — edge latency | A partner makes a mutating call to the Partner API | Production, normal load (≤ 80% capacity) | Partner API authenticates, rate-limits, calls internal admin, returns response | p99 added by the partner edge < 80 ms (excludes internal admin processing) |
| QS-002 | Performance — per-partner fairness | One partner exceeds their rate-limit budget by 10× | Production, all partners active | Excess requests are rejected at the edge with 429; other partners' p99 unaffected | Other partners' p99 latency stays within ±10% of QS-001 baseline; 100% of excess rejected with 429 |
| QS-003 | Reliability — audit completeness | Kafka cluster becomes unreachable for up to the spool bound (≥ 30 minutes at peak) | Production, full traffic | Audit envelopes are durably spooled on-pod; once spool pressure crosses threshold, write requests are refused before audit loss can occur | Zero audit-event loss observed in fault-injection drill; spool drains to Kafka within 5 min after Kafka recovery |
| QS-004 | Availability — partner edge | Any single AZ failure (compute, Redis primary, Kafka broker) | Production | Partner API continues to serve from remaining AZs; Redis fails over; Kafka producer continues | Monthly availability ≥ 99.95% (≤ ~22 min/month); single-AZ failure causes < 30 s of elevated errors |
| QS-005 | Maintainability — adding a new curated endpoint | A platform engineer adds a new admin operation to the curated surface | Engineering, normal sprint | New endpoint added with route registration, allowlist update, and threat-model re-run | Implementation effort ≤ 2 engineer-days; threat model and S-ADR review checklist completed before merge |

## Prioritisation

| Scenario | Priority | Rationale |
|----------|----------|-----------|
| QS-001 | High | Public commitment; competitive parity with similar partner APIs |
| QS-002 | High | One noisy partner must not affect others; contractual fairness |
| QS-003 | High | Audit completeness is a compliance + non-repudiation requirement (see `S-03`) |
| QS-004 | High | 99.95% is a customer commitment |
| QS-005 | Medium | Influences future cost of change; not a v1 acceptance criterion |

## Validation Approach

| Scenario | Verification method | Evidence path |
|----------|---------------------|---------------|
| QS-001 | k6 / Gatling load test in staging at expected production volume; p99 measured at edge | `staging/load-tests/partner-api-p99.md` |
| QS-002 | Multi-tenant load test: one tenant blasts at 10× budget; others at baseline | `staging/load-tests/partner-rate-limit-fairness.md` |
| QS-003 | Fault-injection drill: stop Kafka brokers, monitor spool growth and write-refusal threshold; assert zero loss after recovery | `runbooks/audit-pipeline-degradation-drill.md` |
| QS-004 | Chaos drill (single-AZ kill); monitoring dashboards; monthly availability report | `slo/partner-api.md` |
| QS-005 | Track time-to-add for the first three new endpoints post-launch | `metrics/lead-time-new-endpoint.md` |

## Trade-Offs

- `QS-001` (low latency) vs **immediate token revocation**: cached
  introspection (60 s) means a revoked token may remain valid for up
  to 60 s. Trade-off documented in `ADR-0001`. (This trade-off has
  *both* a latency aspect and a security aspect; the latency rationale
  is here, the security rationale is in `S-ADR-001`.)
- `QS-003` (no audit loss) vs **partner write availability**: when
  the spool nears its bound, we refuse mutating requests rather than
  drop audit. This is a deliberate availability-down-trade for
  audit-completeness-up. Documented in `ADR-0003`.
- `QS-002` (rate-limit fairness) vs **simplicity**: a single Redis
  cluster is shared across pods; fail-closed behaviour is
  intentional (`ADR-0002`).
