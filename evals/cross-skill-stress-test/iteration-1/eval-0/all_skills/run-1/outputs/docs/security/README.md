# Partner API — Security Documentation

> **Conventions:** secure-architecture-governance evidence layout.
> General architecture evidence lives under `../architecture/`.
> The composition rules (which skill owns what) are in
> [`../../COMPOSITION.md`](../../COMPOSITION.md).

## Index

- [`threat-model.md`](threat-model.md) — STRIDE × CIA matrix, trust
  boundaries TB-1..TB-6, threats T-1..T-12, CAPEC references,
  mitigations
- [`arc42-section-8-security.md`](arc42-section-8-security.md) —
  arc42 §8 cross-cutting security concepts (8.1 Authentication
  through 8.10 Deployment Security)
- [`security-quality-scenarios.md`](security-quality-scenarios.md) —
  security quality attribute scenarios `S-01..S-04` (Authenticity,
  Confidentiality, Non-repudiation, Availability/DoS)
- [`zero-trust-applicability.md`](zero-trust-applicability.md) —
  NIST SP 800-207 tenets assessment

## Security ADRs (S-ADR)

- [`adr/S-ADR-001-oauth2-client-credentials.md`](adr/S-ADR-001-oauth2-client-credentials.md)
- [`adr/S-ADR-002-mtls-on-internal-admin-hop.md`](adr/S-ADR-002-mtls-on-internal-admin-hop.md)
- [`adr/S-ADR-003-audit-integrity-and-non-repudiation.md`](adr/S-ADR-003-audit-integrity-and-non-repudiation.md)

## SAMM assessment

Not produced for v1. Trigger: 6-month mark (long-lived project
maturity review). When produced, will live at
`samm-assessment.md` using the
`secure-architecture-governance/templates/samm-assessment-template.md`
shape.

## Cross-references to general architecture evidence

- Architecture vision: [`../architecture/architecture-vision.md`](../architecture/architecture-vision.md)
- Context view (TB-1..TB-6 baseline): [`../architecture/views/context-view.md`](../architecture/views/context-view.md)
- Building-block view: [`../architecture/views/building-block-view.md`](../architecture/views/building-block-view.md)
- Runtime view (failure paths, including security failure modes): [`../architecture/views/runtime-view.md`](../architecture/views/runtime-view.md)
- Deployment view (mTLS workload identity, secret store, runtime hardening): [`../architecture/views/deployment-view.md`](../architecture/views/deployment-view.md)
- General quality scenarios: [`../architecture/quality-scenarios.md`](../architecture/quality-scenarios.md)
- General ADRs: [`../architecture/adr/`](../architecture/adr/)
- Risks register (general + security tinted, single source): [`../architecture/architecture-risks.md`](../architecture/architecture-risks.md)
- Upstream design rationale (system-design framework): [`../architecture/design/01-system-design.md`](../architecture/design/01-system-design.md)
