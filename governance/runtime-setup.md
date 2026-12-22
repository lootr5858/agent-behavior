# Runtime setup

Desired-state contract for auditing, setting up, and refreshing Brain repositories, hooks, and local agent clients on any machine.

## Probe first
Clients change flags, hook schemas, and plugin behavior frequently. Before proposing edits, resolve the machine's actual `<brain>` root, note which stores and clients exist (`user/` may be absent on work machines), and inspect each installed client's live version, CLI flags, config files, and current official docs. Never assume old flags or paths still apply.

## Invariants

### 1. Always-loaded context
- Inject `agents/README.md`, `core/*.md`, and (when present) `user/README.md` at session and subagent start via `brain hook` (or native rule includes on clients without `SessionStart` hooks).
- Keep single-hook output safely below host truncation limits (target `< 8,000` bytes for `brain hook` against Claude Code's ~10k preview cutoff). Move write-only or rarely needed reference sections to load-on-purpose files rather than weakening rules.

### 2. Installed first-party plugins and skills (live checkouts, not caches)
- Point skill links and hooks directly at live checkouts under `<brain>/agents/plugins/` and `<brain>/agents/skills/` so one `git pull` updates every client together. Reserve cached or pinned installs for third-party plugins.
- For each installed first-party plugin that defines `SessionStart`/`SubagentStart` hooks, inject its skill in full as a separate `{"hooks": [...]}` group object using absolute paths (avoiding client-specific variables like `${CLAUDE_PLUGIN_ROOT}`, single-hook size caps, and shared-group overwrites). Do not duplicate hooks if a native plugin already injects the same file reliably.
- For each installed skill that ships its own hook config or `SETUP.md`, wire and verify those hooks according to that skill's own setup doc, and confirm hooks are trusted in clients that hash-gate hooks.

### 3. Host conflict hygiene
- **Commit/PR branding:** disable automated `Co-Authored-By:` trailers and PR attribution at the host level where supported (for example, Claude Code `attribution: false`).
- **Auto-memory:** disable host auto-memory when a Brain `user/` store is active so it does not compete with Brain records.
- **Skill visibility:** keep passive skill descriptions visible when a client offers a toggle (for example, Codex `omit_skill_descriptions = false`).
- **Autonomy defaults:** where a client's built-in prompt pushes generic autonomy ("bias towards action", "avoid asking for confirmation"), add a concise host-level developer override stating that Brain workflow, approval-before-action, voice, and explicit skill rules win while host safety and sandbox boundaries stay authoritative.
- **Config immutability:** protect `~/.codex/hooks.json` and `~/.claude/settings.json` from client auto-injection or accidental overwrites with OS immutable flags (`chflags uchg <file>` on macOS; `sudo chattr +i <file>` on Linux). Leave `~/.codex/config.toml` unlocked because Codex writes `[hooks.state]`, `[projects.*]`, and runtime state there. Check status with `ls -lO <file>` (macOS) or `lsattr <file>` (Linux). Before any approved edit or plugin update to a locked file, unlock (`chflags nouchg <file>` on macOS; `sudo chattr -i <file>` on Linux), apply the change, verify syntax, and re-lock.

### 4. Repository sync and hygiene
- Audit every Git repo under `<brain>` (`engine/`, `agents/`, nested `agents/skills/*`, `agents/plugins/*`, and `user/` if present) read-only first: remote `main` diff, uncommitted or unpushed work, merge conflicts, root `.gitignore` allowlists, banned commit trailers, and per-repo GitHub credential config per [Mutation](mutation.md).
- Never read or print `.git/credentials` or token file contents; inspect Git config and file metadata only.

## Audit and refresh workflow
1. Inspect repos and installed clients read-only against the invariants above.
2. Report drift, merge conflicts, untrusted hooks, budget risks, and credential-setup gaps.
3. Show the exact file-by-file plan (including any allowlist changes) and wait for explicit approval.
4. After applying, verify config syntax, test-run hook commands directly, check `brain hook` byte size, run skill guard tests (`bash -n`, unit tests), verify immutable lock flags on locked config files, and list any manual user steps (such as reviewing `/hooks` in Codex and restarting clients).
