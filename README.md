# ai-harness

A reusable **Claude Code plugin marketplace** of workflow skills you can install in
any project. Plugins are organized into categories:

**`dev` plugin (`category: "dev"`)**

Skills:
- `plan`
- `execute`
- `commit`
- `push`
- `create-global-rules`

Agents:
- `code-reviewer`

**`deploy` plugin (`category: "deploy"`)**

- `deploy`

**`eventsourcing` plugin (`category: "eventsourcing"`)**

Skills:
- `prepare`
- `build`
- `validate`

> There are no versions — every commit brings you to the latest version.

## Structure

```
ai-harness/
├── .claude-plugin/
│   └── marketplace.json              # marketplace registry (groups via `category`)
└── plugins/
    ├── dev/
    │   ├── .claude-plugin/plugin.json
    │   ├── agents/
    │   │   └── code-reviewer.md
    │   ├── references/
    │   │   ├── python-code.md
    │   │   └── scala-code.md
    │   └── skills/
    │       ├── plan/SKILL.md
    │       ├── execute/SKILL.md
    │       ├── commit/SKILL.md
    │       ├── push/SKILL.md
    │       └── create-global-rules/SKILL.md
    ├── deploy/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/
    │       └── deploy/SKILL.md
    └── eventsourcing/
        ├── .claude-plugin/plugin.json
        ├── references/
        │   ├── spec_app.md
        │   └── build/
        │       ├── step1-main-app.md
        │       ├── step2-http-interface.md
        │       ├── step3-grpc-interface.md
        │       ├── step4-sdk.md
        │       └── step5-projections.md
        └── skills/
            ├── prepare/SKILL.md
            ├── build/SKILL.md
            └── validate/SKILL.md
```

## Install

Add the marketplace in Claude Code, then install the plugins:

```
/plugin marketplace add <path-or-git-url-to-this-repo>
/plugin install dev@ai-harness
/plugin install deploy@ai-harness
/plugin install eventsourcing@ai-harness
```

## Editing a skill

Skills live under `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`. Update the
`description` frontmatter (so Claude knows when to trigger it) and add or edit the
instructions in the body. To change a plugin's group, edit its `category` in
`.claude-plugin/marketplace.json`.
