# Partner API — Architecture Documentation

> **Conventions:** arc42 / iSAQB structure (this directory) +
> embedded C4 Mermaid diagrams. Security-specific evidence lives
> under `../security/`. The composition rules (which skill produces
> what, and where each artefact lives) are in
> [`../../COMPOSITION.md`](../../COMPOSITION.md).

## Index

### Upstream design rationale (system-design skill)

- [`design/01-system-design.md`](design/01-system-design.md) —
  Requirements, Core Entities, API surface, HLD walk-through, deep
  dives. **Single source of truth for the design rationale.** All
  iSAQB views and ADRs reference this; they do not re-derive it.

### iSAQB / arc42 evidence

- [`architecture-vision.md`](architecture-vision.md) —
  goals, constraints, quality priorities, scope boundary
- [`views/context-view.md`](views/context-view.md) —
  arc42 §3 (Context view) + embedded **C4 Context** diagram
- [`views/building-block-view.md`](views/building-block-view.md) —
  arc42 §5 (Building-block view) + embedded **C4 Container** diagram
- [`views/runtime-view.md`](views/runtime-view.md) —
  arc42 §6 (Runtime view) + embedded **C4 Dynamic** diagram
- [`views/deployment-view.md`](views/deployment-view.md) —
  arc42 §7 (Deployment view) + embedded **C4 Deployment** diagram
- [`quality-scenarios.md`](quality-scenarios.md) —
  general (non-security) quality scenarios `QS-001..QS-005`
- [`architecture-risks.md`](architecture-risks.md) —
  risks register, technical debt, accepted trade-offs

### General ADRs

- [`adr/0001-cache-token-introspection-at-edge.md`](adr/0001-cache-token-introspection-at-edge.md)
- [`adr/0002-redis-rate-limit-fail-closed.md`](adr/0002-redis-rate-limit-fail-closed.md)
- [`adr/0003-on-disk-audit-spool-with-bounded-write-refusal.md`](adr/0003-on-disk-audit-spool-with-bounded-write-refusal.md)

### C4 diagrams (pointer index)

- [`diagrams/README.md`](diagrams/README.md) — points to where each
  C4 diagram lives in the iSAQB views

## Cross-references to security evidence

- Threat model: [`../security/threat-model.md`](../security/threat-model.md)
- Security cross-cutting (arc42 §8): [`../security/arc42-section-8-security.md`](../security/arc42-section-8-security.md)
- Security quality scenarios: [`../security/security-quality-scenarios.md`](../security/security-quality-scenarios.md)
- Zero Trust applicability: [`../security/zero-trust-applicability.md`](../security/zero-trust-applicability.md)
- Security ADRs (S-ADR): [`../security/adr/`](../security/adr/)
