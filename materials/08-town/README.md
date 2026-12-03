# Town（08）· 原始材料库

**一句话现状**：37 行登记、36 份全文（sources.csv 计 540,150 字符）、1 份受限；官方 16 / 访谈 4 / 媒体 11 / 社区 4 / 融资监管 2，已覆盖"公司一手口径 + 四场长访谈 + 11 篇第三方评测 + 监管备案"的完整证据链。
**能支撑的判断**：邮件原生入口（连接一步流失 30%，见 town-017）、审批按钮（95% 批准率后 rolling back 护栏，见 town-016）、A2A 网络效应（Pro 以上功能，见 town-001/town-035）——三件事都有原文可核。
**还缺什么**：第三方长期（≥3 个月）负面评测、真实席位密度与 A2A 使用率、B 轮的 SEC 备案——所以"护城河成立"仍只能作为假说。

> 目录规范见 `../00-SPEC.md`；编号规则 `town-NNN`，文件名 `raw/YYYY-MM-DD-<publisher>-<slug>.<ext>`；无发布日的活文档（定价/条款/文档/日志）按规范记 `0000-00-00`，实际抓取时间为 **2026-11-23**。

---

## 1. 材料地图

按类型分组，每份一行。`value` 列回答"这份材料能证明什么"。

### 官方（official） · 16 份

| 编号 | 日期 | 标题 | 本地文件 | 价值 |
|---|---|---|---|---|
| town-001 | 0000-00-00 | Town Pricing：个人与团队三档定价与 credits 配额 | [`raw/0000-00-00-town-pricing-plans-and-credits.html`](raw/0000-00-00-town-pricing-plans-and-credits.html) | 三档定价与 credits 配额原文；A2A 只在 Pro 以上 |
| town-002 | 0000-00-00 | Trust & Security at Town：数据处理与安全边界 | [`raw/0000-00-00-town-docs-trust-and-security.html`](raw/0000-00-00-town-docs-trust-and-security.html) | 官方安全口径：默认不用你的数据训练、删号后 30 天内彻底删除、SOC 2 Type 2 |
| town-006 | 0000-00-00 | Updates：Town 产品变更日志（2026 全年） | [`raw/0000-00-00-town-blog-changelog-2026.html`](raw/0000-00-00-town-blog-changelog-2026.html) | 全年 changelog，可逐条核对发布与修复 |
| town-007 | 0000-00-00 | Town Docs：帮助中心总目录 | [`raw/0000-00-00-town-docs-help-center.html`](raw/0000-00-00-town-docs-help-center.html) | 帮助中心目录，界定产品能力边界 |
| town-008 | 0000-00-00 | 取消与退款政策（Billing: Cancellation and Refunds） | [`raw/0000-00-00-town-docs-cancellation-and-refunds.html`](raw/0000-00-00-town-docs-cancellation-and-refunds.html) | 取消不删数据、credits 不退不结转 |
| town-009 | 0000-00-00 | 免费试用规则（Billing: Trials） | [`raw/0000-00-00-town-docs-free-trial.html`](raw/0000-00-00-town-docs-free-trial.html) | 试用 7 天或 credits 用完（更正媒体的 14 天） |
| town-010 | 0000-00-00 | Integrations：61 个集成与分类 | [`raw/0000-00-00-town-docs-integrations.html`](raw/0000-00-00-town-docs-integrations.html) | 61 个集成与类别分布 |
| town-011 | 0000-00-00 | Terms of Service：服务条款 | [`raw/0000-00-00-town-legal-terms-of-service.html`](raw/0000-00-00-town-legal-terms-of-service.html) | 责任限制与自动执行免责条款 |
| town-012 | 0000-00-00 | Privacy Policy：隐私政策 | [`raw/0000-00-00-town-legal-privacy-policy.html`](raw/0000-00-00-town-legal-privacy-policy.html) | 数据收集范围、第三方模型、保留期 |
| town-003 | 2026-06-03 | Why We Built Town：发布日的产品宣言 | [`raw/2026-06-03-town-blog-why-we-built-town.html`](raw/2026-06-03-town-blog-why-we-built-town.html) | 发布日宣言：卖的是"关系"而不是软件 |
| town-037 | 2026-07-27 | How a Townie Gets to Know You：私人 wiki 的生成机制 | [`raw/2026-07-27-town-blog-townie-memory-wiki.html`](raw/2026-07-27-town-blog-townie-memory-wiki.html) | 私人 wiki 如何从邮件/日历里长出来 |
| town-005 | 2026-08-12 | Your Townie Is Now a Text Away：短信通道上线 | [`raw/2026-08-12-town-blog-townie-by-text.html`](raw/2026-08-12-town-blog-townie-by-text.html) | 入口从邮箱扩到短信/WhatsApp |
| town-035 | 2026-09-03 | Introduce Your Townie to Your People：Agent-to-Agent 协作上线 | [`raw/2026-09-03-town-blog-agent-to-agent-launch.html`](raw/2026-09-03-town-blog-agent-to-agent-launch.html) | A2A 上线：同事的 Townie 互相问话 + 权限开关 |
| town-004 | 2026-09-30 | A Simpler Way to Work with Your Townie：Town 2.0 改版说明 | [`raw/2026-09-30-town-blog-town-2-0-redesign.html`](raw/2026-09-30-town-blog-town-2-0-redesign.html) | 2.0 改版：消息式界面 + thread + 多人协作 |
| town-013 | 2026-11-09 | Temporal 案例研究：Town 月 15 亿次 Action 的耐久执行层 | [`raw/2026-11-09-temporal-case-study-town.html`](raw/2026-11-09-temporal-case-study-town.html) | 月 15 亿 Action、一夜 10 倍、延迟事故基本消除 |
| town-036 | 2026-11-17 | 客户故事：并购创始人如何把行政事务交出去 | [`raw/2026-11-17-town-blog-customer-story-acquisitions.html`](raw/2026-11-17-town-blog-customer-story-acquisitions.html) | 客户案例：并购创始人具体交出去的事务清单 |

### 访谈（interview） · 4 份

| 编号 | 日期 | 标题 | 本地文件 | 价值 |
|---|---|---|---|---|
| town-018 | 2026-08-13 | Platformer：Town 的 CEO 谈自组织公司 | [`raw/2026-08-13-platformer-town-ceo-interview.html`](raw/2026-08-13-platformer-town-ceo-interview.html) | 90 秒档案、两周 wiki 成本约 100 美元/人、不发外部邮件 |
| town-017 | 2026-09-30 | 极客公园/Founder Park：20VC 对话全译——巨头都想做的 Personal AI | [`raw/2026-09-30-geekpark-20vc-town-zh.txt`](raw/2026-09-30-geekpark-20vc-town-zh.txt) | 18 个月做到 20–30% 毛利、前沿任务没有定价权 |
| town-019 | 2026-10-21 | 澎湃/a16z：年入百万却主动清零，他为什么砍掉自己的生意 | [`raw/2026-10-21-thepaper-a16z-greze-zh.txt`](raw/2026-10-21-thepaper-a16z-greze-zh.txt) | 关掉年入近百万美元报税业务的决策过程 |
| town-016 | 2026-10-28 | First Round In Depth：与 OpenAI、Meta 争夺你的收件箱 | [`raw/2026-10-28-first-round-in-depth-greze.html`](raw/2026-10-28-first-round-in-depth-greze.html) | 95% 批准后 rolling back 护栏、"只有一个季度"窗口 |

### 媒体（media） · 11 份

| 编号 | 日期 | 标题 | 本地文件 | 价值 |
|---|---|---|---|---|
| town-020 | 2026-06-03 | Fortune 独家：Town 的 AI 助理与 a16z、Forerunner 的 5500 万美元 A 轮 | [`raw/2026-06-03-fortune-town-series-a.html`](raw/2026-06-03-fortune-town-series-a.html) | A 轮独家：近 1 万用户、"建过自动化的人两月留存 99%" |
| town-028 | 2026-07-27 | 新榜/AI 资讯：中文实测 Townie——像电子宠物胜过像助手 | [`raw/2026-07-27-newrank-townie-hands-on.html`](raw/2026-07-27-newrank-townie-hands-on.html) | 中文实测：电子宠物感、Gmail 信号不足导致 infer 失败 |
| town-023 | 2026-08-01 | Saner.AI 评测：上下文锁定与定价透明度 5.8/10 | [`raw/2026-08-01-saner-town-review.html`](raw/2026-08-01-saner-town-review.html) | 上下文不迁移＝实质锁定；定价透明度 5.8/10 |
| town-022 | 2026-10-07 | eesel 评测：Town AI 的功能、定价、限制与适配人群 | [`raw/2026-10-07-eesel-town-review.html`](raw/2026-10-07-eesel-town-review.html) | 最完整评测：61 集成、A2A 收费、合规公司应跳过 |
| town-021 | 2026-10-08 | Arena Magazine：The AI Next Door（三周实测） | [`raw/2026-10-08-arena-mag-the-ai-next-door.html`](raw/2026-10-08-arena-mag-the-ai-next-door.html) | 唯一长篇第三方实测：三周日常、误读 on-call 日历 |
| town-029 | 2026-10-19 | Tech Funding News：1.08 亿美元 B 轮，付费团队自 7 月增长 9 倍 | [`raw/2026-10-19-techfundingnews-town-series-b.html`](raw/2026-10-19-techfundingnews-town-series-b.html) | 付费团队自 7 月增长 9 倍；Menlo 全员搬上 Town |
| town-030 | 2026-10-19 | SiliconANGLE：发布数周即独角兽，累计融资 1.6 亿美元 | [`raw/2026-10-19-siliconangle-town-unicorn.html`](raw/2026-10-19-siliconangle-town-unicorn.html) | 累计融资约 1.6 亿美元的独立口径 |
| town-024 | 2026-10-20 | ic.work：融资四个月后成为独角兽，Town 的单位经济与巨头射程 | [`raw/2026-10-20-ic-work-town-unicorn-analysis.html`](raw/2026-10-20-ic-work-town-unicorn-analysis.html) | Index 因已投 Instinct 退出；Copilot/Gemini 射程 |
| town-025 | 2026-10-22 | Carly 博客：Town 定价拆解（credits 不结转、不退费） | [`raw/2026-10-22-usecarly-town-pricing-review.html`](raw/2026-10-22-usecarly-town-pricing-review.html) | credits 不结转、不退费、成本无法预估 |
| town-027 | 2026-10-26 | Signal：Town 1.08 亿美元 B 轮与"人均一个助理"的企业打法 | [`raw/2026-10-26-readsignal-town-series-b.txt`](raw/2026-10-26-readsignal-town-series-b.txt) | ARR 爬升曲线与 per-employee 采购逻辑 |
| town-026 | 2026-11-08 | Right AI Choice：Town 适合谁、合规公司为何应跳过 | [`raw/2026-11-08-rightaichoice-town-review.html`](raw/2026-11-08-rightaichoice-town-review.html) | 合规不允许连工作邮箱的组织应直接跳过 |

### 社区（community） · 4 份

| 编号 | 日期 | 标题 | 本地文件 | 价值 |
|---|---|---|---|---|
| town-031 | 2026-04-15 | Hacker News：Ask HN「谁在用 OpenClaw」中 Town 工程师的三条自荐评论 | [`raw/2026-04-15-hacker-news-ask-hn-openclaw-town.txt`](raw/2026-04-15-hacker-news-ask-hn-openclaw-town.txt) | 同一账号数分钟内 3 条自称工程师的推广评论 |
| town-034 | 2026-06-01 | Product Hunt 发布页（评论与 230 关注者） | —（未保存） | 发布评论区（Cloudflare 403，未取得正文） |
| town-033 | 2026-11-07 | Substack 用户自述：用了一个月 Town，最后用 Claude 自己搭了一套 | [`raw/2026-11-07-substack-one-month-with-town.txt`](raw/2026-11-07-substack-one-month-with-town.txt) | "保留整条线程上下文"很棒，但为省 15 美元改用 Claude 复刻 |
| town-032 | 2026-11-23 | App Store 美区用户评价：4.54 分 / 26 个评分，含 1 星差评 | [`raw/2026-11-23-app-store-town-reviews.txt`](raw/2026-11-23-app-store-town-reviews.txt) | 4.54 分 / 26 个评分；"终于有条理"与"逐月变差"并存 |

### 融资与监管（filing） · 2 份

| 编号 | 日期 | 标题 | 本地文件 | 价值 |
|---|---|---|---|---|
| town-015 | 2026-06-04 | SEC Form D：Town.com, Inc. 豁免发行备案（2026-06-04） | [`raw/2026-06-04-sec-edgar-form-d-town-com-inc.txt`](raw/2026-06-04-sec-edgar-form-d-town-com-inc.txt) | 发行总额 6014.9 万美元、6 名投资者、原名 Standard Tax Company |
| town-014 | 2026-10-19 | Town raises $108M：公司 B 轮融资公告（官方原文） | [`raw/2026-10-19-town-blog-series-b-108m.html`](raw/2026-10-19-town-blog-series-b-108m.html) | B 轮官方口径：1.08 亿美元 / 10 亿美元估值 / Forerunner+Menlo 共同领投 |

---

## 2. 时间线（20 条）

| 日期 | 事件 | 证据 |
|---|---|---|
| 2024 年下半年 | 公司在旧金山成立（Fortune 写 late 2024；SEC 显示 2024 年注册于特拉华） | town-020、town-015 |
| 2024-11-29 | 主体由 **Standard Tax Company, Inc.** 更名为 Town.com, Inc.（报税业务出身的硬证据） | town-015 |
| 2025 年 | 报税产品第一个完整年：营收略低于 100 万美元，次年预测 250–300 万；随后主动关停 | town-019 |
| 2026-03-05 | iOS App 上架（公开发布前 3 个月） | iTunes Lookup API：releaseDate 2026-03-05 |
| 2026-04-15 | 工程师在 HN「Ask HN: Who is using OpenClaw?」帖内数分钟内连发 3 条自荐评论 | town-031 |
| 2026-05-20 | Form D 记载的首次证券销售日 | town-015 |
| 2026-06-01 | Product Hunt 发布（页面元数据；正文被 Cloudflare 拦截） | town-034（受限） |
| 2026-06-03 | 公开发布 + 5500 万美元 A 轮，a16z 领投，Forerunner / First Round / Alt Capital / Conviction 参与；同日发布《Why We Built Town》 | town-020、town-003 |
| 2026-06-04 | SEC Form D 备案：发行总额 6014.9 万美元、6 名投资者 | town-015 |
| 2026-07-27 | 官方解释"Townie 如何认识你"（私人 wiki 生成机制）；新榜中文实测同日 | town-037、town-028 |
| 2026-08-12 | 短信通道上线（入口从邮箱外扩） | town-005 |
| 2026-08-13 | Platformer / Casey Newton 长访谈：90 秒生成档案、两周 wiki 约 100 美元/人 | town-018 |
| 2026-09-03 | Agent-to-Agent 上线：同事的 Townie 可以互相问话 | town-035 |
| 2026-09-30 | Town 2.0：消息式界面 + thread + 多人协作；同日极客公园刊出 20VC 中文全译 | town-004、town-017 |
| 2026-10-19 | 1.08 亿美元 B 轮 @ 10 亿美元估值，Forerunner 与 Menlo 共同领投 | town-014、town-029、town-030 |
| 2026-10-28 | First Round In Depth 播客：95% 批准率后 **rolling back** 护栏、"窗口只有一个季度" | town-016 |
| 2026-11-09 | Temporal 案例：月 Action 1.5 亿 → 15 亿，发布后一夜 10 倍 | town-013 |
| 2026-11-12 / 16 / 17 | 官方客户故事三连（非营利总监、连续创业者、并购创始人） | town-036（另两份未入库） |
| 2026-11-14 | iOS 1.34 发布（当前版本）；4.54 分 / 26 个评分 | iTunes Lookup API |
| 2026-11-23 | 定价页、文档、条款、changelog 抓取快照 | town-001 ~ town-012 |

---

## 3. 一手材料清单

**官方原文（16 份，全部 status=ok）**
- 商业与定价：town-001 定价页、town-008 取消与退款、town-009 试用规则、town-010 集成清单
- 安全与法律：town-002 Trust & Security、town-011 服务条款、town-012 隐私政策、town-007 文档总目录
- 产品与发布：town-003 发布宣言、town-004 2.0 改版、town-005 短信通道、town-035 A2A 上线、town-037 记忆机制、town-006 全年 changelog
- 客户证言：town-036 并购创始人案例
- 供应商案例：town-013 Temporal 案例研究（第一方数据，但由供应商撰写）

**访谈（4 份）**
- town-016 First Round In Depth（2026-10-28，Todd Jackson 主持）——最关键的一手访谈
- town-018 Platformer（2026-08-13，Casey Newton）——产品哲学与安全边界
- town-017 极客公园/Founder Park：20VC 中文全译（原文 2026-09-07，Founder Park 首发 2026-09-17，极客公园 09-30 转载）
- town-019 澎湃：Greze × a16z 合伙人 Alex Rampell 对谈全译（2026-10-21）

**监管与融资（2 份）**
- town-015 SEC EDGAR Form D（2026-06-04，CIK 0002046793）——唯一可验证的监管文件
- town-014 公司 B 轮公告（2026-10-19）——融资额与投资人名单的权威版本

---

## 4. 受限清单

| 目标 | 状态 | 原因与处理 |
|---|---|---|
| `producthunt.com/products/town` | blocked / 403 | Cloudflare 人机校验。仅登记（town-034），不落垃圾文件；评论区文字只在检索摘要里出现，未当作原文使用 |
| `markets.businessinsider.com` B 轮转载 | 连接重置 | 该页是公司新闻稿的转载；已改用 town.com 原文（town-014），不再重复入库 |
| `inc.com` 两篇（2026-07-15 / 2026-10-19） | 403 | Cloudflare 拦截；文中"兔子 Precedent 替创始人挡下投资人提问"等细节只能作为线索，未入库 |
| `cascadeinsights.com` B2B 团队评测 | 403 | Cloudflare；研究稿引用过其"credits 极易触顶"，本轮无法取得原文，改由 town-022 / town-025 支撑同一论点 |
| `finsmes.com` B 轮简讯 | 403 | 与 town-029 / town-030 内容重合，放弃 |
| `podscan.fm` Platformer 单集页 | 连接超时 | 改用 Platformer 官方文章页（town-018），信息更全 |
| `thetwentyminutevc.libsyn.com` 20VC 单集页 | JS 空壳（96 字符） | 只有标题与播放器；20VC 内容以中文全译（town-017）入库，原文音频/逐字稿未取得 |
| Reddit（含 old./api. 各入口）、G2、Capterra、Trustpilot、AlternativeTo | 403 | 全部被 Cloudflare 拦截。与研究稿判断一致：Town 在 Reddit/G2/Capterra 无可查足迹 |
| X / Bluesky | 无法取得 | X 需登录；`public.api.bsky.app` / `api.bsky.app` 在本机 TLS 与证书不匹配，检索不可用 |
| Hacker News B 轮帖（id=50153708） | 1 分 0 评论 | 有提交、无讨论，不单独入库（结论：开发者社区实质无讨论，与 town-031 的三条自荐互证） |

---

## 5. 缺口（5 项）

1. **没有官方的 ARR / 付费转化原始披露。** 只有"数周内 ARR 达七位数"的转述与"接近 1 万用户"的 6 月口径；B 轮公告通篇不给数字。任何"100 倍 PS"的推算都必须标注为推算。
2. **没有一篇用了三个月以上的负面评测。** 现有差评来自 App Store 短评与定价博客，缺 eesel 自己点出的那种"用了三个月，这些地方让我烦"。这是判断"留存 99%"真伪的关键材料。
3. **没有 B 轮的监管备案。** EDGAR 上 Town.com, Inc. 只有 2026-06-04 这一份 Form D（对应 A 轮），2026-10-19 的 1.08 亿美元尚无 Form D，股权结构与老股东跟投比例无法核。
4. **没有席位密度与 A2A 使用率。** A2A 是护城河论证的核心，但公开材料只有"付费团队 9 倍"，没有"平均每队几席""多少比例的付费席位真的用过 A2A"。
5. **没有模型成本结构的原文。** 只有访谈里的"前沿任务没有定价权""18 个月后 20–30% 毛利"；缺供应商合同、路由比例、单位成本曲线。

---

## 6. 口径校正（相对 `_research/08-town.md`）

| 研究稿写法 | 本轮核到的原文 | 处理 |
|---|---|---|
| Platformer 2026-08-14 | 文章页署 **13 Aug 2026**（podcast 单集元数据为 08-13/08-14 两种） | 以文章页为准记 2026-08-13 |
| First Round 2026-10-27 | 页面 `article:published_time` = **2026-10-28T11:00Z** | 记 2026-10-28 |
| readsignal 2026-10-25 | 页面署 **Oct 26, 2026** | 记 2026-10-26 |
| "A 轮 5500 万美元" | 与 Form D 的 **6014.9 万美元发行总额** 并存 | 两者都保留：对外口径 5500 万，备案口径 6014.9 万（差额通常为期权池或超额认购） |
| "HN 上几乎没有讨论" | HN 确实有痕迹，但形态是**同一账号 3 条自荐**＋B 轮帖 1 分 0 评论 | 结论不变（无真实讨论），证据升级为 town-031 |
| "14 天 Pro 试用"（早期媒体） | 官方文档：**7 天或试用 credits 用完为止** | 以官方为准（town-009） |
| "30% 流失"只标为播客口述 | 原文在 20VC 中文全译的问答里："有多少人在连接这一步流失？30%，你必须愿意承受这个损失" | 归属到 town-017，可直接引用 |
| 公司主体 | SEC 显示原名 **Standard Tax Company, Inc.**，2024-11-29 改名；地址 222 Kearny St / 181 Fremont St | 补入时间线 |

**未重复入库的转载**：eesel 西语版（同一篇）、Business Insider 的 B 轮转载（公司原文已入库）、跨国串门儿计划对 20VC 的克隆（中文全译已入库）、podscan 与 listennotes 的 Platformer 镜像。

---

## 7. 复现与维护

```bash
# 新增一份材料（直接抓原文）
.venv/bin/python materials/tools/fetch.py add --dir materials/08-town --type official --subtype blog \
  --title "..." --publisher town-blog --date 2026-11-20 --url "https://..." --lang en --notes "能证明什么"

# 页面是 JS 壳 / 体积过小但正文完整时：先落正文，再登记为 .txt
.venv/bin/python materials/tools/fetch.py add ... --text-file /tmp/x.txt

# 体检（当前输出）
.venv/bin/python materials/tools/fetch.py check --dir materials/08-town
# → rows=37 ok=36 words=540150
#   types: {'official': 16, 'interview': 4, 'media': 11, 'community': 4, 'filing': 2}
#   missing files: 0
```

- 查重靠 sha256 自动完成；同一 URL 不重复登记。
- `words` 按 SPEC 口径统计（去 script/style 后的非空白字符），因此含导航与页脚的整页 HTML 会高于正文实际字数；引用具体论断时请回到原文段落，不要用 `words` 当正文长度。
- 活文档（0000-00-00 的 6 份）建议每季度重抓一次，替换同名文件后重算 sha256。
