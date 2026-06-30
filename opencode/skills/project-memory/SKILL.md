---
name: project-memory
description: >-
  Shared persistent memory for THIS project — past knowledge in dev-log/ and
  future plans in plans/. Use this skill (1) BEFORE planning or implementing
  anything non-trivial, to load relevant prior knowledge from dev-log/index.md
  if it exists; (2) when the user says "save dev log", "create plan", "remember
  this", "запиши dev log", "сохрани в память", "создай план"; (3) near the END
  of a session, to offer saving new knowledge to dev-log/ and any unfinished
  future work to plans/. Paths are relative to the current project root, so
  the skill is portable across projects. Only meaningful in projects that
  already have (or want) a dev-log/ or plans/ folder.
---

# project-memory

Shared, persistent memory for the **current project**. Two folders, both at the
**project root**, both relative (portable across projects):

- `dev-log/` — knowledge of what was built (wiki-style, one file per topic)
- `plans/` — plans for future / unfinished work (chronological files)

This memory is **local to the project on purpose**: not every folder where the
agent runs has memory. Treat `dev-log/index.md` as the entry point — if it
doesn't exist, this project has no dev-log yet (don't force one unless asked).

---

## When to act

### 1. Before planning / implementing (READ)

At the start of non-trivial work:

1. Check if `dev-log/index.md` exists. If not → skip silently, proceed normally.
2. If it exists → read it, find entries relevant to the current topic
   (component, feature, bug area). If user named a topic, match it; else read
   the last 3 entries.
3. Read matched files in full. Internalize — do **not** dump a summary.
4. Continue the task with that context loaded.

Also glance at `plans/` if the task may already have a written plan.

### 2. On explicit request (WRITE)

User asks to save knowledge → **dev-log** (section below).
User asks to save future/plan work → **plans** (section below).

### 3. Near end of session (OFFER)

If meaningful new knowledge or unfinished work emerged, proactively offer:

- "Save what we learned to `dev-log/`?" → if yes, write a dev-log entry.
- "Anything left for later — write a plan in `plans/`?" → if yes, write a plan.

Offer, don't force. Skip if nothing worth persisting.

---

## dev-log — knowledge of what was built

Think wiki page, not log entry — **one file per topic**.

### Steps before writing

1. `mkdir -p dev-log`
2. Read `dev-log/index.md` (create with `# Dev Log Index` header if missing).
3. **Create or update?** Scan index for an entry on the same topic.
   - Match → read that file → merge new knowledge (update sections, append
     bullets, rewrite stale parts). Keep its filename.
   - No match → new file `dev-log/<slug>.md` (2-4 words kebab-case, topic-based,
     no date prefix). E.g. `auth-store.md`, `secondary-sidebar.md`.

### File structure

```markdown
# <Topic Title>

## Overview
<What this feature/component/area does. 2-4 sentences max.>

## Key files
- `path/to/file` — role

## How it works
<Architecture, data flow, key decisions. Inputs/outputs if relevant.>

## Problems & solutions
<Problem → cause → fix. Only non-obvious. Add, don't remove old ones.>

## Open questions / TODOs
<Unresolved items. Remove when resolved.>
```

Rules: omit empty sections; no dates in content (index holds history); code
snippets only for non-obvious patterns; on update merge — don't duplicate.

### Index format

`dev-log/index.md`, one line per file:
```
- [Title](./slug.md) — 1-2 sentence description
```
On update, refresh description if it changed.

---

## plans — future / unfinished work

### Output

`plans/YYYY-MM-DD-HHMM-<slug>.md`
- `YYYY-MM-DD-HHMM` = current date + time (24h, no colon)
- `<slug>` = 2-4 words kebab-case
- Sort chronologically by name — no index needed

### Steps before writing

1. `mkdir -p plans`

### Plan file structure

```markdown
# Plan — <Date Time> — <Title>

## Goal
<1-3 sentences: what we're building/fixing and why.>

## Scope
<What's in. What's explicitly out.>

## Steps
1. <step>
2. <step>

## Key files / affected areas
- `path/to/file` — why it's involved

## Open questions / risks
<Unknowns, decisions to make, potential blockers.>
```

Rules: omit empty sections; steps actionable and ordered; be specific about
files when known.
