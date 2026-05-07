# Zero Trust Applicability (NIST SP 800-207)

## Context

- System or feature: Internal Admin API — partner exposure release (v1).
- Reviewer: Platform Security Architecture
- Date: 2026-05-06
- Related S-ADRs and threat-model entries: S-ADR-001..005; threat model T-1..T-17.

## Applicability Triggers

- Distributed services involved: Yes — gateway, AS, Admin API, audit pipeline, vault, SIEM. Multiple services across at least two trust zones (DMZ and VPC).
- Remote access involved: Yes — partner is a remote, cross-organisational client over the public internet.
- Cross-organisational identity involved: Yes — partner is a separate organisation authenticating with its own credentials.
- Cloud-near or third-party-managed components involved: Yes — KMS, secrets vault, possibly the WAF and the audit WORM sink are cloud-managed services.
- Sensitive data crossing trust boundaries: Yes — confidential data crosses TB-1 and TB-2 in both directions.

## NIST SP 800-207 Tenets Assessment

For each tenet, record current state and gap.

| Tenet | Current state | Gap | Planned action |
|-------|---------------|-----|----------------|
| All data sources and computing services are resources | Admin API endpoints, audit sink, vault, AS are explicitly modelled as resources in the policy. The partner-allowed subset of routes is itemised. | Not all internal services are inventoried at this fidelity yet. | For partner exposure: complete (route allowlist is explicit). For broader platform: feed into the platform Zero Trust roadmap (deferred). |
| All communication is secured regardless of network location | Public path: TLS 1.2+. Gateway↔Admin API: mTLS. Workload↔vault and ↔AS: TLS + workload identity. Audit pipeline: authenticated TLS. | Today, several internal-only Admin API call paths still rely on implicit VPC trust without mTLS. | For partner go-live: gateway↔Admin API mTLS is mandatory. Broader internal mTLS is on the roadmap (deferred, T-17). |
| Access to individual resources is granted on a per-session basis | OAuth2 access tokens are short-lived (≤15 min) and audience-bound; each request is independently authorised; no long-lived session in the partner path. | None for partner path. Internal operators still rely on longer SSO sessions; out of scope of this change. | Keep ≤15 min token lifetime; document partner-side caching guidance. |
| Access is determined by dynamic policy (identity, asset, attributes) | Policy considers `client_id`, scopes, tenant claim, route, action, source IP allowlist. | Device-posture and behavioural attributes are not yet inputs to the policy decision. | v1 ships without device-posture inputs. Add anomaly-based deny inputs (volume spike, new IP) as a v1.1 addition; full posture-aware policy on the roadmap. |
| Asset integrity and security posture are monitored | Workload runtime hardening is in place; container images are signed and verified at admission; CVEs are tracked via Dependency-Track and Renovate; audit pipeline integrity is hash-chained. | Posture telemetry from the gateway and Admin API to the SIEM exists for security events but a unified posture index is not yet computed. | Defined SIEM detections for partner path go-live (audit chain breaks, allowlist breach, token-rejection spikes, TLS regressions). Posture-index work deferred to platform roadmap. |
| Authentication and authorisation are dynamic and strictly enforced | At-call authentication (token validation) and authorisation (PDP) are enforced on every request; no caching of authorisation decisions across requests; tokens cannot be elevated by client-requested scopes. | None for partner path. | Maintain via S-ADR-002 and S-ADR-003 controls. |
| As much information as possible is collected for posture improvement | Tamper-evident audit log, gateway access logs, AS logs, vault access logs, WAF logs, deny events, and CI build provenance feed the SIEM. | Some application-level signals from the Admin API are not yet structured for security analytics. | Add structured security event emission from the Admin API along the partner path (covered in S-ADR-004 follow-up). |

## Decision

- Applicable: **Partial** — Zero Trust is applicable and adopted for the partner exposure path; broader platform-wide Zero Trust adoption is on a separate roadmap and explicitly deferred for the rest of the internal admin surface.
- Rationale: The partner exposure path crosses organisational and network boundaries with confidential data and cross-organisational identity — exactly the conditions Zero Trust is designed for. Applying ZT principles narrowly to this path is both feasible and disproportionately valuable at this scope. Extending ZT across all internal services is valuable but is a multi-quarter programme (lateral movement, internal mTLS, posture index, device trust) that is not gating partner go-live.
- Scope of applicability (subsystems, flows, environments): TB-1 and TB-2 (partner→gateway, gateway→Admin API), partner-reachable Admin API endpoints, OAuth AS, audit pipeline, secrets vault interactions used by these workloads. Production and pre-production environments.
- Out-of-scope justification (no silent omission): The internal-only Admin API surface (operators inside the VPC), other internal services not on the partner path, and end-user-facing systems are explicitly out of scope for this S-ADR set. They are tracked under the platform Zero Trust roadmap (owner: Platform Security; review cadence: quarterly). Deferring them is a deliberate scope choice, not an oversight.

## Implementation Notes

- Identity provider and trust source: OAuth2 Authorization Server for partner identities; corporate IdP for internal identities (federated SSO + MFA); cloud workload identity for service principals.
- Policy decision point and enforcement point: PDP shared library; first PEP at the gateway, second PEP at the Admin API. Policy artefact versioned in Git, deployed via CI/CD with four-eyes approval.
- Telemetry sources for posture decisions: Gateway access + decision logs; AS auth events; audit pipeline chain status; WAF events; vault access logs; CI build provenance and SBOM/VEX status.

## Follow-Up

- Open gaps: full internal mTLS, broader posture-index, device-trust inputs to PDP. All deferred and tracked on the platform Zero Trust roadmap.
- Required architectural changes: those listed in `threat-model.md` Follow-Up — already covered by S-ADRs 001..005.
- Re-evaluation trigger (date, scope change, incident): (a) onboarding a partner with materially different requirements (e.g. restricted-data endpoints, or a partner-managed device fleet acting on the API); (b) any incident involving lateral movement from the gateway or the Admin API; (c) annual review or upon NIST SP 800-207 update.
