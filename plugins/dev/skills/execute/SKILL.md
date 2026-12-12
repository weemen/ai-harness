---
name: execute
description: Execute planned work end to end — run the plan file if one exists, always write tests, ensure linting and formatting are green, then hand off to a code reviewer agent. Use when the user asks to execute, implement, or carry out a plan.
---

# execute

Execute the work in a disciplined, repeatable sequence. Perform the steps **in order** and do not skip any of them.

## Step 1 — Execute the plan

- If a plan file exists, execute the planned file: follow its steps exactly, in order, and implement everything it specifies.
- If no plan file exists, proceed with the task as described by the user.

## Step 2 — Write tests

- **Always, without exception, write tests** for the work produced in Step 1.
- Cover the core paths plus relevant edge cases and failure modes.

## Step 3 — Linting and formatting

- **Always make sure that linting is green.** Run the project's linter and fix every reported issue.
- **Always make sure that formatting is green.** Run the project's formatter and ensure the code is fully formatted.

## Step 4 — Code review handoff
- Invoke the `code-reviewer` subagent with the current git diff and changed files.
- Wait for the structured review report.
- Resolve any blocking, critical, or high-severity issues reported by the reviewer.
- If you have questions always ask the user for clarification.
