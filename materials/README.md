# Personal Agent 原始材料库

> 生成时间：2026-11-23 22:16 ｜ 清单 **346** 条 ｜ 全文 **315** 份 ｜ 抽取文本 **7,330,506** 字符（含 PDF）

本库只存**原始材料**：官方原文、长访谈、监管文件、权威媒体实测、用户原话、学术论文与行业报告。分析结论在 `_research/` 与《Personal Agent 全景报告》里，本库负责让每个结论都能被追溯。

## 怎么用

- 浏览：直接打开 `materials/index.html`（支持搜索与类型筛选），或看各目录的 `README.md`。
- 检索：`manifest-all.csv` 是总清单；`grep -r "关键词" materials/*/raw/` 可全文搜索。
- 引用：每条材料都有 `id`（如 `muse-012`）、原始 URL、发布日期与本地文件；引用时请带上这三项。
- 校验：`.venv/bin/python materials/tools/verify.py` 会核对清单与文件、哈希、重复与覆盖度。

## 覆盖矩阵

| 目录 | 条目 | 全文 | 字符 | 官方 | 访谈 | 媒体 | 监管/融资 | 社区 | 学术 | 报告 | 协议 | 业界 | 状态 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [01-today](01-today/README.md) | 32 | 32 | 182,659 | 14 | 3 | 8 | 3 | 4 | 0 | 0 | 0 | 0 | ✅ |
| [02-lingguang](02-lingguang/README.md) | 34 | 31 | 284,234 | 6 | 4 | 17 | 2 | 4 | 0 | 1 | 0 | 0 | ✅ |
| [03-muse](03-muse/README.md) | 36 | 35 | 1,033,953 | 7 | 3 | 20 | 3 | 3 | 0 | 0 | 0 | 0 | ✅ |
| [04-grok-bot](04-grok-bot/README.md) | 46 | 36 | 314,751 | 10 | 3 | 19 | 2 | 12 | 0 | 0 | 0 | 0 | ✅ |
| [05-dots](05-dots/README.md) | 41 | 40 | 827,665 | 11 | 4 | 17 | 2 | 7 | 0 | 0 | 0 | 0 | ✅ |
| [06-cue](06-cue/README.md) | 35 | 27 | 240,230 | 11 | 7 | 11 | 2 | 4 | 0 | 0 | 0 | 0 | ✅ |
| [07-instinct](07-instinct/README.md) | 32 | 30 | 352,888 | 7 | 3 | 13 | 2 | 3 | 2 | 2 | 0 | 0 | ✅ |
| [08-town](08-town/README.md) | 37 | 36 | 540,150 | 16 | 4 | 11 | 2 | 4 | 0 | 0 | 0 | 0 | ✅ |
| [09-industry](09-industry/README.md) | 53 | 48 | 3,553,976 | 0 | 0 | 0 | 0 | 16 | 15 | 0 | 4 | 18 | ✅ |

合计：346 条 / 315 份全文 / 7,330,506 字符；类型分布 媒体 116、官方 82、社区 57、访谈 31、监管/融资 18、业界 18、学术 17、协议 4、报告 3。

## 目录

### 01-today · Today AI

- 条目 32，全文 32，类型：官方 14、媒体 8、社区 4、访谈 3、监管/融资 3
- 材料地图与缺口：见 [01-today/README.md](01-today/README.md)
- 一手材料示例：
  - `today-001` 与 Today AI 聊个人 agent：它就是「the next big thing」（latepost，2026-10-16）
  - `today-002` 拿到 2 亿美金融资，Today AI 回答了 Personal AI 的十个核心问题（36kr，2026-10-21）
  - `today-004` Today：陪你过好一整天的 AI 个人智能体（today-blog，2026-08-03）
  - `today-005` Today Bench：12 个维度的个人助理基准（today-blog，2026-09-20）
  - `today-006` Personal Agent 版图：Today 如何定义这个品类（today-blog，2026-10-09）

### 02-lingguang · 灵光

- 条目 34，全文 31，类型：媒体 17、官方 6、访谈 4、社区 4、监管/融资 2、报告 1
- 材料地图与缺口：见 [02-lingguang/README.md](02-lingguang/README.md)
- 一手材料示例：
  - `lingguang-001` 灵光用户服务协议（20261103 版本）（alipay，2026-11-03）
  - `lingguang-002` 灵光隐私权政策（2026-11-03 生效）（alipay，2026-10-27）
  - `lingguang-007` 硅谷 101：聊聊中国版 MUSE——蚂蚁灵光 2.0、支付宝、超级 App 的生态优势与挑战（对话 CTO 林怿）（tmtpost，2026-11-11）
  - `lingguang-008` 硅谷 101 林怿访谈全文整理：蚂蚁灵光 2.0 与超级 App 生态（messagedaily，2026-11-12）
  - `lingguang-009` 张小珺《商业访谈录》第 157 期：复盘 Personal Agent 集体诞生背后（蔡伟）（messagedaily，2026-11-18）

### 03-muse · Muse

- 条目 36，全文 35，类型：媒体 20、官方 7、访谈 3、监管/融资 3、社区 3
- 材料地图与缺口：见 [03-muse/README.md](03-muse/README.md)
- 一手材料示例：
  - `muse-001` Introducing Muse: a personal AI agent（meta-blog，2026-09-08）
  - `muse-003` Muse 安全与隐私：Secure VM / Sentinel / Link 一次性卡号（muse-ai，0000-00-00）
  - `muse-004` Muse is now available in Singapore（meta-blog，2026-10-28）
  - `muse-005` Muse is now available in Australia（meta-blog，2026-11-17）
  - `muse-006` Introducing Muse Spark 1.3（meta-ai-research，2026-09-02）

### 04-grok-bot · Grok Bot

- 条目 46，全文 36，类型：媒体 19、社区 12、官方 10、访谈 3、监管/融资 2
- 材料地图与缺口：见 [04-grok-bot/README.md](04-grok-bot/README.md)
- 一手材料示例：
  - `grok-bot-001` Introducing Grok Bot（xai，2026-08-11）
  - `grok-bot-002` Grok Bot: now included in more plans（xai，2026-08-26）
  - `grok-bot-003` Grok Bot overview (docs.x.ai)（xai，2026-11-19）
  - `grok-bot-004` Grok Bot security and data handling (docs.x.ai)（xai，2026-11-13）
  - `grok-bot-005` Grok Bot: tag a Bot on X (docs)（xai，2026-11-13）

### 05-dots · Dots

- 条目 41，全文 40，类型：媒体 17、官方 11、社区 7、访谈 4、监管/融资 2
- 材料地图与缺口：见 [05-dots/README.md](05-dots/README.md)
- 一手材料示例：
  - `dots-001` Introducing dots | OpenAI（openai-blog，2026-09-29）
  - `dots-002` How we build safety, security, and privacy into dots（openai-blog，2026-09-29）
  - `dots-003` GPT-6 Astra System Card（含 Dots 附录）（openai-deployment-safety，2026-09-29）
  - `dots-004` GPT-6 Astra System Card 网页版（OpenAI Deployment Safety Hub）（openai-deployment-safety，2026-09-03）
  - `dots-005` Getting started with your dot（openai-help，0000-00-00）

### 06-cue · Cue

- 条目 35，全文 27，类型：官方 11、媒体 11、访谈 7、社区 4、监管/融资 2
- 材料地图与缺口：见 [06-cue/README.md](06-cue/README.md)
- 一手材料示例：
  - `cue-001` Cue 官网：您的专属 Agent，尽在 Cue（中文版）（cue，2026-11-19）
  - `cue-002` Cue 隐私政策（cue，2026-09-28）
  - `cue-003` Cue 使用政策（Acceptable Use）（cue，2026-09-28）
  - `cue-004` Cue 服务条款（Terms of Service）（cue，2026-09-28）
  - `cue-005` Cue 内容政策（Content Policy）（cue，2026-03-12）

### 07-instinct · Instinct

- 条目 32，全文 30，类型：媒体 13、官方 7、访谈 3、社区 3、监管/融资 2、学术 2、报告 2
- 材料地图与缺口：见 [07-instinct/README.md](07-instinct/README.md)
- 一手材料示例：
  - `instinct-001` Instinct Terms of Service (rev. 2026-11-17)（instinct，2026-11-17）
  - `instinct-002` Decagon with Instinct open-sources PACT 1.0（decagon，2026-10-06）
  - `instinct-003` Invest Like the Best EP.493 - Instinct: The Personal Agent（colossus，2026-09-28）
  - `instinct-013` TechCrunch: Instinct raised 350 million at a 2.5 billion valuation (Series B)（techcrunch，2026-08-26）
  - `instinct-016` Instinct Privacy Policy (rev. 2026-11-17)（instinct，2026-11-17）

### 08-town · Town

- 条目 37，全文 36，类型：官方 16、媒体 11、访谈 4、社区 4、监管/融资 2
- 材料地图与缺口：见 [08-town/README.md](08-town/README.md)
- 一手材料示例：
  - `town-001` Town Pricing：个人与团队三档定价与 credits 配额（town-pricing，0000-00-00）
  - `town-002` Trust & Security at Town：数据处理与安全边界（town-docs，0000-00-00）
  - `town-003` Why We Built Town：发布日的产品宣言（town-blog，2026-06-03）
  - `town-004` A Simpler Way to Work with Your Townie：Town 2.0 改版说明（town-blog，2026-09-30）
  - `town-005` Your Townie Is Now a Text Away：短信通道上线（town-blog，2026-08-12）

### 09-industry · 行业认知

- 条目 53，全文 48，类型：业界 18、社区 16、学术 15、协议 4
- 材料地图与缺口：见 [09-industry/README.md](09-industry/README.md)

## 目录结构与命名

```
materials/
  00-SPEC.md         采集规范
  manifest-all.csv   全库清单
  index.html         可浏览索引
  0N-<product>/
    README.md        材料地图 / 时间线 / 缺口
    sources.csv      清单（17 列）
    raw/             原始文件（YYYY-MM-DD-publisher-slug.html|pdf|txt）
```

## 已知限制

- 受限条目 **31** 条（付费墙 / 反爬 / 失效 / 仅摘要），全部保留在清单里并注明原因，可用 `grep` 查。
- 部分媒体（NYT、WSJ、FT、The Information）只能拿到摘要或转载全文，引用时以清单 `status` 为准。
- 所有文件仅用于研究存档，版权归原作者；对外引用请回到原始 URL。
