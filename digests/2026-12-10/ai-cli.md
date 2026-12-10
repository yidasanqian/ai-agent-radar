# AI CLI 工具社区动态日报 2026-12-10

> 生成时间: 2026-12-10 13:16 UTC | 覆盖工具: 3 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比



---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills 摘要生成失败。

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：2026-12-10 ｜ 数据来源：github.com/openai/codex**

---

## 一、今日速览

过去 24 小时 Codex 仓库进入高频迭代状态，**0.177.0-alpha 系列连发 6 个预发布版本**，同时合并/关闭了约 50 个 PR，主要集中在 TUI 体验、Cloud 线程和 app-server 协议层。社区讨论的绝对焦点是**用量限制与"Selected model is at capacity"容量错误**——头部 Issue #58530 已积累 115 条评论、147 个赞，且今日新增多条同类报告，涉及 Plus 乃至 $500 Pro 订阅用户。

---

## 二、版本发布

过去 24 小时共发布 **6 个 alpha 版本**，全部属于 `0.177.0-alpha` 序列，未附带详细 Release Notes：

| 版本 | 链接 |
|---|---|
| rust-v0.177.0-alpha.7 | https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.7 |
| rust-v0.177.0-alpha.6 | https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.6 |
| rust-v0.177.0-alpha.5 | https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.5 |
| rust-v0.177.0-alpha.4 | https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.4 |
| rust-v0.177.0-alpha.3 | https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.3 |
| rust-v0.177.0-alpha.2.1 | https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2.1 |

> 📌 一天内 6 个 alpha（含一个补丁号 .2.1）表明团队正在为 0.177.0 稳定版做密集的回归修复，建议关注后续正式版的 changelog 汇总。

---

## 三、社区热点 Issues（Top 10）

**1. #58530 — 2026 年 12 月用量限制：请求保留 Plus 订阅的 ChatGPT High 与 Codex/Work 访问权**
🔗 https://github.com/openai/codex/issues/58530
`enhancement / rate-limits` ｜ 💬 115 ｜ 👍 147
今日最热话题。用户恳请 OpenAI 在新的用量政策下保留 Plus 订阅对高算力模型和 Codex/Work 的访问能力，评论区已形成大规模用户意见聚集，可能直接影响订阅策略的舆论走向。

**2. #45163 — TUI 启动时调色板缓存导致系统切换深浅色后输入不可读**
🔗 https://github.com/openai/codex/issues/45163
`bug / TUI / CLI` ｜ 💬 50 ｜ 👍 52
长期未解的渲染问题：调色板仅在启动时缓存，系统主题切换后终端输入变得不可读。已定位到上游 main 分支的具体 commit，社区持续跟进要求修复。

**3. #56928 — 浏览器自动化不可用："The browser access host is unavailable"**
🔗 https://github.com/openai/codex/issues/56928
`bug / app / browser` ｜ 💬 27 ｜ 👍 26
macOS Codex App 的浏览器自动化功能整体失效，影响依赖 Computer Use 浏览器能力的工作流，Pro 用户也在受影响范围。

**4. #59941 — Windows 桌面版更新后 CreateProcessSecurityEnvironment 0x8007000F 阻断所有本地命令**
🔗 https://github.com/openai/codex/issues/59941
`bug / windows / sandbox` ｜ 💬 27
自动更新后连最小化的 PowerShell 命令（`Get-Location`）都无法执行，属于沙箱/安全环境初始化层面的严重回归，Windows 用户基本不可用。

**5. #35659 — Computer Use 遗留 ScreenCaptureKit 流（~56 FPS），推高 macOS WindowServer GPU 占用**
🔗 https://github.com/openai/codex/issues/35659
`bug / computer-use / performance` ｜ 💬 21
会话结束后屏幕捕获流未释放，导致 WindowServer 长期维持 50–60% CPU / 59% GPU。与今日新报的 #66410（虚拟光标残留、CPU 54%）相互印证，Computer Use 资源回收是系统性问题。

**6. #66659 — [macOS][Dots] 本地项目与线程操作报 MCP -32000 错误**
🔗 https://github.com/openai/codex/issues/66659
`bug / mcp / app` ｜ 💬 19 ｜ 👍 18
昨日新建、今日即冲上热榜。Dots 功能的本地 Codex 操作通过 MCP 调用全部失败，与 #55550（Work 中 `codex_app/list_threads` 失败）指向同一类 app-server MCP 通道缺陷，是 App 生态集成的高优先级问题。

**7. #65894 / #66596 / #66833 / #66820 — "Selected model is at capacity" 容量错误集中爆发**
🔗 https://github.com/openai

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [AI Agent Radar](https://github.com/yidasanqian/ai-agent-radar) 自动生成。*