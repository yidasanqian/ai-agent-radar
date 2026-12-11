# AI CLI 工具社区动态日报 2026-12-11

> 生成时间: 2026-12-11 13:53 UTC | 覆盖工具: 3 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

## 数据可用性说明（需先确认）

本次输入中，三个工具的动态摘要**全部生成失败**，即报告所依赖的原始数据——当日 Issues/PR/Release 统计、社区讨论主题——完全缺失。

作为面向技术决策者的分析报告，我不会为缺失数据编造具体数字（如“Issues 新增 47 个”“发布 v2.1.0”）。虚构的活跃度数据比没有数据危害更大，因此本次无法产出带数据支撑的完整报告。

**建议的管道排查方向：**
- 上游 GitHub API 请求是否被限流或鉴权失效（返回 403 / 空结果）
- 摘要生成环节的模型调用是否超时、token 超限或输出为空
- 日期参数（2026-12-11）是否传错，导致抓取窗口内无数据

---

## 可先行交付：基于公开背景知识的定性分析

以下内容基于我训练数据中的公开信息整理，**非 2026-12-11 当日数据**（该日期超出我的知识范围），具体版本号与数字需以最新抓取结果验证。可作为报告第 3、4、6 部分的框架底稿。

### 差异化定位（第 4 部分底稿）

| 维度 | Claude Code | OpenAI Codex CLI | Gemini CLI |
|---|---|---|---|
| 开发方 | Anthropic | OpenAI | Google |
| 开源策略 | 官方分发

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据截止：2026-12-11 | 仓库：anthropics/skills**

> ⚠️ **数据说明**：本期 50 条 PR 的评论数字段均为 `undefined`（源数据缺失），PR 热度依据「关联 Issue 活跃度、更新频率、议题重要性」综合推断；Issues 评论数据完整。窗口期内**所有列出 PR 均为 OPEN 状态，无已合并记录**。

---

## 一、热门 Skills 排行（Top 8）

| 排名 | Skill / PR | 功能 | 社区热点 | 状态 |
|---|---|---|---|---|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) **mcp-builder 兼容修复** | 适配 mcp>=2.0 的 `streamable_http_client` 重命名及自定义 header | MCP 是 Claude Code 生态核心协议，SDK 2.0 破坏性变更导致 HTTP 连接失效，属阻塞性 bug（修复 #1668） | OPEN |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) **skill-creator 触发评估修复** | 隔离 trigger eval、修复 Windows `select()` 失败与运行时误判 | 直指社区最大痛点——Skill 触发率评估失真（关联 [#556](https://github.com/anthropics/skills/issues/556) 13 条评论、[#1352](https://github.com/anthropics/skills/issues/1352) 并行 worker 串扰） | OPEN |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) **webapp-testing 安全加固** | 移除 `shell=True`，消除命令注入风险（CWE-78） | 安全类修复，与 [#492](https://github.com/anthropics/s

---

⚠️ 摘要生成失败。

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