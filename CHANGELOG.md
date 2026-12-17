# Changelog

## [0.2.2] - 2026-12-17
- **Portable MCP launcher**: Switched `mcp_config.json` to `npx -y --package=gemini-local-master-hub ask-gemini-mcp` with zero hardcoded private paths.
- **CLI bugfix in `ask-gemini-mcp`**: Fixed missing `await` on `--result` CLI command and added `--wait <sec>` polling flag.
- **Complete bilingual documentation & metadata**: Added `README.md`, `README_EN.md`, `LICENSE`, and full `plugin.json` metadata.

## [0.2.1] - 2026-12-17
- Packaged `ask-gemini` MCP bridge + `delegate-gemini` skill into a standard Antigravity plugin.
- Added `waitSec` (0–120s) polling + cancellation support to `get_gemini_task_result` and 7-day automatic receipt cleanup (`pruneOldReceipts`).
- Lowered default MCP `timeoutSec` to `150s` (max `165s`) to stay safely under Antigravity's 180s host timeout.
