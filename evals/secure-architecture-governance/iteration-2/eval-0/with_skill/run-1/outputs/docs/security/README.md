# Security Architecture — Partner Admin API Exposure

This directory contains the security architecture evidence required before the
internal admin API is exposed (in part) to a partner company over the public
internet using OAuth2 client credentials.

## Change summary

- **What changes.** A curated subset of the existing internal admin API will be
  exposed to a single partner company over the public internet. Authentication
  switches from "implicit corporate VPC trust + shared admin role" to OAuth2
  client credentials with a dedicated partner client and a scoped role.
- **Why this is security-architectural.** It introduces a new trust boundary
  (public internet → corporate VPC), changes the authentication and
  authorisation model, requires audit-quality logging the system does not
  currently produce, and adds rate limiting that the system does not currently
  enforce. It also pulls a system that was never designed for external traffic
  into the Zero-Trust-relevant population.

## Step 1 — Applicability triage (per skill `references/architecture-applicability.md`)

| Question | Answer |
|---|---|
| MSL feasibility (runtime/platform) | N/A — no runtime/language change in this work item; existing service is reused. |
| Trust boundaries created/removed/changed | **Created.** New public-internet → API gateway → admin API boundary. New partner-tenant logical boundary inside admin API. |
| Data flows across boundaries; classifications | Admin API requests/responses, classification **confidential** (administrative data, configuration, identifiers). Audit logs **confidential**. OAuth2 tokens / client secrets **restricted**. |
| STRIDE+CIA threat-model entry | **Required.** New entry created — see `threat-model.md`. CAPEC references included for the highest-risk paths. |
| S-ADR(s) needed | **Required.** Three S-ADRs created: S-ADR-001 (expose subset via gateway), S-ADR-002 (OAuth2 client-credentials and scoped RBAC), S-ADR-003 (rate limiting + tamper-evident audit log). Each is load-bearing on security; per the skill's ADR-vs-S-ADR routing rule these belong here, not in `docs/architecture/adr/`. |
| arc42 Section 8 update | **Required** — all ten subsections touched. See `arc42-section-8-security.md`. |
| Security quality-attribute scenarios | **Required** — confidentiality, integrity (audit), availability (rate-limit-driven), authenticity, non-repudiation, accountability. See `security-quality-scenarios.md`. |
| Zero Trust review | **Required.** Cross-organisational identity, distributed service, public ingress. See `zero-trust-applicability.md`. |
| OWASP SAMM impact | **Deferred** — SAMM is a periodic, project-wide activity, not per-feature. The next quarterly SAMM review must include findings from this change. Captured as a follow-up trigger in S-ADR-003 and in `arc42-section-8-security.md`. No SAMM assessment file produced for this change. |

## File index

| File | Purpose |
|---|---|
| `README.md` | This file. Top-level index, applicability triage, change summary. |
| `threat-model.md` | STRIDE × CIA threat model with trust boundaries, CAPEC references, mitigations. |
| `arc42-section-8-security.md` | arc42 Section 8 cross-cutting security concepts as updated by this change. |
| `security-quality-scenarios.md` | iSAQB CPSA-F security quality-attribute scenarios. |
| `zero-trust-applicability.md` | NIST SP 800-207 tenet-by-tenet assessment for the partner-exposed surface. |
| `adr/S-ADR-001-expose-admin-api-subset-via-gateway.md` | Decision: only a curated subset is exposed, via a dedicated edge gateway in a DMZ. |
| `adr/S-ADR-002-partner-oauth2-client-credentials-and-scoped-rbac.md` | Decision: OAuth2 client credentials, dedicated partner client, scoped role replaces shared admin role for partner traffic. |
| `adr/S-ADR-003-rate-limiting-and-tamper-evident-audit-log.md` | Decision: introduce per-client rate limiting and tamper-evident audit log before partner go-live. |

## Cross-referencing

- Threat IDs (`T-1` … `T-12`) and Trust-Boundary IDs (`TB-1` … `TB-3`) are
  referenced from S-ADRs and arc42 sections.
- S-ADRs reference the threat-model entries that motivated them and the arc42
  subsections they update.
- The Zero Trust assessment references the same S-ADRs to ground each tenet's
  "planned action" column in a real decision rather than aspiration.

## What is intentionally **not** here

- **General (non-security) ADRs.** Per the skill's routing rule, decisions
  whose load-bearing reason is cost, performance, maintainability, or team
  fit belong in `docs/architecture/adr/`. The three decisions captured here
  are all load-bearing on security (boundary, authn/authz, audit + DoS
  resilience).
- **OWASP SAMM assessment file.** SAMM is a periodic, project-wide review and
  not appropriate to write per-feature; the trigger is recorded above and in
  the relevant S-ADR.
- **Code-level secure-coding rules.** This skill is architecture-level. Input
  sanitisation idioms, language-specific encoding rules, and unit-test
  patterns belong with the project's secure-coding governance.
