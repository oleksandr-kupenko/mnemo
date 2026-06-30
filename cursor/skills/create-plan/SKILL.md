---
name: create-plan
description: >-
  Create a plan document for upcoming work in plans/. Invoke explicitly with
  /create-plan when the user says "create plan", "создай план", or wants to
  record future / unfinished work. Paths are relative to the current project
  root.
disable-model-invocation: true
---

# create-plan

Create a plan document for upcoming work.

All paths are relative to the **current project root**: `plans/`.

Plan topic: any text the user typed after `/create-plan`.

## Output

**File:** `plans/YYYY-MM-DD-HHMM-<slug>.md`
- `YYYY-MM-DD-HHMM` = current date + time (24h, no colon)
- `<slug>` = 2-4 words kebab-case describing what is being planned
- Files sort chronologically by name automatically — no index needed

## Steps before writing

1. Run `mkdir -p plans` to ensure the directory exists.

## Plan file structure

```markdown
# Plan — <Date Time> — <Title>

## Goal
<1-3 sentences: what we're building/fixing and why.>

## Scope
<What's in. What's explicitly out.>

## Steps
1. <step>
2. <step>
...

## Key files / affected areas
- `path/to/file` — why it's involved

## Open questions / risks
<Unknowns, decisions to make, potential blockers.>
```

Rules:
- Omit empty sections entirely.
- Steps should be actionable and ordered.
- Be specific about files when known.
- "Open questions" = things to decide before or during implementation.
