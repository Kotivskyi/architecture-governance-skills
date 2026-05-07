---
name: isaqb-architecture-governance
description: Apply iSAQB/CPSA-F and arc42 software-architecture governance to non-trivial design work — architecture goals, system context, building blocks, runtime/deployment views, quality-attribute scenarios, ADRs, and architecture risks/technical debt. Use whenever the user is making an architecturally significant change, asks for an ADR, talks about quality attributes ("performance", "scalability", "maintainability"), discusses arc42 / iSAQB / CPSA-F, mentions `docs/architecture/`, or designs a new component, interface, integration, or deployment. Even if the user does not name iSAQB or arc42 explicitly, invoke this skill when their request would create or change architecture-relevant structure, interfaces, runtime behavior, deployment, or long-term maintainability.
---

# iSAQB Architecture Governance

This skill makes architecture an **explicit, lightweight work product** in any project — based on iSAQB/CPSA-F method discipline and the arc42 documentation structure. It is framework-agnostic: no specific spec, planning, or task tool is assumed.

The eight evidence templates in `templates/` are preserved verbatim from the [spec-kit-preset-isaqb-architecture-governance](https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance) preset by Thorsten Hindermann (MIT). Existing arc42/iSAQB practitioners will see the exact section structure they expect.

## When to use this skill

Apply when a change affects any of:

- **structure** — a new module, service, package boundary
- **interfaces** — public API, contract, integration with another system
- **runtime behavior** — concurrency, throughput, latency, retries, failure modes
- **deployment** — new node, environment, runtime dependency, scaling assumption
- **quality attributes** — performance, reliability, maintainability, etc.
- **long-term maintainability** — technical debt, architectural risk, deprecation

**Skip** for tiny scripts, throwaway prototypes, or pure-implementation tweaks with no architecture surface. Be honest about which it is — over-applying this skill creates ceremonial documentation no one reads.

## Scope boundary

This skill covers **general** architecture. Security-specific concerns — trust boundaries, threat models (STRIDE/CAPEC), Zero Trust, S-ADRs, OWASP SAMM — belong to a separate `architecture-governance` (secure-architecture) skill. If both apply, run both.

### Decision routing — when do I write an ADR vs an S-ADR?

| Kind of decision | Where it lives | Template / prefix |
|---|---|---|
| General architecture (boundaries, technology choice, structure, deployment shape, performance trade-offs, …) — **including decisions whose security implications are minor or routine** | `docs/architecture/adr/` | `0001-*.md`, `0002-*.md`, …  (this skill's `architecture-decision-template.md`) |
| Security-driven decision (the change *exists because of* security: threat-model finding, trust-boundary change, auth/authz model change, compliance gap, Zero Trust applicability outcome, key/secret handling, …) | `docs/security/adr/` | `S-ADR-001-*.md`, `S-ADR-002-*.md`, …  (the secure-architecture skill's `adr-template.md` — it has a Compliance Evidence table the general template lacks) |

**Dual-impact decisions** (security touched but not driving): write a **single general ADR** under `docs/architecture/adr/`. Capture security implications inline in the Consequences section — flag the affected trust boundaries, mitigation, and any residual risk. Do **not** create a duplicate S-ADR for the same decision; cross-reference the threat model directly from the ADR's Links section instead. Only escalate to a separate S-ADR when the security analysis is heavy enough that it would dominate the general ADR (multi-framework compliance mapping, full STRIDE walk, NIST 800-207 tenet decisions).

The test: **what's the load-bearing reason for this decision?** If you'd describe it to a non-security colleague as "we chose X because of cost / performance / maintainability / team fit" — it's a general ADR. If you'd describe it as "we chose X because of <security threat / control / compliance>" — it's an S-ADR.

## The core mandate

(Full text in `references/architecture-principles.md`.)

- Architecturally significant decisions **must** be documented as ADRs.
- Quality attributes **must** be expressed as concrete scenarios (stimulus → environment → response → measure), not adjectives like "fast" or "scalable".
- System context, building blocks, runtime behavior, and deployment constraints **must** be documented when they materially affect the design — proportional to the change.
- Architecture risks and technical debt **must** be recorded with owner, impact, mitigation, and review trigger.
- `N/A` is a valid choice but **must** include a rationale. Silent omission is not allowed.

## Workflow

Pick the right level for the change. Don't over-document.

### Step 1 — Triage the architectural surface

Before touching code, name what's actually affected. Walk the **applicability checklist** in `references/architecture-applicability.md`:

- system context / interfaces?
- building blocks?
- runtime behavior?
- deployment?
- quality attributes (which ones, with concrete scenarios)?
- architecture-significant decision needing an ADR?
- security-relevant architecture (→ also use the secure-architecture skill)?
- technical debt being created or paid down?

If everything is `N/A`, say so explicitly with a one-line reason, and stop. That itself is a valid, recorded outcome.

### Step 2 — Plan the work

For each affected surface, plan the corresponding architecture work — see `references/architecture-planning-checks.md` for the planning rubric and `references/architecture-task-checklist.md` for breaking that plan into concrete tasks (view updates, ADRs, scenario validation, risk review, final consistency check).

### Step 3 — Produce only the evidence the change needs

Default evidence location: **`docs/architecture/`**. ADRs go in **`docs/architecture/adr/`**, one file per decision (e.g. `adr/0007-use-postgres-for-event-store.md`).

The starter templates live in `templates/`. Copy the ones you need — don't dump every template into the project.

| Change involves... | Template |
|---|---|
| First-time architecture artefact for a feature/system | `templates/architecture-vision-template.md` |
| External actors, systems, or interface changes | `templates/context-view-template.md` |
| New/changed components, modules, package boundaries | `templates/building-block-view-template.md` |
| Concurrency, sequencing, failure paths | `templates/runtime-view-template.md` |
| New nodes, environments, runtime dependencies | `templates/deployment-view-template.md` |
| Non-functional requirements driving design | `templates/quality-scenarios-template.md` |
| One architecturally significant decision | `templates/architecture-decision-template.md` (one file per ADR) |
| Open risks, accepted trade-offs, technical debt | `templates/architecture-risks-template.md` |

The templates use **arc42-aligned headings**. Keep them — downstream readers expect those exact section names. Fill rows; don't restructure.

### Step 4 — Make decisions explicit (ADRs)

For each architecturally significant choice, write an ADR using `templates/architecture-decision-template.md`. The hard-to-skip parts:

- **Alternatives considered** — at least two; "we did X" without alternatives is not an ADR, it's a note.
- **Quality attributes affected** — link to the relevant scenario IDs in `quality-scenarios.md`.
- **Consequences** — both positive and negative. If you can't name a negative, you haven't thought hard enough.

Number ADRs sequentially (`0001-…`, `0002-…`). Status flows `Proposed → Accepted → Superseded/Deprecated`.

### Step 5 — Express quality attributes as scenarios, not adjectives

"Fast" is not a requirement. A scenario is:

> **Stimulus** 1000 concurrent users submit orders. **Environment** production, peak hour. **Response** orders accepted and queued. **Measure** p99 < 800 ms, error rate < 0.1 %.

Use `templates/quality-scenarios-template.md`. Give every scenario an ID (`QS-001`), priority, and verification method. Reference scenario IDs from ADRs and views — that's the cross-link that makes the documentation usable later.

### Step 6 — Record risks and debt explicitly

In `docs/architecture/architecture-risks.md` (from `templates/architecture-risks-template.md`):

- **Risks** with owner, impact, probability, mitigation, **review trigger** (date *or* event).
- **Technical debt** with reason accepted, repayment plan, owner.
- **Accepted trade-offs** with explicit cost.

Without a review trigger, a risk is just a complaint. Always set one.

### Step 7 — Keep documentation proportional

Architecture documentation should be **enough to support review, maintenance, onboarding, and later change decisions** — no more. If a section adds no decision-support value for a future reader, leave it out and note `N/A — reason`.

## How to apply this skill — concise rubric

1. **Name the architecture surface.** What structure / interface / runtime / deployment / quality / debt is touched? Anything `N/A` gets a one-line rationale.
2. **Pick only the templates that match the surface.** Don't generate unused boilerplate.
3. **Copy templates verbatim into `docs/architecture/`** (ADRs into `docs/architecture/adr/`). Preserve headings.
4. **Fill in concretely.** Quality attributes → scenarios with measures. Decisions → at least two alternatives. Risks → review trigger.
5. **Cross-link.** ADRs reference scenario IDs and affected building blocks. Views reference ADRs. Risks reference scenarios.
6. **Stop when proportional.** Documentation that no future reader will use is debt, not value.

## Why this matters

Architecture decisions silently propagate through every later change. The cost of an undocumented decision is paid by every future contributor who has to reverse-engineer it from code, by every review that re-litigates a settled trade-off, and by every incident where no one remembers why the queue was sized that way. The iSAQB/arc42 discipline is **lightweight on purpose** — it asks for the smallest artefact that lets a future reader (or a future you) understand and safely change the system. Use the skill to keep that artefact honest, not heavy.

## Project agent-instruction file

If the project keeps an `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` (or similar) and you want every future agent invocation to inherit this discipline, append the contents of `references/agent-guidance.md` to that file. It's a short bullet summary distilled from the same iSAQB/arc42 principles.

## Reference material

Loaded only when needed:

- `references/architecture-principles.md` — full mandate text (the "constitution"-level statement: scope, principles, evidence locations).
- `references/architecture-applicability.md` — Step 1 checklist for triaging the architectural surface of a change.
- `references/architecture-planning-checks.md` — Step 2 planning rubric.
- `references/architecture-task-checklist.md` — Step 2 breakdown into concrete tasks.
- `references/agent-guidance.md` — short summary suitable for appending to a project's agent-instruction file.
- `references/isaqb-arc42-cheatsheet.md` — one-page summary of arc42 sections, iSAQB views, and the quality-scenario shape. Read when you need a refresher on the framework itself.

## Provenance

The eight evidence templates in `templates/` and the five guidance documents in `references/` (other than `isaqb-arc42-cheatsheet.md`) are derived from [spec-kit-preset-isaqb-architecture-governance v0.1.0](https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance) (MIT, © Thorsten Hindermann).

- **Byte-identical to upstream**: `architecture-vision-template.md`, `quality-scenarios-template.md`, `architecture-decision-template.md`, `architecture-risks-template.md`, plus all five `references/` guidance docs (renamed from their original `*-addendum.md` form to neutral names but content unchanged).
- **Modified**: `context-view-template.md`, `building-block-view-template.md`, `runtime-view-template.md`, `deployment-view-template.md` — each gained a `## Diagram` section at the top with a Mermaid C4 placeholder so the visual artefact lives next to the iSAQB tables. All other content unchanged.

The skill wrapper, workflow narrative, and `isaqb-arc42-cheatsheet.md` are additions.
