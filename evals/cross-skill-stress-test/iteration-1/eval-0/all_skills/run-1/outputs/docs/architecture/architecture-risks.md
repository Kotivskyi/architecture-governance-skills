# Architecture Risks and Technical Debt

> **Producer:** `isaqb-architecture-governance` skill
> (template: `architecture-risks-template.md`).
>
> Security-specific risks are captured here too, with their security
> framing cross-referenced to the threat model and S-ADRs. We do
> **not** maintain a separate `docs/security/security-risks.md` —
> that would split risk ownership unhelpfully. The threat model
> already enumerates threats; this register tracks the
> *architecture-level* risks (open issues with owners and review
> triggers) regardless of whether they are general or security-tinted.

## Risks

| ID | Risk | Impact | Probability | Mitigation | Owner | Review trigger |
|----|------|--------|-------------|------------|-------|----------------|
| AR-001 | Single-region deployment in v1 | A region outage takes the partner edge fully down | Low (per region) | Accepted in v1; revisit when SLA tightens or partner count grows | SRE | After 6 months in production OR first regional outage |
| AR-002 | Future v2 endpoints likely to introduce PII | Threat model and S-ADR coverage become inadequate; data classification changes | High (within 12 months) | Re-run threat model and `S-ADR-001` when any PII-bearing endpoint is proposed; gate merge on this | Partner API tech lead | Any new endpoint PR; v1.1 planning |
| AR-003 | No dedicated edge gateway product (Kong/Envoy) in v1 | Future cross-cutting features (canary, header rewrite, more sophisticated rate limit) live in the app | Medium | Track partner-count and feature-pressure metrics; reconsider at 10+ partners | Partner API tech lead | Quarterly |
| AR-004 | On-disk audit spool PVC loss with unflushed records | Audit loss bounded to one pod | Low | PVC `Retain` policy; sidecar acks spool truncation only after Kafka producer ack; pod-startup spool replay | SRE + Partner API team | Annual disaster-recovery drill |
| AR-005 | OAuth2 introspection cache TTL (60 s) extends revocation window | Compromised token usable for ≤ 60 s | Low–Medium | Documented in `ADR-0001` / `S-ADR-001`; tighten window if PII enters surface (`AR-002`) | Security + Partner API team | Trigger `AR-002` review |
| AR-006 | Workload-identity / mTLS cert rotation outage | Partner API → Internal Admin API outage | Low | Cert TTL > rotation cadence × 2; pre-rotation drill in staging; alerting on cert-age and handshake failures | SRE | Quarterly drill |
| AR-007 | Idempotency-key cache loss in Redis under partition | Replayed partner write may double-execute | Low | Idempotency window is 24 h; partners advised to use deterministic keys; internal admin ops should be idempotent where possible | Partner API team | After first multi-tenant outage drill |

## Technical Debt

| ID | Debt item | Reason accepted | Impact | Repayment plan | Owner |
|----|-----------|-----------------|--------|----------------|-------|
| TD-001 | Opaque tokens + introspection rather than signed JWTs | IdP doesn't issue JWTs today; out of scope for v1 | Adds a hot-path Redis dependency; introspection cache TTL trade-off | Track IdP migration to JWT issuance; supersedes `ADR-0001` | Identity team + Partner API |
| TD-002 | No partner self-service onboarding | Out of scope for v1 | Partner onboarding is manual | Plan for v1.2; no architectural blocker | Partner Success |
| TD-003 | Audit consumer write to a single Postgres instance | Simplest viable v1 sink | Read scaling limits; will need partitioning at higher partner counts | Re-evaluate at > 100 partners or > 1M actions/day; consider event-sourced sink | Partner API team |

## Accepted Trade-Offs

| Trade-off | Benefit | Cost | Review date / trigger |
|-----------|---------|------|-----------------------|
| Fail-closed on Redis outage (`ADR-0002`) | Internal admin API protected; fairness preserved | Redis outage = partner edge 503 spike | Reviewed quarterly; trigger on first sustained Redis outage |
| Refuse writes before audit loss (`ADR-0003`) | Zero audit loss | Partner write availability reduced during prolonged Kafka outage | After first Kafka degradation drill |
| 60 s introspection cache (`ADR-0001` / `S-ADR-001`) | p99 budget met | Up to 60 s revocation lag | Trigger `AR-002` |
| Single-region (`AR-001`) | Lower v1 cost & complexity | No region-failure tolerance | After 6 months |

## Review Log

| Date | Reviewer | Outcome |
|------|----------|---------|
| 2026-05-06 | Architecture | Initial register populated alongside v1 design |
