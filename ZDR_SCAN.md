# 🛡️ ZDR（Zero Data Retention）服务商合规扫描

![Version](https://img.shields.io/badge/版本-v1.0%20全量扫描-blue)
![Scan Date](https://img.shields.io/badge/扫描日期-2026--11--28-informational)
![High Risk](https://img.shields.io/badge/高风险项-12-red)
![PRs Welcome](https://img.shields.io/badge/社区纠错-PR%20%2F%20Issue%20Welcome-orange)

> **快速跳转**：[判定图例](#判定图例) · [一、高风险警示](#一高风险与默认留存警示) · [二、基础模型](#二基础模型厂商--官方云-api) · [三、推理云与网关](#三推理云--gpu-云--ai-网关) · [四、聚合器与中转](#四聚合器--中转--代理--第三方网关) · [五、编程工具](#五编程工具--订阅计划) · [六、语音与创意](#六语音--音视频--图像工具) · [七、双口径与采购核查](#七特别标注与采购核查清单) · [八、未知与不适用](#八未知及不适用-zdr-判定的平台) · [九、官方来源](#九主要官方来源)

> [!IMPORTANT]
> **阅读前必读（口径与覆盖原则）**
> 1. **「不训练」≠「零留存（ZDR）」**：绝大多数厂商仍会保留 30–90 天请求元数据或滥用日志。
> 2. **常见排除项**：Batch、Files、Agents、RAG、Stateful 有状态接口，以及**免费 / 消费级套餐**通常不在 ZDR 范围内。
> 3. **覆盖原则**：覆盖三份来源文档（`AI_CODING_PLANS_COMPARISON`、`AI_SERVICES_PRICING_AND_SELECTION`、`black-friday-2026-ai-deals`）中出现的所有厂商；能定位官方域名 ZDR 页的按图例判定，找不到官方页的一律标 `❓`，不推测、不采信第三方导航站。
> 4. **免责提示**：本文为公开资料快照，合规采购前请务必以官方页面原文、DPA 和业务条款为准。

<details>
<summary><b>🕒 查看版本变更日志（Changelog）</b></summary>

- **2026-11-28 (`v1.0`)**：首版全量扫描，覆盖基础模型、推理云、网关、聚合器、编程工具、语音与音视频工具；合并原补充扫描章节（原 §9）与全部官方来源链接，便于后续定期原地更新与 `git diff` 追踪。

</details>

---

## 判定图例

| 标记 | 含义 |
| :---: | :--- |
| ✅ | **明确开关**：用户可自助开启，或按请求参数 / 请求头开启 |
| 🟢 | **官方 ZDR**：默认零留存或合同级 ZDR，但非自助开关 |
| 🟡 | **部分 / 有条件**：仅企业版、仅部分端点 / 区域，或只承诺「不落盘 / 不训练」但未使用 ZDR 术语 |
| ❌ | **无公开 ZDR**：明确留存、默认训练或无任何零留存承诺 |
| ❓ | **未知**：未找到官方 ZDR 说明（暂按非 ZDR 假设处理） |

---

## 一、高风险与默认留存警示

> [!CAUTION]
> 以下按风险等级排序。涉及客户代码、身份信息或合规采购时，请先核对本表；标为 **极高 / 高** 的条目在默认配置下即构成明确的数据留存或训练风险。

| # | 服务商 | 风险等级 | 关键事实（基于公开条款 / 报道） | 处理建议 |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **FreeBuff** | 🔴 极高 | 广告支持、训练用户数据、手机 / 身份验证最长留 3 年、删除不彻底、设备权限过大 | 严禁传入任何敏感代码 / 客户数据 |
| 2 | **DeepSeek** | 🔴 极高 | 境内存储、网络日志 ≥ 6 个月、去标识化后训练、无 DPA、无 ZDR | 视为强合规风险；敏感场景勿用 |
| 3 | **MiniMax** | 🟠 高 | 无官方 ZDR；有报道称 ZDR 转发请求仍记录 URL；OpenRouter 曾移除 125 个端点 | 「声称 ZDR 但链路留痕」典型，需逐链路核查 |
| 4 | **Swarms Cloud** | 🟠 高 | 默认可能用于训练，需手动关「No Data Tracking」；留存按套餐 | 默认按非 ZDR 处理 |
| 5 | **Kling AI（可灵）** | 🟠 高 | 默认可将输入 / prompt / 生成媒体用于训练，需邮件 opt-out；保留期「必要即留存」 | 默认训练 + 无 ZDR |
| 6 | **百度千帆** | 🟡 中高 | 无 ZDR；隐私政策提到复核短对话片段 | 敏感内容避免 |
| 7 | **智谱 bigmodel.cn** | 🟡 中高 | 默认条款与 `api.z.ai` 不同，免费 / 个人可能训练；易误以为「智谱全系 ZDR」 | 国内站按非 ZDR 假设 |
| 8 | **腾讯混元** | 🟡 中 | 仅国际站法兰克福 / 硅谷有 ZDR，国内站无 | 跨境 / 区域差异需确认 |
| 9 | **OpenDesign** | 🟡 中 | 官方 FAQ 明确「不要把 ZDR 当承诺」；云网关仍处理数据 | 本地优先 / BYOK 才可控 |
| 10 | **硅基流动 / 七牛云 / SCNet / SenseNova** | 🟡 中 | 无正式 ZDR；元数据 / 安全审查 / 去标识化训练属例外 | 逐条确认例外条款 |
| 11 | **HiAPI / Autom / InVideo** | 🟡 中 | 明确长保留：7 天输出、90 天完整日志、12 个月服务器日志、7 年支付记录 | 与 ZDR 相反，勿当 ZDR 用 |
| 12 | **Fireworks（历史事件）** | ℹ️ 提示 | 曾有 Notion AI 聊天在 ZDR 范围之外被持有的报道（事件，非当前政策） | ZDR 声明 ≠ 全链路无留存；需问清 batch / 日志 / 监控 / 子处理商 |

---

## 二、基础模型厂商 / 官方云 API

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **OpenAI** | ✅ 需审批 | 付费 / 企业 API | 销售开通；Settings → Organization → Data controls；默认滥用日志 30 天；ChatGPT 消费端不覆盖；部分端点 / 功能排除 |
| **Anthropic** | ✅ 需审批 | 付费 / 企业 API | 按组织开通；仅 Claude API；Free / Pro / Max 消费端不覆盖；部分模型要求 30 天留存；batch / code execution 排除 |
| **Google Gemini / Vertex** | 🟡 | Vertex / 企业可配 | Vertex AI / Agent Platform 有 ZDR；Gemini Developer API 不保证；Grounding 3 天、Maps 30 天、隐式缓存 24h；AI Studio 免费非 ZDR |
| **AWS Bedrock** | 🟢 | 付费企业，默认较好 | `data_retention_mode` 默认 ZOA；部分模型需额外审批；EFS 用于 Anthropic；`store:false` 不等于 ZDR |
| **Azure OpenAI（Microsoft）** | 🟡 | 企业 EA / MCA | 无自助；需 Limited Access + Modified Abuse Monitoring；默认 30 天；有状态功能仍持久化 |
| **Mistral** | 🟡 | 付费 API | 仅 pay-as-you-go 的 stateless 端点；默认 30 天；需向 support 申请；有状态产品排除 |
| **Cohere** | 🟢 / 🟡 | 企业 | Model Vault 默认 ZDR（Standard / Encrypted）；原生 API 仅企业协议；默认 30 天；用量数据仍保留 |
| **xAI** | ✅ 自助 | 付费 / 团队 | Console 团队级 ZDR 开关；默认 30 天；SuperGrok 消费端无；开启后有状态功能禁用 |
| **AI21 Labs** | 🟡 / ❓ | 企业 | 官方资料提到「Traceless Mode」为企业能力，但公开的端到端保留、日志和第三方子处理细节未完整检索；不可据此推定所有 Jamba API 默认 ZDR |
| **DeepSeek** | ❌ | 全部 | 境内存储；网络日志 ≥ 6 个月；去标识化后可用于训练；无 DPA、无 ZDR。**高风险** |
| **智谱 Z.ai / bigmodel.cn** | 🟡 | 企业 vs 免费 / 个人 | `api.z.ai` 有企业级「不留存」选项；`bigmodel.cn` 默认条款不同，可能用于训练；Batch / File 排除。**付费与免费两套口径** |
| **Moonshot Kimi** | 🟡 | 企业申请 | 有官方 ZDR 页面，仅企业按需开通；Batch、文件、托管 Agent、第三方排除；Kimi Code 消费端无 |
| **MiniMax（含海螺 Hailuo）** | ❌ | 全部 | 无官方 ZDR；有报道称 ZDR 转发请求仍记录 URL；OpenRouter 曾移除 125 个端点。**高风险**。注：`MiniMax3.org`、`freeimagetovideo.ai` 的 BLACKFRIDAY 为第三方站、声明与 MiniMax 无关 |
| **阿里百炼 / Model Studio（Qwen 通义）** | 🟡 | 国际站企业 | 官方 ZDR 仅国际版企业、非中国大陆区域、workspace 级；默认 30 天；第三方模型 / batch / async / Agent / RAG / Playground 排除；国内 / 免费无 |
| **火山方舟 / 字节 ByteDance（豆包、Seedance）** | 🟢 / 🟡 | 默认零留存 | 官方称「推理会话数据零留存」为默认；但可选功能、日志、监控、Managed Agents 会存；异常告警留存；非绝对 ZDR |
| **百度千帆** | ❌ | 全部 | 无官方 ZDR；隐私政策提到复核短对话片段；`store` 有状态；私有化部署可绕开 |
| **腾讯云混元** | 🟡 | 国际站企业 | 仅国际站 Frankfurt / Silicon Valley 区域有 ZDR；国内站无；区域差异明显 |
| **商汤 SenseNova** | ❌ | 全部 | 无 ZDR；标准留存窗口；去标识化后的 prompt / output 可用于改进 / 开发模型；私有化部署是隔离路径 |
| **阶跃星辰 / StepFun** | ❓ | — | 三份来源文档中「阶跃星辰」与 Step 5 系列仅出现在 OpenCode / Coding Plan 目录。11-28 检索：官网有[隐私政策](https://www.stepfun.com/privacy)与[开放平台用户协议](https://platform.stepfun.com/docs/zh/legal/user-agreement)，但两者抓取时需 JS 渲染、未读到留存条款；[文档中心](https://platform.stepfun.com/docs/zh)未提留存 / 训练。未确认 ZDR，按未知处理 |
| **小米 / Xiaomi（MiMo）** | ❓ | — | MiMo-V2.6-Flash 等出现在 OpenCode 额度表。11-28 检索：未找到小米大模型开放平台独立的 ZDR / 留存条款页，适用的是小米开放平台[统一隐私政策](https://dev.mi.com/)；无 ZDR 术语，按未知处理 |
| **SiliconFlow 硅基流动** | 🟡 | 默认不持久化 | 官方 FAQ 称交互数据不持久化，但元数据保留；内容安全审查 / 明文日志为例外；无正式 ZDR、无 DPA |
| **七牛云** | ❌ | 全部 | 无正式 ZDR；FAQ 称不存对话 / 敏感数据、不训练；自有文章承认无明确零留存承诺 |
| **Together AI** | 🟡 | 组织级 | 有 prompt storage 开关；但 HTML 与 `.md` 文档互相矛盾（一处称新组织默认 ZDR）；关闭后 passthrough 模型不可用；元数据保留 |
| **Fireworks AI** | 🟢 / 🟡 | 企业 | 开源模型默认 ZDR；企业可账户级开关；Batch API、Responses `store=True` 排除；元数据记录；曾有 Notion AI 聊天在 ZDR 之外被持有的报道（事件，非当前政策） |
| **Groq** | ✅ 自助 | 免费 + 付费 | Data Controls 可 opt-in ZDR；默认不留存、但保留 30 天可靠性 / 滥用日志；batch / 微调留存；美国存储 |
| **Hugging Face** | 🟡 / ❓ | 仅路由层 | 路由层不存 request / response body；下游 provider 各自政策；debug 日志 30 天；无统一 ZDR 术语 |
| **Ollama Cloud** | 🟢 | 云模型 | Cloud FAQ：瞬时处理、不存、不记、不训练；要求上游合作方具备 no-logging / no-training / ZDR；本地模型不外发 |

---

## 三、推理云 / GPU 云 / AI 网关

> [!TIP]
> **本类核心结论**
> - **推理云普遍将 ZDR 作为默认卖点**：Cerebras、SambaNova、Baseten、Modal、Wafer、DeepInfra、Novita、Nebius、Hyperbolic、Parasail 均默认不留存 / 不训练，无需企业加购。
> - **Vercel Audited ZDR 是目前最强的第三方验证**：由独立审计检查源码、基础设施与实时流量，首批伙伴 Baseten、Modal、Wafer，比厂商自述更可信。
> - **网关层 ZDR ≠ 全链路**：Cloudflare 仅覆盖 Unified Billing；Vercel 仅覆盖其路由到的 provider；Portkey 需企业配置。
> - **GPU 云多为「短保留」而非 ZDR**：Replicate 默认 1 小时、fal.ai 默认 90 天、RunPod 无正式 ZDR、Lambda 需核实当前服务状态。

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **Cerebras** | 🟢 官方默认 | API | 不保留 prompt / completion；prompt cache 仅内存（约 5–60 分钟）；只留账号 / 计费 / 用量；美国基础设施 |
| **SambaNova** | 🟢 官方 | 云 / 专属 / 本地 | 不存 prompt / completion、不训练；支持气隙部署；SOC2 / ISO27001 |
| **Baseten** | 🟢 默认 | Model APIs / 同步 Dedicated | 默认 ZDR；异步推理会在存储中排队最多 24h；不训练客户数据；可拒绝第三方 / 政府调取内容 |
| **Modal** | 🟢 默认 | Servers / Endpoints / Model APIs | 请求 / 响应不落盘；但 `stdout` / `stderr` 容器日志按套餐保留，需自行确保代码不打印 payload |
| **Wafer** | 🟢 默认且不可关 | Serverless | 所有请求内容 ZDR；仅留元数据；prompt cache 只在 GPU 内存；无第三方 fallback；Vercel Audited ZDR 伙伴 |
| **DeepInfra** | 🟢 / 🟡 | API | 内存处理、完成即删、不训练；第三方模型（Google / Anthropic）、批量推理、图像输出短暂保留为例外 |
| **Novita AI** | 🟢 / 🟡 | 全部端点 | 默认 ZDR、不训练；但 ToS 明确不覆盖第三方 Model Provider；元数据 6 个月–2 年 |
| **Nebius Token Factory** | ✅ 组织级 | 企业 | 账户设置开启 ZDR，覆盖组织内所有项目 / 端点；元数据与可观测数据不在 ZDR；区域固定 |
| **Hyperbolic** | 🟢 | Serverless | 默认零留存、不训练；例外：用户点赞 / 点踩的对话会作为反馈保留 |
| **Parasail** | 🟢 | Serverless / Dedicated | 不存储 / 不记录 Input；可检查 prompt 与用量元数据；法律保全例外 |
| **fal.ai** | 🟡 需销售 | 推理 | 非默认；默认保留 90 天；可用 `X-Fal-Store-IO: 0` 或账户级关闭；CDN 文件、30 天日志需另行控制 |
| **RunPod** | ❌ / 🟡 | GPU 云 | 无正式 ZDR 品牌；容器盘临时、主机不得查看；需 DPA 约定；SOC2 / HIPAA / ISO27001 |
| **Replicate** | 🟡 | API | 默认 1 小时后删除，不是 ZDR；模型页有「not retained / not trained」徽章；Web UI 预测默认长期保留 |
| **Lambda** | 🟢 / 🟡 | Inference API | 官方称不保留、不训练、完成即删；但有消息称服务将转向专属 GPU，需核实当前状态 |
| **Lepton / NVIDIA DGX Cloud** | ❓ | — | ZDR 仅见第三方目录，官方未见明确 ZDR 条款；按未知处理 |
| **Vercel AI Gateway** | ✅ / 🟢 | Pro / Enterprise | 默认 ZDR；团队级开关 + 请求级 flag；fallback 不会切到非 ZDR provider；推出 Audited ZDR，首批 Baseten / Modal / Wafer |
| **Cloudflare AI Gateway** | 🟡 | Unified Billing | 仅「Cloudflare 托管凭据 + Unified Billing」的请求走 ZDR；BYOK 不覆盖；网关日志默认开，需单独关 |
| **Portkey** | 🟡 | 企业 | 提供 ZDR 选项与客户 VPC；无公开逐条 ZDR 政策；prompt caching 声称兼容 ZDR |
| **DigitalOcean GenAI** | 🟢 / 🟡 | 平台 | 自托管模型不存输入 / 输出；OpenAI 走 OpenAI ZDR、Anthropic 默认 Zero Retention；Files API 有状态，不属 ZDR |
| **OVHcloud AI Endpoints** | 🟢 | 欧洲 | 官方 ZDR，仅留计费数据；注意 OVHcloud AI Assistant 聊天会留最多 6 个月 |
| **Scaleway Generative APIs** | 🟢 | 欧洲 | 默认 ZDR；batch 任务临时存最多 24h；滥用 / 故障调查可留完整 HTTP 内容最多 2 周 |
| **STACKIT AI Model Serving** | 🟢 | 德国 / 奥地利 | 不存客户请求数据，仅计费；不训练；ISO27001；措辞是「不存储」而非 ZDR 标签 |
| **GreenPT** | 🟢 / 🟡 | 欧盟 API | API / 语音输入仅内存处理 ZDR；Web 聊天保留至删除、最长 12 个月；EU 托管、可签 DPA |

---

## 四、聚合器 / 中转 / 代理 / 第三方网关

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **OpenRouter** | ✅ 自助 | 账户 / 请求级 | 账户隐私设置、guardrails、请求 `provider.zdr:true`；有 provider 日志表；未知 provider 默认按「留存 + 训练」处理；插件 / 工具不覆盖；元数据仍存 |
| **Perplexity** | 🟡 | 企业协议 | 非默认；Embeddings API 默认 ZDR；ZDR 下 Batch 403；Agent API 持久化状态；免费非 ZDR |
| **Poe** | 🟡 | Enterprise | 消费端非默认 ZDR；Enterprise 有 ZDR 条款 / 审计日志；第三方 bot 可能训练，看隐私盾图标 |
| **AiHubMix** | ❓ | — | 未检索到该站官方 ZDR / 留存政策；仅见通用 ZDR 科普；按「未知」处理 |
| **lmuai 灵眸AI** | 🟡 | 全站 | 官方隐私文档称 prompt / response 仅内存处理、不落盘、不训练；元数据 / 错误日志 90 天；账号数据保留至注销后 30 天；未使用 ZDR 术语 |
| **PrimeRouter** | 🟡 | 全站 | 默认不持久化 prompt / completion；元数据 90 天；TEE / 加密会话；上游政策仍适用；非正式 ZDR 术语 |
| **SCNet 国家超算互联网** | ❌ | 全部 | 有隐私政策 / 用户协议，但无 ZDR 标签或承诺；第三方导航站把它与 ZDR 平台并列，属混淆 |
| **PoYo** | ❌ | 全部 | 保留个人数据、API 请求日志、生成历史；生成媒体仅临时保存；删除需联系 support，非默认 |
| **HiAPI** | ❌ | 全部 | 反向案例：请求日志、输出默认保留 7 天；付费层反而持久化；无 ZDR |
| **CometAPI** | 🟡 | 全站 | 官方称不存 / 不训练 prompt / completion；元数据日志；香港法域；无认证；未用正式 ZDR 术语 |
| **APIXO** | ❌ | 全部 | 按需保留；第三方 provider；临时路由存储；部分 URL 保留 15 天 |
| **LinkModel** | 🟡 | 默认自称 | 宣称 prompt / output 默认零留存；隐私政策称不训练、上传媒体限期自动删除；但保留使用日志；无独立验证 |
| **Muapi** | ❌ | 全部 | 数据保留至账户生命周期 + 政策期；AWS S3；子处理商；细节不透明 |
| **Autom** | ❌ | 全部 | 完整 API 请求日志保留 90 天；90 天后仍留元数据；无 ZDR |
| **302.AI** | 🟡 | 部分 | FAQ 称机器人信息本地 / 不存服务器、有隐身模式；prompt 仍转发上游；账号数据保留；非正式 ZDR |
| **GlobalGPT** | ❌ | 全部 | 无统一 ZDR；provider 级 ZDR 需审批；删号不保证彻底清除；「不训练」不等于零留存 |
| **DMXAPI** | 🟡 | 全站 | 官方称不记录 / 不存储对话内容，仅 token 日志、不出售；账号日志保留；无正式 ZDR / 认证 |
| **CodingPass** | 🟡 | 全站 | 声称 prompt / code / completion 永不存储、仅元数据；未用 ZDR 术语；上游 provider 政策仍叠加；转售商风险 |
| **CommandCode** | ✅ 自助 | 全部套餐 | 显式开关 `CMD_ZDR=1` 或 `x-cmd-zdr:1`；99% 模型支持；无 ZDR provider 时返回 422 `cmd_zdr_no_providers`；默认 30 天 |
| **Atlas Cloud** | ✅ 官方 | 全部服务 | 官方 ZDR 政策；默认 ZDR；请求头可设 0–336 小时；上游 provider 自定；企业 ZDR；非 HIPAA |
| **Charm Hyper** | 🟡 | 按套餐 | Team 套餐 + 预付额度始终 ZDR；Business ZDR；**Personal 明确非 ZDR**；有 DPA。典型「付费 ZDR / 个人非 ZDR」 |
| **OpenKodo** | ❓ | — | 未找到官方 ZDR 说明；作为聚合器，上游政策叠加 |
| **OpenDesign** | ❌ | 全部 | 官方 FAQ 明确「不要把 ZDR 当承诺」；本地优先 / BYOK；云网关仍处理数据 |
| **FreeBuff** | ❌ | 免费 | **严重**：广告支持、训练用户数据、手机 / 身份验证最长留 3 年、删除不彻底、设备权限大；以数据换免费 |
| **DeepAI** | ❌ | 全部 | 保留数据并与广告伙伴共享；删号后 7 天删除；无 ZDR |
| **Swarms Cloud** | ❌ | 默认非 ZDR | 无正式 ZDR；留存按套餐；「No Data Tracking」需手动关闭；文档称默认可能用于模型训练；有 `persistent_memory=False` / 本地选项 |
| **OpenCode** | 🟡 | 按模型 | 有逐模型留存表：多数 0 天；GPT / Grok / Claude Haiku 30 天；Muse Spark Contributor 明确「Not ZDR」且训练；付费 Go 也非全模型 ZDR |

---

## 五、编程工具 / 订阅计划

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **GitHub Copilot** | 🟡 / 🟢 | 付费 vs 个人 | 与 OpenAI、Anthropic（部分 beta 例外）、xAI、Kimi 有 ZDR 协议；最新 Claude 模型默认留存、管理员可 opt-in；个人计划可能训练，可 opt-out |
| **Cursor** | ✅ 自助 | 免费 + Pro | Privacy Mode = 对所有 provider 的 ZDR 协议；免费 / Pro 都可开；团队强制；**默认关闭**；关闭时数据可能用于训练；非 ZDR 模型需管理员 opt-in |
| **Windsurf / Codeium（Devin Desktop）** | 🟡 | 付费 vs 免费 | 付费档关闭训练后才启用供应商 ZDR；Teams / Enterprise 默认开；个人需 opt-in；免费默认非 ZDR；Bing 搜索不覆盖 |
| **JetBrains AI** | ❓ / 🟡 | 全部 | 无 ZDR 术语；承诺不训练客户数据；详细数据为 opt-in 且 ≤ 30 天；第三方追踪站标「unknown」 |
| **Continue.dev** | 🟡 / ❓ | 取决于配置 | 无第一方推理；ZDR 取决于你配置的 provider；本地模型则数据不外发 |
| **OpenCode** | 🟡 | 按模型 | 见上：逐模型留存表，部分模型非 ZDR |
| **OpenClaw** | 🟡 / ❓ | 自托管（MIT） | 官方文档：开源、跑在自己硬件、**无中间托管服务**、默认无遥测（仅版本检查可关）；但没有正式留存政策，会话数据落在本地、上游 provider 政策仍适用 |
| **Tabnine** | 🟢 / 🟡 | 全部套餐 | 不训练、不保留客户代码，内存处理即丢弃；集群部署遥测最多 1 周；未使用 ZDR 术语；可 VPC / 本地 / 气隙 |
| **Amazon Q Developer** | 🟡 | Pro vs Free | 无名为 ZDR 的开关；Pro 不训练、不用于服务改进；Free 可能保留并用于改进，可 opt-out；Bedrock 层可做 ZDR |
| **Sourcegraph Cody** | 🟡 | 企业 | 对合作 LLM 有 Zero Retention 条款；但 Sourcegraph 自身仍可能存储输入 / 输出以提供功能 |
| **Sourcegraph Amp** | 🟢 / 🟡 | Enterprise | Enterprise 强制 ZDR / MDR；MDR 例外：安全 / 滥用日志、部分模型 30 天、token cache（非原文）；BYOK 走上游政策 |
| **Cline** | ❓ / 🟡 | BYOK | 客户端直连，无自有 ZDR 政策；ZDR 取决于所选上游；ClinePass 的 ZDR 仍在 issue 讨论中 |
| **通义灵码 / Qoder CN** | ❓ | 全部 | 未检索到官方 ZDR、Zero Retention 或完整数据保留承诺；需单独核查云端代码上传、遥测、缓存和模型上游条款 |
| **文心快码 Comate** | ❓ | 全部 | 未检索到官方 ZDR 页面；标准版免费与专业 / 旗舰版是否使用相同数据口径仍需核查 |
| **腾讯 CodeBuddy** | ❓ | 全部 | 官方定价页未披露 ZDR；需核查 IDE 扩展、云端补全、遥测、代码片段及第三方模型链路 |
| **字节 Trae / MarsCode** | ❓ | 全部 | 未检索到官方 ZDR 说明；国际版与国内版、Lite / Pro 及第三方模型上游需分别核查 |

---

## 六、语音 / 音视频 / 图像工具

> [!NOTE]
> **本类核心结论**
> - **语音厂商的 ZDR 颗粒度最细**：Deepgram、AssemblyAI、Speechmatics、Gladia、Soniox、Cartesia 各有端点（实时 vs 预录 / 批量）、套餐、区域例外，必须逐项确认。
> - **图像 / 视频工具整体偏弱**：Leonardo、Stability、Kling 无 ZDR；Black Forest Labs、HeyGen、ElevenLabs、Runway 仅企业合同或专属实例支持。

### 6.1 语音 / 音频

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **Deepgram** | ✅ / 🟡 | 语音 API | 请求加 `mip_opt_out=true` 或企业账户级开启 ZDR；元数据 / 用量日志保留 90 天；区域端点可限定处理地 |
| **AssemblyAI** | 🟡 | 语音 + LLM Gateway | 流式 STT / 听写：退出训练即 ZDR；LLM Gateway 可按请求 / 项目开 ZDR；**预录音频无 ZDR**（音频 24–48h、转写 30 天） |
| **Speechmatics** | 🟡 / 🟢 | 语音 API | 实时默认不存音频 / 转写 / 配置；批量默认 7 天，企业可谈 ZDR；医疗 Oak 模型默认 ZDR；本地部署最彻底 |
| **Gladia** | 🟡 | 语音 API | ZDR 仅 Enterprise；处理完立即删除；只留计费元数据；`/v2/upload` 与轮询集成需改 webhook |
| **Soniox** | 🟢 | 语音 API | 默认零留存；实时 API 全内存；Async API 存储 30 天后自动删除；不训练 |
| **Cartesia** | 🟡 | TTS / STT | Enterprise 显式开启 ZDR；仅覆盖 TTS / STT 推理；声音克隆 / PVC / 声音创建不覆盖；元数据保留 |
| **Rev AI** | 🟡 | 语音 API | 默认保留 30 天；可用 `delete_after_seconds` / 账户自动删除 / 手动删除；对外部 LLM 有 ZDR 政策，但 API 本身非默认 ZDR |

### 6.2 创意 / 音视频 / 图像工具

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **ElevenLabs** | 🟡 | Enterprise | Zero Retention Mode 仅企业；API 端点覆盖，Web UI 不覆盖；可在 Privacy Settings 全局或按 Agent 开启；HIPAA BAA；Eleven Realtime v1 Max 仅 US / EU |
| **Runway** | 🟡 | Enterprise | ZDR 通过企业合同协商；非默认；承诺不训练；API 可编程删除；SOC2 / ISO27001 |
| **Adobe Firefly** | ❌ / 🟡 | 企业 | 不使用 ZDR 术语；不训练客户内容；prompt / output 存在 Creative Cloud 账户存储；管理员可设「非活跃内容保留策略」；商业记录可留 10 年 |
| **Kling AI（可灵，快手 Kuaishou）** | ❌ | 全部 | 无 ZDR；隐私政策按「必要即留存」；ToS 称输入 / prompt / 生成媒体可用于训练，需邮件 support 才能 opt-out。**高风险** |
| **HappyHorse** | ❓ | — | 1.0 / 1.1 系列视频模型（i2v / r2v / t2v / video-edit）见 OpenKodo 视频价目。11-28 检索：未找到厂商官网或 ZDR 说明，只有聚合站转售信息；按未知处理 |
| **Magnific** | 🟡 | 全部 | 无 ZDR 术语；上传媒体生成后立即删除；子处理商最多 30 天；不训练；GDPR / Trust Center |
| **Higgsfield** | 🟡 | 企业 vs 标准 | 企业 API 广告「each request 零留存」；标准 API 默认 7 天，可 DELETE 缩短；消费端可能用于训练；人脸 / 声纹即时销毁 |
| **ImagineArt** | 🟢 / 🟡 | 全站 | 官网宣称「Zero data retention，内容不超出 workspace、不训练」，SOC2 Type II；但仅自述、无独立审计证据 |
| **InVideo AI** | 🟡 | 企业协商 | 无默认 ZDR；隐私政策明确保留表：账号 + 30 天、内容 30 天、日志 12 个月、分析 24 个月、支付 7 年；ZDR 需 MSA + DPA 企业协议 |
| **PixVerse** | ❓ | 全部 | 隐私政策说明会收集账号、设备、日志、输入内容及媒体；仅检索到生成用人脸数据处理完删除，未检索到独立 ZDR 承诺或保留期表 |
| **Vidu / Shengshu AI** | ❓ | 全部 | 隐私政策允许收集、处理并保留提示词、上传内容、生成输出和账号数据；未检索到明确 ZDR / zero retention 页面；应按未知处理并核查账户删除及模型改进条款 |
| **字节豆包 / 火山 Seedance** | 🟡 / ❓ | 企业 / API 视具体产品而定 | 火山方舟已有一定零留存措辞，但本名单中的 Seedance、豆包消费端和图像 / 视频生成端点仍需逐产品核查；不应把方舟推理口径直接套用到生成资产与云端素材库 |
| **Black Forest Labs** | 🟡 | 企业 | 专属实例 + 网络隔离可 ZDR；标准 API 按「必要」保留；可邮件 `privacy@blackforestlabs.ai` opt-out 训练 |
| **HeyGen** | 🟡 | Enterprise | ZDR 附加条款；保留期可配 24h–100 天；自定义 avatar、声音克隆、品牌包、模板等持久资产不覆盖 |
| **Leonardo AI** | ❌ | 全部 | 无 ZDR；免费内容默认公开、可被搜索、可用于训练；Private Mode 仅付费档 |
| **Stability AI** | ❌ | 全部 | 无 ZDR；按「合理必要」保留；企业级零留存需单独谈 |

---

## 七、特别标注与采购核查清单

### 7.1 特别标注：收费可 ZDR / 免费走非 ZDR（双口径清单）

> [!WARNING]
> 以下厂商存在**同一品牌两套隐私口径**，切勿把企业 API 的 ZDR 承诺套用到个人 / 免费 / 国内版套餐上：

1. **OpenAI / Anthropic / Google / Azure / AWS / Mistral / Cohere / xAI / Perplexity**：ZDR 基本只给付费 / 企业 API；免费层、消费端 ChatGPT / Claude / Gemini、AI Studio 均非 ZDR。
2. **GitHub Copilot**：付费企业 / 团队可拿供应商 ZDR 协议；个人计划可能用数据训练，只能 opt-out。
3. **Windsurf**：付费档关闭训练才启用 ZDR；免费档默认非 ZDR。
4. **Charm Hyper**：Team / Business / 预付 = ZDR；**Personal 明确非 ZDR**。
5. **智谱**：`api.z.ai` 企业可「不留存」；`bigmodel.cn` 免费 / 个人默认条款可能训练。
6. **Kimi**：企业可申请 ZDR；Kimi Code 消费端无。
7. **阿里百炼**：国际站企业 ZDR；国内站 / 免费无。
8. **OpenCode**：部分付费模型 0 天；Muse Spark Contributor 明确非 ZDR + 训练。
9. **Higgsfield / InVideo / Poe / ElevenLabs / Runway**：企业合同 ZDR；标准 / 消费套餐按 7 天、30 天、12 个月等留存。
10. **Cursor（例外）**：免费也能开 Privacy Mode，但**默认关闭**，不开就按非 ZDR 处理。

### 7.2 采购时的 6 个核查问题

1. **开启方式**：ZDR 是**默认**还是**需申请 / 合同**？开关在账户、团队还是单请求级别？
2. **端点边界**：覆盖哪些**端点**？Batch、Files、Agents、RAG、Stateful、Playground 是否排除？
3. **日志留存**：**元数据 / 日志**保留多久？是否含 URL、IP、token 数或截断请求片段？
4. **上下游链路**：**子处理商 / 上游 provider** 是否同样 ZDR？转售商是否只是「转发」？
5. **套餐差异**：**免费层**是否明确排除在 ZDR 之外？个人版 vs 团队版、国内版 vs 国际版条款是否不同？
6. **合规背书**：有无 **DPA / BAA / SOC2 / ISO27001**，以及安全 / 法律例外（CSAM、滥用、司法保全）的留存上限？

### 7.3 复核口径补充

- **平台级订阅不自动意味着 ZDR**：IDE 云端补全、遥测、代码片段、聊天历史、训练开关和第三方模型必须逐项核查。
- **国内版与国际版可能分开处理**：至少区分官网、数据地域、企业版和个人版。
- **第三方聚合平台仍须核上游**：本名单中的聚合器只判平台自身承诺，不替上游厂商背书。
- **SaaS 市场不作统一判定**：AppSumo 是工具市场，不是模型推理商；单个卖家是否 ZDR 需按其自身官方页逐项确认。

> 价格、免费额度、预算与用途选型已拆分至主文档 `AI_SERVICES_PRICING_AND_SELECTION.md`，本文件只保留 ZDR 合规结论、风险与采购核查。

---

## 八、未知（❓）及不适用 ZDR 判定的平台

<details>
<summary><b>❓ 展开查看：未找到官方 ZDR 页的厂商，以及不适用 ZDR 判定的比价站 / 市场清单</b></summary>

### 未找到官方 ZDR 页（2026-11-28 均已检索一轮）

| 服务商 | 标注 | 11-28 检索情况 |
| :--- | :---: | :--- |
| **AtomCode** | ❓ 未知 | 未检索到官方站或隐私政策 |
| **美团 CatPaw / LongCat（龙猫）** | ❓ 未知 | 未检索到 CatPaw 官方 ZDR / 隐私条款 |
| **xKiro** | ❓ 未知 | 未检索到；疑为 Kiro（AWS）变体或第三方包装，需先确认主体 |
| **OpenStarry** | ❓ 未知 | 未检索到官方站或政策 |

> - **OpenClaw 已升级判定**：官方文档确认开源自托管（MIT）、无中间托管服务，已移至 §五（🟡 / ❓）。
> - 已在前文详述、此处不再重复：**OpenKodo**（§四）、**AiHubMix**（§四）、**通义灵码 / Qoder CN**、**文心快码 Comate**、**腾讯 CodeBuddy**、**字节 Trae / MarsCode**（§五）。
> - **模型名 ≠ 厂商**：Beam 1.0、HungerG、Hy4、Iceman、Solar Pro 4 / Mini 4、LongCat、Muse Spark / Ember / Wonder / Glimmer、Ember-1、Space Bunny、Step 5 等是模型 / 版本名，按上游厂商判定。

### 非推理 SaaS / 比价站 / 工具市场（不适用直接 ZDR 判定）

| 对象 | 标注 | 说明 |
| :--- | :---: | :--- |
| **AppSumo** | 不适用 / 需逐产品核查 | 工具市场；每个 Lifetime Deal 对应的卖家数据保留、模型上游、日志和删除义务不同，不能以平台名统一判定 ZDR |
| **AIPlanHub** | 不适用 | 巡检 / 数据站点（GitHub MIT），不承接推理请求；其收录的平台需按各自官方政策判定 |
| **PlanLimits / AI//COST / Danube Labs** | 不适用 | 第三方订阅比价站，不承接推理请求 |
| **CostBench / zPlatform / whizi / PromptsRush 等** | 不适用 | 第三方监测 / 汇总站；不少「折扣 / 黑五」页为 SEO 模板，不能当作厂商政策 |
| **Decktopus / LeadOcean / DM Champ 等** | 不适用 / 需逐产品核查 | 出现在 AppSumo 终身交易中的 SaaS 工具，非模型推理商；数据条款按各自卖家 |

</details>

---

## 九、主要官方来源

<details>
<summary><b>🔗 展开查看：全部官方隐私 / ZDR 政策链接（按分类归档，方便定期巡检）</b></summary>

- **基础模型与官方云**：[OpenAI Data controls](https://platform.openai.com/docs/guides/your-data) · [Anthropic Privacy Center](https://privacy.anthropic.com) · [Google Vertex ZDR](https://cloud.google.com/vertex-ai/generative-ai/docs/zero-data-retention) · [AWS Bedrock data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) · [Azure OpenAI data privacy](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/openai/data-privacy) · [Mistral terms](https://mistral.ai/terms) · [Cohere data retention](https://docs.cohere.com/docs/data-retention) · [xAI docs](https://docs.x.ai/docs/models) · [AI21 Labs](https://www.ai21.com)
- **国产模型与云平台**：[DeepSeek privacy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) · [Z.ai docs](https://docs.z.ai) · [Moonshot docs](https://platform.moonshot.ai/docs) · [MiniMax privacy](https://www.minimax.io/privacy-policy) · [Alibaba Model Studio](https://www.alibabacloud.com/help/en/model-studio) · [Volcengine Ark / 火山方舟](https://www.volcengine.com/docs/82379) · [Baidu Qianfan](https://cloud.baidu.com/doc/WENXINWORKSHOP) · [Tencent Hunyuan](https://cloud.tencent.com/document/product/1729) · [SenseTime privacy](https://www.sensetime.com/cn/privacy-policy) · [StepFun 隐私政策](https://www.stepfun.com/privacy) · [StepFun 开放平台协议](https://platform.stepfun.com/docs/zh/legal/user-agreement) · [SiliconFlow](https://siliconflow.cn) · [Qiniu](https://www.qiniu.com)
- **推理云、GPU 云与网关**：[Together data retention](https://docs.together.ai/docs/data-retention) · [Fireworks data retention](https://docs.fireworks.ai/guides/data-retention) · [Groq privacy](https://groq.com/privacy-policy/) · [Hugging Face privacy](https://huggingface.co/privacy) · [Ollama Cloud](https://ollama.com/cloud) · [Cerebras Data Retention FAQ](https://inference-faq.cerebras.ai/en/articles/11267868-does-cerebras-retain-my-data) · [Cerebras Privacy](https://cerebras.ai/privacy-policy) · [SambaNova Trust Center](https://trust.sambanova.ai/controls) · [Baseten Security Practices](https://www.baseten.co/security-practices) · [Baseten DPA](https://www.baseten.co/dpa) · [Modal Security & Privacy](https://modal.com/docs) · [Wafer](https://wafer.ai) · [Vercel AI Gateway ZDR](https://vercel.com/docs/ai-gateway/zero-data-retention) · [Vercel Audited ZDR](https://vercel.com/blog/audited-zdr-on-ai-gateway) · [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) · [Cloudflare Workers AI Data Usage](https://developers.cloudflare.com/workers-ai/platform/data-usage/) · [Portkey Security](https://portkey.ai/security) · [DeepInfra Data Privacy](https://deepinfra.com/docs/data-privacy) · [Novita Trust Center](https://novita.ai/trust-center) · [Nebius DPA](https://docs.nebius.com/legal/dpa) · [Hyperbolic Privacy FAQ](https://hyperbolic.ai/privacy-faq) · [Parasail Privacy](https://parasail.io/legal/privacy-policy) · [fal.ai Data Retention](https://fal.ai/docs) · [RunPod Privacy](https://www.runpod.io/privacy) · [Replicate Data Retention](https://replicate.com/docs/topics/predictions/data-retention) · [DigitalOcean AI Data Privacy](https://docs.digitalocean.com/products/ai/reference/privacy/) · [OVHcloud AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) · [Scaleway Generative APIs Privacy](https://www.scaleway.com/en/docs/generative-apis/reference-content/data-privacy/) · [STACKIT AI Model Serving FAQ](https://docs.stackit.cloud/products/data-ai/ai-model-serving/faq/) · [GreenPT](https://greenpt.com)
- **聚合器与中转**：[OpenRouter ZDR](https://openrouter.ai/docs/features/zdr) · [Perplexity privacy](https://www.perplexity.ai/privacy) · [Poe privacy](https://poe.com/privacy) · [lmuai privacy](https://docs.lmuai.com/cn/docs/guide/privacy) · [PrimeRouter privacy](https://primerouter.ai/privacy-policy) · [SCNet](https://www.scnet.cn) · [PoYo](https://poyo.ai) · [CometAPI](https://www.cometapi.com) · [CommandCode](https://commandcode.ai) · [Atlas Cloud](https://www.atlascloud.ai) · [302.AI](https://302.ai) · [AppSumo](https://appsumo.com/)
- **编程工具与订阅**：[GitHub Copilot docs](https://docs.github.com/en/copilot) · [Cursor security](https://cursor.com/security) · [Windsurf privacy](https://windsurf.com/privacy) · [JetBrains privacy](https://www.jetbrains.com/legal/docs/privacy/privacy.html) · [Continue docs](https://docs.continue.dev) · [OpenCode docs](https://opencode.ai/docs) · [OpenClaw Docs](https://docs.openclaw.ai) · [Tabnine Code Privacy](https://www.tabnine.com) · [Amazon Q Developer Data Protection](https://docs.aws.amazon.com/amazonq/) · [Sourcegraph AI Terms](https://sourcegraph.com/terms/ai) · [Amp MDR](https://ampcode.com/docs/enterprise/mdr) · [Cline Privacy](https://cline.bot/privacy) · [通义灵码](https://lingma.aliyun.com/) · [文心快码 / Comate](https://comate.baidu.com/) · [腾讯 CodeBuddy 定价](https://www.codebuddy.cn/docs/ide/Account/pricing) · [字节 Trae](https://www.trae.ai/) · [MarsCode](https://marscode.com/)
- **语音 / 音视频 / 图像**：[Deepgram Your Data](https://developers.deepgram.com/docs/your-data-at-deepgram) · [AssemblyAI Security](https://www.assemblyai.com/security) · [Speechmatics Realtime Limits](https://docs.speechmatics.com/limits-realtime) · [Speechmatics Batch Limits](https://docs.speechmatics.com/limits-batch) · [Gladia](https://docs.gladia.io) · [Soniox Docs](https://docs.soniox.com) · [Cartesia ZDR](https://docs.cartesia.ai) · [Rev AI Security & Privacy](https://docs.rev.ai/resources/security-and-privacy/) · [ElevenLabs ZRM](https://elevenlabs.io/docs/eleven-api/resources/zero-retention-mode) · [Runway Trust Center](https://trust.runwayml.com) · [Adobe Firefly FAQ](https://helpx.adobe.com/firefly/using/firefly-faq.html) · [Kling privacy](https://klingai.com/privacy-policy) · [Magnific privacy](https://www.magnific.com/privacy-policy) · [Higgsfield](https://higgsfield.ai) · [ImagineArt privacy](https://imagine.art/privacy) · [InVideo privacy](https://invideo.io/privacy-policy/) · [PixVerse Privacy Policy](https://pixverse.ai/en/privacy-policy) · [Vidu Privacy Policy](https://www.vidu.com/privacy) · [Black Forest Labs Enterprise](https://blackforestlabs.ai/enterprise) · [HeyGen Compliance](https://docs.heygen.com) · [Leonardo Privacy](https://leonardo.ai/privacy-policy) · [Stability Privacy](https://stability.ai/privacy-policy)

> 搜索结果中不少是 `vertexaisearch.cloud.google.com` 重定向或第三方政策追踪站（AITermsTracker、TrustedRouter、VerifyWise 等）。上表已尽量只采用能追溯到官方域名的结论；标「据报 / 事件」的条目不是厂商当前成文政策。未检索到官方页面的服务商一律标 `❓`，不编造。

</details>