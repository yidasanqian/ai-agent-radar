# AI CLI 工具社区动态日报 2026-12-19

> 生成时间: 2026-12-19 04:03 UTC | 覆盖工具: 3 个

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

# Claude Code 社区动态日报

**日期：2026-12-19** | 数据来源：github.com/anthropics/claude-code

---

## 一、今日速览

v2.1.353 发布，**MCP 服务器 Skills 正式 GA**，并新增 headless 模式多轮结果获取与安全拦截的快捷拒绝操作。社区端，Chrome 扩展误封 amazon.com 的 [#114233](https://github.com/anthropics/claude-code/issues/114233) 持续发酵（262 评论 / 360 👍），仍是最大热点；同时桌面端（尤其 Windows MSIX 版本）集中出现一批回归类 bug，值得升级前观望。

---

## 二、版本发布

### v2.1.353

- **MCP Skills 正式可用（GA）**：来自 MCP 服务器的 Skills 全面开放，第三方工具现在可以通过 MCP 向 Claude Code 暴露技能。
- **`claude -p --output-format json` 新增 `earlier_results` 字段**：当后台工作触发新一轮 turn 时，可获取此前 turn 的回答，便于脚本化处理多轮 headless 任务。
- **新增 `ctrl+x d` 快捷键**：当站点或命令被安全机制拦截时，可拒绝该拦截并继续处理下一个 prompt——可视为对近期安全拦截误报反馈的部分回应。
- *注：Release 原文末条 "Added ima..." 在数据源中被截断，内容不完整。*

---

## 三、社区热点 Issues（Top 10）

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233) — Chrome 扩展误封 amazon.com 全站**（262 评论 / 360 👍）
   自 12 月 5 日起，Claude in Chrome 对所有 amazon.com 页面（广告后台、KDP 报告、商品页）报 "not allowed due to safety restrictions"，此前一直正常。影响面大、持续两周未解，是当前社区最热议题，安全策略的误伤面与透明度受到广泛质疑。

2. **[#2544](https://github.com/anthropics/claude-code/issues/2544) — CLAUDE.md 强制规则被持续忽略**（40 评论 / 41 👍）
   自 2025 年 6 月起，多仓库、多平台下 CLAUDE.md 中的强制规则被模型无视。老牌高热 issue，直指“规则遵循”这一核心可靠性问题，对以 CLAUDE.md 承载工程规范的团队影响极大。

3. **[#93014](https://github.com/anthropics/claude-code/issues/93014) — 桌面端 OAuth 会话被强制登出**（20 评论）
   macOS 桌面应用中 token 刷新失败（`invalid_grant`）后 `session_stale_relogin` 状态“锁死”，活跃会

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [AI Agent Radar](https://github.com/yidasanqian/ai-agent-radar) 自动生成。*