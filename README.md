# 🚨 AI 服务定价、订阅与 ZDR（零数据留存）合规预警库

![Last Updated](https://img.shields.io/badge/最后更新-2026--12--07-blue)
![Update Cadence](https://img.shields.io/badge/更新周期-定期复核-brightgreen)
![ZDR Risks and Notices](https://img.shields.io/badge/风险与提示-12%20条-red)
![PRs Welcome](https://img.shields.io/badge/社区纠错-PR%20%2F%20Issue%20Welcome-orange)

本仓库持续追踪主流 AI 模型厂商、Coding 订阅计划、推理云及第三方中转站的 **ZDR（零数据留存）合规状态**、**真实定价**与**促销避坑信息**，旨在为开发者与团队提供快速排雷参考。

> [!CAUTION]
> **本期重点复核与增补（2026-12-07；v1.6 补记）**
> - **核心铁律**：「不用于训练」≠「零数据留存（ZDR）」，消费级/免费版套餐普遍不在 ZDR 保护范围内。
> - **极高风险**：**FreeBuff**（2026-12-26 起，特定模型 / 功能的数据可用于训练并可能转授或出售；不代表所有功能默认训练）、**DeepSeek 开放平台 API**（特定业务数据经加密与去标识化后可能用于模型训练；现行政策未证实「日志 ≥ 6 个月」或「无 DPA」）。
> - **高风险 / 链路隐患**：**MiniMax**（ZDR 仅 B2B 申请，计量 / 账单 / 运维日志仍保留）、**Swarms Cloud**（全档默认可能训练）、**Kling AI**（API 无 ZDR，消费端训练条款需核查）。
> - **本次核对**：OpenRouter 2026-11-22 公告所列处置量为下架 3 家 provider、移除 125 个端点的 ZDR 资格；这是公告时点的数量，不据此推断当前名单。Vercel 原预计 12-08 发布首批合作方报告，12-09 复核仍未确认三家进入审计档；Modal 独立审计摘要已公开，两者不等同。其余条目未在本次全量复核，不应理解为状态已确认无变化。
> - **增补核对**：12-10 复核 SubQ、Meta、Cloudflare 与 Google AI Ultra 第三方登录；12-09 补记覆盖 Google 托管 Claude 的留存分层、OpenCode 免费模型及 Batch、Modal 独立审计。此前补记覆盖 LLM Gateway 托管版 Responses / Batch、Kimi Hosted Agents、Nebius 缓存、SubQ 文件、GitHub Copilot 缓存及 Gemini Developer API 隐式缓存；此前已增补 Google Cloud Deferred、Bedrock、Claude Managed Agents 和 Fortytwo 对照。具体范围与来源见扫描表。
> - 12 条风险与留存提示及全量扫描表（本次仅复核部分事项，详见范围说明）见 👉 **[ZDR 服务商全量扫描](./ZDR_SCAN.md)**

---

## 📌 最近更新（Changelog）

- **2026-12-10（`v1.6` 补记 · 核实）**：用产品文档与合同复核 Groq、DeepInfra 和 DigitalOcean 的条件及例外；区分 Poe 临时聊天的消息与上传文件删除期限。

- **2026-12-10（`v1.6` 补记）**：更正 SubQ 自助开启条件，新增 Meta 直连团队 ZDR 及滥用例外，核实 Cloudflare 托管 Ember 路由、OpenCode 接入 Google AI Ultra 试点的适用条款。

- **2026-12-09（`v1.6` 补记）**：补充 Google Cloud 托管 Claude 的分模型留存、OpenCode Console 免费模型与 Batch 留存，并复核 Modal 独立审计与 Vercel 审计档的区别。
- **2026-12-09（`v1.6` 补记 · 复核）**：第三节补充核对。Scaleway 官方页面称默认零数据留存，Serverless 异常时可能临时保存请求内容最长 2 周（已注明）；fal.ai、OVHcloud、Hyperbolic、Portkey、Novita AI、STACKIT 所引页面本次无法核实，待复核；Parasail 所引隐私政策未见推理内容留存条款，本次无法核实，待复核。其余条目未复核。
- **2026-12-09（`v1.6` 补记 · 核实）**：第三节部分官方链接复核：Groq、RunPod 所引页面不支持表中结论，Cerebras、DeepInfra、DigitalOcean、Cloudflare 页面本次无法读取，均改为待复核；Fireworks、Baseten、Replicate、Nebius 与文档一致。其余条目未复核。
- **2026-12-09（`v1.6` 补记 · 修正）**：修正阿里百炼政策日期与 ZDR 范围、DeepSeek 训练表述，并将 Google 隐式缓存“最多 12 小时”标为待复核；其余条目沿用远端版本。
- **2026-12-08（`v1.6` 补记）**：核实 CodingPass 网关调查留存例外、OpenKodo 分路由上游留存及 Cloudflare AI Gateway 新建网关多上游路由默认值。
- **2026-12-07（`v1.6` 补记）**：全网复核 Leonardo Private Mode、Kimi 文件排除范围、Rev AI 现行安全页、LLM Gateway 标记内容例外与 Nebius 缓存边界。
- **2026-12-07（`v1.6` 补记）**：新增 LLM Gateway 托管版的 Responses、Batch 与企业 ZDR 留存边界。
- **2026-12-07（`v1.6` 补记）**：补充 Kimi Hosted Agents 的记忆历史与删除边界，以及 Nebius ZDR 下的 Serverless / 专用端点缓存差异。
- **2026-12-07（`v1.6` 补记）**：新增 SubQ 直连 API 的会话与文件留存边界；补充 GitHub Copilot 的 Gemini 缓存留存。
- **2026-12-05（`v1.6` 补记）**：补充 Google Cloud Deferred 异步调用的 7 天状态留存与 ZDR 例外。
- **2026-12-04（`v1.6` 补记）**：补充 OpenDesign 桌面遥测、OpenRouter Batch 与 DigitalOcean Signals 的留存例外。
- **2026-12-04（`v1.6` 补记）**：补充 Straitly 的 Responses 会话与错误日志例外，以及 OpenScale 账户级 ZDR 的既有记录删除影响。
- **2026-12-03（`v1.6` 补记）**：补充 Bedrock OpenAI PSP 预览的安全留存边界、Perplexity Orchestrator 的 Ergo 路由限制，以及 OpenCode Go 两款模型留存。
- **2026-12-03 (`v1.6`)**：增补 Google Cloud OpenAI 旗舰模型项目级 ZDR、Bedrock 推理与 Claude Managed Agents 会话留存边界，以及 Fortytwo 付费 / 免费端点对照。
- **2026-12-03 (`v1.5` 并行版本)**：本地定向复核 FreeBuff、DeepSeek 开放平台 API、Bedrock、Azure、Anthropic、Together、Modal、Vercel、MiniMax、OpenRouter、OpenAI、Google Cloud 与阿里百炼的官方材料；更正政策适用范围、配置前提、事件时点及审计状态。此次不是全量复核；未逐项复核的条目保留既有记录并标注为待复核。
- **2026-12-02 (`v1.5` 并行版本)**：远端记录，细化 Fireworks 推理 ZDR、Vercel BYOK 回退和 CodingPass 网关 / 上游留存范围；风险等级不变。此记录日期按远端历史保留，与 2026-12-03 本地 v1.5 并行，不合并改写。
- **2026-12-01 (`v1.4`)**：增量复核官方来源。主要变化：OpenRouter 推理商数据处理事件（下架 3 家 provider、取消 125 个端点 ZDR 资格、恢复须验证）；Vercel AI Gateway Audited ZDR 新档与 canary 审计；Anthropic EFS beta；阿里百炼留存政策更新；§九 新增对应官方来源；无变化条目保留原结论。
  > 历史记录说明：v1.4 为当时快照，其中 Vercel Audited ZDR 新档已公告，不代表首发 provider 已完成审计或已纳入该档；截至 2026-12-03，相关报告尚未确认发布，当前口径以 v1.5 / v1.6 正文为准。
- **2026-11-30 (`v1.3`)**：全量复核 80+ 厂商官方页面；更新 MiniMax B2B ZDR、腾讯混元三区域、智谱 Z.ai / bigmodel 拆分、Kling API / 消费端拆分、LinkModel / Charm Hyper 升级、SambaNova / Modal / Lambda / Novita 降级修正、Runway / Higgsfield 标准条款训练、§八 4 家升级并移入正文；清理无官方原文支持的表述与失效链接；无变化条目保留原结论。
- **2026-11-29 (`v1.2`)**：补充扫描 §三推理云 / GPU 云 / AI 网关与 §六语音 / 音视频 / 图像工具；更新 Baseten 异步队列 72h、Wafer 元数据 13 个月、Nebius 备份例外、Replicate 原文档修正、OVHcloud / GreenPT 措辞、AssemblyAI BAA 限定、ElevenLabs ZRM 端点、Runway、PixVerse / Vidu 升级、Black Forest Labs Managed API ZDR；无变化条目保留原结论。
- **2026-11-29 (`v1.1`)**：分层复核高风险与基础模型、聚合器、编程工具关键条目；更新智谱 ZDR 申请机制、腾讯混元国际站区域、OpenAI/Anthropic ZDR 扩展、Azure 滥用监控政策变更、Together 泄露事件、Atlas Cloud 口径、国产编程工具（通义灵码/Comate/CodeBuddy/Trae）数据承诺；无变化条目保留原结论。
- **2026-11-28 (`v1.0`)**：完成首次全量 ZDR 扫描，整理 12 条高风险置顶表；复核 9 家 Coding Plan 订阅与黑五/网一优惠避坑表。

---

## 📂 文档导航

四份主文档可单独查阅，也建议按 **「合规排雷 → 订阅比价 → 按量选型 → 促销避坑」** 顺序阅读：

| 文档 | 状态 / 复核日期 | 核心内容 | 适用场景 |
|---|---|---|---|
| **[ZDR_SCAN.md](./ZDR_SCAN.md)** | `v1.6` · 2026-12-07（含两条 v1.5 并行记录） | ZDR 判定图例、12 条风险与留存提示、全行业服务商分表、采购 6 问 | 合规排雷、安全评估、企业采购 |
---

## 🧭 按问题快速直达

| 你的问题 | 推荐直达 |
|---|---|
| 「公司/客户代码能不能发给某家模型？」 | [ZDR 扫描 · 风险与留存提示](./ZDR_SCAN.md#一风险与留存提示) |

---

## 🔄 更新机制与社区纠错

- **定时更新**：本仓库采用固定文件名原地更新，每次大版本复核会同步打 Git Tag（如 `v2026.11.28`）并记录在顶部 Changelog，方便追踪条款变动。
- **如何提交纠错 / 申诉**：厂商隐私政策与定价变动极快。如发现某厂商已上线正式 ZDR 页面或条款已变更，欢迎提交 **Issue 或 PR**，并附上**官方域名原文链接**（不采纳第三方博客或导航站转述）。

> [!NOTE]
> **口径与免责声明**
> 1. 所有文档均为**公开信息整理**，非官方发布，不构成法律或合规建议；采购前请以各平台官方页面、DPA 及业务条款为准。
> 2. ZDR 判定仅反映**平台自身公开承诺**，不替上游 Provider 背书；标 `❓` 表示未检索到官方说明，不代表其一定留存或一定合规。
> 3. 第三方中转站存在合规与资金风险，付费前请小额测试，切勿大额预付。
