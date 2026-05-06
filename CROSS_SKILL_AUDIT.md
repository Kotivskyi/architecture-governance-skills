# Cross-skill consistency audit — the four architecture skills

Date: 2026-05-06
Skills audited: `system-design`, `c4-architecture`, `isaqb-architecture-governance`, `secure-architecture-governance`.

The question: when a real change touches more than one of these skills, do they compose cleanly or fight each other?

## Summary

| Boundary | Status | Reason |
|---|---|---|
| iSAQB ↔ secure-architecture | ✅ clean | Explicit cross-references in both SKILL.md files. Different folders, different ID prefixes (`ADR-0001` vs `S-ADR-001`), different scenario IDs (`QS-001` vs `S-01`). Designed to compose. |
| iSAQB ↔ c4-architecture | ⚠️ partial | Same concepts, different shapes. iSAQB's Context View + Building-Block View + Deployment View are tables; C4 produces Mermaid diagrams of the same. Skills don't reference each other; risk of duplicate content in two locations. |
| iSAQB ↔ system-design | ⚠️ partial | system-design produces a holistic design doc; iSAQB produces structured arc42 artefacts. They overlap (both cover requirements, design rationale). system-design doesn't prescribe a location, so its output may collide with `docs/architecture/architecture-vision.md`. |
| secure-architecture ↔ c4-architecture | ✅ no conflict | Different concerns. secure-architecture references arc42 §8 (security cross-cutting); c4 doesn't touch security. |
| secure-architecture ↔ system-design | ✅ low risk | system-design covers NFRs including security as one of the quality attributes. Bounded, doesn't duplicate threat models. |
| c4-architecture ↔ system-design | ✅ complementary | system-design is verbal design; c4 is visual representation. Don't conflict; could be combined (system-design refers to "boxes-and-arrows", c4 produces them). |

## Detail by axis

### 1. File locations

| Skill | Default path | ADR location |
|---|---|---|
| iSAQB | `docs/architecture/` | `docs/architecture/adr/0001-*.md` |
| secure | `docs/security/` | `docs/security/adr/S-ADR-001-*.md` |
| c4 | *not prescribed* (skill says "write diagrams to markdown files") | n/a (no ADRs) |
| system-design | *not prescribed* | n/a (skill doesn't prescribe an ADR format) |

**Issue:** c4 and system-design don't prescribe a location. If a user runs all four skills, the outputs may end up scattered. **Recommended fix:** add a one-line "default path" note to c4 (e.g. `docs/architecture/diagrams/` or co-located in the iSAQB view files) and to system-design (e.g. `docs/design/<feature>.md`).

### 2. ID conventions

| Artefact | Skill | Prefix |
|---|---|---|
| Architecture decision (general) | iSAQB | `0001-`, `0002-` (numeric) |
| Architecture decision (security) | secure | `S-ADR-001`, `S-ADR-002` |
| Quality-attribute scenario (general) | iSAQB | `QS-001`, `QS-002` |
| Quality-attribute scenario (security) | secure | `S-01`, `S-02` |
| Risk | iSAQB | `AR-001`, `AR-002` |
| Technical debt | iSAQB | `TD-001`, `TD-002` |
| Trust boundary | secure | `TB-1`, `TB-2` |
| Threat | secure | `T-1`, `T-2` |
| Attack pattern | secure | `CAPEC-NNN` (external standard) |

**Status:** all unique. No collisions. Each skill's IDs are recognisable on sight.

### 3. Vocabulary overlaps

| Concept | iSAQB calls it | c4 calls it | system-design calls it |
|---|---|---|---|
| Outermost view (system in environment) | Context View | C4Context | (in HLD) |
| Decomposition into deployable units | (no direct equivalent) | C4Container | (in HLD) |
| Logical building blocks | Building-Block View | (no direct equivalent at L2) | (Core Entities + HLD) |
| Internal components | (Building-Block View Level 2) | C4Component | (in Deep Dives) |
| Runtime / sequences | Runtime View | C4Dynamic | (in HLD or Deep Dives) |
| Deployment / infra | Deployment View | C4Deployment | (in HLD) |
| Quality requirements | Quality Scenarios | (n/a) | NFRs |
| Decisions | ADRs | (n/a) | (no specific format) |

**Issue:** "Context", "Building Block / Container", "Deployment" all show up in multiple skills with different shapes. A user running iSAQB + c4 might produce both `docs/architecture/context-view.md` (iSAQB table) *and* `docs/architecture/diagrams/context.md` (C4 diagram). Same information, two places.

**Recommended composition (not currently in the skills):**
- Use iSAQB structure for evidence + governance.
- Embed C4 diagrams inside the iSAQB view files where appropriate. The iSAQB templates have a "Diagram" placeholder that's a natural fit; the C4 skill produces what fills it.
- Keep diagrams co-located with the prose, not in a parallel folder tree.

### 4. Cross-skill references in SKILL.md

| Skill | References iSAQB | References secure | References c4 | References system-design |
|---|---|---|---|---|
| iSAQB | — | ✅ explicit ("for security, also use…") | ❌ | ❌ |
| secure | ✅ explicit ("isaqb covers general… use both") | — | ❌ | ❌ |
| c4 | ❌ | ❌ | — | ❌ |
| system-design | ❌ | ❌ | ❌ | — |

**Gap:** c4 and system-design don't reference any of the other skills. A user invoking c4 won't be told to also store outputs under `docs/architecture/`; a user invoking system-design won't be told to use iSAQB-shaped quality scenarios.

**Recommended fix (minimal):** add a "Composition" section to c4 SKILL.md and system-design SKILL.md naming the other three skills and saying when to use each together.

### 5. Conflicts vs complementarity

There are **zero hard conflicts** — no two skills prescribe contradictory formats for the same artefact. The risks are all **redundancy** and **scattering**:

- Two skills could produce the same Context information in different shapes.
- Two skills could produce ADRs with different numbering schemes; the prefix discipline (`0001` vs `S-ADR-001`) prevents collision *if both are followed*. A naïve user invoking only c4 + system-design and producing an ADR would not know which prefix to use.
- system-design's holistic design doc could overlap heavily with iSAQB's vision + context + building-block + runtime views. Not contradictory but duplicative.

## Concrete recommendations (in priority order)

1. **Add "Composition" sections to c4 and system-design SKILL.md** stating: "When iSAQB is in use, store outputs under `docs/architecture/` and embed C4 diagrams inside the iSAQB view files. When secure-architecture is in use for a security-relevant change, also produce S-ADRs and arc42 §8 evidence." One paragraph, low cost.

2. **Update iSAQB templates to include a `## Diagram` placeholder** in `context-view-template.md`, `building-block-view-template.md`, `runtime-view-template.md`, `deployment-view-template.md` — the C4 skill fills it. Keeps the discipline + visual together.

3. **Document the "two ADR formats" decision** in iSAQB SKILL.md scope-boundary section: "Security-significant decisions go in `docs/security/adr/S-ADR-NNN-*.md` (handled by secure-architecture skill); general architectural decisions go in `docs/architecture/adr/NNNN-*.md` (handled here)." Already implicit but not loud enough.

4. **Add an explicit rule for system-design output location**: "If iSAQB is in use, the framework's Requirements / Core Entities / HLD content should populate `docs/architecture/architecture-vision.md` + `context-view.md` + `building-block-view.md` rather than producing a standalone design doc."

5. **Validation** — the stress-test run (`cross-skill-stress-test/`) is the empirical companion to this audit. Open `outputs/COMPOSITION.md` once it completes; if the agent independently produced clean composition, the audit's recommendations may be redundant. If it produced duplicates or location confusion, that's the priority list to act on.

## Hard-conflict watch-list (currently empty)

These would be real conflicts if they appeared. They don't, but worth checking on every skill update:

- Two skills prescribing the same filename with different content templates.
- Two skills prescribing the same ID prefix (e.g. both `ADR-` for different ADR shapes).
- Two skills mandating different default paths for the same artefact.
- Two skills using identical section headings with incompatible shapes.

**Status today: no hard conflicts found.**
