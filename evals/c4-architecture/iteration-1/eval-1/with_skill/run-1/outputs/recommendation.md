# `gh-cleanup` README — Architecture Diagram Recommendation

## TL;DR

**Include exactly one diagram: a C4 System Context.** Optionally add a small
sequence/flow diagram if you want the "How it works" section to read visually
instead of as a bulleted list. Skip Container, Component, and Deployment
diagrams — they would be more boilerplate than insight for a tool this small.

## What this tool actually is

`gh-cleanup` is a single-process CLI:

- One executable invoked from a terminal.
- Reads a GitHub token from the environment / `gh auth`.
- Calls the GitHub REST/GraphQL API to list repos and their `pushed_at`.
- Filters by "untouched for N months".
- Prompts the user (TTY) to archive each candidate.
- Calls the GitHub API again to flip the `archived` flag.

There is no server, no database, no background worker, no deployment topology,
and no internal module graph worth drawing. That framing drives every "skip"
decision below.

## Recommended diagrams

### 1. System Context (Level 1) — RECOMMENDED, include this

This is the only diagram that pays for itself. It shows a reader-at-a-glance
that the tool sits between the human and GitHub, and that it requires a token.
That is genuinely useful information for someone deciding whether to install it.

See `system-context.md`.

### 2. Dynamic / flow diagram — OPTIONAL, include if "How it works" is prose-heavy

If your "How it works" section is currently 4-6 bullet points, a small
sequence-style flow diagram can replace them and read faster. It also makes the
interactive confirmation step explicit, which is a real safety property of the
tool worth highlighting.

See `how-it-works-flow.md`. Use it *instead of* the bullet list, not in
addition to it.

## Diagrams to skip and why

| Level | Diagram | Skip because |
| :--- | :--- | :--- |
| 2 | **Container** | There is one container — the CLI binary itself. A box with one box inside it labeled "the CLI" tells the reader nothing they didn't get from the Context diagram. |
| 3 | **Component** | Internal module structure (arg parser, GitHub client, prompt loop) is implementation detail. README readers are users and casual contributors; they will read the source if they care. The skill explicitly says: "Only create Component/Code diagrams when they genuinely add value." |
| 4 | **Deployment** | Nothing is deployed. It runs on the user's laptop. A deployment diagram of "your machine" is parody. |
| — | **Multiple Context variants** | One system, one context. |

## Proportionality check

The C4 skill's own guidance: *"Context + Container diagrams are sufficient for
most software development teams."* That guidance assumes a team-owned system
with a non-trivial runtime topology. For a single-binary CLI with one external
dependency, even Container is too much. Scaling the recommendation down to
**Context only (+ optional flow)** is the proportional answer.

A useful rule of thumb: if your Container diagram would have exactly one
container inside the system boundary, you do not need a Container diagram —
the Context diagram already conveys the same information.

## Files in this output

- `recommendation.md` — this file
- `system-context.md` — the diagram to include in the README
- `how-it-works-flow.md` — optional sequence/flow diagram for "How it works"
