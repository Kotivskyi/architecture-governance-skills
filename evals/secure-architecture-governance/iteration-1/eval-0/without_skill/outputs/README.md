# Partner Admin API Exposure — Security Architecture Package

## Purpose

This package is the security architecture documentation that must be reviewed and signed off **before** a subset of our internal admin API can be exposed to a partner company over the public internet. It captures the target architecture, threat model, mandatory controls, operational responsibilities, rollout plan, and the architecturally significant decisions that got us there.

Treat this as a gating artifact: nothing ships to the partner until the controls in section 03 are verifiable in production and the sign-offs in section 05 are recorded.

## Context (the starting point we are working from)

The current state of the admin API:

- No rate limiting at any layer.
- Application-level logging only — no audit trail of who called what, when, or with what parameters.
- A single shared `admin` role used by every internal caller; no per-caller scoping or least-privilege boundary.
- Deployed inside the corporate VPC; trust model assumes "if you can reach it, you're allowed to call it." Was never threat-modelled for external traffic.

The change request: a partner company needs programmatic access to a **subset** of this API, authenticated via OAuth2 client credentials, over the public internet.

This is a material change to the system's trust boundary, so the security posture cannot be a small tweak — every assumption baked into the current implementation needs to be revisited.

## What is in this package

| Folder | Purpose | Audience |
| --- | --- | --- |
| `01-architecture/` | Target architecture and trust boundaries (dataflow, components, where the partner edge lives, how it relates to the existing VPC-only API). | Architects, platform, partner-facing eng. |
| `02-threat-model/` | STRIDE-driven threat model for the externalised surface, plus an explicit list of assets, actors, and abuse cases. | Security review, architects. |
| `03-controls/` | The required controls catalogue (authn/z, scoping, rate limiting, audit, network, secrets, data handling) with acceptance criteria. This is the gate. | Security review, implementing teams, QA. |
| `04-operations/` | Day-2 concerns: monitoring, alerting, incident response, partner offboarding, key rotation, capacity. | SRE, on-call, security ops. |
| `05-rollout/` | Phased rollout plan, sign-off matrix, go/no-go checklist, and rollback. | Eng leadership, partner program owner. |
| `06-decisions/` | Architecture Decision Records (ADRs) for the load-bearing choices: edge placement, OAuth2 flow, scope model, audit storage, rate-limit strategy. | Anyone asking "why did we do it this way?" |

## How to read this package

1. Start with `01-architecture/target-architecture.md` to understand the shape of the system after the change.
2. Read `02-threat-model/threat-model.md` to see what we are defending against.
3. Use `03-controls/controls-catalogue.md` as the **single source of truth for what must be true before launch**. Each control has an ID (e.g. `CTL-AUTH-01`) and an acceptance test.
4. `04-operations/` and `05-rollout/` describe how we run it and how we ship it.
5. `06-decisions/` exists so future changes don't have to re-derive the rationale.

## Headline decisions (full context in `06-decisions/`)

- **ADR-001:** Introduce a dedicated **partner edge** (API gateway in a DMZ / public subnet) in front of the existing API. The internal API stays VPC-only; it is **not** repointed to the public internet.
- **ADR-002:** OAuth2 **client credentials grant** with short-lived JWT access tokens issued by our IdP; mTLS between the gateway and the internal API.
- **ADR-003:** Replace the single `admin` role at the partner edge with **partner-scoped OAuth2 scopes** mapped to a least-privilege service principal. The shared `admin` role is **never** exposed externally.
- **ADR-004:** Mandatory **structured audit log** for every partner-originated request, written to an append-only, separately-access-controlled store with a defined retention period.
- **ADR-005:** **Multi-tier rate limiting** (per-client, per-endpoint, global) enforced at the gateway, with separate quotas for read vs. write/admin-action endpoints.

## Assumptions

These are the assumptions made when no detail was provided. They are flagged here so they can be challenged in review:

1. The partner has a small, fixed number of backend services calling the API — not end users. Therefore client_credentials (machine-to-machine) is appropriate; no user-delegated flows.
2. The "subset" of admin API to expose is a defined allowlist of endpoints, not "everything except X". Default-deny.
3. We have an existing IdP that can issue OAuth2 tokens (e.g. Okta, Auth0, Azure AD, Keycloak, or equivalent in-house). If not, that becomes a prerequisite project.
4. We have an API gateway capability available (managed cloud gateway, Kong, Apigee, AWS API Gateway, etc.) or can stand one up. The architecture does not require a specific vendor.
5. The data returned by the in-scope endpoints is internal/confidential but **not** regulated PII/PHI/PCI. If that is wrong, the controls catalogue gains additional rows (DLP, encryption-at-rest key custody, regulator notification paths) and the rollout plan extends.
6. Partner contract / DPA / SLA is being handled in parallel by legal and partner program — this package is the technical security side only.

## Out of scope

- The partner's own security posture (covered in the partner contract and a separate questionnaire).
- General hardening of internal callers of the admin API. This package only covers the **externalised** surface. Internal-only callers retain their current trust model unless a separate workstream changes that.
- Productisation of a public developer portal. The partner integration is a single, contracted relationship.

## Files in this package

- `README.md` (this file)
- `01-architecture/target-architecture.md`
- `01-architecture/dataflow.md`
- `02-threat-model/threat-model.md`
- `03-controls/controls-catalogue.md`
- `04-operations/operations-runbook.md`
- `05-rollout/rollout-plan.md`
- `05-rollout/go-no-go-checklist.md`
- `06-decisions/ADR-001-partner-edge-gateway.md`
- `06-decisions/ADR-002-oauth2-client-credentials.md`
- `06-decisions/ADR-003-scope-model-replaces-shared-admin.md`
- `06-decisions/ADR-004-audit-log-store.md`
- `06-decisions/ADR-005-rate-limit-strategy.md`
