---
name: create-dev-log
description: >-
  Create or update a dev-log knowledge entry from the current conversation,
  saving session knowledge to dev-log/. Invoke explicitly with /create-dev-log
  when the user says "save dev log", "remember this", "запиши dev log",
  "сохрани в память". Paths are relative to the current project root.
disable-model-invocation: true
---

# create-dev-log

Persist session knowledge. Think wiki page, not log entry — one file per topic.

All paths are relative to the **current project root**: `dev-log/`.

Optional topic: any text the user typed after `/create-dev-log`.

## Steps before writing

1. Run `mkdir -p dev-log` to ensure the directory exists.
2. Read `dev-log/index.md` (create with `# Dev Log Index` header if missing).
3. **Decide: create or update?**
   - Scan index for existing entry on same topic/feature/component.
   - If match found → read that file → merge new knowledge in (update sections, append to bullets, rewrite if needed).
   - If no match → create new file.

## File naming

**New file:** `dev-log/<slug>.md` — 2-4 words kebab-case, topic-based, no date prefix.
- Example: `site-explorer-shell.md`, `backlinks-store.md`, `secondary-sidebar.md`

**Existing file:** keep its current name.

**Index:** `dev-log/index.md`

## File structure

```markdown
# <Topic Title>

## Overview
<What this feature/component/area does. 2-4 sentences max.>

## Key files
- `path/to/file` — role

## How it works
<Architecture, data flow, key decisions. Component paths, inputs/outputs if relevant.>

## Problems & solutions
<Problem → cause → fix. Only non-obvious. Add new entries, don't remove old ones.>

## Open questions / TODOs
<Unresolved items. Remove when resolved.>
```

Rules:
- Omit empty sections.
- No dates in content — index holds history.
- Code snippets only for non-obvious patterns.
- On update: merge, don't duplicate. Rewrite outdated parts.

## Index format

New entry:
```
- [Title](./slug.md) — 1-2 sentence description
```

Updated entry: refresh description if it changed. Keep one line per file.
