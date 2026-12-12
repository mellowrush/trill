# Git & commits

Commit only when asked. One logical change per commit, no WIP commits. Run `pnpm typecheck && pnpm test` first.

## Format (Angular / Conventional Commits)
```
type(scope): description

[optional body: why, not how]

[optional footer: BREAKING CHANGE: ..., Closes #123]
```
- First line ≤ 72 chars, all lowercase type/scope, imperative mood ("add", not "added"), no trailing period.
- Types: `feat` `fix` `docs` `style` `refactor` `test` `chore` `perf` `ci` `build` `revert`.
- Scope is optional. Common ones: `ui`, `pwa`, `deps`, `ci`, `docs`; any other short area name is fine.
- Never use "Co-authored by" in your descriptions or commit messages

## Examples
```
feat(ui): add receive screen with mic permission prompt
fix(pwa): cache wasm file for offline use
chore(deps): bump vite to v7
```
Not: `Update files`, `Fixed bug`, `FEAT: Add thing`, `docs: Update README.md.`