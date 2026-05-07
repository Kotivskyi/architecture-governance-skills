---
title: The Delivery Framework
parent: "[System Design Wiki](../README.md)"
---

# 🧭 The Delivery Framework

The 4-stage track for any 35–45 minute system design discussion. Skipping stages produces "spaghetti design" — technically dense but unfollowable.

## Why a framework

System design interviews are open-ended by construction. "The reason many candidates fail to make progress is due to a lack of structure in their approach." A framework forces three things interviewers grade on:

- **Strategic prioritization** — surface the 2–3 things that actually matter, defer the rest.
- **Linear progression** — requirements feed entities feed APIs feed HLD feed deep dives. Skipping ahead guarantees rework.
- **A finished, working system** — "the easiest way to sabotage your chances of getting an offer is to fail to deliver a working system."

## The stages

| Stage | Time | Optional? |
|---|---|---|
| [Requirements](01-requirements.md) | ~5 min | No |
| [Core Entities](02-core-entities.md) | ~2 min | No |
| [API / System Interface](03-api-design.md) | ~5 min | No |
| [Data Flow](04-data-flow.md) | ~5 min | Yes — only for data-processing systems |
| [High-Level Design](05-high-level-design.md) | ~10–15 min | No |
| [Deep Dives](06-deep-dives.md) | ~10 min | No |

## Companion pages

- [how-to-prepare](how-to-prepare.md) — phased prep plan and mock-interview hygiene
- [strong-vs-weak-signals](strong-vs-weak-signals.md) — what interviewers actually score
- [pitfalls](pitfalls.md) — anti-patterns when applying the framework

## See also

- [🧠 Core Concepts](../concepts/README.md) — what to study during prep
- [🧩 Patterns](../patterns/README.md) — recognized shapes you'll deploy in HLD/Deep Dives
- [Decision flow cheat-sheet](../reference/decision-flow.md)
