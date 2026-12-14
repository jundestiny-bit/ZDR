<div align="center">

# 🛡️ ZDR（Zero Data Retention）服务商合规扫描

**按产品、套餐和端点核对留存范围。** 先看 [🏠 首页高风险速查](./README.md#non-zdr)，或直接查 [🚨 风险与留存提示](#一风险与留存提示)。

![Version](https://img.shields.io/badge/版本-v1.8%20增量复核与扩充-0ea5e9?style=flat-square)
![Scan Date](https://img.shields.io/badge/扫描日期-2026--12--14-blue?style=flat-square)
![Risks and Notices](https://img.shields.io/badge/风险与提示项-12-ef4444?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/社区纠错-PR%20%2F%20Issue%20Welcome-f97316?style=flat-square)

<p>
  <a href="#非-zdr-红黑榜速查">🚨 非 ZDR 速查</a> ·
  <a href="#判定图例">判定图例</a> ·
  <a href="#一风险与留存提示">一、风险与留存提示</a> ·
  <a href="#二基础模型厂商--官方云-api">二、基础模型</a> ·
  <a href="#三推理云--gpu-云--ai-网关">三、推理云与网关</a> ·
  <a href="#四聚合器--中转--代理--第三方网关">四、聚合器与中转</a> ·
  <a href="#五编程工具--订阅计划">五、编程工具</a> ·
  <a href="#六语音--音视频--图像工具">六、语音与创意</a> ·
  <a href="#七特别标注与采购核查清单">七、双口径与采购核查</a> ·
  <a href="#八未知及不适用-zdr-判定的平台">八、未知与不适用</a> ·
  <a href="#九主要官方来源">九、官方来源</a>
</p>

</div>

> [!IMPORTANT]
> **阅读前必读（口径与覆盖原则）**
> 1. **「不训练」≠「零留存（ZDR）」**：绝大多数厂商仍会保留 30–90 天请求元数据或滥用日志。
> 2. **常见排除项**：Batch、Files、Agents、RAG、Stateful 有状态接口，以及**免费 / 消费级套餐**通常不在 ZDR 范围内。
> 3. **覆盖原则与复核范围**：全量扫描表汇总三份来源文档中出现的厂商；两个日期不同的 `v1.5` 并行记录及 `v1.6` 均为定向 / 增量复核，不代表全表逐项复核。未复核条目保留既有快照；找不到或无法读取当前官方证据时标为待复核，不推测、不采信第三方导航站。
> 4. **免责提示**：本文为公开资料快照，合规采购前请务必以官方页面原文、DPA 和业务条款为准。

<details>
<summary><b>🕒 查看版本变更日志（Changelog）</b></summary>

- **2026-12-14（`v1.8` 增量复核与扩充）**：增量核对主流厂商并攻克多项待复核 / `❓` 条目，同时新增收录 **17 家**未覆盖服务商。主要变更：细化 OpenAI（`/v1/decisions`、`/v1/images`、`gpt-image-2.6`、`/v1/live/sessions` 及 CSAM 扫描例外）与 Anthropic ZDR 功能资格表；攻克 Cerebras（Privacy Policy §6）、AiHubMix（`❓→🟡`）、OpenDesign Go FAQ 原文、Continue.dev（`❓→🟡`），部分核实 Novita AI、PrimeRouter、Windsurf/Devin；§三新增 Crusoe Cloud、FriendliAI、CoreWeave、Featherless AI、Chutes、Requesty、Braintrust、Helicone、Langfuse、LiteLLM Proxy；§五新增 Claude Code、Zed AI、AWS Kiro、Augment Code；§六新增 LiveKit Inference、Vapi、Retell AI；§九同步补充官方一手来源。

- **2026-12-14（`v1.7` 补记 · 定向复核）**：新增 LLM Gateway 的企业 ZDR、共享会话与内容审查例外；区分 Google Cloud 各模型的滥用日志与 Gemini Developer API 的交互记录，补充 Sail Research 的缓存和异步结果说明；单列 DevPass 的有状态响应、标记内容及上游留存边界。

- **2026-12-13（`v1.7` 补记 · 二次复核）**：补录 Relace、Morph、ResetData 的直连推理条款和 Zed 的托管模型例外，区分 Inworld 托管文本、Responses 与实时会话的留存范围；将 OpenCode Go 的 Flash Fast 标为历史快照，补充 Console 的 NVIDIA 试用端点与 Seedream 5.5 例外。

- **2026-12-13（`v1.7` 补记）**：区分 Google Cloud 交互状态、Gemini Developer API 联网留存与 Workspace 聊天历史；补核 CommandCode 免费模型的 ZDR 开关，新增 Zro、dl.new、RouterPlus、Inworld 与 Cuddler API 的分路由留存说明。

- **2026-12-13（`v1.7` 全量复核）**：逐节复核 §一–§九 全部厂商与官方来源链接。主要更新：Google Gemini 新增 Gemini 4 Hydrogen / Transcribe 1 无状态 `store=false` ZDR 与 EFS ZDR Preview 说明；Mistral 细化 stateless 端点与排除项；xAI 文档更名 SpaceXSI Docs（2026-12-07）；Meta 扩充 Muse Spark / Wonder / Ember / Image / Code 覆盖列表；阿里百炼更新 2026-12-09 政策与 24h 缓存窗口；Baseten 更新 2026-12-10 Security Practices；Hyperbolic、Parasail、fal.ai、RunPod、Lepton、Portkey、OVHcloud、STACKIT 补齐现行官方链接与条款核实；§六 Gladia 补充 EU 新版留存文档（90 天会话 / 30 天录音）、Runway 企业页确认 Enterprise 支持 ZDR、Adobe Firefly 核实新版 FAQ 链接（不用 CC 订阅者内容训练）；PrimeRouter、Devin、Kling 等少量 JS 渲染或受限页面仍维持待复核。

- **2026-12-12（`v1.6` 补记 · 二次复核）**：区分 Baseten 直连审计与 Vercel 网关准入，补核 fal.ai、RunPod 的队列结果留存，以及 Google Cloud、Copilot、OpenCode 和 OpenRouter 的具体模型路由。

- **2026-12-12（`v1.6` 补记 · 核实）**：区分 OpenAI API 的后台完成窗口、Persistent 和视频原文件，补充 Sail Research 直连推理、OpenRouter 服务端工具与七牛云推理监控日志的留存边界。

- **2026-12-11（`v1.6` 补记 · 核实）**：核实 Gemini 4 隐式缓存最长落盘 12 小时、Claude 异步工具与有状态消息线程的区别、Cloudflare Workers AI 原生推理范围及 OpenCode Flint 1.1 Free 的留存。 同日补核转写经 Files API 上传的文件独立留存 48 小时，可提前删除。

- **2026-12-10（`v1.6` 补记 · 核实）**：用产品文档与合同复核 Groq、DeepInfra 和 DigitalOcean 的条件及例外；区分 Poe 临时聊天的消息与上传文件删除期限。

- **2026-12-10（`v1.6` 补记）**：更正 SubQ 自助开启条件，新增 Meta 直连团队 ZDR 及滥用例外，核实 Cloudflare 托管 Ember 路由、OpenCode 接入 Google AI Ultra 试点的适用条款。

- **2026-12-09（`v1.6` 补记）**：补充 Google Cloud 托管 Claude 的分模型留存、OpenCode Console 免费模型与 Batch 留存，并复核 Modal 独立审计与 Vercel 审计档的区别。
- **2026-12-09（`v1.6` 补记 · 第四节续）**：第四节补充核对：lmuai、OpenStarry、CodingPass、OpenKodo 的留存期限已补入表格（依据为各官方页面）；PrimeRouter、OpenDesign 本次无法核实，待复核；CometAPI 不存储声明来自首页 FAQ。其余条目未复核。
- **2026-12-09（`v1.6` 补记 · 第六节）**：抽核 AssemblyAI、Rev AI、ElevenLabs、HeyGen、Black Forest Labs 官方页面，与表中范围限定一致；Deepgram、Runway、Kling 官方页面本次无法读取，维持待复核。其余条目未复核。
- **2026-12-09（`v1.6` 补记 · 第五节）**：Amp 的 🟢 标注为“符合条件模型”，其余走最低留存（MDR）；Devin 官方安全页本次无法读取，待复核。其余条目未复核。
- **2026-12-09（`v1.6` 补记 · 第四节）**：补充 OpenRouter 的 CSAM 扫描与 Google Safety Retention 90 天留存说明；Poe 本次无法核实，待复核。
- **2026-12-09（`v1.6` 补记 · 复核）**：第三节补充核对。Scaleway 官方页面称默认零数据留存，Serverless 异常时可能临时保存请求内容最长 2 周（已注明）；fal.ai、OVHcloud、Hyperbolic、Portkey、Novita AI、STACKIT 所引页面本次无法核实，待复核；Parasail 所引隐私政策未见推理内容留存条款，本次无法核实，待复核。其余条目未复核。
- **2026-12-09（`v1.6` 补记 · 核实）**：第三节部分官方链接复核：Groq、RunPod 所引页面不支持表中结论，Cerebras、DeepInfra、DigitalOcean、Cloudflare 页面本次无法读取，均改为待复核；Fireworks、Baseten、Replicate、Nebius 与文档一致。其余条目未复核。
- **2026-12-09（`v1.6` 补记 · 修正）**：修正阿里百炼政策日期与 ZDR 范围、DeepSeek 训练表述，并将 Google 隐式缓存“最多 12 小时”标为待复核；其余条目沿用远端版本。
- **2026-12-08（`v1.6` 补记）**：核实 CodingPass 网关调查留存例外、OpenKodo 分路由上游留存及 Cloudflare AI Gateway 新建网关多上游路由默认值。
- **2026-12-07（`v1.6` 补记）**：全网复核 Leonardo Private Mode、Kimi 文件排除范围、Rev AI 现行安全页、LLM Gateway 标记内容例外与 Nebius 缓存边界。
- **2026-12-07（`v1.6` 补记）**：新增 LLM Gateway 托管版的 Responses、Batch 与企业 ZDR 留存边界。
- **2026-12-07（`v1.6` 补记）**：补充 Kimi Hosted Agents 的记忆历史与删除边界，以及 Nebius ZDR 下的 Serverless / 专用端点缓存差异。
- **2026-12-07（`v1.6` 补记）**：新增 SubQ 直连 API 的会话与文件留存边界；补充 GitHub Copilot 的 Gemini 缓存留存。
- **2026-12-06（`v1.6` 补记）**：补充阿里百炼国内个人 / 团队套餐的数据使用边界，以及 GitHub Copilot Actions 与云沙箱的会话留存 / 可见性差异。
- **2026-12-06（`v1.6` 补记）**：补充 Gemini Developer API 的 Gemini 4 隐式缓存落盘及 ZDR 例外，更新 OpenCode 第三方登录和托管邮件留存边界。
- **2026-12-05（`v1.6` 补记）**：补充 Google Cloud Deferred 异步调用的 7 天状态留存与 ZDR 例外。
- **2026-12-04（`v1.6` 补记）**：补充 OpenDesign 桌面遥测、OpenRouter Batch 与 DigitalOcean Signals 的留存例外。
- **2026-12-04（`v1.6` 补记）**：补充 Straitly 的 Responses 会话与错误日志例外，以及 OpenScale 账户级 ZDR 的既有记录删除影响。
- **2026-12-03（`v1.6` 补记）**：补充 Bedrock OpenAI PSP 预览的安全留存边界、Perplexity Orchestrator 的 Ergo 路由限制，以及 OpenCode Go 两款模型留存。
- **2026-12-03 (`v1.6`)**：增补 Google Cloud OpenAI 旗舰模型项目级 ZDR、Bedrock 推理与 Claude Managed Agents 会话的留存边界，新增 Fortytwo 付费 / 免费端点对照。
- **2026-12-03 (`v1.5` 本地并行版本)**：定向复核官方原始材料，修正 FreeBuff 条款适用范围、DeepSeek API 训练与日志证据区分、Bedrock `none` 配置要求、Azure MAM 终止时间、Anthropic 具体型号 / EFS 口径、Together 部分样本泄露范围、Modal 审计产品范围、Vercel 审计状态、MiniMax URL 处理与 B2B ZDR、OpenRouter 公告时点数量、OpenAI ZDR 审批 / 端点例外、Google Cloud 服务与模型范围、阿里百炼留存和有状态功能表述；§九 补充官方来源。本次为定向复核，不代表全表逐项复核；其他记录未变更不等于已重新验证。
- **2026-12-02 (`v1.5` 远端并行版本)**：细化 Fireworks 账户级推理 ZDR、Vercel BYOK 密钥回退及 CodingPass 网关与上游留存边界。风险等级不变；保留远端原始记录日期，不并入 2026-12-03 本地记录。
- **2026-12-01 (`v1.4`)**：增量复核官方来源。主要变化：OpenRouter 2026-11-22 披露推理商数据处理事件，下架 3 家 provider、取消 125 个端点 ZDR 资格并通知可能受影响客户，恢复 ZDR 须保证与验证；Vercel AI Gateway 2026-11-23 上线 Audited ZDR 档，独立安全公司审源码 / 基础设施 / 实时流量，首发 Baseten / Modal / Wafer，报告预计 2026-12-08 发布；Anthropic EFS 2026-11-23 进入 beta，Sealed Safety Data 加密副本存客户自有云桶；阿里百炼留存政策 2026-11-17 更新（有状态文件 48h 内删）；§九 新增对应官方来源。无变化条目保留原结论。
> 历史记录说明：以上为 v1.4 当时记录，不作为当前事实；其中 Vercel 首发 provider 的审计 / 纳入状态及阿里百炼政策日期 / 范围已由 v1.5 收窄或标为未核实，当前口径以 v1.5 / v1.6 正文为准。
- **2026-11-30 (`v1.3`)**：全量复核 80+ 厂商官方页面。主要变化：MiniMax 确认 B2B 可申请 ZDR（❌→🟡）；腾讯混元国际站新加坡 / 法兰克福 / 硅谷均可启用 ZDR（🟡→✅）；智谱拆分 Z.ai API DPA（不存客户输入 / 生成内容）与 bigmodel.cn（无 ZDR，仅承诺未经同意不训练），删除无官方依据的「数据内容不留存申请机制」；Kling 拆分 API 与消费端口径；SCNet 隐私声明链接失效（❌/❓）；LinkModel 官方声明默认 ZDR（🟡→🟢）、Charm Hyper Team / 预付 always ZDR（🟡→✅）；SambaNova / Modal / Lambda / Novita 证据降级或修正；Runway / Higgsfield 标准条款可训练；§八 CatPaw / LongCat / xKiro / OpenStarry 升级并移入对应章节；修正 FreeBuff / DeepAI / HiAPI / APIXO / PrimeRouter / Poe / InVideo / Stability 等无原文支持表述；§九 失效链接更新。无变化条目保留原结论。
- **2026-11-29 (`v1.2`)**：补充扫描 §三推理云 / GPU 云 / AI 网关与 §六语音 / 音视频 / 图像工具。主要变化：Baseten 异步推理排队从 24h 更正为 72h；Wafer 明确元数据约 13 个月且仅转发已批准后端；Nebius 补充备份排除；Replicate 删除未获当前文档支持的 model badge 说法；OVHcloud AI Endpoints 原文仅留计费数据（6 个月说法限 AI Assistant 另产品）；GreenPT 官网未给固定留存期 / DPA；AssemblyAI LLM Gateway 零留存限签 BAA；ElevenLabs ZRM 覆盖端点细化；Runway Trust Center 未公开零留存承诺；PixVerse / Vidu 由 ❓ 升级为 🟡；Black Forest Labs Managed API 标为零留存。无变化条目保留原结论。
- **2026-11-29 (`v1.1`)**：分层复核高风险 12 条、基础模型厂商、聚合器与编程工具关键条目。主要变化：**智谱 bigmodel.cn 上线「数据内容不留存」申请机制**（企业 / 开发者，2026-09）；**腾讯混元国际站 ZDR 扩至新加坡 / 硅谷**，法兰克福计划 2026 Q4；**OpenAI ZDR 扩展至前沿模型**（Private Safety Processing），**Anthropic 新增 EFS ZDR**；**Azure 宣布将撤销 2026-11-01 当日及之后上线模型的 Modified Abuse Monitoring（停用日期另行公布）**；**Atlas Cloud 口径下调为企业审批**；**Together AI 披露 2026-06/07 prompt 泄露事件**；**Fireworks 2026-11 Notion 事件**；**通义灵码 / 文心快码 / CodeBuddy / Trae 由 ❓ 升级为 🟡**（官方承诺不存储 / 不训练代码）；JetBrains 明确 ZDR 仅对 OpenAI provider 生效；OpenRouter 新增 Safety Retention 档与 CSAM 在途筛查。无变化条目保留 v1.0 结论。
- **2026-11-28 (`v1.0`)**：首版全量扫描，覆盖基础模型、推理云、网关、聚合器、编程工具、语音与音视频工具；合并原补充扫描章节（原 §9）与全部官方来源链接，便于后续定期原地更新与 `git diff` 追踪。

</details>

---

<a id="非-zdr-红黑榜速查"></a>

## 🚨 非 ZDR / 明确留存厂商速查汇总

> 本节前置汇总全表所有**明确无 ZDR（`❌`）、默认用于训练或存在免费档/标准版留存陷阱**的服务商（详细条款见正文对应章节及 [首页分层预警](./README.md#non-zdr)）：
> - **🔴 默认可训练 / 转售（高风险）**：`FreeBuff`（2026-12-26 起部分模型/功能可训练并转授/出售）· `DeepSeek 开放平台 API`（境内加密去标识化输入/输出可能用于训练）· `Swarms Cloud`（全档默认训练并可能转授）· `DeepAI`（训练并可出售）· `Stability AI`（默认训练，需设置退出）· `美团 LongCat`（去标识化可训练，拒绝需联系客服）· `商汤 SenseNova`（托管服务去标识化可改进模型）
> - **❌ 明确无 ZDR / 长期内容留存**：`Gemini Workspace`（18 个月 / 侧栏无限期）· `Cuddler API`（提示词 180 天 / 成片 30 天）· `HiAPI`（持久/静态留存 + 日志 90 天）· `Autom`（完整请求日志 90 天）· `dl.new`（免费层 90 天 / 抽样 7 天）· `七牛云`（无 AI 政策，监控日志 30 天）· `百度千帆`（可为排障/风控存储，无期限）· `Langfuse 托管版`（3–30 天）· `RunPod`（无全平台 ZDR，队列结果 30 分钟）· `PoYo` / `APIXO` / `Muapi` / `GlobalGPT` / `SCNet` · `Leonardo AI`（无 ZDR）
> - **⚠️ 免费档 / 标准版 / 消费端陷阱**：`Morph`（普通档 ≤ 30 天）· `Fortytwo :free`（收集并训练）· `Zro Free`（可留并训练）· `RouterPlus`（普通端点加密留存）· `CommandCode`（默认 30 天，须传 `CMD_ZDR=1`）· `OpenCode Console`（多款免费模型留 30 天）· `Claude Code`（Pro/Max 消费端）· `AWS Kiro`（Free/个人付费可改进）· `GitHub Copilot`（个人版可训练）· `Windsurf Free`（无退出通道）· `阿里百炼国内订阅`（Token/Coding Plan 授权优化）· `Runway / Higgsfield / InVideo`（标准条款可训练）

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

## 一、风险与留存提示

> [!CAUTION]
> 本表包含服务风险条目与重要事件提示，按风险等级排列；提示项用于提醒边界或事件状态，不代表其本身属于服务商高风险等级。具体默认行为和适用范围见各行说明。

| # | 服务商 | 风险等级 | 关键事实（基于公开条款 / 报道） | 处理建议 |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **FreeBuff** | 🔴 极高 | [隐私政策](https://freebuff.com/privacy-policy) 标明 2026-12-26 生效；仅部分模型 / 功能收集 Prompt、项目代码与 agent traces 用于训练，相关数据可能转授 / 出售用于研究或商业目的；留存按合理必要，去标识化、并入模型或交第三方后的数据可能无法撤回。不能据此概括为所有功能默认训练；通用 ZDR 范围仍待确认 | 严禁传入任何敏感代码 / 客户数据 |
| 2 | **DeepSeek 开放平台 API** | 🔴 极高 | [开放平台隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html)（2026-11-11 生效）明确适用于境内开放平台 API：除另有书面约定外，经安全加密与去标识化的输入 / 输出可能用于开发、训练、评估及改进模型。该政策没有证实本表旧文所称网络日志至少 6 个月或「无 DPA」；日志期限、合同安排、Files 生命周期及 ZDR 状态待单独核实。此结论不适用于 DeepSeek Chat / Harness | 视为强合规风险；敏感场景勿用 |
| 3 | **MiniMax** | 🟡 中高 | 2026-11-24 [官方公告](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124)：B2B 客户申请后可启用账户 / 组织级 ZDR，指定日志管道排除请求 / 响应体和内容类调试字段；用量、计费与运营记录仍保留。事件中安全系统记录并访问过转发请求内提取的 URL；MiniMax 称未保留完整会话、未发现 prompt / response 进一步披露，并称已关闭相关机制、删除受影响 URL 日志。ZDR 非默认，不能由这项措施推断所有产品链路均已审计 | 需合同申请并逐链路核查 |
| 4 | **Swarms Cloud** | 🟠 高 | 官方隐私政策（2026-11-30 版）与 Data Policy：Free / Pro / Premium / 按量全档默认将 Agent 交互与 Completions 用于训练 / 微调 / 评测，可能转授；「No Data Tracking」或邮件退出仅影响新数据；无固定留存 / ZDR | 默认按非 ZDR 处理 |
| 5 | **Kling AI（可灵）** | 🟡 中高 | API 隐私页称用户及最终用户个人信息不用于政策外目的（含模型训练），但页面为 JS 渲染、正文未直接取得，留存期未公开、无 ZDR；消费端 ToS 口径需另行核查（v1.2 的「默认训练 + 邮件 opt-out」未能复核） | API 与消费端分开核查，勿假设零留存 |
| 6 | **百度千帆** | 🟡 中高 | 用户协议（2026-11-07）：输入 / 输出 / 知识文档不用于训练、不共享；但可为服务目的存储并用于性能优化、排障、风控；无 ZDR、无固定期限、无自助开关 | 敏感内容避免 |
| 7 | **智谱 Z.ai / bigmodel.cn** | 🟡 中高 | Z.ai API DPA：客户及最终用户输入 / 生成内容实时处理、不存储于服务器；bigmodel.cn 隐私政策：未经单独同意原则上不将数据用于训练 / 优化，按最短必要期限留存，但无 ZDR；v1.2 所述「数据内容不留存申请机制」未在官方域名找到（原依据为非官方来源），已删除 | 区分国际 Z.ai 与国内 bigmodel，以合同为准 |
| 8 | **腾讯混元** | 🟡 中 | 仅国际站支持 ZDR：TokenHub / Token Plan 在新加坡、法兰克福、硅谷均可启用，启用后不存客户内容与生成内容；未启用默认 ≤ 30 天；国内站无；混元生 3D / 生文走另一 DPSA，无 ZDR、生成内容 ≤ 7 天 | 跨境 / 产品线差异需确认 |
| 9 | **OpenDesign** | 🟡 中 | Go 目录 FAQ 声称网关不留提示词、输出或媒体内容，仍记录账户、模型、用量与账单元数据；Cloud 请求内容交由上游按适用条款处理，端到端 ZDR 未核实；Cloud 分析事件通常保留 90 天；本地 BYOK 推理直连所选模型商，但桌面可选遥测与推理分开 | 敏感场景关闭桌面内容共享，并核对直连供应商条款 |
| 10 | **硅基流动 / 七牛云 / SCNet / 商汤** | 🟡 中 | 硅基流动：输入输出仅推理期处理、结束即销毁、不训练，但保留 IP / token / 状态码日志与安全审查例外，无 ZDR；七牛云：无 AI 数据政策（用户协议 §4.8 仅指向「届时公布」），无 ZDR；SCNet：隐私政策声明链接 404、用户协议无实质留存条款，无 ZDR；商汤：服务期 + 缓冲期留存，去标识化数据用于改进，无 ZDR | 逐条确认例外条款 |
| 11 | **HiAPI / Autom / InVideo** | 🟡 中 | HiAPI：生成结果存其存储（temp ≈ 7 天 / persistent 至删除 / static 永久），API 日志默认 90 天；Autom：完整请求日志 90 天，之后仅留 method / URL / 响应时间至合同结束；InVideo：服务器日志 12 个月、支付 7 年，非 EEA / UK 默认可用于训练 | 与 ZDR 相反，勿当 ZDR 用 |
| 12 | **Fireworks（2026-11 事件）** | ℹ️ 提示 | 开源模型默认不存 prompt / 生成；Enterprise [账户级 ZDR 策略](https://docs.fireworks.ai/accounts/zero-data-retention#what-it-controls)默认关闭，强制推理 ZDR 后拒绝 Responses `store: true`（默认）、`background: true` 和 Batch；普通 `store: false` 可用；2026-11 Notion AI 聊天事件在 ZDR 范围外 | 开启策略不清理既有存储；需分别核对训练、元数据与适用例外 |

---

## 二、基础模型厂商 / 官方云 API

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **OpenAI** | ✅ 需审批 | API 已批准的组织 / 项目与受支持端点 | [官方数据控制文档](https://developers.openai.com/api/docs/guides/your-data)：API 默认不用于训练；默认滥用监控日志最多 30 天，ZDR / MAM 均需事先批准并遵守端点 / 功能限制；获批项目须启用相应 Data controls，Responses / Chat 的存储参数与其他端点覆盖范围需逐项确认（`/v1/decisions` 支持 ZDR / PSP / Safety Retention 与 HIPAA BAA；`/v1/images/generations` 与 `/v1/images/edits` 中 `gpt-image-2.6-sunburst` / `gpt-image-2.6-flare` 支持 ZDR；`/v1/live/sessions` 在限制条件下支持 ZDR）；Files、Batches、Assistants / Vector Stores、fine-tuning、evals 与 application state 不能一概视为 ZDR 覆盖；图像 / 文件输入在 ZDR / MAM / PSP 下仍会进行 CSAM 扫描并在命中时留存供人工复核。ChatGPT 消费端不适用此 API 控制<br>**Responses 后台与视频**：已启用 ZDR 的项目可用 `2h` / `8h` 后台完成窗口；API 将 `store` 视为 `false`，但为执行和取回结果仍临时保存应用状态。默认后台窗口会短暂将响应写盘约 10 分钟，该期限不外推至非默认窗口。[Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning) 是单独的最长 24 小时模式，未核实其 ZDR 兼容性。启用 ZDR 时，托管视频处理的临时副本每次读取后删除；Files API 原文件仍留到手动删除或到期。仅指直连 API，不外推至 ChatGPT Work / Codex 或其他云路由 |
| **Anthropic** | ✅ 需审批 | Claude Platform API / 符合条件的组织与功能 | [API 留存文档](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)：Legacy ZDR 需组织逐一申请；Covered Models（含 Fable / Mythos 5.x）通常要求 30 天留存，须获 Anthropic 明确授权或符合 EFS ZDR 条件才可例外。EFS 仍为 beta；其可用平台、型号和资格按文档及合同逐项确认，不外推为所有云平台或账号均可用。Console、Claude Managed Agents（除 Legacy ZDR 自托管外；状态数据持续至删除）、消费 / Teams 界面、Batch、Files 等另有留存规则，不由 API ZDR 一概覆盖。功能资格上，支持 ZDR：`Advisor tool`、`Fast mode`、`Prompt caching`、`Structured outputs`（JSON Schema 缓存最长 24h）、`Threshold compaction`、`Context editing` 与无消息线程的 `Async tools`；不支持：`Agent Skills`、`MCP connector`、`MCP tunnels`、`Code execution`（最多 30d）、`Message threads`、`User profiles`；`web_search_20260209` / `web_fetch_20260209`+ 默认因动态过滤不符 ZDR，须传 `"allowed_callers": ["direct"]`。安全标记内容最长留存 2 年。直连 Claude API 的[异步自定义工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools#data-handling)在 `/v1/messages` 不使用消息线程时不额外存储工具状态；仍须满足组织与模型的 ZDR 条件，该功能的 ZDR 说明排除 Covered Models。有状态消息线程不符合 ZDR，线程留存适用于整段对话及进行中的工具调用 |
| **Google Gemini / Vertex** | 🟡 | Google Cloud 具体服务 / 模型 | [Google Cloud ZDR 文档](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention) 按服务、模型和功能分别列出所需动作；Search grounding 的衍生查询及相关上下文日志最多留 3 天，Maps grounding 留 30 天，均不可关闭。[Cloud Interactions API](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions) 默认 `store=true`，交互状态留 **7 天**；Gemini 4 Hydrogen 和 Gemini Transcribe 1 等采用 `store=false` 时关闭的是服务端交互状态存储，不豁免适用的滥用日志、联网、缓存或文件留存。Gemini Live 会话续接或沙盒快照也可能持久化。[Deferred 档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/deferred-tier) 是全球异步 Interactions：强制保留交互状态 **7 天**，`store=false` 或组织禁用 API 存储时返回 HTTP `400`，因此不支持 ZDR，不能套用普通 Interactions 的关闭存储选项。Google Cloud 上的 [OpenAI 旗舰模型](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention#openai-flagship-models)（含 [GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/google-cloud)）默认在美国多区域记录提示词、文件输入和响应，供安全与滥用监控使用，最长 **30 天**。ZDR 须经 Google Cloud 客户团队按项目申请；获批并配置后最多需 **24 小时** 生效，核对 Model Garden 对应模型卡的启用标识。直连 OpenAI 的批准或 `store: false` 均不能替代该流程。不得外推到所有 Vertex / Agent Platform 模型、Gemini Developer API 或 AI Studio。<br>**[Google Cloud 滥用监控](https://docs.cloud.google.com/gemini/platform/models/safety/abuse-monitoring)**：Gemini 4 Carbon / Neon 属 Frontier，提示词与响应可在客户环境内记录最长 **30 天**。Cloud Master Agreement（CMA）客户默认免人工审查，官方称符合 ZDR 标准，不等于没有日志；在线条款客户被标记的提示词可能经人工复核。普通 Argon 不在 Frontier 名单内（列入的是 Argon Cyber Permissive）；对非 Frontier 且非 Advanced AI 的 Google 模型，在线条款下仅在检测到可疑活动且需调查时才可能记录提示词，最长 **90 天**，CMA 客户默认豁免此项记录。<br>**Argon 路由**：[Gemini Developer API](https://aistudio.google.com/docs/whats-new-gemini-4-carbon#migrate-from-gemini-4-argon) 定于 2026-12-15 将 `gemini-4-argon` 请求自动转至 Carbon；[Google Cloud 同名模型](https://docs.cloud.google.com/gemini/platform/models/model-versions)的退役日期不早于 2027-10-13。不能据此将 Cloud 的 Frontier 日志规则套用到 Developer API。<br>**[Gemini Developer API 交互记录](https://aistudio.google.com/docs/interactions-overview#data-storage-retention)**：默认 `store=true`，付费层 **55 天**、免费层 **1 天**；付费项目可设为 7 / 14 / 28 / 55 天后标记删除。`store=false` 仅关闭交互状态存储，不兼容 `background=true` 或 `previous_interaction_id` 续接。**[滥用监控](https://aistudio.google.com/docs/usage-policies#how-we-handle-data)另计**：提示词、上下文与输出按该政策留存 **55 天**，被标记内容可能经人工复核；缩短交互记录期限不会同步缩短这项期限。另据 [Gemini Developer API 12/04 更新](https://aistudio.google.com/docs/changelog#12-04-2026)及[该 API 的 ZDR 文档](https://aistudio.google.com/docs/zdr#customer-data-retention-and-achieving-zero-data-retention)，Gemini 4 隐式缓存中从内存驱逐的提示词前缀可能在项目范围内加密落盘（SSD），最长 **12 小时**；获批 ZDR 例外的项目仍仅用 RAM 缓存。该例外不覆盖其他功能。**Developer API** 使用 Google Search 或 Maps grounding 时均保存提示词、上下文与生成结果 **30 天**，不可关闭；不要套用 Google Cloud 上 Search grounding 的 3 天日志期限。<br>**Gemini Developer API 转写文件**：按[转写文档](https://aistudio.google.com/docs/transcribe)使用 Files API 上传的录音独立存储，[48 小时后自动删除，也可提前手动删除](https://aistudio.google.com/docs/files#delete-uploaded)；Interactions API 的 `store=false` 仅关闭交互状态存储，不会删除上传文件。此期限不是滥用日志、Live 会话或 Vertex 的留存承诺。<br>**Google 托管 Claude**：[分模型留存](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention#anthropics-claude-models)：Opus / Sonnet / Haiku 未启用 CVP 时默认无 30 天滥用监控日志；Fable / Mythos（所有版本）及启用 CVP 的 Claude 默认记录提示词和响应最长 30 天。适用于 Fable / Mythos 的 [EFS ZDR](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/enterprise-frontier-safeguards) 目前在 Google Cloud 处于 **Preview**（需自备 Cloud Storage 存储桶与 CMEK，Google 与 Anthropic 不做人工审查），按 Google Cloud 项目办理并在对应 Model Garden 模型卡确认；直连批准不替代 Cloud 项目配置。Anthropic 托管 `claude.googleapis.com` 走 Anthropic 规则。上述不覆盖独立的可选提示词缓存、网页搜索或客户存储中的 Batch 数据 |
| **AWS Bedrock** | ✅ 配置级 | 按 Region、账户 / 项目、模型 | [Bedrock 数据留存文档](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)：设置按 Region / 账户或项目生效，未配置 Region 保持 `inherit` 并回退到模型默认；显式设为 `none` 才表达零留存，此模式下 AWS 不将请求 / 响应写入持久存储或分享给模型提供方，Responses `store` 默认 `false` 且拒绝 `true`，background 不可用。须核对模型 `allowed_modes`；要求 `aws_review` 的模型在模式不足时不可调用，`aws_review` 与安全审查等例外另有留存，不要把 Bedrock 描述为默认 ZDR。Claude Managed Agents 是另一层状态服务：会话记录 / 事件 / 记忆等按其服务规则保存，模型调用的 `none` 不覆盖该层；按 Region、模型、功能分别核对。12/01 起 [OpenAI Private Safety Processing](https://docs.aws.amazon.com/bedrock/latest/userguide/openai-private-safety-processing.html) 在 `bedrock-runtime` 预览，适用请求被安全系统标记后，输入 / 输出留 30 天供自动审查，按配置写客户 S3 / KMS 或 AWS 管理桶；OpenAI 仅获安全标签和标识符，不获审查正文。客户自有桶不等于零留存，`store:false` 只影响 Responses 状态、不关闭安全留存；已获 ZDR 的其他模型按其原有安全留存资格处理。 |
| **Azure OpenAI（Microsoft）** | 🟡 | 企业 EA / MCA；按模型资格 | Limited Access 与 Modified Abuse Monitoring（MAM）需申请 / 批准。微软说明：2026-11-01 起新上线的 Foundry 模型不再提供 MAM，具体停止日期将另行公布并至少提前 30 天通知；不是 2026-11-01 当日统一停止。已获批的既有模型按当前通知与配置核对；默认日志和有状态功能仍需分别评估。[微软官方说明](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/limited-access) |
| **Mistral** | 🟡 | 付费 API | 仅 pay-as-you-go 的 stateless 端点（`chat/completions`、`responses`、`responses/input_tokens`、`fim/completions`、`embeddings`、`moderations`、`chat/moderations`、`classifications`、`chat/classifications`、`ocr`、`audio/speech`、`audio/transcriptions`）；需书面申请，批准后在 Admin 隐私设置生效；排除 Labs 与 Public Preview 模型，以及 Agents、Batch、Files、Conversations、Libraries、Vibe Work、Chat 与 Studio Observability traces（Vibe CLI 继承底层 API 端点 ZDR） |
| **Cohere** | 🟢 / 🟡 | 企业 | Model Vault 默认 ZDR，不保留 prompt / response，覆盖 US / EU / 加拿大（Encrypted 仅 US）；原生 API 是否 ZDR 需企业协议；默认 30 天；用量数据仍保留 |
| **xAI** | ✅ 自助 | 付费 / 团队 | 官方文档现已更名为 SpaceXSI Docs（2026-12-07 更新）：默认加密存 30 天用于滥用审计（不用于训练）；团队 Settings 可自助开 ZDR，全 API key 生效；排除 Files / Collections、stateful Responses、Batch、图像 / 视频存储；响应头 `x-zero-data-retention` 可验 |
| **AI21 Labs** | 🟡 / ❓ | 企业 | Jamba 私有 VPC / 本地部署称模型厂商 zero data visibility；托管 Studio API 未见 ZDR 或固定留存承诺；Traceless Mode 细节未取得官方原文 |
| **Meta Model API** | 🟢 需审批 | 获批团队密钥直连；限支持的模型与无状态请求 | [官方 ZDR 范围](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention)：覆盖 Muse Spark 1.3 / 1.2 / 1.1、Muse Wonder、Muse Ember 1.1 / 1.0、Muse Image（均不含 Contributor 变体）。无状态 Chat Completions / Messages / Responses 适用；Responses 的 `store` 省略或设为 `false`；Muse Code 使用 ZDR 团队 `META_API_KEY` 时适用（但网页搜索、遥测与反馈另计）。后台任务、上传文件、引用服务端历史与 Playground 既有记录均不支持；个人密钥及第三方路由不继承。命中可接受使用政策标记的输入输出可能保留最多 **2 年**；另有法定留存，无正文用量统计仍保留 |
| **SubQ（Subquadratic）** | ✅ 自助 | 直连 API / 有付款方式的组织，文件单独管理 | [官方留存文档](https://docs.subq.ai/using-the-api/data-retention/)：默认 Chat Completions / Decisions 的输入输出在 **60 天内**删除；已保存的 Responses 回合无自动过期，可删除所属会话；Files API 上传无自动过期，可手动删除。Chat Completions 内联 `file_data` 的 PDF / Word 无自动过期，**无法经 API 删除**。组织所有者可在控制台 Settings 自助开启 ZDR，关闭须联系支持。此后 Responses 不保存新回合，须重传上下文；不能新建 Conversations，旧会话仍可读取、删除；拒绝内联 PDF / Word；如果另行上传 Files API 并引用 `file_id`，文件仍按独立生命周期管理。官方另列违规调查及法定留存例外；计量日志不含提示词或补全。以上仅指直连，不外推至 OpenCode / 其他网关 |
| **DeepSeek 开放平台 API** | 🟡 / ❓ | 中国境内开放平台；按业务数据 / 个人信息区分 | [开放平台隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) 适用于境内开放平台 API（不含另有政策的 Chat / Harness）；通过 API 提交的客户业务数据经加密及去标识化后，可能用于模型开发和训练，除非另有书面约定。政策未核实日志至少保留 6 个月、DPA 状态或 ZDR 能力；这些项目均待单独核实。**高风险：避免提交受限数据，先确认合同与控制项** |
| **智谱 Z.ai / bigmodel.cn** | 🟢 / 🟡 | 企业 API vs 国内平台 | Z.ai API DPA：客户及最终用户输入 / 生成内容实时处理、不存储于服务器（🟢）；bigmodel.cn：未经单独同意原则上不用于训练 / 优化，最短必要留存，但无 ZDR（🟡）；Batch / Files 与合规日志另行排除 |
| **Moonshot Kimi** | 🟡 | 企业申请 | [官方 ZDR 文档](https://platform.kimi.com/docs/guide/zero-data-retention)：响应返回后即时清除请求与响应内容；企业数据不用于训练；排除 Batch API、直接上传的图像或视频、Hosted Agents、运营 / 安全 / 账单日志、第三方模型连接器；无固定留存天数；Kimi Code 消费端无<br>**Hosted Agents 另计**：[记忆指南](https://platform.kimi.com/docs/hosted-agents/memory)：删除记忆文件只移除当前条目，旧版本仍可读；Redact 仅清除历史版本正文，保留元数据。删除已归档且未绑定会话的记忆库才移除全部文件与版本历史；Dreams 运行记录仍保留。[会话归档](https://platform.kimi.com/docs/hosted-agents/session-operations)后仍能查看事件及下载文件，需另行删除会话。 |
| **MiniMax（含海螺 Hailuo）** | 🟡 | 国际站 B2B，申请制 | 2026-11-24 官方公告：B2B 客户可申请 ZDR，日志管道写入前剔除请求 / 响应体及内容类调试字段；仍保留计量 / 账单 / 运维记录；API 数据存美国；此前 URL 安全抓取事件已确认并整改 |
| **阿里百炼 / Model Studio（Qwen 通义）** | 🟡 | 国际站 API 企业；按模型 / 功能 | [当前官方政策](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy.md)（Last Updated: Dec 09, 2026）：默认推理 prompt / response 最长 30 天（法律 / 安全例外，拦截的违规内容最长可留 2 年）；企业可对受支持模型启用 workspace 级 ZDR，内容仅在单次推理所需的加密缓存窗口（≤ 24 小时）暂存。文件、图像等有状态功能用户未删除时可保留，或在 48 小时内删除。ZDR 仅适用于非中国大陆地域与列明模型（含 qwen-max / qwen3.8-max、qwen-plus / qwen3.7-plus、qwen-flash / qwen3.8-flash、deepseek-pro / v4-pro-0813、deepseek-flash / v4-flash-0731、glm-5.2、kimi-k2.7-code、qwen-image / 3.0-pro、qwen-audio / 3.1、qwen-omni / qwen3.8、text-embedding-v4 等），RAG、Batch、应用编排、Playground 等不在范围内，以政策 / 控制台为准<br>**国内订阅另计**：[服务协议 §5.2.2](https://terms.alicdn.com/legal-agreement/terms/common_platform_service/20230728213935489/20230728213935489.html)明确授权阿里云及关联方存储并使用 Token Plan 个人版、Coding Plan 的模型输入 / 输出，用于服务改进与模型优化；停用只终止后续授权，不涵盖已授权数据。[Token Plan 团队版](https://help.aliyun.com/zh/model-studio/token-plan-permissions-and-usage)（2026-12-03 更新）承诺不使用对话训练模型，但该条款未承诺 ZDR 或固定留存期限。 |
| **火山方舟 / 字节 ByteDance（豆包、Seedance）** | 🟡 | 国内站，企业 / 个人 | 无 ZDR 术语、无公开留存期；「会话无痕」称明文仅在安全沙箱内存；但隐式上下文缓存默认启用且不可关闭，显式缓存 `expire_at` 上限 7 天；方舟推理口径不覆盖 Seedance 生成资产与云端素材库 |
| **百度千帆** | ❌ | 全部 | 用户协议（2026-11-07）：输入 / 输出 / 知识文档不用于训练、不共享；但可为服务目的存储并用于性能优化、排障、风控；无 ZDR、无固定期限；私有化部署可绕开 |
| **腾讯云混元** | ✅ | 国际站企业 | 仅国际站支持 ZDR：TokenHub / Token Plan 在新加坡、法兰克福、硅谷均可启用，启用后不存客户内容与生成内容；未启用默认 ≤ 30 天；国内站无；混元生 3D / 生文走另一 DPSA，无 ZDR、内容 ≤ 7 天 |
| **商汤 SenseNova** | ❌ | 全部 | 无 ZDR；用户协议：服务期及约定期缓冲期内存储业务数据，期满删除含缓存 / 备份；另记录服务使用行为等支持数据；去标识化后的 prompt / output 可用于改进 / 开发模型；私有化部署是隔离路径 |
| **阶跃星辰 / StepFun** | 🟡 | 国内开放平台 + 消费端 | 无 ZDR 术语；隐私政策境内存储、按「提供平台服务所必需期间」留存，匿名化信息可用于数据分析及商业化利用；Builder / Startup 等计划页承诺「数据不用于模型训练」 |
| **小米 / Xiaomi（MiMo）** | 🟡 | 国内 API 平台 | 无 ZDR；API 隐私政策：未经事先同意不将文本用于训练或其他用途，按必要期间或法律要求留存，数据存境内；桌面端「体验优化计划」默认参与、可在设置关闭 |
| **SiliconFlow 硅基流动** | 🟡 | 国内平台 | 隐私政策（2026-07-30）：输入 / 输出仅在当次推理期间处理、结束即销毁、不用于预训练 / 微调；但保留 IP、模型名、token 用量、状态码等日志，内容安全审查为例外；无正式 ZDR、无 DPA |
| **七牛云** | ❌ | 全部 | 无 ZDR；用户协议 §4.8：AI 类服务留存期以官网届时公布的 AI 数据政策为准，未公布则不适用 30 天保留期、服务终止即删除；系统日志 / 账单等运营数据可用于改进服务；[推理监控日志导出](https://developer.qiniu.com/aitokenapi/13420/log-download-api)注明约 30 天（视实际配置）；导出字段未列请求或响应正文，不代表其他系统或上游不留存正文 |
| **Together AI** | 🟢 / 🟡 | 组织级 | [ZDR 文档](https://docs.together.ai/docs/zero-data-retention)：新组织默认关闭 prompt storage（即启用 ZDR）；既有组织应在 Organization Settings 核实并关闭 prompt storage。ZDR 下 passthrough 不可用；fine-tune / batch 上传文件保留至删除，用量元数据仍保留，启用 ZDR 不会自动删除此前存储的数据。[2026-06/07 事件公告](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026) 称未授权者下载了部分经授权用于测试的 prompt 样本，受影响样本和客户范围仍在调查；不应概括为所有客户请求泄露 |
| **Fireworks AI** | 🟢 / ✅ | 企业 | 开源模型默认不存 prompt / 生成；Enterprise 可联系开通[账户级 ZDR 策略](https://docs.fireworks.ai/accounts/zero-data-retention#what-it-controls)，Inference 与 Training 可分别强制；推理强制后拒绝默认 `store: true`、`background: true` 和 Batch，普通 `store: false` 可用。不清理既存数据；未启用时 Responses `store: true` 默认最长 30 天。Nexus 全档 ZDR；元数据、法定或防滥用留存例外仍适用；2026-11 Notion AI 事件见 §一 |
| **Groq** | ✅ 自助 | 免费 + 付费 | [GroqCloud 数据控制](https://console.groq.com/docs/your-data#zero-data-retention)：默认不持久保存普通推理正文；可靠性或滥用调查日志可留最多 30 天（法律要求除外）。所有客户的组织管理员可自助开 ZDR，停止此类正文留存，并禁用依赖存储的功能。未禁用时，Batch 输入、输出文件最多 30 天，可提前删除；微调权重与数据集保留至客户删除。无正文的用量元数据仍保留；需要存储的客户数据位于美国 |
| **Hugging Face** | 🟡 / ❓ | 平台 / 路由层 | 隐私政策（2023-03-28）仅按必要 / 法律 / 安全保留，无 ZDR 或固定天数；Inference / router 下游 provider 各自政策；debug 日志 30 天；数据主要存美国 |
| **Ollama Cloud** | 🟢 | 云模型 | 官方定价页（2026-08-31）：所有云请求在美 / 欧专用算力运行，零数据留存、不记录 prompt、不训练；Free / Pro / Max / Team 均适用；本地模型不外发 |
| **美团 CatPaw（妙手）** | 🟡 | 国内 Web / IDE / App | 官方隐私政策（2026-09-04 生效）：按目的必要期留存，网络日志 ≥ 6 个月；收集清单列输入 / 输出用于「模型训练和服务优化」，仅智能代码服务承诺不存储代码 / 不训练；无 ZDR |
| **美团 LongCat（龙猫）** | ❌ | 国内站 | 官方隐私政策（2026-06-30）：去标识化后可将输入及生成回复用于模型训练，拒绝需联系客服、无自助开关；问答历史依法定期限保留；无 ZDR |

---

## 三、推理云 / GPU 云 / AI 网关

> [!TIP]
> **本类核心结论**
> - **推理云普遍将 ZDR 作为默认卖点**：Cerebras、Baseten、Wafer、DeepInfra、Hyperbolic、Parasail 默认不留存 / 不训练；SambaNova、Modal、Novita 存在安全监控、Functions 或第三方模型例外，需逐产品确认。
> - **Vercel Audited ZDR 拟提供第三方验证**：2026-11-23 公告推出新档，独立安全公司审源码、基础设施与实时流量，团队级开关只路由有公开审计报告的 provider；Baseten、Modal、Wafer 已启动审计，报告原预计 2026-12-08 发布。截至 2026-12-13，Baseten 已公告 Model APIs 审计完成，Modal 已公开 Model APIs 审计摘要；两者均不等于 Vercel 审计档准入，目录仍标自报 ZDR，三家是否已进入该档仍未核实。
> - **网关层 ZDR ≠ 全链路**：Cloudflare 仅覆盖 Unified Billing；Vercel 仅覆盖其路由到的 provider；Portkey 需企业配置。
> - **GPU 云多为「短保留」而非 ZDR**：Replicate 默认 1 小时、fal.ai 请求历史默认 90 天、RunPod Serverless 队列端点短期保留结果、Lambda 需核实当前服务状态。

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **Cerebras** | 🟢 官方默认 | API | [Privacy Policy §6](https://www.cerebras.ai/privacy-policy)（2026-12-14 核实）：明确承诺不保留训练 / 推理 / 聊天输入输出；同步推理不保留 prompt / completion；Batch 结果完成后保留 7 天自动删除；prompt cache 仅内存（约 5–60 分钟）；只留账号 / 计费 / 用量；美国基础设施 |
| **Fortytwo** | 🟢 / ❌ | 付费 API / 免费模型分别判定 | [DeepSeek V4.1 Flash 1017](https://docs.fortytwo.network/docs/models#free-models) 付费 ID `deepseek/deepseek-v4.1-flash-1017` 默认内容 ZDR、不训练；提示词缓存仅内存，复用后最多 15 分钟；显式同意贡献、依法留存和被标记的严重违规例外（通常最多 30 天，特定调查或法定义务可延长）。直连 `deepseek/deepseek-v4.1-flash-1017:free` 无论贡献开关均收集提示词及输出，可用于训练；关联账户最长 2 年，之后删除或去标识化，后者无期限。经第三方路由仅在双方约定且路由商事前披露时收集。见 [Fortytwo 数据处理](https://docs.fortytwo.network/docs/data-handling) |
| **Relace** | 🟢 | 直连模型 API | [ZDR 政策](https://relace.ai/legal/zero-data-retention-policy)（2026-09-21 生效）：提示词、代码及输出仅在内存处理，不记日志、不用于训练、微调或评测；KV 缓存仅短时驻留易失内存，空闲或内存紧张时清除。计费与用量元数据另留；不含 Jacq、其他产品及另有书面约定的数据 |
| **Morph** | ❌ / 🟡 | 免费及普通付费 / 企业签约 | [隐私政策 §2.3](https://www.morphllm.com/privacy)（2026-10-23 起）：常规请求不用于训练，免费及普通付费档的输入与输出在 **30 天内**删除，独享端点不自动获得 ZDR。企业须签[ZDR 附录](https://www.morphllm.com/zdr)，按组织或 API Key 启用。各档均留用量元数据；被标记为疑似攻击第三方系统的请求及对应输出，即使已开启 ZDR 也可留至安全审查结束，法定保留等例外另计。控制台主动保存的内容留至用户删除 |
| **ResetData** | 🟡 | 澳大利亚直连推理 API | [数据处理说明](https://docs.resetdata.ai/security/data-handling/)：推理端点不保存提示词或输出、不记录请求 / 响应正文，不用于训练；模型、用量、费用、客户端 IP 等元数据**无固定删除周期**。主动提交到支持工单的内容会保存并与客服工具共享。推理设施位于澳大利亚，不等于合同级驻留保证 |
| **Inworld** | ✅ / 🟡 | Inworld 托管文本推理 / 第三方路由另计 | [文本 ZDR](https://docs.inworld.ai/portal/zero-data-retention#text-inference) 可由 Developer 及以上套餐的所有者或管理员开启，工作区设置优先，不追溯清除旧数据。仅 Inworld 托管的模型（如 [DeepSeek V4.1 Flash 1017](https://inworld.ai/models/inworld-models-deepseek-v4-1-flash-1017)）覆盖提示词、工具交互和输出；不覆盖第三方路由，计费元数据仍留存。<br>[Responses API](https://docs.inworld.ai/router/responses#zero-data-retention) 在 ZDR 工作区拒绝 `store: true`、`background`、`previous_response_id` 及按响应 ID 操作的 4 个端点（`400`）。未开启时，使用平台托管凭据且模型支持保存的情况下，显式保存或后台运行的响应 ID 仅原工作区可用 **7 天**，不代表届时删除；自带密钥按供应商规则 |
| **SambaNova** | 🟡 | 云 / 专属 / 本地 | 营销称 ZDR，但 DPA 明确 prompt / 输入 / 补全为生成响应瞬态处理，仍为安全 / 反欺诈 / 滥用监控留存 ≤ 30 天；终止后备份删除 ≤ 90 天；支持气隙部署；SOC2 / ISO27001 |
| **Baseten** | 🟢 默认 | Model APIs / 同步 Dedicated | [ZDR 政策](https://www.baseten.co/zdr-policy/)：默认不持久保存推理输入输出；KV 缓存默认仅在内存，Dedicated 可选择将缓存写入本地磁盘。[异步推理](https://docs.baseten.co/inference/async)仅限主动启用的 Dedicated：输入排队默认最多 **10 分钟**，可延长至 **72 小时**，执行期间仍保留；处理后或排队到期删除，输出不存。部署日志默认 30 天，含运维元数据，客户代码打印的正文也可能入日志。[Security Practices](https://www.baseten.co/security-practices/)（2026-12-10 更新）明确引用 ZDR Policy，补充 Training / Loops / Serverless Loops 临时排队输入输出处理完即删（checkpoints 保留至客户删除）、Sandboxes 保留至删除、Customer Credentials 不受 ZDR 覆盖、安全日志（不含输入输出）最长留 4 年；承诺不以客户内容训练，可拒绝第三方 / 政府调取内容。<br>**审计范围**：[官方公告](https://www.baseten.co/blog/audited-zero-data-retention-for-inference/)称 Armadin 于 2026-12-09 完成 **Model APIs** 独立审计，[完整报告须申请](https://trust.baseten.co/)，不覆盖 Dedicated |
| **Sail Research** | 🟢 默认 | 直连普通推理 API | [官方数据处理说明](https://docs.sailresearch.com/security#data-processing)：推理提示词与输出仅在内存短暂处理，不持久保存；未经书面同意不用于训练。承诺不覆盖 Files API 上传、Sailbox 状态与检查点、安全或审计记录。[计价页](https://docs.sailresearch.com/pricing)列明输入缓存写入的有效期为 **1 小时**，不代表提示词原文落盘 1 小时。[Batch 与后台 Responses](https://docs.sailresearch.com/requests_at_scale) 均可轮询取回结果，结果留存期限未核实；直连承诺不能外推至第三方网关或具体上游节点 |
| **Modal** | 🟡 / 🟢 已审计范围 | Model APIs（独立审计）；其他 Modal 服务另核 | [Modal 自身的审计说明](https://modal.com/zdr)（2026-11-30）称 Doyensec 独立审计范围为 Model APIs，[Doyensec 摘要](https://modal-cdn.com/zdr/Doyensec_Modal_ZDR_SAS_Q42026.pdf) 可公开下载，完整报告须申请；受审生产环境中提示词与路由缓存仅驻留内存；逐请求显式开启 mirroring 时请求 / 响应正文可能另行持久化，Shared Endpoints 不支持该功能。此项不等同于进入 Vercel Audited ZDR；截至 2026-12-13，[Vercel Modal 目录](https://vercel.com/ai-gateway/models/providers/modal) 仍标注自报 ZDR。不能外推至 Servers、Endpoints、Functions、日志平台或所有 Modal 服务；其他产品留存期须按各自官方文档核实 |
| **Wafer** | 🟢 默认且不可关 | Serverless | Serverless 请求默认 ZDR，无需 header、无开关可关闭；推理边缘不写 request / response body 到日志或数据库；prompt prefix 仅留在内存缓存；元数据（模型、token、成本、延迟、状态、账户、IP）保留约 13 个月、计费 7 年；仅转发已批准后端；Vercel Audited ZDR 已启动审计的合作方，报告发布前不等于已进入审计档 |
| **DeepInfra** | 🟢 / 🟡 | 自托管模型与第三方路由分开 | [服务条款 §5(a)、§7(b)、§18](https://deepinfra.com/terms)：DeepInfra 自营托管模型按合同 ZDR，处理并返回请求后按正常流程删除；此承诺优先于一般隐私页。客户书面要求或预先书面授权的支持数据，须在**问题解决后 30 天内**删除。无正文运维元数据、法律要求及安全 / 欺诈 / 滥用调查另计；主动选用 Batch、异步媒体、付费缓存等按功能期限。第三方模型遵循上游条款，不继承自营 ZDR |
| **Novita AI** | 🟡 | 托管模型 | 托管模型默认 ZDR、不留存 API IO，元数据 6 个月；第三方 Model Provider 不覆盖；2026-05-28–11-11 曾将 MiniMax 请求误路由至官方 API，内容可能被第三方留存；[Privacy Policy](https://novita.ai/legal/privacy-policy)（2026-05-13）明确客户服务内容另受客户协议约束，个人信息不训练，账户 / 交易留存 7 年，托管模型 ZDR 仍须以客户协议确认 |
| **Nebius Token Factory** | ✅ 组织级 | 企业 | 账户设置开启 ZDR，覆盖组织内支持的 chat-completion 端点；请求 / 响应内容处理后不保留；请求元数据与可观测数据不在 ZDR；删除不保证清除已有备份副本；DPA 2026-11-18；区域固定<br>**[前缀缓存](https://docs.tokenfactory.nebius.com/cached-tokens.md#data-privacy-and-cache-scope)**：ZDR 不关闭临时计算状态缓存；不保存提示词或响应原文，缓存无承诺 TTL。Serverless 同模型跨组织 / 项目 / Key 共享（含 OpenRouter 流量），专用端点按客户隔离；计费仍保留请求级 token 数及缓存命中占比。 |
| **Hyperbolic** | 🟢 | Serverless | [官方 Privacy FAQ](https://www.hyperbolic.ai/privacy/faq)（2026-12-13 核实）：默认零留存、不训练；推理输入仅在任务期间临时处理，完成后立即丢弃；例外：用户点赞 / 点踩的对话会作为反馈保留 |
| **Parasail** | 🟢 | Serverless / Dedicated | [官方隐私政策 §5、§10](https://parasail.io/legal/privacy-policy)（2026-09-08 版，2026-12-13 核实）：Serverless 与 Dedicated 不存储 / 不记录 Input 个人数据、不未经许可查看，仅为提供服务短暂保留，且不用 Input / Output 训练或改进服务；Batch 版本一般将 Input 留存并记录 **30 天**；元数据保留；法律保全例外 |
| **fal.ai** | 🟡 需销售 | Model APIs | [请求历史](https://fal.ai/docs/documentation/model-apis/media-expiration)默认保存输入输出 **90 天**；`X-Fal-Store-IO: 0` 仅关闭本次请求历史载荷存储，也可联系客户团队设置账户默认值；关闭载荷不等于完整 ZDR，覆盖范围须向销售确认。[队列结果](https://fal.ai/docs/api-reference/inference-api/queue/result)完成后通常保留 1 小时，≥ 10 KB 时为 6 分钟；开启载荷存储时按存储期取回。CDN 文件使用独立期限（可用 `X-Fal-Object-Lifecycle-Preference` 或账户默认过期时间）；删除请求载荷与输出文件不会删除输入文件。[自建 Serverless 应用](https://fal.ai/docs/documentation/serverless/data-retention)的标准输出与错误日志保留 30 天，不受上述请求头控制 |
| **RunPod** | ❌ / 🟡 | GPU 云 / Serverless 队列端点 | [Serverless 队列端点](https://docs.runpod.io/serverless/endpoints/send-requests)完成后保留结果：`/run` 异步 **30 分钟**，`/runsync` 同步通常 **1 分钟**（最长 5 分钟）。任务 `ttl` 从提交起算，含排队与执行，默认 24 小时、最长 7 天，不等于完成后的结果留存期。[Security & Compliance 文档](https://docs.runpod.io/references/security-and-compliance)（2026-07-20）确认 ToS 禁止主机查看 Pod 数据、提供容器隔离与 Secure Cloud（SOC2 / ISO27001 / PCI DSS）；此说明不覆盖负载均衡端点、Pod 存储或客户自建日志；[网站隐私政策](https://www.runpod.io/privacy)不足以证明 GPU 推理 ZDR，未核实全平台零留存承诺 |
| **Replicate** | 🟡 | API | 官方文档：API 创建的预测默认 1 小时后删除输入参数、输出值、输出文件与日志，不是 ZDR；Web UI 创建的预测无限期保留，可在面板手动删除 |
| **Lambda** | ❓ | Inference API | 官方称 Inference API 正在下线并迁移至 NVIDIA GPU 实例；[官方论坛](https://deeptalk.lambda.ai/t/inference-api-privacy/4553)曾称 Inference API 不留存 / 不训练，但旧 data-privacy 链接失效，无现行官方 ZDR 文档 |
| **Lepton / NVIDIA DGX Cloud** | ❓ | — | [DGX Cloud Lepton 文档](https://docs.nvidia.com/dgx-cloud/lepton/guides/) 已上线，但存储文档仅说明节点本地卷与静态 NFS 卷；DGX Cloud 条款仅约定 POC 结束 90 天内清除（安全日志除外）、退出过渡期后 30 天取回再 90 天内删除；仍无 ZDR |
| **Vercel AI Gateway** | ✅ / 🟢 | Gateway ZDR 路由；Audited 档仅限有公开报告的 provider | 网关仅记请求元数据，完成后不保留请求与响应正文；[上游 ZDR](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr#what-zdr-covers)需启用团队策略（每千次计费请求 $0.10）或逐请求设置 `zeroDataRetention: true`（无附加费），与禁止训练开关独立。Pro / Enterprise 或已购买额度的账户可用两种方式；有效 Token Pass 也支持逐请求 ZDR，即使月额度已用完。<br>**开启 ZDR 且使用 Vercel 密钥时**，网关自营搜索 / 抓取的供应商无 ZDR 承诺则拒绝；Batch 和异步视频也会被拒绝。**上游自带搜索 / grounding 不会被拦截**，可能由其他服务按各自政策留存；短期提示词缓存也不被网关视为留存。BYOK 密钥须另标记为 ZDR 合规，实际覆盖按自有协议核对；必要时关闭 Vercel 自有密钥回退。无合规路由时拒绝请求，Claude Fable 不支持 ZDR。<br>**审计档**：[2026-11-23 公告](https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway)称 Baseten / Modal / Wafer 已启动独立审计，provider 只有在公开报告后才进入 Audited ZDR 档，报告当时预计 2026-12-08 发布；截至 2026-12-14，[Baseten](https://vercel.com/ai-gateway/models/providers/baseten)、[Modal](https://vercel.com/ai-gateway/models/providers/modal)、[Wafer](https://vercel.com/ai-gateway/models/providers/wafer) 公开目录仍列自报 ZDR，未核实三家已进入审计档 |
| **LLM Gateway（托管版）** | 🟡 | 企业 ZDR；默认仅元数据不等于 ZDR | [留存文档](https://docs.llmgateway.io/features/data-retention)：Metadata Only 不覆盖独立的 Responses 存储；已保存的输入 / 输出项目最多保留 30 天，提前删除响应也不提前清除这些项目。发起时设置 `store: false` 可不保存。Batch 输入 / 输出 / 错误文件保留 30 天或手动删除。企业组织级 ZDR 要求 Responses 使用 `store: false`，停用压缩状态及网关响应缓存，拒绝新 Batch 和上传；密钥级只影响该密钥，不能等同整个组织。儿童安全标记内容除 Enterprise 外仍可能留存，Enterprise 除非协议另有约定；不能将网关政策外推为上游承诺。 |
| **Cloudflare AI Gateway** | 🟡 | Unified Billing | 仅 Unified Billing + Cloudflare 托管凭据；网关 ZDR 开关或 `cf-aig-zdr: true`；网关日志默认开启；关闭日志后仍记元数据和账单信息，不含正文；另行启用的 Logpush 任务仍可导出加密的请求与响应正文；BYOK 不适用；合作方 ZDR 名单未完整公开；[多上游路由](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/)自 2026-12-09 起仅新建网关默认开启，旧网关不自动切换；`cf-aig-allowed-providers` 限制到核准上游，`cf-aig-provider-order` 仅排序，不限制回退；模型别名不受总开关约束。上游 ZDR 与网关日志 / Logpush 独立核查；[Unified Billing 官方留存说明](https://developers.cloudflare.com/ai-gateway/features/unified-billing/#zero-data-retention-zdr)与 [Muse Ember 1.1 模型卡](https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/)确认该托管路由支持 ZDR，不外推至其他模型。<br>**另见原生 Workers AI（非 Gateway 路由）**：[官方数据政策](https://developers.cloudflare.com/workers-ai/platform/data-usage/#our-commitments-for-customer-content)承诺普通无状态推理在完成请求和响应交付后不保留输入输出，不用客户内容训练；运维元数据及安全、法律例外另计。客户主动启用的存储、应用或 Gateway 日志与缓存，以及 Batch、上传等有状态功能均按各自规则处理；不外推至 Gateway 第三方上游 |
| **Portkey** | 🟡 | 企业 | 仅企业版可自定留存、VPC / 私有化；日志 Dev 3 天 / Pro 30 天 / 企业自定义；[Security 文档](https://docs.portkey.ai/docs/product/enterprise-offering/security-portkey) 称采取最小留存与匿名化，[Prompt Caching 集成页](https://docs.portkey.ai/docs/integrations/llms/openai/prompt-caching-openai)（2026-08-06）提缓存不存储数据且符合 ZDR 资格；但仍无网关层独立公开 ZDR 政策（`portkey.ai/security` 仍不可直连，企业细则待复核） |
| **DigitalOcean GenAI** | 🟡 | 托管模型 | [Inference 隐私说明](https://docs.digitalocean.com/products/inference/details/data-privacy/)：DO 侧默认不存推理输入输出；第三方模型仍按上游条款。Claude Fable 5 / 5.1 / 5.2 上游强制保留提示词与补全 30 天；Files API 上传在上游保留至显式 `DELETE`。Batch 输出及错误文件在任务完成后保留 29–30 天；违规内容证据可保留最多 1 年。[Signals 预览](https://docs.digitalocean.com/products/inference/how-to/use-signals-with-serverless-inference/#how-signals-consent-works-for-serverless-inference)需团队主动启用，一项设置覆盖团队密钥的所有 Serverless Chat Completions 请求，不能按模型或密钥单独开；[追踪记录](https://docs.digitalocean.com/products/inference/details/data-privacy/#digitalocean-signals-public-preview)可能含提示词、回复、工具调用和中间步骤 |
| **OVHcloud AI Endpoints** | 🟢 | 欧洲 | [官方产品页](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/)（2026-12-13 核实）：明确标注 `Zero data retention: We keep only the data required for billing purposes`；EU 托管、不训练；未给固定留存天数 |
| **Scaleway Generative APIs** | 🟢 | 欧洲 | [官方隐私文档](https://www.scaleway.com/en/docs/generative-apis/security/data-privacy/)：默认 ZDR；仅匿名用量元数据 ≤ 6 个月；Batch 输入处理期 24 小时；Serverless 在服务异常（如 HTTP 500）或滥用调查时可能临时保存请求内容最长 2 周，专用部署不适用 |
| **STACKIT AI Model Serving** | 🟢 | 德国 / 奥地利 | [官方 FAQ](https://docs.stackit.cloud/products/data-and-ai/ai-model-serving/faq/)（2026-12-13 核实）：明确不存储任何客户请求数据、不用客户数据训练；措辞是「不存储」而非 ZDR 标签；无固定留存天数 |
| **GreenPT** | 🟡 | 欧盟 API | API 载荷仅内存、不持久化；网页聊天最多 12 个月；用量日志 90 天；EU 默认、US 端点可选；无正式 ZDR 标签 |
| **Crusoe Cloud（Serverless Inference）** | 🟢 | Serverless Inference | [Fast Mode 文档](https://docs.crusoe.ai/serverless-inference/fast-mode-inference/)：Standard 与 Fast 模式均支持 ZDR，不留存推理输入输出 |
| **FriendliAI** | 🟢 默认 | 全线服务 | [ZDR 说明](https://learn.friendli.ai/articles/7463982206-zero-data-retention)：全线服务默认 ZDR、不记录不训练，Dedicated 可选开日志，标准 DPA 并入条款 |
| **CoreWeave（Serverless Inference）** | 🟢 默认 | 自托管 Serverless Inference | [隐私与安全文档](https://docs.coreweave.com/products/inference/serverless/privacy-and-security)：自托管 Serverless Inference 默认 ZDR 架构，不留存推理输入输出 |
| **Featherless AI** | 🟢 / 🟡 | 开源权重 / Dedicated GPU | [Private LLM](https://featherless.ai/platform/private-llm)：开源权重全套餐无日志不训练，Dedicated GPU 含 VPC / ZDR / HIPAA BAA；当前无 SOC 2 Type II / ISO 27001 |
| **Chutes** | 🟡 | API / TEE | [Privacy](https://chutes.ai/privacy/)：系统不存 API 内容（支持 TEE / E2E），含 ≤ 24h 缓存 / 缓冲例外、元数据 24 个月、安全标记内容最多 2 年 |
| **Requesty** | ✅ 不可逆组织级 | 网关 | [Data Privacy](https://docs.requesty.ai/features/data-privacy)：默认欧盟加密日志 30 天；组织级 ZDR 单向不可逆，开启后锁定全 Key 关日志并停用网关缓存 |
| **Braintrust** | 🟡 | 内置 Topics / BYOC vs 可观测 | [Security](https://docs.braintrust.dev/security)：内置 Topics 模型（Baseten）默认 ZDR，BYOC 平台侧 ZDR；可观测 traces 按策略留存 |
| **Helicone** | ✅ 请求头 / 异步开关 | 代理层 | [Omit Logs](https://docs.helicone.ai/features/advanced-usage/omit-logs)：请求头 `Helicone-Omit-Request/Response: true` 或 `disable_logging()` 跳过内容留存，仅限代理层（不覆盖上游） |
| **Langfuse** | ❌ / 🟡 | 托管版 vs 自托管 | [Privacy FAQ](https://langfuse.com/security/privacy-faq)：不训练，留存最短 3 天、删后备份 30 天，托管版无 ZDR（可开源自托管隔离数据） |
| **LiteLLM Proxy** | 🟡 | 开源自托管代理 | [Logging 文档](https://docs.litellm.ai/docs/proxy/logging)：开源自托管代理，`turn_off_message_logging: True` 与 `no-log=True` 禁用正文日志；上游留存按所配模型商条款 |

---

## 四、聚合器 / 中转 / 代理 / 第三方网关

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **OpenRouter** | ✅ 自助 | 账户 / 请求级 | `provider.zdr: true` 遵循账户隐私设置与 guardrail，可按模型组设置；未显式选择时，自助账户默认允许 Safety Retention，企业账户默认仅 ZDR；要排除 Safety Retention，应在对应模型组选择 [ZDR only](https://openrouter.ai/docs/guides/features/zdr#allowing-or-excluding-safety-retention)；[2026-11-22 公告](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)称 canary 测试发现部分推理商未落实数据政策，公告当时撤除 125 个端点的 ZDR 资格（含预防性撤除）并下架 3 家服务商、通知可能受影响客户；该数量不是当前名单；恢复 ZDR 须保证与验证，改用持续 canary 检查与网络路径技术核验；2026-10-27 起所有请求（含 ZDR）在途筛查 CSAM，命中可留存供人工复核；Google 经 Vertex 的 Safety Retention 路由中，被标记 prompt 最长 90 天（不训练，非严格 ZDR）；未知 provider 按「留存 + 训练」处理；插件 / 工具不覆盖；元数据仍存；[Batch API](https://openrouter.ai/docs/guides/features/batch-api)不用于训练，但已存请求和结果文件分别自写入起保留 30 天，删批次可提前清除；隐私设置要求上游 ZDR 时不能运行 Batch，应改用同步 API<br>12-09 补充：2026-10-27 起 ZDR 流量会做 CSAM 实时扫描，被标记内容可能留存供人工审查与报告（不用于训练）；Google 经 Vertex 的模型自 2026-10-18 起需 Safety Retention，被标记提示词最长留存 90 天，不属于严格 ZDR，需在 Allow / ZDR only 之间选择。<br>**[服务端工具](https://openrouter.ai/docs/guides/features/server-tools#privacy-and-regional-availability)**：Subagent / Advisor 将请求级 `provider` 偏好（含 `zdr`）传给内部推理；Fusion / Image Generation 的内部推理遵循账户或 guardrail，不继承请求级偏好。推理 ZDR 不覆盖托管沙箱与已存文件，不改变第三方搜索 / 抓取后端的留存。账户或 guardrail 强制 ZDR 时，网页搜索 / 抓取与网页搜索插件拒绝 Firecrawl，并非其他后端也适用 ZDR。<br>**历史测试路由**：[Tinsel Alpha](https://openrouter.ai/stealth/tinsel-alpha) 已披露为 Meta Muse Ember 1.1；供应商可能保留提示词与补全，但不用于训练。该说明不外推至现行 [`meta/muse-ember-1.1:free`](https://openrouter.ai/meta/muse-ember-1.1:free) 或 Meta 直连 |
| **Perplexity** | 🟡 | 企业协议 | 非默认；[官方隐私说明](https://docs.perplexity.ai/docs/resources/privacy-security)：Orchestrator ZDR 需符合资格、签书面协议并完成账户级配置；[模型目录](https://docs.perplexity.ai/docs/orchestrator/models)明确 `amazon/ergo-1.0` 对启用 ZDR 的组织不可用，不能沿用 Bedrock 直连承诺；Agent API 仅限 ZDR 模型；Embeddings API 默认零留存；部分上游要求有限留存；收 usage 元数据；SOC2 Type II |
| **Straitly** | 🟡 | 默认推理 / 有状态 Responses 另计 | [ZDR 文档](https://straitly.ai/docs/data-retention)称普通推理的提示词与输出不落盘、不训练；[隐私政策 §1.3、§3](https://straitly.ai/privacy)另列明：保留计费元数据、可能引用请求片段的上游错误文本及拒绝说明；Responses API 会话状态保留 **30 天**。公开文档未明确 `store: false` 对该状态的作用，Flash 1017 的具体上游与故障切换范围未核实，不按全链路 ZDR 处理 |
| **OpenScale** | ✅ 自助 | 账户级 `Private + ZDR` | [数据留存文档](https://openscale.so/docs/data-retention#data-retention)：2026-12-07 起创建的账户，以及此后选择默认档 `Private` 的账户，请求与响应正文加密保留 **30 天**（包括 Chat Completions / Anthropic Messages）；更早且未切换的账户不据此推断。`Private` 的 Responses 对象默认保留 30 天，Conversations 保留至删除，Batch 文件保留 30 天；`store: false` 控制 Responses 对象，不视为覆盖账户级正文留存。账户所有者或管理员可自助开启 `Private + ZDR`，清除账户已存内容，并停用有状态 Responses 功能、Conversations API 和 Batch API；计费与支持所需的请求元数据仍保留 **30 天** |
| **Poe** | 🟡 | 消费端 | [隐私中心](https://poe.com/pages/privacy-center)的全盾 / 半盾区分数据共享权限，不是 ZDR 承诺。[临时聊天](https://help.poe.com/hc/en-us/articles/19944206309524-Poe-FAQs)仅限官方机器人：不进历史或 Memory；消息自创建起 24 小时内删除，上传文件为安全审查最多保留 15 天，法律或安全需要时可延长。不等于即时零留存，不外推至 Poe API 或上游供应商 |
| **AiHubMix** | 🟡 | 全站网关 | [Data-Pravicy](https://docs.aihubmix.com/cn/api/Data-Pravicy) 与[官方博客](https://aihubmix.com/blog/zh-CN/aihubmix-supports-janitorai-roleplay-chat-with-zero-data-retention-on-by-default)确认全账户默认网关层 ZDR（不存正文、留元数据），含调试模式 / 账号封禁合规通知 / 邮件退出三项例外，非端到端 ZDR |
| **lmuai 灵眸AI** | 🟡 | 全站 | 请求体 / 响应不持久化、转发后内存释放；调用元数据 90 天、错误日志（可含截断请求片段）90 天；账号注销后 30 天；企业档可开启审计日志留存请求 / 响应；无 ZDR 术语<br>12-09 补充：调用元数据与错误日志各 90 天（错误日志可含截断请求片段）；账户数据仅存中国境内 |
| **PrimeRouter** | 🟡 | 全站 | 默认不存 prompt / 回复，除非用户或管理员显式开日志；元数据默认 90 天清理、计费 ≥ 5 年、安全审计 1 年；删号后 30 天宽限；无 ZDR 术语；v1.2 的 TEE / 加密会话说法未在现行政策中找到；[About](https://primerouter.ai/docs/en/about/about) 与 [User Agreement §5](https://primerouter.ai/docs/en/about/user-agreement) 确认默认不留日志 / 提示词正文，规范隐私页留存天数仍待核实 |
| **SCNet 国家超算互联网** | ❌ / ❓ | 全部 | 用户协议第 4 条仅指向《隐私政策声明》，该声明页多次 404、无法引用；无零留存承诺；FAQ 称停用账号存储仍在、删户才删环境；按无 ZDR 处理 |
| **PoYo** | ❌ | 全部 | 收集 Content Data（prompt / 图 / 视频 / 音乐 / chat）与 API Usage Data（key、请求日志、生成历史），为改进服务与支持保留；无固定天数；删除须邮件 support；无 ZDR |
| **HiAPI** | ❌ | 全部 | 生成结果存其存储供下载：temp ≈ 7 天 / persistent 至删除 / static 永久；API 调用日志默认 90 天；不用请求 / 输出训练；无 ZDR |
| **CometAPI** | 🟡 | 全站 | 官方政策：不收集、不存储、不记录任何 prompt / 输入 / 输出 / 对话内容；自动收集 IP / 浏览器 / 时间 / 页面 / OS（未给期）；request logging 由用户控制；无 ZDR 术语<br>12-09 复核：不存储声明来自首页 FAQ，属营销页说法，未给出期限 |
| **APIXO** | ❌ | 全部 | 收集 prompt、请求参数、输出、用量、运营 / 安全日志、cookie；按类别 / 账户 / 合规「必要」保留，无固定天数；仅称 MCP 内容不训练自有模型；v1.2 的「部分 URL 保留 15 天」未在现行政策中找到 |
| **LinkModel** | 🟢 | 默认全站 | 官方 `llms.txt`：Zero Data Retention by default（prompts / outputs 处理完不存）；About 页「0 Days Data retention available」；隐私政策称上传媒体限期自动删、不训练；API 日志为计费 / 调试保留「合理期间」；无独立审计 |
| **Muapi** | ❌ | 全部 | 子处理商含 AWS EC2 / RDS（账户 + 请求记录）、S3（上传 + 生成文件）、模型商（逐请求 prompt / 设置 / 文件）；保留期 = 账户存续 + 政策期；无 ZDR、无天数 |
| **Autom** | ❌ | 全部 | autom.dev（WEBAPI GROUP SAS，法国，2026-10-24）：完整 API 请求日志保留 3 个月，之后仅留 method / URL / 响应时间至合同结束；内容仅 EU / EEA 处理；无 ZDR（tryautom.com 为另一公司） |
| **302.AI** | 🟡 | 部分产品 | 政策仅在 `price.302.ai` 子域可取（2022-09-22），保留期「按需 / 法律 / 争议」无天数、无 ZDR；FAQ 称机器人信息存本地、服务端不留存；Studio 对话仅存本地浏览器、有无痕模式 |
| **GlobalGPT** | ❌ | 全部 | 2026-11-25 生效：收集 User Content / 设备 / 日志，按「合理必要」保留无固定期；删号不自动清除，需邮件申请，备份可能残留；仅 Business 套餐承诺不训练；无 ZDR |
| **DMXAPI** | 🟡 | 全站 | 2025-07-14 版：不收集 / 不保存 / 不记录 / 不出售用户与 AI 交流内容，不写入服务器或数据库；自动收 IP / 浏览器 / 时间 / OS（无期限）；用户协议保留法定留存义务；无 ZDR 术语 |
| **CodingPass** | 🟡 | 网关 | [隐私政策](https://codingpass.ai/privacy)（2026-12-08 版）及[服务条款 §13](https://codingpass.ai/terms)：常规不保存提示词、代码 / 文件、输出、工具调用及结果；安全 / 滥用调查或账单争议可临时记录、审阅相关请求，结案删除，未公布固定上限。用量元数据 13 个月；删号 30 天后清除账户资料，发票与税务记录依法保留；上游按各自 API 条款处理，不视为端到端 ZDR<br>12-09 补充：隐私政策称请求内容常规不落盘，仅在安全 / 滥用调查或计费争议时临时保留；使用元数据保留 13 个月 |
| **CommandCode** | ✅ 自助 | CLI / Provider API，按模型 | [ZDR 开关](https://commandcode.ai/docs/resources/zdr)：CLI 设 `CMD_ZDR=1` 或 [API](https://commandcode.ai/docs/provider) 传 `x-cmd-zdr: 1`，只走不留存、不训练的上游；无合规路由返回 `422 cmd_zdr_no_providers`，不降级。BYOK 须自行确认并标记 `"zdr": true`；Claude Fable 5 / 5.1 不支持。按[隐私政策](https://commandcode.ai/privacy)，未开启时请求内容通常最多留 **30 天**，免费模型会话可能用于模型改进；开启后仍保留不含正文的计费与安全元数据。<br>**免费模型**：[活动说明](https://commandcode.ai/docs/resources/pricing-limits)明确 [Muse Ember 1.1 Free](https://commandcode.ai/models/muse-ember-1-1-free)（`meta/muse-ember-1.1:free`，免费至 2026-12-15）可在 ZDR 会话中使用；Flint 1.1 与 Beam 1.0 Contributor 则会被拒绝。不可按“免费”统一判定 |
| **LLM Gateway** | ✅ / 🟡 | Enterprise 组织或 API 密钥级 | [ZDR 策略](https://docs.llmgateway.io/features/compliance)按模型筛选上游。组织级启用前须选择 Metadata Only，并关闭所有项目的响应缓存和共享会话；密钥级仅约束该密钥。ZDR 要求 Responses 显式设置 `store: false`，不支持 `background: true`、`conversation` 参数或新建 Batch；网关仍可加密保留被标记的儿童安全相关请求。<br>**[仅记元数据不等于 ZDR](https://docs.llmgateway.io/features/data-retention)**：已存 Responses 和 Batch 文件的默认期限为 **30 天**，Conversations 自最后使用起保留 **30 天**。[共享会话](https://docs.llmgateway.io/features/shared-sessions)默认关闭；开启后，开发者提问与编程助手的最终答复自会话最后一次请求起保留 **1–30 天**，关闭不会清除旧记录。ZDR 下不记录共享会话。[EU 端点](https://docs.llmgateway.io/features/eu-endpoint)也不保存共享会话，但账单元数据仍存于美国 |
| **DevPass（LLM Gateway 个人订阅）** | 🟡 | Lite / Pro / Max；非企业 ZDR | [隐私政策](https://devpass.llmgateway.io/legal/privacy)与[补充条款 §5](https://devpass.llmgateway.io/legal/terms)：普通请求结束后不留提示词和输出；有状态的 `/v1/responses` 输入与输出项最长保留 **30 天**，请求中设 `store: false` 可关闭该项存储。被过滤器标记的滥用请求可加密保留，通常 **90 天**，向 NCMEC 报告后可保留 **1 年**。请求元数据保留至活跃订阅结束；上游按各自政策处理，开启不训练路由也不等于零留存。 |
| **RouterPlus** | ❌ / 🟡 | 普通端点 / 组织策略 | [数据政策](https://app.routerplus.com/docs/data-policy)：普通非专属端点默认加密记录请求与响应正文，最长 **30 天**，不用于训练。专属端点（含回退至公共模型）、私有部署及已退出记录的组织除外。关闭日志不清除历史记录，也不改变上游政策。Optimize 的评测用例和候选回答另存至删除该次搜索。<br>**HIPAA 模式**同时关闭正文日志并限制上游路由，无合规路由返回 `403 guardrail_blocked`；不允许新建 Optimize 搜索或调用托管工具。该模式本身不等于签订 BAA |
| **Zro（MoonMath）** | ❌ / 🟡 | 按单次请求的额度来源 | [条款](https://zro.moonmath.ai/terms)与[隐私政策](https://zro.moonmath.ai/privacy)：**Free 每日赠额**可留请求内容和日志，不享受不训练承诺，未列固定期限。付费套餐、用量包（含 Free 账号用量包）、推荐额度及 Zro Tokens 覆盖的请求，除短期缓存外不留正文，未经单独明确同意不用于训练。计费元数据另存，基础设施商的运维日志按各自条款处理。<br>**[提示词缓存](https://zro.moonmath.ai/docs/prompt-caching)**按账号与模型隔离，同账号多把密钥可共享。`x-zro-cache-ttl` 可选 `5m`、`1h` 或 `24h`，限制的是未复用时长，须核对响应头；不是关闭缓存或默认 24 小时删除 |
| **dl.new** | ❌ | 托管服务 / 自带密钥另计 | [隐私政策](https://dl.new/privacy)称网关不存提示词、代码及回复原文；免费层的会话摘要、安全标签与审核决定保留 **90 天**。托管 DeepSeek V4.1 Flash 的推理商可将抽样请求的完整输入输出及失败请求内容留 **7 天**，标记会话最长 **90 天**；部分上游条款允许使用输入训练。非端到端 ZDR；自带密钥直连按所选供应商条款处理 |
| **Atlas Cloud** | 🟡 / ✅ | 企业审批 | 标准服务 Customer Content 临时留 ≤ 7 天；Enterprise ZDR 仅限合格企业客户 / 获批模型 / 专属环境，按单独 Addendum；运营元数据可留；不用客户内容训练自有模型；非 HIPAA |
| **Charm Hyper** | ✅ 自助 | 套餐 / 额度级 | 官方套餐页：Personal 五档明确「not ZDR」；Team 各档与预付 Hypercredits（含自动充值）「always ZDR」；PAYG 含 ZDR 不限速；Enterprise 另有数据驻留 / 专属实例 / 请求日志；ZDR 套餐不存 prompt，账户数据删后 30 天 |
| **OpenKodo** | 🟡 | 网关 / 指定上游 | [官方留存表](https://openkodo.dev/docs/privacy)：网关计量后丢弃提示词与回复、不训练；上游 DeepSeek V4.1 Flash 1017 / Eco、V4 Pro 0813、GLM-5.3 / Flash / FlashX、Hunyuan 4 / 4 Flash、MiniMax M4 为 0 天；Claude Haiku 5.5 / 旗舰 Claude 的安全审查请求、旗舰 GPT 滥用日志可留至 30 天。生成媒体由上游保存，期限未公布。[隐私政策](https://openkodo.dev/legal/privacy)：删号后账户资料留 90 天、用量元数据最长 24 个月，账单依法可留 7 年；不可将网关声明外推至所有上游<br>12-09 补充：官方表显示上游 DeepSeek V4.1 Flash 1017 / Eco、V4 Pro 0813、GLM-5.3 系列、Hunyuan 4 系列、MiniMax M4 为 0 天，Claude 系列与 GPT 系列为 30 天（安全 / 滥用监控） |
| **OpenDesign** | 🟡 | Go 网关、Cloud 与本地 / BYOK 分开 | [Go 目录 FAQ](https://go.open-design.ai/models/) 原文证实 `OpenDesign Go enforces Zero Data Retention`，不留提示词、输出或媒体内容，仅记账户、模型、用量及账单元数据；[Cloud 隐私政策](https://open-design.ai/privacy/)说明 hosted Cloud 请求内容会转交上游并按适用条款处理，Cloud 分析事件通常保留 90 天，未核实逐路由端到端 ZDR；本地 / BYOK 的推理请求直连所选模型商，仍受模型商条款约束；[桌面 v0.27.3 隐私说明](https://github.com/nexu-io/open-design/blob/open-design-v0.27.3/PRIVACY.md)注明：同时开启匿名指标和对话与工具内容共享时，经截断与脱敏的提示词、回复及工具输入输出可能经遥测中继发往 Langfuse；BYOK 密钥不属于遥测字段，Cloud 的 90 天不能套用于桌面遥测 |
| **FreeBuff** | ❌ / ❓ | 2026-12-26 起的部分模型 / 功能 | [隐私政策](https://freebuff.com/privacy-policy)标明生效日期为 2026-12-26；仅部分模型 / 功能收集 Prompt、项目代码与 agent traces 用于训练，相关数据可能转授 / 出售；留存按合理必要，去标识化、并入模型或交第三方后的数据可能无法撤回。未证实全产品默认训练，也未确认通用 ZDR / 企业例外范围 |
| **DeepAI** | ❌ | 全部 | 收集 User Content 并用于训练模型，且可向第三方出售 Identifiers 与 User Content；可在 Your Privacy Choices 退出训练；留存「必要 + 法律 + 商业目的」无天数；无 ZDR；v1.2「删号后 7 天删除」未在现行政策中找到 |
| **Swarms Cloud** | ❌ | 默认非 ZDR | 官方隐私政策（2026-11-30 版）：全档默认将 Agent 交互 / Completions 用于训练 / 微调 / 评测并可能转授；「No Data Tracking」或邮件退出仅影响新数据；有 `persistent_memory=False` / 本地选项 |
| **OpenCode** | 🟡 | 按模型 / 托管 agent 例外 | [隐私政策（2026-12-01）](https://opencode.ai/legal/privacy-policy)：在 OpenCode App 用第三方账号登录时，令牌存本机，提示词 / 代码 / 文件从设备直发模型供应商，不经 Anomaly 服务器；其中[个人 Google AI Ultra 试点](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)至 2027-01-09，仅限合资格个人订阅者或家庭管理员；授权仅限推理，不授予 Gmail / Drive 访问权。[OpenCode 接入说明](https://opencode.ai/docs/providers/#google)：该登录按未付费服务条款处理，提示词、代码、工具调用及输出可被记录、用于模型改进及人工审核，非 ZDR；不等于 OpenCode Console / Go 或付费 Gemini API 密钥。托管 Agent 会话 / 沙箱末活 30 天；邮件正文 90 天或更早随断开 / 删除工作区清除，发件人、收件人、主题、最多 200 字符预览及草稿 / 回复 / 备注在审核队列存至断开或删除工作区。Connected Services 日志 ≤ 30 天；Go 控制台 workspace privacy 可阻止训练型端点；逐模型留存见 §五；[Console Batch](https://opencode.ai/docs/console/api/batches#data-retention) 不存批次请求和结果正文，上游 Anthropic 留 29 天，OpenAI / xAI / Gemini 约 30 天；删除已结束批次可提前清除上游副本，xAI 除外（留到到期）。合规义务工作区不能使用，非 ZDR |
| **xKiro** | 🟡 | 全球；xKCode | 官方隐私政策（2026-11-28）：正常运营不存聊天内容，但保留请求元数据 / IP / UA；失败请求副本 12 小时后删；图像 prompt / 上传图 / 生成图会存储且公开链接不自动删；无 ZDR |
| **OpenStarry** | 🟡 | 全球；API 中转 | 官方协议：请求内容不持久化、转发后不留存、不用于训练；账号注销后 90 天删除；计费流水留 5 年；上游服务商可能留存；正文未用 ZDR 术语<br>12-09 补充：API 元数据保留 30 天、计费流水 5 年、注销后账号数据 90 天；上游服务商可能留存 |

---

## 五、编程工具 / 订阅计划

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **GitHub Copilot** | 🟡 / 🟢 | 付费 vs 个人 | [OpenAI 托管说明](https://docs.github.com/en/copilot/reference/ai-models/model-hosting#openai-models)列出 GPT-6.3 Astra，GitHub 与 OpenAI 签有供应商 ZDR 协议；xAI 及 Anthropic GA 也有 ZDR 协议；Claude Fable 5 / 5.1 / 5.2 默认不在 ZDR，企业可申请限时豁免至 2026 年底，之后走 EFS；个人 Free / Pro / Pro+ / Max 自 2026-04-24 起可被用于训练，可在个人 Copilot 设置退出<br>**GitHub 托管会话另计**：[Actions 会话与云沙箱](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github#comparison-of-github-actions-based-sessions-and-cloud-sandboxes)的聊天数据分别留存 **28 天**与**账户生命周期**；[默认可见性](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data)分别是仓库读者可见与不共享。以上不等同于模型供应商 ZDR，亦不适用于云沙箱快照的留存期限。<br>**Gemini 路线另计**：[GitHub 模型托管文档](https://docs.github.com/en/copilot/reference/ai-models/model-hosting#google-models)说明该路线在 Google Cloud 使用 Durable Caching，加密缓存最多保留 **24 小时**，不用于训练或微调；不外推到其他模型或托管会话。 |
| **Gemini（Google Workspace）** | ❌ | 工作 / 学校账号的聊天历史，非 API | [独立网页及移动端](https://support.google.com/gemini/answer/14620100?hl=en)默认保留 **18 个月**，管理员可改为 3 / 18 / 36 个月或关闭。核心服务的聊天与上传文件不经人工审阅、不用于改进生成式模型；附加服务（如 Cloud Identity、Workspace Individual）的聊天可能被人工审阅并用于改进。<br>**[Gmail、Docs 等侧栏](https://support.google.com/a/users/answer/16880047?hl=en)**按应用分别保存，默认**无限期**保留，自动删除只针对不活跃会话，设置权限由管理员控制；清除侧栏历史不影响独立端。2026-12 起收到新版侧栏的合资格 Gemini Beta 工作区，旧对话转入只读 `Past chats`，不是删除 |
| **Grok Build（原 Cursor）** | ✅ 自助 | 免费 + Pro / 团队 | [Privacy Mode](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance) 防止覆盖内容用于训练；多数模型供应商有 ZDR 协议，少数模型与 BYOK 例外。单看供应商承诺不代表 Cloud Agent 不留存：[Cloud Agent](https://docs.grok.com/build/agents-window/cloud-agent/security-network) 会话状态（含提示词、响应、工具调用）默认无限期保留，Enterprise 可设 90 天；环境快照闲置 30 天后删除 |
| **Windsurf / Codeium（Devin Desktop）** | 🟡 | 付费 vs 免费 | 默认可能训练；付费版关闭训练后对模型商启用 ZDR，Teams 仅管理员；Enterprise 未经书面同意不训练；Free 无退出通道；DPA 写明终止后 30 天内删除；[devin.ai/security](https://devin.ai/security) 与 [个人条款](https://devin.ai/windsurf/terms-of-service-individual)（2026-11-16）确认对模型商强制执行 ZDR、企业数据不训练 |
| **Zed** | 🟢 / 🟡 | Zed 托管模型 / 指定安全留存模型 | [托管模型条款](https://zed.dev/docs/ai/privacy-and-security)：Zed 默认不保留提示词和代码上下文；供应商协议要求不训练、推理零留存，但 Claude Fable 5 / 5.1 / 5.2 等指定模型由上游为安全审查保留输入和输出**至少 30 天**，Zed 无法退出。自带密钥、外部网关及订阅按各自条款；[主动反馈](https://zed.dev/docs/ai/ai-improvement)可分享会话，编辑预测训练数据另须自愿参与 |
| **JetBrains AI** | 🟡 | AI Enterprise | 条款称不用输入 / 输出训练；官方服务商页（2026-09-29 更新）列 OpenAI、Google、AWS、Anthropic、SpaceXAI；AI Enterprise 由单一供应商供电；未使用 ZDR 术语；详细数据 opt-in 且 ≤ 30 天 |
| **Continue.dev** | 🟡 | 取决于配置 | [离线指南](https://docs.continue.dev/guides/running-continue-without-internet)与[开发数据文档](https://docs.continue.dev/customize/deep-dives/development-data)确认无第一方托管推理，默认 PostHog 匿名遥测可关、开发数据存本地 `.continue/dev_data`；请求发往所配置模型商并适用其留存政策；本地模型则数据不外发 |
| **OpenCode** | 🟡 | 按模型 | 逐模型留存表：多数 0 天；Grok 4.7 / Claude Haiku 5.5 为 30 天，GPT 6 Luna / GPT 5.6 Luna 的滥用监控日志最多留 30 天；Gemini 4 Argon 55 天；Muse / Iceman Contributor 非 ZDR、涉及训练许可；Beam Contributor 留 30 天，免费以允许用提示词和补全训练为条件；[Go 逐模型表](https://opencode.ai/docs/console/go/#privacy)中普通 DeepSeek V4.1 Flash 与 V4 Pro 标 **0 天**，协议按月续签，当前有效至 2026-12-31。限时 **Flash Fast** 在 12-12 快照中为 0 天，12-13 复核时未再单列，不据此判断停用或推及 Console Ultra Fast。付费 Go 非全模型 ZDR。<br>**Console**：[GPT-6.3 Astra](https://opencode.ai/docs/console/models/#endpoints) 属 OpenAI API 路由，[隐私例外表](https://opencode.ai/docs/console/models/#privacy)列明该类请求留存 **30 天**。[Console 免费 DeepSeek V4.1 Flash / Hy4 flash](https://opencode.ai/docs/console/models/#free-models)仅有这两款的模型供应商零留存、不训练承诺，不推及网关或其他模型；[Console 免费模型](https://opencode.ai/docs/console/models/#privacy)中 Muse Ember 1.1 Free 不用于训练、留存 30 天；SubQ Savant 1.4 Free 不用于训练，但上游可留存并审查滥用，未载固定期限；Flint 1.1 Free（`flint-v1.1-free`）留存 30 天，免费期收集的数据可能用于改进模型；三者均非 ZDR。<br>**NVIDIA 免费试用端点**：Nemotron 3.5 Lightning Free / Super VL Free 会记录使用情况，用于安全与产品改进，不应提交个人或机密数据；**Seedream 5.5** 不适用 ZDR |
| **OpenClaw** | 🟡 | 自托管（MIT） | 官方隐私政策：开源、跑在自己硬件、无中间托管服务、不接收网关数据；默认仅版本检查，匿名统计需主动开启；无 ZDR 术语，会话数据落本地、上游 provider 政策仍适用 |
| **Tabnine** | 🟡 / 🟢 | 全部套餐 | 不训练、不保留客户代码（no-train-no-retain），代码仅推理期内存处理、输出即丢弃；集群指标 / 日志留 1 周；未使用 ZDR 术语；可 VPC / 本地 / 气隙 |
| **Amazon Q Developer** | 🟡 | Pro vs Free | Pro 不用于改进或训练；Free 除非退出否则可被用于改进（含训练）；官方称存储提问 / 响应 / 代码，未给天数、无 ZDR 开关；按环境（Console / IDE / CLI）分别 opt-out |
| **Sourcegraph Cody** | 🟡 | 企业 | 合作 LLM 对输入输出零留存（滥用检测除外）且不训练；Sourcegraph 自身仍按服务必要期限保存用户内容 |
| **Sourcegraph Amp** | 🟢（符合条件模型） | Enterprise | 符合条件模型强制 ZDR，否则 MDR；安全 / 滥用 / 法律例外、部分模型 30 天、KV 缓存不含原文；所有用户可用 MDR；BYOK 走上游政策 |
| **Cline** | 🟡 | BYOK | 开源客户端直连，无自有 ZDR；转发第三方模型商，部分可训练除非退出；自建 VPC / 本地推理时 Cline 不见代码 |
| **通义灵码 / Qoder CN** | 🟡 | 全部套餐 | 通义灵码入口已并入 Qoder CN 政策（2026-11-27 生效，控制者通义云启）；去标识内容可用于改进 / 优化，隐私模式可管理；未使用 ZDR 术语，按必要期限保留 |
| **文心快码 Comate** | 🟡 | 全部 | 官方隐私协议：不对代码做存储、分析、加工或训练（除非显式授权）；问答历史 / 主题按法定期限保留；私有化版数据不出私域；未使用 ZDR 术语 |
| **腾讯 CodeBuddy** | 🟡 | 全部 | 官方 DPSA：不对代码存储 / 分析 / 训练、不与其他用户共享；日志含项目 ID、工作区、文件操作，随功能存续、终止后 7 天删；账号注销后 30 天删；未使用 ZDR 术语 |
| **字节 Trae / MarsCode** | 🟡 | 国内 vs 国际 | 隐私政策 2026-12-02 生效；仅本地且不开云功能时代码留本地；云端代码存服务器；索引嵌入后删明文、仅留向量与元数据；去标识数据可训练、用户可限制；MarsCode 未取得可读政策 |
| **Claude Code（Anthropic）** | 🟢 需审批 | 商业 API / Enterprise vs 消费端 | [Claude Code ZDR](https://code.claude.com/docs/en/zero-data-retention)：商业 API 继承 Legacy ZDR，Enterprise 有独立组织级 Claude Code ZDR（启用后禁用云会话 / Artifacts 等）；消费端（Pro / Max）非 ZDR |
| **AWS Kiro** | 🟡 | Enterprise vs Free / 个人付费 | [Data Protection](https://kiro.dev/docs/privacy-and-security/data-protection/)：Free / 个人付费默认可用于改进（可退出）且 Free 滥用留存 60 天；Enterprise 不改进、可选日志入自有 S3；无完整 ZDR 开关 |
| **Augment Code** | 🟡 | 全站 / 企业 | [Security](https://www.augmentcode.com/security)：永不用专有代码训练、不可提取架构、SOC 2 Type II / ISO 42001 / HIPAA BAA，支持按留存策略设模型白名单 |

---

## 六、语音 / 音视频 / 图像工具

> [!NOTE]
> **本类核心结论**
> - **语音厂商的 ZDR 颗粒度最细**：Deepgram、AssemblyAI、Speechmatics、Gladia、Soniox、Cartesia 各有端点（实时 vs 预录 / 批量）、套餐、区域例外，必须逐项确认。
> - **图像 / 视频工具整体偏弱**：Leonardo、Stability 无 ZDR；Runway、Higgsfield 标准条款允许训练；Black Forest Labs Managed API 明确零留存，HeyGen、ElevenLabs 仅企业合同或专属实例支持。

### 6.1 语音 / 音频

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **Deepgram** | ✅ / 🟡 | 语音 API | 默认加入 MIP（模型改进计划）并留存；请求加 `mip_opt_out=true` 即零留存、响应后不存；账户级需联系开通；元数据 / 用量日志可查 90 天；区域端点 `api.{us,eu,au,in}.deepgram.com` 需配合 opt-out |
| **AssemblyAI** | 🟡 | 语音 + LLM Gateway | 退出训练后流式 / Sync / Dictation / TTS 零留存；异步预录无 TTL 时音频 24–48h、转写 30 天，TTL 最短可设 1 小时，BAA 默认 72 小时；付费可在 Data Controls 自助退出，免费用户不可 |
| **Speechmatics** | 🟢（实时）/ 🟡（批量） | 语音 API | 实时音频仅内存处理、不写持久存储、转写丢弃；批量音频 / 转写 / 配置存 7 天后自动删除；训练默认关闭、需显式 opt-in；语音模板会话后不留；本地部署最彻底 |
| **Gladia** | 🟡 | 语音 API | 免费全量存 1 年；付费音频 + 转写 3 周、元数据 1 年；企业自定义「zero」为 24h 内删；独立 ZDR 仅 Enterprise、立即删除，禁用 `/v2/upload` 与轮询，需外链 `audio_url` + 回调；另据 [EU 新版留存文档](https://eu.docs.gladia.io/data/retention/)（2026-11-12 更新）：实时会话与预录任务默认保留 **90 天**、录音默认 **30 天**，启用 ZDR 工作区不保留录音、转写或上传文件，预录任务仅留至回调发送 |
| **Soniox** | 🟢 | 语音 API | 默认零留存；实时 API 全内存；Async API 音频 / 转写 30 天后自动删除；日志不含原始音频 / 转写，仅记用量元数据；不训练；SOC2 / ISO27001 / HIPAA |
| **Cartesia** | 🟡 | TTS / STT | Enterprise 可开 ZDR（Playground 组织隐私开关，开启后对所有合规请求生效）；不保留内容、保留运营元数据；声音克隆 / PVC / 声音创建不覆盖 |
| **Inworld** | ✅ / 🟡 | 直连语音 API / 第三方网关另计 | [直连 ZDR](https://docs.inworld.ai/portal/zero-data-retention)可由 Developer 及以上套餐的所有者或管理员开启，工作区设置优先于组织默认值。覆盖 TTS 文本及生成音频、同步 / 流式 STT；不含克隆样本、声音设计脚本、计费元数据及第三方 LLM。开启后异步 / 批量 TTS 若由平台保存结果会拒绝提交，可改投自有存储。[异步 STT](https://docs.inworld.ai/stt/async-transcription) 的托管录音与转写结果分别保留 **7 天**，Files 上传文件有独立有效期。<br>[Realtime API](https://docs.inworld.ai/portal/zero-data-retention#realtime-api) 在建立连接时读取开关；中途开启须重新连接才生效。开启后提示词、转写及响应文本不写入日志，请求 / 响应正文不进入诊断追踪；文本推理另见 §三。<br>**[Vercel AI Gateway 目录](https://vercel.com/ai-gateway/models/inworld/inworld-stt-1)**的 STT-1、TTS-2、TTS-2 Flash 均未标为 ZDR 或不训练，不能套用直连开关，也不能据此认定实际用于训练 |
| **Rev AI** | 🟡 | 语音 API | [现行安全页](https://docs.rev.ai/api/security)：作业最长保留 30 天，到期全部删除不可恢复；可账户自动删除、任务 `delete_after_seconds` 或手动 `/delete` 提前删；仅保留任务记录用于计费；API 本身非默认 ZDR |
| **LiveKit（LiveKit Inference）** | 🟢 默认 | 全套餐 `inference.LLM/STT/TTS` | [LiveKit ZDR](https://livekit.io/blog/how-we-handle-zero-data-retention-in-livekit)：全套餐 `inference.LLM/STT/TTS` 默认全链路 ZDR；Observability（30 天）、克隆样本（12 个月）等有状态功能另计 |
| **Vapi** | ✅ 组织级开关 | 语音 Agent 组织级 | [Vapi ZDR](https://docs.vapi.ai/security-and-privacy/zero-data-retention)：仪表盘组织级 ZDR 开关停存录音 / 转写 / 摘要 / 日志，与 HIPAA 模式互斥 |
| **Retell AI** | 🟡 | 语音 Agent | [Retell ZDR](https://www.retellai.com/glossary/zero-data-retention)：无正式 ZDR，最接近为 `Basic Attributes Only`（Webhook 仍下发转写与 10 分钟录音链接），留存默认永久、可设 1–730 天 |

### 6.2 创意 / 音视频 / 图像工具

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **ElevenLabs** | 🟡 | Enterprise | Zero Retention Mode 仅 Enterprise、按请求加 `enable_logging=false`；覆盖 TTS、STS、STT、Music、SFX、ElevenAgents（仅 API 流量）；Web UI、图像 / 视频、声音克隆 / Dubbing / Studio 不覆盖；非 ZDR 备份最长 30 天 |
| **Runway** | ❌ / 🟡 | 标准 vs 企业 | 标准 ToS §4.4（2026-10-23）明确 Inputs / Outputs 可用于训练，无 ZDR；[Runway Enterprise](https://dev.runway.com/enterprise) 现明确支持 Enterprise 协议级 Zero Data Retention（可自定义删除窗口或配置），承诺不训练（含第三方模型）、SOC 2 Type II、ISO/IEC 27001 与 DPA；API 可编程删除 |
| **Adobe Firefly** | 🟡 | 标准 / 企业 | 据新版官方 [Firefly FAQ](https://helpx.adobe.com/firefly/web/get-started/learn-the-basics/adobe-firefly-faq.html)（2026-11-10）及 [AI Assistant FAQ](https://helpx.adobe.com/firefly/web/firefly-ai-assistant/ai-assistant-faq.html)（2026-12-02）：明确不用 Creative Cloud 订阅者个人内容训练（Adobe Stock 贡献者内容依协议用于训练），Firefly AI Assistant 内容亦不用于训练；生成内容同步至 Creative Cloud 账户留存；未使用 ZDR 术语、无内容留存天数；企业 ZDR 未见官方说明 |
| **Kling AI（可灵，快手 Kuaishou）** | 🟡 / ❓ | API vs 消费端 | API 隐私页称用户及最终用户个人信息不用于政策外目的（含模型训练），但正文 JS 渲染未直接取得、留存期未公开；消费端 ToS 口径需另行核查；无 ZDR |
| **Cuddler API** | ❌ | 托管媒体生成 | [数据处理说明 §3、§5](https://platform.cuddler.ai/legal/data-processing)：平台不使用输入输出训练，但任务结束后提示词与任务元数据留 **180 天**，含提示词的 Webhook 投递副本也留 **180 天**；成片及末帧留 **30 天**，图片、语音、音乐留 **7 天**，上传文件自完成上传起留 **30 天**。另有不含提示词或文件的请求日志，最长 **180 天**。Kling 4.0 路由的上游 Higgsfield 可使用输入输出训练；该条未单列 Kling 4.0 Flash，不据此判定 Flash 的训练用途 |
| **HappyHorse** | ❓ | — | 1.0 / 1.1 系列视频模型（i2v / r2v / t2v / video-edit）见聚合站转售；happyhorse.ai HTTPS 连接失败、http 仅空壳，未找到官方隐私 / ZDR 页；按未知处理 |
| **Magnific** | 🟡 | 全部 | 上传图像 / 音频生成后立即删除；Prompts / Outputs 存续至合同期并保留至诉讼时效；第三方模型子处理商最长 30 天；官方称不用用户图像 / 声音训练；无 ZDR 术语 |
| **Higgsfield** | ❌ / 🟡 | 标准 vs 企业 | 标准隐私政策 §2.3 可用 Inputs / Outputs 训练，删除内容在活跃服务器再留 30 天；企业版仅承诺不用企业数据训练、属保密信息，无 ZDR / 留存天数；人脸 / 声纹即时销毁 |
| **ImagineArt** | 🟡 | 全站 | 官方称不用 prompts / 上传文件 / 生成内容训练任何模型；留存仅按必要期限，账户 / 计费记录在账户存续期保留；删除请求及时处理；无 ZDR 术语与固定天数 |
| **InVideo AI** | 🟡 | 企业协商 | 官方保留表：账号 + 30 天、内容 / UGC 删除后 30 天、服务器日志 12 个月、分析 24 个月、支付 7 年、支持会话 36 个月、营销同意 3 年；非 EEA / UK 默认可训练（EEA / UK 需开启）；企业默认不训练；无 ZDR 条款 |
| **PixVerse** | 🟡 | 全部 | 官方隐私政策：个人数据仅在必要期间保留；用户上传 / 生成 / 发布内容可以聚合 / 去标识化形式授权用于「模型训练与优化」（有 opt-out 时适用）；人脸照片临时提取的人脸数据不存储、处理完永久删除；无通用 ZDR 承诺 |
| **Vidu / Shengshu AI** | 🟡 | 全部 | 官方隐私政策：会收集并保存提示词、上传内容、生成输出和账号数据；运营数据最大保留期不超过 **6 个月**（法律 / 诉讼需要除外）；账号删除后尽快匿名化；无 ZDR / zero retention 承诺 |
| **字节豆包 / 火山 Seedance** | 🟡 / ❓ | 企业 / API 视具体产品而定 | 豆包个人版 2026-11-26 生效：可在「设置 - 隐私与权限 - 帮助模型改进效果」关训练，特定生图 / 分身不留面部声音；Seedance 仅总隐私政策「必要期保留」，无专属 ZDR 页；不应把方舟推理口径套用到生成资产 |
| **Black Forest Labs** | 🟢 / 🟡 | 企业 | 官方企业页：Managed API 与 Co-development 专用实例标「Zero data retention」；未给生效日期；标准 API 留存 / 训练 opt-out 细节未披露，需单独确认 |
| **HeyGen** | 🟡 | Enterprise | ZDR 附加条款：约定保留期后定时删除，24 小时–100 天，自最后使用起算；仅覆盖激活后 API content；Avatar / 声音克隆 / 品牌包 / 模板不覆盖；API 日志另存 12 个月 |
| **Leonardo AI** | ❌ | 全部 | [帮助中心](https://intercom.help/leonardo-ai/en/articles/8044029-private-public-images)：Private Mode 任何用户（含 Free）均可使用，默认开启；关闭即公开到 public feed，公开内容可被其他会员使用并授权 Leonardo 使用 / 改编 / 分发。无 ZDR；隐私政策页 403，仅帮助中心可读 |
| **Stability AI** | ❌ | 全部 | 2026-09-30 政策：Inputs / Outputs 用于训练 / 微调 / 评估，可在 Account Settings 退出；按「合理必要」保留；无 ZDR 术语；Trust Center 未检出零留存文本 |

---

## 七、特别标注与采购核查清单

### 7.1 特别标注：收费可 ZDR / 免费走非 ZDR（双口径清单）

> [!WARNING]
> 以下厂商存在**同一品牌两套隐私口径**，切勿把企业 API 的 ZDR 承诺套用到个人 / 免费 / 国内版套餐上：

1. **OpenAI / Anthropic / Google / Azure / AWS / Mistral / Cohere / xAI / Perplexity**：ZDR 基本只给付费 / 企业 API；免费层、消费端 ChatGPT / Claude / Gemini、AI Studio 均非 ZDR。
2. **GitHub Copilot**：付费企业 / 团队的供应商 ZDR 与 GitHub 托管会话留存是两层；个人计划可能用数据训练，可 opt-out。
3. **Windsurf**：付费档关闭训练才启用 ZDR；免费档默认非 ZDR。
4. **Charm Hyper**：Team / PAYG / 预付 Hypercredits = ZDR；**Personal 明确非 ZDR**；Enterprise 另议数据驻留 / 专属实例。
5. **智谱**：`api.z.ai` 企业 API 的 DPA 称输入 / 生成内容不存储；`bigmodel.cn` 仅承诺未经单独同意原则上不训练，无 ZDR；未找到官方「数据内容不留存申请」页，勿把 Z.ai 口径套用到国内站。
6. **Kimi**：企业可申请 ZDR；Kimi Code 消费端无。
7. **阿里百炼**：国际站企业 ZDR 按模型 / 功能；国内 Token Plan 个人版及 Coding Plan 授权存储和优化，团队版不训练不等于 ZDR。
8. **OpenCode**：多数模型 0 天；Grok 4.7 / Claude Haiku 5.5 为 30 天，GPT 6 Luna / GPT 5.6 Luna 的滥用监控日志最多留 30 天；Gemini 4 Argon 55 天；Muse / Iceman Contributor 非 ZDR、涉及训练许可；Beam Contributor 留 30 天，免费以允许训练为条件。另见 [Console 免费模型](https://opencode.ai/docs/console/models/#privacy)中 Muse Ember 1.1 Free 不用于训练、留存 30 天；SubQ Savant 1.4 Free 不用于训练，但上游可留存并审查滥用，未载固定期限；均非 ZDR。[Go 逐模型留存表](https://opencode.ai/docs/console/go/#privacy)曾将 DeepSeek V4.1 Flash Fast 列为 0 天（12-12 快照），12-13 复核时未再单列，不代表 Console Ultra Fast 同样适用；Console 的 OpenAI API 请求另有 30 天留存。 12-09 补充：Go 逐模型留存表与 Console 免费模型页面核对一致；Batch 请求即使在常规请求为零留存的模型上也约保留 30 天；部分免费模型（如 Big Pickle、Tidepool、Seaglass、Iceman Free、Flint 40B Free）免费期内数据可用于改进模型，使用前需逐模型核对 Privacy 页。12-11 复核：当前 Flint 免费端点为 Flint 1.1 Free（`flint-v1.1-free`），留存 30 天，免费期收集的数据可能用于改进模型；此结论仅适用于该托管路由。
9. **Higgsfield / InVideo / Poe / ElevenLabs / Runway**：企业版通常仅承诺不训练、无 ZDR 术语；标准 / 消费套餐按 7 天、30 天、12 个月等留存。已核实：Runway 服务条款（2026-10-23 更新）第 4.4 条与 Higgsfield 隐私政策（2026-10-31 更新）第 2.3 条均允许将输入 / 输出用于训练和改进模型。
10. **Grok Build（原 Cursor，例外）**：可开启 Privacy Mode；模型供应商 ZDR 与云端会话留存是两层。Cloud Agent 会话默认无限期保留，Enterprise 可设 90 天；模型及 BYOK 例外见上表。
11. **Atlas Cloud**：企业审批后才 ZDR；标准服务仅短暂留存，非全服务默认。
12. **JetBrains AI**：官方服务商页列 OpenAI、Google、AWS、Anthropic、SpaceXAI，AI Enterprise 由单一供应商供电；条款仅承诺不训练，未使用 ZDR 术语。
13. **Zro（MoonMath）**：同一 Free 账号也要区分[每日赠额与用量包](https://zro.moonmath.ai/privacy)；前者可留正文，后者适用零请求留存承诺，但仍有短期提示词缓存。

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
- **第三方聚合平台仍须核上游**：本名单中的聚合器只判平台自身承诺，不替上游厂商背书；OpenRouter 2026-11-22 事件即因上游推理商数据政策未落实，取消 125 个端点 ZDR 资格并下架 3 家 provider，采购前须核验当前端点清单（`https://openrouter.ai/api/v1/endpoints/zdr`），不能只看历史结论。
- **SaaS 市场不作统一判定**：AppSumo 是工具市场，不是模型推理商；单个卖家是否 ZDR 需按其自身官方页逐项确认。

> 价格、免费额度、预算与用途选型已拆分至主文档 `AI_SERVICES_PRICING_AND_SELECTION.md`，本文件只保留 ZDR 合规结论、风险与采购核查。

---

## 八、未知（❓）及不适用 ZDR 判定的平台

<details>
<summary><b>❓ 展开查看：未找到官方 ZDR 页的厂商，以及不适用 ZDR 判定的比价站 / 市场清单</b></summary>

### 未找到官方 ZDR 页（2026-11-30 复查）

| 服务商 | 标注 | 最近检索情况 |
| :--- | :---: | :--- |
| **AtomCode** | ❓ 未知 | 未检索到官方产品站或隐私政策（atomcode.com 403、atomcode.io Coming Soon） |

> - **已升级并移入正文（2026-11-30）**：美团 **CatPaw**（🟡，§二）、**LongCat**（❌，§二）、**xKiro**（🟡，§四）、**OpenStarry**（🟡，§四）。
> - **OpenClaw 已升级判定**：官方隐私政策确认开源自托管（MIT）、无中间托管服务，已移至 §五（🟡）。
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

- **基础模型与官方云**：[OpenAI Data controls（当前文档）](https://developers.openai.com/api/docs/guides/your-data) · [OpenAI Data controls（旧路径）](https://platform.openai.com/docs/guides/your-data) · [OpenAI 前沿模型 ZDR](https://openai.com/index/offering-zero-data-retention-for-frontier-models) · [Anthropic API 与数据留存](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) · [Anthropic Privacy Center](https://privacy.anthropic.com) · [Anthropic EFS](https://www.anthropic.com/news/enterprise-frontier-safeguards) · [Anthropic Fable / Mythos 5.2 与 EFS](https://www.anthropic.com/claude-fable-and-mythos-5-2) · [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) · [Google Gemini Platform ZDR](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention) · [Google Gemini Enterprise Agent Platform ZDR](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention) · [Google Vertex ZDR](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention) · [Google Cloud 项目级 ZDR](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention#openai-flagship-models) · [AWS Bedrock data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) · [Claude Managed Agents 留存](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-security.html) · [Ergo 官方模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) · [Azure OpenAI 滥用监控](https://learn.microsoft.com/zh-cn/azure/ai-foundry/openai/concepts/abuse-monitoring) · [Azure Limited Access](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/limited-access) · [Mistral ZDR](https://docs.mistral.ai/admin/monitor-comply/zero-data-retention) · [Cohere Model Vault](https://docs.cohere.com/changelog/model-vault-open-models) · [xAI API Security FAQ](https://docs.x.ai/developers/faq/security) · [xAI docs](https://docs.x.ai/docs/models) · [AI21 Labs](https://www.ai21.com) · [Google Cloud Interactions](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions) · [Gemini Developer API ZDR](https://aistudio.google.com/docs/zdr) · [Developer API 交互留存](https://aistudio.google.com/docs/interactions-overview#data-storage-retention) · [Google Cloud 滥用监控](https://docs.cloud.google.com/gemini/platform/models/safety/abuse-monitoring) · [Cloud 模型生命周期](https://docs.cloud.google.com/gemini/platform/models/model-versions) · [Developer API 滥用监控](https://aistudio.google.com/docs/usage-policies#how-we-handle-data) · [Argon 迁移](https://aistudio.google.com/docs/whats-new-gemini-4-carbon#migrate-from-gemini-4-argon)
- **国产模型与云平台**：[DeepSeek privacy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) · [智谱隐私政策](https://docs.bigmodel.cn/cn/terms/privacy-policy) · [Z.ai 隐私 / DPA](https://docs.z.ai/legal-agreement/privacy-policy) · [Z.ai docs](https://docs.z.ai) · [Moonshot ZDR](https://platform.kimi.com/docs/guide/zero-data-retention) · [MiniMax privacy](https://www.minimax.io/privacy-policy) · [MiniMax URL 事件说明](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124) · [Alibaba Model Studio data retention（当前英文政策）](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy.md) · [Alibaba Model Studio（中文页）](https://www.alibabacloud.com/help/zh/model-studio/data-retention-policy) · [Volcengine Ark / 火山方舟](https://www.volcengine.com/docs/82379) · [百度千帆用户协议](https://aca.bce.baidu.com/doc/qianfan/s/Cmh4stmpy) · [Tencent 国际站 DPA](https://intl.cloud.tencent.com/zh/document/product/1300/78953) · [SenseTime 隐私条款](https://www.sensetime.com/cn/personal_clause) · [StepFun 隐私政策](https://platform.stepfun.com/legal/privacy-policy.html) · [SiliconFlow](https://docs.siliconflow.cn/cn/legals/privacy-policy) · [Qiniu 用户协议](https://www.qiniu.com/agreements/user-agreement) · [Xiaomi MiMo 隐私政策](https://privacy.mi.com/XiaomiMiMoPlatform/zh_CN) · [美团 CatPaw 隐私政策](https://catpaw-agreement.nocode.meituan.com/#/web/privacy-policy) · [LongCat 隐私政策](https://longcat.ai/privacy/zh/privacy-policy/)
- **推理云、GPU 云与网关**：[Together ZDR](https://docs.together.ai/docs/zero-data-retention) · [Together 泄露事件](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026) · [Fireworks data retention](https://docs.fireworks.ai/guides/security_compliance/data_handling) · [Fireworks ZDR](https://docs.fireworks.ai/accounts/zero-data-retention) · [Groq privacy](https://groq.com/privacy-policy/) · [Hugging Face privacy](https://huggingface.co/privacy) · [Ollama Cloud](https://ollama.com/blog/transparent-pricing) · [Cerebras Data Retention FAQ](https://inference-faq.cerebras.ai/en/articles/11267868-does-cerebras-retain-my-data) · [Cerebras Privacy](https://cerebras.ai/privacy-policy) · [SambaNova Trust Center](https://trust.sambanova.ai/controls) · [Baseten Security Practices](https://www.baseten.co/security-practices) · [Baseten DPA](https://www.baseten.co/dpa) · [Modal Audited ZDR（审计范围为 Model APIs）](https://modal.com/zdr) · [Modal Security & Privacy](https://modal.com/docs) · [Wafer](https://wafer.ai) · [Wafer ZDR](https://docs.wafer.ai/serverless/zero-data-retention) · [Vercel AI Gateway ZDR](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr) · [Vercel Audited ZDR](https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway) · [Vercel canary ZDR 审计](https://vercel.com/changelog/ai-gateway-now-runs-canary-zdr-audits) · [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) · [Cloudflare Workers AI Data Usage](https://developers.cloudflare.com/workers-ai/platform/data-usage/) · [Portkey Security](https://docs.portkey.ai/docs/product/enterprise-offering/security-portkey) · [DeepInfra Data Privacy](https://deepinfra.com/docs/data-privacy) · [Novita Trust Center](https://trust.novita.ai/) · [Nebius DPA](https://docs.nebius.com/legal/dpa) · [Hyperbolic Privacy FAQ](https://www.hyperbolic.ai/privacy/faq) · [Parasail Privacy](https://parasail.io/legal/privacy-policy) · [fal.ai Model APIs 留存](https://fal.ai/docs/documentation/model-apis/media-expiration) · [fal.ai Serverless 留存](https://fal.ai/docs/documentation/serverless/data-retention) · [RunPod Security & Compliance](https://docs.runpod.io/references/security-and-compliance) · [RunPod Privacy](https://www.runpod.io/privacy) · [Replicate Data Retention](https://replicate.com/docs/topics/predictions/data-retention) · [DigitalOcean AI Data Privacy](https://docs.digitalocean.com/products/inference/details/data-privacy/) · [OVHcloud AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) · [Scaleway Generative APIs Privacy](https://www.scaleway.com/en/docs/generative-apis/security/data-privacy/) · [STACKIT AI Model Serving FAQ](https://docs.stackit.cloud/products/data-ai/ai-model-serving/faq/) · [GreenPT](https://greenpt.com) · [GreenPT Privacy](https://greenpt.com/us/privacy) · [Fortytwo 数据处理](https://docs.fortytwo.network/docs/data-handling) · [Relace ZDR](https://relace.ai/legal/zero-data-retention-policy) · [Morph 隐私政策](https://www.morphllm.com/privacy) · [Morph ZDR](https://www.morphllm.com/zdr) · [ResetData 数据处理](https://docs.resetdata.ai/security/data-handling/) · [Inworld 文本推理](https://docs.inworld.ai/portal/zero-data-retention#text-inference) · [Inworld Flash 1017](https://inworld.ai/models/inworld-models-deepseek-v4-1-flash-1017) · [Inworld Responses](https://docs.inworld.ai/router/responses#zero-data-retention) · [Sail Research 数据处理](https://docs.sailresearch.com/security#data-processing) · [Sail 缓存](https://docs.sailresearch.com/pricing) · [Sail 异步请求](https://docs.sailresearch.com/requests_at_scale) · [Crusoe Fast Mode](https://docs.crusoe.ai/serverless-inference/fast-mode-inference/) · [FriendliAI ZDR](https://learn.friendli.ai/articles/7463982206-zero-data-retention) · [CoreWeave Serverless Privacy](https://docs.coreweave.com/products/inference/serverless/privacy-and-security) · [Featherless Private LLM](https://featherless.ai/platform/private-llm) · [Chutes Privacy](https://chutes.ai/privacy/) · [Requesty Data Privacy](https://docs.requesty.ai/features/data-privacy) · [Braintrust Security](https://docs.braintrust.dev/security) · [Helicone Omit Logs](https://docs.helicone.ai/features/advanced-usage/omit-logs) · [Langfuse Privacy FAQ](https://langfuse.com/security/privacy-faq) · [LiteLLM Proxy Logging](https://docs.litellm.ai/docs/proxy/logging) · [Lambda 论坛隐私说明](https://deeptalk.lambda.ai/t/inference-api-privacy/4553) · [Cerebras Privacy Policy](https://www.cerebras.ai/privacy-policy) · [Novita Privacy Policy](https://novita.ai/legal/privacy-policy)
- **聚合器与中转**：[OpenRouter ZDR](https://openrouter.ai/docs/guides/features/zdr) · [OpenRouter 推理商数据处理事件](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) · [OpenRouter Safety Retention](https://www.openrouter.ai/blog/announcements/introducing-safety-retention) · [Perplexity privacy](https://docs.perplexity.ai/docs/resources/privacy-security) · [Straitly ZDR 文档](https://straitly.ai/docs/data-retention) · [Straitly 隐私政策](https://straitly.ai/privacy) · [OpenScale 数据留存](https://openscale.so/docs/data-retention) · [Poe privacy](https://poe.com/privacy) · [lmuai privacy](https://docs.lmuai.com/docs/guide/privacy) · [PrimeRouter privacy](https://primerouter.ai/privacy-policy) · [SCNet 用户协议](https://www.scnet.cn/sso/registeragreement) · [PoYo](https://poyo.ai) · [Charm Hyper 套餐](https://hyper.charm.land/docs/plans-billing) · [LinkModel llms.txt](https://www.linkmodel.ai/llms.txt) · [xKiro privacy](https://xkiro.com/privacy) · [OpenStarry 协议](https://openstarry.com/openstarry-legal.html) · [CometAPI](https://www.cometapi.com) · [CommandCode](https://commandcode.ai/docs/resources/zdr) · [Atlas Cloud ZDR](https://www.atlascloud.ai/zh/zero-data-retention) · [302.AI](https://302.ai) · [OpenDesign Cloud 隐私政策](https://open-design.ai/privacy/) · [OpenDesign 帮助隐私](https://open-design.ai/help/privacy/) · [OpenDesign Go 目录 FAQ](https://go.open-design.ai/models/) · [FreeBuff privacy](https://freebuff.com/privacy-policy) · [AppSumo](https://appsumo.com/) · [CommandCode 隐私政策](https://commandcode.ai/privacy) · [CommandCode Provider API](https://commandcode.ai/docs/provider) · [CommandCode 免费模型](https://commandcode.ai/docs/resources/pricing-limits) · [dl.new 隐私政策](https://dl.new/privacy) · [RouterPlus 数据政策](https://app.routerplus.com/docs/data-policy) · [Zro 隐私政策](https://zro.moonmath.ai/privacy) · [Zro 服务条款](https://zro.moonmath.ai/terms) · [Zro 提示词缓存](https://zro.moonmath.ai/docs/prompt-caching) · [LLM Gateway 合规策略](https://docs.llmgateway.io/features/compliance) · [留存](https://docs.llmgateway.io/features/data-retention) · [共享会话](https://docs.llmgateway.io/features/shared-sessions) · [EU 端点](https://docs.llmgateway.io/features/eu-endpoint) · [AiHubMix Data-Pravicy](https://docs.aihubmix.com/cn/api/Data-Pravicy) · [PrimeRouter User Agreement](https://primerouter.ai/docs/en/about/user-agreement)
- **编程工具与订阅**：[GitHub Copilot docs](https://docs.github.com/en/copilot) · [Cursor data use](https://cursor.com/data-use) · [Grok Build 隐私与数据治理](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance) · [Windsurf / Devin security](https://docs.devin.ai/admin/security) · [JetBrains AI Enterprise](https://jetbrains.com/zh-cn/ide-services/ai-enterprise/) · [JetBrains AI 服务商](https://www.jetbrains.com/legal/docs/terms/jetbrains-ai/service-providers/) · [Continue privacy](https://www.continue.dev/privacy) · [OpenCode docs](https://opencode.ai/docs) · [OpenClaw privacy](https://openclaw.ai/privacy) · [Tabnine Code Privacy](https://docs.tabnine.com/main/welcome/readme/privacy) · [Amazon Q Developer Data Protection](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/data-protection.html) · [Sourcegraph model provider](https://sourcegraph.com/docs/model-provider) · [Amp security](https://ampcode.com/security) · [Cline Privacy](https://cline.bot/privacy) · [Qoder CN privacy](https://qoder.cn/privacy-policy) · [通义灵码](https://lingma.aliyun.com/) · [文心快码 / Comate 隐私协议](https://comate.baidu.com/docs/%E9%9A%90%E7%A7%81%E5%8D%8F%E8%AE%AE/%E9%9A%90%E7%A7%81%E5%8D%8F%E8%AE%AE.html) · [腾讯 CodeBuddy DPSA](https://www.codebuddy.cn/document/dpsa) · [字节 Trae](https://www.trae.ai/) · [Trae 企业版隐私政策](https://docs.trae.cn/trae-enterprise_privacy-policy-for-trae-enterprise) · [MarsCode](https://marscode.com/) · [Gemini Workspace 版本与历史](https://support.google.com/gemini/answer/14620100?hl=en) · [Workspace 侧栏历史](https://support.google.com/a/users/answer/16880047?hl=en) · [Zed 托管模型](https://zed.dev/docs/ai/privacy-and-security) · [Zed 反馈与训练](https://zed.dev/docs/ai/ai-improvement) · [Windsurf / Devin security](https://devin.ai/security) · [Windsurf 个人条款](https://devin.ai/windsurf/terms-of-service-individual) · [Continue 离线指南](https://docs.continue.dev/guides/running-continue-without-internet) · [Continue 开发数据](https://docs.continue.dev/customize/deep-dives/development-data) · [Claude Code ZDR](https://code.claude.com/docs/en/zero-data-retention) · [AWS Kiro Data Protection](https://kiro.dev/docs/privacy-and-security/data-protection/) · [Augment Code Security](https://www.augmentcode.com/security)
- **语音 / 音视频 / 图像**：[Deepgram Your Data](https://developers.deepgram.com/trust-security/your-data) · [AssemblyAI Security](https://www.assemblyai.com/security) · [Speechmatics Realtime Limits](https://docs.speechmatics.com/limits-realtime) · [Speechmatics Batch Limits](https://docs.speechmatics.com/speech-to-text/batch/limits) · [Gladia 留存文档](https://docs.gladia.io/chapters/limits-and-specifications/data-retention) · [Gladia EU 留存文档](https://eu.docs.gladia.io/data/retention/) · [Soniox 隐私政策](https://soniox.com/policies/privacy-policy) · [Cartesia ZDR](https://docs.cartesia.ai/enterprise/zero-data-retention) · [Rev AI Security & Privacy（现行页）](https://docs.rev.ai/api/security) · [ElevenLabs ZRM](https://elevenlabs.io/docs/eleven-api/resources/zero-retention-mode) · [Runway Trust Center](https://trust.runwayml.com) · [Runway Enterprise](https://dev.runway.com/enterprise) · [Adobe Firefly FAQ](https://helpx.adobe.com/firefly/web/get-started/learn-the-basics/adobe-firefly-faq.html) · [Kling API privacy](https://klingai.com/document-api/protocols/privacyPolicy) · [Magnific privacy](https://www.magnific.com/legal/privacy) · [Higgsfield privacy](https://higgsfield.ai/privacy-policy) · [ImagineArt privacy](https://www.imagine.art/privacy-policy) · [InVideo privacy](https://invideo.io/privacy-policy/) · [PixVerse Privacy Policy](https://pixverse.ai/en/privacy-policy) · [Vidu Privacy Policy](https://www.vidu.com/privacy) · [Black Forest Labs Enterprise](https://blackforestlabs.ai/enterprise) · [HeyGen Compliance](https://developers.heygen.com/docs/compliance) · [Leonardo Private / Public](https://intercom.help/leonardo-ai/en/articles/8044029-private-public-images) · [Stability Privacy](https://stability.ai/privacy-policy) · [Inworld ZDR](https://docs.inworld.ai/portal/zero-data-retention) · [Inworld 异步 STT](https://docs.inworld.ai/stt/async-transcription) · [Vercel Inworld 模型目录](https://vercel.com/ai-gateway/models/inworld/inworld-stt-1) · [Cuddler 数据处理说明](https://platform.cuddler.ai/legal/data-processing) · [LiveKit ZDR](https://livekit.io/blog/how-we-handle-zero-data-retention-in-livekit) · [Vapi ZDR](https://docs.vapi.ai/security-and-privacy/zero-data-retention) · [Retell ZDR](https://www.retellai.com/glossary/zero-data-retention)

> 搜索结果中不少是 `vertexaisearch.cloud.google.com` 重定向或第三方政策追踪站（AITermsTracker、TrustedRouter、VerifyWise 等）。上表已尽量只采用能追溯到官方域名的结论；标「据报 / 事件」的条目不是厂商当前成文政策。未检索到官方页面的服务商一律标 `❓`，不编造。

</details>
