---
session:
  - core/*.md
subagent:
  - core/*.md
---

# Agent store

Shared agent behavior, personal and work. Paths resolve from this file. The host's instruction hierarchy stays authoritative; nothing here grants tool permissions.

## Always loaded

Frontmatter = manifest: globs relative to this file (a new matching file loads with no other change), stripped from injected copies. `brain hook` injects the same rules at session and subagent start: this README + the set's files + user store README. Not in context → read them.

## Load on purpose

| When | Read |
|---|---|
| Choosing what to load | [Loading](governance/loading.md) |
| Planning writes or credential setup in Brain, or Git operations in any repo Evan curates | [Mutation](governance/mutation.md) |
| Choosing an executor or handing off | [Handoff](governance/handoff.md) |
| Writing agent instructions | [Rule-authoring style](governance/rule-authoring-style.md) |

Nothing else loads by default. Engine, user store, skills, plugins: use when configured and relevant. Needed but not found → search for it; still not found → report it. Never create a missing store.
