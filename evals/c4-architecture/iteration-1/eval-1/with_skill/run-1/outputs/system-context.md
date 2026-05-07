# System Context — `gh-cleanup`

Drop this directly into the "How it works" section of the README. It frames
the tool, its user, and its one external dependency in a single picture.

```mermaid
C4Context
  title System Context - gh-cleanup

  Person(user, "Developer", "Wants to archive stale GitHub repos")
  System(ghCleanup, "gh-cleanup", "CLI that lists repos, finds inactive ones, and archives them on confirmation")
  System_Ext(github, "GitHub", "Hosts repositories and exposes the REST/GraphQL API")

  Rel(user, ghCleanup, "Runs from terminal", "stdin/stdout, TTY prompts")
  Rel(ghCleanup, github, "Lists repos and archives them", "HTTPS, token auth")
```

## What the diagram tells a reader

- **One actor**: the developer running the CLI on their own machine.
- **One external system**: GitHub. That is the entire trust and network
  boundary the tool crosses.
- **Two relationships**, both labeled with their transport so the reader sees
  the auth model (token over HTTPS) and the interaction model (interactive
  TTY) without having to read the code.

## Why this is enough

Anything else a Context-level diagram could show — a config file, a cache, a
log file — is incidental to the user's mental model. The diagram answers the
two questions a README reader actually has:

1. What does this tool talk to?  (GitHub.)
2. What does it need from me?     (A terminal session and, implicitly, a token.)
