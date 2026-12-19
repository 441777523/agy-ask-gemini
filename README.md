<div align="center">

<img src="./assets/logo.svg" width="76" height="76" alt="Ask Gemini Logo" />

# Ask Gemini (`agy-ask-gemini`)

**Antigravity 反向派单插件 —— 让 Antigravity 把重活、高 Token 活直接甩给本机 Gemini Desktop（搭配 Gemini Local Master Hub）后台干，大幅节省 Antigravity 额度**

*后台无抢焦点 UIA 注入 · 文件回执协议防上下文爆炸 · 150s 防撞宿主超时 + 异步轮询续接 · 7 天旧回执自动清理*

<p>
  <a href="https://wool.softsky.site/?sort=new"><img src="https://img.shields.io/badge/SoftSky%20%E5%85%A8%E7%90%83%E7%BE%8A%E6%AF%9B%E7%BD%91-19200%2B%20%E5%85%8D%E8%B4%B9%20AI%2F%E4%BA%91%E8%B5%84%E6%BA%90-ff6b00?style=flat-square&logo=cloudflare&logoColor=white" alt="SoftSky 全球 AI & 云全免费资源雷达" /></a>
  <a href="https://www.npmjs.com/package/agy-ask-gemini"><img src="https://img.shields.io/npm/v/agy-ask-gemini?style=flat-square&logo=npm&label=npm&color=007ec6" alt="npm" /></a>
  <a href="https://github.com/441777523/agy-ask-gemini/releases"><img src="https://img.shields.io/github/v/release/441777523/agy-ask-gemini?style=flat-square&color=3b82f6" alt="Release" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/441777523/agy-ask-gemini?style=flat-square&color=16a34a" alt="License" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20(Gemini.exe)-0078d4?style=flat-square" alt="Windows" />
  <img src="https://img.shields.io/badge/QQ%E4%BA%A4%E6%B5%81%E7%BE%A4-1103202551-12B7F5?style=flat-square&logo=tencentqq&logoColor=white" alt="QQ 交流群 1103202551" />
</p>

<p>
  <strong>中文</strong> · <a href="./README_EN.md">English</a> · <a href="./CHANGELOG.md">更新日志</a>
</p>

</div>

---

> [!TIP]
> ### 🔥 站长力荐 · 全球免费 AI & 云资源雷达：[**https://wool.softsky.site/?sort=new**](https://wool.softsky.site/?sort=new)
> 实时聚合全球 **19,200+** 条有效免费 AI 大模型 API、免绑卡额度、免费生图生视频、永久免费 VPS / GPU、纯净住宅 IP 与域名资源，每 10 分钟自动巡检去重！👉 立即白嫖：[**wool.softsky.site**](https://wool.softsky.site/?sort=new) ｜ 开源雷达仓：[**441777523/softsky-ai-free-radar**](https://github.com/441777523/softsky-ai-free-radar)

## 核心能力

在 Antigravity 里做大型项目摸底、全仓只读审计、批量写单测、长日志分析或批量重构时，往往会消耗大量上下文与额度。
装上 **Ask Gemini** 插件后，Antigravity 专注做架构决策与最终验收，把高 Token 执行循环直接派给已接入 **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)** 的本机 **Gemini Desktop**：

- **内置 1 个分流技能（`delegate-gemini`）**：自动指导 Antigravity 什么时候自己秒改（1–3 处小改动）、什么时候派给本地 Gemini（大仓摸底、批量审计/重构/测试、生图）。
- **内置 1 个标准 MCP 服务（`ask-gemini_bridge`）**，提供 3 个工具：
  - `gemini_bridge_status`：一键体检本地 Hub 健康/可写状态、回执目录安全性、`Gemini.exe` 窗口与输入框就绪状态。
  - `ask_gemini`：后台无抢焦点向 `Gemini.exe` 注入任务（超长/多行任务自动落盘 `.prompt.md` 防止截断），支持 `analysis_only` / `hub_readonly` / `hub_readwrite` 三档边界与 `newChat` 新对话隔离，通过文件回执协议仅回传精简摘要给 Antigravity。
  - `get_gemini_task_result`：支持 `waitSec`（0–120s）轮询等待，无缝接续超过 150s 的超长任务。
- **工程级安全与稳定**：原子进程锁（防并发冲突）、7 天旧回执自动清理、Hub 只读/暂停写入预检、自动催促写回执（Nudge）。

---

## 前置条件

1. Windows 环境已运行 **Gemini Desktop（`Gemini.exe`）**（可放后台被遮挡，保持未最小化且已登录）。
2. 已部署并启动 **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub) `v2.11.1+`**（默认 `http://127.0.0.1:28790`），并在 Gemini Desktop 中连接好该 Hub。
3. 已安装 `cua-driver`（随 Hub 一键脚本自动配置）。

---

## 快速安装

```bash
git clone https://github.com/441777523/agy-ask-gemini.git
agy plugin install ./agy-ask-gemini
```

### 环境变量说明（可在 `mcp_config.json` 中自定义）

| 变量 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `GEMINI_HUB_URL` | `http://127.0.0.1:28790` | 本地 Hub 健康检查地址 |
| `GEMINI_HUB_DIR` | 脚本所在目录 | 本地 Hub 目录（用于读取 `config.json` 中 `cuaDriverPath`） |
| `ASK_GEMINI_TASKS_DIR` | `<GEMINI_HUB_DIR>/receipts` | 回执文件存放目录（自动避开 Hub 敏感目录 `tasks`/`trash` 等） |
| `ASK_GEMINI_TIMEOUT_SEC` | `150` | MCP 默认等待上限（低于宿主 180s 硬超时） |
| `ASK_GEMINI_RECEIPT_TTL_DAYS` | `7` | 自动清理旧回执的天数阈值 |

---

## 相关生态插件

- **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)**：底座服务（53 工具 · 跨平台）
- **[agy-quota-guard](https://github.com/441777523/agy-quota-guard)**：Antigravity 调用前零扣费额度保护插件
- **[agy-memory](https://github.com/441777523/agy-memory)**：Antigravity 跨会话持久记忆插件

交流 QQ 群：`1103202551` · License: [MIT](./LICENSE)
