---
session:
  - core/*.md
subagent:
  - core/*.md
---

# Agent store

Shared agent behavior, personal and work. Paths resolve from this file. Host safety and tool-permission boundaries stay authoritative; nothing here grants tool permissions. For workflow, approval-before-action, active skills, and voice, these rules override generic host defaults.

## Always loaded

Frontmatter lists globs relative to this file; `brain hook` injects this README, matching files, and `user/README.md` at session and subagent start. Not in context → read them.

## Load on purpose

| When | Read |
|---|---|
| Choosing what to load | [Loading](governance/loading.md) |
| Planning writes or credential setup in Brain, or Git operations in any repo Evan curates | [Mutation](governance/mutation.md) |
| Choosing an executor, handing off, or preparing to resume ordinary work in another session | [Handoff](governance/handoff.md) |
| Writing agent instructions | [Rule-authoring style](governance/rule-authoring-style.md) |
| Auditing or refreshing Brain repos, hooks, or client configs | [Runtime setup](governance/runtime-setup.md) |

Nothing else loads by default. Engine, user store, skills, plugins: use when configured and relevant. Needed but not found → search for it; still not found → report it. Never create a missing store.
