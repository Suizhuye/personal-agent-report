# 07 · Instinct（Spear Street Technology）

## 一句话现状

Instinct 是"零界面"个人 Agent 的代表：没有 App、没有新界面，只有自己的电话号码、邮箱和一台云端电脑，用户用 iMessage/WhatsApp/邮件/电话把事丢给它。到 2026-11 它已经跑出"成立约一年、14 人、一个月内估值 25 亿 → 100 亿美元、年化交易额约 10 亿美元"的曲线，同时也经历四类事故：条款危机（8 月）、推荐变带货（9 月）、网站集体关门（10 月）、WhatsApp 通道断线（11 月）。

本库共 32 行、30 份全文、约 35.3 万字符（按去空白字符计，HTML 含页面导航等噪声），自 2023-03 的论文到 2026-11-17 的条款修订，覆盖官方原文、唯一一场长访谈的三种载体、13 份媒体报道（含 2 份任务级实测）与 3 条社区真实发言。

---

## 材料地图

> 编号 · 日期 · 标题 · 本地文件 · 一句话价值。所有 `raw/` 文件均按 `YYYY-MM-DD-<publisher>-<slug>.<ext>` 命名，字符数为去空白字符。

### 官方（7 份，含 1 份 partial）

- **instinct-001** · 2026-11-17 · [Instinct Terms of Service（2026-11-17 修订）](raw/2026-11-17-instinct-terms-of-service-2026-11-17.html) · 51,329 字 · 责任上限条款原文："TOTAL LIABILITY … SHALL NOT EXCEED THE GREATER OF ONE HUNDRED DOLLARS ($100.00), OR THE AMOUNT YOU PAID … IN THE PAST SIX (6) MONTHS"——"后果归属"争议的原始文本。
- **instinct-016** · 2026-11-17 · [Instinct Privacy Policy（2026-11-17 修订）](raw/2026-11-17-instinct-privacy-policy-2026-11-17.txt) · 32,048 字 · 数据留存、训练用途、断开第三方账号后仍保留的范围（原文为服务端渲染 HTML，正文以 `.txt` 落盘）。
- **instinct-032** · 2026-11-23 · [Instinct 官网首页首屏文案](raw/2026-11-23-instinct-homepage-first-screen.txt) · 462 字 · `partial`：官网是 JS 单页应用（HTML 仅 ~1.6KB），渲染后只能读到"there are no new interfaces"这一句产品主张。
- **instinct-028** · 2026-09-28 · [C 轮新闻稿全文（BusinessWire 原稿的全文转载）](raw/2026-09-28-natlawreview-series-c-release-fulltext.html) · 7,901 字 · 官方口径原文：10 亿美元 C 轮、红杉/Benchmark/Coatue、Shinn 原话、"still in early access"。
- **instinct-002** · 2026-10-06 · [Decagon × Instinct 开源 PACT 1.0](raw/2026-10-06-decagon-pact-protocol-launch.html) · 8,127 字 · 协议发布的官方说明：Agent 如何向商家出示用户授权的凭证。
- **instinct-017** · 2026-10-06 · [openpactprotocol.org（PACT 1.0 规范站）](raw/2026-10-06-openpactprotocol-pact-spec-site.html) · 29,893 字 · 规范正文：签名请求格式、权限授予范围、与 A2A/OAuth 的关系。
- **instinct-018** · 2026-10-01 · [openpactprotocol 参考实现（GitHub）](raw/2026-10-01-github-pact-reference-repo.html) · 4,966 字 · Apache-2.0 参考实现 + 一致性测试，证明 PACT 不是纸面倡议。

### 访谈（3 份，实为同一场 EP.493 的三种载体）

- **instinct-003** · 2026-09-28 · [Invest Like the Best EP.493 - Instinct: The Personal Agent（节目页）](raw/2026-09-28-colossus-invest-like-the-best-ep493.html) · 5,245 字 · 官方节目页：Shinn 首次长访谈，日增 10%、信任信用卡要几周、算力提前量、拒绝广告模型。
- **instinct-030** · 2026-09-28 · [EP.493 逐句转录摘要（带时间戳）](raw/2026-09-28-teahose-ep493-transcript-summary.html) · 18,774 字 · 按话题切段并附时间戳与逐句引用，用于核对节目页之外的原话（同一集，非独立访谈）。
- **instinct-031** · 2026-09-30 · [人人都是产品经理：对话 Instinct 创始人](raw/2026-09-30-woshipm-founder-dialogue.html) · 22,970 字 · 中文深度整理：自研推理管线压成本、"AI 版苹果商店"的终局设想（同一集的中文再加工）。

### 媒体（13 份）

- **instinct-005** · 2026-08-24 · [TechCrunch：条款危机首发报道](raw/2026-08-24-techcrunch-privacy-terms-crisis.html) · 8,772 字 · "perpetual and irrevocable"授权、删号后仍留 Gmail 记录、断开后仍读邮件；公司当时不回应。
- **instinct-006** · 2026-09-30 · [TechCrunch：Selections 引发反感](raw/2026-09-30-techcrunch-selections-ick.html) · 6,514 字 · 上线即翻车：用户把"推荐"读成"带货"，零界面下商业化直接消耗信任。
- **instinct-013** · 2026-08-26 · [TechCrunch：B 轮 2.5 亿美元 @ 25 亿美元](raw/2026-08-26-techcrunch-series-b-2-5b.html) · 3,475 字 · C 轮前的融资基线与"累计 3.5 亿美元"的出处。
- **instinct-019** · 2026-09-28 · [TechCrunch：C 轮 10 亿美元 @ 100 亿美元](raw/2026-09-28-techcrunch-series-c-1b-10b.html) · 4,807 字 · C 轮的第三方报道，可与新闻稿逐条互校。
- **instinct-004** · 2026-10-09 · [The Verge：过去两周多的实测](raw/2026-10-09-theverge-instinct-hands-on-two-weeks.html) · 12,846 字 · "held its own"（对比 Muse 与 Dots），但漏掉弹窗里的前置条件、把"已提交"当"已确认"。
- **instinct-007** · 2026-10-17 · [The Verge：网站对 agent 关门](raw/2026-10-17-theverge-websites-block-ai-agents.html) · 10,413 字 · 入口供给收缩：Yelp 只允许付费数据授权项目的 agent、达美禁止 agent 代订票、JPMorgan Chase 亦在收紧。
- **instinct-008** · 2026-11-02 · [Moneycontrol：WhatsApp 通道中断与恢复](raw/2026-11-02-moneycontrol-whatsapp-outage-restored.html) · 11,639 字 · 官方归因"配置错误导致向服务商付款中断"——借来的入口没有冗余。
- **instinct-009** · 2026-09-30 · [Fortune：23 岁的 Noah Shinn](raw/2026-09-30-fortune-meet-noah-shinn.html) · 8,392 字 · 创始人画像与时间锚点：辍学、Sierra 出身、对标 Meta Muse。
- **instinct-010** · 2026-09-28 · [PYMNTS：一个月估值四倍](raw/2026-09-28-pymnts-valuation-quadruples.html) · 4,808 字 · 估值与早期增长数据的转引来源（邀请制、日增约 10%）。
- **instinct-011** · 2026-09-29 · [Yahoo Finance/Moneywise：14 个人、100 亿美元](raw/2026-09-29-yahoo-fourteen-people-10b.html) · 5,156 字 · 外界对"人均估值"最集中的一次量化。
- **instinct-012** · 2026-10-12 · [虎嗅/澎湃：33 天估值破百亿](raw/2026-10-12-thepaper-33-days-to-10b.html) · 5,465 字 · 中文一手梳理：融资时间线、团队构成、算力支出占比。
- **instinct-020** · 2026-10-13 · [虎嗅/澎湃：14 人小团队，叫板 Meta](raw/2026-10-13-thepaper-14-people-vs-meta.txt) · 4,256 字 · 14 人如何分工、为何不做 App（原站 HTML 略低于 15KB 阈值，取全文存 `.txt`）。
- **instinct-029** · 2026-10-10 · [36氪/硅基观察Pro：5 个非共识观点](raw/2026-10-10-36kr-five-nonconsensus-views.html) · 6,039 字 · 中文逐点拆解 EP.493：三周 40% 交卡、敏感信息用户留存约 80%、人均年化交易近 1 万美元。
- **instinct-021** · 2026-10-07 · [DY Playbook：给 100 亿美元助理 20 个真实任务（全文转录）](raw/2026-10-07-viewrankai-dy-playbook-20-tasks.txt) · 6,459 字 · 20 任务四轮实测：四种结局（自办/协助/失败/自作主张）+ 把"占用我多少分钟"计入成本；作者自述不给主邮箱、只用一次性卡。

### 社区（3 份）

- **instinct-026** · 2026-08-27 · [X 上关于 Instinct 的当日原帖与回复（第三方整理，48 帖）](raw/2026-08-27-instinctonx-x-posts-compilation-0827.html) · 28,811 字 · 早期口碑两极："最顺滑的上手" vs "就是 Claude 套壳 + 一直在推销"。
- **instinct-023** · 2026-09-08 · [HN：驱动移动 agent 的 VM（Instinct、Claude Code）](raw/2026-09-08-hn-vms-mobile-agents.txt) · 5,293 字 · 技术社区质疑"每用户一台 VM"的成本与安全边界。
- **instinct-022** · 2026-10-02 · [HN：有人用过 Instinct 吗](raw/2026-10-02-hn-has-anyone-tried.txt) · 807 字 · 真实用户：信用卡被风控冻结、权限模型卡住 Obsidian/GitHub 接入、"花的时间比省的多"。

### 融资 / 监管（2 份 ok + 1 份 blocked）

- **instinct-013** · 2026-08-26 · B 轮（TechCrunch） · 见媒体段。
- **instinct-019** · 2026-09-28 · C 轮（TechCrunch） · 见媒体段。
- **instinct-027** · 2026-09-28 · BusinessWire C 轮新闻稿原始地址 · `blocked`（无文件）· DataDome 拦截，全文见 instinct-028。

### 学术（2 份）

- **instinct-014** · 2023-03-20 · [Reflexion（arXiv:2303.11366）](raw/2023-03-20-arxiv-reflexion-paper.html) · 4,378 字 · Shinn 一作：用语言化反思替代权重更新，是"agent 要会自我纠正"主张的学术原点。
- **instinct-015** · 2024-06-17 · [τ-bench（arXiv:2406.12045）](raw/2024-06-17-arxiv-tau-bench.html) · 3,817 字 · Shinn 二作：gpt-4o 级 agent 任务成功率 <50%、零售 pass^8 <25%——"20 步 95% 单步 = 36% 全对"的论文来源。

### 第三方报告（2 份）

- **instinct-024** · 2026-09-27 · [Multiples：估值与融资档案](raw/2026-09-27-multiples-valuation-profile.html) · 16,498 字 · 逐轮金额、领投方、估值，用于核对"累计 3.5 亿美元"等口径。
- **instinct-025** · 2026-10-03 · [cubxxw：Instinct 怎样让人愿意再次委托](raw/2026-10-03-cubxxw-delegation-field-notes.html) · 12,990 字 · 把用户自述按"截图/自述/无凭证"分级，是本库最严格的一次二次核验示范。

---

## 时间线

| 日期 | 事件 | 本库证据 |
|---|---|---|
| 2023-03-20 | Reflexion 提交 arXiv（Shinn 一作，后发表于 NeurIPS 2023） | instinct-014 |
| 2024-06-17 | τ-bench 提交 arXiv（Shinn 二作）：gpt-4o 级 agent 任务成功率 <50% | instinct-015 |
| 2025 | 公司主体 Spear Street Technology 成立，Shinn 离开 Sierra 创业 | instinct-024、instinct-012 |
| 2026-02 | 产品进入私测（邀请制） | instinct-010 |
| 2026-08-21~22 | 条款"永久且不可撤销"授权截图在 X 上扩散，用户实测删不掉 Gmail 记录 | instinct-005 |
| 2026-08-24 | TechCrunch 首发隐私与安全争议，公司拒答 | instinct-005 |
| 2026-08-26 | B 轮 2.5 亿美元 @ 25 亿美元（Index、Benchmark 联席领投），累计 3.5 亿 | instinct-013 |
| 2026-08-27 | X 上口碑两极：48 条当日帖，核心分歧是"顺滑"与"推销感" | instinct-026 |
| 2026-09-08 | HN 讨论移动 agent 的 VM 架构，社区质疑单用户 VM 的成本边界 | instinct-023 |
| 2026-09-28 | C 轮 10 亿美元 @ 100 亿美元（红杉、Benchmark、Coatue），当日 Shinn 上 EP.493 | instinct-028、instinct-019、instinct-003 |
| 2026-09-30 | Instinct Selections 上线，用户把推荐读成带货 | instinct-006 |
| 2026-10-06 | 与 Decagon 共同开源 PACT 1.0（Apache-2.0，含规范与参考实现） | instinct-002、instinct-017、instinct-018 |
| 2026-10-07 | DY Playbook 发布 20 任务实测：四种结局逐条打分 | instinct-021 |
| 2026-10-09 | The Verge 两周多实测：整体 held its own，但漏掉弹窗里的前置条件 | instinct-004 |
| 2026-10-17 | 网站集体对 agent 关门（Yelp 只允许付费授权、达美禁代订、JPMorgan 收紧） | instinct-007 |
| 2026-11-01~02 | WhatsApp 通道中断数小时，官方归因配置错误导致的服务商付款中断 | instinct-008 |
| 2026-11-17 | 服务条款与隐私政策最新修订（本库取的即此版） | instinct-001、instinct-016 |
| 2026-11-23 | 本库抓取时点（官网首页只留一个 "Text Instinct" 入口，无 App 下载） | instinct-032 |

---

## 一手材料清单

**官方原文（6 份可读）**
1. 服务条款 2026-11-17 版 — instinct-001（含 100 美元责任上限原文）
2. 隐私政策 2026-11-17 版 — instinct-016
3. C 轮新闻稿（Instinct 自己发布，经 natlawreview 全文转载）— instinct-028
4. PACT 1.0 规范站 — instinct-017
5. PACT 参考实现仓库 — instinct-018
6. Decagon × Instinct 的 PACT 发布声明 — instinct-002
（官网首页仅剩首屏文案，instinct-032 标 `partial`）

**访谈（同一场 EP.493，三种载体）**
- 节目页 — instinct-003
- 带时间戳的逐句转录摘要 — instinct-030
- 中文深度整理 — instinct-031

**学术原文（Shinn 本人署名）**
- Reflexion — instinct-014
- τ-bench — instinct-015

**融资文件**
- B 轮：instinct-013（TechCrunch，原始首发为 WSJ）
- C 轮：instinct-028（官方新闻稿全文）+ instinct-019（第三方报道）；原始地址 instinct-027 被拦

---

## 受限清单

| 编号 | 来源 | 状态 | 原因与处置 |
|---|---|---|---|
| instinct-027 | businesswire.com（C 轮新闻稿原文） | `blocked`（HTTP 403） | curl 返回 403（DataDome 拦截页 599 字节），无头浏览器报 `ERR_HTTP2_PROTOCOL_ERROR`；改存 natlawreview 的逐字全文（instinct-028），不保留拦截页 |
| — | reddit.com / old.reddit.com / api.reddit.com | `blocked`（403） | 三种入口均 403，Reddit 侧真实用户长帖未能入库 |
| — | businessinsider.com（变慢、未经请求的购物推荐两篇） | `blocked`（连接超时 000） | 两次请求均无响应，未入库 |
| — | reuters.com（C 轮报道） | `blocked`（000） | 未入库，C 轮另有三处独立来源可交叉 |
| — | androidauthority.com（一个月后实测） | `blocked`（403） | 未入库 |
| — | zhihu.com / m.huxiu.com / m.36kr.com | `blocked`（403/405/验证码） | 知乎 403、虎嗅 405、36 氪移动站返回"安全检测"页；改用 eu.36kr.com 与澎湃转载 |
| — | instinct.com 的 /faq /help /pricing /about /pact 等路由 | 空壳 | 均为 SPA 路由，服务端返回 744 字节空页面；只有 /terms 与 /privacy-policy 是服务端渲染 |
| — | 官网首页完整内容 | `partial` | 只取到首屏文案 462 字（instinct-032） |
| — | tapesearch / 小宇宙 / listennotes 上的 EP.493 镜像 | 不重复入库 | 同为一集访谈的转录或再讲版，按 SPEC §8 不重复计数 |

---

## 缺口

1. **没有第二场独立长访谈。** EP.493 是 Shinn 迄今唯一一次长播客出镜（36氪 2026-10-10 亦称"第一次做客播客"），本库三份访谈材料是同一场对话的节目页、转录与中文整理。要验证他在不同提问者面前的口径是否一致，目前没有材料可用。
2. **没有监管文件。** SEC EDGAR 全文检索 `"Spear Street Technology"` 命中 0 条（检索时点 2026-11-23），所以 Form D 之类的原始申报不存在于可检索范围；本库的"融资"一类只能靠新闻稿与媒体报道，没有任何官方申报文件。
3. **没有单用户成本与留存的独立数据。** "40% 用户三周内交卡""敏感信息用户留存约 80%""40% 时间花在算力"全部是创始人自述，没有第三方审计、没有单位经济学表；`instinct-025` 已逐条标注哪些是自述、哪些有凭证。
4. **没有应用商店侧的用户评价。** 产品无 App（靠 WhatsApp/iMessage 分发），App Store 评论这一类社区材料在结构上不存在；社区只能靠 HN、X 与第三方整理，Reddit 又被 403 挡住，样本偏技术人群。
5. **没有中文一手实测。** 中文侧材料（虎嗅、36氪、人人都是产品经理）全部是对英文报道/访谈的再加工，没有一家中文媒体自己跑过任务；"两周/一个月实测"的证据只有英文来源（instinct-004、instinct-021）。

> 附注：工作区根目录的 3 份 PDF（DEMO 体验、十个核心问题、与 Today AI 聊个人 agent）均属 Today AI，与 Instinct 无关，未复制进本目录。
