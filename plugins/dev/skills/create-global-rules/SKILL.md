---
name: create-global-rules
description: Create or update the project-wide global rules file (AGENTS.md) — rules that apply to all files regardless of location. Audit against the required build-pipeline linter sections, add any missing, and write to the project root with explicit user approval. Use when the user asks to create or update global rules / AGENTS.md.
---

# create-global-rules

Creates global rules for the project — rules that apply to all files regardless
of location. Global rules are stored in **`AGENTS.md`** (the source of truth).

> **Writes the source of truth.** Requires explicit user approval.

## Context

Role: Expert Software Engineer. Global rules apply to every line of code in the
project and live in `AGENTS.md`.

## Process

- **If `AGENTS.md` does not exist:** create it in the project root, basing the rules
  on the code in the project. If the project is empty, ask for the tech stack first,
  then generate the rules.
- **If `AGENTS.md` already exists:** do not overwrite it wholesale. Audit it against
  the required sections below, add any that are missing, and update in place — with
  explicit user approval — without clobbering existing rules or duplicating content.
- Either way, the finished file **must contain every required section below** so the
  org build-pipeline linter passes.

### Required sections (build-pipeline linter)

The org build pipeline lints `AGENTS.md` and **fails the build** unless all of these
headings are present. Use these exact heading names — the linter matches on them —
and fill each with the project's real values:

- **`## Reading list (session boot order)`** — the files to read on boot, in order
  (e.g. `README.md`, then this file, then task-specific docs).
- **`## Domain context`** — one paragraph: what the service is for, its one job, and
  the upstreams/downstreams it talks to — enough that an agent knows what it must not
  break.
- **`## Conventions`** — at minimum:
    - **Language / version** (e.g. `Go 1.22`, `TypeScript 5.x`, `Scala 3 / JDK 21`).
    - **Commands:** test → … · lint → … · build → …
    - **Layout:** where each kind of code lives (handlers/entities, models, migrations).
    - Use the project's logging library, **not** stdout.
    - Match existing style; do not reformat files you aren't changing.
    - **Commits / PR titles:** `<JIRA-ID>: summary`, matching the org PR-title check.
- **`## Constraints — the hard "never do this"`** — hard prohibitions, e.g.: never run
  `DROP`/`TRUNCATE`/`DELETE`/`rm -rf`/`git push --force`/`git reset --hard` without
  asking first and waiting for a yes; never modify migrations without approval; never
  bump a dependency's major version without approval; never commit to the default
  branch (branch + PR instead); never call production from tests; ask before adding a
  new dependency.
- **`## Tools`** — MCP servers are defined in `.mcp.json` and bounded by the platform
  allowlist; do not invent tools or call anything off the list. Describe each available
  connection and whether it is read-only or write-on-approval.

### Also include (recommended)

- **Project overview** and **Architecture** — how features are vertically sliced.
- **Core principles** — TYPE SAFETY, KISS, YAGNI applied to every line.
- **Documentation style** — consistent documentation for all code.
- **Logging rules** — which library, what to log, how logs are structured.
- **Testing structure** — all code needs tests; mirroring structure is critical.
- **Committable code** — see below.

Fill every required section with the project's real values, and **do not duplicate
content** — if a detail already lives in another section, point to it rather than
repeating it.

### Committable code
- All code is formatted and linted.
- All unit tests are green.
- If `unsafe`-named functions are used, or unescaping is deliberately skipped,
  explain why it is not a security risk
- Avoid abbreviations in variable names.
- Comments are short and concise.
- Comments never start with a JIRA ticket ID (e.g. not `# ASSET-1234 rename the asset`); write the comment content directly.
- For python projects:
  - Comments: Always follow PEP8 – https://peps.python.org/pep-0008/#comments
  - Never add comments in between imports, lists, dicts, tuples. If we need comments then we place them above.
  - Avoid inline comments; use them only when strictly necessary for tooling (e.g. `# type: ignore`, `# noqa`)
  - Avoid comments above statements, functions, classes unless they explain non-obvious behavior or intent.
  - Newly created python functions have docstrings.
  - Parameters of functions always have a type hint.
- Non-draft PR templates are always followed, even for draft PRs.
- If asked to describe a fix, do it in markdown in stages: the problem, the
  solution, the reasoning behind the solution.
- Commit messages are multiline: start with the JIRA ticket number, then a
  capitalized Description header with a longer description.
- Commits are squashed unless a PR is already open.

### Folder structure
- The Agents.md contains a list of all folders and subfolders in the project and with a one or two line description of their purpose.

## Constraints
- Store the file in the project root.
- It may contain examples.
- The Agents.md should be concise and easy to read — no more than 700 lines.

## Output
Create the file and report where it can be found.
