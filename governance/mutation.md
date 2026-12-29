# Mutation

Rules for writes, Git operations, and credentials in Brain.

## Authorization

Any agent may write where its tools permit, subject to explicit user approval under `core/behavior-rules.md`. Approval covers only the proposed changes.

## Execution

- Read targets fresh before editing; preserve unrelated changes and surface conflicts.
- Never store secrets in shared files; use runtime-native secret tooling.
- Propose unsolicited durable changes before applying them.

## Git

- Keep changes reviewable and grouped by purpose.
- Brain write tools may auto-commit approved edits.
- Resolve the intended repository root before Git operations. For checkout-based edits, sync before writing and review staged changes before committing.
- Commit messages hold the subject and body only, with no `Co-Authored-By:` line naming any agent, in every repo Evan curates.
- Push, merge, or publish only with explicit approval.

## Public repository boundaries
- Preserve machine-local references during updates, merges and reinstalls. Keep them untracked and excluded from cloud sync. Never commit, publish or transfer them off their originating device.

- `engine/` and `agents/` publish only public-shareable files explicitly allowed by their repository-root `.gitignore`. Their directories may also contain private local material that must remain untracked.
- Treat both root `.gitignore` files as authoritative exact-file allowlists. Change either only with Evan's explicit approval of that exact edit. Add files individually, without whole-directory exceptions. Approval to edit other files does not approve changing an allowlist.
- Never bypass an allowlist through force-adds, nested ignore overrides, or other staging methods. Keep secrets, credentials, private user data, and independent nested repositories excluded from the root repos.
- Before committing or pushing either root repo, check tracked paths against its allowlist and review staged or outgoing content for private material. Stop and report violations, including already-tracked files excluded by the allowlist; obtain approval before correcting them.
- Keep every first-party independent repo within either root separate, with its own Git metadata, history, and remotes. Keep it ignored by the containing root repo; do not absorb its files or register it as a submodule. This includes independent repos under `agents/skills/` and `agents/plugins/`.

## GitHub credentials

- Every machine: no global GitHub token config. Set `credential.helper` empty in global Git config; keep tokens out of the environment, global files, the OS keychain, and global `gh` login.
- Each repo Evan curates is configured on its own, in its local Git config: reset inherited credential helpers, enable `credential.useHttpPath`, and use only its own private, untracked store in its `.git/`.
- Fine-grained tokens, limited to the repos they serve and the permissions the approved work needs. Repos of the same class may share one token, copied into each member repo's own store:
  - Brain: `engine/` and `agents/`.
  - Agent skills and plugins: independent repos under `agents/skills/` and `agents/plugins/`. Add each new repo to the token's selection before use.
  - Any other curated repo: its own token.
- Keep tokens out of tracked files and remote URLs.
- Never read, print, or copy a token without Evan's explicit permission. A store file's contents count as the token; check setup from Git config only.
- Before authenticated GitHub operations, check the repo's Git config against this section. Missing or wrong → stop and tell Evan what to set up.
