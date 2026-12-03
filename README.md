# 🚨 AI 服务定价、订阅与 ZDR（零数据留存）合规预警库

![Last Updated](https://img.shields.io/badge/最后更新-2026--12--03-blue)
![Update Cadence](https://img.shields.io/badge/更新周期-定期复核-brightgreen)
![ZDR High Risk](https://img.shields.io/badge/高风险警示-12%20条-red)
![PRs Welcome](https://img.shields.io/badge/社区纠错-PR%20%2F%20Issue%20Welcome-orange)

本仓库持续追踪主流 AI 模型厂商、Coding 订阅计划、推理云及第三方中转站的 **ZDR（零数据留存）合规状态**、**真实定价**与**促销避坑信息**，旨在为开发者与团队提供快速排雷参考。

> [!CAUTION]
> **本期高风险速览（2026-12-03 复核）**
> - **核心铁律**：「不用于训练」≠「零数据留存（ZDR）」，消费级/免费版套餐普遍不在 ZDR 保护范围内。
> - **极高风险**：**FreeBuff**（广告支持、默认用于训练且可转授权 / 出售、训练数据不可撤回）、**DeepSeek**（境内存储、日志 ≥ 6 个月、去标识化数据可能用于训练、无 DPA/ZDR）。
> - **高风险 / 链路隐患**：**MiniMax**（ZDR 仅 B2B 申请，计量 / 账单 / 运维日志仍保留）、**Swarms Cloud**（全档默认可能训练）、**Kling AI**（API 无 ZDR，消费端训练条款需核查）。
> - **本期变化**：复核 Google Cloud OpenAI 旗舰模型项目级 ZDR、Bedrock 推理与 Claude Managed Agents 会话的留存边界，新增 Fortytwo 付费／免费端点对照。 既有 12 条置顶警示不变，历史复核见下。
> - 完整 12 条高风险清单与 80+ 厂商逐条核查见 👉 **[ZDR 服务商全量扫描](./ZDR_SCAN.md)**

---

## 📌 最近更新（Changelog）

- **2026-12-03 (`v1.6`)**：复核 Google Cloud OpenAI 旗舰模型项目级 ZDR、Bedrock 推理与 Claude Managed Agents 会话的留存边界，新增 Fortytwo 付费／免费端点对照。
- **2026-12-02 (`v1.5`)**：细化 Fireworks 推理 ZDR、Vercel BYOK 回退和 CodingPass 网关/上游留存范围；风险等级不变。
- **2026-12-01 (`v1.4`)**：增量复核官方来源。主要变化：OpenRouter 推理商数据处理事件（下架 3 家 provider、取消 125 个端点 ZDR 资格、恢复须验证）；Vercel AI Gateway Audited ZDR 新档与 canary 审计；Anthropic EFS beta；阿里百炼留存政策更新；§九 新增对应官方来源；无变化条目保留原结论。
- **2026-11-30 (`v1.3`)**：全量复核 80+ 厂商官方页面；更新 MiniMax B2B ZDR、腾讯混元三区域、智谱 Z.ai / bigmodel 拆分、Kling API / 消费端拆分、LinkModel / Charm Hyper 升级、SambaNova / Modal / Lambda / Novita 降级修正、Runway / Higgsfield 标准条款训练、§八 4 家升级并移入正文；清理无官方原文支持的表述与失效链接；无变化条目保留原结论。
- **2026-11-29 (`v1.2`)**：补充扫描 §三推理云 / GPU 云 / AI 网关与 §六语音 / 音视频 / 图像工具；更新 Baseten 异步队列 72h、Wafer 元数据 13 个月、Nebius 备份例外、Replicate 原文档修正、OVHcloud / GreenPT 措辞、AssemblyAI BAA 限定、ElevenLabs ZRM 端点、Runway、PixVerse / Vidu 升级、Black Forest Labs Managed API ZDR；无变化条目保留原结论。
- **2026-11-29 (`v1.1`)**：分层复核高风险与基础模型、聚合器、编程工具关键条目；更新智谱 ZDR 申请机制、腾讯混元国际站区域、OpenAI/Anthropic ZDR 扩展、Azure 滥用监控政策变更、Together 泄露事件、Atlas Cloud 口径、国产编程工具（通义灵码/Comate/CodeBuddy/Trae）数据承诺；无变化条目保留原结论。
- **2026-11-28 (`v1.0`)**：完成首次全量 ZDR 扫描，整理 12 条高风险置顶表；复核 9 家 Coding Plan 订阅与黑五/网一优惠避坑表。

---

## 📂 文档导航

四份主文档可单独查阅，也建议按 **「合规排雷 → 订阅比价 → 按量选型 → 促销避坑」** 顺序阅读：

| 文档 | 状态 / 复核日期 | 核心内容 | 适用场景 |
|---|---|---|---|
| **[ZDR_SCAN.md](./ZDR_SCAN.md)** | `v1.6` · 2026-12-03 | ZDR 判定图例、12 条高风险置顶、全行业服务商分表、采购 6 问 | 合规排雷、安全评估、企业采购 |
---

## 🧭 按问题快速直达

| 你的问题 | 推荐直达 |
|---|---|
| 「公司/客户代码能不能发给某家模型？」 | [ZDR 扫描 · 高风险置顶表](./ZDR_SCAN.md#一高风险与默认留存警示) |

---

## 🔄 更新机制与社区纠错

- **定时更新**：本仓库采用固定文件名原地更新，每次大版本复核会同步打 Git Tag（如 `v2026.11.28`）并记录在顶部 Changelog，方便追踪条款变动。
- **如何提交纠错 / 申诉**：厂商隐私政策与定价变动极快。如发现某厂商已上线正式 ZDR 页面或条款已变更，欢迎提交 **Issue 或 PR**，并附上**官方域名原文链接**（不采纳第三方博客或导航站转述）。

> [!NOTE]
> **口径与免责声明**
> 1. 所有文档均为**公开信息整理**，非官方发布，不构成法律或合规建议；采购前请以各平台官方页面、DPA 及业务条款为准。
> 2. ZDR 判定仅反映**平台自身公开承诺**，不替上游 Provider 背书；标 `❓` 表示未检索到官方说明，不代表其一定留存或一定合规。
> 3. 第三方中转站存在合规与资金风险，付费前请小额测试，切勿大额预付。