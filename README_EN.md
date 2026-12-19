<div align="center">

<img src="./assets/logo.svg" width="76" height="76" alt="Ask Gemini Logo" />

# Ask Gemini (`agy-ask-gemini`)

**Reverse-delegation plugin for Antigravity — offload heavy, high-token codebase exploration, audits, bulk refactoring, and test loops to local Gemini Desktop (powered by Gemini Local Master Hub) to save Antigravity quota**

*Background UIA injection (no focus stealing) · Compact file-receipt protocol · 150s host-safe timeout + async polling · 7-day auto receipt cleanup*

<p>
  <a href="https://wool.softsky.site/?sort=new"><img src="https://img.shields.io/badge/SoftSky%20Free%20AI%20Radar-19200%2B%20Free%20APIs%20%26%20Cloud-ff6b00?style=flat-square&logo=cloudflare&logoColor=white" alt="SoftSky Global Free AI & Cloud Resource Radar" /></a>
  <a href="https://www.npmjs.com/package/agy-ask-gemini"><img src="https://img.shields.io/npm/v/agy-ask-gemini?style=flat-square&logo=npm&label=npm&color=007ec6" alt="npm" /></a>
  <a href="https://github.com/441777523/agy-ask-gemini/releases"><img src="https://img.shields.io/github/v/release/441777523/agy-ask-gemini?style=flat-square&color=3b82f6" alt="Release" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/441777523/agy-ask-gemini?style=flat-square&color=16a34a" alt="License" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20(Gemini.exe)-0078d4?style=flat-square" alt="Windows" />
</p>

<p>
  <a href="./README.md">中文文档</a> · <strong>English</strong> · <a href="./CHANGELOG.md">Changelog</a>
</p>

</div>

---

> [!TIP]
> ### 🔥 Featured Companion Site · Global Free AI & Cloud Resource Radar: [**https://wool.softsky.site/?sort=new**](https://wool.softsky.site/?sort=new)
> Live-curated directory of **19,200+** verified free LLM APIs, no-card credits, free image/video generators, forever-free VPS/GPUs, residential IPs & domains — auto-updated every 10 minutes!

## Features

Keep Antigravity focused on high-leverage orchestration, architecture, and final review while offloading noisy, high-token execution loops to your local **Gemini Desktop** connected to **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)**:

- **1 Routing Skill (`delegate-gemini`)**: Guides Antigravity on what to keep locally (quick 1–3 tool lookups/edits) vs. what to offload (repo-wide exploration, audits, bulk refactoring, log analysis, image generation).
- **1 MCP Server (`ask-gemini_bridge`)** exposing 3 tools:
  - `gemini_bridge_status`: Checks Hub reachability & writability, receipt dir safety, and `Gemini.exe` window/input readiness.
  - `ask_gemini`: Injects prompts in the background without stealing focus (offloads long/multi-line prompts to `.prompt.md`), supports `analysis_only` / `hub_readonly` / `hub_readwrite` boundaries and `newChat` isolation, and returns only a concise file receipt.
  - `get_gemini_task_result`: Retrieves completed receipts with optional `waitSec` (0–120s) polling for long-running jobs.

---

## Prerequisites

1. Windows with **Gemini Desktop (`Gemini.exe`)** open and signed in (can stay behind other windows, not minimized).
2. **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub) `v2.11.1+`** running locally (`http://127.0.0.1:28790`) and connected to Gemini Desktop.
3. `cua-driver` installed (configured automatically by Hub's setup script).

---

## Installation

```bash
git clone https://github.com/441777523/agy-ask-gemini.git
agy plugin install ./agy-ask-gemini
```

---

## Companion Ecosystem

- **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)** — Local MCP & OpenAPI hub (53 tools)
- **[agy-quota-guard](https://github.com/441777523/agy-quota-guard)** — Zero-cost PreInvocation quota protection hook
- **[agy-memory](https://github.com/441777523/agy-memory)** — Persistent cross-session memory plugin for Antigravity

License: [MIT](./LICENSE)
