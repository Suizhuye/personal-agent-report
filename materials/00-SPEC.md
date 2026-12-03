# 原始材料库规范（materials/）

> 本文件由主 Agent 下发，9 名材料员共同遵守。目标不是写分析，而是**把可核对的原始材料搬回本地、编号、归档、可检索**。分析已经在 `_research/` 与《全景报告》里完成；这一轮只做"证据库"。

---

## 1. 目录结构

```
materials/
  00-SPEC.md              ← 本文件
  README.md               ← 主 Agent 生成的总索引
  manifest-all.csv        ← 主 Agent 合并的全库清单
  index.html              ← 主 Agent 生成的可浏览索引
  01-today/
    README.md             ← 材料地图 + 时间线 + 缺口（你必须写）
    sources.csv           ← 清单（你必须写，一行一份材料）
    raw/                  ← 原始文件（html / pdf / txt），文件名即档案号
  02-lingguang/ … 08-town/
  09-industry/
    README.md
    sources.csv
    raw/
```

产品编号固定：01 Today、02 灵光、03 Muse、04 Grok Bot、05 Dots、06 Cue、07 Instinct、08 Town、09 行业。

## 2. 文件名与编号

`raw/YYYY-MM-DD-<publisher>-<slug>.<ext>`

- 日期用材料**发布日**，未知写 `0000-00-00`；`publisher` 用小写英文/拼音（latepost、36kr、techcrunch、meta-blog）；`slug` 用 3–8 个英文词。
- 例：`2026-09-08-meta-blog-introducing-muse.html`
- 同一 URL 只存一份；不同语言版本可各存一份，slug 加 `-zh` / `-en`。
- **扩展名真实**：HTML 存 `.html`，PDF 存 `.pdf`，接口返回的纯文本存 `.txt`。

## 3. sources.csv 字段（UTF-8，逗号分隔，含逗号的值加引号）

```
id,type,subtype,title,publisher,author,date,lang,url,local_file,format,status,http_code,bytes,words,sha256,notes
```

- `id`：`today-001` 这样的产品前缀 + 三位序号，按收集顺序，不重复。
- `type`：`official` / `interview` / `media` / `filing` / `community` / `academic` / `report` / `protocol`
- `subtype`：`blog` `docs` `help` `terms` `privacy` `pricing` `release` `system-card` `podcast` `transcript` `review` `analysis` `funding` `regulatory` `thread` `comment` `paper` `benchmark` `survey` `spec`
- `status`：`ok`（拿到全文）/ `partial`（只拿到摘要或前半）/ `paywalled` / `blocked`（403/验证码）/ `gone`（404）
- `http_code`：真实状态码；没抓写 0。
- `bytes`：文件字节数；`words`：抽取后的字符数（中文按字符，英文按词，粗略即可）。
- `sha256`：文件哈希，用于查重；没文件写空。
- `notes`：一句话说明"这份材料能证明什么"，不要写"很重要"这种空话。

## 4. 抓取协议（硬要求）

1. 优先 `curl -L --compressed -m 40 -A "<桌面 UA>"` 保存**原始 HTML/PDF**；不要只存正文摘要。
2. 若页面依赖 JS（X、Reddit、部分媒体），用 `web_call`（`read.fetch`）或 `web_fetch` 取正文，存 `.txt`，并在文件首行写：
   `<!-- source: <url> | <publisher> | <date> | retrieved: 2026-11-23 -->`
3. 每次下载后检查：HTTP 200 且 HTML ≥ 15KB（或 PDF ≥ 30KB）才算 `ok`；小于阈值多半是拦截页，标 `blocked`，不要留垃圾文件。
4. 被墙/付费墙：记录 `status` 与原因，能拿到摘要就存摘要并标 `partial`。**不许伪造全文，不许把搜索结果当原文。**
5. 同一篇内容多个转载：优先官方/首发，其次全文转载；其余不重复入库。
6. 每份材料入库后立刻算 sha256；与已有文件重复则删除新文件、在旧行 notes 写"另有转载：url"。

## 5. 每个产品必须覆盖的材料类型（最低线）

| 类型 | 最低数量 | 说明 |
|---|---|---|
| official | 6 | 官方博客/文档/帮助中心/条款/隐私/定价/系统卡/发布说明 |
| interview | 3 | 创始人或团队长访谈、播客转录（没有就找 2 篇深度对话） |
| media | 6 | 权威媒体实测/分析（The Verge、WIRED、晚点、极客公园、界面、TechCrunch 等） |
| community | 3 | Reddit / HN / X / V2EX / 小红书 / App Store 真实用户发言 |
| filing | 2 | 融资公告、监管文件、财报、法院/政府文件（能找到就找，找不到在缺口里说明） |

合计 **≥ 24 行**，其中 `status=ok` 的 **≥ 20 份**，全文合计 **≥ 4 万字符**。少于此线视为未完成。

**起点**：先读 `_research/0N-<slug>.md` 末尾的"信源清单"，把里面的链接逐条下载核验（这是最可靠的一批），再补 10–15 条新检索到的材料。不要从零开始搜。

## 6. README.md 必须包含

1. **一句话现状**（3 行内）。
2. **材料地图**：按类型分组，每份一行 `编号 · 日期 · 标题 · 本地文件 · 一句话价值`。
3. **时间线**：≥10 个关键日期（发布/融资/事故/版本）。
4. **一手材料清单**：官方原文、访谈、监管文件各列出来。
5. **受限清单**：paywalled / blocked / gone 的条目与原因。
6. **缺口**：你明知没找到的 3–5 份材料（例如"没有找到 X 的原始财报"）。

## 7. 行业库（09）额外要求

- 三条线各 ≥12 份：`academic`（arXiv/ACM/CHI/NeurIPS 的综述、基准、位置论文）、`industry`（Menlo、a16z、McKinsey、Gartner、Stanford HAI、中国信通院、量子位智库等）、`community`（用户调查、Reddit/HN 长帖、批评文章）。
- 另加 `protocol` ≥4：MCP、A2A、AGENTS.md、PACT 等规范原文。
- README 额外写：**学术界 / 业界 / 用户侧三张"认知地图"**——各自如何定义 Personal Agent、最看好什么、最担心什么、给出过的预测（带日期与出处）。

## 8. 禁止

- 禁止把 `_research/` 里已有的分析文字复制进 raw/。
- 禁止编造 URL、日期、作者、正文。
- 禁止只存链接不存内容。
- 禁止用同一份材料充数（转载、镜像、同一篇的多语言版算一份，README 注明）。
