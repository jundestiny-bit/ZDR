# AI 服务零数据留存（ZDR）速查

查一家服务是否保留提示词、代码或输出，先看具体产品和调用方式。**不用于训练，不等于不留存。** [完整扫描与评级](./ZDR_SCAN.md) · [采购前的 6 个问题](./ZDR_SCAN.md#72-采购时的-6-个核查问题)

<a id="non-zdr"></a>

## 哪些服务不适合要求零留存的请求？

| 服务及范围 | 会留下什么？ |
| --- | --- |
| **百度千帆** · 托管服务 | 输入、输出和知识文档不用于训练，但可为排障、风控等目的存储；未给出固定期限。[扫描 §一](./ZDR_SCAN.md#一风险与留存提示) |
| **商汤 SenseNova** · 托管服务 | 服务期及约定缓冲期内存储业务数据。不要与私有化部署混为一谈。[扫描 §二](./ZDR_SCAN.md#二基础模型厂商--官方云-api) |
| **美团 LongCat** · 国内站 | 保留问答历史；去标识化的输入和回复可用于训练，拒绝训练需联系客服。[隐私政策](https://longcat.ai/privacy/zh/privacy-policy/) |
| **HiAPI** · 托管生成；**Autom** · `autom.dev` API | HiAPI 的临时生成文件约 7 天，持久文件留到删除，静态文件永久保存；Autom 的完整请求日志保留 3 个月。[扫描 §四](./ZDR_SCAN.md#四聚合器--中转--代理--第三方网关) |
| **Swarms Cloud** · 各云套餐的默认设置 | 默认可使用 Agent 交互与补全做训练或评测；退出只影响新数据，不等于删除历史。[扫描 §一](./ZDR_SCAN.md#一风险与留存提示) |

**只限指定模型或路由：** OpenCode Console 的 [Muse Ember 1.1 Free](https://opencode.ai/docs/console/models/#privacy) 不训练，但留存 30 天；Fortytwo 直连的 [Flash 1017 `:free`](https://docs.fortytwo.network/docs/data-handling) 收集输入和输出，可用于训练，不能与默认内容 ZDR 的付费同名模型混用结论。

<details>
<summary>更多无公开 ZDR 承诺的服务，以及暂不能判定的情况</summary>

- **有内容留存或数据使用条款：** [PoYo、APIXO、Muapi、GlobalGPT、DeepAI](./ZDR_SCAN.md#四聚合器--中转--代理--第三方网关) 和 [Stability AI](https://stability.ai/privacy-policy)。各家的保留期限、训练用途及退出机制不同，详见对应条目。
- **没有公开承诺，不等于已查实保存请求：** [七牛云用户协议](https://www.qiniu.com/agreements/user-agreement)将 AI 内容期限交由另行公布的政策决定；[Leonardo AI 的 Private Mode](https://intercom.help/leonardo-ai/en/articles/8044029-private-public-images)控制作品是否公开，不是 ZDR 承诺。
- **不能一律列为“不支持”：** [MiniMax](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124) 可由 B2B 客户申请；[DeepSeek 境内开放平台 API](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) 的 ZDR 状态待核实；[FreeBuff](https://freebuff.com/privacy-policy) 标注 2026-12-26 生效的条款仅限部分模型或功能。

</details>

## 查完整条款

[风险与留存提示](./ZDR_SCAN.md#一风险与留存提示) · [全部厂商与评级图例](./ZDR_SCAN.md#判定图例) · [按产品核查](./ZDR_SCAN.md#七特别标注与采购核查清单) · [官方来源](./ZDR_SCAN.md#九主要官方来源)

网关的承诺不自动覆盖上游。请逐项核对套餐、端点，以及文件、缓存、Batch 和 Agent 会话是否在内。评级反映公开承诺，`❓` 表示未找到足够证据，不表示一定留存。

## 最近更新

最近一次增量复核：**2026-12-10**（`v1.6` 补记），只覆盖日志所列条目，不代表所有厂商已于当天复核。

<details>
<summary>查看完整变更记录（含两条 v1.5 并行记录）</summary>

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

</details>

## 纠错与使用说明

请用 Issue 或 PR 提交修订，注明产品、套餐或端点，并附**官方原文链接**。扫描表使用固定文件名原地更新；大版本以 Git Tag 留档（如 `v2026.11.28`）。

本库整理公开资料，不构成法律或合规建议；采购前请以官方条款、DPA 和合同为准。使用第三方中转服务前请小额测试，避免大额预付。
