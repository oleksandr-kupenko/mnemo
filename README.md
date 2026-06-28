# Mnemo

Portable persistent-memory templates for [Claude Code](https://claude.com/claude-code).

Named after **Mnemosyne**, the Greek goddess of memory. Mnemo gives an agent a
simple, file-based project memory: a record of what was built (`dev-log/`) and
what's planned for later (`plans/`). All paths are **relative to the project
root**, so the same templates drop into any project unchanged.

## What's inside

```
commands/                  # global slash commands (manual triggers)
  create-dev-log.md        #   /create-dev-log  → save knowledge to dev-log/
  read-dev-log.md          #   /read-dev-log    → load dev-log/ into context
  create-plan.md           #   /create-plan     → write a plan to plans/
skills/
  project-memory/SKILL.md  # local skill (auto): read before work, offer save at end
```

Two ways to use the same idea:

- **Commands** — explicit, on-demand. Install globally, available everywhere.
- **Skill** — proactive. Reads `dev-log/index.md` before non-trivial work and
  offers to persist new knowledge / leftover work near the end of a session.

Use one or the other, or both (commands = manual, skill = automatic).

## The memory model

Both live at the **project root**:

- `dev-log/` — wiki-style, one file per topic, indexed by `dev-log/index.md`.
  Knowledge of *what was built and why*.
- `plans/` — chronological `YYYY-MM-DD-HHMM-<slug>.md` files. *Future / unfinished work.*

Memory is **local to each project on purpose** — not every folder wants it. If
`dev-log/index.md` doesn't exist, the project simply has no memory yet.

## Install

**Global commands** (available in all projects):

```bash
cp commands/*.md ~/.claude/commands/
```

**Local skill** (per project that should have auto-memory):

```bash
mkdir -p <project>/.claude/skills
cp -r skills/project-memory <project>/.claude/skills/
```

Then in that project: `/create-plan`, `/create-dev-log`, `/read-dev-log`, or just
let the skill act automatically.

## License

MIT
