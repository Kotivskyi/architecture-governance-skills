# Zero Trust Applicability (NIST SP 800-207)

## Context

- System or feature: Internal Admin API — partner exposure (curated subset over public internet, OAuth2 client credentials).
- Reviewer: Platform Security.
- Date: 2026-05-06.
- Related S-ADRs and threat-model entries: S-ADR-001, S-ADR-002, S-ADR-003; threat model `threat-model.md` (TB-1…TB-4, T-1…T-12).

## Applicability Triggers

- Distributed services involved: **Yes.** Admin API + new edge gateway + authorisation server + audit log sink form a multi-component, multi-trust-zone system.
- Remote access involved: **Yes.** Partner machine client over the public internet.
- Cross-organisational identity involved: **Yes.** Partner is a separate organisation; identity material (partner public key) crosses organisational boundary.
- Cloud-near or third-party-managed components involved: **Yes (likely).** Edge gateway and authorisation server are platform-managed services (SaaS or self-hosted managed offerings).
- Sensitive data crossing trust boundaries: **Yes.** Confidential admin operation data; restricted credentials.

All five triggers fire. A Zero Trust review is therefore mandatory for this change.

## NIST SP 800-207 Tenets Assessment

| Tenet | Current state | Gap | Planned action |
|-------|---------------|-----|----------------|
| All data sources and computing services are resources | Admin API is treated as one resource; tenant data and configuration objects accessed through it are not individually policy-controlled today. | Authorisation today is "shared admin role can do everything"; no per-resource policy. | Partner scope is per-route and (where relevant) per-tenant; route → scope mapping is the policy granularity for the partner-reachable subset (S-ADR-002). Internal-caller granularity remains a follow-up (Q3 2026). |
| All communication is secured regardless of network location | Internal traffic to the admin API is currently considered trusted because it is "inside the VPC". | VPC-implicit-trust assumption is exactly what this work invalidates. | mTLS between gateway and admin API; signed internal request envelope; admin API rejects traffic that does not come from the gateway's workload identity (S-ADR-001). |
| Access to individual resources is granted on a per-session basis | No real session today; shared admin role is effectively a long-lived grant. | Long-lived implicit trust. | OAuth2 token TTL ≤ 10 min; introspection on every request; revocation propagates within ≤ 60 s cache TTL (S-ADR-002). |
| Access is determined by dynamic policy (identity, asset, attributes) | Static role check (`is_admin`). | No use of caller attributes (client id, source IP, time, anomaly score) in access decisions. | Initial policy is identity + scope + audience + (optional) source IP allowlist. Anomaly signals (geo/ASN drift, scope-denied bursts) feed alerting first; later iterations may feed step-up or block decisions. |
| Asset integrity and security posture are monitored | Application logs only; no integrity verification on logs themselves; no posture telemetry on the gateway (it does not exist yet). | Cannot detect log tampering; limited telemetry on the partner path. | Tamper-evident audit log with daily integrity verification; gateway emits structured posture telemetry (auth failures, scope denials, rate-limit decisions) (S-ADR-003). Workload runtime hardening per arc42 §8.10. |
| Authentication and authorisation are dynamic and strictly enforced | Static authorisation decision against a single role; authentication once at the VPC boundary. | Strict-enforcement gap: no per-request authentication or authorisation re-evaluation for internal callers; partner work introduces it for the partner path. | Per-request authentication (token introspection) and per-request authorisation (PEP at gateway, authoritative PEP at API), deny-by-default, for the partner-reachable surface. Internal-caller surface remains a follow-up. |
| As much information as possible is collected for posture improvement | Limited to application logs; no central, structured, integrity-protected stream. | Insufficient evidence for retrospective posture analysis. | Structured audit events at gateway and API; downstream SIEM consumes the canonical sink for analytics; quarterly review of telemetry coverage (S-ADR-003). |

## Decision

- Applicable: **Partial.** Applicable for the partner-reachable surface; the decision to apply Zero Trust is deliberate and ratified for that surface. Internal-caller surface remains pre-Zero-Trust pending the scoped-roles migration.
- Rationale: All five applicability triggers fire. The partner-reachable surface needs the strict per-request, identity-driven, dynamically-policed model. The internal-caller surface, while ultimately a target for the same model, would not be improved (and could be destabilised) by retrofitting Zero Trust mid-flight without the scoped-roles work; that migration is owned by a separate work item with a Q3 2026 target.
- Scope of applicability (subsystems, flows, environments):
  - Edge gateway, authorisation server, partner-reachable subset of admin API endpoints, audit log sink, in all environments where the partner integration runs (production and staging).
- Out-of-scope justification (no silent omission):
  - Internal-caller flows to the admin API: out of scope for this release. Reason: those flows do not cross the new partner-related trust boundaries; bringing them under Zero Trust requires the scoped-roles migration, which is tracked separately. Re-evaluation trigger: completion of internal-caller migration, or any incident on the internal-caller path.
  - Build/CI infrastructure: out of scope for this S-ADR set. Reason: covered by the platform's existing supply-chain controls (arc42 §8.9, §8.10). Not silent — explicitly deferred.

## Implementation Notes

- Identity provider and trust source:
  - Authorisation server (managed) issues tokens for the partner client; signs with `RS256`/`ES256`; JWKS endpoint pinned at the gateway. Workload identity provider issues mTLS certs for the gateway and admin API.
- Policy decision point and enforcement point:
  - **PDP:** policy module inside the admin API (route → required-scope mapping, tenant-scoped query rules); gateway holds a derived projection (route allowlist + scope precondition) for fast-path enforcement.
  - **PEPs:** edge gateway (TB-1) and admin API (TB-3). Both deny by default.
- Telemetry sources for posture decisions:
  - Gateway access events; API authorisation decisions; authentication outcomes from the authorisation server; rate-limit decisions; runtime metrics on the gateway and API workloads. All flow into the audit log sink and onward to the SIEM.

## Follow-Up

- Open gaps:
  - Internal-caller flows still pre-Zero-Trust until scoped-roles migration completes.
  - Dynamic-policy maturity (Tenet 4) is initially basic: identity + scope + audience. Attribute-based decisions (anomaly score, time-of-day, source-asset posture) are a later iteration.
  - Admin API service-account scope-down (T-12) is partial at go-live; full network-policy lockdown by Q3 2026.
- Required architectural changes:
  - Already captured in S-ADR-001, S-ADR-002, S-ADR-003.
  - Internal-caller scoped-role migration is an additional architectural change tracked separately.
- Re-evaluation trigger (date, scope change, incident):
  - End of Q3 2026 (alongside admin API service-account scope-down completion).
  - Any new partner.
  - Any change to the curated route subset.
  - Any incident on the partner-exposed path.
  - Any change to the OAuth2 issuer or workload-identity provider.
