# 05 · Dots（OpenAI）材料库

**一句话现状**：41 行登记、40 份 `ok`、合计 82.8 万字符（其中系统卡 PDF 与同文档网页版各算一份，去重后约 57.9 万）；官方 11 / 媒体 17 / 社区 7 / 访谈 4（3 份 ok）/ 融资·监管 2。Dots 是八个产品里证据链最"官方"的一条——系统卡 dots 附录、帮助中心 FAQ、状态页事故都拿到了原文；硬缺口是**没有任何任务级用量、留存与收入数据**，且 Axios 采访被拦。

抓取日：2026-11-23。所有文件在 `raw/`，编号即档案号，字段见 `sources.csv`。

---

## 1. 材料地图

### official（11，全部 ok）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| dots-001 | 2026-09-29 | Introducing dots | `raw/2026-09-29-openai-blog-introducing-dots-openai.html` | 发布原文：自主运行、独立云电脑、连接器、审批与 Auto-review、Agent 365、Pro 500；11-03 更新加入 Terra 路由 |
| dots-002 | 2026-09-29 | How we build safety, security, and privacy into dots | `raw/2026-09-29-openai-blog-how-we-build-safety-security-and-privacy-i.html` | 安全设计原文：主动研究只读、动作需审批、凭据不进上下文 |
| dots-003 | 2026-09-29 | GPT-6 Astra System Card（176 页 PDF，含 Appendix B: dots） | `raw/2026-09-29-openai-deployment-safety-gpt-6-astra-system-card-dots.pdf` | 长任务风险曲线的唯一原始出处：5→10 步链式任务，边界问题标记率 8.6%→19.7% |
| dots-004 | 2026-09-03 | GPT-6 Astra System Card 网页版 | `raw/2026-09-03-openai-deployment-safety-gpt-6-astra-system-card-openai-deployment.html` | 同一文档的可检索 HTML（同一材料的不同格式，未重复计数） |
| dots-005 | 未知 | Getting started with your dot | `raw/0000-00-00-openai-help-getting-started-with-your-dot.html` | 官方上手口径：建 dot、连应用、审批与记忆开关 |
| dots-006 | 未知 | Dots privacy, security, and safety FAQs | `raw/0000-00-00-openai-help-dots-privacy-security-and-safety-faqs.html` | 断连不删已学内容、删记忆只能删 dot、注入防护"不能消除"、短信走 Linq 非端到端加密 |
| dots-007 | 未知 | ChatGPT 定价页（Pro 500 / Astra Ultrafast） | `raw/0000-00-00-openai-chatgpt-pricing-pro-500.html` | 只能证明 Pro 500 与 Ultrafast 加价；**页面正文没有 dots 字样**，不能用来证明 dots 计价 |
| dots-008 | 2026-11-17 | ChatGPT Model Release Notes | `raw/2026-11-17-openai-help-chatgpt-model-release-notes-gpt-6-2-astra.html` | GPT-6 / 6.1 Sol / 6.1 Terra / 6.2 Astra 的时间与定价，用于判定 dots 可用模型 |
| dots-009 | 2026-09-01 | Path to Astra: critical capabilities and frontier safeguards | `raw/2026-09-01-openai-blog-path-to-astra-critical-capabilities-and-fr.html` | Astra 的网络安全 Critical 判定与前沿防护栈，dots 所依赖模型的安全语境 |
| dots-038 | 2026-11-12 | OpenAI Status 事故记录 | `raw/2026-11-12-openai-status-openai-status-elevated-errors-affecting-lo.html` | 官方状态页把 dots 列为受影响组件（与 Login/Work/Space/Sites 同列），事故有官方时间戳 |
| dots-039 | 2026-11-13 | Addendum to GPT-6 Astra System Card: GPT-6.1 Terra | `raw/2026-11-13-openai-deployment-safety-addendum-to-gpt-6-astra-system-card-gpt-6.pdf` | Terra 的安全定级与同一套防护栈——解释 11-03 起把任务路由给便宜模型为何不降安全基线 |

### interview（4 登记 / 3 ok）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| dots-011 | 2026-10-26 | How OpenAI turned its coding tools into dots | `raw/2026-10-26-techcrunch-how-openai-turned-its-coding-tools-into-do.html` | TechCrunch Disrupt 台上访谈成稿：Embiricos 承认"用 Codex 也能实现大部分功能"，卖点是重新包装 |
| dots-023 | 2026-10-04 | Lenny's Podcast：Tibo Sottiaux | `raw/2026-10-04-lennys-podcast-openai-s-head-of-chatgpt-we-re-entering-a.html` | 负责人访谈逐字稿：用户不该理解模型与 reasoning effort、loops/graphs 是过渡、dot 在发布会前 5 分钟发现故障 |
| dots-034 | 2026-10-01 | Sources with Alex Heath：Dots lead | `raw/2026-10-01-iheart-sources-openai-s-dots-lead-on-the-future-of-chatgp.html` | 45 分钟深访的单集页：为何 dot 要有自己的电脑、跨入口共享上下文、默认先问再做 |
| dots-042 | 2026-09-30 | Axios：OpenAI debuts dots… | （无文件，`blocked`） | 关键引语（可代拟不可代发、重大金融交易交还用户）仅从转述可得，见第 5 节 |

### media（17，全部 ok）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| dots-010 | 2026-10-07 | WIRED：Mine Said It Loved Me | `raw/2026-10-07-wired-openai-wants-its-new-agent-to-run-your-lif.html` | 记者数周实测：买沙发、记错名字、captcha 失败、情感粘性 |
| dots-012 | 2026-11-05 | Fortune：the price of privacy and of compute | `raw/2026-11-05-fortune-openai-s-dots-are-coming-up-against-the-pr.html` | 第三方同意（Whittaker）与算力成本双重压力；Huet 称 Terra 价格约为 Astra 十分之一 |
| dots-013 | 2026-11-03 | Fortune：OpenAI admits dots are compute-heavy | `raw/2026-11-03-fortune-musk-says-grok-bot-s-costs-are-unsustainab.html` | 指定必入库：Adam Fry 承认 "on the compute heavy side"，同日上线自动任务路由 |
| dots-014 | 2026-09-29 | SiliconANGLE：launch 报道 | `raw/2026-09-29-siliconangle-openai-launches-dots-always-on-ai-agents-i.html` | 发布日技术侧：云电脑、4000+ 连接器、Agents API 与定价同场 |
| dots-018 | 2026-09-30 | The New Stack：boundary problem rate doubled | `raw/2026-09-30-thenewstack-the-new-stack-openai-s-dots-boundary-probl.html` | 对系统卡附录的技术解读，是 8.6%→19.7% 在媒体侧扩散的源头 |
| dots-019 | 2026-10-06 | NeuralTrust：ChatGPT Agent Security | `raw/2026-10-06-neuraltrust-neuraltrust-chatgpt-agent-security-what-do.html` | 安全厂商视角：影子 Agent、54% 组织有未授权 Agent（厂商赞助，方向性） |
| dots-021 | 2026-09-30 | 极客公园/快科技：除了更贵的订阅和砍半的额度 | `raw/2026-09-30-mydrivers-openai-devday.html` | 中文价格表：Pro 倍数、Pro 200 缩减、Ultrafast 8 倍速度/6 倍 API 价 |
| dots-022 | 2026-09-30 | 36Kr/新智元（英）：dots officially on duty | `raw/2026-09-30-36kr-openai-s-24-7-online-dots-officially-on-du.html` | Astra $10/$50 每百万 token、缓存输入 $1、当时无模型选择器 |
| dots-024 | 2026-10-28 | the-decoder：DevDay in Berlin | `raw/2026-10-28-the-decoder-devday-berlin-dots-europa.html` | Huet 称与监管沟通后"数周内"更广进入欧洲；EEA/瑞士/英国 Pro 被排除 |
| dots-025 | 2026-09-30 | mixed-news：EEA/CH/UK excluded | `raw/2026-09-30-mixed-news-openai-s-new-always-on-chatgpt-dots-exclud.html` | 区域限制、18 岁下限、Business Premium 例外、Enterprise 默认关闭 |
| dots-028 | 2026-10-12 | 1 Million Dots Are Working | `raw/2026-10-12-aiindustrytoday-openai-says-1-million-dots-are-working-for.html` | 官方唯一的规模数字（创建量，非 DAU、非留存） |
| dots-029 | 2026-09-29 | Forkast：$500 Agent Play | `raw/2026-09-29-forkast-openai-500-agent-play.html` | 把 Pro 500 读成"自主 AI 的第一个真实价签"：12 亿周活、4000+ 应用 |
| dots-035 | 2026-10-27 | Infobae（转 TC）：支付洽谈 | `raw/2026-10-27-infobae-openai-busca-ampliar-su-nuevo-asistente-do.html` | Embiricos：与多家支付处理商"深入"洽谈；同时引 Axios 的默认需批准口径 |
| dots-036 | 2026-10-27 | TechBeat：Codex → $100 assistant | `raw/2026-10-27-techbeat-openai-dots-turns-codex-into-a-100-always.html` | "把 Codex 重包装成 100 美元/月主动助手"，列隐私/权限/时机/支付四类待解问题 |
| dots-037 | 2026-10-24 | Economic Times：Embiricos 小传 | `raw/2026-10-24-economictimes-openai-acquired-his-startup-in-2024-now-al.html` | 人物线：Multi（2024 被收购）→ Codex → dots |
| dots-040 | 2026-09-29 | Mallory：Dots + Space 企业视角 | `raw/2026-09-29-mallory-openai-launches-dots-agents-and-chatgpt-co.html` | specialist dots 用组织配发身份/凭据、计划接 Agent 365 的第三方核对 |
| dots-041 | 2026-09-30 | c114/36Kr：发布会现场翻车 | `raw/2026-09-30-c114-36kr-openai-ai-dots-meta-muse.txt` | "Dottie"演示无响应、语音卡顿；同场 Meta 收盘涨 3.24% |

### community（7，全部 ok）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| dots-016 | 2026-11-16 | Dots repeatedly stop responding | `raw/2026-11-16-openai-community-openai-developer-community-chatgpt-dots-re.html` | 发布 7 周后仍"反复不响应、删除重建无效" |
| dots-017 | 2026-10-06 | tenten：One Per User, No Five-Dot Team | `raw/2026-10-06-tenten-tenten-one-per-user-no-five-dot-agent-team.html` | 一号一 dot，多 dot 协作团队尚未可用，与"specialist dots"叙事有落差 |
| dots-020 | 2026-10-25 | Ask HN：Dots intercept SSL? | `raw/2026-10-25-hackernews-ask-hn-are-people-aware-openai-dots-interc.txt` | 云代理要求信任 OpenAI CA 才能用独立 Firefox 配置；OP 因此退订（站点直连超时，经 HN Algolia 取全文） |
| dots-030 | 2026-09-30 | 别长时间和 Dot 通话 | `raw/2026-09-30-openai-community-don-t-stay-on-calls-with-chatgpt-dots-for.html` | dot 有独立且不透明的用量上限（"Your Dot is resting…"），无用量计量 |
| dots-031 | 2026-11-05 | iPhone 首次体验：已读不回 | `raw/2026-11-05-openai-community-first-use-ux-feedback-iphone-dot-is-acting.html` | 台湾用户繁中"介紹你自己"连续失败、无提示、重装无效 |
| dots-032 | 2026-10-02 | 自建同款要花多少 | `raw/2026-10-02-juejin-openai-700-ai.html` | 自养 7×24 agent 一个多月的真实账单 vs 100/500 美元档 |
| dots-033 | 2026-10-19 | 用户实测：界面好评、系统很糟 | `raw/2026-10-19-airebao-openai-dots.html` | 转述 @koltregaskes 逐条差评：工具连不上、忘任务清单、几乎无主动性 |

### filing（2，全部 ok）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| dots-026 | 2026-09-30 | FTC opens probe into OpenAI/Anthropic | `raw/2026-09-30-digwatch-ftc-opens-probe-into-openai-anthropic-and.html` | dots 发布次日，FTC 确认行业性调查、拟发 civil investigative demands；首个针对"失控 Agent"的联邦动作 |
| dots-027 | 2026-10-31 | OpenAI 下修募资至 200 亿美元 / 1.25 万亿估值 | `raw/2026-10-31-uanalyze-openai-ai-1-25.html` | 融资目标与估值双降，解释重算力产品在 2026Q4 的资本约束 |

---

## 2. 时间线（≥10 条，均可回指到本库文件）

| 日期 | 事件 | 出处 |
|---|---|---|
| 2024 | OpenAI 收购 Multi，Embiricos 加入（后任 Codex 产品负责人） | dots-037 |
| 2026-09-01 | Path to Astra：Astra 网络安全定级 Critical、防护栈公开 | dots-009 |
| 2026-09-03 | GPT-6 Astra 系统卡封面日期（此时尚无 dots 附录） | dots-003 |
| 2026-09-29 | DevDay 发布 dots；同日系统卡追加 Appendix B: dots、更新释放说明；现场演示卡顿 | dots-001 / 003 / 041 |
| 2026-09-30 | 区域限制成文：EEA/瑞士/英国 Pro 排除、18+、Enterprise 默认关；FTC 确认对 OpenAI 等展开调查；媒体解读 8.6%→19.7%；中文价格表出炉 | dots-025 / 026 / 018 / 021 |
| 2026-10-01 | Sources 播客（Embiricos 深访）；36Kr 英文明确定价 | dots-034 / 022 |
| 2026-10-04 | Lenny 播客：Tibo 谈"用户不该理解模型"、dot 提前 5 分钟报故障 | dots-023 |
| 2026-10-06 | 开发者实测：一号一 dot，多 dot 团队不可用 | dots-017 |
| 2026-10-12 | Tibo 称 100 万个 dot 在跑 | dots-028 |
| 2026-10-25 | HN 曝云浏览器要求信任 OpenAI CA | dots-020 |
| 2026-10-26 | TechCrunch Disrupt：承认 Codex 已能做大部分事 | dots-011 |
| 2026-10-27 | Embiricos 在 Disrupt 透露与多家支付处理商"深入"洽谈 | dots-035 |
| 2026-10-28 | 柏林 DevDay：Huet 称与监管沟通后"数周内"更广进入欧洲 | dots-024 |
| 2026-10-30/31 | 募资目标由 300 亿降至约 200 亿美元、估值 1.4 万亿降至 1.25 万亿 | dots-027 |
| 2026-11-03 | dots 接入 GPT-6.1 Terra + 自动任务路由；Fry 承认 compute heavy | dots-001 / 013 |
| 2026-11-05 | Fortune 谈隐私与算力双价；iPhone 端首次体验失败投诉 | dots-012 / 031 |
| 2026-11-12 | 官方状态页事故：登录/Work/dots/Space/Sites 同时受影响 | dots-038 |
| 2026-11-13 | Terra 系统卡附录发布（安全定级与防护栈） | dots-039 |
| 2026-11-16 | 社区：dot 反复不响应、删除重建无效 | dots-016 |
| 2026-11-17 | GPT-6.2 Astra / Sol 发布（是否进入 dots 未公开） | dots-008 |

---

## 3. 一手材料清单

**官方原文（可直接引用）**
- 发布与安全设计：`dots-001`、`dots-002`、`dots-009`
- 系统卡：`dots-003`（PDF，Appendix B 为 dots 专章）、`dots-004`（网页版）、`dots-039`（Terra 附录）
- 帮助中心：`dots-005`、`dots-006`
- 发布说明与状态：`dots-008`、`dots-038`
- 定价：`dots-007`（仅 Pro 500/Ultrafast，**不含 dots 字样**）

**访谈（团队长/负责人）**
- Tibo Sottiaux（ChatGPT & Codex 负责人）：`dots-023`
- Alexander Embiricos（dots 产品负责人）：`dots-011`（Disrupt 台上）、`dots-034`（Sources 播客）；`dots-042`（Axios，仅登记未取到）

**监管 / 融资**
- FTC 调查：`dots-026`
- 募资下修：`dots-027`

---

## 4. 受限清单

| 编号 | 状态 | 站点 | 原因与处理 |
|---|---|---|---|
| dots-042 | `blocked` | axios.com | 直连 `ERR_CERT_COMMON_NAME_INVALID`、web_fetch 亦失败（Cloudflare）；仅登记 URL，关键引语只能从 `dots-035`／转述侧核对，未伪造正文 |
| （未入库） | — | news.ycombinator.com | 站点直连 40s 超时；改用 HN Algolia API 取回完整帖与回复，存为 `.txt`（`dots-020`），首行标注来源与取回方式 |
| （未入库） | — | podscan.fm | 取 Sources 单集转录时不可达；改取 iHeart 官方分发页（`dots-034`），无逐字稿，已在 notes 写明 |
| （未入库） | — | economictimes.indiatimes.com 主域 / printarticle | 主域超时、print 版 000；改用 AMP 版成功（`dots-037`） |
| （未入库） | — | zhiding.cn、eet-china、brandstar、spbo 等 | 均为 TechCrunch 中文/多语转载（同篇镜像），按"同一篇只存一份"未入库 |

---

## 5. 缺口（明知没找到）

1. **dots 的官方定价/计费页**。ChatGPT 定价页（`dots-007`）正文没有 dots 字样；帮助中心里也没有独立的 dots 计费条目（探测 20001520–20001545 只命中 FAQ 与上手两篇）。"Enterprise 2027-01-14 起按工作类型计费"目前只有二手说法。
2. **任务级使用数据**。没有"每席位每月完成并被接受的任务数"、留存、转化、ARR 的任何官方数字；唯一规模数字是"100 万个 dot"（`dots-028`），且为创建量口径。
3. **Axios 采访原文**（`dots-042`）。"可代拟不可代发""重大金融交易交还用户"这两句是全库最关键的权限口径，却只能靠 `dots-035` 与第三方转述复核。
4. **社区侧的第二来源**。Reddit / X 原帖与 App Store 评论文本没取到（HN 用 API 绕过、OpenAI 官方社区拿到了 3 条），所以"用户实际满意度"仍以论坛帖为主，样本偏技术用户。
5. **组织与成本结构**。dots 团队规模、单 dot 月均 token 消耗、云电脑算力/存储成本、Auto-review 的算力占比，官方从未披露；也没有 OpenAI 的融资原始文件（`dots-027` 是 FT/WSJ 报道的转述）。
