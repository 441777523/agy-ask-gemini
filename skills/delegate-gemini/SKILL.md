---
name: delegate-gemini
description: Offload heavy, high-token tasks (large repo exploration, multi-step debugging/testing, bulk boilerplate/refactoring, long log analysis, image generation) to local Gemini Desktop connected to gemini-local-master-hub via ask_gemini MCP to save Antigravity quota.
---

# Delegate Heavy Work to Local Gemini Desktop (`ask_gemini`)

Use this skill to keep Antigravity focused on high-leverage orchestration, architecture, and final review while offloading high-token execution loops to local Gemini Desktop (`Gemini.exe` + `gemini-local-master-hub`).

## When to Offload (`ask_gemini`)
- Broad codebase exploration, multi-file audits, or summarizing large logs/docs
- Bulk boilerplate generation, repetitive refactoring, or writing & iteratively fixing unit tests
- Image generation (always use `newChat: true` for fresh context)
- Any task likely to require >10 tool calls or >30K tokens of intermediate output

## When to Keep in Antigravity
- Quick 1–3 tool lookups or small targeted edits
- Final `git diff` review, security/boundary checks, destructive confirmations, and user-facing synthesis

## How to Call
1. Prefer the registered `ask-gemini_bridge` MCP tools (`gemini_bridge_status`, `ask_gemini`, `get_gemini_task_result`).
2. If the current session has not reloaded the MCP server yet, invoke the CLI fallback:
   ```bash
   npx -y --package=gemini-local-master-hub@^2.11.1 ask-gemini-mcp --ask "<task>" --mode hub_readonly --workspace "<path>" --timeout 150
   ```
   *(MCP calls default to 150s to stay under Antigravity's 180s host MCP timeout; for huge tasks that exceed 150s, call `get_gemini_task_result(taskId, waitSec: 60)` to wait and retrieve the receipt.)*
3. Always specify the narrowest `mode`:
   - `analysis_only`: pure reasoning/drafting, no repo edits
   - `hub_readonly`: inspect files/logs/git via Hub without editing business files
   - `hub_readwrite`: edit files and run tests via Hub
4. Keep prompts self-contained with explicit acceptance criteria. The bridge automatically enforces the compact file-receipt protocol (`ask_gemini_<taskId>.done.md`) so Antigravity only ingests a concise summary.
5. After `ask_gemini` returns, inspect `git status` / `git diff` (for `hub_readwrite`) before reporting done.
