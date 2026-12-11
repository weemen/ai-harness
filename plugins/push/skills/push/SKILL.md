---
name: push
description: Push the current branch and open a Draft PR when there are commits — fill in the repository's PR template (even for Draft PRs), add a structured description when asked for or when no template exists, validate GitHub Actions and mergeability when applicable, and report the PR link. Use when the user asks to push or open a pull request.
---

# push

Push the current branch and open a pull request in a disciplined, repeatable sequence. Perform the steps **in order** and do not skip any of them.

## Step 1 — Create a Draft PR if there are commits

- Push the current branch to the remote.
- **If there are commits on the current branch** (i.e. the branch is ahead of its base and there is something to push), create a **Draft PR**.
- If there are **no commits to push**, do not open a PR — say so clearly (see the last step).

## Step 2 — Fill in the PR template

- **If a PR template exists** (e.g. `.github/PULL_REQUEST_TEMPLATE.md`, `.github/pull_request_template.md`, or a non-draft template), fill it in — **even for Draft PRs**.
- **If the PR template asks for a description, OR if there is no PR template at all**, include at least the following description:

  ```
  ### The problem:
  Problem description here

  ### The solution:
  Solution description here

  ### The reasoning behind the solution:
  Reasoning behind the solution here
  ```

## Step 3 — Validate (if applicable)

- **Always validate that all the GitHub Actions are green** for the PR.
- **Always validate that the PR is mergeable.**

## Step 4 — Report

- **Report the full PR link** (newly created or existing).
- **If there is nothing to push, say so clearly.**
- **If the push fails, report the error.**
