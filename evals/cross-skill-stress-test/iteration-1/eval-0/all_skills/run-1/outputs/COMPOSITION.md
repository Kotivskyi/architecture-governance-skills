# Composition — how the four skills produced this artefact set

This document explains how the four architecture-related skills
were composed for the Partner API change, where each artefact
lives, how cross-references work, what conflicts emerged, and how
duplication was avoided.

The four skills:

1. **`system-design`** — HelloInterview "System Design in a Hurry"
   framework (Requirements / Core Entities / API / HLD / Deep
   Dives), decision flow, anti-pattern checklist.
2. **`c4-architecture`** — Mermaid C4 diagrams (Context, Container,
   Component, Dynamic, Deployment).
3. **`isaqb-architecture-governance`** — arc42 / iSAQB CPSA-F
   evidence: vision, context view, building-block view, runtime
   view, deployment view, quality scenarios, ADRs, risks.
   Default location: `docs/architecture/`.
4. **`secure-architecture-governance`** — STRIDE+CIA threat model,
   S-ADRs, arc42 §8 security cross-cutting, security quality
   scenarios, Zero Trust applicability, OWASP SAMM. Default
   location: `docs/security/`.

## Which skill produced which artefact

| Artefact | Path | Producer skill | Notes |
|----------|------|----------------|-------|
| Upstream design rationale | `docs/architecture/design/01-system-design.md` | `system-design` | Single source of truth for the design rationale. The HLD walk-through and Deep Dives feed the iSAQB views and ADRs |
| Architecture vision | `docs/architecture/architecture-vision.md` | `isaqb-architecture-governance` | Goals / constraints / quality priorities; references the design doc |
| Context view (arc42 §3) | `docs/architecture/views/context-view.md` | `isaqb-architecture-governance` (text) + `c4-architecture` (embedded C4 Context diagram) | One file; one diagram; one narrative |
| Building-block view (arc42 §5) | `docs/architecture/views/building-block-view.md` | `isaqb-architecture-governance` + `c4-architecture` (C4 Container) | Same single-file pattern |
| Runtime view (arc42 §6) | `docs/architecture/views/runtime-view.md` | `isaqb-architecture-governance` + `c4-architecture` (C4 Dynamic) | |
| Deployment view (arc42 §7) | `docs/architecture/views/deployment-view.md` | `isaqb-architecture-governance` + `c4-architecture` (C4 Deployment) | |
| C4 diagram index (pointer file) | `docs/architecture/diagrams/README.md` | `c4-architecture` | Pointer-only — diagrams live in the views |
| General quality scenarios `QS-001..QS-005` | `docs/architecture/quality-scenarios.md` | `isaqb-architecture-governance` | Performance, availability (SLA), reliability, fairness, maintainability |
| General ADRs `0001..0003` | `docs/architecture/adr/0001..0003-*.md` | `isaqb-architecture-governance` | Numbered sequentially; primary driver is non-security |
| Risks register (general + security-tinted) | `docs/architecture/architecture-risks.md` | `isaqb-architecture-governance` | One register; security-tinted rows cross-reference threat model + S-ADRs (no separate `docs/security/security-risks.md`) |
| Threat model (STRIDE × CIA + CAPEC) | `docs/security/threat-model.md` | `secure-architecture-governance` | TB-1..TB-6, T-1..T-12 |
| arc42 §8 security cross-cutting | `docs/security/arc42-section-8-security.md` | `secure-architecture-governance` | Single living document for §§8.1..8.10 |
| Security quality scenarios `S-01..S-04` | `docs/security/security-quality-scenarios.md` | `secure-architecture-governance` | Authenticity, Confidentiality, Non-repudiation, Availability-as-DoS |
| Zero Trust applicability | `docs/security/zero-trust-applicability.md` | `secure-architecture-governance` | NIST SP 800-207 tenets walk |
| Security ADRs `S-ADR-001..003` | `docs/security/adr/S-ADR-001..003-*.md` | `secure-architecture-governance` | Primary driver is security/trust-boundary |
| OWASP SAMM | not produced | `secure-architecture-governance` | Trigger: 6-month mark |
| Component view (C4 L3) | not produced | `c4-architecture` | Per c4-architecture guidance ("Context + Container sufficient"); not warranted in v1 |

## Cross-reference web

- **Design doc → views.** The system-design doc states "this
  building block is X, this entity is Y, this NFR is Z (number)."
  The iSAQB views and ADRs reference those names and numbers; they
  do not re-derive them. The design doc is the single source of
  truth for design *rationale*; the views are the single source of
  truth for *structural artefacts*.
- **Views ↔ C4 diagrams.** Every C4 diagram is embedded in the
  iSAQB view that it formalises. `docs/architecture/diagrams/` is
  a pointer index, not a second copy. This is the key
  duplication-avoidance choice (see "Conflicts and resolutions").
- **ADRs ↔ S-ADRs.** Every ADR or S-ADR that has a "sibling" in
  the other domain has a top-of-file `Why this is an ADR (not an
  S-ADR)` (or vice versa) note explaining the primary driver, plus
  a `Cross-References` section linking to the sibling. Examples:
  - `ADR-0001` (latency-driven introspection cache) ↔ `S-ADR-001`
    (security framing of the same trade-off, with compliance
    evidence).
  - `ADR-0003` (graceful degradation) ↔ `S-ADR-003` (audit
    integrity / non-repudiation).
- **Threat model → S-ADRs → arc42 §8.** The threat model lists
  T-1..T-12 with mitigations; each S-ADR lists which threats it
  addresses; arc42 §8 lists how the controls show up in each
  cross-cutting concept (auth, encryption-in-transit, etc.).
- **Quality scenarios ↔ ADRs/S-ADRs.** General scenarios
  `QS-001..005` are referenced from general ADRs; security
  scenarios `S-01..04` are referenced from S-ADRs and the threat
  model.
- **Risks register is single.** General + security-tinted risks
  share one file (`architecture-risks.md`). Security-tinted rows
  cross-reference threat IDs and S-ADR IDs. We deliberately did
  *not* split into `docs/security/security-risks.md` because the
  resulting two-file split would fragment ownership and review
  cadence.

## Conflicts noticed and how they were resolved

### 1. ADR vs S-ADR series — which decisions go where

**The conflict.** Multiple decisions have *both* general and
security drivers. Examples:

- Caching token introspection at the edge — drives latency
  (general) but also the revocation-immediacy trade-off
  (security).
- Fail-closed on Redis outage for rate limiting — drives
  fairness/availability (general) but also DoS protection of the
  internal admin API (security).
- On-disk audit spool with bounded write-refusal — drives
  reliability (general) but also non-repudiation (security).

**Two anti-patterns to reject:**

- *Single ADR with hand-wavy security section* — security
  reviewers can't find the eight-principles walk + compliance
  evidence in a place that's structurally consistent.
- *Duplicate the whole decision in both places* — the ADR and
  S-ADR drift; you can't trust either as the source.

**Resolution rule.** *Primary driver* selects the home:

- General driver dominant → general ADR (`docs/architecture/adr/0NNN-*.md`).
  The "Security side-effects" section is a short subsection. The
  full S-ADR (with eight-principles walk + compliance table) lives
  separately, references the general ADR, and is the security
  governance artefact for that decision.
- Security driver dominant (trust boundary, threat-model entry,
  compliance requirement) → S-ADR (`docs/security/adr/S-ADR-NNN-*.md`).
  No general ADR is created if the decision has no general-
  architecture aspect (e.g. mTLS on the internal hop is purely a
  trust-boundary decision).

Concretely:

| Decision | Primary driver | Home |
|----------|----------------|------|
| Cache token introspection 60 s | latency (`QS-001`) | `ADR-0001` (general) + `S-ADR-001` (security framing of the partner-edge auth choice as a whole) |
| Redis rate-limit fail-closed | fairness/availability (`QS-002`, `QS-004`) | `ADR-0002` (general); security side-effect documented inline |
| On-disk audit spool + write refusal | reliability (`QS-003`) | `ADR-0003` (general) + `S-ADR-003` (integrity/non-repudiation framing) |
| OAuth2 client_credentials | partner-identity at trust boundary | `S-ADR-001` (security primary; references `ADR-0001` for the cache trade-off) |
| mTLS on internal hop | trust boundary; T-2/T-7/T-11 | `S-ADR-002` only (no general ADR — purely security) |
| Audit integrity controls (envelope hash, idempotent sink, append-only retention) | non-repudiation; T-3/T-5 | `S-ADR-003` (security primary; references `ADR-0003` for reliability aspect) |

### 2. Quality scenarios — general vs security split

**The conflict.** Availability and integrity are quality
attributes that show up in both general and security framings.
Naively splitting "performance + availability + maintainability =
QS, security = S" misses the cases where the same property is
required from both directions (e.g. availability = SLA + DoS
resilience).

**Resolution rule.** *Threat-driven scenarios* go into `S-NN`
(security) — the stimulus is an adversary or a security event.
*SLA / capacity / fairness scenarios* go into `QS-NNN` (general)
— the stimulus is normal load or a non-adversarial fault. When
both apply, write **two distinct scenarios** with different
stimuli, response measures, and verifications. Do **not** put the
same stimulus in both files.

Concretely:

- `QS-004` (SLA availability) is *normal-load + AZ failure +
  Redis failover*. Stimulus = infra fault.
- `S-04` (DoS availability) is *one partner blasts at 100×
  budget*. Stimulus = adversarial / malicious traffic.

These have different verification methods (chaos drill vs
multi-tenant load test) and live in different files.

### 3. C4 diagrams vs iSAQB views — co-located or separate?

**The conflict.** Both `c4-architecture` and
`isaqb-architecture-governance` produce structural artefacts. The
C4 levels (Context, Container, Dynamic, Deployment) are
near-isomorphic with the iSAQB views (Context, Building-Block,
Runtime, Deployment). If both were maintained as standalone
documents, two copies would drift.

**Resolution rule.** **Co-located: diagram in the iSAQB view, not
in a separate file.** The iSAQB view file owns the Mermaid block
inline, with narrative around it. The
`docs/architecture/diagrams/README.md` is a pointer index for
readers expecting "the C4 diagrams" as a directory. No standalone
`*.mmd` files; if a tool needs raw Mermaid for offline rendering,
it should extract from the source-of-truth view file. This
follows the c4-architecture skill's own guidance that diagrams
need narrative context to be useful.

The c4-architecture skill provides Pastorix-specific paths
(`architecture/context.md`, etc.) that conflict with the iSAQB
default `docs/architecture/views/`. Since this is a generic
project (not Pastorix), the iSAQB convention wins; the C4 skill's
diagram syntax and best practices still apply inside the view
files.

### 4. system-design framework — separate doc or rolled into iSAQB?

**The conflict.** The HelloInterview framework produces
Requirements / Core Entities / API / HLD / Deep Dives. The iSAQB
templates produce Vision / Context / Building-Block / Runtime /
Deployment / Quality Scenarios. There's overlap (HLD ≈
Building-Block; Deep Dives ≈ Quality Scenarios + ADR rationale).

**Resolution rule.** Keep the system-design output as a
**separate, top-level design doc** (`docs/architecture/design/01-system-design.md`)
that **feeds** the iSAQB and S- artefacts. The design doc is
narrative-first and captures the *reasoning chain*; the iSAQB
artefacts are evidence-first and capture the *structural facts*
extracted from that reasoning. The system-design doc is the only
place where the four-stage walk-through and the
anti-pattern-checklist scan live; the iSAQB views reference its
NFR numbers, entity names, and HLD blocks rather than restating
them.

This avoids the two failure modes:

- *Pure iSAQB without a design doc* — readers have no narrative
  anchor; the views feel like disconnected tables.
- *Pure design doc without iSAQB views* — reviewers can't find
  the architecturally-significant evidence at predictable paths;
  arc42 / iSAQB compliance breaks.

## Redundancy avoided

A short list of duplications that would have been easy to
generate but were deliberately rejected:

- **One Mermaid block per diagram, in one file.** No standalone
  `c4-context.mmd` or `c4-container.mmd` files alongside the
  view-embedded blocks. The pointer file in `diagrams/` references
  rather than duplicates.
- **One ADR or S-ADR per decision** (not both, except where the
  decision genuinely has two distinct primary drivers and we make
  the cross-reference explicit at the top of each file).
- **One quality scenario file per domain.** No security scenarios
  in `quality-scenarios.md` and no general scenarios in
  `security-quality-scenarios.md`. When the same property is
  needed from both directions, two distinct scenarios with
  different stimuli are written.
- **One risks register.** Not split into general/security; the
  register references threat-model and S-ADR IDs to retain the
  security context.
- **One arc42 §8 file.** The `secure-architecture-governance`
  arc42-security template is the only home for cross-cutting
  security concerns; the iSAQB skill explicitly hands §8 to the
  security skill.
- **The design doc replaces, not duplicates, an iSAQB "HLD" view.**
  The iSAQB Building-Block View references the design doc's HLD
  walk-through rather than restating it.
- **Component-level C4 not produced.** Not warranted at v1
  (Context + Container sufficient). Decision recorded in the
  diagrams index and in the building-block view.
- **SAMM assessment not produced** at v1 (long-lived project
  trigger). Recorded as a future activity in the security README.

## File listing

See the bottom of this document set's review for the complete
file listing produced.
