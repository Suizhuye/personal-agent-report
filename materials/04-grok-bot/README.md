# 04 · Grok Bot（xAI / SpaceXAI）材料库

## 一句话现状

Grok Bot 是 xAI 于 **2026-08-11** 推出的「AI 同事团队」产品：一支具名 Bot、共享一台持久云电脑、可在 X 时间线上直接 `@` 派活，8 月底并入 SuperGrok / Cursor 各档，两个月做到约 **80 万付费周活**（Teslarati 口径，原文被 403 拦下，数字经 AInvest 转述核对）。
它是这一代 Personal Agent 里**第一个用法定财报口径承认成本失控的产品**：2026-11-01 马斯克称“服务 Grok Bot 的成本相对收入不可持续”，当天额度被收紧；11-05 起共享云电脑连续故障。
本库把「增长—成本—故障」这条链的原文全部落到本地，共 **46 行 / ok 36 / 314,751 字符**，另含 1 份 SEC 8-K 业绩件与 1 份收购交割件。

## 材料地图

### 官方（10）

- grok-bot-001 · 2026-08-11 · Introducing Grok Bot · `raw/2026-08-11-xai-introducing-grok-bot.html` · 发布原文：多个具名 Bot 组成团队、共享一台持久云电脑；beta 为 macOS + iOS，SuperGrok / Cursor 高档可入
- grok-bot-002 · 2026-08-26 · Grok Bot: now included in more plans · `raw/2026-08-26-xai-grok-bot-now-included-in-more-plans.html` · 从内测转为打包分发：所有 SuperGrok、Cursor Pro、Cursor Teams 均含 Grok Bot，企业版排队
- grok-bot-003 · 2026-11-19 · Grok Bot overview（docs.x.ai） · `raw/2026-11-19-xai-grok-bot-overview-docs-x-ai.html` · 架构主文档：每账号一台持久云电脑、Bot 共享文件与浏览器登录态、每 Bot 独立屏幕可并行、Bot 之间没有安全边界
- grok-bot-004 · 2026-11-13 · Grok Bot security and data handling · `raw/2026-11-13-xai-grok-bot-security-and-data-handling-docs-x.html` · 安全文档原文：网络策略自称 best effort, not a security boundary；出口 IP 全客户共享；Auto Review 不覆盖记忆写入；审计 / OTel / SCIM / 数据驻留仅企业版；附完整连接器主机名清单
- grok-bot-005 · 2026-11-13 · Grok Bot: tag a Bot on X · `raw/2026-11-13-xai-grok-bot-tag-a-bot-on-x-docs.txt` · `@bot` 用法的官方规范：在 X 时间线上直接派活，确认回复留在公开时间线
- grok-bot-013 · 2026-11-19 · Grok Bot initiative · `raw/2026-11-19-xai-grok-bot-initiative-when-the-main-bot-prop.html` · 官方对“主动性”的产品定义：主 Bot 主动发现工作并提议接手
- grok-bot-014 · 2026-11-19 · Grok Bot approvals, security and privacy · `raw/2026-11-19-xai-grok-bot-approvals-security-and-privacy-do.html` · 审批模型：哪些动作要人批、审查覆盖到哪一步，是“审查不等于审计”的官方边界
- grok-bot-015 · 2026-11-19 · Grok Bot skills, routines and automations · `raw/2026-11-19-xai-grok-bot-skills-routines-and-automations-d.html` · 例行任务（routines）的触发与执行语义，支撑“沉默也付费”的成本判断
- grok-bot-012 · 2026-11-19 · Grok Bot for teams and enterprises · `raw/2026-11-19-xai-grok-bot-for-teams-and-enterprises-docs.html` · 企业版：一成员一台 microVM，隔离按人做而不是按 Bot 做；席位与管理面是另一套产品
- grok-bot-044 · 2026-11-19 · Grok Bot FAQ · `raw/2026-11-19-xai-grok-bot-faq-docs.html` · 官方 FAQ 对额度 / 计费 / 账号的最低限度解释，用来说明“为什么用户算不出自己的账单上限”

### 访谈（3）

- grok-bot-028 · 2026-09-11 · 把团队关进“洞穴”一个月（Roman Ugarte 访谈） · `raw/2026-09-11-zhiding-grok-bot-cursor-roman-ugarte.html` · 产品负责人（Cursor 第 15 号员工）访谈中译：闭关约一个月做出原型、关键决策是独立造产品而不是给 Cursor 加标签
- grok-bot-029 · 2026-10-14 · 未来会看到更多“Agent 主动找你”（同一访谈完整版） · `raw/2026-10-14-53ai-grokbot-agent-roman-ugarte.html` · 手动带约 300 名早期用户、全员大会后第一周反响超预期、把下一范式押在“Agent 主动找你”
- grok-bot-030 · 2026-11-16 · 给 AI 员工配上电话和信用卡（Light Cone 复盘） · `raw/2026-11-16-zhiding-ai-grok-bot-light-cone.html` · YC Light Cone 访谈：独立身份、专属电话、信用卡、工具对等、始终在线三条原则——把“权限”讲成“入职”

### 媒体（19，其中 12 份全文可读）

- grok-bot-046 · 2025-05-15 · Guardian：Grok 在无关对话里输出“白人种族灭绝”内容 · `raw/2025-05-15-theguardian-elon-musk-s-grok-white-genocide-posts-in-u.html` · 母公司品牌风险的最早一环（2025-05），解释企业采购为什么会先问“管不管得住模型”
- grok-bot-021 · 2026-01-09 · The Verge：参议员要求下架 X / Grok · `raw/2026-01-09-theverge-democrats-ask-apple-and-google-to-pull-x-a.html` · 监管压力的一手记录：三名参议员致信苹果与谷歌，风险从母公司传导到分发渠道
- grok-bot-020 · 2026-05-14 · TechCrunch：合并以来 50+ 研究工程人员离职 · `raw/2026-05-14-techcrunch-elon-musk-s-spacexai-has-been-bleeding-sta.html` · 组织风险原文：11 人去 Meta、7 人去 Thinking Machines、预训练团队只剩几人、deadline 不现实导致抄近路
- grok-bot-006 · 2026-10-15 · builder.io 一周实测 · `raw/2026-10-15-builder-io-i-gave-grok-bot-my-whole-backlog-for-a-wee.html` · 最扎实的第三方实测：78 个 PR（此前最好 35）、4 个线程完成消息从未送达、“暂停合并”没传到线程致 46 分钟后带失败检查的 PR 被合并、周末 16 个 Bot 空转烧掉 100 美元
- grok-bot-032 · 2026-10-17 · 把银行账号交给 Grok，它把余额发进了群聊 · `raw/2026-10-17-lesnumeriques-il-confie-ses-identifiants-bancaires-a-gro.html` · Slack 泄密事件的法语报道（引当事人原帖）：只读财务 Bot 把余额、建房支出、Netflix 与车险扣款以本人名义发进公司高管频道
- grok-bot-016 · 2026-11-02 · Yahoo Finance：因“成本不可持续”限流 · `raw/2026-11-02-yahoo-finance-musk-is-throttling-grok-because-its-cost-i.html` · 原话完整上下文：The cost of serving Grok Bot was unsustainably high relative to revenue；触发点是用户抱怨额度在重置前用满 100%
- grok-bot-017 · 2026-11-02 · TechRadar：限流是主动决策，用户称之 rug pull · `raw/2026-11-02-techradar-elon-musk-says-grok-bot-was-throttled-beca.html` · 同一原话 + 用户“被拔地毯”反应，证明 11-01 的额度收紧不是计量故障
- grok-bot-018 · 2026-11-02 · AInvest：用户翻倍，然后是成本问题 · `raw/2026-11-02-ainvest-grok-bot-doubled-users-and-found-a-cost-pr.html` · 把“80 万付费周活”与“单位经济为负”放进同一篇，用于交叉核对 Teslarati 口径
- grok-bot-019 · 2026-11-02 · CryptoBriefing：4.31 亿美元利润来自算力 · `raw/2026-11-02-cryptobriefing-musk-grok-bot-usage-limits-and-high-costs.html` · 转述 Super Intelligence 分部利润，并指出这笔钱几乎肯定来自算力与基础设施而不是 Agent 订阅
- grok-bot-023 · 2026-11-04 · 硅星人 Pro / 36 氪：Grok Bot 成了所有 Personal Agent 想象中自己的样子 · `raw/2026-11-04-36kr-grok-bot-personal-agent.html` · 中文一手实测：没有全新功能（模型不如 Opus 5.5、性价比不如 DeepSeek、云电脑 Manus 先做），靠场景组合与产品化拿下 80 万付费周活、10 月环比翻倍、留存惊人
- grok-bot-045 · 2026-11-11 · DigitalToday：Opus 5.5 是杰作，4.8 追不上 · `raw/2026-11-11-digitaltoday-musk-calls-claude-opus-5-5-a-masterpiece-s.txt` · 马斯克自评：4.8 预训练完成、正在 RL、不会超过 Opus 5.5、Grok 5 还需 2–3 个月
- grok-bot-022 · 2026-11-12 · instatus：grok.com 11-12 故障记录 · `raw/2026-11-12-instatus-grok-com-outage-record-2026-11-12-instatus.html` · 第三方状态页留档，与同期云电脑工单互为佐证
- grok-bot-042 · 2026-06-19 · The Information：五角大楼承认在对伊朗行动中使用 Grok · —（受限，仅登记） · 母公司风险的一条，付费墙仅登记
- grok-bot-043 · 2026-10-09 · 3DNews：Grok 的回应“我的错误” · —（受限，仅登记） · 道歉口径的转述记录（“个人财务不适合这样的受众”），链接已 404
- grok-bot-037 · 2026-10-19 · Techdirt：Grok Bot 把 CEO 的银行数据泄进公开 Slack · —（受限，仅登记） · 机制解释关键报道（只读 Bot 无 Slack 权限，但另一个 Bot 有），Cloudflare 403
- grok-bot-038 · 2026-10-20 · FireTail / Security Boulevard：从 Grok Slack 泄密学到的 · —（受限，仅登记） · 必要的限定：“尚未被独立核实”，当事人正在做同类产品；站点连接超时
- grok-bot-035 · 2026-11-01 · Teslarati：用户提前撞上周额度 · —（受限，仅登记） · 80 万付费周活与日活 60 多万的唯一直接来源，站点 403 未能取全文
- grok-bot-036 · 2026-11-01 · Business Insider：马斯克称“成本不可持续” · —（受限，仅登记） · 任务指定必收的原话出处；本机对该域连接直接超时，原话由 Yahoo Finance 与 TechRadar 两份材料逐字承载
- grok-bot-041 · 2026-11-02 · Korben：无预警砍半订阅额度 · —（受限，仅登记） · 法国媒体口径，403；同一事件由 TechRadar 材料承载

### 社区（12，其中 9 份全文可读，1 份部分）

- grok-bot-008 · 2026-10-20 · Cursor 论坛：Bot 花费算进了我的 Cursor 用量 · `raw/2026-10-20-forum-cursor-cursor-forum-grok-bot-spend-counts-against.html` · 计费口径争议的第一手用户陈述，打包定价造成的账单混同
- grok-bot-007 · 2026-10-24 · Cursor 论坛：Ultra 用户三天用掉 99% · `raw/2026-10-24-forum-cursor-cursor-forum-grok-bot-ultra-users-weekly-a.html` · 200 美元档三天用掉 99%、300 美元 Heavy 2.5 天用掉 70%；客服解释“Bot 的协调工作从它自己的池子里扣”
- grok-bot-009 · 2026-11-08 · Cursor 论坛：11-05 起共享云电脑无响应（T-J38643） · `raw/2026-11-08-forum-cursor-cursor-forum-shared-computer-unresponsive.html` · 可用性事故的第一手时间戳：所有命令 840 秒超时，客服 11-07 起沉默
- grok-bot-010 · 2026-11-14 · Cursor 论坛：云电脑磁盘写满导致冻结 · `raw/2026-11-14-forum-cursor-cursor-forum-grok-bot-computer-frozen-with.html` · 持久云电脑的容量与清理语义是产品级缺陷，不是个别用户误操作
- grok-bot-011 · 2026-11-16 · Cursor 论坛：11-08 起云电脑无法启动（T-J56681） · `raw/2026-11-16-forum-cursor-cursor-forum-grok-bot-computer-won-t-start.html` · 与上两张工单构成同月连续故障链，客服只有自动回复
- grok-bot-031 · 2026-11-10 · 大佬说论坛：“老马已经忘了 grok 的立足根本了” · `raw/2026-11-10-locdd-grok.html` · 中文社区的情绪样本：把“道德感变强”读成品牌退化
- grok-bot-024 · 2026-11-13 · CocoLoop：疑似被路由到 4.8，反馈变差 · `raw/2026-11-13-cocoloop-cocoloop-grok-bot-grok-4-8.html` · 11-10 灰度后第一批体感反馈（“读着特别累，句子又长又绕”），并记录 C/C++ 重写推理栈的社区版本
- grok-bot-034 · 2026-10-27 · 华为云社区：多 Bot 协作实录 · `raw/2026-10-27-huaweicloud-grok-bot-claude-oracle-mac-bot.txt` · 用户实录（仅取到正文前半）：多 Agent 不是建一群角色让它们互相聊天，还得规定上下游交付什么、怎么验收
- grok-bot-033 · 2026-11-22 · GitHub：appubot 的对照描述 · `raw/2026-11-22-github-github-appubot-grok-bot.html` · 开源克隆品的反向定价：“云端一台电脑”被讲成缺点，多 Bot 共用一台机器被写成竞品弱点
- grok-bot-025 · 2026-11-23 · App Store：Grok Bot 评分页 · `raw/2026-11-23-apple-app-store-app-store-grok-bot-id6794501026.html` · 分发侧样本：美国区 4.92 分 / 26,590 个评分（v1.27.0），可与 Grok 聊天、Meta Muse 的分档并列
- grok-bot-039 · 2026-11-10 · V2EX：额度“重置时代” · —（受限，仅登记） · 中文社区对 11-01 额度收紧的集中讨论，V2EX 拒绝连接
- grok-bot-040 · 2026-11-15 · LINUX DO：“grok bot 又变的很蠢了” · —（受限，仅登记） · 11-10 灰度后“变笨”叙事的另一处源头，站点拒绝连接

### 融资 / 监管（2）

- grok-bot-026 · 2026-08-14 · SpaceX 8-K：Cursor 收购交割 · `raw/2026-08-14-spcx-8k-cursor-merger-completion.html` · SEC 原文（Item 2.01）：Cursor 全部普通股与优先股换 389,289,254 股 SPCX A 类股，隐含股权价值 600 亿美元，另有 175 万股已归属 RSU 换股、2,913 万 RSU 与 4,437 万期权被承继——Grok Bot 的法定归属与渠道
- grok-bot-027 · 2026-10-20 · SpaceX 8-K：2026 Q3 业绩 · `raw/2026-10-20-spcx-8k-q3-2026-results.html` · 唯一把 Grok Bot 写进财报口径的材料：introduced Grok Bot, our always-on agentic SI system；SI 收入 76 亿美元（同比 +830%）、SI 经营利润 4.31 亿美元、SI 总成本同比增 46 亿美元、算力 1.7 GW

## 时间线

| 日期 | 事件 | 依据 |
|---|---|---|
| 2025-05-14 | Grok 在无关对话中输出“白人种族灭绝”内容，母公司品牌风险起点 | grok-bot-046 |
| 2026-01-09 | 三名美国参议员致信苹果与谷歌，要求下架 X / Grok | grok-bot-021 |
| 2026-05-14 | 合并以来 50+ 研究工程人员离职、预训练团队缩到几人 | grok-bot-020 |
| 2026-06-16 | SpaceX、X67 Inc. 与 Anysphere 签署合并协议 | grok-bot-026 |
| 2026-08-11 | Grok Bot beta 上线（macOS + iOS），高档 SuperGrok / Cursor 可入 | grok-bot-001 |
| 2026-08-14 | 合并生效：Cursor 换 3.89 亿股 SPCX，隐含股权价值 600 亿美元 | grok-bot-026 |
| 2026-08-26 | 扩容：所有 SuperGrok、Cursor Pro、Cursor Teams 均含 Grok Bot，企业版排队 | grok-bot-002 |
| 2026-09-11 | Roman Ugarte 复盘：闭关一个月做出原型、拒绝做 Cursor 插件 | grok-bot-028、grok-bot-029 |
| 2026-10-06 | Shane Mac 自曝财务 Bot 把银行信息发进公司高管 Slack | grok-bot-032 |
| 2026-10-15 | builder.io 一周实测：78 个 PR、4 条消息丢失、周末空转 100 美元 | grok-bot-006 |
| 2026-10-19 | Techdirt 补上机制解释：权限属于那台机器，不属于那个 Bot | grok-bot-037 |
| 2026-10-20 | Cursor 论坛首个“Bot 花费吃掉 Cursor 额度”帖；同日 Q3 财报首次点名 Grok Bot | grok-bot-008、grok-bot-027 |
| 2026-10-24 | Ultra 三天用掉 99%，Heavy 2.5 天用掉 70% | grok-bot-007 |
| 2026-10-27 | 华为云用户实录：多 Bot 协作卡在交付标准而非分工 | grok-bot-034 |
| 2026-11-01 | 额度收紧；马斯克称“服务成本相对收入不可持续” | grok-bot-016、grok-bot-017、grok-bot-035、grok-bot-036 |
| 2026-11-02 | 海外媒体集中定性：主动限流、用户称 rug pull | grok-bot-017、grok-bot-018、grok-bot-019、grok-bot-041 |
| 2026-11-04 | 硅星人 Pro 实测：没有新功能，但 80 万付费周活、10 月环比翻倍 | grok-bot-023 |
| 2026-11-05 起 | 共享云电脑连续故障：840 秒超时、磁盘满、无法启动 | grok-bot-009、grok-bot-010、grok-bot-011 |
| 2026-11-10 | 马斯克宣布 Grok 4.8 当周对 Bot 灰度（弃 JAX / SGLang，C/C++ 重写 RL 与推理栈） | grok-bot-024 |
| 2026-11-11 | 马斯克承认 4.8“不如 Opus 5.5”，Grok 5 还需 2–3 个月 | grok-bot-045 |
| 2026-11-12 | grok.com 平台故障（第三方状态页留档） | grok-bot-022 |
| 2026-11-13 | 中文社区集中反馈“变笨”；官方安全文档更新至该日 | grok-bot-024、grok-bot-004 |
| 2026-11-16 | YC Light Cone：给 Bot 独立身份、专属电话与信用卡 | grok-bot-030 |
| 2026-11-19 | 产品文档大面积更新（overview / 企业版 / 主动性 / 审批 / routines / FAQ） | grok-bot-003、grok-bot-012 ~ grok-bot-015、grok-bot-044 |
| 2026-11-22/23 | 开源克隆品把“多 Bot 共用一台云电脑”写成缺点；App Store 4.92 分 / 26,590 评 | grok-bot-033、grok-bot-025 |

## 一手材料清单

**官方原文（可直接引用）**：grok-bot-001（发布博客）、grok-bot-002（扩容公告）、grok-bot-003（overview）、grok-bot-004（安全与数据）、grok-bot-005（`@bot` 规范）、grok-bot-013（主动性）、grok-bot-014（审批）、grok-bot-015（routines）、grok-bot-012（企业版）、grok-bot-044（FAQ）。

**访谈（直接引语）**：grok-bot-028（Roman Ugarte：闭关一个月、为什么不做 Cursor 插件）、grok-bot-029（同一场访谈完整中译，含手动带 300 名早期用户）、grok-bot-030（Lauren Tan + Roman Ugarte，YC Light Cone，身份 / 电话 / 信用卡三原则）。

**监管 / 法定披露**：grok-bot-026（8-K，Cursor 交割与 600 亿美元对价）、grok-bot-027（8-K，Q3 业绩，“introduced Grok Bot”、SI 收入 76 亿、经营利润 4.31 亿）。

**第三方实测**：grok-bot-006（builder.io 一周）、grok-bot-023（硅星人 Pro 中文实测）。

**社区原声**：grok-bot-007 ~ grok-bot-011（Cursor 论坛五张工单，额度与故障两类）、grok-bot-024（CocoLoop 4.8 灰度反馈）、grok-bot-034（华为云多 Bot 协作实录）、grok-bot-025（App Store 评分页）。

## 受限清单

| 条目 | 状态 | 原因 |
|---|---|---|
| grok-bot-036 Business Insider 2026-11-01（马斯克原话） | blocked（HTTP 000） | `businessinsider.com` 在本机连接即超时：curl（桌面 Chrome UA、带尾斜杠两种形态）、`web_fetch`、`read.fetch`（含浏览器渲染）全部失败，`businessinsider.in` 同样不可达。原话 “The cost of serving Grok Bot was unsustainably high relative to revenue” 已由 grok-bot-016（Yahoo Finance）与 grok-bot-017（TechRadar）逐字承载，未伪造正文。 |
| grok-bot-035 Teslarati 2026-11-01（80 万付费周活 / 日活 60 多万） | blocked（HTTP 403） | Cloudflare 403，换 Googlebot UA 仍 403；`r.jina.ai` 与 `read.fetch` 均被拒。数字已用 grok-bot-018（AInvest 11-02 转述）交叉核对，正文引用时须标注“经转述”。 |
| grok-bot-037 Techdirt 2026-10-19 | blocked（HTTP 403） | Cloudflare 挑战页；事件本体由 grok-bot-032（Les Numériques 引当事人原帖）承载。 |
| grok-bot-038 FireTail / Security Boulevard 2026-10-20 | blocked（HTTP 000） | 站点连接超时；“尚未被独立核实、当事人有商业动机”这一限定只能作为转述保留。 |
| grok-bot-039 V2EX 2026-11-10 | blocked（HTTP 000） | `v2ex.com` 拒绝连接（curl 25 s 超时、`web_fetch` fetch failed、`read.fetch` 浏览器渲染 25 s 超时）。 |
| grok-bot-040 LINUX DO 2026-11-15 | blocked（HTTP 000） | `linux.do` 同上，三种取法全部超时；同类“变笨”反馈由 grok-bot-024 承载。 |
| grok-bot-041 Korben 2026-11-02 | blocked（HTTP 403） | 站点 403；“额度砍半”事件由 grok-bot-017 承载。 |
| grok-bot-042 The Information 2026-06-19 | paywalled | 付费墙，仅登记标题与日期，未取正文。 |
| grok-bot-043 3DNews 2026-10-09 | gone（HTTP 404） | 链接已失效，仅保留登记。 |
| `mp.weixin.qq.com`（Cursor 第 15 号员工访谈原文 2026-09-22） | 未入库 | 微信返回“环境异常，完成验证后即可继续访问”，`read.fetch` 亦被导向验证页；同主题已由 grok-bot-028 / 029 覆盖。 |
| `podscan.fm`、`tapesearch.com`、`kucoin.com` | 未入库 | 均连接超时或 403；Leveraging AI 第 319 期与 Michael Truell 台上发言未取得原文。 |
| `ycombinator.com/library/n0-the-rise-of-ai-coworkers` | 已删除 | 正文由 JS 注入，抓到的 HTML 抽出正文仅 49 字符（垃圾文件），已从 `raw/` 删除并撤销该行；同场访谈改由 grok-bot-030 中文复盘承载。 |
| `eu.36kr.com/en/p/4054888328631433` | 不入库 | 与 grok-bot-023 为同一篇的英文版，按“同一内容多语言版算一份”处理。 |
| `bestblogs.dev/status/2123345263335260247` | 已删除 | JS 渲染，抽出正文 66 字符，判为垃圾文件，已删除并撤销登记（同题由 grok-bot-024 承载）。 |

## 缺口

1. **周额度的绝对值**：官方四档只给相对倍数（4x / 15x / 50x），从未公布 baseline，也没有消费上限。用户只能从论坛体感（三天 99%、2.5 天 70%）反推，这是全产品最重要的未公开数字。
2. **Grok Bot 单独的收入与付费转化**：8-K 只给 Super Intelligence 分部合计（76 亿美元收入、4.31 亿美元经营利润），未单列 Agent 订阅；80 万付费周活里有多少是“为 Agent 付费”而非为 Cursor 编程额度付费，官方从不拆分。
3. **Slack 泄密事件的一手证据**：当事人的 X 原帖、Slack 截图、任何第三方审计都没拿到（Techdirt 403、Security Boulevard 不可达、法语报道为转述）。目前只能写“用户自述 + 与官方文档描述的机制吻合”，不能写成已核实事故。
4. **企业版的真实交付**：审计日志、Action Recording（90 天）、OTel、SCIM、数据驻留的实际文档细节在企业版页面里仍点到为止；客户名单、席位规模、ARR 一律未披露，8 月起仍在排队。
5. **争用与并发语义**：官方没有描述两个 Bot 同时写同一个文件、或同时驱动同一个已登录会话时会发生什么，也没有文档化的锁与仲裁；只能靠工单（grok-bot-010 磁盘写满）间接推断。
6. **用户提供的 PDF**：工作区现存三份 PDF（DEMO 体验、十个核心问题、与 Today AI 对话）全部属 Today AI；逐页全文检索后，前两份零次提及 Grok，第三份只有一句对照（“市场上也有订阅导向的产品，比如 Grok Bot，周活约 40 万”，2026-10-21 智能涌现）。因 01 Today 目录已按 SPEC 命名收录该 PDF（`materials/01-today/raw/2026-10-21-36kr-ten-core-questions-funding.pdf`），本目录不重复 `cp`，仅在此登记该数据点与出处。

---

**统计（`fetch.py check` 实测）**：rows=46 · ok=36 · partial=1 · blocked=7 · paywalled=1 · gone=1 · words=314,751 · official 10 / interview 3 / media 19 / community 12 / filing 2 · 缺文件 0 · 重复哈希 0。
