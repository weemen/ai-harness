---
name: commit
description: Create a git commit safely — only when tests, linting, and formatting are green, after syncing with the latest main/master, reviewing the working tree, staging the right files, and writing a multi-line commit message. Use when the user asks to commit changes.
---

# commit

Commit changes in a disciplined, repeatable sequence. Perform the steps **in order** and do not skip any of them.

## Step 1 — Green gate (blocking)

- **You cannot commit if testing, linting, and formatting are not green.**
- Run the project's tests, linter, and formatter. If any of them fail, stop and fix the issues first.
- Only proceed to the next step once all three are green.

## Step 2 — Sync with main/master

- Before committing, always make sure you are up to date with the `main`/`master` branch.
- If you are not up to date, update first (e.g. pull/rebase) so that any merge conflicts surface and are resolved now rather than later.

## Step 3 — Review current state

Inspect what you are about to commit:

```bash
git status
git diff HEAD
git diff HEAD -- <files>   # only if specific files were given
```

**Stage files:**

- Specific files provided → `git add <files>`
- Otherwise → `git add .`

## Step 4 — Commit (multi-line format)

Every commit is a multi-line commit. Follow this format:

```
Implemented feature: new base application
---
Description:
- added base application
- added configuration for application
```

Include a co-author trailer when appropriate:

```
Co-authored-by: Junie <weemen@leonweemen.nl>
```
