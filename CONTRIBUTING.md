# Contributing to `pine-ict-suite`

Contributions, bug reports, and Pine Script v6 improvements are welcome!

## Development & PR Guidelines

1. **Fork & Branch**: Create a focused branch from `main` (e.g., `fix/02-sh-cooldown` or `feat/01-ob-mitigation`).
2. **Pine Script v6 Rules**:
   - Keep `//@version=6` and the header line `// Suite: pine-ict-suite | Version: ... | Module: X/5`.
   - Preserve **non-repainting guarantees**: confirmed events must run inside `barstate.isconfirmed`, and any `request.security()` call must avoid future-bar leakage.
   - Keep all dynamic `line`, `box`, and `label` queues bounded so scripts never hit TradingView's 500-object limit.
3. **Bar Replay Verification**: Before opening a PR, paste the modified script into TradingView Pine Editor, verify zero compilation errors, and run a **Bar Replay** check to confirm historical signals do not shift after reload.
4. **Documentation Sync**: If you add/rename inputs or alter state machine behavior, update the corresponding page under `docs/indicators/` and add an entry to `CHANGELOG.md`.
5. **Commit Style**: Prefer [Conventional Commits](https://www.conventionalcommits.org/) (`feat(01): ...`, `fix(02): ...`, `docs: ...`).
