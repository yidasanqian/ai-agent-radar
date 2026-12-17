# OpenClaw 生态日报 2026-12-17

> Issues: 135 | PRs: 500 | 覆盖项目: 4 个 | 生成时间: 2026-12-17 04:50 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [cc-haha](https://github.com/NanmiCoder/cc-haha)
- [Codex++](https://github.com/BigPizzaV3/CodexPlusPlus)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报

**日期：2026-12-17** ｜ 仓库：[github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)

---

## 一、今日速览

OpenClaw 今日保持极高活跃度：24 小时内 **135 条 Issues 更新**（新开/活跃 67，关闭 68）、**500 条 PR 更新**（待合并 280，已合并/关闭 220），并连续发布 **3 个版本**（v2026.12.13 稳定版 + 两个 12.15 beta）。值得注意的是，今日关闭的 Issues 中大量带有 `stale` 标签，表明 clawsweeper 自动化分诊系统完成了一轮大规模陈旧问题清理，Issue 积压得到显著消化。项目整体处于 **beta 稳定化阶段**：核心工程精力集中在 Gateway 启动可靠性、更新流程健壮性和会话状态管理三大方向，社区协作活跃度高（v2026.12.13 单版本即有 49 位贡献者、121 个 PR）。

---

## 二、版本发布

### 🚀 v2026.12.13（稳定版）
- **规模**：162 commits · 121 PRs · 49 contributors，是近期最大的一次稳定版发布
- **发布说明**：[docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/20)
- **迁移注意**：从旧版本升级的用户请关注今日多个升级失败报告（见第五节），建议升级前备份 `openclaw.json`，特别是含已废弃键（如 `agents.defaults.heartbeat`）的配置会被候选准入拒绝（[#193157](https://github.com/openclaw/openclaw/issues/193157)）

### 🧪 v2026.12.15-beta.3
- **Gateway 可靠性**：修复大型 session store 下 Gateway 无法可靠启动、后台预热中断模型准备的问题（[#223582](https://github.com/openclaw/openclaw/issues/223582)、[#218343](https://github.com/openclaw/openclaw/issues/218343)，由 @steipete 主导）
- 无破坏性变更标注

### 🧪 v2026.12.15-beta.2
- **防重复回复**：投递检查仍在重试时，OpenClaw 等待结果而非发送第二份回复（[#201525](https://github.com/openclaw/openclaw/issues/201525)）
- **定时任务改进**：命名会话中的定时任务现在会将结果和失败告警回传到创建它的聊天窗口

**解读**：beta 节奏加快（两天内两个 beta），说明团队正为下一个稳定版快速迭代，Gateway 启动链路是当前修复重点。

---

## 三、项目进展

今日 220 个 PR 被合并/关闭，主要推进方向：

**已关闭的重要 PR：**
- [#225024](https://github.com/openclaw/openclaw/pull/225024) — **Linux 更新可识别自定义配置目录下的 Node**：修复 `openclaw update` 误拒受支持的 shell Node（此前只查 `~/.config/systemd/user`），直接回应了升级失败类问题，评级 🦞 diamond lobster
- [#225603](https://github.com/openclaw/openclaw/pull/225603) / [#225602](https://github.com/openclaw/openclaw/pull/225602) — Slack 预览与 Gateway 自动化验证的测试基建重构，降低后续渠道开发成本
- [#207542](https://github.com/openclaw/openclaw/pull/207542) — 清理 Gateway 编码路径保护的重复断言，测试套件瘦身

**进入"待维护者审阅"状态的高价值 PR：**
- [#225373](https://github.com/openclaw/openclaw/pull/225373) — 修复 GitHub 项目访问检查将临时性故障（限流、网络抖动）误判为永久拒绝，定位到 `project-access.ts:150` 的过度捕获
- [#225323](https://github.com/openclaw/openclaw/pull/225323) — 修复桌面 Control UI 长文本粘贴卡片丢失 @收件人及其通知（消息丢失类）
- [#225503](https://github.com/openclaw/openclaw/pull/225503) — 后台进程退出观察从固定 5 秒轮询改为 250ms 内响应，显著改善对话唤醒延迟
- [#225448](https://github.com/openclaw/openclaw/pull/225448) — 沙箱部分清理增加超时上限，修复失败回合无限阻塞（安全敏感，需安全评审）

**整体评估**：今日合并量集中在测试基建、更新器健壮性和渠道修复，配合 3 个版本发布，项目在"发布工程质量"维度向前迈进明显；但 P0 级 Bug 修复尚未落地（见下节）。

---

## 四、社区热点

按评论数排序的今日最活跃讨论：

| 排名 | Issue | 评论数 | 核心诉求 |
|---|---|---|---|
| 1 | [#192547](https://github.com/openclaw/openclaw/issues/192547) Gateway 在受限 ARM64 主机上的启动内存 | 33 | 1 GiB 内存限制下 Gateway 就绪后、首次真实模型响应前 OOM。嵌入式/低成本部署场景需求强烈 |
| 2 | [#170997](https://github.com/openclaw/openclaw/issues/170997) memory FTS 增加 CJK bigram 分词器 | 14 | 中文 2 字词在 trigram 下 0 命中，中文用户记忆检索基本不可用，是国际化支持的标志性诉求 |
| 3 | [#181120](https://github.com/openclaw/openclaw/issues/181120) macOS Gateway 主线程阻塞于关闭 worker MessagePort | 13 | macOS 桌面用户遭遇间歇性无响应，附两次独立挂起的进程采样，证据质量高 |
| 4 | [#192688](https://github.com/openclaw/openclaw/issues/192688) 群聊空回复误发"couldn't finish this request" | 12 | Telegram 群场景下模型以空文本结束回合时错误地重试并发送报错，涉及群聊礼仪与 `NO_REPLY` 语义 |
| 5 | [#219387](https://github.com/openclaw/openclaw/issues/219387) lean profile 下 usage-refresh 失败拖垮无关回合 | 10 | 2026.12.10 回归：后台用量刷新失败会替换共享 worker host，导致"database connection was lost"级联失败 |

**热点分析**：讨论热度最高的三个方向——**资源受限部署**、**CJK 支持**、**macOS 稳定性**——分别代表三类用户画像：自托管极客、非英语市场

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

⚠️ 摘要生成失败。

</details>

---
*本日报由 [AI Agent Radar](https://github.com/yidasanqian/ai-agent-radar) 自动生成。*