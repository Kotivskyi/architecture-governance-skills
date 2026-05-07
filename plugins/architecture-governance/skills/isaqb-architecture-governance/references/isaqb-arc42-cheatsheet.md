# iSAQB / arc42 Cheatsheet

A single-page refresher on the framework this skill operationalises. Read when you need to remember what each section is supposed to *contain*, not when you just need to fill a template.

## arc42 — the 12 sections

arc42 is a structure for software-architecture documentation. The full structure has 12 sections; this skill focuses on the ones most useful in day-to-day governance. The numbers are the canonical arc42 chapter numbers.

| # | Section | What goes there | Template in this skill |
|---|---------|-----------------|------------------------|
| 1 | Introduction & Goals | Architecture goals, top-level constraints, key stakeholders, top quality goals | `architecture-vision-template.md` |
| 2 | Constraints | Technical, organisational, regulatory constraints | (covered in vision) |
| 3 | Context & Scope | Business context, technical context, external systems and interfaces | `context-view-template.md` |
| 4 | Solution Strategy | High-level technology choices, structural patterns, decomposition principles | (often inline in ADRs) |
| 5 | Building Block View | Static decomposition into modules/components and their responsibilities | `building-block-view-template.md` |
| 6 | Runtime View | Important runtime scenarios, sequences, failure paths | `runtime-view-template.md` |
| 7 | Deployment View | Nodes, environments, runtime dependencies, scaling | `deployment-view-template.md` |
| 8 | Cross-cutting Concepts | Recurring patterns: persistence, error handling, logging, security model | (project-specific) |
| 9 | Architecture Decisions | ADRs — one per significant decision | `architecture-decision-template.md` (per ADR) |
| 10 | Quality Requirements | Quality scenarios with concrete measures | `quality-scenarios-template.md` |
| 11 | Risks & Technical Debt | Open risks, accepted debt, mitigation triggers | `architecture-risks-template.md` |
| 12 | Glossary | Terms used consistently across the documentation | (project-specific) |

You do **not** need all 12 sections for every project. Match depth to architectural surface. A small system might only need sections 1, 3, 5, 9, 10, 11.

## iSAQB / CPSA-F — the method discipline

iSAQB (International Software Architecture Qualification Board) defines the CPSA-F (Certified Professional for Software Architecture — Foundation) curriculum. Its method discipline boils down to a few habits this skill enforces:

- **Architecture is a deliberate design activity.** Decisions are made consciously, not as a side effect of coding.
- **Decisions are traceable.** Every significant choice has a documented rationale, alternatives, and consequences (→ ADR).
- **Quality is concrete.** Quality attributes (performance, reliability, etc.) are expressed as **scenarios**, not adjectives.
- **Views are independent.** Static structure (building blocks), dynamic behavior (runtime), and infrastructure (deployment) are described separately so each can be reasoned about cleanly.
- **Documentation is proportional.** Enough to support change, no more.

## Quality-attribute scenario shape

Every quality scenario follows this structure (Bass/Clements/Kazman, also adopted by iSAQB):

```
Source     — who/what triggers it (a user, a system, a fault)
Stimulus   — the event that arrives
Artefact   — the part of the system that's stimulated
Environment— normal / peak / degraded / under attack
Response   — what the system must do
Measure    — how we'll know it worked (number, threshold)
```

Compressed into the table in `quality-scenarios-template.md` as: **Stimulus | Environment | Response | Measure** (Source and Artefact are usually obvious from context).

**Bad scenario:** "The system should be fast."
**Good scenario:** "Stimulus: 1000 concurrent order submissions. Environment: production, peak hour. Response: orders accepted and queued. Measure: p99 < 800 ms, error rate < 0.1 %."

## ADR essentials

A useful ADR answers four questions:

1. **What problem are we solving?** (Context — forces, constraints, quality attributes affected)
2. **What did we decide?** (Decision — the chosen option, in plain language)
3. **What else did we consider?** (Alternatives — at least two, with benefit/drawback/reason rejected)
4. **What does this cost us?** (Consequences — positive *and* negative; follow-up work)

ADRs are immutable once Accepted. To change a decision, write a new ADR that **Supersedes** the old one.

## Evidence layout (default)

```
docs/architecture/
├── architecture-vision.md
├── context-view.md
├── building-block-view.md
├── runtime-view.md          (or runtime-views/ if many)
├── deployment-view.md
├── quality-scenarios.md
├── architecture-risks.md
└── adr/
    ├── 0001-adopt-event-sourcing.md
    ├── 0002-use-postgres-for-event-store.md
    └── ...
```

Adjust paths if the project already uses a different convention — but **keep the structure flat and predictable**. Deeply nested architecture docs go unread.

## Common pitfalls

- **Generating all eight templates because the skill exists.** Don't. Match templates to the change.
- **ADRs without alternatives.** That's a journal entry, not a decision record.
- **"Maintainable" / "scalable" / "secure" as quality goals.** Make them scenarios.
- **Risks without a review trigger.** A risk you never revisit is a risk you've silently accepted.
- **Reorganising the templates' headings.** Other readers (and tools) expect arc42-shaped sections. Add rows, don't restructure.
- **Treating this as security architecture.** It isn't. Use the secure-architecture skill in addition when trust boundaries, threat models, or Zero Trust apply.

## Further reading

- arc42 reference: <https://docs.arc42.org/>
- iSAQB CPSA-F curriculum: <https://www.isaqb.org/certifications/cpsa-certifications/cpsa-foundation-level/>
- Bass, Clements, Kazman — *Software Architecture in Practice* (quality scenarios)
- Michael Nygard — *Documenting Architecture Decisions* (the original ADR essay)
