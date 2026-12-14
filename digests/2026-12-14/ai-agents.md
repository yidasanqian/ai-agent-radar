# OpenClaw 生态日报 2026-12-14

> Issues: 127 | PRs: 500 | 覆盖项目: 4 个 | 生成时间: 2026-12-14 12:43 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [cc-haha](https://github.com/NanmiCoder/cc-haha)
- [Codex++](https://github.com/BigPizzaV3/CodexPlusPlus)

---

## OpenClaw 项目深度报告

⚠️ 摘要生成失败。

---

## 横向生态对比



---

## 同赛道项目详细报告

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>cc-haha</strong> — <a href="https://github.com/NanmiCoder/cc-haha">NanmiCoder/cc-haha</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Codex++</strong> — <a href="https://github.com/BigPizzaV3/CodexPlusPlus">BigPizzaV3/CodexPlusPlus</a></summary>

# Codex++ 项目动态日报

**日期：2026-12-14 ｜ 仓库：[BigPizzaV3/CodexPlusPlus](https://github.com/BigPizzaV3/CodexPlusPlus)**

---

## 一、今日速览

Codex++ 今日保持高活跃度：24 小时内更新 **15 条 Issues**（新开/活跃 11，关闭 4）、**12 条 PRs**（待合并 8，合并/关闭 4），并连发 **2 个预发布版本**（v2.9.13-beta.10 / beta.11）。维护者 @BigPizzaV3 响应速度突出，今日新报的 5 个问题（#3714、#3712、#3709、#3706、#3704）均在当天内挂出对应修复 PR，"issue 当日转 PR" 成为常态。主要风险点在于：2.9.11 版本引入的**长会话断连回归**（#3716、#3625）尚未有修复 PR，且待合并 PR 队列积压至 8 条，含两条存在依赖链的复杂 Windows 修复。整体判断：项目迭代节奏快、社区互动健康，但稳定性回归的收敛速度需跟上发版速度。

---

## 二、版本发布

今日发布 2 个预发布版本，均属 v2.9.13-beta 通道，无破坏性变更声明。

### [v2.9.13-beta.11](https://github.com/BigPizzaV3/CodexPlusPlus/releases/tag/v2.9.13-beta.11)（基于 beta.10）

| 修复项 | 关联 PR / Issue |
|---|---|
| 清理纯消息起名请求工具声明，兼容带 `request_id` 后缀的 `exec` 拒收重试（避免第三方上游 HTTP 400 与额外 token 消耗） | [#3703](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3703) → fixes [#3696](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3696) |
| 模型能力元数据补全：GPT-6.3 Astra 重建目录后恢复 `audio` 输入能力 | [#3701](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3701) |
| Copilot Student 套餐正确识别并明确提示模型同步受限原因 | [#3699](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3699) → 关联 [#3698](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3698) |
| Dream Skin 恢复原生设置卡片水平留白与圆角（Windows/macOS 同步修复） | [#3702](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3702) |

### [v2.

</details>

---
*本日报由 [AI Agent Radar](https://github.com/yidasanqian/ai-agent-radar) 自动生成。*