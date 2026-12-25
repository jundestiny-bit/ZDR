# 📜 变更日志（Changelog）

返回 [🏠 首页预警](./README.md) · [📊 全量扫描表](./ZDR_SCAN.md)

> 记录自 `v1.0` 起的全部版本迭代、定向复核与增量扩充（含两条并行的 `v1.5` 历史记录）。

---

- **2026-12-25（`v1.18.2` 超长行精简）**：结构化精炼 `ZDR_SCAN.md` 中 OpenAI、AWS Bedrock、阿里百炼、Inference.net、Cloudflare AI Gateway、Perplexity 六个超长单元格，并将 `§九` 剩余 6 条 600–770 字符行继续拆分为更易读的独立分组行（全部官方 URL、日期、留存天数与例外条款无损保留）。

- **2026-12-25（`v1.18.1` 结构与排版重构）**：保持 3 文件不变、确立单一事实源（不增删任何厂商合规评级、留存期限或官方证据）：
  - **`README.md`**：移除与 `ZDR_SCAN.md §一` 逐字重复的 12 条明细表（保留 `<a id="风险与留存提示">` 锚点并直达 §一）；`最近更新` 固定仅保留最近 5 条；底部按钮去掉写死版本号上限。
  - **`ZDR_SCAN.md`**：顶部 `[!NOTE]` 精简为单段当前基线（删除 13 段历史流水）；移除与首页重复的红黑榜速查（保留 `<a id="非-zdr-红黑榜速查">` 锚点并引导回首页）；结构化精炼 Anthropic、Google Gemini / Vertex、Vercel AI Gateway、OpenRouter、OpenCode 五个超长单元格（合并 `12-09` 等重复补丁）；将 `§7.4–§7.14` 专题折叠为 `<details>`（所有 `#anchor` 暴露在折叠外保证 100% 跳转有效）；将 `§九 主要官方来源` 从 6 条超长单行拆分为分类 + 每厂商/每组一行并去除 2 条已知重复 URL。

- **2026-12-25（`v1.18` 全渠道核实）**：通过 Gemini App 分两批全量核实 `ZDR_SCAN.md` §二–§八、临近到期项及上次未直读项（在 `v1.13–v1.17` 定向复核基础上合并）。核心更新：**OpenRouter**（`12-21`）发布 Verified ZDR（首日 127 款模型，Modal 为首家季审）、全端点金丝雀测试（88 家 1,436 端点）与供应商安全透明度字段；**CommandCode** `crux-alpha:free` 延期至 `2027-01-05 00:00 UTC`；**OpenAI**（`12-21`）新增 `gpt-6.2-cyber`；**Anthropic / Google Cloud / AWS Bedrock / Claude Code** 同步 `Claude Opus 5.6`（纳入 Covered Models / `aws_review` / 默认留存），Bedrock ZDR 排除项扩展至 `GPT-6.2 Cyber`（PSP Preview），Google Cloud 迁移 Claude EFS 文档路径并标注 `2027-06-30` 过渡期；**Fireworks AI** 重大纠偏（`accounts/data-retention` 与 `zero-data-retention` 合并为同页，面向所有账户开放，Nexus 全套餐默认 ZDR）；**AssemblyAI** 重大勘误（LLM Gateway 默认上游 Anthropic/OpenAI/Google 均为 ZDR，Dictation 强制不可关闭 ZDR）；**Perplexity** Orchestrator ZDR 排除表扩至 6 款（新增 `claude-opus-5-6`），确认 `amazon/ergo-1.0` 可用，`GPT Image 2` 将于 `2027-02-10` 弃用；**Cline** 精确锁定删除截止日 `2027-02-12`；**SiliconFlow**（`12-16`）新增「增强诊断」30 天留存选项；**Vercel**（`12-22`）上线 Batch beta（不适用 ZDR / Audited ZDR）；**DeepInfra**（`12-22`）博客明确自营 ZDR 三项例外；**火山方舟**新域名确认显式缓存默认 3 天；**阿里百炼**国际站更新至 `Dec 22`；**Morph** 更新至 `Dec 23`（仍为 V4.2）；**xKiro**（`12-18`）、**CodingPass**（`12-17`）、**JetBrains AI**（`12-14`）、**Trae CN**（`12-11` 主体变更）、**Higgsfield**（`12-16` §5.9 入模数据不可移除）同步刷新；**Kling AI** 取得可读新版通用隐私政策（`2026-12-16` 生效，新加坡存储、无 ZDR）；确认 **FreeBuff** `2026-12-26` 生效、**OpenCode Go** `2026-12-31` 尚未发布续签公告；并补齐 `ZDR_SCAN.md` 顶部速查汇总漏列的 `Inference.net` 与 `OpenRouter` 及同步 §九 多项官方链接。

- **2026-12-24（`v1.17` 定向复核）**：[新增路由对照](./ZDR_SCAN.md#route-retention-dec24)。按 12-24 生效公告拆开 OpenRouter 的供应商分层与 Safety Retention 设置；核对 OpenCode Go 的 Savant、Kimi，OpenKodo 更换上游及自部署灰度，以及 Vercel 1214 Ultrafast 自报与审计的差异。在 §四 CodingPass 条目核对安全页与隐私政策例外。未重评风险计数或更新全量扫描日期。

- **2026-12-23（`v1.16` 定向复核）**：[OpenRouter INTELLECT-4 官方公告](https://x.com/OpenRouter/status/2134146781516882116)区分付费 ZDR 选项与免费留存用于模型改进，不推定 Verified ZDR；新增 Tinfoil 直连推理的临时缓存与元数据留存边界，并在[§7.13](./ZDR_SCAN.md#tinfoil-tee-boundary)对照直连 SDK / Proxy 和 OpenRouter `:tee` 的证明验证及明文边界。记录 Verified ZDR 的两种准入方式，不重评其余服务，不改变风险计数和全量复核日期。

- **2026-12-22（`v1.15` 定向复核）**：更正 [SubQ 内联 PDF / Word](https://docs.subq.ai/using-the-api/file-inputs/#choose-a-method) 为通常在 60 天内删除、开启 ZDR 后拒收；与无自动过期的 Files 上传、已保存 Responses 回合分开。[OpenCode Console](https://opencode.ai/docs/console/models/#privacy) 的 Claude Opus / Sonnet 5.6 请求留存 30 天；[Anthropic 直连 Opus 5.6](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 另按模型资格和工作区配置判断，[EFS](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview) 使用客户自有存储，不等于不落盘。另核实 Vercel 网关：Opus 5.6 不支持 ZDR，Sonnet 5.6 有合格路由；Savant 1.5 未标 ZDR。保留既有评级、计数与全量复核日期。

- **2026-12-21（`v1.14` 定向复核）**：单列 [OpenKodo Beam 1.0 Contributor](https://x.com/OpenKodo/status/2134348637971116337) 的上游模型改进例外及未披露的留存期限；更新 [CodingPass 隐私政策](https://codingpass.ai/privacy)至 `2026-12-17` 版。保留风险计数、原有判定及全量复核日期。

- **2026-12-21（`v1.13` 定向复核）**：补充 [TypeSafe AI 官方 ZDR Policy](https://typesafe.ai/legal/zdr)（`2026-12-17`）：启用 ZDR 后请求 / 响应正文在返回后不存储，但请求元数据、安全信号、账户及计费信息仍可保留；滥用调查与法律义务允许对特定内容作限定性保存。Files、Batch、Agents、有状态会话、缓存及第三方平台不在默认范围。与 Vercel / OpenRouter 的 Jev 模型或网关声明分开记录，不把单一模型标注推导为端到端 ZDR。

- **2026-12-21（`v1.12` 定向复核与一致性校验）**：复核高变动厂商与即将到期项（CommandCode `crux-alpha:free` 仍于 `2026-12-22 00:00 UTC` 到期、OpenCode Go `Jev 1.16` 折扣与 DeepSeek ZDR 协议均至 `2026-12-31`、Azure OpenAI `2027-01-15`、AWS Bedrock `openai-zdr` 17 款、Anthropic EFS beta、xAI `us.api.grok.com/v1`、Vercel Audited ZDR 仍仅 Baseten/Modal、OpenRouter、Morph V4.2、Perplexity、Together AI 均无新变动）；补充 Inference.net 官方 ZDR 指南（`deepseek-v4.1-flash-with-ads` 与 `https://inference.net/models.json` 中 `zdrEligible === true` 的 CI 校验方式）；修复 3 项仓内一致性问题：`README.md` 顶部 KPI 与引导卡局部陷阱计数 `15 项` → `16 项`、`README.md` #10 `SCNet` 描述同步为官方 CDN PDF 待人工复核、`Stability AI` 规范链接统一为 `https://stability.ai/privacypolicy`。Fireworks、Retell、ElevenLabs、Kling、AssemblyAI 等 5 项本次未直读正文，维持 `v1.11` 快照。

- **2026-12-20（`v1.11` 全渠道核实）**：全量核实 `ZDR_SCAN.md` §二–§八 与 §九 官方来源：Azure OpenAI（`12/14` 更新）明确 `2027-01-15` 为 MAM 固定截止日；AWS Bedrock 新增 `openai-zdr`（Preview，覆盖 17 款 OpenAI 模型，排除 `GPT-6 Cyber`，须设留存模式为 `none`）；Anthropic EFS ZDR 新增 `For your customers (beta)`；xAI 新增美国专属端点 `us.api.grok.com/v1`（仅 `grok-4.7`/`4.6`，无图像/视频，+10%）及图像/视频 ZDR 上传边界；Together AI 迁移 ZDR 文档至 `/administration/` 并明确 Batch 保留 7 天；Fireworks AI 拆分治理文档（Nexus 安全数据留存 13 个月）；Morph 隐私政策 V4.2（`12/19`）新增 §2.3.5 特权模型审查日志；Inference.net（`12/17`）新增含广告模型（`*-with-ads`）绕过 ZDR、OTel 留存 30 天及 OpenRouter 路由要求；Wafer 补充 Cloudflare 内存缓冲（8/16 MiB）与 BAA 直连域名要求；Perplexity 同步 12-14 至 12-18 Changelog 模型变更；CommandCode 标注 `crux-alpha:free` 将于 `12-22` 到期；OpenCode Go 补充 `Jev 1.16` 折扣至 `12-31`；AssemblyAI 补充自 `2026-09-30` 起滚动删除超 30 天历史转写与 URL 引用；Retell AI 新增跨通话 Memory 盲区（无独立自动过期 TTL）；ElevenLabs 更新 per-agent ZRM 路径与模型停用日；Kling AI 取得可读英文 API 隐私页（`kling.ai`，新加坡存储、无固定留存天数、无 ZDR）；修复 §九 STACKIT 链接并补充 Featherless、Chutes、LiveKit DPA、Cline 加入 Replit 等官方链接。

- **2026-12-19（`v1.10.1` 定向复核）**：[§7.11](./ZDR_SCAN.md#token-pass-boundary) 区分 Token Pass 请求级承诺、团队 ZDR 和独立审计；记录普通凭证回退、专用 key 的 429 / 403 以及最终供应商字段。[§7.12](./ZDR_SCAN.md#openrouter-helium-shadow) 分开记录 Helium 端点选择与 SDK 新增影子路由配置。仅据公开文档，未执行推理或修改账户配置。
- **2026-12-18（`v1.10` 全渠道核实）**：通过 Gemini App 分两批全量核实 §二–§八 全部厂商与官方来源链接（并整合 12-18 定向复核成果）。主要更新：MiniMax 新增美国专属端点 `api-us.minimax.io`（2026-12-17）默认开启 ZDR（仅 pay-as-you-go，支持 MiniMax-M4 / MiniMax-M4-Highspeed），与常规国际站 B2B 申请制分开；Meta Model API 明确覆盖 Muse Image 2 / 1 并排除 Muse Video 2，Contributor 变体已于 12-16 下线；Wafer 补充 `Wafer-ZDR` 兼容头、无跨供应商回退，并确认首批通过 Vercel Audited ZDR 审计为 Baseten 与 Modal、Wafer 未列入；GreenPT 隐私政策更新至 12-15；CommandCode 免费模型缩减为 4 款（`subq-savant-1.4:free` 已于 12-17 结束免费期）；OpenRouter 补记 Decisions API v1；Continue.dev 已被 Cursor 收购；字节 Trae 隐私政策更新至 12-16（轻量版 12-18 生效）；ElevenLabs 补充 per-agent ZRM；刷新部分 §九官方链接。部分页面无法直读（OpenCode Go 实时接口、Cuddler API、OpenScale、Rev AI、Kling AI、Higgsfield 新版 §2.3 等）仍待人工复核。

- **2026-12-18（`v1.9.4` 定向复核）**：[§7.9](./ZDR_SCAN.md#vercel-strict-1214) 更新 Vercel 上线状态与 Modal、Baseten 的供应商审计记录，分开核对 Flash 1214 目录和团队可用性。[§7.10](./ZDR_SCAN.md#exa-tool-boundary) 区分 Exa 免密钥搜索与按团队启用的 ZDR。未重做全渠道扫描。

- **2026-12-17（`v1.9.3` 定向复核）**：[§7.7](./ZDR_SCAN.md#openscale-state) 更正 OpenScale 有状态 Responses 与 Batch 的默认状态、可选留存及关闭时的删除范围，§四同步区分账户正文日志与元数据。[§7.8](./ZDR_SCAN.md#jev-routes) 对照 Jev 1.16 的 Vercel 模型声明与 OpenRouter 供应商默认政策，不将后者当作端点结论。

- **2026-12-17（`v1.9.2` 定向复核）**：§四新增 [TokenRouter.com](https://www.tokenrouter.com/docs/global-dpa/) 的账户条件与上游例外；[§7.5](./ZDR_SCAN.md#openrouter-inputs) 区分 OpenRouter 上 Raven 1 免费版和 Juice 1 的不训练声明与提示词留存风险，列出运行轨迹和参考图检查项；[§7.6](./ZDR_SCAN.md#cline-transition) 记录 Cline 托管服务过渡日期及历史数据删除例外。不变更全渠道核实日期。

- **2026-12-16（`v1.9.1` 定向复核）**：[§7.4](./ZDR_SCAN.md#flash-1214) 区分 OpenKodo 1214 的网关与上游书面承诺、OpenCode Go 普通版与 Fast 的留存表和接口标记。补录普通版历史标记变化及 Gemini Decision 2 不训练但非 ZDR 的对照，附只读复查命令。本次不重评其他厂商。

- **2026-12-16（`v1.9` 全渠道核实）**：通过 Gemini App 分两批全量核实 §二–§八 全部厂商与官方来源链接（并整合 12-15/12-16 定向复核成果）。主要更新：Google Gemini `gemini-4-argon` 已于 2026-12-15 正式自动迁至 `gemini-4-carbon`；Cohere 补充 Encrypted Vault TEE/OHTTP 细节并更新 `/v2/changelog` 路径；AI21 Labs 补充 Trust Center 多项合规认证；Vercel AI Gateway 发布 `audited-zdr` 独立文档（Standard / Strict 与工具白名单），支持表已将 Baseten 标为 `Last audited Dec 9, 2026`；Novita AI ToS §10.2（2026-11-30）确立托管模型默认 ZDR；Portkey 更名为 PRISMA AIRS AI Gateway；Lambda Inference API 确认已于 2025-09-25 下线（`❌ / 不适用`）；CommandCode `Muse Ember 1.1 Free` 免费期结束并更新 5 款免费模型清单；SCNet 检出官方 CDN《隐私政策声明》PDF；Deepgram 补充 2027-01-31 美国驻留迁移截止日与区域+opt-out 联动要求；AssemblyAI 补充 LLM Gateway 零留存口径；HappyHorse 取得 `happyhorse.mov` 隐私政策并由 `❓` 升级为 `❌`；Kling AI 更新国际站迁移 URL；§九同步补充/修正全部一手来源链接。

- **2026-12-16（`v1.8` 补记 · 定向复核）**：确认 DeepSeek Files 默认不过期，区分硬盘缓存与网络日志期限，单列 Harness 训练授权及会话日志。补充 Vercel Audited ZDR 的 Standard / Strict 区别、Baseten 审计日期与 Modal 直连范围。核对百炼和 Perplexity 遇到不支持 ZDR 的模型时的处理方式。更新 OpenCode Go、OpenDesign Eco、OpenKodo 与 ClinePass 的逐路由说明。

- **2026-12-15（`v1.8` 补记 · 定向复核）**：新增 Inference.net，区分 DeepSeek V4.1 Flash 1214 直连与 Vercel 路由；补核 Cloudflare Workers AI、OpenCode Go、OpenDesign Go 和 OpenKodo 的适用范围。区分 Meta Spark Contributor 按量端点下线计划与 Muse Code 订阅训练授权，细化 LLM Gateway 标记内容及 EU 端点例外。

- **2026-12-14（`v1.8` 增量复核与扩充）**：增量核对 OpenAI（`/v1/decisions`、`/v1/images`、`/v1/live/sessions`、CSAM 扫描例外）与 Anthropic ZDR 功能资格表；攻克 Cerebras、AiHubMix（`❓→🟡`）、OpenDesign Go FAQ、Continue.dev（`❓→🟡`），部分核实 Novita AI、PrimeRouter、Windsurf/Devin；新增收录 **17 家**服务商（Crusoe Cloud、FriendliAI、CoreWeave、Featherless AI、Chutes、Requesty、Braintrust、Helicone、Langfuse、LiteLLM Proxy、Claude Code、Zed AI、AWS Kiro、Augment Code、LiveKit Inference、Vapi、Retell AI）；首页重构为分层预警结构，并在全量扫描表顶部增加非 ZDR 速查汇总。

- **2026-12-14（`v1.7` 补记 · 定向复核）**：新增 LLM Gateway 的企业 ZDR、共享会话与内容审查例外；区分 Google Cloud 各模型的滥用日志与 Gemini Developer API 的交互记录，补充 Sail Research 的缓存和异步结果说明；单列 DevPass 的有状态响应、标记内容及上游留存边界。

- **2026-12-13（`v1.7` 补记 · 二次复核）**：补录 Relace、Morph、ResetData 的直连推理条款和 Zed 的托管模型例外，区分 Inworld 托管文本、Responses 与实时会话的留存范围；将 OpenCode Go 的 Flash Fast 标为历史快照，补充 Console 的 NVIDIA 试用端点与 Seedream 5.5 例外。

- **2026-12-13（`v1.7` 补记）**：区分 Google Cloud 交互状态、Gemini Developer API 联网留存与 Workspace 聊天历史；补核 CommandCode 免费模型的 ZDR 开关，新增 Zro、dl.new、RouterPlus、Inworld 与 Cuddler API 的分路由留存说明。

- **2026-12-13（`v1.7` 全量复核）**：逐节复核 §一–§九 全部厂商与官方来源链接。更新 Google Gemini（Hydrogen / Transcribe 1 与 EFS Preview）、Mistral（stateless 端点与排除项）、xAI（SpaceXSI Docs）、Meta（Muse 系列）、阿里百炼（2026-12-09 政策）、Baseten（2026-12-10 Security Practices），补齐 Hyperbolic / Parasail / fal.ai / RunPod / Lepton / Portkey / OVHcloud / STACKIT 官方链接核实，并更新 Gladia EU 留存文档、Runway Enterprise ZDR 支持及 Adobe Firefly 新版 FAQ。

- **2026-12-12（`v1.6` 补记 · 二次复核）**：区分 Baseten 直连审计与 Vercel 网关准入，补核 fal.ai、RunPod 的队列结果留存，以及 Google Cloud、Copilot、OpenCode 和 OpenRouter 的具体模型路由。

- **2026-12-12（`v1.6` 补记 · 核实）**：区分 OpenAI API 的后台完成窗口、Persistent 和视频原文件，补充 Sail Research 直连推理、OpenRouter 服务端工具与七牛云推理监控日志的留存边界。

- **2026-12-11（`v1.6` 补记 · 核实）**：核实 Gemini 4 隐式缓存最长落盘 12 小时、Claude 异步工具与有状态消息线程的区别、Cloudflare Workers AI 原生推理范围及 OpenCode Flint 1.1 Free 的留存。 同日补核转写经 Files API 上传的文件独立留存 48 小时，可提前删除。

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

- **2026-11-29 (`v1.1`)**：分层复核高风险与基础模型、聚合器、编程工具关键条目；更新智谱 ZDR 申请机制、腾讯混元国际站区域、OpenAI/Anthropic ZDR 扩展、Azure 滥用监控政策变更、Together 泄露事件、Atlas Cloud 口径、国产编程工具（通义灵码/Comate/CodeBuddy/Trae）数据承诺；无变化条目保留 v1.0 结论。

- **2026-11-28 (`v1.0`)**：完成首次全量 ZDR 扫描，整理 12 条高风险置顶表；复核 9 家 Coding Plan 订阅与黑五/网一优惠避坑表。
