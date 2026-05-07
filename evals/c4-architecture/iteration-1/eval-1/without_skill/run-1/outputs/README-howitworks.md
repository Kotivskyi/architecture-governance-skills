# How it works (suggested README section for `gh-cleanup`)

## Recommendation: include exactly one diagram

`gh-cleanup` is a small, single-process CLI that talks to one external service (the GitHub API). For a tool this small, a full architecture deck is overkill — readers of a CLI README want to know "what does it do, and is it safe to run on my account?" not "what are your bounded contexts?"

Include **one simple flow diagram** that shows the four moving parts: user, CLI, GitHub API, and the local config/cache file. Skip everything else.

---

## The diagram to include

A linear sequence/flow diagram. Mermaid is the right choice because GitHub renders it natively in README files — no image hosting, no SVG checked in, and it stays diff-able.

```mermaid
flowchart LR
    U([You]) -->|gh-cleanup --months 6| CLI[gh-cleanup CLI]
    CLI <-->|read/write token + cache| CFG[(~/.config/gh-cleanup)]
    CLI -->|GET /user/repos| GH[GitHub REST API]
    GH -->|repo list + pushed_at| CLI
    CLI -->|"Archive 'foo-bar'? [y/N]"| U
    U -->|y| CLI
    CLI -->|PATCH /repos/:owner/:repo archived=true| GH
```

That's it. In ~10 lines a reader sees:

- the entry point (CLI invocation with the `--months` flag),
- the one external dependency (GitHub REST),
- where state lives (local config/cache, not a database),
- the interactive confirm step (so it's clear nothing is auto-destructive),
- the actual mutating call (`PATCH … archived=true`).

---

## Optional second diagram (only if you want it)

If — and only if — your "How it works" section already runs long and you want to break it up visually, a tiny state diagram for a single repo is the one other thing that earns its keep, because "what happens to a repo" is the user's actual mental model:

```mermaid
stateDiagram-v2
    [*] --> Fetched
    Fetched --> Skipped: pushed_at < N months ago
    Fetched --> Candidate: pushed_at >= N months ago
    Candidate --> Archived: user confirms (y)
    Candidate --> Skipped: user declines (n) or --dry-run
    Archived --> [*]
    Skipped --> [*]
```

I'd lean toward **not** including this one. The flow diagram above already implies it, and two diagrams in a small CLI README starts to feel like architecture cosplay. Add it only if user testing shows people are confused about the dry-run vs. confirm vs. archive distinction.

---

## What to skip, and why

| Diagram type | Skip? | Why |
|---|---|---|
| **C4 System Context** | Skip | One actor, one external system. The flow diagram already conveys this; a Context diagram would just be the same boxes with more ceremony. |
| **C4 Container** | Skip | There is one container — the CLI binary. A diagram of one box is not a diagram. |
| **C4 Component** | Skip | Internal modules (auth, repo-lister, archiver, prompt) are obvious from the source tree and don't benefit from a picture. If a contributor needs them, put a one-line module list in `CONTRIBUTING.md`, not the README. |
| **Deployment diagram** | Skip | It runs on the user's laptop. "Install with `brew install` / `go install` / `npm i -g`" is the deployment story; a diagram adds nothing. |
| **Sequence diagram (full)** | Skip | The flow diagram is already a sequence in disguise. A formal `sequenceDiagram` with lifelines is heavier syntax for the same information. |
| **ER / data model** | Skip | No persistent data model worth drawing — just a token and an optional response cache. Document the config file's shape in prose or a code block. |
| **Class diagram** | Skip | Always skip in a README. If your code needs one to be understood, that's a code-organization problem, not a documentation problem. |

---

## Rule of thumb being applied here

Diagram budget should scale with: (number of processes) × (number of external systems) × (audience breadth).

For `gh-cleanup` that's roughly `1 × 1 × (end-users only)` = **one diagram**. A README is not a design doc; the goal is to let someone decide in 30 seconds whether to `brew install` it. One picture of the request flow does that. More pictures actively hurt by signaling "this is more complicated than it is."

If `gh-cleanup` later grows a daemon mode, a web dashboard, or starts touching multiple Git providers, revisit — at that point a C4 Context diagram starts to pay for itself.
