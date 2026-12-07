# AI CLI 工具社区动态日报 2026-12-07

> 生成时间: 2026-12-07 06:32 UTC | 覆盖工具: 3 个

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

# Claude Code Skills 社区热点报告

> **数据说明**：本期 PR 列表的评论数字段均为 `undefined`（抓取缺失），故 PR 排行基于**主题权重、与高热 Issue 的关联度、最近活跃时间**综合评定；Issue 排行严格按评论数。数据截止 2026-12-07，所有列出 PR 均为 OPEN 状态。

---

## 一、热门 Skills 排行（Top 8）

| # | Skill / PR | 功能 | 社区讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) **mcp-builder** | 适配 `mcp>=2.0` 的 `streamable_http_client` 重命名及自定义 HTTP header | MCP SDK 大版本升级的兼容性刚需，修复 #1668，直接影响所有 MCP 服务构建用户 | OPEN |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) **skill-creator 评测隔离** | 隔离 trigger evals、修复 Windows `select()` 失败与运行时误判 | 直击 #556 / #1352 揭示的"评测工具链失灵"痛点，是 skill-creator 信任危机的核心修复 | OPEN |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) **webapp-testing 安全加固** | 移除 `shell=True`，阻断 CWE-78 命令注入 | Agent 生成的命令串直接进系统 shell，安全类修复在 #492 信任议题发酵背景下格外受关注 | OPEN |
| 4 | [#1792](https://github.com/anthropics/skills/pull/1792) **docx 可靠性** | LibreOffice 超时上报为错误，并校验修订标记（`w:ins`/`w:del`）确实清除 | 文档技能"假成功"问题——静默失败比崩溃更损害信任 | OPEN |
| 5 | [#525](https://github.com/anthropics/skills/pull/525) **pyxel 复古游戏开发** | Python 复古游戏创建、调试与无头帧级验证 | 3 月提出至今 9 个月未合并，是仓库存活最久的高质量提案之一，社区持续等待 | OPEN |
| 6 | [#1245](https://github.com/anthropics/skills/pull/1245) **notion-spec-to-implementation** | 将产品/技术规格拆解为 Notion 任务并驱动 Claude 实现 | "规格→任务→代码"工作流自动化代表，附带简历审计 Skill | OPEN |
| 7 | [#2019](https://github.com/anthropics/skills/pull/2019) **xlsx 外链风险检测** | 修复 worksheet 级 defined names 与别名导致的漏报 | 修复 #2013，xlsx recalc 链路可靠性（关联 #1120 Windows 崩溃） | OPEN |
| 8 | [#1703](https://github.com/anthropics/skills/pull/1703) **md2video-audio** | Markdown 经 Marp 编译为带拟人配音的 MP4 视频 | 零成本多媒体输出是新兴方向，拓展了 Skill 的输出边界 | OPEN |

---

## 二、社区需求趋势（来自 Issues）

1. **🔐 安全与信任治理（最热）**：[#492](https://github.com/anthropics/skills/issues/492)（46 评论，居首）揭露社区 Skill 冒用 `anthropic/` 命名空间的信任边界漏洞；[#412](https://github.com/anthropics/skills/issues/412) 提出 agent-governance 治理模式 Skill。安全已从"锦上添花"变为准入门槛。
2. **🏢 企业级分发与共享**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论 / 8👍）要求组织内 Skill 共享库；[#189](https://github.com/anthropics/skills/issues/189)（9👍）反映 document-skills 与 example-skills 内容重复污染上下文。企业协作场景诉求明确。
3. **📏 评测与触发基础设施**：[#556](https://github.com/anthropics/skills/issues/556)（13 评论）报告 `claude -p` 触发率恒为 0%；[#1352](https://github.com/anthropics/skills/issues/1352) 揭露并行 worker UUID 错配产生假阴性。**skill-creator 的 eval 工具链是当前最大质量黑洞**。
4. **🧠 上下文效率**：[#1487](https://github.com/anthropics/skills/issues/1487) 报告 claude-api Skill 单次注入 ~156k tokens 榨干上下文；[#1329](https://github.com/anthropics/skills/issues/1329) 提议 compact-memory 符号化压缩 Agent 记忆。"Skill 本身成为上下文负担"是新出现的问题类型。
5. **🛠 跨平台稳定性**：[#1120](https://github.com/anthropics/skills/issues/1120)（xlsx 在 Windows 因 `AF_UNIX` 崩溃）、[#62](https://github.com/anthropics/skills/issues/62)（Skill 集体消失）反映 Windows 支持与状态持久化仍是短板。
6. **📋 新方向提案**：推理质量门禁流水线（[#1385](https://github.com/anthropics/skills/issues/1385)）、HPC/Slurm 科学计算（PR [#1615](https://github.com/anthropics/skills/pull/1615)）、文档排版质控（PR [#514](https://github.com/anthropics/skills/pull/514)）。

> 注：👍 最高的 [#1143](https://github.com/anthropics/skills/issues/1143)（21👍，账号邮箱变更）属平台账号议题，与 Skills 生态无直接关联，未计入趋势。

---

## 三、高潜力待合并 Skills

依据**最近更新时间 + 明确关联 Issue + 改动收敛度**判断，以下 PR 最可能近期落地：

- [#1975](https://github.com/anthropics/skills/pull/1975) **pptx `--cols` 前置校验** — 更新至 12-06（截止日前一天），修复 #1809，改动极小，合并阻力最低
- [#1730](https://github.com/anthropics/skills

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