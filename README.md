# Mnemo

Portable persistent-memory templates for coding agents. Named after
**Mnemosyne**, the Greek goddess of memory.

Mnemo gives an agent a simple, file-based project memory: a record of what was
built (`dev-log/`) and what's planned for later (`plans/`). All paths are
**relative to the project root**, so the same templates drop into any project
unchanged.

Currently supports:

| Agent | Manual triggers | Proactive skill |
|-------|-----------------|-----------------|
| [Claude Code](https://claude.com/claude-code) | `claude/commands/` | `claude/skills/project-memory/` |
| [opencode](https://opencode.ai) | `opencode/command/` | `opencode/skills/project-memory/` |
| [Cursor](https://cursor.com) | `cursor/skills/*` (command-skills) | `cursor/skills/project-memory/` |

## What's inside

```
claude/
  commands/                          # Claude Code slash commands
    create-dev-log.md                #   /create-dev-log  → save knowledge to dev-log/
    read-dev-log.md                  #   /read-dev-log    → load dev-log/ into context
    create-plan.md                   #   /create-plan     → write a plan to plans/
  skills/
    project-memory/SKILL.md          # Claude Code skill (auto): read before work, offer save at end

opencode/
  command/                           # opencode commands (template body + $ARGUMENTS)
    create-dev-log.md
    read-dev-log.md
    create-plan.md
  skills/
    project-memory/SKILL.md          # opencode skill (auto): same proactive memory

cursor/
  skills/
    create-dev-log/SKILL.md          # command-skill (/create-dev-log)
    create-plan/SKILL.md             # command-skill (/create-plan)
    read-dev-log/SKILL.md            # command-skill (/read-dev-log)
    project-memory/SKILL.md          # auto skill (proactive memory)
```

Two ways to use the same idea:

- **Manual triggers** — explicit, on-demand. The user invokes them to save or
  load memory.
- **Proactive skill** — reads `dev-log/index.md` before non-trivial work and
  offers to persist new knowledge / leftover work near the end of a session.

Use one or the other, or both.

## The memory model

Both live at the **project root**:

- `dev-log/` — wiki-style, one file per topic, indexed by `dev-log/index.md`.
  Knowledge of *what was built and why*.
- `plans/` — chronological `YYYY-MM-DD-HHMM-<slug>.md` files. *Future / unfinished work.*

Memory is **local to each project on purpose** — not every folder wants it. If
`dev-log/index.md` doesn't exist, the project simply has no memory yet.

## Install

### Claude Code

**Global commands** (available in all projects):

```bash
cp claude/commands/*.md ~/.claude/commands/
```

**Local skill** (per project that should have auto-memory):

```bash
mkdir -p <project>/.claude/skills
cp -r claude/skills/project-memory <project>/.claude/skills/
```

Then in that project: `/create-plan`, `/create-dev-log`, `/read-dev-log`, or just
let the skill act automatically.

### opencode

**Global commands** (available in all projects):

```bash
mkdir -p ~/.config/opencode/command
cp opencode/command/*.md ~/.config/opencode/command/
```

**Global skill** (proactive memory in every project):

```bash
mkdir -p ~/.config/opencode/skills
cp -r opencode/skills/project-memory ~/.config/opencode/skills/
```

> **Note:** opencode loads config once at startup. After installing, **restart
> opencode** for new commands/skills to take effect.

Then in any project: `/create-plan`, `/create-dev-log`, `/read-dev-log`, or let
the skill act automatically.

### Cursor

Cursor has no separate "commands" concept — **skills fill both roles**. A skill
with `disable-model-invocation: true` only activates on explicit invocation
(`/create-dev-log`, like a slash command); a skill without it auto-loads from
context (the proactive `project-memory`).

**Global skills** (personal, available across all projects):

```bash
cp -r cursor/skills/* ~/.cursor/skills/
```

> **Important:** install to `~/.cursor/skills/`. Never write to
> `~/.cursor/skills-cursor/` — that directory is reserved for Cursor's built-in
> skills and is managed automatically.

Then in any project: `/create-dev-log`, `/create-plan`, `/read-dev-log`, or let
`project-memory` act automatically. Restart Cursor if skills don't appear.

## How each agent maps to the same idea

| Concept | Claude Code | opencode | Cursor |
|---------|-------------|----------|--------|
| Manual trigger | `~/.claude/commands/*.md` | `~/.config/opencode/command/*.md` | skill w/ `disable-model-invocation: true` |
| Proactive skill | `<project>/.claude/skills/` | `~/.config/opencode/skills/` | `~/.cursor/skills/` |
| Args to command | — | `$ARGUMENTS` | text after the `/` invocation |

The `project-memory` skill content is identical across all three agents — only
the install location and frontmatter conventions differ.

## License

MIT
