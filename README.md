# ai-harness

A reusable **Claude Code plugin marketplace** of workflow skills you can install in
any project. Each skill is its own installable plugin, organized into groups
(`category`):

**`dev` group**

- `plan`
- `execute`
- `commit`
- `push`
- `create-global-rules`

**`deploy` group**

- `deploy`

> There are no versions — every commit brings you to the latest version.
>
> All skills are currently empty scaffolds (frontmatter only). Fill in each
> `SKILL.md` body with instructions when you're ready.

## Structure

```
ai-harness/
├── .claude-plugin/
│   └── marketplace.json              # marketplace registry (groups via `category`)
└── plugins/
    ├── plan/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/plan/SKILL.md
    ├── execute/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/execute/SKILL.md
    ├── commit/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/commit/SKILL.md
    ├── push/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/push/SKILL.md
    ├── create-global-rules/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/create-global-rules/SKILL.md
    └── deploy/
        ├── .claude-plugin/plugin.json
        └── skills/deploy/SKILL.md
```

## Install

Add the marketplace in Claude Code, then install the skills you want:

```
/plugin marketplace add <path-or-git-url-to-this-repo>
/plugin install plan@ai-harness
/plugin install execute@ai-harness
/plugin install commit@ai-harness
/plugin install push@ai-harness
/plugin install create-global-rules@ai-harness
/plugin install deploy@ai-harness
```

## Editing a skill

Each skill lives in `plugins/<name>/skills/<name>/SKILL.md`. Update the
`description` frontmatter (so Claude knows when to trigger it) and add the
instructions in the body. To change a skill's group, edit its `category` in
`.claude-plugin/marketplace.json`.
