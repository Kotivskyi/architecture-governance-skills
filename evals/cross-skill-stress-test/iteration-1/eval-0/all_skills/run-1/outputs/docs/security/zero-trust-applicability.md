# Zero Trust Applicability (NIST SP 800-207)

> **Producer:** `secure-architecture-governance` skill
> (template: `zero-trust-applicability-template.md`).

## Context

- System or feature: Partner API v1
- Reviewer: Security + Partner API team
- Date: 2026-05-06
- Related S-ADRs and threat-model entries: `S-ADR-001`, `S-ADR-002`,
  `S-ADR-003`; threat model `T-1`..`T-12`

## Applicability Triggers

- **Distributed services involved:** Yes (Partner API, Internal
  Admin API, IdP, Kafka, Redis, Audit Store, Audit consumer).
- **Remote access involved:** Yes (partner clients on the public
  internet).
- **Cross-organisational identity involved:** Yes (partner-issued
  client credentials).
- **Cloud-near or third-party-managed components involved:** Yes
  (managed Redis, Kafka, Postgres, IdP).
- **Sensitive data crossing trust boundaries:** Yes — Confidential
  data on the internal admin hop and within audit envelopes
  (Restricted: none in v1).

→ Zero Trust assessment is **applicable**.

## NIST SP 800-207 Tenets Assessment

| Tenet | Current state | Gap | Planned action |
|-------|---------------|-----|----------------|
| All data sources and computing services are resources | All components modelled in the Building-Block View; trust boundaries explicitly named (TB-1..TB-6) | Audit Store backups are listed as a deployment node but not yet enrolled in posture monitoring | Add backup-store posture telemetry to monitoring (`AR-006`-adjacent follow-up) |
| All communication is secured regardless of network location | TLS 1.3 on every hop; mTLS on the highest-trust internal hop (`S-ADR-002`); TLS+SASL on Kafka | None for v1 traffic surface. Service mesh adoption with SPIFFE would generalise mTLS | Plan service-mesh adoption (post-v1) |
| Access to individual resources is granted on a per-session basis | Bearer tokens are short-lived (≤ 15 min); per-request rate-limit + introspection check | Cached introspection has up to 60 s window (`S-ADR-001`) | Tighten when PII enters scope (`AR-002`); revisit on JWT migration (`TD-001`) |
| Access is determined by dynamic policy (identity, asset, attributes) | Policy is per-`client_id` (rate-limit budget) + IdP scope claims + curated allowlist | Asset attributes (e.g. partner risk score) not used | Treat as future (post-v1); document in `AR-003` follow-up |
| Asset integrity and security posture are monitored | Cluster posture monitored (image signing, runtime hardening); Redis / Kafka posture managed by provider | Fine-grained posture per partner pod (e.g. continuous attestation) not in place | Evaluate workload-attestation on next platform refresh |
| Authentication and authorisation are dynamic and strictly enforced | Yes for partner edge (introspection) and internal hop (mTLS); rate-limit and idempotency dynamic | Internal admin RBAC is static role for the Partner API principal | Acceptable for v1; revisit at scale |
| As much information as possible is collected for posture improvement | Auth events, mTLS handshakes, rate-limit rejections, audit envelopes, consumer-lag, spool size, response sanitiser hits | Need an aggregated security-posture dashboard | SRE follow-up; tracked alongside `AR-006` |

## Decision

- **Applicable:** **Partial** (yes for tenets 1, 2, 3, 6; partial
  for tenets 4, 5, 7).
- **Rationale:** v1 implements the high-leverage Zero Trust
  controls (transport-layer mTLS, short-lived per-session tokens,
  dynamic authn, explicit trust boundaries) without the
  full-platform attestation and dynamic-policy infrastructure that
  full Zero Trust requires. The gaps are documented and bounded.
- **Scope of applicability:**
  - **In scope:** Partner edge (TB-1), internal admin hop (TB-3),
    Kafka (TB-4), Audit Store (TB-5).
  - **In scope (partial):** Per-asset posture monitoring, dynamic
    policy with attributes.
- **Out-of-scope justification:** Full per-asset continuous
  attestation requires a platform investment beyond v1 (workload
  attestation, posture-aware policy engine). v1 mitigates the same
  threats (T-2, T-7, T-11) at the transport layer (`S-ADR-002`)
  rather than at the policy-engine layer. Acceptable for v1
  threat profile (no PII, machine-to-machine only).

## Implementation Notes

- **Identity provider and trust source:** External IdP for partner
  identity; workload-identity store for service identities.
- **Policy decision point and enforcement point:**
  - PDP: IdP (token introspection), rate-limit config service,
    workload-identity policy.
  - PEP: Partner API `AuthFilter`, `RateLimitFilter`, Internal
    Admin API server.
- **Telemetry sources for posture decisions:**
  - mTLS handshake failure rate (security signal).
  - Token introspection failure / cache miss rate.
  - Rate-limit 429 rate per partner.
  - Spool size / consumer lag (audit posture).
  - Image-signing verification failures at admission.

## Follow-Up

- **Open gaps:** Tenets 4 (dynamic attribute-based policy), 5
  (per-asset continuous attestation), 7 (aggregated posture).
- **Required architectural changes:** None for v1. Service-mesh
  adoption with SPIFFE/SPIRE will close most gaps.
- **Re-evaluation trigger:**
  - PII introduction (`AR-002`)
  - Service-mesh adoption
  - Any incident touching `T-2`, `T-7`, `T-11`
  - Default cadence: 12 months
