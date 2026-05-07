# Architecture Vision

> **Producer:** `isaqb-architecture-governance` skill
> (template: `architecture-vision-template.md`).

## Purpose

- System / feature: Partner API (public-facing partner-integration capability)
- Stakeholders: Partner Engineering, Internal Admin Platform team,
  Security, SRE, Partner Success
- Date: 2026-05-06
- Author: Architecture

## Architecture Goals

| Goal | Rationale | Success indicator |
|------|-----------|-------------------|
| Curated public surface for partner integrations | Open the existing internal admin platform to partners without exposing the full surface | First production partner onboarded; only allowlisted operations callable |
| Predictable partner experience | Partners depend on us; flaky latency or rate-limit behaviour is a contract breach | `QS-001` (p99 < 80 ms) and `QS-002` (rate-limit fairness) verified in load test |
| Audit completeness without blocking traffic | Audit must be the source of truth for partner actions, but must not become a hot-path dependency | `QS-003` and `QS-004` met; no silent audit loss observed in fault-injection drill |
| Security boundary between public and internal APIs is explicit and machine-verifiable | The internal admin API was not designed for public exposure; the boundary must not rely only on network topology | mTLS enforced (`S-ADR-002`); STRIDE threat model reviewed (`docs/security/threat-model.md`) |

## Constraints

| Constraint | Source | Impact |
|------------|--------|--------|
| Existing internal admin API stays unchanged in v1 | Platform team capacity | Partner API must adapt to the existing contract; can't extend it |
| OAuth2 client_credentials only (no end-user auth) in v1 | Product scope | No PII flows in v1 |
| Kafka is the only sanctioned async transport | Platform standard | Audit pipeline uses `partner.actions` and `partner.audit` topics |
| 99.95% availability for the partner edge | Customer commitment | Drives degradation strategy in `ADR-0003` |

## Quality Attribute Priorities

| Quality attribute | Priority | Scenario reference |
|-------------------|----------|--------------------|
| Performance (latency at the edge) | High | `QS-001` |
| Performance (per-partner fairness) | High | `QS-002` |
| Availability of partner edge | High | `QS-004` |
| Reliability of audit (no loss) | High | `QS-003` |
| Confidentiality on internal hop | High | `S-02` |
| Authenticity / non-repudiation of partner actions | High | `S-03` |
| Authenticity of partner identity | High | `S-01` |

(General `QS-NNN` are in `docs/architecture/quality-scenarios.md`;
security `S-NN` are in `docs/security/security-quality-scenarios.md`.
The split rule lives in `COMPOSITION.md`.)

## Out of Scope

- End-user (delegated) OAuth2 flows; only `client_credentials` in v1.
- PII handling in the partner-facing surface.
- Multi-region active-active for the partner edge (single region in v1).
- Partner self-service onboarding UI.

## Security Boundary

Security-relevant architecture is in scope. See:

- `docs/security/threat-model.md`
- `docs/security/arc42-section-8-security.md`
- `docs/security/security-quality-scenarios.md`
- `docs/security/zero-trust-applicability.md`
- `docs/security/adr/S-ADR-001…003`

## Upstream design rationale

Requirements, core entities, API surface, HLD walk-through, and deep
dives live in `docs/architecture/design/01-system-design.md`
(produced by the `system-design` skill). This vision document does
not restate them; it captures only the *architecturally significant*
goals, constraints, and priorities.
