<div align="center">

# 🛡️ AI 服务零数据留存（ZDR）合规与风险速查

<p><strong>查一家服务是否保留提示词、代码或输出，先看具体产品、套餐和调用方式。</strong></p>

<p>
  <img src="https://img.shields.io/badge/最后更新-2026--12--17-1d4ed8?style=flat-square" alt="Last Updated" />
  <img src="https://img.shields.io/badge/版本-v1.9.2%20输入留存复核-0284c7?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/风险与留存提示-12%20条-dc2626?style=flat-square" alt="Risks" />
  <img src="https://img.shields.io/badge/社区纠错-PR%20%2F%20Issue%20Welcome-ea580c?style=flat-square" alt="PRs Welcome" />
</p>

<table>
  <tr>
    <td align="center"><a href="#non-zdr"><b>🚨 风险预警</b><br/><sub>高风险与非 ZDR</sub></a></td>
    <td align="center"><a href="#风险与留存提示"><b>📋 12 条提示</b><br/><sub>完整事件与边界</sub></a></td>
    <td align="center"><a href="#核心结论速览"><b>🧭 核心速览</b><br/><sub>避坑与采购 6 问</sub></a></td>
    <td align="center"><a href="./ZDR_SCAN.md"><b>📊 全量扫描表</b><br/><sub>§一 – §九 完整版</sub></a></td>
    <td align="center"><a href="./CHANGELOG.md"><b>📜 变更日志</b><br/><sub>v1.0 – v1.9.2</sub></a></td>
  </tr>
</table>

</div>

<br/>

> [!CAUTION]
> **核心铁律：「不用于训练」≠「零数据留存（ZDR）」**
>
> - **保留期限与套餐边界**：绝大多数厂商仍会保留 `30–90 天` 请求元数据或滥用日志；消费级 / 免费版套餐普遍不在 ZDR 保护范围内。
> - **链路不传递、历史不回溯**：网关的承诺不自动覆盖上游；开启 ZDR 也不自动清理此前已存储的历史数据。
> - **评级仅反映公开承诺**：`❓` 表示未找到足够官方证据，不代表一定留存或一定合规。

<br/>

<a id="non-zdr"></a>

## 🚨 哪些厂商 / 平台不符合 ZDR？（按风险分层预警）

> 以下清单同步自 [ZDR_SCAN.md](./ZDR_SCAN.md)，按 **「训练 / 转售风险 → 全量 / 长期内容留存 → 免费档与局部陷阱」** 三层置顶展示，方便采购与开发第一时间排雷。

### 1.1 🔴 极高 / 高风险：默认用于训练、可能转授 / 出售或强合规风险（8 家）

| 服务商 | 适用范围 | 风险 / 标注 | 关键事实（训练 / 转售条款） | 规避或替代建议 |
| :--- | :--- | :---: | :--- | :--- |
| **FreeBuff** | 部分模型 / 功能 | 🔴 极高<br/>`❌ / ❓` | [隐私政策](https://freebuff.com/privacy-policy)标明 `2026-12-26` 生效；特定模型 / 功能收集 Prompt、项目代码与 agent traces 用于训练并可能转授 / 出售 | **严禁传入敏感代码与客户数据**；通用 ZDR 范围待核 |
| **DeepSeek 开放平台 API** | 中国境内开放平台 | 🔴 极高<br/>`🟡 / ❓` | [开放平台隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html)（`2026-11-11` 生效）：除另有书面约定外，经加密与去标识化的输入 / 输出可能用于模型开发与训练；ZDR 状态待核实 | **敏感场景勿用**；改用已签署 ZDR 的推理云（如 Fireworks / Together / Baseten） |
| **DeepSeek Harness** | 调用官方模型 | 🟠 高<br/>`❌` | [独立隐私政策](https://www.deepseek.com/harness/privacy/)：保留对话历史，加密与去标识化后的输入输出可能用于训练 | 按 §九联系退出训练；关闭会话日志上传不能代替退出 |
| **Swarms Cloud** | Free / Pro / Premium / 按量 | 🟠 高<br/>`❌` | 全档默认将 Agent 交互与补全用于训练 / 微调 / 评测并可能转授；「No Data Tracking」或邮件退出仅影响新数据 | **默认按非 ZDR 处理**；改用本地开源编排或 ZDR 直连 API |
| **DeepAI** | 全站 | ❌ 无 ZDR | 收集 User Content 用于训练模型，且可向第三方出售 Identifiers 与 User Content | 仅可退出训练，**无 ZDR**；敏感任务禁用 |
| **Stability AI** | 全站（非企业定制） | ❌ 无 ZDR | `2026-09-30` 政策：Inputs / Outputs 用于训练 / 微调 / 评估（可在 Account Settings 退出），按合理必要保留 | **无 ZDR**；图像生成改用 Black Forest Labs Managed API |
| **美团 LongCat（龙猫）** | 国内站 | ❌ 无 ZDR | 保留问答历史；去标识化的输入和回复可用于训练，拒绝训练需联系客服、无自助开关（[隐私政策](https://longcat.ai/privacy/zh/privacy-policy/)） | **勿用于内部业务数据**；无自助退出机制 |
| **商汤 SenseNova** | 托管服务 | ❌ 无 ZDR | 服务期及约定缓冲期内存储业务数据，去标识化后可用于改进 / 开发模型 | 勿与私有化部署混为一谈；敏感场景仅限私有化 |

<br/>

### 1.2 ❌ 明确无 ZDR：全站或托管服务存在长期内容留存（按留存期限排序 · 13 项）

| 服务商 | 类别 | 标注 | 留存期限与关键事实 | 规避或替代建议 |
| :--- | :--- | :---: | :--- | :--- |
| **Gemini（Google Workspace）** | 办公套件 | `❌` | 独立端默认 **`18 个月`**；Gmail / Docs 侧栏默认**无限期**保留，非 API ZDR | 改用 Google Cloud Vertex / Agent Platform 并按项目配置 ZDR |
| **Cuddler API** | 媒体生成 | `❌` | 提示词与 Webhook 留 **`180 天`**、成片及上传文件 **`30 天`**、图片 / 语音 **`7 天`**；Kling 4.0 上游（Higgsfield）可训练 | 勿作 ZDR 网关；音视频改用 ElevenLabs Enterprise ZRM / LiveKit |
| **HappyHorse** | 媒体生成 | `❌` | 官方 `happyhorse.mov` [隐私政策](https://happyhorse.mov/zh/legal/privacy)（`2026-04-21`）：生成视频**留存至手动删除或注销**，并收集提示词 / 视频用于安全分类器训练与安全审查 | **无 ZDR**；敏感素材禁用 |
| **HiAPI** | 聚合中转 | `❌` | 持久文件至删除 / 静态文件**永久** / 临时文件 ≈ `7 天`，API 日志默认 **`90 天`** | **无 ZDR**；改用 OpenRouter ZDR / Requesty 组织级 ZDR |
| **Autom**<br/><sub>`autom.dev`</sub> | 聚合中转 | `❌` | 完整 API 请求日志保留 **`90 天`**（3 个月），之后仅留 method / URL / 响应时间至合同结束 | **无 ZDR**；注意区分 `tryautom.com`（另一公司） |
| **dl.new** | 聚合中转 | `❌` | 免费层会话摘要与审核决定留 **`90 天`**；托管 DeepSeek 抽样留 **`7 天`**、标记会话留 **`90 天`**，部分上游允许训练 | 非端到端 ZDR；仅自带密钥直连按上游条款 |
| **七牛云** | 国产云 | `❌` | 无 AI 数据政策，服务终止前按协议留存；[推理监控日志导出](https://developer.qiniu.com/aitokenapi/13420/log-download-api)约 **`30 天`**，运营数据可用于改进服务 | **无 ZDR**；敏感业务勿直接托管 |
| **Langfuse** | 可观测 / 网关 | `❌ / 🟡` | 托管版无 ZDR（最短 **`3 天`**、删后备份 **`30 天`**），不训练 | 改用**开源自托管**版本隔离数据 |
| **RunPod** | GPU 云 | `❌ / 🟡` | 无全平台 ZDR；Serverless `/run` 异步结果留 **`30 分钟`**、`/runsync` 留 `1–5 分钟` | 改用 CoreWeave / Crusoe / Baseten 等默认 ZDR 推理云 |
| **百度千帆** | 国产云 | `❌` | 无固定期限：输入 / 输出 / 知识文档虽不训练，但可为排障、风控、性能优化存储 | 仅**私有化部署**可绕开托管留存 |
| **PoYo / APIXO / Muapi / GlobalGPT** | 聚合中转 | `❌` | 均按账户存续期或「合理必要」长期留存内容 / 日志，无固定删除天数（PoYo / GlobalGPT 删号不自动清） | **全面避坑**，勿用于任何非公开数据 |
| **SCNet 国家超算互联网** | 国产算力 | `❌ / ❓` | 已在官方 CDN 检出[《隐私政策声明》PDF](https://mallcdn.accloud.cn/admin/%E9%9A%90%E7%A7%81%E6%94%BF%E7%AD%96%E5%A3%B0%E6%98%8E.pdf)（待人工直读正文），停用账号存储仍在、删户才删环境，无已核实零留存承诺 | 按无 ZDR 处理，敏感数据勿上云 |
| **Leonardo AI** | 图像工具 | `❌` | 无 ZDR；Private Mode 仅控制是否公开（关闭即公开到 feed 并授权 Leonardo 使用 / 分发） | 商业敏感设计改用 BFL Enterprise 专用实例 |

<br/>

### 1.3 ⚠️ 局部陷阱与双口径非 ZDR：免费版 / 标准版 / 消费端不适用（15 项）

| 服务商 | 非 ZDR 陷阱范围 | 可用 ZDR 路径 / 替代方案 |
| :--- | :--- | :--- |
| **Morph** | 普通付费与免费档留存输入输出 **`≤ 30 天`**，独享端点不自动 ZDR | 须另签[企业 ZDR 附录](https://www.morphllm.com/zdr)并按组织 / Key 启用（安全审查另有例外） |
| **Fortytwo** | `deepseek-v4.1-flash-1017:free` 收集输入输出并可训练，关联账户最长 `2 年` | 仅付费 ID `deepseek/deepseek-v4.1-flash-1017` 默认内容 ZDR |
| **Zro** | Free 每日赠额可留正文与日志，且不享受不训练承诺 | 付费套餐、用量包或 Zro Tokens 覆盖请求不留正文（短期缓存除外） |
| **RouterPlus** | 普通非专属端点默认加密留存请求正文 | 须在组织策略开启或使用专属 ZDR 路由 |
| **CommandCode** | 默认请求留存 **`30 天`**（非 ZDR）；`Muse Ember 1.1 Free` 已于 `12-15` 结束免费期 | 必须显式传 `CMD_ZDR=1` 或 `x-cmd-zdr: 1`（无合规上游则返回 `422`） |
| **OpenCode Console** | `Muse Ember 1.1 Free` / `Flint 1.1 Free` 留 **`30 天`**；`NVIDIA` 免费试用记录数据；`GPT-6.3 Astra` 留 `30 天` | 仅 Console 免费 `DeepSeek V4.1 Flash` / `Hy4 flash` 有供应商零留存承诺 |
| **OpenRouter** | [Raven 1 免费版和 Juice 1](./ZDR_SCAN.md#openrouter-inputs) 在使用 OpenRouter 凭证时，供应商公开端点不训练，但可能保留提示词 | 未核实端点零留存前，只用合成轨迹和脱敏截图 |
| **Cline / ClinePass** | [托管过渡期](./ZDR_SCAN.md#cline-transition)内，[默认遥测](https://docs.cline.bot/enterprise-solutions/monitoring/telemetry#code-and-prompts)可含提示词和模型回复 | 可关闭遥测，推理留存另核上游条款 |
| **Muse Code** | [订阅版](https://dev.meta.ai/docs/muse-code/subscriptions#contributor-mode)在新设备首次交互时默认打开 Contributor，允许用代码等内容训练 | 逐台关闭；退出训练不等于 ZDR，直连须使用获批团队密钥（见扫描表 §二、§五） |
| **Claude Code** | Pro / Max 消费端非 ZDR | 商业 API 继承 Legacy ZDR；Enterprise 可启用独立组织级 Claude Code ZDR |
| **AWS Kiro** | Free / 个人付费默认可改进（可退出）且 Free 滥用留 **`60 天`** | 仅 Enterprise 不用于改进并支持日志入自有 S3（仍无完整 ZDR 开关） |
| **GitHub Copilot** | Free / Pro / Pro+ / Max 个人版默认可训练；Actions 会话留 `28 天` | 升级 Business / Enterprise 并关闭对应功能，注意云沙箱快照留存 |
| **Windsurf** | Free 版默认可能训练且**无退出通道** | 升级付费版并关闭训练，或 Enterprise 签 DPA |
| **阿里百炼国内订阅** | [服务协议 §5.2.2](https://terms.alicdn.com/legal-agreement/terms/common_platform_service/20230728213935489/20230728213935489.html) 授权存储并用于模型优化（Token Plan 个人 / Coding Plan） | [国际站企业工作区](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy.md)开启 ZDR 后仅覆盖适用模型，**不支持的模型仍放行并按默认政策留存** |
| **Runway / Higgsfield / InVideo AI** | 标准 ToS §4.4（Runway）与 §2.3（Higgsfield）允许训练；InVideo 非 EEA / UK 默认可训练且日志留 `12 个月` | Runway 仅 [Enterprise](https://dev.runway.com/enterprise) 支持协议级 ZDR；Higgsfield / InVideo 无 ZDR |

<br/>

<a id="风险与留存提示"></a>

<details>
<summary><strong>📋 展开查看完整 12 条「风险与留存提示」明细表</strong><sub>（同步自 ZDR_SCAN.md §一）</sub></summary>

<br/>

> 本表包含服务风险条目与重要事件提示，按风险等级排列；提示项用于提醒边界或事件状态，不代表其本身属于服务商高风险等级。

| # | 服务商 | 风险等级 | 关键事实（基于公开条款 / 报道） | 处理建议 |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **FreeBuff** | 🔴 极高 | [隐私政策](https://freebuff.com/privacy-policy) 标明 `2026-12-26` 生效；仅部分模型 / 功能收集 Prompt、项目代码与 agent traces 用于训练，相关数据可能转授 / 出售用于研究或商业目的；留存按合理必要，去标识化、并入模型或交第三方后的数据可能无法撤回。不能据此概括为所有功能默认训练；通用 ZDR 范围仍待确认 | 严禁传入任何敏感代码 / 客户数据 |
| 2 | **DeepSeek 开放平台 API** | 🔴 极高 | [境内开放平台隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html)（`2026-11-11` 生效）：无其他书面约定时，加密与去标识化后的输入 / 输出可能用于训练。§九的「不少于 6 个月」是相关网络日志的法定留存示例，并非提示词期限。[Files](https://api-docs.deepseek.com/zh-cn/guides/files_api/) 默认不过期。Chat / Harness 另按各自政策 | 敏感场景勿用；上传前设置有效期 |
| 3 | **MiniMax** | 🟡 中高 | `2026-11-24` [官方公告](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124)：B2B 客户申请后可启用账户 / 组织级 ZDR，指定日志管道排除请求 / 响应体和内容类调试字段；用量、计费与运营记录仍保留。事件中安全系统记录并访问过转发请求内提取的 URL；MiniMax 称未保留完整会话、未发现 prompt / response 进一步披露，并称已关闭相关机制、删除受影响 URL 日志。ZDR 非默认，不能由这项措施推断所有产品链路均已审计 | 需合同申请并逐链路核查 |
| 4 | **Swarms Cloud** | 🟠 高 | 官方隐私政策（`2026-11-30` 版）与 Data Policy：Free / Pro / Premium / 按量全档默认将 Agent 交互与 Completions 用于训练 / 微调 / 评测，可能转授；「No Data Tracking」或邮件退出仅影响新数据；无固定留存 / ZDR | 默认按非 ZDR 处理 |
| 5 | **Kling AI（可灵）** | 🟡 中高 | API 隐私页称用户及最终用户个人信息不用于政策外目的（含模型训练），但页面为 JS 渲染、正文未直接取得，留存期未公开、无 ZDR；消费端 ToS 口径需另行核查（v1.2 的「默认训练 + 邮件 opt-out」未能复核） | API 与消费端分开核查，勿假设零留存 |
| 6 | **百度千帆** | 🟡 中高 | 用户协议（`2026-11-07`）：输入 / 输出 / 知识文档不用于训练、不共享；但可为服务目的存储并用于性能优化、排障、风控；无 ZDR、无固定期限、无自助开关 | 敏感内容避免 |
| 7 | **智谱 Z.ai / bigmodel.cn** | 🟡 中高 | Z.ai API DPA：客户及最终用户输入 / 生成内容实时处理、不存储于服务器；bigmodel.cn 隐私政策：未经单独同意原则上不将数据用于训练 / 优化，按最短必要期限留存，但无 ZDR；v1.2 所述「数据内容不留存申请机制」未在官方域名找到（原依据为非官方来源），已删除 | 区分国际 Z.ai 与国内 bigmodel，以合同为准 |
| 8 | **腾讯混元** | 🟡 中 | 仅国际站支持 ZDR：TokenHub / Token Plan 在新加坡、法兰克福、硅谷均可启用，启用后不存客户内容与生成内容；未启用默认 `≤ 30 天`；国内站无；混元生 3D / 生文走另一 DPSA，无 ZDR、生成内容 `≤ 7 天` | 跨境 / 产品线差异需确认 |
| 9 | **OpenDesign** | 🟡 中 | Go 目录 FAQ 声称网关不留提示词、输出或媒体内容，仍记录账户、模型、用量与账单元数据；Cloud 请求内容交由上游按适用条款处理，端到端 ZDR 未核实；Cloud 分析事件通常保留 `90 天`；本地 BYOK 推理直连所选模型商，但桌面可选遥测与推理分开 | 敏感场景关闭桌面内容共享，并核对直连供应商条款 |
| 10 | **硅基流动 / 七牛云 / SCNet / 商汤** | 🟡 中 | 硅基流动：输入输出仅推理期处理、结束即销毁、不训练，但保留 IP / token / 状态码日志与安全审查例外，无 ZDR；七牛云：无 AI 数据政策（用户协议 §4.8 仅指向「届时公布」），无 ZDR；SCNet：隐私政策声明链接 404、用户协议无实质留存条款，无 ZDR；商汤：服务期 + 缓冲期留存，去标识化数据用于改进，无 ZDR | 逐条确认例外条款 |
| 11 | **HiAPI / Autom / InVideo** | 🟡 中 | HiAPI：生成结果存其存储（temp ≈ `7 天` / persistent 至删除 / static 永久），API 日志默认 `90 天`；Autom：完整请求日志 `90 天`，之后仅留 method / URL / 响应时间至合同结束；InVideo：服务器日志 `12 个月`、支付 `7 年`，非 EEA / UK 默认可用于训练 | 与 ZDR 相反，勿当 ZDR 用 |
| 12 | **Fireworks（2026-11 事件）** | ℹ️ 提示 | 开源模型默认不存 prompt / 生成；Enterprise [账户级 ZDR 策略](https://docs.fireworks.ai/accounts/zero-data-retention#what-it-controls)默认关闭，强制推理 ZDR 后拒绝 Responses `store: true`（默认）、`background: true` 和 Batch；普通 `store: false` 可用；`2026-11` Notion AI 聊天事件在 ZDR 范围外 | 开启策略不清理既有存储；需分别核对训练、元数据与适用例外 |

</details>

<details>
<summary><strong>🔎 更多无公开 ZDR 承诺的服务，以及暂不能判定的情况</strong></summary>

<br/>

- **有内容留存或数据使用条款**：[PoYo、APIXO、Muapi、GlobalGPT、DeepAI、dl.new 托管路由](./ZDR_SCAN.md#四聚合器--中转--代理--第三方网关)、[Cuddler API](https://platform.cuddler.ai/legal/data-processing) 和 [Stability AI](https://stability.ai/privacy-policy)。各家的保留期限、训练用途及退出机制不同，详见对应条目。
- **没有公开承诺，不等于已查实保存请求**：[七牛云用户协议](https://www.qiniu.com/agreements/user-agreement)将 AI 内容期限交由另行公布的政策决定；[Leonardo AI 的 Private Mode](https://intercom.help/leonardo-ai/en/articles/8044029-private-public-images) 控制作品是否公开，不是 ZDR 承诺。
- **不能一律列为“不支持”**：[MiniMax](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124) 可由 B2B 客户申请；[DeepSeek 境内开放平台 API](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) 的 ZDR 状态待核实；[FreeBuff](https://freebuff.com/privacy-policy) 标注 `2026-12-26` 生效的条款仅限部分模型或功能。

</details>

<br/>

<a id="核心结论速览"></a>

## 🧭 核心结论速览

| 核查维度 | 常见避坑要点 | 快速跳转 |
| :--- | :--- | :--- |
| **常见排除项** | `Batch`、`Files`、`Agents`、`RAG`、`Stateful` 有状态接口（如 Responses `store: true`），以及**免费 / 消费级套餐**通常不在 ZDR 范围内 | [双口径清单 →](./ZDR_SCAN.md#71-特别标注收费可-zdr--免费走非-zdr双口径清单) |
| **套餐与端点差异** | 同一厂商不同站点的条款可能完全不同（如智谱 `Z.ai` vs `bigmodel.cn`、腾讯混元国际站 vs 国内站） | [基础模型厂商 →](./ZDR_SCAN.md#二基础模型厂商--官方云-api) |
| **推理云与网关** | 必须逐项核对**平台自身留存**与**下游模型商留存**；部分平台需显式配置（如 Bedrock 设为 `none`、xAI 自助开启） | [推理云与网关 →](./ZDR_SCAN.md#三推理云--gpu-云--ai-网关) |
| **企业采购必查** | 签约前确认：是否默认 ZDR、是否含滥用监控日志例外、DPA 签署主体与数据存储区域 | [采购 6 问 →](./ZDR_SCAN.md#72-采购时的-6-个核查问题) |

> [!TIP]
> **推荐使用顺序**：① [高风险预警](#non-zdr) → ② [判定图例](./ZDR_SCAN.md#判定图例) → ③ [对应分类扫描表](./ZDR_SCAN.md) → ④ [采购 6 问](./ZDR_SCAN.md#72-采购时的-6-个核查问题)

<br/>

## 📂 完整扫描目录直达

| 章节 | 覆盖范围 | 快捷入口 |
| :--- | :--- | :--- |
| **图例 & §一** | 评级符号（`✅` / `🟢` / `🟡` / `❌` / `❓`）与 12 条风险留存提示 | [判定图例](./ZDR_SCAN.md#判定图例) · [风险与留存提示](./ZDR_SCAN.md#一风险与留存提示) |
| **§二 基础模型厂商** | OpenAI、Anthropic、Gemini / Vertex、Bedrock、Azure、国产大模型等 | [查看 §二 →](./ZDR_SCAN.md#二基础模型厂商--官方云-api) |
| **§三 推理云与网关** | Fireworks、Together、Groq、Baseten、Nebius、Modal、Vercel 等 | [查看 §三 →](./ZDR_SCAN.md#三推理云--gpu-云--ai-网关) |
| **§四 聚合器与中转** | OpenRouter、CometAPI、CodingPass、OpenKodo、第三方代理等 | [查看 §四 →](./ZDR_SCAN.md#四聚合器--中转--代理--第三方网关) |
| **§五 编程工具与订阅** | Cursor、Copilot、OpenCode、Amp、Devin、国产编程助手等 | [查看 §五 →](./ZDR_SCAN.md#五编程工具--订阅计划) |
| **§六 语音与创意工具** | ElevenLabs、AssemblyAI、Runway、Kling、Black Forest Labs 等 | [查看 §六 →](./ZDR_SCAN.md#六语音--音视频--图像工具) |
| **§七 – §九 核查与来源** | 双口径清单、采购 6 问、未知平台清单与官方原始链接 | [§七核查](./ZDR_SCAN.md#七特别标注与采购核查清单) · [§八未知](./ZDR_SCAN.md#八未知及不适用-zdr-判定的平台) · [§九来源](./ZDR_SCAN.md#九主要官方来源) |

<br/>

## 🕒 最近更新（Changelog）

| 日期 | 版本 | 核心变更摘要 |
| :---: | :---: | :--- |
| `2026-12-17` | **`v1.9.2`**<br/><sub>定向复核</sub> | [Raven 1 和 Juice 1 的输入风险](./ZDR_SCAN.md#openrouter-inputs)：评估日志和参考截图都可能带出私密信息。另核对 [Cline 托管服务过渡期](./ZDR_SCAN.md#cline-transition)：计划删除历史数据不等于请求零留存。 |
| `2026-12-16` | **`v1.9.1`**<br/><sub>定向复核</sub> | [Flash 1214 按入口对照](./ZDR_SCAN.md#flash-1214)：OpenKodo 已分别列明网关和上游均为 `0 天`；OpenCode Go 的留存表列出普通版，未单列 Fast。Go 的 Gemini Decision 2 标注不训练，但不承诺零留存。 |
| `2026-12-16` | **`v1.9`**<br/><sub>全渠道核实</sub> | 核实 §二–§八 全部厂商与官方来源，确认 Gemini Argon 迁移生效、Vercel `audited-zdr` 文档与 Baseten 审计标示、Novita ToS §10.2 ZDR、Portkey 更名及 Lambda 下线，并新增 HappyHorse（`❌`）等更新。 |

> 👉 **[📜 查看完整变更记录（CHANGELOG.md）](./CHANGELOG.md)**（含 `v1.0` 至 `v1.9.2` 全部迭代与两条并行 `v1.5` 记录）

<br/>

## 💬 纠错与免责声明

> [!NOTE]
> 1. **如何纠错**：请用 Issue 或 PR 提交修订，注明产品、套餐或端点，并附**官方原文链接**（不采纳第三方博客或导航站转述）。扫描表使用固定文件名原地更新；大版本以 Git Tag 留档（如 `v2026.11.28`）。
> 2. **合规免责**：本库整理公开资料，不构成法律或合规建议；采购前请以官方条款、DPA 和合同为准。
> 3. **中转风险**：使用第三方中转服务前请小额测试，避免大额预付。

<br/>

<div align="center">
  <sub>ZDR Compliance Quick Reference · 基于公开官方隐私政策与 DPA 文档整理 · <a href="https://github.com/jundestiny-bit/ZDR">jundestiny-bit/ZDR</a></sub>
</div>
