# OpenClaw 生态日报 2026-12-21

> Issues: 177 | PRs: 500 | 覆盖项目: 4 个 | 生成时间: 2026-12-21 04:14 UTC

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

**日期：2026-12-21 | 仓库：[BigPizzaV3/CodexPlusPlus](https://github.com/BigPizzaV3/CodexPlusPlus)**

---

## 1. 今日速览

Codex++ 今日处于**高活跃、高吞吐**状态：24 小时内 26 条 Issues 更新（21 条关闭，关闭率约 81%）、39 条 PR 更新（38 条已合并/关闭），并连续发布 **v2.9.14-beta.2** 与 **v2.9.14-beta.3** 两个预发布版本。项目呈现典型的"快速迭代 + 快速响应"节奏——大量 12 月 17-19 日报告的 Bug 在 12 月 20 日集中关闭，社区反馈到修复的平均周期约 1-3 天。维护者 @BigPizzaV3 本人贡献了绝大多数修复 PR，同时社区贡献者（@koeria、@yrctw、@Chsier、@lulalaemmm 等）的 PR 也被积极合入，协作生态健康。当前待合并 PR 仅 1 条，积压压力小，但聚合模式冷却隔离（#3871）等新报告的架构级问题值得持续关注。

---

## 2. 版本发布

### [v2.9.14-beta.3](https://github.com/BigPizzaV3/CodexPlusPlus/releases)（预发布）
基于 `v2.9.14-beta.2` 的快速跟进修复版，聚焦**旁支会话保存初始化失败后的重试状态异常**：

- **修复 - 旁支会话保存重试一致性**：改为在生成保存标识、读取会话信息及生成分叉标题**全部成功后**再提交本地指纹缓存。此前若首次初始化失败，重试时会错误跳过初始化分支，导致保存请求缺少标识、时间戳或分叉标题。
- **修复 - 保留已写入后的重试复用行为**：维持原有标识生成机制与文件已写入后校验失败时复用原文件的逻辑，避免重复落盘。
- **优化 - 回归测试覆盖**：补充旁支保存初始化异常后重试场景的自动化回归用例。

对应 PR：[#3865 fix(inject): 旁支保存初始化全部成功后再提交缓存](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3865)

### [v2.9.14-beta.2](https://github.com/BigPizzaV3/CodexPlusPlus/releases)（预发布）
功能量较大的预发布版，三大方向：

- **繁体中文与多语言界面**：管理器与注入界面新增繁体中文及四项界面语言选择，切换实时生效、支持恢复原文，界面汉化开关同步驱动本地服务语言。（对应 PR [#3854](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3854)）
- **网关路由、压缩与模型目录增强**：按权重编辑并持久化自动组成员权重、可选跨重启恢复未过期的路由组会话绑定、按真实上游与会话隔离本地压缩缓存复用、一键上下文预设、按订阅重置时间排序、每模型显式工具模式导入与发布、可选 `/model` 列出聚合模型与模型组、代理重试等待预算、独立确认原生视频上传目标。（对应 PR [#3847/#3848](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3848)、[#3820](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3820)、[#3821](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3821)、[#3833](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3833) 等）
- **远程控制、SSH 与微信协作能力**：远程控制内置可选隧道、断线按序续传与离线消息防重发等。

**迁移注意事项**：
- 「强制中文界面」布尔开关自动迁移为 `codexAppForceChineseLocale` 多值选项（off/system/zh-CN/zh-TW），无需手动迁移程序（见 [#3854](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3854)）。
- beta 版本为预发布，生产用户建议等待正式版；从 beta.2 升级到 beta.3 无破坏性变更，为纯修复增量。

---

## 3. 项目进展

今日 38 条 PR 完成合并/关闭，项目在以下方向显著推进：

**协议与网关稳定性（今日最重投入）**
- [#3867](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3867) 修复 Responses WS 订阅额度耗尽被误归类为 502、导致未冷却与未切换候选的问题（Fixes [#3866](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3866)）。
- [#3845](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3845) 将 Responses WebSocket 消息/队列上限对齐至请求体配置（16 MiB 硬编码 → 128 MiB 可配置），补齐超限诊断（Fixes [#3844](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3844)）。
- [#3832](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3832) 为非 ASCII 模型别名生成纯 ASCII 传输路由标识，修复会话与压缩请求断连（Fixes [#3830](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3830)）。
- [#3838](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3838) 补齐 Codex 26.1201+ RPC 冷恢复上下文，修复首轮发送等待 60 秒的问题（Fixes [#3837](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3837)）。

**路由与配额**
- [#3848](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3848) 按权重/轮换选路时排除本地额度受限成员，避免权重倾斜（关联 [#3846](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3846)）。
- [#3851](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3851) 修复配额面板时钟滞后与历史竞态导致的用量信息偶现丢失（Fixes [#3849](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3849)）。

**功能落地**
- [#3854](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3854) 繁体中文完整支持与 Codex 介面语言选项（社区贡献者 @yrctw）。
- [#3827](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3827) Agent 协作网页端自动批准后续任务（@Chsier，Closes [#3828](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3828)）。
- [#3820](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3820) 一键 Codex 网关上下文预设；[#3821](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3821) 按下次配额重置时间排序订阅；[#3833](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3833) 可配置代理重试等待上限。

**体验修复**
- [#3826](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3826) 区分 Codex 自动更新换进程与意外停止，消除误报崩溃（Fixes [#3823](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3823)）。
- [#3824](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3824) Feature Lab 隐藏设置改经宿主 settings 服务读写，修复 Ultra 档位开关无法保存（Fixes [#3822](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3822)）。
- [#3818](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3818) 会话删除被分叉引用拦截时给出引用方标题与处理路径（改善 [#3796](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3796)）。
- [#3815](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3815) 过滤 DSH 不支持的 audio 输入模态，避免配置校验失败（Fixes [#3814](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3814)）。
- [#3842](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3842) 拦截虚拟账号证书参数不一致的已有 Codex 主进程，避免静默复用。
- 社区贡献：[#3836](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3836) 恢复纯 API 供应商余额手动刷新按钮、[#3834](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3834) 修复 Plus 降级显示并展示订阅截止日期（@Yuimi-chaya）。

**整体评估**：今日合并的 PR 覆盖了 12 月 17-20 日报告的绝大多数 Bug，v2.9.13 时期积累的稳定性债务（WS 断连、非 ASCII 别名、冷启动等待、误报崩溃）基本清偿完毕，项目正从"修 bug"阶段转入"beta 打磨"阶段。

---

## 4. 社区热点

- **[#3846 自动组「按权重」无法修改成员权重](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3846)**（7 条评论，已关闭）：今日讨论最热烈的 Issue。用户希望同一模型多供应商场景下按 3:1 等权重分流。已通过权重编辑 PR 与 [#3848](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3848)（排除额度受限成员避免权重倾斜）组合解决，并随 v2.9.14-beta.2 发布。**诉求分析**：多供应商负载均衡是聚合网关的核心场景，用户对路由策略的精细控制有强需求。

- **[#3819 远程控制跨网接入支持 OpenTunnel + 移动端重连体验](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3819)**（3 条评论，OPEN）：用户对比 OpenCode Android，指出当前 iroh QUIC + N0 公共中继方案在连接时长、首屏加载、网络切换恢复上存在差距，并给出了源码级分析。**诉求分析**：移动办公场景下"随时随地接管家里任务"是高频刚需，用户质量高（附代码线索），是路线图级信号。

- **[#3871 聚合模式冷却状态未隔离](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3871)**（1 条评论，OPEN，今日新建）：普通 ChatGPT 模型 429 后，网关将所有上游 Key 标记冷却（约 4694 秒），连带阻断 DeepSeek 等其他模型与 codex-auto-review 自动审批。**诉求分析**：冷却/熔断粒度是网关架构问题，影响聚合模式的可用性承诺，建议优先处理。

- **[#3866 Responses WS 额度耗尽后仍连续命中同一账号](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3866)**（已关闭）：29 秒和 94 秒后其他会话仍首选已耗尽账号 A 并失败。已由 [#3867](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3867) 修复，社区贡献者 @koeria 另提交了更泛化的 [#3872](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3872)（待合并）。**诉求分析**：多账号池的故障转移时效性直接决定订阅用户的体验下限。

---

## 5. Bug 与稳定性

按严重程度排列（今日报告/更新）：

| 严重度 | Issue | 状态 | Fix PR |
|---|---|---|---|
| 🔴 高 | [#3871](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3871) 聚合模式冷却未隔离，额度耗尽连带阻断所有模型与自动审批 | OPEN | 暂无 |
| 🔴 高 | [#3866](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3866) WS 订阅额度耗尽误归类 502，跨会话重复命中已耗尽账号 | 已关闭 | [#3867](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3867) ✅ 已合并；泛化修复 [#3872](https://github.com/BigPizzaV3/CodexPlusPlus/pull/3872) 待合并 |
| 🟠 中 | [#3870](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3870) DeepSeek 思考段 `<think>` 标签泄漏为普通 output_text（协议转换） | OPEN | 暂无 |
| 🟠 中 | [#3858](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3858) 桌面端间歇卡顿：侧栏滚动 100-127ms 长帧 + helper 只读轮询 CPU 突发（135 次/分钟） | OPEN | 暂无 |
| 🟠 中 | [#3861](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3861) WS 大图请求约 32 秒后 502，疑似上游发送超时 | 已关闭 | 关联 #3845 容量修复后仍复现，需进一步跟进 |
| 🟡 低 | [#3869](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3869) / [#3868](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3868) Skydive 更新后无法使用（重复提交） | 一开一关 | 暂无 |
| 🟡 低 | [#3859](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3859) 虚拟账号下 Feature Lab Persistent 开关与新会话账号偏好不一致 | 已关闭 | 暂无（需确认修复方式） |

**今日已关闭的历史 Bug**（均随 beta.2 或 PR 修复）：[#3844](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3844) WS 周期性断连、[#3837](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3837) 首轮发送等待 60 秒、[#3830](https://github.com/BigPizzaV3/CodexPlusPlus/issues/3830) 非 ASCII 别名

</details>

---
*本日报由 [AI Agent Radar](https://github.com/yidasanqian/ai-agent-radar) 自动生成。*