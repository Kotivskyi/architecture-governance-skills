# Optional: "How it works" Flow — `gh-cleanup`

Use this **instead of** a bulleted "How it works" list, not in addition to it.
It is a C4 Dynamic diagram (numbered request flow) that walks through the
single happy-path execution of the CLI.

```mermaid
C4Dynamic
  title How gh-cleanup works - one run

  Person(user, "Developer", "Runs the CLI")
  System_Ext(github, "GitHub API", "REST/GraphQL")
  Container(cli, "gh-cleanup", "CLI binary", "Lists, filters, prompts, archives")

  Rel(user, cli, "1. Invokes with --months N", "shell")
  Rel(cli, github, "2. Lists repos for the authenticated user", "GET /user/repos, HTTPS")
  Rel(cli, cli, "3. Filters repos where pushed_at is older than N months")
  Rel(cli, user, "4. Prompts to archive each candidate", "TTY: y/N")
  Rel(cli, github, "5. Archives confirmed repos", "PATCH /repos/{owner}/{repo} archived=true")
  Rel(cli, user, "6. Prints summary of what was archived and skipped", "stdout")
```

## When to include this

Include it if any of the following are true:

- Your "How it works" section would otherwise be more than ~5 bullets.
- You want to make the **interactive confirmation step (4)** visually
  prominent, because users care that this tool will not silently mutate their
  account.
- You expect non-developer readers (e.g. it gets shared on Hacker News) who
  benefit from seeing the request shape.

## When to skip it

Skip it if your "How it works" is already a tight 3-bullet list. Two diagrams
in a small README is more friction than information. The Context diagram alone
plus a short prose paragraph is the minimal-and-sufficient version.

## Note on syntax

Mermaid's `C4Dynamic` renders the relationships in numeric order based on the
prefix you put in each label (`1.`, `2.`, ...). The self-loop on step 3
(`Rel(cli, cli, ...)`) is the conventional way to show internal work that is
not a network call.
