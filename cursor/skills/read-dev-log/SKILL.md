---
name: read-dev-log
description: >-
  Load relevant dev-log entries into context before solving a problem. Invoke
  explicitly with /read-dev-log when the user says "read dev log" or wants
  prior session knowledge loaded. Paths are relative to the current project
  root.
disable-model-invocation: true
---

# read-dev-log

Load prior session knowledge into context. Not a summary tool — a context tool.

All paths are relative to the **current project root**: `dev-log/`.

Topic to search for: any text the user typed after `/read-dev-log`.

## Steps

1. Read `dev-log/index.md`.
2. Find entries relevant to current conversation topic (component, feature, bug area).
   - If user named topic (or text provided after the command) — match against it.
   - If no topic — read last 3 entries.
3. Read matched log files in full.
4. Internalize content. Do NOT output a summary to user.
5. Reply only: "Read <N> log entries. Ready." (or "Nothing relevant found." if no match).
6. Continue solving the task with that context loaded.
