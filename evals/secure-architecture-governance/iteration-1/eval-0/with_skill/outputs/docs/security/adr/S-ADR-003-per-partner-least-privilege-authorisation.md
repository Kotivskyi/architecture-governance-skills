# Security Architecture Decision Record (S-ADR)

## ID and Title

- ID: S-ADR-003
- Title: Replace the shared admin role with per-caller, scoped, deny-by-default authorisation enforced by a centralised PDP/PEP
- Status: proposed
- Date: 2026-05-06
- Author(s): IAM Lead, API Platform Lead

## Context

Today the Admin API uses a single shared admin role for all internal callers. This is acceptable inside the VPC where every caller is a trusted internal operator. It is not acceptable once partners reach the same API: any partner with a valid token would have full admin authority across all tenants and routes. The threat model identifies this as critical (T-4, T-9, T-15, T-16): a single misuse, mis-scoped token, or compromised partner becomes a tenant-wide admin compromise.

The decision must address (a) per-partner identity, (b) per-route authorisation, (c) per-tenant data scoping, (d) extending the same model to internal callers so we end up with consistent, attributable authorisation across all callers.

## Decision

We will introduce a centralised authorisation model with the following properties:

1. Each partner is a distinct **principal** (`client_id`) mapped to a per-partner **role** containing only the routes and actions their contract requires. There is no "partner admin" role; partner roles are minimal and explicit.
2. Authorisation is **deny-by-default**: a request is allowed only if (route, action, scope claim, tenant claim) matches an entry in the partner's role.
3. A **Policy Decision Point (PDP)** library (shared between the gateway and the Admin API) computes the authorisation decision. The gateway acts as the first **Policy Enforcement Point (PEP)** (rejects unknown routes/scopes early) and the Admin API as the second PEP (re-checks because TB-2 is a trust boundary in its own right).
4. **Tenant identity** used by the Admin API is taken from the token's `tenant_id` claim, never from request bodies or path parameters that the client controls. Cross-tenant access attempts return 403 and emit a high-severity audit event.
5. The **shared admin role is retired** for partner traffic and migrated for internal callers. Internal automation gets named workload identities; internal humans get individual identities federated from the corporate IdP. Migration of internal callers may proceed in phases, but all *partner-reachable* routes must be on the new model **before partner go-live**.
6. Authorisation policy is configuration, not code: stored in a versioned, reviewed policy file (e.g. OPA/Rego or an internal DSL), deployed via the standard CI/CD pipeline with code review and a four-eyes rule for production changes.

## Security and Architecture Implications

- Trust boundaries: TB-1, TB-2 each get an explicit authorisation enforcement layer.
- Defense in depth: gateway PEP + Admin API PEP + tenant-scoping check on data access. Three independent layers.
- Least privilege: each partner has only the routes/actions/scopes its contract requires; no "borrowing" privilege from another partner or from internal admin.
- Fail-safe defaults: any policy lookup miss → deny; any malformed claim → deny; policy load failure → fail closed (cached policy from last successful load is used; if no cached policy, fail closed and alert).
- Attack surface reduction: removes the shared-admin attack class entirely from the partner code path; reduces blast radius of any single partner compromise to that partner's tenants and routes.
- Separation of concerns: authorisation logic lives in the PDP, not scattered through controllers; controllers ask "is this request allowed?" and never decide on their own.
- Secure configuration / secret handling: partner→role mapping is configuration that may include sensitive scope detail; stored in versioned config but not Git-tracked secret material; PDP keys (if any signing) in the secrets store.
- Supply-chain implications: introduces a policy engine (e.g. OPA) — must be SBOM-tracked, signed, and updated on CVE.

## Alternatives Considered

- **Continue with the shared admin role and rely on the gateway to filter routes.** Trade-off: smallest change. Rejected: gateway-only authorisation is a single layer; any bypass (mis-routed traffic, internal call from a compromised host) reaches an over-privileged API. Violates defense in depth.
- **Per-partner role but enforced inline in each Admin API controller.** Trade-off: no new component. Rejected: scatters authorisation, reproduces the historical "ad hoc cross-cutting" anti-pattern, makes future audit and policy review impractical, and is exactly the failure mode the principle of separation of concerns exists to prevent.
- **ABAC/ReBAC from day one (e.g. fine-grained per-resource policies via Cedar/SpiceDB).** Trade-off: maximum expressiveness. Rejected for v1: implementation cost is significant and current contractual obligations are well expressed as (route × scope × tenant). Kept on the roadmap; the PDP abstraction makes a later switch local.

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PW.4, PW.7 | `docs/security/arc42-section-8.md` §8.2 |
| `CWE Top 25` | Y | CWE-285, CWE-862, CWE-863, CWE-639 (BOLA / IDOR) | `docs/security/threat-model.md` (T-4, T-9, T-15, T-16) |
| `OWASP ASVS` (Level 1/2/3) | Y — Level 2 | V4.1 (general access control), V4.2 (operation-level), V4.3 (other), V13.4 (REST authz) | `docs/security/arc42-section-8.md` §8.2 |
| `SBOM` / `VEX` / `SLSA` | Y | SBOM for the policy engine; pin and sign | Artefact registry |
| `OWASP SAMM` | Y | Design → Security Architecture (Stream B); Verification → Architecture Assessment | `docs/security/samm-assessment.md` |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 3, 4, 6 (per-session, dynamic policy, strict authz) | `docs/security/zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y | Annex I §1(b), §1(d) | This S-ADR |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | A.5.15, A.5.18 (access rights), A.8.3 (information access restriction) | This S-ADR |
| Other (name) — OWASP API Security Top 10 (2023) | Y | API1 (BOLA), API3 (BOPLA), API5 (BFLA) | `docs/security/threat-model.md` |

## Consequences

- Positive: Tenant- and scope-bounded authorisation across all partner traffic; consistent attribution across internal and partner callers (downstream benefit for the audit trail in S-ADR-004); foundation for safely onboarding additional partners.
- Negative / accepted trade-offs: PDP/PEP introduces some request latency (~1–3 ms with a co-located policy engine); operational burden of policy reviews; migration of internal callers off the shared admin role is non-trivial and must be sequenced.
- Required follow-up work: stand up the policy engine; author per-partner roles; author internal-workload roles; CI tests asserting cross-tenant access returns 403 (BOLA tests); add policy-change four-eyes approval; schedule the shared-admin-role retirement plan for internal callers.
- Re-evaluation trigger (date, scope change, incident): (a) onboarding a partner whose contract requires resource-level or attribute-level decisions (move to ABAC/ReBAC); (b) any privilege-escalation or BOLA incident; (c) annual review.

## Cross-References

- Related ADRs / S-ADRs: S-ADR-001, S-ADR-002, S-ADR-004.
- Threat model entries: T-4, T-7, T-8, T-9, T-15, T-16, T-17.
- arc42 Section 8 sections affected: 8.2, 8.5, 8.7.
