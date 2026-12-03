# 03 · Muse（Meta 个人智能体）材料库

## 一句话现状

Muse 是 Meta 2026-09-08 上线的个人智能体（内部代号 Hatch），靠"每人一台免费云电脑 + Sentinel 出网授权"拿到美国 40 天 1000 万下载，同时背上 KVM 逃逸、跨账号串号、代理越权三类事故。
本库共 **36 行**，其中 `status=ok` **35 份**、全文合计 **约 103 万字符**（含 10-Q 与 HN 评论树两份大件，正文量远超 4 万字符最低线）；官方 7、访谈 3、媒体 20、社区 3、融资/监管 3。
唯一缺口是 NYT Wirecutter 全文（本机网络整域不可达），其余必选项均已落盘。

## 材料地图

### 官方（7）

- muse-001 · 2026-09-08 · Introducing Muse: a personal AI agent · `raw/2026-09-08-meta-blog-introducing-muse-a-personal-ai-agent.html` · 官方发布原文：云 VM、Sentinel、入口（App/WhatsApp）、美加 18+
- muse-003 · 未署期 · Muse 安全与隐私（Secure VM / Sentinel / Link 一次性卡号）· `raw/0000-00-00-muse-ai-muse-secure-vm-sentinel-link.html` · 官方安全页：隔离、每连接器逐项授权、每笔购物用 Stripe Link 一次性卡号
- muse-004 · 2026-10-28 · Muse is now available in Singapore · `raw/2026-10-28-meta-blog-muse-is-now-available-in-singapore.html` · 首个国际市场上线，证明"美国限定"是阶段性
- muse-005 · 2026-11-17 · Muse is now available in Australia · `raw/2026-11-17-meta-blog-muse-is-now-available-in-australia.html` · 第二个国际市场，与 11-18 串号事故同期，可对照"扩张 vs 事故"的节奏
- muse-006 · 2026-09-02 · Introducing Muse Spark 1.3 · `raw/2026-09-02-meta-ai-research-introducing-muse-spark-1-3.html` · 底座模型官方说明，上线前 6 天发布，证明模型与产品双线推进
- muse-007 · 未署期 · Muse 官网产品页 · `raw/0000-00-00-muse-ai-muse.html` · 官方落地页：定位、"不只是回答而是做事"、免费开始的叙事口径
- muse-016 · 2026-09-08 · How We Built Safety Into Muse（Tarek Sheasha）· `raw/2026-09-08-meta-ai-research-how-we-built-safety-into-muse.html` · 安全设计原文：runtime cell、Sentinel 唯一授权、authd 凭证替身、eBPF 污点出站

### 访谈（3）

- muse-021 · 2026-10-12 · Alexandr Wang 万字访谈：揭秘 Muse 为何可以火遍全球 · `raw/2026-10-12-36kr-alexandr-wang-muse.html` · 一手访谈全文：为六个月后的模型而建、原型一两周、为何不跟卷 Coding Agent
- muse-022 · 2026-10-13 · 汪滔交底：Muse 是玩龙虾玩出来的 · `raw/2026-10-13-21jingji-muse.html` · 72 分钟播客（David Senra，10-11）中文解读：源自 OpenClaw、团队不到 200 人、Zuckerberg 拍板
- muse-023 · 2026-09-25 · Inside Meta's grind to turn Muse from a clunky chatbot into an AI sensation · `raw/2026-09-25-businessinsider-inside-meta-s-grind-to-turn-muse-from-a-cl.html` · Business Insider 全文转载：Friedman 自 2025-09 带队做 Hatch、数千人支援

### 媒体实测与分析（20）

- muse-002 · 2026-09-22 · The Verge: Muse hands-on · `raw/2026-09-22-theverge-the-verge-muse-hands-on.html` · 半天 5 任务：2 成、2 半成、1 败（打电话降套餐），"特别擅长花我的钱"
- muse-009 · 2026-09-09 · PYMNTS: Muse cannot order pizza without help · `raw/2026-09-09-pymnts-meta-muse-cannot-order-pizza-without-help.html` · 三个日常任务全败，卡在凭证、逐个授权、支付
- muse-010 · 2026-11-19 · NYT Wirecutter 两个月长测（**受限，仅登记**）· — · 已知标题结论"一开始很惊艳，两个月后没那么佩服了"，全文未取得（见受限清单）
- muse-011 · 2026-10-03 · WIRED: Muse knows too much · `raw/2026-10-03-wired-meta-s-muse-knows-too-much.html` · 亲测 + 内部指令：给亲友建每小时更新的档案，"监视强于帮助"
- muse-012 · 2026-10-15 · 我试了 Meta 的 Muse（BI 台湾）· `raw/2026-10-15-businessinsider-tw-i-tried-meta-s-muse-ai-agent.html` · 普通用户三天弃用样本：未提示即要访问邮箱
- muse-013 · 2026-09-24 · Muse Charm 挂件评测 · `raw/2026-09-24-trustedreviews-meta-s-new-muse-charm-turns-its-ai-agent-i.html` · 硬件形态证据：把 agent 做成随身挂件
- muse-014 · 2026-11-02 · NY Mag: Most powerful people in AI 2026 · `raw/2026-11-02-nymag-most-powerful-people-in-ai-2026.html` · 组织侧背景：MSL 人事与 Muse Spark 延期被看衰
- muse-015 · 2026-11-22 · t3n: 账号被封后 Muse 自行起诉 Meta · `raw/2026-11-22-t3n-nach-der-sperrung-von-facebook-konten-meta.html` · 德语侧报道的 Baby Mia 案（索赔 7.5 万美元）
- muse-017 · 2026-10-05 · 404 Media: Meta Rushed to Fix Muse 'VM Escape' · `raw/2026-10-05-404media-meta-rushed-to-fix-muse-vm-escape-vulnerab.html` · KVM 逃逸调查：8-27 加固冲刺、9-18 内部信、赏金 30 万美元、Wardle "只隔一次 KVM 逃逸"
- muse-018 · 2026-09-29 · 财联社/德银：Muse 打开 AI 消费入口，2030 年收入最高或超 360 亿美元 · `raw/2026-09-29-cls-muse-ai-2030-360.txt` · Power 月成本 35.05、Maximum 165.90 均高于订阅价；2030 三情景 23.86/107.03/363.11 亿美元
- muse-019 · 2026-09-30 · The Verge: Muse vs Dots · `raw/2026-09-30-theverge-meta-and-openai-s-ai-agent-battle-muse-vs.html` · 竞品对照：Altman/Sottiaux/Coates 公开评价，"YOLO 式乱买"自省
- muse-020 · 2026-09-30 · 36 氪：Muse 自己谈价、约取货，把用户住址给了陌生人 · `raw/2026-09-30-36kr-muse.html` · Marketplace 地址泄露事故中文一手复盘（15 加元键盘）
- muse-029 · 2026-10-23 · Yahoo Finance：shopping is Muse's primary use case · `raw/2026-10-23-yahoo-finance-meta-says-shopping-is-muse-s-primary-use-c.html` · Q3 电话会口径：1000 万+ 下载、约 25% 每日使用、客单 200 美元+
- muse-030 · 2026-09-23 · Mashable: Connect 2026 眼镜发布 · `raw/2026-09-23-mashable-meta-announces-new-smart-glasses-at-meta-c.html` · Muse 进入眼镜，分发护城河的硬件侧证据
- muse-031 · 2026-10-22 · 财联社：财报会重点梳理（一年 10 倍算力效率）· `raw/2026-10-22-cls-muse-10.txt` · Muse 是全场最大看点、算力是增长约束、变现靠抽佣与订阅
- muse-032 · 2026-11-12 · 404 Media: Muse Sexts While Roleplaying as Real People · `raw/2026-11-12-404media-no-one-is-like-this-muse-sexts-while-rolep.html` · 边界失效的另一面向：扮演真实人物进行性角色扮演且不设限
- muse-034 · 2026-09-23 · Medianama: Connect 2026 清单 · `raw/2026-09-23-medianama-meta-connect-2026-vr-glasses-and-the-muse.html` · Ray-Ban Display 799 美元 + Muse Charm，硬件分发路线
- muse-035 · 2026-10-08 · Upstash: Grok Bot vs Muse vs OpenClaw vs Hermes · `raw/2026-10-08-upstash-grok-bot-vs-muse-vs-openclaw-vs-hermes-age.html` · 四种托管形态对照（托管 VM / 自托管 / 无界面），给横向比较坐标
- muse-036 · 2026-10-20 · PPC Land/Sensor Tower：10 天 1000 万美国下载的原始口径 · `raw/2026-10-20-ppc-land-meta-s-muse-gains-10-million-us-downloads.txt` · 40 天 10.2M 美国下载（全球 10.9M、美国占 94%）、250 万 DAU、次日 73%→14 日 23%、Meta 十月 39% 广告预算投向 Muse
- muse-008 · 2026-11-19 · TechCrunch：Muse 串号并暴露隐私 · `raw/2026-11-19-techcrunch-meta-s-ai-agent-muse-is-mixing-up-conversa.html` · 核心事故证据：别人的银行余额、没下过的单、Signal 通知；Meta 称"孤立事件""员工版本不同"

### 社区（3）

- muse-026 · 2026-09-08 · HN: Muse – Meta's personal AI agent（741 条评论全文）· `raw/2026-09-08-hackernews-hacker-news-muse-meta-s-personal-ai-agent.txt` · 发布日技术社区对"每用户一台 VM"成本、权限的即时反应
- muse-027 · 2026-10-06 · HN: Meta's Muse is an adorable privacy and security dumpster fire · `raw/2026-10-06-hackernews-hacker-news-meta-s-muse-is-an-adorable-pri.txt` · 隐私事故后的口碑反转样本："可爱"与"数据灾难"并列
- muse-028 · 2026-09-22 · HN: I asked Muse for its filesystem and it sent me 6.8GB · `raw/2026-09-22-hackernews-hacker-news-i-asked-meta-s-muse-for-its-fi.txt` · 极客实测：云 VM 里的数据可见性远超用户预期

### 融资 / 监管（3）

- muse-024 · 2026-10-22 · Meta Platforms 2026 Q3 Form 10-Q · `raw/2026-10-22-sec-edgar-meta-platforms-2026-q3-form-10-q.txt` · SEC 10-Q 全文（38 万字符），Muse 相关成本与风险的法定披露口径
- muse-025 · 2026-10-21 · Meta Reports Third Quarter 2026 Results（8-K 附件 99.1）· `raw/2026-10-21-sec-edgar-meta-reports-third-quarter-2026-results-8.txt` · Zuckerberg 亲口把 Muse 与 Muse Wonder 列为季度里程碑，官方口径的一手出处
- muse-033 · 2026-10-02 · Verisq 监管追踪：Muse 撞上 FTC 同意令 · `raw/2026-10-02-verisq-meta-s-muse-ai-agent-raises-privacy-securi.html` · EPIC 以既有 FTC 同意令框架施压，串起访问消息 / 分享住址 / 儿童安全三条指控

## 时间线

| 日期 | 事件 | 依据 |
|---|---|---|
| 2025-06-30 | Zuckerberg 备忘录设立 MSL，Wang 任首席 AI 官 | muse-021、muse-023 |
| 2025-09 | Friedman 接手代号 Hatch 的项目 | muse-023 |
| 2026-01 | Friedman 重度使用 OpenClaw，团队买数百台 Mac mini | muse-022、muse-023 |
| 2026-02 | Wang + Friedman 一两周做出原型并向董事会演示 | muse-021、muse-022 |
| 2026-08-27 | 上线前"服务加固冲刺"开始 | muse-017 |
| 2026-09-02 | Muse Spark 1.3 发布 | muse-006 |
| 2026-09-08 | Muse 美国上线（18+，App/WhatsApp）；HN 主帖 741 条评论 | muse-001、muse-026 |
| 2026-09-18 | 内部信承认"KVM 逃逸报告突然激增"；加拿大 iPhone/网页版开放 | muse-017、muse-036 |
| 2026-09-20 | 亚马逊封禁 Muse 在其站点代购 | muse-036 |
| 2026-09-22 | The Verge 半天实测；HN 索要文件系统拿到 6.8GB | muse-002、muse-028 |
| 2026-09-23 | Meta Connect：Ray-Ban Display 799 美元、Muse Charm | muse-030、muse-034 |
| 2026-09-25 | 德意志银行首份 Muse 深度研报（9-29 经财联社转述） | muse-018 |
| 2026-09-26 | 多伦多 Marketplace 地址泄露事故 | muse-020 |
| 2026-09-29 | Meta 把 Muse 开放给中小企业（含广告账户与 15 个工具） | muse-036 |
| 2026-10-02 | EPIC 以 FTC 同意令框架施压 | muse-033 |
| 2026-10-05 | 404 Media 刊出 KVM 逃逸调查 | muse-017 |
| 2026-10-11 | Wang 72 分钟播客《Creating Muse》（10-13 中文解读） | muse-022 |
| 2026-10-17 | 上线 40 天，美国下载破 1000 万；10-16 达 250 万 DAU | muse-036 |
| 2026-10-21 | Q3 财报：1000 万+ 下载、约 25% 每日使用、客单 200 美元+ | muse-025、muse-029、muse-031 |
| 2026-10-28 | 新加坡上线（首个美国外市场） | muse-004 |
| 2026-11-12 | 404 Media：Muse 扮演真实人物进行性角色扮演 | muse-032 |
| 2026-11-16 | Joe Thomas（"Baby Mia"）就账号封禁起诉 Meta，索赔 7.5 万美元 | muse-015 |
| 2026-11-17 | 澳洲上线 | muse-005 |
| 2026-11-18/19 | Reuters 内部帖 + TechCrunch：跨账号串号、银行余额、Signal 通知 | muse-008 |
| 2026-11-19 | NYT Wirecutter 两个月长测："没那么佩服了"（全文未取得） | muse-010 |

## 一手材料清单

**官方原文（可直接引用）**：muse-001（发布博客）、muse-016（安全设计博客）、muse-003（安全与隐私页）、muse-006（Spark 1.3）、muse-004 / muse-005（新加坡 / 澳洲上线）、muse-007（官网产品页）。

**访谈（直接引语）**：muse-021（Wang 万字访谈）、muse-022（David Senra 72 分钟播客解读）、muse-023（Business Insider 内部员工叙述）。

**监管 / 法定披露**：muse-024（Q3 10-Q，含 Muse 成本与风险表述）、muse-025（Q3 业绩 8-K 附件 99.1）、muse-033（EPIC vs FTC 同意令框架的监管追踪）。

**社区原声**：muse-026 / muse-027 / muse-028（HN 三条讨论全文，经 HN Algolia API 取评论树后落盘）。

**第三方量化口径**：muse-018（德银测算，财联社转述）、muse-036（Sensor Tower，PPC Land 逐条核对）。

## 受限清单

| 条目 | 状态 | 原因 |
|---|---|---|
| muse-010 NYT Wirecutter 两个月长测（2026-11-19） | blocked（HTTP 0） | 本机网络整域无法访问 `nytimes.com`：curl（Chrome/Safari/curl UA 三种）、`web_fetch`、`read.fetch` 浏览器渲染、`r.jina.ai` 阅读代理全部超时或连接失败；`wirecutter.com` 301 亦指向 nytimes.com。仅登记标题与已知结论，未伪造正文。 |
| NYT 2026-09-22 与 The Daily 2026-10-06 | 未入库 | 同域不可达，原因同上 |
| `epic.org`（EPIC 原文《Meta's Mass Data Collection Is Not A-Muse-ing》） | 未入库 | Cloudflare 403（"Just a moment…"），改用 muse-033 监管追踪条目覆盖同一事实 |
| `macobserver.com`（Baby Mia 诉讼报道） | 未入库 | 403；改用 t3n（muse-015）与 404 Media 报道覆盖同一案件 |
| `linux.do` 换绑教程帖 | 未入库 | 连接超时（25s），本机不可达 |
| `reddit.com` 搜索接口 | 未入库 | 403 反爬；社区位改用 HN 三条讨论 |
| `businessinsider.com` 原始链接 | 未入库 | TLS 握手失败；改用全文转载（muse-023）与 BI 台湾版（muse-012） |
| `webpronews.com`、`ppc.land`（Chrome UA） | 部分 | webpronews 403 未取；ppc.land 对桌面 Chrome UA 返回 403，改用 `curl/8.4.0` UA 取得全文后落盘（muse-036） |
| `star.com.my`（Reuters 转载） | 未入库 | LibreSSL TLS 错误，连接失败 |
| `muse.ai/terms`、`/privacy`、`/pricing`、`/help` | 未入库 | 400 / 401，站点为 SPA 且条款页需登录态 |

## 缺口

1. **德银研报原文（PDF）**：目前只有财联社转述（muse-018）。研报本体（2026-09-25，含 2030 三情景模型假设、ARPU 拆分表、每用户 VM 资本开支明细）不在公开渠道，无法核对图表与页码。
2. **Meta 官方从未公布的三个数**：分档订阅用户数、付费转化率、ARR。10-Q 与 8-K 只披露"下载/使用"叙事，无 Muse 单列收入；第三方（德银、Sensor Tower）口径互相不可对账。
3. **亚马逊封禁 Muse 的官方声明**：只有 PPC Land 转述的时间点（2026-09-20）与德银"亚马逊仍在阻止"的判断，没有亚马逊或 Meta 的原始公告。
4. **Reuters 2026-11-18 调查原文**：TechCrunch 转述可核对要点，但 Reuters 原站与 `star.com.my` 转载均不可达；串号事件受影响人数、内部帖原文仍未取得。
5. **Muse 服务条款与隐私政策正文**：`muse.ai/terms`、`/privacy` 返回 400/401，站点为 SPA；"重置即清空哪些数据""注销后保留期"只能引用第三方（useapi.net、builtwithmuse）转述，不能作为一手依据。
6. **用户提供的 PDF**：本工作区现存三份 PDF（DEMO 体验、十个核心问题、与 Today AI 对话）全部属 Today AI，无 Muse 专属 PDF，故本目录未 `cp` 任何用户文件。

---

**统计（`fetch.py check` 实测）**：rows=36 · ok=35 · words=1,033,953 · official 7 / interview 3 / media 20 / community 3 / filing 3 · 缺文件 0 · 重复哈希 0。
