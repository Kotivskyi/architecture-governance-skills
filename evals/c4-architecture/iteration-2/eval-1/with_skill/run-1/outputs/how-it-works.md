# `gh-cleanup` — How it works (README section)

## Recommendation: one diagram, Level 1 only

For a small single-binary CLI like `gh-cleanup`, include **one C4 System Context diagram** in the "How it works" section. Skip every other C4 level. A short bulleted flow next to the diagram does more than a second picture would.

Rationale (proportionality):

- **Context (Level 1) — include.** Readers of a README want to know, in five seconds, "what does this thing talk to and what does it do to my stuff?" The Context diagram answers that: you, the CLI, the GitHub API, your local terminal. Worth the ~10 lines of Mermaid.
- **Container (Level 2) — skip.** A single Go/Python/Node binary with no database, no server, no queue, no auxiliary process *is* one container. A Container diagram would just redraw the Context diagram with one extra rectangle around the CLI and add zero information. The skill notes Container is "always required" only for non-trivial systems; this isn't one.
- **Component (Level 3) — skip.** "Only if it adds value." A README is the wrong audience for internals (`RepoLister`, `ActivityFilter`, `Archiver`). If contributors need that, put it in `CONTRIBUTING.md` or `docs/`, not the user-facing README.
- **Deployment (Level 4) — skip.** It runs on the user's laptop. There is no infrastructure to draw.
- **Dynamic (request flow) — skip.** The flow is linear and trivially described in three bullets. A C4Dynamic diagram with three numbered arrows is heavier than the prose it replaces. Use the bullets.

## What to put in the README

### Diagram: System Context

```mermaid
C4Context
  title System Context - gh-cleanup

  Person(user, "Developer", "Wants to archive stale GitHub repos")
  System(cli, "gh-cleanup", "CLI that lists repos, filters by inactivity, and archives on confirmation")
  System_Ext(github, "GitHub REST API", "Source of truth for repos, last-push time, and archive state")
  System_Ext(terminal, "Terminal", "Reads token from env, prompts for confirmation")

  Rel(user, cli, "Runs with --months N")
  Rel(cli, terminal, "Prompts and reads input", "stdin/stdout")
  Rel(cli, github, "Lists repos, archives selected", "HTTPS / REST")
  Rel(github, user, "Owns the repos being archived")
```

### Accompanying prose (keep it tight)

> `gh-cleanup` is a single command-line tool. Given your GitHub token (read from `$GITHUB_TOKEN`) and a threshold `--months N`, it:
>
> 1. Calls the GitHub REST API to list repos you own.
> 2. Filters to those whose last push is older than N months.
> 3. Prints the list, asks for confirmation, and (on `y`) archives each via the GitHub API.
>
> It stores nothing locally. The only state lives in GitHub.

That paragraph plus the diagram is the entire "How it works" section. Don't pad it.

## What to skip — quick reference

| C4 level | Include? | Why |
|---|---|---|
| Context | Yes | Sets the boundary in one glance — the only diagram a README user needs. |
| Container | No | One binary, no sidecars, no DB. Adds a box, adds no insight. |
| Component | No | Internals belong in contributor docs, not the README. |
| Deployment | No | Runs locally; no infra. |
| Dynamic | No | Three sequential steps — bullets beat a diagram. |

## When you *would* add more

Add a Container diagram only if `gh-cleanup` grows a second moving part: a local cache (SQLite), a daemon mode, a config server, or a webhook receiver. Add a Dynamic diagram only if the flow gains branches worth tracing (e.g., pagination + rate-limit backoff + retry with conditional requests). Until then, one Context diagram is the right amount of architecture documentation for this tool.
