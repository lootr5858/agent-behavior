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
- Push, merge, or publish only with explicit approval.

## Public repository boundaries

- `engine/` and `agents/` publish only public-shareable files explicitly allowed by their repository-root `.gitignore`. Their directories may also contain private local material that must remain untracked.
- Treat both root `.gitignore` files as authoritative exact-file allowlists. Change either only with Evan's explicit approval of that exact edit. Add files individually, without whole-directory exceptions. Approval to edit other files does not approve changing an allowlist.
- Never bypass an allowlist through force-adds, nested ignore overrides, or other staging methods. Keep secrets, credentials, private user data, and independent nested repositories excluded from the root repos.
- Before committing or pushing either root repo, check tracked paths against its allowlist and review staged or outgoing content for private material. Stop and report violations, including already-tracked files excluded by the allowlist; obtain approval before correcting them.
- Keep every first-party independent repo within either root separate, with its own Git metadata, history, and remotes. Keep it ignored by the containing root repo; do not absorb its files or register it as a submodule. This includes independent repos under `agents/skills/` and `agents/plugins/`.

## GitHub credentials

- Use fine-grained GitHub tokens limited to the repos they serve and the permissions the approved work needs:
  - `engine/` and `agents/`: one shared brain token covering exactly those two repos.
  - Independent repos under `agents/skills/` and `agents/plugins/`: one shared skills-plugins token covering exactly those repos. Add each new repo to its selection before use.
  - Any other first-party independent repo: its own token.
- Configure each repo in its local Git config: reset inherited credential helpers, enable `credential.useHttpPath`, and use only its own private, untracked store in `.git/`. When rotating a shared token, update every member repo's store.
- Keep tokens out of tracked files, remote URLs, global config, and shared stores or environments; use only the repo's own store, never another repo's or a global credential.
- Before authenticated GitHub operations, confirm the credentials are the token assigned to that repo's group, its selection covers that repo, and its permissions fit the work. If credentials are missing or unverifiable, stop and report the needed setup.
