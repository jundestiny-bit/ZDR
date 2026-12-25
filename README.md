<div align="center">

<h1>🛡️ AI 服务零数据留存（ZDR）<br/>合规与风险速查</h1>

<p>
  <strong>查一家服务是否保留提示词、代码或输出，先看具体产品、套餐和调用方式。</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/最后更新-2026--12--25-1d4ed8?style=for-the-badge&labelColor=0f172a" alt="Last Updated" />
  <img src="https://img.shields.io/badge/版本-v1.18.2%20结构重构-0284c7?style=for-the-badge&labelColor=0f172a" alt="Version" />
  <img src="https://img.shields.io/badge/风险提示-12%20条-dc2626?style=for-the-badge&labelColor=0f172a" alt="Risks" />
  <img src="https://img.shields.io/badge/PR%20%2F%20Issue-Welcome-ea580c?style=for-the-badge&labelColor=0f172a" alt="PRs Welcome" />
</p>

<p>
  <a href="#non-zdr"><kbd><b>&nbsp;🚨 高风险预警&nbsp;</b></kbd></a>&nbsp;
  <a href="./ZDR_SCAN.md#一风险与留存提示"><kbd><b>&nbsp;📋 12 条明细&nbsp;</b></kbd></a>&nbsp;
  <a href="#核心结论速览"><kbd><b>&nbsp;🧭 核心结论&nbsp;</b></kbd></a>&nbsp;
  <a href="./ZDR_SCAN.md"><kbd><b>&nbsp;📊 全量扫描表&nbsp;</b></kbd></a>&nbsp;
  <a href="./CHANGELOG.md"><kbd><b>&nbsp;📜 变更日志&nbsp;</b></kbd></a>
</p>

<br/>

<table>
  <tr>
    <td align="center" width="25%">
      <h2>8 家</h2>
      <strong>🔴 极高 / 高风险</strong><br/>
      <sub>训练 · 转售 · 合规风险</sub>
    </td>
    <td align="center" width="25%">
      <h2>13 项</h2>
      <strong>⛔ 明确无 ZDR</strong><br/>
      <sub>长期或永久内容留存</sub>
    </td>
    <td align="center" width="25%">
      <h2>16 项</h2>
      <strong>⚠️ 局部 / 双口径</strong><br/>
      <sub>免费版 · 标准版陷阱</sub>
    </td>
    <td align="center" width="25%">
      <h2>12 条</h2>
      <strong>📋 风险与留存提示</strong><br/>
      <sub>同步自 ZDR_SCAN.md §一</sub>
    </td>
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

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>① 先避红线</strong><br/>
      <sub>直接查看下方 <strong>1.1 高风险（8 家）</strong>，涉及训练 / 转售或强合规风险的服务商严禁传入敏感代码与客户数据。</sub>
    </td>
    <td width="33%" valign="top">
      <strong>② 再查边界</strong><br/>
      <sub>展开 <strong>1.2（13 项）</strong>与 <strong>1.3（16 项）</strong>，确认免费档、遥测开关、端点参数与默认留存天数。</sub>
    </td>
    <td width="33%" valign="top">
      <strong>③ 签约核验</strong><br/>
      <sub>前往 <a href="./ZDR_SCAN.md">全量扫描表</a> 与 <a href="./ZDR_SCAN.md#72-采购时的-6-个核查问题">采购 6 问</a>，向厂商确认 DPA 签署主体与存储区域。</sub>
    </td>
  </tr>
</table>

<br/>

<a id="non-zdr"></a>

## 🚨 风险分层预警（同步自 [ZDR_SCAN.md](./ZDR_SCAN.md)）

### 1.1 🔴 极高 / 高风险：默认用于训练、可能转授 / 出售或强合规风险（8 家）

| 服务商 | 状态标签 | 关键事实（训练 / 转售条款） | 规避或替代建议 |
| :--- | :---: | :--- | :--- |
| **FreeBuff**<br/><sub>部分模型 / 功能</sub> | `🔴 极高`<br/><sub>`❌ / ❓`</sub> | [隐私政策](https://freebuff.com/privacy-policy)标明 `2026-12-26` 生效；特定模型 / 功能收集 Prompt、项目代码与 agent traces 用于训练并可能转授 / 出售 | **严禁传入敏感代码与客户数据**；通用 ZDR 范围待核 |
| **DeepSeek 开放平台 API**<br/><sub>中国境内开放平台</sub> | `🔴 极高`<br/><sub>`🟡 / ❓`</sub> | [开放平台隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html)（`2026-11-11` 生效）：除另有书面约定外，经加密与去标识化的输入 / 输出可能用于模型开发与训练；ZDR 状态待核实 | **敏感场景勿用**；改用已签署 ZDR 的推理云（Fireworks / Together / Baseten） |
| **DeepSeek Harness**<br/><sub>调用官方模型</sub> | `🟠 高`<br/><sub>`❌`</sub> | [独立隐私政策](https://www.deepseek.com/harness/privacy/)：保留对话历史，加密与去标识化后的输入输出可能用于训练 | 按 §九联系退出训练；关闭会话日志上传不能代替退出 |
| **Swarms Cloud**<br/><sub>Free / Pro / Premium / 按量</sub> | `🟠 高`<br/><sub>`❌`</sub> | 全档默认将 Agent 交互与补全用于训练 / 微调 / 评测并可能转授；「No Data Tracking」或邮件退出仅影响新数据 | **默认按非 ZDR 处理**；改用本地开源编排或 ZDR 直连 API |
| **DeepAI**<br/><sub>全站</sub> | `❌ 无 ZDR` | 收集 User Content 用于训练模型，且可向第三方出售 Identifiers 与 User Content | 仅可退出训练，**无 ZDR**；敏感任务禁用 |
| **Stability AI**<br/><sub>全站（非企业定制）</sub> | `❌ 无 ZDR` | `2026-09-30` 政策：Inputs / Outputs 用于训练 / 微调 / 评估（可在 Account Settings 退出），按合理必要保留 | **无 ZDR**；图像生成改用 Black Forest Labs Managed API |
| **美团 LongCat（龙猫）**<br/><sub>国内站</sub> | `❌ 无 ZDR` | 保留问答历史；去标识化的输入和回复可用于训练，拒绝训练需联系客服、无自助开关（[隐私政策](https://longcat.ai/privacy/zh/privacy-policy/)） | **勿用于内部业务数据**；无自助退出机制 |
| **商汤 SenseNova**<br/><sub>托管服务</sub> | `❌ 无 ZDR` | 服务期及约定缓冲期内存储业务数据，去标识化后可用于改进 / 开发模型 | 勿与私有化部署混为一谈；敏感场景仅限私有化 |

<br/>

<details>
<summary><strong>⛔ 1.2 明确无 ZDR：全站或托管服务存在长期内容留存（按留存期限排序 · 13 项）</strong></summary>

<br/>

| 服务商 | 状态标签 | 留存期限与关键事实 | 规避或替代建议 |
| :--- | :---: | :--- | :--- |
| **Gemini（Google Workspace）**<br/><sub>办公套件</sub> | `❌` | 独立端默认 **`18 个月`**；Gmail / Docs 侧栏默认**无限期**保留，非 API ZDR | 改用 Google Cloud Vertex / Agent Platform 并按项目配置 ZDR |
| **Cuddler API**<br/><sub>媒体生成</sub> | `❌` | 提示词与 Webhook 留 **`180 天`**、成片及上传文件 **`30 天`**、图片 / 语音 **`7 天`**；Kling 4.0 上游（Higgsfield）可训练 | 勿作 ZDR 网关；音视频改用 ElevenLabs Enterprise ZRM / LiveKit |
| **HappyHorse**<br/><sub>媒体生成</sub> | `❌` | 官方 `happyhorse.mov` [隐私政策](https://happyhorse.mov/zh/legal/privacy)（`2026-04-21`）：生成视频**留存至手动删除或注销**，并收集提示词 / 视频用于安全分类器训练与安全审查 | **无 ZDR**；敏感素材禁用 |
| **HiAPI**<br/><sub>聚合中转</sub> | `❌` | 持久文件至删除 / 静态文件**永久** / 临时文件 ≈ `7 天`，API 日志默认 **`90 天`** | **无 ZDR**；改用 OpenRouter ZDR / Requesty 组织级 ZDR |
| **Autom**<br/><sub>聚合中转 · `autom.dev`</sub> | `❌` | 完整 API 请求日志保留 **`90 天`**（3 个月），之后仅留 method / URL / 响应时间至合同结束 | **无 ZDR**；注意区分 `tryautom.com`（另一公司） |
| **dl.new**<br/><sub>聚合中转</sub> | `❌` | 免费层会话摘要与审核决定留 **`90 天`**；托管 DeepSeek 抽样留 **`7 天`**、标记会话留 **`90 天`**，部分上游允许训练 | 非端到端 ZDR；仅自带密钥直连按上游条款 |
| **七牛云**<br/><sub>国产云</sub> | `❌` | 无 AI 数据政策，服务终止前按协议留存；[推理监控日志导出](https://developer.qiniu.com/aitokenapi/13420/log-download-api)约 **`30 天`**，运营数据可用于改进服务 | **无 ZDR**；敏感业务勿直接托管 |
| **Langfuse**<br/><sub>可观测 / 网关</sub> | `❌ / 🟡` | 托管版无 ZDR（最短 **`3 天`**、删后备份 **`30 天`**），不训练 | 改用**开源自托管**版本隔离数据 |
| **RunPod**<br/><sub>GPU 云</sub> | `❌ / 🟡` | 无全平台 ZDR；Serverless `/run` 异步结果留 **`30 分钟`**、`/runsync` 留 `1–5 分钟` | 改用 CoreWeave / Crusoe / Baseten 等默认 ZDR 推理云 |
| **百度千帆**<br/><sub>国产云</sub> | `❌` | 无固定期限：输入 / 输出 / 知识文档虽不训练，但可为排障、风控、性能优化存储 | 仅**私有化部署**可绕开托管留存 |
| **PoYo / APIXO / Muapi / GlobalGPT**<br/><sub>聚合中转</sub> | `❌` | 均按账户存续期或「合理必要」长期留存内容 / 日志，无固定删除天数（PoYo / GlobalGPT 删号不自动清） | **全面避坑**，勿用于任何非公开数据 |
| **SCNet 国家超算互联网**<br/><sub>国产算力</sub> | `❌ / ❓` | 已在官方 CDN 检出[《隐私政策声明》PDF](https://mallcdn.accloud.cn/admin/%E9%9A%90%E7%A7%81%E6%94%BF%E7%AD%96%E5%A3%B0%E6%98%8E.pdf)（待人工直读正文），停用账号存储仍在、删户才删环境，无已核实零留存承诺 | 按无 ZDR 处理，敏感数据勿上云 |
| **Leonardo AI**<br/><sub>图像工具</sub> | `❌` | 无 ZDR；Private Mode 仅控制是否公开（关闭即公开到 feed 并授权 Leonardo 使用 / 分发） | 商业敏感设计改用 BFL Enterprise 专用实例 |

</details>

<details>
<summary><strong>⚠️ 1.3 局部陷阱与双口径非 ZDR：免费版 / 标准版 / 消费端不适用（16 项）</strong></summary>

<br/>

| 服务商 | 非 ZDR 陷阱范围 | 可用 ZDR 路径 / 替代方案 |
| :--- | :--- | :--- |
| **Morph** | 普通付费与免费档留存输入输出 **`≤ 30 天`**，独享端点不自动 ZDR；V4.2 新增特权访问模型（`-abliterated`）记录请求与使用情况 | 须另签[企业 ZDR 附录](https://www.morphllm.com/zdr)并按组织 / Key 启用（安全审查及特权模型另有例外） |
| **Inference.net** | 含广告免费/折扣模型（如 `*-with-ads`、`deepseek-v4.1-flash-with-ads`）**绕过 ZDR**，向广告商 Gravity 抽样发送完整请求/响应及 SHA-256 邮箱/IP；OTel 追踪独立留 **`30 天`** | 仅标准直连 Serverless 团队开关生效后不留存不训练（可校验 `models.json` 中 `zdrEligible === true`；OpenRouter 路由须传 `data_collection: "deny"` 与 `zdr: true`） |
| **Fortytwo** | `deepseek-v4.1-flash-1017:free` 收集输入输出并可训练，关联账户最长 `2 年` | 仅付费 ID `deepseek/deepseek-v4.1-flash-1017` 默认内容 ZDR |
| **Zro** | Free 每日赠额可留正文与日志，且不享受不训练承诺 | 付费套餐、用量包或 Zro Tokens 覆盖请求不留正文（短期缓存除外） |
| **RouterPlus** | 普通非专属端点默认加密留存请求正文 | 须在组织策略开启或使用专属 ZDR 路由 |
| **CommandCode** | 默认请求留存 **`30 天`**（非 ZDR）；`Muse Ember 1.1 Free` 已于 `12-15` 结束免费期 | 必须显式传 `CMD_ZDR=1` 或 `x-cmd-zdr: 1`（无合规上游则返回 `422`） |
| **OpenCode Console** | `Muse Ember 1.1 Free` / `Flint 1.1 Free` 留 **`30 天`**；`NVIDIA` 免费试用记录数据；`GPT-6.3 Astra`、`Claude Opus / Sonnet 5.6` 的 Console 请求留 `30 天` | 仅 Console 免费 `DeepSeek V4.1 Flash` / `Hy4 flash` 有供应商零留存承诺 |
| **OpenRouter** | [Raven 1 免费版和 Juice 1](./ZDR_SCAN.md#openrouter-inputs) 在使用 OpenRouter 凭证时，供应商公开端点不训练，但可能保留提示词 | [INTELLECT-4 免费版](https://openrouter.ai/prime-intellect/intellect-4:free) 会留存数据用于改进（付费 ZDR 选项另核）；未核实端点零留存前，只用合成轨迹和脱敏截图 |
| **Cline / ClinePass** | [托管过渡期](./ZDR_SCAN.md#cline-transition)内，[默认遥测](https://docs.cline.bot/enterprise-solutions/monitoring/telemetry#code-and-prompts)可含提示词和模型回复 | 可关闭遥测，推理留存另核上游条款 |
| **Muse Code** | [订阅版](https://dev.meta.ai/docs/muse-code/subscriptions#contributor-mode)在新设备首次交互时默认打开 Contributor，允许用代码等内容训练 | 逐台关闭；退出训练不等于 ZDR，直连须使用获批团队密钥（见扫描表 §二、§五） |
| **Claude Code** | Pro / Max 消费端非 ZDR | 商业 API 继承 Legacy ZDR；Enterprise 可启用独立组织级 Claude Code ZDR |
| **AWS Kiro** | Free / 个人付费默认可改进（可退出）且 Free 滥用留 **`60 天`** | 仅 Enterprise 不用于改进并支持日志入自有 S3（仍无完整 ZDR 开关） |
| **GitHub Copilot** | Free / Pro / Pro+ / Max 个人版默认可训练；Actions 会话留 `28 天` | 升级 Business / Enterprise 并关闭对应功能，注意云沙箱快照留存 |
| **Windsurf** | Free 版默认可能训练且**无退出通道** | 升级付费版并关闭训练，或 Enterprise 签 DPA |
| **阿里百炼国内订阅** | [服务协议 §5.2.2](https://terms.alicdn.com/legal-agreement/terms/common_platform_service/20230728213935489/20230728213935489.html) 授权存储并用于模型优化（Token Plan 个人 / Coding Plan） | [国际站企业工作区](https://www.alibabacloud.com/help/en/model-studio/data-retention-policy.md)开启 ZDR 后仅覆盖适用模型，**不支持的模型仍放行并按默认政策留存** |
| **Runway / Higgsfield / InVideo AI** | 标准 ToS §4.4（Runway）与 §2.3（Higgsfield）允许训练；InVideo 非 EEA / UK 默认可训练且日志留 `12 个月` | Runway 仅 [Enterprise](https://dev.runway.com/enterprise) 支持协议级 ZDR；Higgsfield / InVideo 无 ZDR |

</details>

<a id="风险与留存提示"></a>

> [!NOTE]
> **12 条「风险与留存提示」明细表**统一维护在 **[ZDR_SCAN.md §一](./ZDR_SCAN.md#一风险与留存提示)**（含 FreeBuff、DeepSeek、MiniMax、Swarms Cloud、Kling AI、百度千帆、智谱、腾讯混元、OpenDesign、硅基流动/七牛云/SCNet/商汤、HiAPI/Autom/InVideo 及 Fireworks 2026-11 事件），本页不再重复镜像。

<details>
<summary><strong>🔎 更多无公开 ZDR 承诺的服务，以及暂不能判定的情况</strong></summary>

<br/>

- **有内容留存或数据使用条款**：[PoYo、APIXO、Muapi、GlobalGPT、DeepAI、dl.new 托管路由](./ZDR_SCAN.md#四聚合器--中转--代理--第三方网关)、[Cuddler API](https://platform.cuddler.ai/legal/data-processing) 和 [Stability AI](https://stability.ai/privacypolicy)。各家的保留期限、训练用途及退出机制不同，详见对应条目。
- **没有公开承诺，不等于已查实保存请求**：[七牛云用户协议](https://www.qiniu.com/agreements/user-agreement)将 AI 内容期限交由另行公布的政策决定；[Leonardo AI 的 Private Mode](https://intercom.help/leonardo-ai/en/articles/8044029-private-public-images) 控制作品是否公开，不是 ZDR 承诺。
- **不能一律列为“不支持”**：[MiniMax](https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124) 常规国际站可由 B2B 客户申请，美国专属端点 `api-us.minimax.io` 则默认开启 ZDR；[DeepSeek 境内开放平台 API](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) 的 ZDR 状态待核实；[FreeBuff](https://freebuff.com/privacy-policy) 标注 `2026-12-26` 生效的条款仅限部分模型或功能。

</details>

<br/>

<a id="核心结论速览"></a>

## 🧭 核心结论速览

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚫 常见排除项</h3>
      <p><code>Batch</code>、<code>Files</code>、<code>Agents</code>、<code>RAG</code>、<code>Stateful</code> 有状态接口（如 Responses <code>store: true</code>），以及<strong>免费 / 消费级套餐</strong>通常不在 ZDR 范围内。</p>
      <a href="./ZDR_SCAN.md#71-特别标注收费可-zdr--免费走非-zdr双口径清单"><kbd>双口径清单 →</kbd></a>
    </td>
    <td width="50%" valign="top">
      <h3>🌍 套餐与端点差异</h3>
      <p>同一厂商不同站点的条款可能完全不同（如智谱 <code>Z.ai</code> vs <code>bigmodel.cn</code>、腾讯混元国际站 vs 国内站）。</p>
      <a href="./ZDR_SCAN.md#二基础模型厂商--官方云-api"><kbd>基础模型厂商 →</kbd></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>☁️ 推理云与网关</h3>
      <p>必须逐项核对<strong>平台自身留存</strong>与<strong>下游模型商留存</strong>；部分平台需显式配置（如 Bedrock 设为 <code>none</code>、xAI 自助开启）。</p>
      <a href="./ZDR_SCAN.md#三推理云--gpu-云--ai-网关"><kbd>推理云与网关 →</kbd></a>
    </td>
    <td width="50%" valign="top">
      <h3>📝 企业采购必查</h3>
      <p>签约前确认：是否默认 ZDR、是否含滥用监控日志例外、DPA 签署主体与数据存储区域。</p>
      <a href="./ZDR_SCAN.md#72-采购时的-6-个核查问题"><kbd>采购 6 问 →</kbd></a>
    </td>
  </tr>
</table>

<br/>

## 📂 完整扫描目录直达

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>图例 &amp; §一</strong><br/>
      <sub>评级符号（<code>✅</code> / <code>🟢</code> / <code>🟡</code> / <code>❌</code> / <code>❓</code>）与 12 条风险留存提示</sub><br/><br/>
      <a href="./ZDR_SCAN.md#判定图例"><kbd>图例</kbd></a> <a href="./ZDR_SCAN.md#一风险与留存提示"><kbd>§一 →</kbd></a>
    </td>
    <td width="33%" valign="top">
      <strong>§二 基础模型厂商</strong><br/>
      <sub>OpenAI、Anthropic、Gemini / Vertex、Bedrock、Azure、国产大模型等</sub><br/><br/>
      <a href="./ZDR_SCAN.md#二基础模型厂商--官方云-api"><kbd>查看 §二 →</kbd></a>
    </td>
    <td width="33%" valign="top">
      <strong>§三 推理云与网关</strong><br/>
      <sub>Fireworks、Together、Groq、Baseten、Nebius、Modal、Vercel 等</sub><br/><br/>
      <a href="./ZDR_SCAN.md#三推理云--gpu-云--ai-网关"><kbd>查看 §三 →</kbd></a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <strong>§四 聚合器与中转</strong><br/>
      <sub>OpenRouter、CometAPI、CodingPass、OpenKodo、第三方代理等</sub><br/><br/>
      <a href="./ZDR_SCAN.md#四聚合器--中转--代理--第三方网关"><kbd>查看 §四 →</kbd></a>
    </td>
    <td width="33%" valign="top">
      <strong>§五 编程工具与订阅</strong><br/>
      <sub>Cursor、Copilot、OpenCode、Amp、Devin、国产编程助手等</sub><br/><br/>
      <a href="./ZDR_SCAN.md#五编程工具--订阅计划"><kbd>查看 §五 →</kbd></a>
    </td>
    <td width="33%" valign="top">
      <strong>§六 语音与创意工具</strong><br/>
      <sub>ElevenLabs、AssemblyAI、Runway、Kling、Black Forest Labs 等</sub><br/><br/>
      <a href="./ZDR_SCAN.md#六语音--音视频--图像工具"><kbd>查看 §六 →</kbd></a>
    </td>
  </tr>
  <tr>
    <td colspan="3" align="center">
      <strong>§七 – §九 核查与来源</strong> &nbsp;<sub>双口径清单 · 采购 6 问 · 未知平台清单 · 官方原始链接</sub>&nbsp;&nbsp;
      <a href="./ZDR_SCAN.md#七特别标注与采购核查清单"><kbd>§七 核查</kbd></a>&nbsp;
      <a href="./ZDR_SCAN.md#八未知及不适用-zdr-判定的平台"><kbd>§八 未知</kbd></a>&nbsp;
      <a href="./ZDR_SCAN.md#九主要官方来源"><kbd>§九 来源</kbd></a>
    </td>
  </tr>
</table>

<br/>

## 🕒 最近更新

<table>
  <tr>
    <td width="160" valign="top"><code>2026-12-25</code><br/><strong>v1.18.2</strong> <sub>结构重构</sub></td>
    <td valign="top">继续精简 <code>ZDR_SCAN.md</code> 剩余超长行（OpenAI、AWS Bedrock、阿里百炼、Inference.net、Cloudflare AI Gateway、Perplexity）并将 <code>§九</code> 剩余 600–770 字符行全部拆细（无丢失事实与官方链接）。</td>
  </tr>
  <tr>
    <td width="160" valign="top"><code>2026-12-25</code><br/><strong>v1.18.1</strong> <sub>结构重构</sub></td>
    <td valign="top">重构三文件单一事实源：精简 <code>README.md</code>（移除重复 12 条明细表与旧历史）、清理 <code>ZDR_SCAN.md</code> 头部历史流水与重复红黑榜、拆行 <code>§九</code> 官方来源、折叠 <code>§7.4–§7.14</code> 专题（保留全部锚点）并精炼 5 个超长单元格。未增删合规评级与核心事实。</td>
  </tr>
  <tr>
    <td width="160" valign="top"><code>2026-12-25</code><br/><strong>v1.18</strong> <sub>全渠道核实</sub></td>
    <td valign="top">全量核实 §二–§八 及到期/未直读项（合并 <code>v1.13–v1.17</code>）：<strong>OpenRouter</strong> 上线 <strong>Verified ZDR</strong>（首日 127 款模型，Modal 首个季审）与金丝雀探测；<strong>CommandCode</strong> <code>crux-alpha:free</code> 延期至 <code>2027-01-05</code>；<strong>Anthropic / Cloud / Bedrock / Claude Code</strong> 同步 <code>Claude Opus 5.6</code> 与 <code>GPT-6.2 Cyber</code>；<strong>Fireworks</strong> 纠偏为面向所有账户；<strong>AssemblyAI</strong> 勘误 LLM Gateway 默认上游；<strong>Perplexity</strong> 排除表扩至 6 款；<strong>Cline</strong> 锁定删除日 <code>2027-02-12</code>；<strong>SiliconFlow</strong> 新增增强诊断 30 天；<strong>Kling</strong> 取得可读新版隐私政策。</td>
  </tr>
  <tr>
    <td width="160" valign="top"><code>2026-12-24</code><br/><strong>v1.17</strong> <sub>定向复核</sub></td>
    <td valign="top"><a href="./ZDR_SCAN.md#route-retention-dec24">四条实际路由的留存边界</a>：OpenRouter 的 Verified 筛选不能替代排除安全留存；OpenCode Go 的 Savant 留存 30 天；OpenKodo 更换 1214 上游并灰度自部署；Vercel Ultrafast 不继承普通版的独立审计资格。</td>
  </tr>
  <tr>
    <td width="160" valign="top"><code>2026-12-23</code><br/><strong>v1.16</strong> <sub>定向复核</sub></td>
    <td valign="top">区分 OpenRouter INTELLECT-4 付费 ZDR 与免费留存改进路线；新增 <a href="./ZDR_SCAN.md#tinfoil-tee-boundary">Tinfoil 直连 / OpenRouter TEE</a> 的信任边界与缓存、元数据例外；Verified ZDR 不等于所有节点独立审计。</td>
  </tr>
  <tr>
    <td width="160" valign="top"><code>2026-12-22</code><br/><strong>v1.15</strong> <sub>定向复核</sub></td>
    <td valign="top">更正 <a href="https://docs.subq.ai/using-the-api/file-inputs/#choose-a-method">SubQ 内联 PDF / Word</a> 通常在 60 天内删除，不适用于 Files 上传或已保存的会话。区分 OpenCode Console 的 Claude 5.6 路由与 Anthropic 直连 Opus 5.6 的留存条件。</td>
  </tr>
</table>

<p align="right">
  <a href="./CHANGELOG.md"><kbd><b>&nbsp;📜 查看完整变更记录（CHANGELOG.md）→&nbsp;</b></kbd></a>
</p>

<br/>

## 💬 纠错与免责声明

> [!NOTE]
> 1. **如何纠错**：请用 Issue 或 PR 提交修订，注明产品、套餐或端点，并附**官方原文链接**（不采纳第三方博客或导航站转述）。扫描表使用固定文件名原地更新；大版本以 Git Tag 留档（如 `v2026.11.28`）。
> 2. **合规免责**：本库整理公开资料，不构成法律或合规建议；采购前请以官方条款、DPA 和合同为准。
> 3. **中转风险**：使用第三方中转服务前请小额测试，避免大额预付。

<br/>

<div align="center">
  <sub><strong>ZDR Compliance Quick Reference</strong> · 基于公开官方隐私政策与 DPA 文档整理 · <a href="https://github.com/jundestiny-bit/ZDR">jundestiny-bit/ZDR</a></sub>
</div>
