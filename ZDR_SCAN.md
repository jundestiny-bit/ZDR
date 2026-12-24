<div align="center">

# 🛡️ ZDR（Zero Data Retention）服务商合规扫描

**按产品、套餐和端点核对留存范围。** 先看 [🏠 首页高风险速查](./README.md#non-zdr)，或直接查 [🚨 风险与留存提示](#一风险与留存提示)。

![Version](https://img.shields.io/badge/版本-v1.17%20定向复核与一致性校验-0ea5e9?style=flat-square)
![Scan Date](https://img.shields.io/badge/定向复核-2026--12--24-blue?style=flat-square)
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
  <a href="#九主要官方来源">九、官方来源</a> ·
  <a href="./CHANGELOG.md">📜 变更日志</a>
</p>

</div>

> [!IMPORTANT]
> **阅读前必读（口径与覆盖原则）**
> 1. **「不训练」≠「零留存（ZDR）」**：绝大多数厂商仍会保留 30–90 天请求元数据或滥用日志。
> 2. **常见排除项**：Batch、Files、Agents、RAG、Stateful 有状态接口，以及**免费 / 消费级套餐**通常不在 ZDR 范围内。
> 3. **覆盖原则与复核范围**：全量扫描表汇总三份来源文档中出现的厂商；两个日期不同的 `v1.5` 并行记录及 `v1.6` 均为定向 / 增量复核，不代表全表逐项复核。未复核条目保留既有快照；找不到或无法读取当前官方证据时标为待复核，不推测、不采信第三方导航站。
> 4. **免责提示**：本文为公开资料快照，合规采购前请务必以官方页面原文、DPA 和业务条款为准。

> [!NOTE]
> **最新定向复核（2026-12-24 · `v1.17`）**：[§7.14](#route-retention-dec24) 对照 OpenRouter 供应商分层、OpenCode Go 模型留存、OpenKodo 上游变更及 Vercel Ultrafast。只核公开政策和端点目录，不更新全量复核日期。
>
> **定向复核（2026-12-23 · `v1.16`）**：区分 OpenRouter INTELLECT-4 的付费 ZDR 选项与免费数据贡献路线，补充 Tinfoil 直连和 OpenRouter `:tee` 的验证与留存边界（[§7.13](#tinfoil-tee-boundary)）；保持风险计数及全量复核日期。
>
> **定向复核（2026-12-22 · `v1.15`）**：更正 SubQ 内联文档留存期限；分别核实 OpenCode Console 的 Claude 5.6 路由和 Anthropic 直连 Opus 5.6 的模型资格，不改变风险计数或全量复核日期。
>
> **定向复核（2026-12-21 · `v1.14`）**：单列 OpenKodo Beam Contributor 的上游训练例外，并更新 CodingPass 隐私政策引用；不改变风险计数或全量复核日期。
>
> **定向复核与一致性校验（2026-12-21 · `v1.13`）**：补充 **TypeSafe AI** 官方 [ZDR Policy](https://typesafe.ai/legal/zdr)（`2026-12-17`）：启用 ZDR 后请求 / 响应正文在返回后不存储，但请求元数据、安全信号、账户及计费信息仍可保留；滥用调查与法律义务允许对特定内容作限定性保存。Files、Batch、Agents、有状态会话、缓存及第三方平台不在默认范围。将其与 Vercel / OpenRouter 的 Jev 模型或网关声明分开记录，不能互推端到端 ZDR。保留 `v1.12` 的 Inference.net、SCNet 与 Stability AI 一致性修复。
>
> **最近一次全量更新（2026-12-20 · `v1.11` 全渠道核实）**：对照官方最新原文核实 §二–§八 全量条目与 §九 官方来源：Azure OpenAI 明确 `2027-01-15` 为 MAM 固定截止日；AWS Bedrock 新增 `openai-zdr`（Preview，覆盖 17 款 OpenAI 模型，排除 `GPT-6 Cyber`）；Anthropic EFS ZDR 新增 `For your customers (beta)`；xAI 新增美国专属端点 `us.api.grok.com/v1` 及图像/视频 ZDR 边界；Together AI 迁移 ZDR 文档至 `/administration/` 并明确 Batch 保留 7 天；Fireworks AI 拆分治理文档（Nexus 安全数据留存 13 个月）；Morph V4.2 新增 §2.3.5 特权模型审查日志；Inference.net 新增含广告模型绕过 ZDR 与 OTel 30 天留存；Retell AI 新增跨通话 Memory 盲区；Kling AI 取得可读英文 API 隐私页（新加坡存储、无固定留存期、无 ZDR）；并修正 STACKIT 链接及补充多项最新官方来源。完整版本记录已独立归档至 **[📜 CHANGELOG.md](./CHANGELOG.md)**。
>
> **定向复核（2026-12-19 · `v1.10.1`）**：[Token Pass 实际路由与回退](#token-pass-boundary)；[Helium 端点与影子路由接口](#openrouter-helium-shadow)。本次仅核对这两项。
>
> **定向复核（2026-12-18 · `v1.9.4`）**：[§7.9 核对 Vercel Strict 与 Flash 1214 的公开路由](#vercel-strict-1214)，[§7.10 区分 Exa 免密钥与团队 ZDR](#exa-tool-boundary)。本次未重评其余服务。
>
> **定向复核（2026-12-17 · `v1.9.3`）**：[§7.7 核对 OpenScale 的两项存储开关](#openscale-state)，[§7.8 比较 Jev 1.16 的两条网关路由](#jev-routes)。
>
> **定向复核（2026-12-17 · `v1.9.2`）**：§四补录 TokenRouter.com 的附条件 ZDR，[§7.5 核对 Raven 1 与 Juice 1 的输入留存](#openrouter-inputs)，[§7.6 区分 Cline 托管服务过渡与历史数据删除](#cline-transition)。

> **定向复核（2026-12-16 · `v1.9.1`）**：[§7.4 对照 OpenKodo 和 OpenCode Go 的 Flash 1214 留存说明](#flash-1214)，附 Go 模型标记复查命令。
>
> **上一次全量更新（2026-12-16 · `v1.9` 全渠道核实）**：全量核对 §二–§八 全部厂商与官方来源链接。确认 Gemini `gemini-4-argon` 已于 12-15 自动迁至 Carbon；Vercel 发布 `audited-zdr` 独立文档并将 Baseten 标为 `Last audited Dec 9, 2026`；Novita ToS §10.2 确立托管模型默认 ZDR；Portkey 更名 PRISMA AIRS AI Gateway；Lambda Inference API 确认已于 2025-09-25 下线；HappyHorse 由 `❓` 升级为 `❌`（`happyhorse.mov` 留存视频至删除且训练安全分类器）；同步更新 Deepgram 2027-01-31 迁移截止日、AssemblyAI LLM Gateway、CommandCode 免费清单与 SCNet 官方 CDN PDF。完整版本记录已独立归档至 **[📜 CHANGELOG.md](./CHANGELOG.md)**。

---

<a id="非-zdr-红黑榜速查"></a>

## 🚨 非 ZDR / 明确留存厂商速查汇总

> 本节前置汇总全表所有**明确无 ZDR（`❌`）、默认用于训练或存在免费档/标准版留存陷阱**的服务商（详细条款见正文对应章节及 [首页分层预警](./README.md#non-zdr)）：
> - **🔴 默认可训练 / 转售（高风险）**：`FreeBuff`（2026-12-26 起部分模型/功能可训练并转授/出售）· `DeepSeek 开放平台 API`（境内加密去标识化输入/输出可能用于训练）· `DeepSeek Harness`（调用官方模型时可使用输入输出训练）· `Swarms Cloud`（全档默认训练并可能转授）· `DeepAI`（训练并可出售）· `Stability AI`（默认训练，需设置退出）· `美团 LongCat`（去标识化可训练，拒绝需联系客服）· `商汤 SenseNova`（托管服务去标识化可改进模型）
> - **❌ 明确无 ZDR / 长期内容留存**：`Gemini Workspace`（18 个月 / 侧栏无限期）· `Cuddler API`（提示词 180 天 / 成片 30 天）· `HappyHorse`（`happyhorse.mov` 视频留存至删除，训练安全分类器）· `HiAPI`（持久/静态留存 + 日志 90 天）· `Autom`（完整请求日志 90 天）· `dl.new`（免费层 90 天 / 抽样 7 天）· `七牛云`（无 AI 政策，监控日志 30 天）· `百度千帆`（可为排障/风控存储，无期限）· `Langfuse 托管版`（3–30 天）· `RunPod`（无全平台 ZDR，队列结果 30 分钟）· `PoYo` / `APIXO` / `Muapi` / `GlobalGPT` / `SCNet`（官方 CDN 检出《隐私政策声明》PDF，待人工直读）· `Leonardo AI`（无 ZDR）· `Lambda Inference API`（2025-09-25 已下线）
> - **⚠️ 免费档 / 标准版 / 消费端陷阱**：`Morph`（普通档 ≤ 30 天）· `Fortytwo :free`（收集并训练）· `Zro Free`（可留并训练）· `RouterPlus`（普通端点加密留存）· `CommandCode`（默认 30 天，须传 `CMD_ZDR=1`）· `OpenCode Console`（多款免费模型留 30 天）· `Cline / ClinePass`（托管请求的默认遥测可含提示词与回复）· `Muse Code`（订阅版首次交互默认允许训练）· `Claude Code`（Pro/Max 消费端）· `AWS Kiro`（Free/个人付费可改进）· `GitHub Copilot`（个人版可训练）· `Windsurf Free`（无退出通道）· `阿里百炼国内订阅`（Token/Coding Plan 授权优化）· `Runway / Higgsfield / InVideo`（标准条款可训练）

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
| 2 | **DeepSeek 开放平台 API** | 🔴 极高 | [境内开放平台隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html)（2026-11-11 生效）：无其他书面约定时，加密与去标识化后的输入 / 输出可能用于训练。§九的「不少于 6 个月」是相关网络日志的法定留存示例，并非提示词期限。[Files](https://api-docs.deepseek.com/zh-cn/guides/files_api/) 默认不过期。Chat / Harness 另按各自政策 | 敏感场景勿用；上传前设置有效期 |
| 3 | **MiniMax** | 🟡 中高 | 2026-12-17 起美国专属端点 `api-us.minimax.io`（仅 pay-as-you-go，支持合作伙伴托管的 MiniMax-M4 / MiniMax-M4-Highspeed）默认开启 ZDR，请求在美国解密并仅路由至美国境内推理设施。常规国际站仍需 B2B 客户申请账户 / 组织级 ZDR：`2026-11-24` [官方公告](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124)称日志管道写入前剔除请求 / 响应体及内容类调试字段，但用量、计费与运营记录仍保留；此前 URL 安全抓取事件已确认并整改。不能据局部端点推断所有产品链路均已审计 | 常规国际站需合同申请并逐链路核查；美国专属端点按对应条款核对 |
| 4 | **Swarms Cloud** | 🟠 高 | 官方隐私政策（2026-11-30 版）与 Data Policy：Free / Pro / Premium / 按量全档默认将 Agent 交互与 Completions 用于训练 / 微调 / 评测，可能转授；「No Data Tracking」或邮件退出仅影响新数据；无固定留存 / ZDR | 默认按非 ZDR 处理 |
| 5 | **Kling AI（可灵）** | 🟡 中高 | [英文 API 隐私政策](https://kling.ai/document-api/protocols/privacyPolicy)（`2026-04-21` 更新，Kling AI Pte. Ltd）称不将个人信息用于政策外目的（含模型训练），但**数据存储于新加坡**，且保留上传与生成的图片/音频/视频素材，**未公开固定留存天数、无 ZDR**；消费端 ToS 口径需另行核查 | API 与消费端分开核查，勿假设零留存 |
| 6 | **百度千帆** | 🟡 中高 | 用户协议（2026-11-07）：输入 / 输出 / 知识文档不用于训练、不共享；但可为服务目的存储并用于性能优化、排障、风控；无 ZDR、无固定期限、无自助开关 | 敏感内容避免 |
| 7 | **智谱 Z.ai / bigmodel.cn** | 🟡 中高 | Z.ai API DPA：客户及最终用户输入 / 生成内容实时处理、不存储于服务器；bigmodel.cn 隐私政策：未经单独同意原则上不将数据用于训练 / 优化，按最短必要期限留存，但无 ZDR；v1.2 所述「数据内容不留存申请机制」未在官方域名找到（原依据为非官方来源），已删除 | 区分国际 Z.ai 与国内 bigmodel，以合同为准 |
| 8 | **腾讯混元** | 🟡 中 | 仅国际站支持 ZDR：TokenHub / Token Plan 在新加坡、法兰克福、硅谷均可启用，启用后不存客户内容与生成内容；未启用默认 ≤ 30 天；国内站无；混元生 3D / 生文走另一 DPSA，无 ZDR、生成内容 ≤ 7 天 | 跨境 / 产品线差异需确认 |
| 9 | **OpenDesign** | 🟡 中 | Go 目录 FAQ 声称网关不留提示词、输出或媒体内容，仍记录账户、模型、用量与账单元数据；Cloud 请求内容交由上游按适用条款处理，端到端 ZDR 未核实；Cloud 分析事件通常保留 90 天；本地 BYOK 推理直连所选模型商，但桌面可选遥测与推理分开 | 敏感场景关闭桌面内容共享，并核对直连供应商条款 |
| 10 | **硅基流动 / 七牛云 / SCNet / 商汤** | 🟡 中 | 硅基流动：输入输出仅推理期处理、结束即销毁、不训练，但保留 IP / token / 状态码日志与安全审查例外，无 ZDR；七牛云：无 AI 数据政策（用户协议 §4.8 仅指向「届时公布」），无 ZDR；SCNet：已在官方 CDN 检出《隐私政策声明》PDF（抓取工具无法直读正文，待人工复核），暂按无 ZDR 处理；商汤：服务期 + 缓冲期留存，去标识化数据用于改进，无 ZDR | 逐条确认例外条款 |
| 11 | **HiAPI / Autom / InVideo** | 🟡 中 | HiAPI：生成结果存其存储（temp ≈ 7 天 / persistent 至删除 / static 永久），API 日志默认 90 天；Autom：完整请求日志 90 天，之后仅留 method / URL / 响应时间至合同结束；InVideo：服务器日志 12 个月、支付 7 年，非 EEA / UK 默认可用于训练 | 与 ZDR 相反，勿当 ZDR 用 |
| 12 | **Fireworks（2026-11 事件）** | ℹ️ 提示 | 开源模型默认不存 prompt / 生成；Enterprise [账户级 ZDR 策略](https://docs.fireworks.ai/accounts/zero-data-retention#what-it-controls)默认关闭，强制推理 ZDR 后拒绝 Responses `store: true`（默认）、`background: true` 和 Batch；普通 `store: false` 可用；2026-11 Notion AI 聊天事件在 ZDR 范围外 | 开启策略不清理既有存储；需分别核对训练、元数据与适用例外 |

---

## 二、基础模型厂商 / 官方云 API

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **OpenAI** | ✅ 需审批 | API 已批准的组织 / 项目与受支持端点 | [官方数据控制文档](https://developers.openai.com/api/docs/guides/your-data)：API 默认不用于训练；默认滥用监控日志最多 30 天，ZDR / MAM 均需事先批准并遵守端点 / 功能限制；获批项目须启用相应 Data controls，Responses / Chat 的存储参数与其他端点覆盖范围需逐项确认（`/v1/decisions` 支持 ZDR / PSP / Safety Retention 与 HIPAA BAA；`/v1/images/generations` 与 `/v1/images/edits` 中 `gpt-image-2.6-sunburst` / `gpt-image-2.6-flare` 支持 ZDR；`/v1/live/sessions` 在限制条件下支持 ZDR）；Files、Batches、Assistants / Vector Stores、fine-tuning、evals 与 application state 不能一概视为 ZDR 覆盖；图像 / 文件输入在 ZDR / MAM / PSP 下仍会进行 CSAM 扫描并在命中时留存供人工复核。ChatGPT 消费端不适用此 API 控制<br>**Responses 后台与视频**：已启用 ZDR 的项目可用 `2h` / `8h` 后台完成窗口；API 将 `store` 视为 `false`，但为执行和取回结果仍临时保存应用状态。默认后台窗口会短暂将响应写盘约 10 分钟，该期限不外推至非默认窗口。[Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning) 是单独的最长 24 小时模式，未核实其 ZDR 兼容性。启用 ZDR 时，托管视频处理的临时副本每次读取后删除；Files API 原文件仍留到手动删除或到期。仅指直连 API，不外推至 ChatGPT Work / Codex 或其他云路由 |
| **Anthropic** | ✅ 需审批 | Claude Platform API / 符合条件的组织与功能 | [API 留存文档](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)：Legacy ZDR 需组织逐一申请；[Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)（含 Opus 5.6 及指定 Fable / Mythos 型号）通常要求 30 天留存，须获 Anthropic 明确授权或符合 EFS ZDR 条件才可例外。Opus 5.6 的 Legacy ZDR 须核实组织对该型号的资格；Sonnet 5.6 未列为 Covered Model，不代表默认 ZDR。直连 [EFS](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview) 可将加密安全数据（含提示词、回复与模型推理）写入客户自有存储桶，并非全链路不落盘。EFS 仍为 beta（现已新增 `For your customers (beta)`，允许获批构建者将 EFS ZDR 延伸至符合条件的下游客户）；其可用平台、型号和资格按文档及合同逐项确认，不外推为所有云平台或账号均可用。Console、Claude Managed Agents（除 Legacy ZDR 自托管外；状态数据持续至删除）、消费 / Teams 界面、Batch、Files 等另有留存规则，不由 API ZDR 一概覆盖。功能资格上，支持 ZDR：`Advisor tool`、`Fast mode`、`Prompt caching`、`Structured outputs`（JSON Schema 缓存最长 24h）、`Threshold compaction`、`Context editing` 与无消息线程的 `Async tools`；不支持：`Agent Skills`、`MCP connector`、`MCP tunnels`、`Code execution`（最多 30d）、`Message threads`、`User profiles`；`web_search_20260209` / `web_fetch_20260209`+ 默认因动态过滤不符 ZDR，须传 `"allowed_callers": ["direct"]`。安全标记内容最长留存 2 年。直连 Claude API 的[异步自定义工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools#data-handling)在 `/v1/messages` 不使用消息线程时不额外存储工具状态；仍须满足组织与模型的 ZDR 条件，该功能的 ZDR 说明排除 Covered Models。有状态消息线程不符合 ZDR，线程留存适用于整段对话及进行中的工具调用 |
| **Google Gemini / Vertex** | 🟡 | Google Cloud 具体服务 / 模型 | [Google Cloud ZDR 文档](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention) 按服务、模型和功能分别列出所需动作；Search grounding 的衍生查询及相关上下文日志最多留 3 天，Maps grounding 留 30 天，均不可关闭。[Cloud Interactions API](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions) 默认 `store=true`，交互状态留 **7 天**；Gemini 4 Hydrogen 和 Gemini Transcribe 1 等采用 `store=false` 时关闭的是服务端交互状态存储，不豁免适用的滥用日志、联网、缓存或文件留存。Gemini Live 会话续接或沙盒快照也可能持久化。[Deferred 档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/deferred-tier) 是全球异步 Interactions：强制保留交互状态 **7 天**，`store=false` 或组织禁用 API 存储时返回 HTTP `400`，因此不支持 ZDR，不能套用普通 Interactions 的关闭存储选项。Google Cloud 上的 [OpenAI 旗舰模型](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention#openai-flagship-models)（含 [GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/google-cloud)）默认在美国多区域记录提示词、文件输入和响应，供安全与滥用监控使用，最长 **30 天**。ZDR 须经 Google Cloud 客户团队按项目申请；获批并配置后最多需 **24 小时** 生效，核对 Model Garden 对应模型卡的启用标识。直连 OpenAI 的批准或 `store: false` 均不能替代该流程。不得外推到所有 Vertex / Agent Platform 模型、Gemini Developer API 或 AI Studio。<br>**[Google Cloud 滥用监控](https://docs.cloud.google.com/gemini/platform/models/safety/abuse-monitoring)**：Gemini 4 Carbon / Neon 属 Frontier，提示词与响应可在客户环境内记录最长 **30 天**。Cloud Master Agreement（CMA）客户默认免人工审查，官方称符合 ZDR 标准，不等于没有日志；在线条款客户被标记的提示词可能经人工复核。普通 Argon 不在 Frontier 名单内（列入的是 Argon Cyber Permissive）；对非 Frontier 且非 Advanced AI 的 Google 模型，在线条款下仅在检测到可疑活动且需调查时才可能记录提示词，最长 **90 天**，CMA 客户默认豁免此项记录。<br>**Argon 路由**：[Gemini Developer API](https://aistudio.google.com/docs/whats-new-gemini-4-carbon#migrate-from-gemini-4-argon) 已于 **2026-12-15** 正式下线 `gemini-4-argon` 选择项，API 请求自动转至 `gemini-4-carbon` 并按 Carbon 费率计费；[Google Cloud 同名模型](https://docs.cloud.google.com/gemini/platform/models/model-versions)的退役日期不早于 2027-10-13。不能据此将 Cloud 的 Frontier 日志规则套用到 Developer API。<br>**[Gemini Developer API 交互记录](https://aistudio.google.com/docs/interactions-overview#data-storage-retention)**：默认 `store=true`，付费层 **55 天**、免费层 **1 天**；付费项目可设为 7 / 14 / 28 / 55 天后标记删除。`store=false` 仅关闭交互状态存储，不兼容 `background=true` 或 `previous_interaction_id` 续接。**[滥用监控](https://aistudio.google.com/docs/usage-policies#how-we-handle-data)另计**：提示词、上下文与输出按该政策留存 **55 天**，被标记内容可能经人工复核；缩短交互记录期限不会同步缩短这项期限。另据 [Gemini Developer API 12/04 更新](https://aistudio.google.com/docs/changelog#12-04-2026)及[该 API 的 ZDR 文档](https://aistudio.google.com/docs/zdr#customer-data-retention-and-achieving-zero-data-retention)，Gemini 4 隐式缓存中从内存驱逐的提示词前缀可能在项目范围内加密落盘（SSD），最长 **12 小时**；获批 ZDR 例外的项目仍仅用 RAM 缓存。该例外不覆盖其他功能。**Developer API** 使用 Google Search 或 Maps grounding 时均保存提示词、上下文与生成结果 **30 天**，不可关闭；不要套用 Google Cloud 上 Search grounding 的 3 天日志期限。<br>**Gemini Developer API 转写文件**：按[转写文档](https://aistudio.google.com/docs/transcribe)使用 Files API 上传的录音独立存储，[48 小时后自动删除，也可提前手动删除](https://aistudio.google.com/docs/files#delete-uploaded)；Interactions API 的 `store=false` 仅关闭交互状态存储，不会删除上传文件。此期限不是滥用日志、Live 会话或 Vertex 的留存承诺。<br>**Google 托管 Claude**：[分模型留存](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention#anthropics-claude-models)：Opus / Sonnet / Haiku 未启用 CVP 时默认无 30 天滥用监控日志；Fable / Mythos（所有版本）及启用 CVP 的 Claude 默认记录提示词和响应最长 30 天。适用于 Fable / Mythos 的 [EFS ZDR](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/enterprise-frontier-safeguards) 目前在 Google Cloud 处于 **Preview**（需自备 Cloud Storage 存储桶与 CMEK，Google 与 Anthropic 不做人工审查），按 Google Cloud 项目办理并在对应 Model Garden 模型卡确认；直连批准不替代 Cloud 项目配置。Anthropic 托管 `claude.googleapis.com` 走 Anthropic 规则。上述不覆盖独立的可选提示词缓存、网页搜索或客户存储中的 Batch 数据 |
| **AWS Bedrock** | ✅ 配置级 | 按 Region、账户 / 项目、模型 | [Bedrock 数据留存文档](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)：设置按 Region / 账户或项目生效，未配置 Region 保持 `inherit` 并回退到模型默认；显式设为 `none` 才表达零留存，此模式下 AWS 不将请求 / 响应写入持久存储或分享给模型提供方，Responses `store` 默认 `false` 且拒绝 `true`，background 不可用。须核对模型 `allowed_modes`；要求 `aws_review` 的模型在模式不足时不可调用，`aws_review` 与安全审查等例外另有留存，不要把 Bedrock 描述为默认 ZDR。Claude Managed Agents 是另一层状态服务：会话记录 / 事件 / 记忆等按其服务规则保存，模型调用的 `none` 不覆盖该层；按 Region、模型、功能分别核对。2026-12-14 起新增 [OpenAI Zero Data Retention (Preview)](https://docs.aws.amazon.com/bedrock/latest/userguide/openai-zdr.html)：限商业 AWS Region（不含 GovCloud），须开通 Business Support 或 Business Support+，覆盖 `bedrock-runtime` 与 `bedrock-mantle` 上 **17 款 OpenAI 模型**（**`GPT-6 Cyber` 除外**，仍适用安全留存 / PSP），仍须显式将数据留存模式设为 `none` 以防止 Responses `store=true` 落盘，CSAM 例外仍适用。12/01 起 [OpenAI Private Safety Processing](https://docs.aws.amazon.com/bedrock/latest/userguide/openai-private-safety-processing.html) 在 `bedrock-runtime` 预览，适用请求被安全系统标记后，输入 / 输出留 30 天供自动审查，按配置写客户 S3 / KMS 或 AWS 管理桶；OpenAI 仅获安全标签和标识符，不获审查正文。客户自有桶不等于零留存，`store:false` 只影响 Responses 状态、不关闭安全留存；已获 ZDR 的其他模型按其原有安全留存资格处理。 |
| **Azure OpenAI（Microsoft）** | 🟡 | 企业 EA / MCA；按模型资格 | Limited Access 与 Modified Abuse Monitoring（MAM）需申请 / 批准。微软说明（2026-12-14 更新）：已确定 **`2027-01-15`** 为固定截止日——`2027-01-15` 之前上线的既有模型仍为获批客户保留 MAM；**`2027-01-15` 当日及之后首次上线**的 Foundry 模型不再提供 MAM。已获批的既有模型按当前通知与配置核对；默认日志和有状态功能仍需分别评估。[微软官方说明](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/limited-access) |
| **Mistral** | 🟡 | 付费 API | 仅 pay-as-you-go 的 stateless 端点（`chat/completions`、`responses`、`responses/input_tokens`、`fim/completions`、`embeddings`、`moderations`、`chat/moderations`、`classifications`、`chat/classifications`、`ocr`、`audio/speech`、`audio/transcriptions`）；需书面申请，批准后在 Admin 隐私设置生效；排除 Labs 与 Public Preview 模型，以及 Agents、Batch、Files、Conversations、Libraries、Vibe Work、Chat 与 Studio Observability traces（Vibe CLI 继承底层 API 端点 ZDR） |
| **Cohere** | 🟢 / 🟡 | 企业 | Model Vault 默认 ZDR，不保留 prompt / response；Standard Vault 覆盖 US / EU / 加拿大，Encrypted Vault 当前覆盖 US（EU 与加拿大即将上线），采用 CPU + GPU TEE、远程证明及 OHTTP 代理；原生 API 是否 ZDR 需企业协议，默认留存 30 天；用量数据仍保留 |
| **xAI** | ✅ 自助 | 付费 / 团队 | 官方文档现已更名为 SpaceXSI Docs（2026-12-17 更新）：默认加密存 30 天用于滥用审计（不用于训练）；团队 Settings 可自助开 ZDR，全 API key 生效；排除 Files / Collections、stateful Responses、Batch 与服务端工具；响应头 `x-zero-data-retention` 可验。新增美国专属端点 `https://us.api.grok.com/v1`（仅限 `grok-4.7` 与 `grok-4.6`，**不支持图像/视频且加价 10%**）；图像 ZDR 仅限 `grok-imagine`（不含 agentic 生图）且须用 base64 或 `output.upload_urls`，视频 ZDR 须用 `output.upload_url` |
| **AI21 Labs** | 🟡 / ❓ | 企业 | 官网与 Trust Center 确认具备 SOC 2 Type II、ISO 42001:2023、ISO 27001:2022、ISO 27017、ISO 27018 认证；Jamba 私有 VPC / 本地部署承诺「No retention」（模型厂商 zero data visibility），并提及「optional traceless mode」；托管 Studio API 仍未见公开 ZDR、固定留存期或 Traceless Mode 细则原文 |
| **Meta Model API** | 🟢 需审批 | 获批团队密钥直连；限支持的模型与无状态请求 | [官方 ZDR 范围](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention)：覆盖 Muse Spark 1.3 / 1.2 / 1.1、Muse Wonder、Muse Ember 1.1 / 1.0、Muse Image 2 / 1（`muse-image-2.0` / `muse-image-1.0`；均不含 Contributor 变体）。明确排除 **Muse Video 2（`muse-video-2.0`）**：视频任务会保留输入与成片供下载，ZDR 团队调用返回 HTTP 404。无状态 Chat Completions / Messages / Responses 适用；Responses 的 `store` 省略或设为 `false`；Muse Code 使用 ZDR 团队 `META_API_KEY` 时适用（但网页搜索、遥测与反馈另计）。后台任务、上传文件及引用服务端历史均不支持；Playground 旧对话在删除前仍可见；个人密钥及第三方路由不继承。命中可接受使用政策标记的输入输出可能保留最多 **2 年**；另有法定留存，无正文用量统计仍保留。<br>**[Contributor 已下线](https://dev.meta.ai/docs/pricing-rate-limits.md)**：`muse-spark-1.3-contributor` 与 `muse-spark-1.2-contributor` 已于 **2026-12-16（PT）** 从 Model API 和 Muse Code 按量计费计划移除，原 ID 请求失败。改用 Standard 版不授权训练，但不自动获得 ZDR；不含 Muse Code 订阅（见 §五） |
| **SubQ（Subquadratic）** | ✅ 自助 | 直连 API / 有付款方式的组织，文件单独管理 | [官方留存文档](https://docs.subq.ai/using-the-api/data-retention/)：默认 Chat Completions / Decisions 的输入输出在 **60 天内**删除；已保存的 Responses 回合无自动过期，可删除所属会话；Files API 上传无自动过期，可手动删除。[Chat Completions 内联 `file_data` 的 PDF / Word](https://docs.subq.ai/using-the-api/file-inputs/#choose-a-method) 通常在 **60 天内**删除，不适用上传文件的留存规则。组织所有者可在控制台 Settings 自助开启 ZDR，关闭须联系支持。此后 Responses 不保存新回合，须重传上下文；不能新建 Conversations，旧会话仍可读取、删除；拒绝内联 PDF / Word；如果另行上传 Files API 并引用 `file_id`，文件仍按独立生命周期管理。官方另列违规调查及法定留存例外；计量日志不含提示词或补全。以上仅指直连，不外推至 OpenCode / 其他网关 |
| **DeepSeek 开放平台 API** | 🟡 / ❓ | 境内开放平台；不含 Chat / Harness | [隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) §七：除另有书面约定外，输入 / 输出经加密与去标识化后可能用于开发、训练和评估。§九的法定留存示例针对相关网络日志，不能推断请求正文保存 6 个月。DPA 与通用 ZDR 条件仍需另核。<br>**[Files](https://api-docs.deepseek.com/zh-cn/guides/files_api/)**：不传 `expires_after` 时文件**默认不过期**；上传时可以 `created_at` 为起点设置 **1 小时至 30 天**的有效期，也可[主动删除](https://api-docs.deepseek.com/zh-cn/api/delete-file/)。**[Responses](https://api-docs.deepseek.com/zh-cn/guides/responses_api/)** 无服务端会话续接，响应恒为 `store: false`，不改变文件有效期。[上下文硬盘缓存](https://api-docs.deepseek.com/zh-cn/guides/kv_cache/)默认开启，缓存不再使用后通常数小时至数天清理，并非固定上限。文件删除也不能证明缓存和日志已同步清除 |
| **智谱 Z.ai / bigmodel.cn** | 🟢 / 🟡 | 企业 API vs 国内平台 | Z.ai API DPA：客户及最终用户输入 / 生成内容实时处理、不存储于服务器（🟢）；bigmodel.cn：未经单独同意原则上不用于训练 / 优化，最短必要留存，但无 ZDR（🟡）；Batch / Files 与合规日志另行排除 |
| **Moonshot Kimi** | 🟡 | 企业申请 | [官方 ZDR 文档](https://platform.kimi.com/docs/guide/zero-data-retention)：响应返回后即时清除请求与响应内容；企业数据不用于训练；排除 Batch API、直接上传的图像或视频、Hosted Agents、运营 / 安全 / 账单日志、第三方模型连接器；无固定留存天数；Kimi Code 消费端无<br>**Hosted Agents 另计**：[记忆指南](https://platform.kimi.com/docs/hosted-agents/memory)：删除记忆文件只移除当前条目，旧版本仍可读；Redact 仅清除历史版本正文，保留元数据。删除已归档且未绑定会话的记忆库才移除全部文件与版本历史；Dreams 运行记录仍保留。[会话归档](https://platform.kimi.com/docs/hosted-agents/session-operations)后仍能查看事件及下载文件，需另行删除会话。 |
| **MiniMax（含海螺 Hailuo）** | 🟢 / 🟡 | `api-us.minimax.io` 默认 / 国际站 B2B 申请制 | [API 概览](https://platform.minimax.io/docs/api-reference/api-overview)（2026-12-17）：美国专属端点 `api-us.minimax.io`（仅 pay-as-you-go，支持合作伙伴托管的 `MiniMax-M4` / `MiniMax-M4-Highspeed`）默认开启 ZDR，请求在美国解密并仅路由至美国境内推理设施；Speech 接口声明无状态。常规国际站仍需 B2B 客户申请组织级 ZDR（2026-11-24 公告：日志管道写入前剔除请求 / 响应体及内容类调试字段；仍保留计量 / 账单 / 运维记录；此前 URL 安全抓取事件已确认并整改）。[API 隐私政策](https://platform.minimax.io/protocol/privacy-policy)（2026-12-02 版）确认数据存美国、不用于画像或定向训练 |
| **阿里百炼 / Model Studio（Qwen 通义）** | 🟡 | 国际站 API 企业；按模型 / 功能 | [当前官方政策](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy.md)（Last Updated: Dec 09, 2026）：默认推理 prompt / response 最长 30 天（法律 / 安全例外，拦截的违规内容最长可留 2 年）；企业可经客户经理申请工作区级 ZDR，内容仅在推理所需的加密缓存窗口（默认 ≤ 24 小时）暂存。文件、图像等有状态数据须另行管理，按功能保留至用户删除或在 48 小时内删除。ZDR 仅适用于中国大陆以外地域、阿里云直接提供且已验证的模型系列（含 qwen-max / qwen3.8-max、qwen-plus / qwen3.7-plus、qwen-flash / qwen3.8-flash、deepseek-pro / v4-pro-0813、deepseek-flash / v4-flash-0731、glm-5.2、kimi-k2.7-code、qwen-image / 3.0-pro、qwen-audio / 3.1、qwen-omni / qwen3.8、text-embedding-v4 等，§4.1 含所列起始版本及后续版本；不含第三方直供）。RAG、Batch、应用编排、Playground 等不在范围内。**§4.2：不支持 ZDR 的模型仍放行，按默认政策留存**。政策未单列 Flash 1214，需核对实际地域、模型系列与提供方。<br>**国内订阅另计**：[服务协议 §5.2.2](https://terms.alicdn.com/legal-agreement/terms/common_platform_service/20230728213935489/20230728213935489.html)明确授权阿里云及关联方存储并使用 Token Plan 个人版、Coding Plan 的模型输入 / 输出，用于服务改进与模型优化；停用只终止后续授权，不涵盖已授权数据。[Token Plan 团队版](https://help.aliyun.com/zh/model-studio/token-plan-permissions-and-usage)（2026-12-03 更新）承诺不使用对话训练模型，但该条款未承诺 ZDR 或固定留存期限。 |
| **火山方舟 / 字节 ByteDance（豆包、Seedance）** | 🟡 | 国内站，企业 / 个人 | 无 ZDR 术语、无公开留存期；「会话无痕」称明文仅在安全沙箱内存；但隐式上下文缓存默认启用且不可关闭，显式缓存 `expire_at` 上限 7 天；方舟推理口径不覆盖 Seedance 生成资产与云端素材库 |
| **百度千帆** | ❌ | 全部 | 用户协议（2026-11-07）：输入 / 输出 / 知识文档不用于训练、不共享；但可为服务目的存储并用于性能优化、排障、风控；无 ZDR、无固定期限；私有化部署可绕开 |
| **腾讯云混元** | ✅ | 国际站企业 | 仅国际站支持 ZDR：TokenHub / Token Plan 在新加坡、法兰克福、硅谷均可启用，启用后不存客户内容与生成内容；未启用默认 ≤ 30 天；国内站无；混元生 3D / 生文走另一 DPSA，无 ZDR、内容 ≤ 7 天 |
| **商汤 SenseNova** | ❌ | 全部 | 无 ZDR；用户协议：服务期及约定期缓冲期内存储业务数据，期满删除含缓存 / 备份；另记录服务使用行为等支持数据；去标识化后的 prompt / output 可用于改进 / 开发模型；私有化部署是隔离路径 |
| **阶跃星辰 / StepFun** | 🟡 | 国内开放平台 + 消费端 | 无 ZDR 术语；隐私政策境内存储、按「提供平台服务所必需期间」留存，匿名化信息可用于数据分析及商业化利用；Builder / Startup 等计划页承诺「数据不用于模型训练」 |
| **小米 / Xiaomi（MiMo）** | 🟡 | 国内 API 平台 | 无 ZDR；API 隐私政策：未经事先同意不将文本用于训练或其他用途，按必要期间或法律要求留存，数据存境内；桌面端「体验优化计划」默认参与、可在设置关闭 |
| **SiliconFlow 硅基流动** | 🟡 | 国内平台 | 隐私政策（2026-07-30）：输入 / 输出仅在当次推理期间处理、结束即销毁、不用于预训练 / 微调；但保留 IP、模型名、token 用量、状态码等日志，内容安全审查为例外；无正式 ZDR、无 DPA |
| **七牛云** | ❌ | 全部 | 无 ZDR；用户协议 §4.8：AI 类服务留存期以官网届时公布的 AI 数据政策为准，未公布则不适用 30 天保留期、服务终止即删除；系统日志 / 账单等运营数据可用于改进服务；[推理监控日志导出](https://developer.qiniu.com/aitokenapi/13420/log-download-api)注明约 30 天（视实际配置）；导出字段未列请求或响应正文，不代表其他系统或上游不留存正文 |
| **Together AI** | 🟢 / 🟡 | 组织级 | [ZDR 文档](https://docs.together.ai/docs/administration/zero-data-retention)（已迁移至 `/administration/`）：新组织默认关闭 prompt storage（即启用 ZDR）；既有组织应在 Organization Settings 核实并关闭 prompt storage。ZDR 下 passthrough 不可用；Batch 推理文件保留 **7 天**，fine-tune 上传文件保留至删除，用量元数据仍保留，启用 ZDR 不会自动删除此前存储的数据。[2026-06/07 事件公告](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026) 称未授权者下载了部分经授权用于测试的 prompt 样本，受影响样本和客户范围仍在调查；不应概括为所有客户请求泄露 |
| **Fireworks AI** | 🟢 / ✅ | 企业 | 开源模型默认不存 prompt / 生成；Enterprise 可联系开通[账户级 ZDR 策略](https://docs.fireworks.ai/accounts/zero-data-retention#what-it-controls)，Inference 与 Training 可分别强制；推理强制后拒绝默认 `store: true`、`background: true` 和 Batch，普通 `store: false` 可用。治理文档已拆分为 [accounts/data-retention](https://docs.fireworks.ai/accounts/data-retention)（含 `saved-responses`、`trained-models` 范围）与 [nexus/data-security](https://docs.fireworks.ai/nexus/data-security)。不清理既存数据；未启用时 Responses `store: true` 默认最长 30 天。Nexus 全档推理 ZDR（安全审计数据保留 **13 个月**）；元数据、法定或防滥用留存例外仍适用；2026-11 Notion AI 事件见 §一 |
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
> - **Vercel Audited ZDR 已上线**：Standard 除独立审计方外还包括指定云厂商和模型开发商；Strict 的首选与故障切换都必须满足独立审计要求。截至 2026-12-18，Baseten 和 Modal 均列入 Strict；具体模型与团队可用性见[§7.9](#vercel-strict-1214)。
> - **网关层 ZDR ≠ 全链路**：Cloudflare 仅覆盖 Unified Billing；Vercel 仅覆盖其路由到的 provider；Portkey（已更名 PRISMA AIRS AI Gateway）需企业配置。
> - **GPU 云多为「短保留」而非 ZDR**：Replicate 默认 1 小时、fal.ai 请求历史默认 90 天、RunPod Serverless 队列端点短期保留结果、Lambda Inference API 已于 2025-09-25 正式下线。

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **Cerebras** | 🟢 官方默认 | API | [Privacy Policy §6](https://www.cerebras.ai/privacy-policy)（2026-12-14 核实）：明确承诺不保留训练 / 推理 / 聊天输入输出；同步推理不保留 prompt / completion；Batch 结果完成后保留 7 天自动删除；prompt cache 仅内存（约 5–60 分钟）；只留账号 / 计费 / 用量；美国基础设施 |
| **Fortytwo** | 🟢 / ❌ | 付费 API / 免费模型分别判定 | [DeepSeek V4.1 Flash 1017](https://docs.fortytwo.network/docs/models#free-models) 付费 ID `deepseek/deepseek-v4.1-flash-1017` 默认内容 ZDR、不训练；提示词缓存仅内存，复用后最多 15 分钟；显式同意贡献、依法留存和被标记的严重违规例外（通常最多 30 天，特定调查或法定义务可延长）。直连 `deepseek/deepseek-v4.1-flash-1017:free` 无论贡献开关均收集提示词及输出，可用于训练；关联账户最长 2 年，之后删除或去标识化，后者无期限。经第三方路由仅在双方约定且路由商事前披露时收集。见 [Fortytwo 数据处理](https://docs.fortytwo.network/docs/data-handling) |
| **Tinfoil** | 🟢 / 🟡 | 直连 Inference API / 第三方网关另核 | [安全与隐私 FAQ](https://tinfoil.sh/security-and-privacy-faq)（2026-12-15 更新）称直接推理在返回后不保留请求 / 响应正文、不训练；仅在加密的 enclave 易失内存临时缓存前缀状态，不写盘、不导出，重启清除。[隐私政策 §9](https://tinfoil.sh/privacy)列明账户生命周期及删除后备份最多 30 天、计费通常最长 7 年、API 用量指标在账户存续期间留存（随后聚合或匿名化）、安全及运维日志最多 90 天（不含正文），依法等例外。使用 SDK / Proxy 才有连接时证明验证；第三方工具和 Chat / Containers 的存储另核。与 OpenRouter `:tee` 的区别见[§7.13](#tinfoil-tee-boundary)。 |
| **Relace** | 🟢 | 直连模型 API | [ZDR 政策](https://relace.ai/legal/zero-data-retention-policy)（2026-09-21 生效）：提示词、代码及输出仅在内存处理，不记日志、不用于训练、微调或评测；KV 缓存仅短时驻留易失内存，空闲或内存紧张时清除。计费与用量元数据另留；不含 Jacq、其他产品及另有书面约定的数据 |
| **Morph** | ❌ / 🟡 | 免费及普通付费 / 企业签约 | [隐私政策 V4.2](https://www.morphllm.com/privacy)（2026-12-19 更新）：常规请求不用于训练，免费及普通付费档的输入与输出在 **30 天内**删除，独享端点不自动获得 ZDR。企业须签[ZDR 附录](https://www.morphllm.com/zdr)，按组织或 API Key 启用。新增 **§2.3.5 特权访问模型**（`morph-dsv41flash-abliterated`、`morph-kimik3-abliterated`、`morph-ergo-abliterated`）：须人工审核且使用企业邮箱，记录请求与使用情况用于安全审查。各档均留用量元数据；被标记为疑似攻击第三方系统的请求及对应输出，即使已开启 ZDR 也可留至安全审查结束，法定保留等例外另计。控制台主动保存的内容留至用户删除 |
| **ResetData** | 🟡 | 澳大利亚直连推理 API | [数据处理说明](https://docs.resetdata.ai/security/data-handling/)：推理端点不保存提示词或输出、不记录请求 / 响应正文，不用于训练；模型、用量、费用、客户端 IP 等元数据**无固定删除周期**。主动提交到支持工单的内容会保存并与客服工具共享。推理设施位于澳大利亚，不等于合同级驻留保证 |
| **Inference.net** | ✅ / 🟡 | 直连 Serverless API；第三方路由另核 | [留存文档](https://inference.net/docs/data-retention/)（2026-12-17 更新）：新团队默认开启 ZDR，已有团队需核对设置。[Flash 1214 直连模型卡](https://inference.net/models/deepseek-v4-1-flash-1214/)标明默认 ZDR。[政策](https://inference.net/zero-data-retention/)仅覆盖开关生效后的合资格请求，正文处理后不留存、不训练；不清除历史数据，仍留计费与运行元数据，可缓存非文本中间计算结果，依法保留例外。**含广告免费/折扣模型（如 `moonshotai/kimi-k3.1-pro-with-ads`、`deepseek-v4.1-flash-with-ads` 等所有 `-with-ads` 变体）绕过 ZDR**，会抽样将完整请求/响应及 SHA-256 哈希邮箱/IP 发送给广告商 Gravity（[ZDR 指南](https://inference.net/guides/zero-data-retention-llm-api-guide/)建议拉取 `https://inference.net/models.json` 程序化校验 `zdrEligible === true` 并在 CI 中排除 `-with-ads`）；OpenTelemetry 链路追踪独立保留 **30 天**。Batch 须关闭 ZDR；主动保存的文件、第三方托管与 BYOK 上游不受这一承诺保护；OpenRouter 第三方路由强制传 `provider.data_collection: "deny"` 与 `provider.zdr: true`。<br>**同模型经网关不同**：[Vercel 的 1214 路由表](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1214#providers-and-pricing)与[供应商目录](https://vercel.com/ai-gateway/models/providers/inference-net)均将 Inference.net 的 ZDR 和不训练两项标为 `No`，不能套用直连承诺，也不据此断言实际用于训练 |
| **Inworld** | ✅ / 🟡 | Inworld 托管文本推理 / 第三方路由另计 | [文本 ZDR](https://docs.inworld.ai/portal/zero-data-retention#text-inference) 可由 Developer 及以上套餐的所有者或管理员开启，工作区设置优先，不追溯清除旧数据。仅 Inworld 托管的模型（如 [DeepSeek V4.1 Flash 1017](https://inworld.ai/models/inworld-models-deepseek-v4-1-flash-1017)）覆盖提示词、工具交互和输出；不覆盖第三方路由，计费元数据仍留存。<br>[Responses API](https://docs.inworld.ai/router/responses#zero-data-retention) 在 ZDR 工作区拒绝 `store: true`、`background`、`previous_response_id` 及按响应 ID 操作的 4 个端点（`400`）。未开启时，使用平台托管凭据且模型支持保存的情况下，显式保存或后台运行的响应 ID 仅原工作区可用 **7 天**，不代表届时删除；自带密钥按供应商规则 |
| **SambaNova** | 🟡 | 云 / 专属 / 本地 | 营销称 ZDR，但 DPA 明确 prompt / 输入 / 补全为生成响应瞬态处理，仍为安全 / 反欺诈 / 滥用监控留存 ≤ 30 天；终止后备份删除 ≤ 90 天；支持气隙部署；SOC2 / ISO27001 |
| **Baseten** | 🟢 默认 | Model APIs / 同步 Dedicated | [ZDR 政策](https://www.baseten.co/zdr-policy/)：默认不持久保存推理输入输出；KV 缓存默认仅在内存，Dedicated 可选择将缓存写入本地磁盘。[异步推理](https://docs.baseten.co/inference/async)仅限主动启用的 Dedicated：输入排队默认最多 **10 分钟**，可延长至 **72 小时**，执行期间仍保留；处理后或排队到期删除，输出不存。部署日志默认 30 天，含运维元数据，客户代码打印的正文也可能入日志。[Security Practices](https://www.baseten.co/security-practices/)（2026-12-10 更新）明确引用 ZDR Policy，补充 Training / Loops / Serverless Loops 临时排队输入输出处理完即删（checkpoints 保留至客户删除）、Sandboxes 保留至删除、Customer Credentials 不受 ZDR 覆盖、安全日志（不含输入输出）最长留 4 年；承诺不以客户内容训练，可拒绝第三方 / 政府调取内容。<br>**审计范围**：[官方公告](https://www.baseten.co/blog/audited-zero-data-retention-for-inference/)称 Armadin 于 2026-12-09 完成 **Model APIs** 独立审计，[完整报告须申请](https://trust.baseten.co/)，不覆盖 Dedicated；[Vercel 审计名单](https://vercel.com/docs/ai-gateway/security-and-compliance/audited-zdr#audited-providers)已将 Baseten 列为 Standard / Strict，两档均可列入候选。 |
| **Sail Research** | 🟢 默认 | 直连普通推理 API | [官方数据处理说明](https://docs.sailresearch.com/security#data-processing)：推理提示词与输出仅在内存短暂处理，不持久保存；未经书面同意不用于训练。承诺不覆盖 Files API 上传、Sailbox 状态与检查点、安全或审计记录。[计价页](https://docs.sailresearch.com/pricing)列明输入缓存写入的有效期为 **1 小时**，不代表提示词原文落盘 1 小时。[Batch 与后台 Responses](https://docs.sailresearch.com/requests_at_scale) 均可轮询取回结果，结果留存期限未核实；直连承诺不能外推至第三方网关或具体上游节点 |
| **Modal** | 🟡 / 🟢 已审计范围 | Model APIs（独立审计）；其他 Modal 服务另核 | [Modal 自身的审计说明](https://modal.com/zdr)（2026-11-30）称 Doyensec 独立审计范围为 Model APIs，[Doyensec 摘要](https://modal-cdn.com/zdr/Doyensec_Modal_ZDR_SAS_Q42026.pdf) 可公开下载，完整报告须申请；受审生产环境中提示词与路由缓存仅驻留内存；逐请求显式开启 mirroring 时请求 / 响应正文可能另行持久化，Shared Endpoints 不支持该功能。<br>**[产品边界](https://modal.com/docs/guide/security#zero-data-retention-zdr)**：Servers、Endpoints 和 Model APIs 的请求与响应正文默认不落盘，但 Servers 自行打印到标准输出 / 错误流的内容会进入容器日志（Starter 1 天，Team 30 天，Enterprise 可配置）。Model APIs 的独立审计不覆盖这些日志；截至 12-18，Modal 与 Baseten 同列 Vercel 的审计名单，均出现在 [Flash 1214 公开目录](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1214)；实际使用前另查[团队可用性](#vercel-strict-1214) |
| **Wafer** | 🟢 默认且不可关 | Serverless | [ZDR 文档](https://docs.wafer.ai/serverless/zero-data-retention)：Serverless 请求默认 ZDR，无需 header、无开关可关闭；旧 `Wafer-ZDR: required` 仅作兼容保留，传其他值或空值返回 `400 invalid_zdr_header`。Cloudflare 代理层（`pass.wafer.ai`、`us.pass.wafer.ai`）仅内存缓冲（默认 8 MiB、最高 16 MiB），不写磁盘；BAA 客户须使用绕过 Cloudflare 的专用直连 Base URL（否则触发 `403` / `503` 错误码）。推理边缘不写 request / response body 到日志或数据库，prompt prefix 与媒体抓取仅内存缓存；**无跨供应商回退**（模型不支持返回 `422 model_zdr_not_supported`，无后端返回 `503 no_zdr_compatible_backend`）。元数据（模型、token、成本、延迟、状态、账户、IP）约 13 个月、计费 7 年；客户端 `x-request-id` 以 HMAC 哈希记录，切勿在请求头放置敏感数据或 PHI。Vercel Audited ZDR 已于 2026-12-17 上线，首批完成独立审计为 Baseten 与 Modal，**Wafer 尚未列入完成名单** |
| **DeepInfra** | 🟢 / 🟡 | 自托管模型与第三方路由分开 | [服务条款 §5(a)、§7(b)、§18](https://deepinfra.com/terms)：DeepInfra 自营托管模型按合同 ZDR，处理并返回请求后按正常流程删除；此承诺优先于一般隐私页。客户书面要求或预先书面授权的支持数据，须在**问题解决后 30 天内**删除。无正文运维元数据、法律要求及安全 / 欺诈 / 滥用调查另计；主动选用 Batch、异步媒体、付费缓存等按功能期限。第三方模型遵循上游条款，不继承自营 ZDR |
| **Novita AI** | 🟡 | 托管模型 | 服务条款 §10.2（2026-11-30）确立 **Novita-Hosted Models** 默认 ZDR：不用于训练、不记人工审阅日志、生成并交付输出后不留存 API IO（自动安全筛查为例外），元数据 6 个月；**Third-Party APIs（§6.4）** 明确排除，不覆盖第三方 Model Provider。2026-05-28–11-11 曾将 MiniMax 请求误路由至官方 API，内容可能被第三方留存；[Privacy Policy](https://novita.ai/legal/privacy-policy)（2026-05-13）另列个人信息不训练、账户 / 交易留存 7 年 |
| **Nebius Token Factory** | ✅ 组织级 | 企业 | 账户设置开启 ZDR，覆盖组织内支持的 chat-completion 端点；请求 / 响应内容处理后不保留；请求元数据与可观测数据不在 ZDR；删除不保证清除已有备份副本；DPA 2026-11-18；区域固定<br>**[前缀缓存](https://docs.tokenfactory.nebius.com/cached-tokens.md#data-privacy-and-cache-scope)**：ZDR 不关闭临时计算状态缓存；不保存提示词或响应原文，缓存无承诺 TTL。Serverless 同模型跨组织 / 项目 / Key 共享（含 OpenRouter 流量），专用端点按客户隔离；计费仍保留请求级 token 数及缓存命中占比。 |
| **Hyperbolic** | 🟢 | Serverless | [官方 Privacy FAQ](https://www.hyperbolic.ai/privacy/faq)（2026-12-13 核实）：默认零留存、不训练；推理输入仅在任务期间临时处理，完成后立即丢弃；例外：用户点赞 / 点踩的对话会作为反馈保留 |
| **Parasail** | 🟢 | Serverless / Dedicated | [官方隐私政策 §5、§10](https://parasail.io/legal/privacy-policy)（2026-09-08 版，2026-12-13 核实）：Serverless 与 Dedicated 不存储 / 不记录 Input 个人数据、不未经许可查看，仅为提供服务短暂保留，且不用 Input / Output 训练或改进服务；Batch 版本一般将 Input 留存并记录 **30 天**；元数据保留；法律保全例外 |
| **fal.ai** | 🟡 需销售 | Model APIs | [请求历史](https://fal.ai/docs/documentation/model-apis/media-expiration)默认保存输入输出 **90 天**；`X-Fal-Store-IO: 0` 仅关闭本次请求历史载荷存储，也可联系客户团队设置账户默认值；关闭载荷不等于完整 ZDR，覆盖范围须向销售确认。[队列结果](https://fal.ai/docs/api-reference/inference-api/queue/result)完成后通常保留 1 小时，≥ 10 KB 时为 6 分钟；开启载荷存储时按存储期取回。CDN 文件使用独立期限（可用 `X-Fal-Object-Lifecycle-Preference` 或账户默认过期时间）；删除请求载荷与输出文件不会删除输入文件。[自建 Serverless 应用](https://fal.ai/docs/documentation/serverless/data-retention)的标准输出与错误日志保留 30 天，不受上述请求头控制 |
| **RunPod** | ❌ / 🟡 | GPU 云 / Serverless 队列端点 | [Serverless 队列端点](https://docs.runpod.io/serverless/endpoints/send-requests)完成后保留结果：`/run` 异步 **30 分钟**，`/runsync` 同步通常 **1 分钟**（最长 5 分钟）。任务 `ttl` 从提交起算，含排队与执行，默认 24 小时、最长 7 天，不等于完成后的结果留存期。[Security & Compliance 文档](https://docs.runpod.io/references/security-and-compliance)（2026-07-20）确认 ToS 禁止主机查看 Pod 数据、提供容器隔离与 Secure Cloud（SOC2 / ISO27001 / PCI DSS）；此说明不覆盖负载均衡端点、Pod 存储或客户自建日志；[网站隐私政策](https://www.runpod.io/privacy)不足以证明 GPU 推理 ZDR，未核实全平台零留存承诺 |
| **Replicate** | 🟡 | API | 官方文档：API 创建的预测默认 1 小时后删除输入参数、输出值、输出文件与日志，不是 ZDR；Web UI 创建的预测无限期保留，可在面板手动删除 |
| **Lambda** | ❌ / 不适用 | Inference API（已下线） | [官方论坛公告](https://deeptalk.lambda.ai/t/inference-api-privacy/4553)确认 Lambda Chat 与 Lambda Inference API 已于 **2025-09-25 正式下线（sunset）**；旧 data-privacy 链接已失效，现行平台仅提供 GPU 实例租用，无托管推理 API ZDR 文档 |
| **Lepton / NVIDIA DGX Cloud** | ❓ | — | [DGX Cloud Lepton 文档](https://docs.nvidia.com/dgx-cloud/lepton/guides/) 已上线，但存储文档仅说明节点本地卷与静态 NFS 卷；DGX Cloud 条款仅约定 POC 结束 90 天内清除（安全日志除外）、退出过渡期后 30 天取回再 90 天内删除；仍无 ZDR |
| **Vercel AI Gateway** | ✅ / 🟢 | 普通 ZDR / Audited ZDR | 请求完成后，网关不留提示词与响应正文，仍记用量等元数据。按实际路由区分：[Claude 5.6](https://vercel.com/changelog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-on-ai-gateway) 使用网关凭据时 Opus 不支持 ZDR，强制 ZDR 无可用路由；Sonnet 有可选 ZDR 路由，并非默认开启或独立审计。[SubQ Savant 1.5 供应商表](https://vercel.com/ai-gateway/models/subquadratic/subq-savant-1.5#providers-and-pricing)的自报 ZDR、Audited ZDR 均为 No，与 SubQ 直连自助 ZDR 分开。**[普通 ZDR](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr#what-zdr-covers)** 按供应商自报或协议筛选，可逐请求传 `zeroDataRetention: true`（无附加费）或按团队开启，与禁止训练开关独立。付费 Pro、Enterprise、已购网关额度或持有效 Token Pass 的团队可用；仅有免费额度不算已购，Token Pass 月额度用完但仍在有效期时也可启用。<br>**[Audited ZDR](https://vercel.com/docs/ai-gateway/security-and-compliance/audited-zdr)** 仅限团队设置，包含普通 ZDR。Standard 允许独立审计通过的供应商及指定豁免方（Azure、Vertex、Bedrock、Claude Platform on AWS、Anthropic、OpenAI、SpaceXAI）；**Strict 的首选与故障切换都只允许有合格公开审计报告的供应商**。团队级普通及审计设置均为每千次计费请求 $0.10，不重复收费。<br>**工具与例外**：使用 Vercel 密钥时，普通 ZDR 拒绝无 ZDR 承诺的网关搜索 / 抓取，不拦截上游自带搜索；审计 Standard 仅允许白名单内的上游托管工具，Strict 不允许任何上游托管工具。客户端执行的工具不受此限。BYOK 需标记合规且端点符合所选档位；Vercel 的审计不覆盖自有账户，托管工具按自有协议处理。Batch、异步视频及已存文件不支持 ZDR；短期提示词缓存不视为留存。无合规路由则拒绝请求，Claude Fable 不支持 ZDR。Token Pass 订阅与普通 key 的回退边界见[§7.11](#token-pass-boundary) |
| **LLM Gateway（托管版）** | 🟡 | 企业 ZDR；默认仅元数据不等于 ZDR | [留存文档](https://docs.llmgateway.io/features/data-retention)：Metadata Only 不覆盖独立的 Responses 存储；已保存的输入 / 输出项目最多保留 30 天，提前删除响应也不提前清除这些项目。发起时设置 `store: false` 可不保存。Batch 输入 / 输出 / 错误文件保留 30 天或手动删除。企业组织级 ZDR 要求 Responses 使用 `store: false`，停用压缩状态及网关响应缓存，拒绝新 Batch 和上传；密钥级只影响该密钥，不能等同整个组织。<br>**[过滤器标记的请求](https://docs.llmgateway.io/features/data-retention#flagged-content)**：普通套餐即使只记元数据也可能保留加密副本，通常 **90 天**，向 NCMEC 报告后 **1 年**，法律或调查需要时可更久。Enterprise 依协议；[ZDR 策略](https://docs.llmgateway.io/features/compliance)仍有儿童安全标记例外，EU 端点另见 §四。不能将网关政策外推为上游承诺 |
| **Cloudflare AI Gateway** | 🟡 | Unified Billing | 仅 Unified Billing + Cloudflare 托管凭据；网关 ZDR 开关或 `cf-aig-zdr: true`；网关日志默认开启；关闭日志后仍记元数据和账单信息，不含正文；另行启用的 Logpush 任务仍可导出加密的请求与响应正文；BYOK 不适用；合作方 ZDR 名单未完整公开；[多上游路由](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/)自 2026-12-09 起仅新建网关默认开启，旧网关不自动切换；`cf-aig-allowed-providers` 限制到核准上游，`cf-aig-provider-order` 仅排序，不限制回退；模型别名不受总开关约束。上游 ZDR 与网关日志 / Logpush 独立核查；[Unified Billing 官方留存说明](https://developers.cloudflare.com/ai-gateway/features/unified-billing/#zero-data-retention-zdr)与 [Muse Ember 1.1 模型卡](https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/)确认该托管路由支持 ZDR，不外推至其他模型。<br>**另见原生 Workers AI（非 Gateway 路由）**：[官方数据政策](https://developers.cloudflare.com/workers-ai/platform/data-usage/#our-commitments-for-customer-content)承诺普通无状态推理在完成请求和响应交付后不保留输入输出，不用客户内容训练；运维元数据及安全、法律例外另计。客户主动启用的存储、应用或 Gateway 日志与缓存，以及 Batch、上传等有状态功能均按各自规则处理；不外推至 Gateway 第三方上游。<br>**[Workers AI Flash 1214](https://developers.cloudflare.com/workers-ai/models/deepseek-v4.1-flash-1214/)**：`@cf/deepseek-ai/deepseek-v4.1-flash-1214` 明列 Cloudflare 托管、ZDR 为 `Yes`。[公告](https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/)称 2026-12-28 起原 `1017` ID 也将指向 `1214`；按实际托管路由核查 |
| **Portkey（现 PRISMA AIRS AI Gateway）** | 🟡 | 企业 | 已更名为 **PRISMA AIRS AI Gateway**（[Security 文档](https://docs.portkey.ai/docs/product/enterprise-offering/security-portkey) 2026-09-22 横幅确认）；仅企业版可自定留存、VPC / 私有化；日志 Dev 3 天 / Pro 30 天 / 企业自定义；Security 文档称采取最小留存与匿名化，[Prompt Caching 集成页](https://docs.portkey.ai/docs/integrations/llms/openai/prompt-caching-openai)（2026-08-06）提缓存不存储数据且符合 ZDR 资格；但仍无网关层独立公开 ZDR 政策（`portkey.ai/security` 仍不可直连，企业细则待复核） |
| **DigitalOcean GenAI** | 🟡 | 托管模型 | [Inference 隐私说明](https://docs.digitalocean.com/products/inference/details/data-privacy/)：DO 侧默认不存推理输入输出；第三方模型仍按上游条款。Claude Fable 5 / 5.1 / 5.2 上游强制保留提示词与补全 30 天；Files API 上传在上游保留至显式 `DELETE`。Batch 输出及错误文件在任务完成后保留 29–30 天；违规内容证据可保留最多 1 年。[Signals 预览](https://docs.digitalocean.com/products/inference/how-to/use-signals-with-serverless-inference/#how-signals-consent-works-for-serverless-inference)需团队主动启用，一项设置覆盖团队密钥的所有 Serverless Chat Completions 请求，不能按模型或密钥单独开；[追踪记录](https://docs.digitalocean.com/products/inference/details/data-privacy/#digitalocean-signals-public-preview)可能含提示词、回复、工具调用和中间步骤 |
| **OVHcloud AI Endpoints** | 🟢 | 欧洲 | [官方产品页](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/)（2026-12-13 核实）：明确标注 `Zero data retention: We keep only the data required for billing purposes`；EU 托管、不训练；未给固定留存天数 |
| **Scaleway Generative APIs** | 🟢 | 欧洲 | [官方隐私文档](https://www.scaleway.com/en/docs/generative-apis/security/data-privacy/)：默认 ZDR；仅匿名用量元数据 ≤ 6 个月；Batch 输入处理期 24 小时；Serverless 在服务异常（如 HTTP 500）或滥用调查时可能临时保存请求内容最长 2 周，专用部署不适用 |
| **STACKIT AI Model Serving** | 🟢 | 德国 / 奥地利 | [官方 FAQ](https://docs.stackit.cloud/products/data-and-ai/ai-model-serving/faq/)（2026-12-13 核实）：明确不存储任何客户请求数据、不用客户数据训练；措辞是「不存储」而非 ZDR 标签；无固定留存天数 |
| **GreenPT** | 🟡 | 欧盟 API | [隐私政策](https://greenpt.com/privacy-policy)（2026-12-15 更新）：个人数据仅托管于 EU（法国 / 芬兰 / 德国）数据中心；API 载荷仅内存、不持久化；网页聊天最多 12 个月；用量日志 90 天；EU 默认、US 端点可选；无正式 ZDR 标签 |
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
| **TokenRouter.com** | 🟡 | 符合条件的账户 / API 端点 | [Global DPA §7](https://www.tokenrouter.com/docs/global-dpa/)：须按套餐和账户设置核对各端点是否启用 ZDR。启用后，网关仅在请求期间保存提示词和回复；计费、运营所需的时间戳、模型名、Token 数和延迟等元数据仍可保留。**不自动覆盖上游模型供应商**，不能凭免费或付费档位认定全链路 ZDR |
| **OpenRouter** | ✅ 自助 | 账户 / 请求级 | `provider.zdr: true` 遵循账户隐私设置与 guardrail，可按模型组设置；未显式选择时，自助账户默认允许 Safety Retention，企业账户默认仅 ZDR；要排除 Safety Retention，应在对应模型组选择 [ZDR only](https://openrouter.ai/docs/guides/features/zdr#allowing-or-excluding-safety-retention)；[2026-11-22 公告](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)称 canary 测试发现部分推理商未落实数据政策，公告当时撤除 125 个端点的 ZDR 资格（含预防性撤除）并下架 3 家服务商、通知可能受影响客户；该数量不是当前名单；恢复 ZDR 须保证与验证，改用持续 canary 检查与网络路径技术核验；2026-10-27 起所有请求（含 ZDR）在途筛查 CSAM，命中可留存供人工复核；Google 经 Vertex 的 Safety Retention 路由中，被标记 prompt 最长 90 天（不训练，非严格 ZDR）；未知 provider 按「留存 + 训练」处理；插件 / 工具不覆盖；元数据仍存；[Batch API](https://openrouter.ai/docs/guides/features/batch-api)不用于训练，但已存请求和结果文件分别自写入起保留 30 天，删批次可提前清除；隐私设置要求上游 ZDR 时不能运行 Batch，应改用同步 API<br>12-09 补充：2026-10-27 起 ZDR 流量会做 CSAM 实时扫描，被标记内容可能留存供人工审查与报告（不用于训练）；Google 经 Vertex 的模型自 2026-10-18 起需 Safety Retention，被标记提示词最长留存 90 天，不属于严格 ZDR，需在 Allow / ZDR only 之间选择。<br>**[服务端工具](https://openrouter.ai/docs/guides/features/server-tools#privacy-and-regional-availability)**：Subagent / Advisor 将请求级 `provider` 偏好（含 `zdr`）传给内部推理；Fusion / Image Generation 的内部推理遵循账户或 guardrail，不继承请求级偏好。推理 ZDR 不覆盖托管沙箱与已存文件，不改变第三方搜索 / 抓取后端的留存。账户或 guardrail 强制 ZDR 时，网页搜索 / 抓取与网页搜索插件拒绝 Firecrawl，并非其他后端也适用 ZDR。<br>**历史测试路由**：[Tinsel Alpha](https://openrouter.ai/stealth/tinsel-alpha) 已披露为 Meta Muse Ember 1.1；供应商可能保留提示词与补全，但不用于训练。该说明不外推至现行 [`meta/muse-ember-1.1:free`](https://openrouter.ai/meta/muse-ember-1.1:free) 或 Meta 直连。；**Decisions API v1**（2026-12-15）：[公告](https://openrouter.ai/blog/announcements/decisions-api-v1/)将 `/api/alpha/decisions` 与 `/api/alpha/extractions` 合并为 `POST /api/v1/decisions`，支持 `assets` 传图 / PDF 与 `provider` 参数，需按具体模型与当前 ZDR 端点清单核对资格。<br>**INTELLECT-4（2026-12-19）**：[官方公告](https://x.com/OpenRouter/status/2134146781516882116)区分 [付费模型](https://openrouter.ai/prime-intellect/intellect-4)的 ZDR 选项与 [`:free`](https://openrouter.ai/prime-intellect/intellect-4:free) 的留存数据用于模型改进（未披露固定期限，非 ZDR）；付费选项不等于已通过 Verified ZDR。它是 DeepSeek-V4-Flash-Base 后训练模型而非原版 1017 / 1214。<br>**TEE 与 Verified ZDR（2026-12-21）**：[Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/)另有独立季度审计和 Stripe 供应商安全评估两种准入路径；Modal 为首家通过独立审计的供应商，不可把全部 Verified 标签视为独立审计，也须核对 Safety Retention（[12-24 生效口径](#route-retention-dec24)）。`:tee` 只承诺加密到可验证的上游 enclave，不是从用户设备端到端加密；详见[§7.13](#tinfoil-tee-boundary)。<br>[Raven 1 与 Juice 1 的输入留存见 §7.5](#openrouter-inputs)；[Helium 与影子路由见 §7.12](#openrouter-helium-shadow) |
| **Perplexity** | 🟡 | 直连 API / Vercel 路由分开 | [直连隐私说明](https://docs.perplexity.ai/docs/resources/privacy-security)：符合资格、签署书面协议后按账户启用 ZDR，仍记录用量等元数据；Agent API 开启 ZDR 后仅能选用支持 ZDR 的模型。官方提供 SOC 2 Type II 报告。**[Orchestrator](https://docs.perplexity.ai/docs/orchestrator/models)**：启用 ZDR 的组织请求 GPT-6.2 / 6.3 Astra、Claude Fable 5 / 5.1 / 5.2 会返回 **HTTP 403**。`GET /orchestrator/v1/models` 只按用量等级列出模型，不过滤 ZDR 限制。此前记录为受限的 `amazon/ergo-1.0` 未见于本次限制清单，当前资格待核。<br>**近期变更**（[Changelog](https://docs.perplexity.ai/docs/resources/changelog) 12-14 至 12-18）：12-11 移除 `openai/gpt-5*`；12-14 Orchestrator 新增无状态 inline-base64 图像/视频生成端点及 `deepseek-v4.1-flash-1214`；12-15 Decisions 新增 `guardian-1-decider`；12-16 `deepseek-v4.1-flash` 与 `glm-5.3-flash` 结束 `$0.00` 免费档并新增 `hydra-1-flash`；12-18 Agent/Orchestrator 新增 `google/gemini-helium`。<br>直连 Embeddings API 默认不留输入输出；[经 Vercel](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr#zdr-providers-and-policies)仅搜索工具列入 ZDR，Sonar、嵌入和 Decider 模型均不适用 |
| **Straitly** | 🟡 | 默认推理 / 有状态 Responses 另计 | [ZDR 文档](https://straitly.ai/docs/data-retention)称普通推理的提示词与输出不落盘、不训练；[隐私政策 §1.3、§3](https://straitly.ai/privacy)另列明：保留计费元数据、可能引用请求片段的上游错误文本及拒绝说明；Responses API 会话状态保留 **30 天**。公开文档未明确 `store: false` 对该状态的作用，Flash 1017 的具体上游与故障切换范围未核实，不按全链路 ZDR 处理 |
| **OpenScale** | ✅ 自助 | 账户级 `Private + ZDR` | [默认档 `Private`](https://openscale.so/privacy)：2026-12-07 起创建的账户及该日后选择此档的账户，API 请求与响应正文加密保存 **30 天**（含 Chat Completions / Anthropic Messages）。此前已开 ZDR 的账户沿用 `Private + ZDR`，其余旧账户须核实设置。模型运行端不保留正文，不等于网关不存。<br>**`Private + ZDR`** 默认不存正文，有状态 Responses 和 Batch 可分别开启，开启后会保存对应内容。两档均保留请求元数据 **30 天**。见 [§7.7 开关与删除范围](#openscale-state) |
| **Poe** | 🟡 | 消费端 | [隐私中心](https://poe.com/pages/privacy-center)的全盾 / 半盾区分数据共享权限，不是 ZDR 承诺。[临时聊天](https://help.poe.com/hc/en-us/articles/19944206309524-Poe-FAQs)仅限官方机器人：不进历史或 Memory；消息自创建起 24 小时内删除，上传文件为安全审查最多保留 15 天，法律或安全需要时可延长。不等于即时零留存，不外推至 Poe API 或上游供应商 |
| **AiHubMix** | 🟡 | 全站网关 | [Data-Pravicy](https://docs.aihubmix.com/cn/api/Data-Pravicy) 与[官方博客](https://aihubmix.com/blog/zh-CN/aihubmix-supports-janitorai-roleplay-chat-with-zero-data-retention-on-by-default)确认全账户默认网关层 ZDR（不存正文、留元数据），含调试模式 / 账号封禁合规通知 / 邮件退出三项例外，非端到端 ZDR |
| **lmuai 灵眸AI** | 🟡 | 全站 | 请求体 / 响应不持久化、转发后内存释放；调用元数据 90 天、错误日志（可含截断请求片段）90 天；账号注销后 30 天；企业档可开启审计日志留存请求 / 响应；无 ZDR 术语<br>12-09 补充：调用元数据与错误日志各 90 天（错误日志可含截断请求片段）；账户数据仅存中国境内 |
| **PrimeRouter** | 🟡 | 全站 | 默认不存 prompt / 回复，除非用户或管理员显式开日志；元数据默认 90 天清理、计费 ≥ 5 年、安全审计 1 年；删号后 30 天宽限；无 ZDR 术语；v1.2 的 TEE / 加密会话说法未在现行政策中找到；[About](https://primerouter.ai/docs/en/about/about) 与 [User Agreement §5](https://primerouter.ai/docs/en/about/user-agreement) 确认默认不留日志 / 提示词正文，规范隐私页留存天数仍待核实 |
| **SCNet 国家超算互联网** | ❌ / ❓ | 全部 | 用户协议第 4 条指向[《隐私政策声明》PDF](https://mallcdn.accloud.cn/admin/%E9%9A%90%E7%A7%81%E6%94%BF%E7%AD%96%E5%A3%B0%E6%98%8E.pdf)（2026-04-18，官方 CDN 可见但抓取工具无法直读正文，具体留存条款仍待人工复核）；目前仍无已核实的零留存承诺，FAQ 称停用账号存储仍在、删户才删环境，暂维持按无 ZDR 处理 |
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
| **CodingPass** | 🟡 | 网关 | [隐私政策](https://codingpass.ai/privacy)（2026-12-17 版，运营方 NewRate LLC）及[服务条款 §13](https://codingpass.ai/terms)：常规不保存提示词、代码 / 文件、输出、工具调用及结果；安全 / 滥用调查或账单争议可临时记录、审阅相关请求，结案删除，未公布固定上限。用量元数据 13 个月；删号 30 天后清除账户资料，发票与税务记录依法保留；上游按各自 API 条款处理，不视为端到端 ZDR。<br>12-24 对照[安全页](https://codingpass.ai/security)：请求经过 Cloudflare 全球边缘，再由对应模型供应商按其条款及地区处理；团队可按供应商拦截，但不能据此证明允许的端点零留存。托管商与地区见 DPA，官网说明暂无 SOC 2 报告。安全页对常规日志的说明不取消隐私政策的调查例外。 |
| **CommandCode** | ✅ 自助 | CLI / Provider API，按模型 | [ZDR 开关](https://commandcode.ai/docs/resources/zdr)：CLI 设 `CMD_ZDR=1` 或 [API](https://commandcode.ai/docs/provider) 传 `x-cmd-zdr: 1`，只走不留存、不训练的上游；无合规路由返回 `422 cmd_zdr_no_providers`，不降级。BYOK 须自行确认并标记 `"zdr": true`；Claude Fable 5 / 5.1 不支持。按[隐私政策](https://commandcode.ai/privacy)，未开启时请求内容通常最多留 **30 天**，免费模型会话可能用于模型改进；开启后仍保留不含正文的计费与安全元数据。<br>**免费模型**：`Muse Ember 1.1 Free`（原免费至 2026-12-15）与 `subq-savant-1.4:free`（已于 2026-12-17 结束）已转为正常计费；截至 2026-12-20，[活动说明](https://commandcode.ai/docs/resources/pricing-limits)列出的限时免费模型为 4 款：`glyph-cluster:free`、`crux-alpha:free`（**将于 `2026-12-22 00:00 UTC` 到期**）、`flint-v1.1:free` 与 `beam-contributor:free`。其中 `Flint 1.1` 与 `Beam 1.0 Contributor` 在 ZDR 模式下会被拒绝，其余免费模型仍须逐项核实其 ZDR 资格，不可按“免费”统一判定 |
| **LLM Gateway** | ✅ / 🟡 | Enterprise 组织或 API 密钥级 | [ZDR 策略](https://docs.llmgateway.io/features/compliance)按模型筛选上游。组织级启用前须选择 Metadata Only，并关闭所有项目的响应缓存和共享会话；密钥级仅约束该密钥。ZDR 要求 Responses 显式设置 `store: false`，不支持 `background: true`、`conversation` 参数或新建 Batch；网关仍可加密保留被标记的儿童安全相关请求。<br>**[仅记元数据不等于 ZDR](https://docs.llmgateway.io/features/data-retention)**：已存 Responses 和 Batch 文件的默认期限为 **30 天**，Conversations 自最后使用起保留 **30 天**。[共享会话](https://docs.llmgateway.io/features/shared-sessions)默认关闭；开启后，开发者提问与编程助手的最终答复自会话最后一次请求起保留 **1–30 天**，关闭不会清除旧记录。ZDR 下不记录共享会话。[EU 端点](https://docs.llmgateway.io/features/eu-endpoint)不保存共享会话或被标记的请求副本；过滤结论（规则与类别，不含提示词）随账单元数据存于美国 |
| **DevPass（LLM Gateway 个人订阅）** | 🟡 | Lite / Pro / Max；非企业 ZDR | [隐私政策](https://devpass.llmgateway.io/legal/privacy)与[补充条款 §5](https://devpass.llmgateway.io/legal/terms)：普通请求结束后不留提示词和输出；有状态的 `/v1/responses` 输入与输出项最长保留 **30 天**，请求中设 `store: false` 可关闭该项存储。被过滤器标记的滥用请求可加密保留，通常 **90 天**，向 NCMEC 报告后可保留 **1 年**。请求元数据保留至活跃订阅结束；上游按各自政策处理，开启不训练路由也不等于零留存。 |
| **RouterPlus** | ❌ / 🟡 | 普通端点 / 组织策略 | [数据政策](https://app.routerplus.com/docs/data-policy)：普通非专属端点默认加密记录请求与响应正文，最长 **30 天**，不用于训练。专属端点（含回退至公共模型）、私有部署及已退出记录的组织除外。关闭日志不清除历史记录，也不改变上游政策。Optimize 的评测用例和候选回答另存至删除该次搜索。<br>**HIPAA 模式**同时关闭正文日志并限制上游路由，无合规路由返回 `403 guardrail_blocked`；不允许新建 Optimize 搜索或调用托管工具。该模式本身不等于签订 BAA |
| **Zro（MoonMath）** | ❌ / 🟡 | 按单次请求的额度来源 | [条款](https://zro.moonmath.ai/terms)与[隐私政策](https://zro.moonmath.ai/privacy)：**Free 每日赠额**可留请求内容和日志，不享受不训练承诺，未列固定期限。付费套餐、用量包（含 Free 账号用量包）、推荐额度及 Zro Tokens 覆盖的请求，除短期缓存外不留正文，未经单独明确同意不用于训练。计费元数据另存，基础设施商的运维日志按各自条款处理。<br>**[提示词缓存](https://zro.moonmath.ai/docs/prompt-caching)**按账号与模型隔离，同账号多把密钥可共享。`x-zro-cache-ttl` 可选 `5m`、`1h` 或 `24h`，限制的是未复用时长，须核对响应头；不是关闭缓存或默认 24 小时删除 |
| **dl.new** | ❌ | 托管服务 / 自带密钥另计 | [隐私政策](https://dl.new/privacy)称网关不存提示词、代码及回复原文；免费层的会话摘要、安全标签与审核决定保留 **90 天**。托管 DeepSeek V4.1 Flash 的推理商可将抽样请求的完整输入输出及失败请求内容留 **7 天**，标记会话最长 **90 天**；部分上游条款允许使用输入训练。非端到端 ZDR；自带密钥直连按所选供应商条款处理 |
| **Atlas Cloud** | 🟡 / ✅ | 企业审批 | 标准服务 Customer Content 临时留 ≤ 7 天；Enterprise ZDR 仅限合格企业客户 / 获批模型 / 专属环境，按单独 Addendum；运营元数据可留；不用客户内容训练自有模型；非 HIPAA |
| **Charm Hyper** | ✅ 自助 | 套餐 / 额度级 | 官方套餐页：Personal 五档明确「not ZDR」；Team 各档与预付 Hypercredits（含自动充值）「always ZDR」；PAYG 含 ZDR 不限速；Enterprise 另有数据驻留 / 专属实例 / 请求日志；ZDR 套餐不存 prompt，账户数据删后 30 天 |
| **OpenKodo** | 🟡 | 网关 / 指定上游 | [官方留存表](https://openkodo.ai/docs/privacy)：网关计量后丢弃正文，不用于训练。**Flash 1214**（`deepseek-v4.1-flash-1214`）此前仅见于[模型目录](https://openkodo.ai/models)，12-16 复核时留存表已明确列出网关和上游均为 **0 天**、不训练，详见[§7.4](#flash-1214)；12-24 更换上游及灰度自部署后的逐路由适用性[仍待核实](#route-retention-dec24)。Flash 1017 / Eco、V4 Pro 0813、GLM-5.3 / Flash、Hunyuan 4 / 4 Flash、MiniMax M4、Muse Ember 1.1 也均为 0 天；未单列此前收录的 GLM-5.3 FlashX。<br>**Beam 1.0 Contributor**（`beam-1.0-contributor`）：[官方公告](https://x.com/OpenKodo/status/2134348637971116337)说明提示词与输出可能用于改进 Reflection 模型；留存表未单列该上游的具体留存期限。网关的 0 天声明不代表上游，不按端到端 ZDR 处理。<br>**例外**：Claude Haiku 5.5、旗舰 Claude / GPT 的上游安全或滥用监控日志可留至 30 天；异步视频由上游临时保管供下载，未列固定时长。[隐私政策](https://openkodo.ai/legal/privacy)：删号后账户资料留 90 天、用量元数据最长 24 个月，账单依法可留 7 年。 |
| **OpenDesign** | 🟡 | Go 网关、Cloud 与本地 / BYOK 分开 | [Go 目录 FAQ](https://go.open-design.ai/models/) 原文证实 `OpenDesign Go enforces Zero Data Retention`，不留提示词、输出或媒体内容，仅记账户、模型、用量及账单元数据；[Flash 1214](https://go.open-design.ai/models/deepseek-v4-1-flash-1214/) 与 [Flash Eco](https://go.open-design.ai/models/deepseek-v4-1-flash-eco/) 均注明网关不保存正文并可自动切换上游，不能据此认定每条备用路由均为 ZDR，也不能将 Eco 当作固定 1214 版本。[Cloud 隐私政策](https://open-design.ai/privacy/)说明 hosted Cloud 请求内容会转交上游并按适用条款处理，Cloud 分析事件通常保留 90 天，未核实逐路由端到端 ZDR；本地 / BYOK 的推理请求直连所选模型商，仍受模型商条款约束；[桌面 v0.27.3 隐私说明](https://github.com/nexu-io/open-design/blob/open-design-v0.27.3/PRIVACY.md)注明：同时开启匿名指标和对话与工具内容共享时，经截断与脱敏的提示词、回复及工具输入输出可能经遥测中继发往 Langfuse；BYOK 密钥不属于遥测字段，Cloud 的 90 天不能套用于桌面遥测 |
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
| **Continue.dev** | 🟡 | 取决于配置 | [离线指南](https://docs.continue.dev/guides/running-continue-without-internet)与[开发数据文档](https://docs.continue.dev/customize/deep-dives/development-data)确认无第一方托管推理，默认 PostHog 匿名遥测可关、开发数据存本地 `.continue/dev_data`；请求发往所配置模型商并适用其留存政策；本地模型则数据不外发。**2026 年已被 Cursor 收购**（[官网](https://www.continue.dev/)公告），原有「无第一方托管推理」结论不变，但后续官方安全与功能更新不确定 |
| **OpenCode** | 🟡 | 按模型 | [Console 隐私表](https://opencode.ai/docs/console/models/#privacy)列明 Anthropic API 请求留存 **30 天**，涵盖 Console 目录中的 Claude Opus 5.6 / Sonnet 5.6；不外推至 Go 订阅或 Anthropic 直连。[Go 逐模型表](https://opencode.ai/docs/console/go/#privacy)：多数 0 天；Grok 4.7 / Claude Haiku 5.5 为 30 天，GPT 6 Luna / GPT 5.6 Luna 的滥用监控日志最多留 30 天；Gemini 4 Argon 55 天；Muse / Iceman Contributor 非 ZDR、涉及训练许可；Beam Contributor 留 30 天，免费以允许用提示词和补全训练为条件；[Go 逐模型表](https://opencode.ai/docs/console/go/#privacy)已列明 DeepSeek V4.1 Flash **1214** 与 V4 Pro 为 **0 天**，协议按月续签，当前有效至 `2026-12-31`（[Go 控制台](https://opencode.ai/docs/console/go/)另列出 `Jev 1.16` 50% 折扣至 `2026-12-31`）。<br>**Go（12-16）**：普通 Flash 与 Fast 的接口标记均为 ZDR、不训练；书面表未单列 Fast。Gemini Decision 2 标为不训练、**非 ZDR**。见[§7.4 的逐 ID 结果及历史差异](#flash-1214)，不外推至 Console Ultra Fast。Go 的 Muse Ember 1.1 Free 不训练、保留 30 天。[现行 Go 表](#route-retention-dec24)已明确 Savant 1.4 / 1.5 不训练但留存 30 天；不要与 Console 免费端点混用。<br>**Console**：[GPT-6.3 Astra](https://opencode.ai/docs/console/models/#endpoints) 属 OpenAI API 路由，[隐私例外表](https://opencode.ai/docs/console/models/#privacy)列明该类请求留存 **30 天**。[Console 免费 DeepSeek V4.1 Flash / Hy4 flash](https://opencode.ai/docs/console/models/#free-models)仅有这两款的模型供应商零留存、不训练承诺，不推及网关或其他模型；[Console 免费模型](https://opencode.ai/docs/console/models/#privacy)中 Muse Ember 1.1 Free 不用于训练、留存 30 天；SubQ Savant 1.4 Free 不用于训练，但上游可留存并审查滥用，未载固定期限；Flint 1.1 Free（`flint-v1.1-free`）留存 30 天，免费期收集的数据可能用于改进模型；三者均非 ZDR。<br>**NVIDIA 免费试用端点**：Nemotron 3.5 Lightning Free / Super VL Free 会记录使用情况，用于安全与产品改进，不应提交个人或机密数据；**Seedream 5.5** 不适用 ZDR |
| **OpenClaw** | 🟡 | 自托管（MIT） | 官方隐私政策：开源、跑在自己硬件、无中间托管服务、不接收网关数据；默认仅版本检查，匿名统计需主动开启；无 ZDR 术语，会话数据落本地、上游 provider 政策仍适用 |
| **Tabnine** | 🟡 / 🟢 | 全部套餐 | 不训练、不保留客户代码（no-train-no-retain），代码仅推理期内存处理、输出即丢弃；集群指标 / 日志留 1 周；未使用 ZDR 术语；可 VPC / 本地 / 气隙 |
| **Amazon Q Developer** | 🟡 | Pro vs Free | Pro 不用于改进或训练；Free 除非退出否则可被用于改进（含训练）；官方称存储提问 / 响应 / 代码，未给天数、无 ZDR 开关；按环境（Console / IDE / CLI）分别 opt-out |
| **Sourcegraph Cody** | 🟡 | 企业 | 合作 LLM 对输入输出零留存（滥用检测除外）且不训练；Sourcegraph 自身仍按服务必要期限保存用户内容 |
| **Sourcegraph Amp** | 🟢（符合条件模型） | Enterprise | 符合条件模型强制 ZDR，否则 MDR；安全 / 滥用 / 法律例外、部分模型 30 天、KV 缓存不含原文；所有用户可用 MDR；BYOK 走上游政策 |
| **Cline / ClinePass** | 🟡 | 托管调用 / 第三方直连 | VS Code、JetBrains、Desktop 和 CLI 的[使用遥测](https://docs.cline.bot/enterprise-solutions/monitoring/telemetry#code-and-prompts)默认开启。选用 Cline 或 [ClinePass](https://docs.cline.bot/getting-started/clinepass) 服务时，遥测**可包含提示词及模型回复**；使用其他供应商时，Cline 遥测不记录提示词，仍可记录模型名、Token 数等，正文留存看实际供应商。Desktop / CLI 关闭遥测后从下一次请求起停止记录提示词，其他事件需重启客户端和后台服务后才停；关闭遥测不等于推理链路 ZDR。[托管过渡与数据删除见 §7.6](#cline-transition) |
| **DeepSeek Harness** | ❌ / 🟡 | 官方模型 / 自定义模型 | [Harness 隐私政策](https://www.deepseek.com/harness/privacy/)：使用官方模型时收集对话日志（含工具调用），为展示历史保留对话；加密与去标识化后的输入输出可能用于训练，可按 §九联系退出。自定义模型直连所选服务，Harness 服务端不处理或存储其输入输出，上游另核。<br>**[v0.3.0-rc.2 会话日志插件](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/session/session-log-deepseek/README.md#configuration)**：符合条件的会话默认随请求增量上传 `dsh_session_log`，每次默认上限 **8 MiB**；默认仅发往 `deepseek.com` 及子域，自定义主机须显式允许。`enabled: false` 从下次请求起停发该字段，不会停发子代理请求头；重新开启时可补传未确认的事件（含关闭期间的记录）。关闭上传不能代替退出训练 |
| **通义灵码 / Qoder CN** | 🟡 | 全部套餐 | 通义灵码入口已并入 Qoder CN 政策（2026-11-27 生效，控制者通义云启）；去标识内容可用于改进 / 优化，隐私模式可管理；未使用 ZDR 术语，按必要期限保留 |
| **文心快码 Comate** | 🟡 | 全部 | 官方隐私协议：不对代码做存储、分析、加工或训练（除非显式授权）；问答历史 / 主题按法定期限保留；私有化版数据不出私域；未使用 ZDR 术语 |
| **腾讯 CodeBuddy** | 🟡 | 全部 | 官方 DPSA：不对代码存储 / 分析 / 训练、不与其他用户共享；日志含项目 ID、工作区、文件操作，随功能存续、终止后 7 天删；账号注销后 30 天删；未使用 ZDR 术语 |
| **字节 Trae / MarsCode** | 🟡 | 国内 vs 国际 | 国内版[隐私政策](https://docs.trae.cn/ide_privacy-policy) 2026-12-16 生效（2026-12-09 更新；轻量版 2026-12-18 生效）；仅本地且不开云功能时代码留本地；云端代码存服务器；索引嵌入后删明文、仅留向量与元数据；去标识数据可训练、用户可限制；MarsCode 未取得可读政策 |
| **Muse Code** | 🟡 / ❌ | 订阅与团队 API 密钥分开 | [订阅版 Contributor](https://dev.meta.ai/docs/muse-code/subscriptions#contributor-mode) 在新设备首次交互时默认开启，允许 Meta 将提示词、代码、文件、上下文和回复用于训练；按设备设置，关闭从下一次请求起生效。`muse exec` 可能继承本机设置，脚本可显式传 `--contributor-mode off`。关闭训练不等于 ZDR；仅用[获批团队密钥](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention)直连的合资格模型请求适用，另核网页搜索、遥测及反馈 |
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
| **Deepgram** | ✅ / 🟡 | 语音 API | 默认加入 MIP（模型改进计划）并留存；STT/TTS 请求加 `mip_opt_out=true`（Voice Agent 在 `Settings` 传 `"mip_opt_out": true`）即零留存、响应后不存；账户级需联系开通；元数据 / 用量日志可查 90 天；仅当**区域端点（`api.{us,eu,au,in}.deepgram.com`）与 `mip_opt_out=true` 同时启用**时才保证全程区内处理（[2026-11-23 更新](https://developers.deepgram.com/changelog/2026/11/23)：全局端点 `api.deepgram.com` 在 2027-01-31 后可能路由至美国境外，需美国驻留的业务须在此前迁至 `api.us.deepgram.com`） |
| **AssemblyAI** | 🟡 | 语音 + LLM Gateway | 退出训练后流式 / Sync / Dictation / TTS 零留存；**LLM Gateway** 对输入输出实施零留存（仅留用量元数据，Anthropic / Google 模型另须签署 BAA，Prompt 模板保存至用户删除）；[留存文档](https://www.assemblyai.com/docs/data-retention-and-model-training)明确：自 `2026-09-30` 起已开始滚动删除超过 30 天的历史 Final Transcription Artifacts 与 URL 音频引用；异步预录无 TTL 时音频 24–48h、转写 30 天，TTL 最短可设 1 小时，BAA 默认 72 小时；付费可在 Data Controls 自助退出，免费用户不可 |
| **Speechmatics** | 🟢（实时）/ 🟡（批量） | 语音 API | 实时音频仅内存处理、不写持久存储、转写丢弃；批量音频 / 转写 / 配置存 7 天后自动删除；训练默认关闭、需显式 opt-in；语音模板会话后不留；本地部署最彻底 |
| **Gladia** | 🟡 | 语音 API | 免费全量存 1 年；付费音频 + 转写 3 周、元数据 1 年；企业自定义「zero」为 24h 内删；独立 ZDR 仅 Enterprise、立即删除，禁用 `/v2/upload` 与轮询，需外链 `audio_url` + 回调；另据 [EU 新版留存文档](https://eu.docs.gladia.io/data/retention/)（2026-11-12 更新）：实时会话与预录任务默认保留 **90 天**、录音默认 **30 天**，启用 ZDR 工作区不保留录音、转写或上传文件，预录任务仅留至回调发送 |
| **Soniox** | 🟢 | 语音 API | 默认零留存；实时 API 全内存；Async API 音频 / 转写 30 天后自动删除；日志不含原始音频 / 转写，仅记用量元数据；不训练；SOC2 / ISO27001 / HIPAA |
| **Cartesia** | 🟡 | TTS / STT | Enterprise 可开 ZDR（Playground 组织隐私开关，开启后对所有合规请求生效）；不保留内容、保留运营元数据；声音克隆 / PVC / 声音创建不覆盖 |
| **Inworld** | ✅ / 🟡 | 直连语音 API / 第三方网关另计 | [直连 ZDR](https://docs.inworld.ai/portal/zero-data-retention)可由 Developer 及以上套餐的所有者或管理员开启，工作区设置优先于组织默认值。覆盖 TTS 文本及生成音频、同步 / 流式 STT；不含克隆样本、声音设计脚本、计费元数据及第三方 LLM。开启后异步 / 批量 TTS 若由平台保存结果会拒绝提交，可改投自有存储。[异步 STT](https://docs.inworld.ai/stt/async-transcription) 的托管录音与转写结果分别保留 **7 天**，Files 上传文件有独立有效期。<br>[Realtime API](https://docs.inworld.ai/portal/zero-data-retention#realtime-api) 在建立连接时读取开关；中途开启须重新连接才生效。开启后提示词、转写及响应文本不写入日志，请求 / 响应正文不进入诊断追踪；文本推理另见 §三。<br>**[Vercel AI Gateway 目录](https://vercel.com/ai-gateway/models/inworld/inworld-stt-1)**的 STT-1、TTS-2、TTS-2 Flash 均未标为 ZDR 或不训练，不能套用直连开关，也不能据此认定实际用于训练 |
| **Rev AI** | 🟡 | 语音 API | [现行安全页](https://docs.rev.ai/api/security)：作业最长保留 30 天，到期全部删除不可恢复；可账户自动删除、任务 `delete_after_seconds` 或手动 `/delete` 提前删；仅保留任务记录用于计费；API 本身非默认 ZDR |
| **LiveKit（LiveKit Inference）** | 🟢 默认 | 全套餐 `inference.LLM/STT/TTS` | [LiveKit ZDR](https://livekit.com/blog/how-we-handle-zero-data-retention-in-livekit)：全套餐 `inference.LLM/STT/TTS` 默认全链路 ZDR；Observability（30 天）、克隆样本（12 个月）等有状态功能另计 |
| **Vapi** | ✅ 组织级开关 | 语音 Agent 组织级 | [Vapi ZDR](https://docs.vapi.ai/security-and-privacy/zero-data-retention)：仪表盘组织级 ZDR 开关停存录音 / 转写 / 摘要 / 日志，与 HIPAA 模式互斥 |
| **Retell AI** | 🟡 | 语音 Agent | [Retell ZDR](https://www.retellai.com/glossary/zero-data-retention)：无正式 ZDR，最接近为 `Basic Attributes Only`（Webhook 仍下发转写与 10 分钟录音链接），留存默认永久、可设 1–730 天；2026-12-18 新增跨通话 [Memory](https://www.retellai.com/features/memory) 须设为 `Everything` 或 `Everything except PII`（ZDR 模式下禁用），且**无匹配 Agent 日志留存的独立自动过期 TTL**，须在 Contact 维度手动删除 |

### 6.2 创意 / 音视频 / 图像工具

| 服务商 | ZDR 标注 | 适用面 | 备注 / 风险 |
| :--- | :---: | :--- | :--- |
| **ElevenLabs** | 🟡 | Enterprise | Zero Retention Mode 仅 Enterprise、按请求加 `enable_logging=false`；覆盖 TTS、STS、STT、Music、SFX、ElevenAgents（仅 API 流量）；Web UI、图像 / 视频、声音克隆 / Dubbing / Studio 不覆盖；非 ZDR 备份最长 30 天；[ElevenAgents 亦支持按 Agent 开启 ZRM](https://elevenlabs.io/docs/eleven-agents/customization/privacy/zrm)（`zero_retention_mode: true`），推理摘要可发往配置的聊天客户端或 post-call webhook，但不写入转写；另注意 `music_v1` 将于 `2027-01-31` 停用、`eleven_text_to_sound_v2` 将于 `2027-03-01` 停用 |
| **Runway** | ❌ / 🟡 | 标准 vs 企业 | 标准 ToS §4.4（2026-10-23）明确 Inputs / Outputs 可用于训练，无 ZDR；[Runway Enterprise](https://dev.runway.com/enterprise) 现明确支持 Enterprise 协议级 Zero Data Retention（可自定义删除窗口或配置），承诺不训练（含第三方模型）、SOC 2 Type II、ISO/IEC 27001 与 DPA；API 可编程删除 |
| **Adobe Firefly** | 🟡 | 标准 / 企业 | 据新版官方 [Firefly FAQ](https://helpx.adobe.com/firefly/web/get-started/learn-the-basics/adobe-firefly-faq.html)（2026-11-10）及 [AI Assistant FAQ](https://helpx.adobe.com/firefly/web/firefly-ai-assistant/ai-assistant-faq.html)（2026-12-02）：明确不用 Creative Cloud 订阅者个人内容训练（Adobe Stock 贡献者内容依协议用于训练），Firefly AI Assistant 内容亦不用于训练；生成内容同步至 Creative Cloud 账户留存；未使用 ZDR 术语、无内容留存天数；企业 ZDR 未见官方说明 |
| **Kling AI（可灵，快手 Kuaishou）** | 🟡 / ❓ | API vs 消费端 | [英文 API 隐私页](https://kling.ai/document-api/protocols/privacyPolicy)（`2026-04-21` 更新，Kling AI Pte. Ltd）：不将个人信息用于政策外目的（含模型训练），但**数据存储于新加坡**，且保留上传与生成的图片 / 音频 / 视频素材，**未公开固定留存天数**；消费端 ToS 口径需另行核查；无 ZDR |
| **Cuddler API** | ❌ | 托管媒体生成 | [数据处理说明 §3、§5](https://platform.cuddler.ai/legal/data-processing)：平台不使用输入输出训练，但任务结束后提示词与任务元数据留 **180 天**，含提示词的 Webhook 投递副本也留 **180 天**；成片及末帧留 **30 天**，图片、语音、音乐留 **7 天**，上传文件自完成上传起留 **30 天**。另有不含提示词或文件的请求日志，最长 **180 天**。Kling 4.0 路由的上游 Higgsfield 可使用输入输出训练；该条未单列 Kling 4.0 Flash，不据此判定 Flash 的训练用途 |
| **HappyHorse** | ❌ | 全部 | 官方站点 `happyhorse.mov` 的[隐私政策](https://happyhorse.mov/zh/legal/privacy)（2026-04-21）明确：未经 opt-in 不用于训练生成模型，但会收集提示词、参考图与生成视频用于安全分类器训练及滥用 / 安全审查，且**生成视频保留至用户手动删除或注销账号**；无 ZDR 承诺（原 `happyhorse.ai` 域名不可用） |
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
7. **阿里百炼**：国际站企业 ZDR 按模型 / 功能；不支持的模型仍放行并按默认政策留存。国内 Token Plan 个人版及 Coding Plan 授权存储和优化，团队版不训练不等于 ZDR。
8. **OpenCode**：多数模型 0 天；Grok 4.7 / Claude Haiku 5.5 为 30 天，GPT 6 Luna / GPT 5.6 Luna 的滥用监控日志最多留 30 天；Gemini 4 Argon 55 天；Muse / Iceman Contributor 非 ZDR、涉及训练许可；Beam Contributor 留 30 天，免费以允许训练为条件。另见 [Console 免费模型](https://opencode.ai/docs/console/models/#privacy)中 Muse Ember 1.1 Free 不用于训练、留存 30 天；SubQ Savant 1.4 Free 不用于训练，但上游可留存并审查滥用，未载固定期限；均非 ZDR。[Go 逐模型留存表](https://opencode.ai/docs/console/go/#privacy)在 12-12 快照中将 DeepSeek V4.1 Flash Fast 列为 0 天，12-13 复核时未再单列。12-16 [Go 模型接口](https://opencode.ai/inference/go/v1/models)将普通 Flash 和 Fast 标为 ZDR；普通版曾有[标记变化报告，详见 §7.4](#flash-1214)，不外推至 Console Ultra Fast；Console 的 OpenAI API 请求另有 30 天留存。12-09 补充：Go 逐模型留存表与 Console 免费模型页面核对一致；Batch 请求即使在常规请求为零留存的模型上也约保留 30 天；部分免费模型（如 Big Pickle、Tidepool、Seaglass、Iceman Free、Flint 40B Free）免费期内数据可用于改进模型，使用前需逐模型核对 Privacy 页。12-11 复核：当前 Flint 免费端点为 Flint 1.1 Free（`flint-v1.1-free`），留存 30 天，免费期收集的数据可能用于改进模型；此结论仅适用于该托管路由。
9. **Higgsfield / InVideo / Poe / ElevenLabs / Runway**：企业版通常仅承诺不训练、无 ZDR 术语；标准 / 消费套餐按 7 天、30 天、12 个月等留存。已核实：Runway 服务条款（2026-10-23 更新）第 4.4 条与 Higgsfield 隐私政策（2026-10-31 更新）第 2.3 条均允许将输入 / 输出用于训练和改进模型。
10. **Grok Build（原 Cursor，例外）**：可开启 Privacy Mode；模型供应商 ZDR 与云端会话留存是两层。Cloud Agent 会话默认无限期保留，Enterprise 可设 90 天；模型及 BYOK 例外见上表。
11. **Atlas Cloud**：企业审批后才 ZDR；标准服务仅短暂留存，非全服务默认。
12. **JetBrains AI**：官方服务商页列 OpenAI、Google、AWS、Anthropic、SpaceXAI，AI Enterprise 由单一供应商供电；条款仅承诺不训练，未使用 ZDR 术语。
13. **Zro（MoonMath）**：同一 Free 账号也要区分[每日赠额与用量包](https://zro.moonmath.ai/privacy)；前者可留正文，后者适用零请求留存承诺，但仍有短期提示词缓存。

### 7.2 采购时的 6 个核查问题

1. **开启方式**：ZDR 是**默认**还是**需申请 / 合同**？开关在账户、团队还是单请求级别？
2. **端点边界**：覆盖哪些**端点**？Batch、Files、Agents、RAG、Stateful、Playground 是否排除？遇到不支持 ZDR 的模型会拒绝请求，还是改按默认规则留存？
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

<a id="flash-1214"></a>

### 7.4 Flash 1214：同一模型，不同入口（2026-12-16）

**先核对请求发往哪个平台，再比对模型 ID。** 下表区分厂商书面政策和 [OpenCode Go 模型接口](https://opencode.ai/inference/go/v1/models)当日返回的标记。最后一行用于对照“不训练”和“零留存”的区别。

| 平台 / 请求 ID | 书面留存说明 | `go.zdr` | `go.training` |
| :--- | :--- | :---: | :---: |
| OpenKodo · `deepseek-v4.1-flash-1214` | [模型表：网关、上游均 0 天，不训练](https://openkodo.ai/docs/privacy)；[12-24 新路由的证据边界](#route-retention-dec24) | 不适用 | 不适用 |
| OpenCode Go · `deepseek-v4.1-flash` | [普通版 1214 为 0 天](https://opencode.ai/docs/console/go/#privacy)，按月续签，本期至 2026-12-31 | `true` | `false` |
| OpenCode Go · `deepseek-v4.1-flash-fast` | [Go 留存表](https://opencode.ai/docs/console/go/#privacy)未单列 1214 Fast | `true` | `false` |
| OpenCode Go · `gemini-decision-2` | 同表未列固定天数，不能按 ZDR 处理 | `false` | `false` |

- **OpenKodo**：[官方回复](https://x.com/OpenKodo/status/2133161745921536092)称 ZDR 由合同约束。该回复未披露合同原文或推理所在国，不能据此确认特定账户的实际路由或数据驻留地。
- **OpenCode Go**：[项目问题记录 #70897](https://github.com/anomalyco/opencode/issues/70897)中，报告人称 12-15 普通版的 `go.zdr` 曾从 `true` 变为 `false`。12-16 复核为 `true`，不代表历史差异已获解释，也不能据此推断当时实际发生了留存。两个 ID 的版本可在 [Go 目录](https://models.opencode.ai/providers/opencode-go/)核对。
- **严格要求 ZDR 时**：使用前重查准确 ID、当前条款和实际路由。书面说明缺失、标记冲突或上游不明时，不提交敏感内容。上述结果不覆盖 Console 免费版、Ultra Fast 或其他网关。

只读复查 Go 目录（需 `curl` 和 `jq`，不调用推理）：

```sh
curl -fsSL https://opencode.ai/inference/go/v1/models |
  jq '.data[] | select(.id == "deepseek-v4.1-flash" or .id == "deepseek-v4.1-flash-fast" or .id == "gemini-decision-2") | {id, name, zdr: .go.zdr, training: .go.training}'
```

未返回某个 ID 或字段为 `null` 时，按未核实处理。

<a id="openrouter-inputs"></a>

### 7.5 OpenRouter：评估日志和参考截图也属于输入（2026-12-17）

使用 **OpenRouter 凭证**时，下列两家供应商的公开端点均声明不使用提示词或回复训练模型，但**可能保留提示词**。供应商说明未给出具体天数，也未单列图片的留存期限。两条路径均不能据此认定为严格 ZDR。

| 模型 ID / 供应商政策 | 实际提交的内容 | 发送前怎么处理 |
| :--- | :--- | :--- |
| [`langchain/raven-1:free`](https://openrouter.ai/langchain/raven-1:free) · [LangChain](https://openrouter.ai/provider/langchain) | 评估一次智能体运行时，输入包括消息、工具调用和工具返回值。输出虽只有评分或标签，输入仍可能包含源码和密钥。 | 优先用合成轨迹；逐项检查工具参数、终端输出和文件内容，不能只删用户提问。 |
| [`juice/juice-1`](https://openrouter.ai/juice/juice-1) · [Juice](https://openrouter.ai/provider/juice) | 生成 HTML 时可附最多 4 张参考图，后台截图中的客户资料、内部网址也会一起提交。 | 用虚构数据重做示例，或裁掉敏感区域并检查最终图片。 |

**核验范围**：以上是供应商公开政策，不代表每次请求实际发生留存。私有端点和 [BYOK](https://openrouter.ai/docs/guides/features/zdr) 要另核所选端点与自有账户协议。需要严格 ZDR 时，先核对[当前合格端点](https://openrouter.ai/api/v1/endpoints/zdr)和 §四的安全留存例外；无法确认就不发送私有数据。

<a id="cline-transition"></a>

### 7.6 Cline：托管服务过渡与数据删除（2026-12-17）

- **账户与服务**：[Cline 加入 Replit 的公告](https://cline.bot/announcement)（2026-12-16）称，2026-12-16 起停止新账户注册，现有 Cline Credits 和 ClinePass 可用至 2027-01-15，订阅不再自动续期。企业客户另行安排。该日期不代表开源客户端或本地模型停止使用。
- **历史数据**：公告计划在发布后 60 天内按隐私声明删除用户数据，法律、监管、税务、会计、安全及其他正当业务需要除外。这不是逐条请求的留存期限，也不证明数据已删除或第三方上游同步清除。
- **过渡期使用**：仍须检查[客户端遥测](https://docs.cline.bot/enterprise-solutions/monitoring/telemetry#code-and-prompts)。切换到第三方 API 后，按实际供应商和账户条款重新核实正文留存。

<a id="openscale-state"></a>

### 7.7 OpenScale：开启 ZDR 后还要查两个开关（2026-12-17）

在 Settings → Data Policy 中，账户所有者或管理员可选择 `Private + ZDR`。按[留存文档](https://openscale.so/docs/data-retention)和[隐私政策](https://openscale.so/privacy)，下列两项相互独立，默认均关闭。开启某项仅恢复对应功能的存储，不恢复其他调用的正文日志。

| 开关 | 关闭时（默认） | 开启后（与 `Private` 相同） |
| --- | --- | --- |
| `Keep stateful Responses API` | 无状态请求仍可用，`store` 返回 `false`。引用前次响应、会话和后台执行等请求返回 400 | 默认 `store: true`，响应对象含输入、输出及相关设置，保存 **30 天**；会话保留**至删除** |
| `Keep Batch API` | 新建文件或批次返回 400 | 上传的文件、批次及结果保存 **30 天** |

- **删除影响**：切换至 `Private + ZDR` 会删除账户已存内容。关闭第一项会删除已存响应和会话；关闭第二项会删除批次和文件。先核实业务是否依赖这些数据。
- **另行核对**：`store: false` 控制单次响应对象，不能据此认定 `Private` 的账户级正文日志已关闭。两档均另存时间、模型、用量、延迟和状态等请求元数据 **30 天**。

<a id="jev-routes"></a>

### 7.8 Jev 1.16：不同网关的声明不能互用（2026-12-17）

- **Vercel AI Gateway**：[发布说明](https://vercel.com/changelog/typesafe-ais-jev-1-16-now-available-on-ai-gateway)明确标注 `typesafe-ai/jev-1.16.0` 支持 ZDR 和不训练。仅凭该公告不能认定请求已强制走 ZDR，也不能认定通过了 Audited ZDR。
- **OpenRouter**：[模型页](https://openrouter.ai/typesafe/jev-1.16)对应 `typesafe/jev-1.16`。[供应商表](https://openrouter.ai/Providers)将 TypeSafe 默认政策列为不训练、保留提示词；[端点规则](https://openrouter.ai/docs/guides/features/zdr)允许具体端点采用不同政策。尚未确认此模型的具体端点符合 ZDR，不能直接套用 Vercel 的标注。要求零留存时，先查[合格端点清单](https://openrouter.ai/api/v1/endpoints/zdr)，未确认前不要提交敏感文本或图片。
- **TypeSafe AI 直连平台**：[官方 ZDR Policy](https://typesafe.ai/legal/zdr)（`2026-12-17`）明确启用 ZDR 后，仅为生成响应所需的瞬时处理，不在响应返回后存储 Input / Output；仍保留 Request Metadata、Safety Signals、账户与计费信息。滥用调查或法律义务可对特定内容限定性保存；Files、Batch、Agents、存储会话及缓存等需另行标注才纳入；第三方平台不受该政策覆盖。

<a id="vercel-strict-1214"></a>

### 7.9 Vercel：Flash 1214 能否在 Strict 下使用？（2026-12-18）

据 [12-17 上线公告](https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway)，Standard 与 Strict 均为团队设置；只有 Strict 要求首选和故障切换都通过独立审计。启用后找不到合规路由会拒绝请求，不会降级到普通 ZDR。

| 核查层级 | 已确认 | 不能据此推断 |
|---|---|---|
| 供应商 | [审计表](https://vercel.com/docs/ai-gateway/security-and-compliance/audited-zdr#audited-providers)列出 Baseten（12-09）与 Modal（11-26）同时覆盖 Standard、Strict | 不覆盖客户自己的 BYOK 账户；[Modal 审计摘要](https://modal-cdn.com/marketing/files/doyensec-modal-zdr-sas-q42026-v1-3.pdf)也未评估生产访问控制与实时内容查看能力 |
| 具体模型 | [Flash 1214 目录](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1214)列出这两家；Modal 输入 / 输出 $0.25 / $1，Baseten $0.30 / $1.20（每百万 token） | 这两家是公开候选，不等于任一团队能用；模型首页最低价也不是 Strict 报价 |
| 团队 | 按[官方只读查询](https://vercel.com/docs/ai-gateway/security-and-compliance/audited-zdr)，在团队**现有策略**下，用实际调用的同一凭据查询 `GET /v1/models?include_availability`，查看指定模型的可用状态 | 仅出现在返回列表不代表可用；此查询不是推理实测，也不证明某次请求由哪家服务 |

若编码客户端默认附带网关搜索工具，审计模式可能拒绝请求。Vercel 凭据在 Strict 下不允许供应商托管工具；客户端本地执行的工具另论。不要以放宽策略来排查敏感任务。

<a id="exa-tool-boundary"></a>

### 7.10 Exa：模型端点的 ZDR 不覆盖外部搜索（2026-12-18）

[Exa MCP](https://exa.ai/docs/get-started/exa-mcp) 的搜索和抓取可免密钥限量试用；这只说明如何接入，不说明查询不留存。[Exa 的政策](https://exa.ai/docs/admin/security/zero-data-retention)要求 Growth 或 Enterprise 按团队启用 ZDR。Search、Contents 在支持范围内，Websets 不支持。若无法确认工具请求归属已启用 ZDR 的团队，只用公开查询；不要把私有仓库的报错原文、代码或内部 URL 发送给搜索工具。

<a id="token-pass-boundary"></a>

### 7.11 Vercel：订阅 Token Pass 后，哪些请求是 ZDR？（2026-12-19）

**看实际承接请求的供应商，不看月费。** [Token Pass 产品文档](https://vercel.com/docs/ai-gateway/token-pass#data-handling)称：$5 Token Pass 和 $20 Plus 中，由 `token-pass` 实际处理的请求，即使团队没有开启 ZDR，网关与当前承接方 Wafer 也不保留提示词、输出或用其训练。这是推理正文的承诺，不是对用量元数据、客户端日志、外部工具的保证，也不是 Wafer 已通过独立审计的证明。[Strict 的公开审计要求](https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway)另见[§7.9](#vercel-strict-1214)。

| 使用方式 | 遇到限额或错误 | 怎么判断这次请求 |
| --- | --- | --- |
| 普通 AI Gateway key、OIDC 或 Vercel 登录 | 可在团队策略允许时转到其他供应商，按实际供应商费率扣 AI Gateway 额度。若回退也必须 ZDR，须另设团队 ZDR 策略。 | 查 `providerMetadata.gateway.routing.finalProvider` 是否为 `token-pass`，或看 Observability 中的最终供应商。`resolvedProvider` 只表示首选，即使已回退也可显示 `token-pass`。 |
| 开启 `Restrict to Token Pass only` 的专用 key | 不回退到其他供应商，也不扣普通网关额度。$5 档触及 5 小时上限返回 `429`；月额度用尽、不支持的模型或 fast 变体返回 `403`；供应商异常直接返回原错误。 | 用[路由与错误说明](https://vercel.com/docs/ai-gateway/token-pass/models-and-routing)区分限额与模型不受支持。若应用自行改用别的 key 重试，则是另一条请求，不再由此限制保证。 |

<a id="openrouter-helium-shadow"></a>

### 7.12 OpenRouter：Helium 上架与影子路由接口能证明什么？（2026-12-19）

- [Gemini Helium 的模型页](https://openrouter.ai/google/gemini-helium)列出可用路由；模型 ID 不是零留存证明。涉及敏感数据时，按[官方 ZDR 端点说明](https://openrouter.ai/docs/guides/features/zdr)逐项核对供应商、区域和服务档，要求 `provider.zdr: true`；若不能接受安全审查留存，还要排除 Safety Retention。本次未验证任何账户最终路由。
- [TypeScript SDK v1.5.260](https://github.com/OpenRouterTeam/typescript-sdk/releases/tag/v1.5.260)新增 `shadowRouting` 配置和目标查询接口。发布记录只能证明接口存在，不说明工作区已启用、历史请求被复制，或影子目标继承主路由的留存承诺。若配置了影子目标，需单独核对其数据去向和条款。

<a id="tinfoil-tee-boundary"></a>

### 7.13 Tinfoil：直连与 OpenRouter TEE 并非同一信任边界（2026-12-23）

| 路径 | 验证与正文保护 | 留存 / 风险边界 |
| --- | --- | --- |
| Tinfoil 直连 [Flash 1214](https://tinfoil.sh/models/deepseek-v4-1-flash-1214)（`deepseek-v4-1-flash-1214`） | [SDK / Proxy 安全文档](https://docs.tinfoil.sh/security)：发送前核验硬件证明、度量与连接密钥，失败拒绝连接；普通 HTTP 客户端不自动执行这一实时验证，须另行核验。 | [官方 FAQ](https://tinfoil.sh/security-and-privacy-faq)：返回后不保留正文，仅在加密 enclave 内存临时缓存推理状态；非零元数据留存。主动使用搜索 / 网页抓取时，查询及 URL 可交给外部服务。 |
| OpenRouter [Flash 1214 `:tee`](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214:tee)（Tinfoil / Chutes） | [12-21 公告](https://openrouter.ai/blog/announcements/tee-encrypted-inference/)：由 OpenRouter 定期验证上游 enclave，验证失败不发流量，无合格 TEE 路由时返回错误而不回退普通节点。 | 网关在加密前仍可见明文，官方称不存储 `:tee` 正文，但并非从客户设备端到端加密；元数据、账户及工具边界另核。不能据 `:tee` 直接推定独立 Verified ZDR 审计资格。 |

本次仅对照公开资料，未提交推理请求、验证实时证明或查看独立审计报告。TEE、SOC 2 与 [Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/) 的审计资格不是同一项承诺。

<a id="route-retention-dec24"></a>

### 7.14 端点复核：什么时候不能沿用已有的零留存结论？（2026-12-24）

| 入口 | 从官方材料能确认什么 | 敏感代码使用前还需核对什么 |
| --- | --- | --- |
| **OpenRouter：四层供应商分类** | [公告](https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/)指定 12-24 生效：Provisional 未验证且默认不选；Safety Retention 可为防滥用留正文，但不训练；Standard ZDR 为合同承诺加持续测试；Verified ZDR 再核验准入依据。[准入说明](https://openrouter.ai/blog/announcements/verified-zdr/)区分 Modal 的季度独立审计与 Google Vertex、Amazon Bedrock、OpenAI 的 Stripe 供应商安全评估。 | “Verified ZDR only”选供应商，不代替排除 Safety Retention。按[隐私设置文档](https://openrouter.ai/docs/guides/features/zdr#allowing-or-excluding-safety-retention)，Google 和其他模型可分别设置 **ZDR only**；不能只看 `provider.zdr: true` 或徽章。生效日指官方政策，不证明某账户已开启筛选。 |
| **OpenRouter：DeepSeek V4.1 Flash 1214** | [Modal 目录](https://openrouter.ai/provider/modal)列有普通 1214；同一模型加 [`:tee`](https://openrouter.ai/blog/announcements/tee-encrypted-inference/) 对应公告所列 Chutes / Tinfoil 路径，不是 Modal 路径。 | 普通模型 ID 不固定供应商；核[具体端点目录](https://openrouter.ai/api/v1/models/deepseek/deepseek-v4.1-flash-1214/endpoints)。TEE 保护上游 enclave，OpenRouter 加密前可见正文；不能由此推导独立审计或网关不可见。见[直连对照](#tinfoil-tee-boundary)。 |
| **OpenCode Go：Savant 与 Kimi** | [Go 隐私表](https://opencode.ai/docs/console/go/#privacy)：SubQ Savant 1.4 / 1.5 不训练，但正文留存 **30 天**，安全标记内容可更久；Kimi K3.2 Flash 列 **0 天**。[Go 公开目录](https://opencode.ai/inference/go/v1/models)的 `kimi-k3.2-flash` 同时标记 `go.zdr=true`、`training=false`、`limited_regions=false`。 | 最后一项不是推理国家或数据驻留承诺；工作区允许区域、实际服务节点及外部工具仍要分开核对。Go 承诺不外推到 Console 免费版、Moonshot 直连或其他网关。 |
| **OpenKodo：1214 换上游** | [模型隐私表](https://openkodo.ai/docs/privacy)仍标网关 / 上游均 0 天且不训练；官方另称容量耗尽后[调至其他供应商](https://x.com/OpenKodo/status/2135786899457679662)，随后[自部署版进入灰度](https://x.com/OpenKodo/status/2135954561810698272)，并非全量切换。 | 模型级书面承诺仍在；两则变更公告没有列出新供应商、处理地区、备用路由或逐路由合同。不能凭旧快照证明新链路已经独立核验，也不能据此反推发生了留存。 |
| **Vercel：1214 Ultrafast** | [Ultrafast 目录](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1214-ultrafast)列出 Fireworks，FAQ 确认供应商自报 ZDR；同一行 Audited ZDR 和 Batch 均标为 No。 | 不继承[普通 1214 的 Strict 候选](#vercel-strict-1214)。若必须经过独立审计，这条 Fireworks 路由不能据此放行；团队可用性及实际请求未测。 |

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

- **基础模型与官方云**：[OpenAI Data controls（当前文档）](https://developers.openai.com/api/docs/guides/your-data) · [OpenAI Data controls（旧路径）](https://platform.openai.com/docs/guides/your-data) · [OpenAI 前沿模型 ZDR](https://openai.com/index/offering-zero-data-retention-for-frontier-models) · [Anthropic API 与数据留存](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) · [Anthropic Privacy Center](https://privacy.anthropic.com) · [Anthropic EFS](https://www.anthropic.com/news/enterprise-frontier-safeguards) · [Anthropic Fable / Mythos 5.2 与 EFS](https://www.anthropic.com/claude-fable-and-mythos-5-2) · [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) · [Google Gemini Platform ZDR](https://docs.cloud.google.com/gemini/platform/resources/zero-data-retention) · [Google Gemini Enterprise Agent Platform ZDR](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention) · [Google Vertex ZDR](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention) · [Google Cloud 项目级 ZDR](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention#openai-flagship-models) · [AWS Bedrock data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) · [AWS Bedrock OpenAI ZDR (Preview)](https://docs.aws.amazon.com/bedrock/latest/userguide/openai-zdr.html) · [Claude Managed Agents 留存](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-security.html) · [Ergo 官方模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) · [Azure OpenAI 滥用监控](https://learn.microsoft.com/zh-cn/azure/ai-foundry/openai/concepts/abuse-monitoring) · [Azure Limited Access](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/limited-access) · [Mistral ZDR](https://docs.mistral.ai/admin/monitor-comply/zero-data-retention) · [Cohere Model Vault](https://docs.cohere.com/v2/changelog/model-vault-open-models) · [xAI API Security FAQ](https://docs.x.ai/developers/faq/security) · [xAI docs](https://docs.x.ai/docs/models) · [AI21 Labs](https://www.ai21.com) · [AI21 Trust Center](https://trust.ai21.com) · [Google Cloud Interactions](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions) · [Gemini Developer API ZDR](https://aistudio.google.com/docs/zdr) · [Developer API 交互留存](https://aistudio.google.com/docs/interactions-overview#data-storage-retention) · [Google Cloud 滥用监控](https://docs.cloud.google.com/gemini/platform/models/safety/abuse-monitoring) · [Cloud 模型生命周期](https://docs.cloud.google.com/gemini/platform/models/model-versions) · [Developer API 滥用监控](https://aistudio.google.com/docs/usage-policies#how-we-handle-data) · [Argon 迁移](https://aistudio.google.com/docs/whats-new-gemini-4-carbon#migrate-from-gemini-4-argon) · [Meta ZDR](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention) · [Meta Contributor 变更](https://dev.meta.ai/docs/pricing-rate-limits.md)
- **国产模型与云平台**：[DeepSeek privacy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) · [DeepSeek 开放平台](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) · [Files](https://api-docs.deepseek.com/zh-cn/guides/files_api/) · [Responses](https://api-docs.deepseek.com/zh-cn/guides/responses_api/) · [硬盘缓存](https://api-docs.deepseek.com/zh-cn/guides/kv_cache/) · [智谱隐私政策](https://docs.bigmodel.cn/cn/terms/privacy-policy) · [Z.ai 隐私 / DPA](https://docs.z.ai/legal-agreement/privacy-policy) · [Z.ai docs](https://docs.z.ai) · [Moonshot ZDR](https://platform.kimi.com/docs/guide/zero-data-retention) · [MiniMax privacy](https://www.minimax.io/privacy-policy) · [MiniMax API 概览](https://platform.minimax.io/docs/api-reference/api-overview) · [MiniMax API 隐私政策](https://platform.minimax.io/protocol/privacy-policy) · [MiniMax URL 事件说明](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124) · [Alibaba Model Studio data retention（当前英文政策）](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy.md) · [Alibaba Model Studio（中文页）](https://www.alibabacloud.com/help/zh/model-studio/data-retention-policy) · [Volcengine Ark / 火山方舟](https://www.volcengine.com/docs/82379) · [百度千帆用户协议](https://aca.bce.baidu.com/doc/qianfan/s/Cmh4stmpy) · [Tencent 国际站 DPA](https://intl.cloud.tencent.com/zh/document/product/1300/78953) · [SenseTime 隐私条款](https://www.sensetime.com/cn/personal_clause) · [StepFun 隐私政策](https://platform.stepfun.com/legal/privacy-policy.html) · [SiliconFlow](https://docs.siliconflow.cn/cn/legals/privacy-policy) · [Qiniu 用户协议](https://www.qiniu.com/agreements/user-agreement) · [Xiaomi MiMo 隐私政策](https://privacy.mi.com/XiaomiMiMoPlatform/zh_CN) · [美团 CatPaw 隐私政策](https://catpaw-agreement.nocode.meituan.com/#/web/privacy-policy) · [LongCat 隐私政策](https://longcat.ai/privacy/zh/privacy-policy/)
- **推理云、GPU 云与网关**：[Tinfoil 安全与证明](https://docs.tinfoil.sh/security) · [Tinfoil 安全隐私 FAQ](https://tinfoil.sh/security-and-privacy-faq) · [Tinfoil Privacy](https://tinfoil.sh/privacy) · [Together ZDR](https://docs.together.ai/docs/administration/zero-data-retention) · [Together 泄露事件](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026) · [Fireworks data retention](https://docs.fireworks.ai/accounts/data-retention) · [Fireworks Nexus data security](https://docs.fireworks.ai/nexus/data-security) · [Fireworks ZDR](https://docs.fireworks.ai/accounts/zero-data-retention) · [Groq privacy](https://groq.com/privacy-policy/) · [Hugging Face privacy](https://huggingface.co/privacy) · [Ollama Cloud](https://ollama.com/blog/transparent-pricing) · [Cerebras Data Retention FAQ](https://inference-faq.cerebras.ai/en/articles/11267868-does-cerebras-retain-my-data) · [Cerebras Privacy](https://cerebras.ai/privacy-policy) · [SambaNova Trust Center](https://trust.sambanova.ai/controls) · [Baseten Security Practices](https://www.baseten.co/security-practices) · [Baseten DPA](https://www.baseten.co/dpa) · [Modal Audited ZDR（审计范围为 Model APIs）](https://modal.com/zdr) · [Modal Security & Privacy](https://modal.com/docs/guide/security#zero-data-retention-zdr) · [Wafer](https://wafer.ai) · [Wafer ZDR](https://docs.wafer.ai/serverless/zero-data-retention) · [TypeSafe AI ZDR Policy](https://typesafe.ai/legal/zdr) · [Vercel AI Gateway ZDR](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr) · [Vercel Audited ZDR 公告](https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway) · [审计档与豁免](https://vercel.com/docs/ai-gateway/security-and-compliance/audited-zdr) · [供应商审计表](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr#zdr-providers-and-policies) · [Vercel canary ZDR 审计](https://vercel.com/changelog/ai-gateway-now-runs-canary-zdr-audits) · [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) · [Cloudflare Workers AI Data Usage](https://developers.cloudflare.com/workers-ai/platform/data-usage/) · [Portkey Security](https://docs.portkey.ai/docs/product/enterprise-offering/security-portkey) · [DeepInfra Data Privacy](https://deepinfra.com/docs/data-privacy) · [Novita ToS §10.2](https://novita.ai/legal/terms-of-service) · [Novita Trust Center](https://trust.novita.ai/) · [Nebius DPA](https://docs.nebius.com/legal/dpa) · [Hyperbolic Privacy FAQ](https://www.hyperbolic.ai/privacy/faq) · [Parasail Privacy](https://parasail.io/legal/privacy-policy) · [fal.ai Model APIs 留存](https://fal.ai/docs/documentation/model-apis/media-expiration) · [fal.ai Serverless 留存](https://fal.ai/docs/documentation/serverless/data-retention) · [RunPod Security & Compliance](https://docs.runpod.io/references/security-and-compliance) · [RunPod Privacy](https://www.runpod.io/privacy) · [Replicate Data Retention](https://replicate.com/docs/topics/predictions/data-retention) · [DigitalOcean AI Data Privacy](https://docs.digitalocean.com/products/inference/details/data-privacy/) · [OVHcloud AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) · [Scaleway Generative APIs Privacy](https://www.scaleway.com/en/docs/generative-apis/security/data-privacy/) · [STACKIT AI Model Serving FAQ](https://docs.stackit.cloud/products/data-and-ai/ai-model-serving/faq/) · [GreenPT](https://greenpt.com) · [GreenPT Privacy](https://greenpt.com/privacy-policy) · [Fortytwo 数据处理](https://docs.fortytwo.network/docs/data-handling) · [Relace ZDR](https://relace.ai/legal/zero-data-retention-policy) · [Morph 隐私政策](https://www.morphllm.com/privacy) · [Morph ZDR](https://www.morphllm.com/zdr) · [ResetData 数据处理](https://docs.resetdata.ai/security/data-handling/) · [Inference.net 数据留存](https://inference.net/docs/data-retention/) · [Inference.net ZDR](https://inference.net/zero-data-retention/) · [Inference.net ZDR 指南](https://inference.net/guides/zero-data-retention-llm-api-guide/) · [Vercel Flash 1214 路由](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1214) · [Workers AI Flash 1214](https://developers.cloudflare.com/workers-ai/models/deepseek-v4.1-flash-1214/) · [Inworld 文本推理](https://docs.inworld.ai/portal/zero-data-retention#text-inference) · [Inworld Flash 1017](https://inworld.ai/models/inworld-models-deepseek-v4-1-flash-1017) · [Inworld Responses](https://docs.inworld.ai/router/responses#zero-data-retention) · [Sail Research 数据处理](https://docs.sailresearch.com/security#data-processing) · [Sail 缓存](https://docs.sailresearch.com/pricing) · [Sail 异步请求](https://docs.sailresearch.com/requests_at_scale) · [Crusoe Fast Mode](https://docs.crusoe.ai/serverless-inference/fast-mode-inference/) · [FriendliAI ZDR](https://learn.friendli.ai/articles/7463982206-zero-data-retention) · [CoreWeave Serverless Privacy](https://docs.coreweave.com/products/inference/serverless/privacy-and-security) · [Featherless Private LLM](https://featherless.ai/platform/private-llm) · [Featherless 隐私政策](https://featherless.ai/legal/privacy-policy) · [Featherless Dedicated](https://featherless.ai/platform/dedicated-private-inference) · [Chutes Privacy](https://chutes.ai/privacy/) · [Chutes DPA](https://chutes.ai/dpa/) · [Requesty Data Privacy](https://docs.requesty.ai/features/data-privacy) · [Braintrust Security](https://docs.braintrust.dev/security) · [Helicone Omit Logs](https://docs.helicone.ai/features/advanced-usage/omit-logs) · [Langfuse Privacy FAQ](https://langfuse.com/security/privacy-faq) · [LiteLLM Proxy Logging](https://docs.litellm.ai/docs/proxy/logging) · [Lambda 论坛隐私与下线说明](https://deeptalk.lambda.ai/t/inference-api-privacy/4553) · [Cerebras Privacy Policy](https://www.cerebras.ai/privacy-policy) · [Novita Privacy Policy](https://novita.ai/legal/privacy-policy)
- **聚合器与中转**：[OpenRouter INTELLECT-4 公告](https://x.com/OpenRouter/status/2134146781516882116) · [OpenRouter Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/) · [OpenRouter TEE](https://openrouter.ai/blog/announcements/tee-encrypted-inference/) · [OpenRouter ZDR](https://openrouter.ai/docs/guides/features/zdr) · [OpenRouter 推理商数据处理事件](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) · [OpenRouter Safety Retention](https://www.openrouter.ai/blog/announcements/introducing-safety-retention) · [Perplexity privacy](https://docs.perplexity.ai/docs/resources/privacy-security) · [Perplexity Changelog](https://docs.perplexity.ai/docs/resources/changelog) · [Orchestrator 限制](https://docs.perplexity.ai/docs/orchestrator/models) · [Straitly ZDR 文档](https://straitly.ai/docs/data-retention) · [Straitly 隐私政策](https://straitly.ai/privacy) · [OpenScale 数据留存](https://openscale.so/docs/data-retention) · [Poe privacy](https://poe.com/privacy) · [lmuai privacy](https://docs.lmuai.com/docs/guide/privacy) · [PrimeRouter privacy（管理员未设置 Privacy Policy 内容）](https://primerouter.ai/privacy-policy) · [SCNet 用户协议](https://www.scnet.cn/sso/registeragreement) · [SCNet 隐私政策声明 PDF](https://mallcdn.accloud.cn/admin/%E9%9A%90%E7%A7%81%E6%94%BF%E7%AD%96%E5%A3%B0%E6%98%8E.pdf) · [PoYo](https://poyo.ai) · [Charm Hyper 套餐](https://hyper.charm.land/docs/plans-billing) · [LinkModel llms.txt](https://www.linkmodel.ai/llms.txt) · [xKiro privacy](https://xkiro.com/privacy) · [OpenStarry 协议](https://openstarry.com/openstarry-legal.html) · [CometAPI](https://www.cometapi.com) · [CommandCode](https://commandcode.ai/docs/resources/zdr) · [Atlas Cloud ZDR](https://www.atlascloud.ai/zh/zero-data-retention) · [302.AI](https://302.ai) · [OpenDesign Cloud 隐私政策](https://open-design.ai/privacy/) · [OpenDesign 帮助隐私](https://open-design.ai/help/privacy/) · [OpenDesign 中文帮助隐私](https://open-design.ai/zh/help/privacy/) · [OpenKodo 逐模型留存](https://openkodo.ai/docs/privacy) · [OpenDesign Go 1214](https://go.open-design.ai/models/deepseek-v4-1-flash-1214/) · [OpenDesign Go Eco](https://go.open-design.ai/models/deepseek-v4-1-flash-eco/) · [OpenDesign Go 目录 FAQ](https://go.open-design.ai/models/) · [FreeBuff privacy](https://freebuff.com/privacy-policy) · [AppSumo](https://appsumo.com/) · [CommandCode 隐私政策](https://commandcode.ai/privacy) · [CommandCode Provider API](https://commandcode.ai/docs/provider) · [CommandCode 免费模型](https://commandcode.ai/docs/resources/pricing-limits) · [dl.new 隐私政策](https://dl.new/privacy) · [RouterPlus 数据政策](https://app.routerplus.com/docs/data-policy) · [Zro 隐私政策](https://zro.moonmath.ai/privacy) · [Zro 服务条款](https://zro.moonmath.ai/terms) · [Zro 提示词缓存](https://zro.moonmath.ai/docs/prompt-caching) · [LLM Gateway 合规策略](https://docs.llmgateway.io/features/compliance) · [留存](https://docs.llmgateway.io/features/data-retention) · [共享会话](https://docs.llmgateway.io/features/shared-sessions) · [EU 端点](https://docs.llmgateway.io/features/eu-endpoint) · [AiHubMix Data-Pravicy](https://docs.aihubmix.com/cn/api/Data-Pravicy) · [PrimeRouter User Agreement](https://primerouter.ai/docs/en/about/user-agreement)
- **编程工具与订阅**：[GitHub Copilot docs](https://docs.github.com/en/copilot) · [Cursor data use](https://cursor.com/data-use) · [Grok Build 隐私与数据治理](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance) · [Grok Build 隐私](https://docs.grok.com/build/agents-window/help/security-and-privacy/privacy) · [Windsurf / Devin security](https://docs.devin.ai/admin/security) · [JetBrains AI Enterprise](https://jetbrains.com/zh-cn/ide-services/ai-enterprise/) · [JetBrains AI 服务商](https://www.jetbrains.com/legal/docs/terms/jetbrains-ai/service-providers/) · [Continue privacy](https://www.continue.dev/privacy) · [OpenCode docs](https://opencode.ai/docs) · [Go 模型目录](https://models.opencode.ai/providers/opencode-go/) · [Go 模型接口](https://opencode.ai/inference/go/v1/models) · [Go 留存表](https://opencode.ai/docs/console/go/#privacy) · [Muse Code Contributor](https://dev.meta.ai/docs/muse-code/subscriptions#contributor-mode) · [OpenClaw privacy](https://openclaw.ai/privacy) · [Tabnine Code Privacy](https://docs.tabnine.com/main/welcome/readme/privacy) · [Amazon Q Developer Data Protection](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/data-protection.html) · [Sourcegraph model provider](https://sourcegraph.com/docs/model-provider) · [Amp security](https://ampcode.com/security) · [DeepSeek Harness 隐私](https://www.deepseek.com/harness/privacy/) · [Harness 会话日志](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/session/session-log-deepseek/README.md#configuration) · [Cline 遥测](https://docs.cline.bot/enterprise-solutions/monitoring/telemetry#code-and-prompts) · [ClinePass](https://docs.cline.bot/getting-started/clinepass) · [Cline Privacy](https://cline.bot/privacy) · [Cline 加入 Replit](https://cline.bot/joining-replit) · [Qoder CN privacy](https://qoder.cn/privacy-policy) · [通义灵码](https://lingma.aliyun.com/) · [文心快码 / Comate 隐私协议](https://comate.baidu.com/docs/%E9%9A%90%E7%A7%81%E5%8D%8F%E8%AE%AE/%E9%9A%90%E7%A7%81%E5%8D%8F%E8%AE%AE.html) · [腾讯 CodeBuddy DPSA](https://www.codebuddy.cn/document/dpsa) · [字节 Trae](https://www.trae.ai/) · [Trae 国内隐私政策](https://docs.trae.cn/ide_privacy-policy) · [Trae 企业版隐私政策](https://docs.trae.cn/trae-enterprise_privacy-policy-for-trae-enterprise) · [MarsCode](https://marscode.com/) · [Gemini Workspace 版本与历史](https://support.google.com/gemini/answer/14620100?hl=en) · [Workspace 侧栏历史](https://support.google.com/a/users/answer/16880047?hl=en) · [Zed 托管模型](https://zed.dev/docs/ai/privacy-and-security) · [Zed 反馈与训练](https://zed.dev/docs/ai/ai-improvement) · [Windsurf / Devin security](https://devin.ai/security) · [Windsurf 个人条款](https://devin.ai/windsurf/terms-of-service-individual) · [Continue 离线指南](https://docs.continue.dev/guides/running-continue-without-internet) · [Continue 开发数据](https://docs.continue.dev/customize/deep-dives/development-data) · [Claude Code ZDR](https://code.claude.com/docs/en/zero-data-retention) · [AWS Kiro Data Protection](https://kiro.dev/docs/privacy-and-security/data-protection/) · [Augment Code Security](https://www.augmentcode.com/security)
- **语音 / 音视频 / 图像**：[Deepgram Your Data](https://developers.deepgram.com/trust-security/your-data) · [Deepgram 2026-11-23 迁移日志](https://developers.deepgram.com/changelog/2026/11/23) · [AssemblyAI Security](https://www.assemblyai.com/security) · [AssemblyAI 数据留存与训练](https://www.assemblyai.com/docs/data-retention-and-model-training) · [Speechmatics Realtime Limits](https://docs.speechmatics.com/speech-to-text/realtime/limits) · [Speechmatics Batch Limits](https://docs.speechmatics.com/speech-to-text/batch/limits) · [Gladia 留存文档](https://docs.gladia.io/chapters/limits-and-specifications/data-retention) · [Gladia EU 留存文档](https://eu.docs.gladia.io/data/retention/) · [Soniox 隐私政策](https://soniox.com/policies/privacy-policy) · [Cartesia ZDR](https://docs.cartesia.ai/enterprise/zero-data-retention) · [Rev AI Security & Privacy（现行页）](https://docs.rev.ai/api/security) · [ElevenLabs ZRM](https://elevenlabs.io/docs/eleven-api/resources/zero-retention-mode) · [ElevenLabs ZRM（per-agent）](https://elevenlabs.io/docs/eleven-agents/customization/privacy/zrm) · [Runway Trust Center](https://trust.runwayml.com) · [Runway Enterprise](https://dev.runway.com/enterprise) · [Adobe Firefly FAQ](https://helpx.adobe.com/firefly/web/get-started/learn-the-basics/adobe-firefly-faq.html) · [Kling API 英文隐私政策](https://kling.ai/document-api/protocols/privacyPolicy) · [HappyHorse 隐私政策](https://happyhorse.mov/zh/legal/privacy) · [HappyHorse 服务条款](https://happyhorse.mov/zh/legal/terms) · [Magnific privacy](https://www.magnific.com/legal/privacy) · [Higgsfield privacy](https://higgsfield.ai/privacy-policy) · [ImagineArt privacy](https://www.imagine.art/privacy-policy) · [InVideo privacy](https://invideo.io/privacy-policy/) · [PixVerse Privacy Policy](https://pixverse.ai/en/privacy-policy) · [Vidu Privacy Policy](https://www.vidu.com/privacy) · [Vidu API 隐私政策](https://platform.vidu.com/docs/privacy-policy) · [Black Forest Labs Enterprise](https://bfl.ai/enterprise) · [HeyGen Compliance](https://developers.heygen.com/docs/compliance) · [Leonardo Private / Public](https://intercom.help/leonardo-ai/en/articles/8044029-private-public-images) · [Stability Privacy](https://stability.ai/privacypolicy) · [Inworld ZDR](https://docs.inworld.ai/portal/zero-data-retention) · [Inworld 异步 STT](https://docs.inworld.ai/stt/async-transcription) · [Vercel Inworld 模型目录](https://vercel.com/ai-gateway/models/inworld/inworld-stt-1) · [Cuddler 数据处理说明](https://platform.cuddler.ai/legal/data-processing) · [LiveKit ZDR](https://livekit.com/blog/how-we-handle-zero-data-retention-in-livekit) · [LiveKit DPA](https://livekit.com/legal/data-processing-addendum) · [Vapi ZDR](https://docs.vapi.ai/security-and-privacy/zero-data-retention) · [Retell ZDR](https://www.retellai.com/glossary/zero-data-retention) · [Retell Memory](https://www.retellai.com/features/memory)

> 搜索结果中不少是 `vertexaisearch.cloud.google.com` 重定向或第三方政策追踪站（AITermsTracker、TrustedRouter、VerifyWise 等）。上表已尽量只采用能追溯到官方域名的结论；标「据报 / 事件」的条目不是厂商当前成文政策。未检索到官方页面的服务商一律标 `❓`，不编造。

</details>
