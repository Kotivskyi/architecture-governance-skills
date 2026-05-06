# architecture-governance-skills

Four composable architecture skills for [Claude Code](https://docs.claude.com/en/docs/claude-code).

| Skill | What it does | Default location |
|---|---|---|
| **isaqb-architecture-governance** | iSAQB/CPSA-F + arc42: architecture vision, context/building-block/runtime/deployment views, quality-attribute scenarios, ADRs, risks register | `docs/architecture/` |
| **secure-architecture-governance** | Secure architecture: STRIDE+CIA threat models with CAPEC references, S-ADRs with compliance evidence (NIST SSDF, OWASP ASVS, SBOM/VEX/SLSA, EU CRA, ISO 27001), arc42 §8, NIST SP 800-207 Zero Trust, OWASP SAMM | `docs/security/` |
| **c4-architecture** | C4 model diagrams in Mermaid syntax — Context, Container, Component, Dynamic, Deployment | embedded in iSAQB views when loaded together; otherwise `docs/architecture/diagrams/` |
| **system-design** | HelloInterview "System Design in a Hurry" framework as a working skill — Requirements → Core Entities → API → Data Flow → High-Level Design → Deep Dives, plus a 49-page bundled reference corpus | none prescribed (it's a thinking tool) |

Designed to **compose**. Each skill's `SKILL.md` has a "Composition" section that defines how outputs are routed when other skills are loaded — no duplicate files, no conflicting locations.

## Install

Add the marketplace once:

```
/plugin marketplace add <owner>/<repo>
```

Then install whichever skills you want — they work independently, but compose when used together:

```
/plugin install isaqb-architecture-governance@architecture-governance-skills
/plugin install secure-architecture-governance@architecture-governance-skills
/plugin install c4-architecture@architecture-governance-skills
/plugin install system-design@architecture-governance-skills
```

Or install everything at once:

```
/plugin install architecture-governance-skills
```

## When to use each

- **Just designing something?** → `system-design`. Walk the framework, pick infra, name trade-offs. No filing required.
- **Documenting a real system long-term?** → `isaqb-architecture-governance` is the spine. Add `c4-architecture` for diagrams.
- **Security-relevant change** (trust boundary, auth/authz, supply chain, compliance)? → `secure-architecture-governance` *in addition to* iSAQB. They route to separate folders (`docs/architecture/` vs `docs/security/`) and use different ID conventions (`ADR-NNNN` vs `S-ADR-NNN`, `QS-NNN` vs `S-NN`) to prevent collision.
- **All four together?** → see each skill's "Composition" section. Short version: system-design's framework outputs feed iSAQB views; C4 diagrams embed *inside* iSAQB view files (no parallel folder); security-driven decisions become S-ADRs in `docs/security/adr/`; everything else goes through iSAQB.

## ADR routing — the one rule that's easy to get wrong

Decisions whose **load-bearing reason is security** (threat-model finding, trust-boundary change, auth/authz model, compliance gap) → S-ADR under `docs/security/adr/S-ADR-NNN-*.md`.

Everything else, **including dual-impact decisions where security is touched but isn't the driver** → general ADR under `docs/architecture/adr/NNNN-*.md`. Capture security implications inline in the Consequences section; cross-reference the threat model from the Links section. Don't create two ADRs for the same decision unless the security analysis is heavy enough to dominate (multi-framework compliance mapping, full STRIDE walk, NIST 800-207 tenets).

## Why these four together

These skills enforce **format discipline**, not novel content. A competent practitioner can produce architecture documentation without them; what the skills add is the *recognisable shape* that reviewers, auditors, and downstream readers expect — arc42 section names, iSAQB scenario IDs, STRIDE×CIA matrices, C4 Mermaid blocks, the HelloInterview decision-flow ladders. The shape is what makes the documentation useful months and years later, by people who weren't in the room when it was written.

The four cover distinct surfaces and were tested for consistency end-to-end (cross-skill audit + a stress-test where one agent ran all four on a single multi-domain task without conflicts).

## Provenance

- **isaqb-architecture-governance** templates and guidance documents are derived from [`spec-kit-preset-isaqb-architecture-governance`](https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance) v0.1.0 by Thorsten Hindermann (MIT). Four of the eight evidence templates were modified to add a `## Diagram` placeholder for C4 composition; the rest are byte-identical to upstream.
- **secure-architecture-governance** templates and guidance documents are derived from [`spec-kit-preset-architecture-governance`](https://github.com/hindermath/spec-kit-preset-architecture-governance) v0.2.0 by Thorsten Hindermann (MIT). Templates byte-identical to upstream; addendums renamed to neutral filenames suitable for standalone use.
- **system-design** is distilled from [HelloInterview's "System Design in a Hurry"](https://www.hellointerview.com/learn/system-design/) curriculum.
- **c4-architecture** uses [Simon Brown's C4 model](https://c4model.com/) via Mermaid syntax.

The skill wrappers, workflow narratives, composition rules, ADR-routing logic, and the cross-skill consistency design are original to this marketplace.

## Layout

```
architecture-governance-skills/
├── .claude-plugin/marketplace.json
├── plugins/
│   ├── isaqb-architecture-governance/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/isaqb-architecture-governance/
│   │       ├── SKILL.md
│   │       ├── LICENSE
│   │       ├── templates/   (8 arc42-shape evidence templates)
│   │       └── references/  (6 guidance docs incl. cheatsheet)
│   ├── secure-architecture-governance/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/secure-architecture-governance/
│   │       ├── SKILL.md
│   │       ├── LICENSE
│   │       ├── templates/   (6 evidence templates: threat model, S-ADR, arc42 §8, security quality scenarios, Zero Trust, SAMM)
│   │       └── references/  (6 guidance docs incl. cheatsheet)
│   ├── c4-architecture/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/c4-architecture/
│   │       ├── SKILL.md
│   │       └── references/  (syntax, common mistakes, advanced patterns)
│   └── system-design/
│       ├── .claude-plugin/plugin.json
│       └── skills/system-design/
│           ├── SKILL.md
│           └── references/  (49 pages: framework, concepts, patterns, technologies, worked examples, numbers-to-know)
└── README.md
```

## License

MIT — same as the upstream presets that the iSAQB and secure-architecture skills derive from. See each plugin's `LICENSE` file.

## Contributing

Issues and PRs welcome. The skills are designed for iteration; the [cross-skill audit](./CROSS_SKILL_AUDIT.md) names specific watch-items where rules may need to flip in practice.
