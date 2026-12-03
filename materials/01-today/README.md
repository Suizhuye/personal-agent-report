# 01 · Today AI 原始材料库

**一句话现状（3 行内）**：32 份材料全部 `status=ok`、全部有本地全文（182,659 字符），覆盖官方 14 / 媒体 8 / 社区 4 / 访谈 3 / 融资·工商 3。三份用户提供的中文 PDF（晚点、36 氪、硅星人 Pro）已作为一手锚点入库。缺的只有两类：**定价原文**与**任何留存数字**——这两项在公开渠道确实不存在，不是没抓到。

> 检索日期 2026-11-23；字符数按"去标签去空白后计数"（中文按字符、英文按字符估算），PDF 由 PyMuPDF 抽文后计数。

---

## 1. 材料地图（按类型）

### official（14 份，官方一手）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| today-004 | 2026-08-03 | Today：陪你过好一整天的 AI 个人智能体 | [raw/2026-08-03-today-blog-what-is-today.html](raw/2026-08-03-today-blog-what-is-today.html) | 产品机制原件：活记忆可读可改可删、一天两个锚点、确认后才动手 |
| today-023 | 2026-08-03 | 我们为什么做 Today（创始人自述） | [raw/2026-08-03-today-blog-meet-today-founder-letter.html](raw/2026-08-03-today-blog-meet-today-founder-letter.html) | 齐俊元唯一署名长文，"能力先到了、关系还没到"的原始出处 |
| today-005 | 2026-09-20 | Today Bench：12 个维度，3 个问题 | [raw/2026-09-20-today-blog-today-assistant-benchmark.html](raw/2026-09-20-today-blog-today-assistant-benchmark.html) | 自建评测的维度与打分口径，可用来审第三方实测是否被自评带偏 |
| today-006 | 2026-10-09 | Personal Agent 版图 | [raw/2026-10-09-today-blog-personal-agent-landscape.html](raw/2026-10-09-today-blog-personal-agent-landscape.html) | 官方自认的同类名单与分野，品类解释权的第一次公开主张 |
| today-007 | 2026-10-27 | Claude Duet 是什么 | [raw/2026-10-27-today-blog-what-is-claude-duet.html](raw/2026-10-27-today-blog-what-is-claude-duet.html) | 用自家框架解释对手，间接交代差异化（单会话 + 记忆） |
| today-010 | 2026-10-06 | 为什么 AI Agent 需要云端电脑 | [raw/2026-10-06-today-blog-why-ai-agents-need-cloud-computers.html](raw/2026-10-06-today-blog-why-ai-agents-need-cloud-computers.html) | 执行环境的技术主张：主动性如何在后台真跑，而不是只给建议 |
| today-009 | 2026-10-10 | AI Agent 读取邮件与日历的隐私边界 | [raw/2026-10-10-today-blog-ai-agent-email-calendar-privacy.html](raw/2026-10-10-today-blog-ai-agent-email-calendar-privacy.html) | 高敏感权限的授权叙事，与用户"它知道得太多"的恐惧正面对照 |
| today-008 | 2026-10-11 | AI 个人助理该记住什么 | [raw/2026-10-11-today-blog-what-should-ai-agent-remember.html](raw/2026-10-11-today-blog-what-should-ai-agent-remember.html) | 记忆分层与取舍原则，可检验"误记爱规划的人"是否为设计缺陷 |
| today-011 | 2026-09-18 | 录音功能发布说明 | [raw/2026-09-18-today-blog-introducing-today-recording.html](raw/2026-09-18-today-blog-introducing-today-recording.html) | 公测后第一个大功能的时间点，对得上"七个月改两次方向"的节奏 |
| today-012 | 2026-08-31 | Today 隐私政策（英文） | [raw/2026-08-31-today-privacy-policy.html](raw/2026-08-31-today-privacy-policy.html) | 明写 HealthKit 数据加密同步到 Today 云端、第三方 AI Providers 处理内容——"本地优先"叙事的反证 |
| today-013 | 2026-09-07 | Today 服务条款（英文） | [raw/2026-09-07-today-terms-of-service.html](raw/2026-09-07-today-terms-of-service.html) | AI 输出免责与可接受使用的书面边界，平台责任判断依据 |
| today-029 | — | 能力页：长期记忆 / 主动协助 / 任务执行 | [raw/0000-00-00-today-capabilities-spec.html](raw/0000-00-00-today-capabilities-spec.html) | 能力承诺范围：外部动作需批准、草稿/待确认/已完成三态 |
| today-014 | — | 官网首页（功能清单与下载入口） | [raw/0000-00-00-today-homepage.html](raw/0000-00-00-today-homepage.html) | 全平台入口与三条主张；**首页不展示价格**（定价缺口的直接证据） |
| today-032 | 2026-11-15 | App Store 元数据（1.26.0） | [raw/2026-11-15-appstore-app-store-metadata.txt](raw/2026-11-15-appstore-app-store-metadata.txt) | 2026-08-27 上架、主体新加坡 Today AI PTE. LTD.、免费；美区仅 16 个评分（3.75） |

### interview（3 份，创始人/团队一手）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| today-001 | 2026-10-16 | 与 Today AI 聊个人 agent（晚点，程曼祺） | [raw/2026-10-16-latepost-today-ai-interview.pdf](raw/2026-10-16-latepost-today-ai-interview.pdf) | 五个竞争要素、主动性自评"二三十分"、提前自训模型、token 计费批判、留存两极分化 |
| today-002 | 2026-10-21 | 拿到 2 亿美金融资，十个核心问题（36 氪，邓咏仪） | [raw/2026-10-21-36kr-ten-core-questions-funding.pdf](raw/2026-10-21-36kr-ten-core-questions-funding.pdf) | 融资当日十问：为何单会话、为何给助手起名、为何不以任务分窗口 |
| today-027 | 2026-09-21 | 对话 Today AI：长程 Memory 与主动服务 | [raw/2026-09-21-aicoin-dialogue-today-memory-proactive.html](raw/2026-09-21-aicoin-dialogue-today-memory-proactive.html) | 国内版上线前唯一"到办公室聊一小时"的团队访谈：暗信息比提示词重要、北极星不是 DAU |

### media（8 份，第三方实测/分析）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| today-003 | 2026-09-08 | DEMO｜齐俊元重启 12 年前的 Today.ai（硅星人 Pro，樊雅婷） | [raw/2026-09-08-xingren-demo-today-ai-reboot.pdf](raw/2026-09-08-xingren-demo-today-ai-reboot.pdf) | 公测首周一周实测长文：首次全盘扫描现场、双锚点、Memory 驱动 Proactive 的完整还原 |
| today-024 | 2026-09-26 | AI 助理想替我办事，却卡在望京湘菜馆的电话号码上（新浪） | [raw/2026-09-26-sina-blocked-at-hunan-restaurant.html](raw/2026-09-26-sina-blocked-at-hunan-restaurant.html) | 上线第三天的负面实测：淘宝/公众号受阻、不能代打电话，四项落地障碍 |
| today-015 | 2026-10-09 | 我使用国产「个人 AI 助手」的十天（极客公园） | [raw/2026-10-09-geekpark-ten-days-with-today.html](raw/2026-10-09-geekpark-ten-days-with-today.html) | 十天实测的"轻重判断"失败案例：60 分钟足球方案被降级成长任务、错误指令致一小时返工 |
| today-016 | 2026-10-01 | 从「了解用户」到「成为参谋」（界面·窄播） | [raw/2026-10-01-jiemian-from-understanding-to-advising.html](raw/2026-10-01-jiemian-from-understanding-to-advising.html) | 品类分析框架：为何"参谋"比"助理"更难，以及 Today 停在"了解"这一步的证据 |
| today-018 | 2026-10-29 | 齐俊元不太对劲（T 媒体） | [raw/2026-10-29-cniteyes-qi-junyuan-not-right.html](raw/2026-10-29-cniteyes-qi-junyuan-not-right.html) | 中文舆论最直接的质疑：创始人隐身受访、GUI Agent 手机→App 的方向漂移 |
| today-031 | 2026-10-22 | 豆包天才 90 后，融了 13 亿（融中财经） | [raw/2026-10-22-rongzhong-13yi-funding-profile.html](raw/2026-10-22-rongzhong-13yi-funding-profile.html) | 融资侧写：8 家投资方结构、3 月注册到 9 月上线的时间差、创始人履历链 |
| today-017 | 2026-11-04 | 实测：灵光和 Today AI，谁才是中国版 Muse（钛媒体·光锥智能） | [raw/2026-11-04-tmtpost-lingguang-vs-today.html](raw/2026-11-04-tmtpost-lingguang-vs-today.html) | 同题横评：Today="个人助理"、灵光="生活管家"，应用墙前的"限制版答卷" |
| today-025 | 2026-09-24 | So This Is What It Feels Like to Have a Personal AI?（elsewhere.news） | [raw/2026-09-24-elsewhere-personal-ai-first-feel.html](raw/2026-09-24-elsewhere-personal-ai-first-feel.html) | 英文侧唯一长测：查本地 Obsidian 库、生成 HTML 交付物的完整过程，非中文语境独立验证 |

### community（4 份，真实用户发言）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| today-019 | 2026-09-27 | Today 上线 72 小时：第一批用户实测记录（什么值得买） | [raw/2026-09-27-smzdm-first-72-hours-review.html](raw/2026-09-27-smzdm-first-72-hours-review.html) | 国内版上线 72 小时内的用户日志：首次扫描的惊吓点、权限弹窗顺序 |
| today-026 | 2026-09-23 | 即刻：today.ai 的一些体验感受 | [raw/2026-09-23-jike-jike-intimacy-notes.txt](raw/2026-09-23-jike-jike-intimacy-notes.txt) | 种子用户逐条体验：亲密度驱动授权、记下的小事被过度推送、"next step 能查不能办" |
| today-030 | 2026-10-22 | 实测 Today：设置页与模型清单（老马博客） | [raw/2026-10-22-majiabin-settings-and-models-review.html](raw/2026-10-22-majiabin-settings-and-models-review.html) | 只可选内置 DeepSeek V4.1 Flash / GLM 5.3、不开放第三方模型；送 1 亿→3 亿 Token 的变化 |
| today-020 | 2026-11-19 | AI 助理还没学会干活，先学会了管人（什么值得买） | [raw/2026-11-19-smzdm-assistant-as-boss.html](raw/2026-11-19-smzdm-assistant-as-boss.html) | 一天 3–5 条推送且无开关，"主动性越界"最具体的社区证据 |

### filing（3 份，融资 / 工商）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| today-021 | — | 投资界项目库：工商与融资记录 | [raw/0000-00-00-pedaily-company-profile-financing.html](raw/0000-00-00-pedaily-company-profile-financing.html) | 2 轮融资（2026-03-06 天使 IDG；2026-10-21 A 轮 1.5 亿美元）；主体是 2025-12-08 成立的汇翮（上海），注册资本 100 万——与"此间无限"并存，解决主体与轮次口径歧义 |
| today-022 | 2026-03-05 | 此间无限（上海）智能科技成立（注册资本 1000 万美元） | [raw/2026-03-05-jinrongjie-company-registration-1000w.html](raw/2026-03-05-jinrongjie-company-registration-1000w.html) | 法定代表人齐俊元、今朝智华控股 100%、注册地上海青浦、营业期限自 2026-03-04 起 |
| today-028 | 2026-10-21 | 腾讯联手蚂蚁，投了前豆包 PC 端负责人（智东西） | [raw/2026-10-21-zhidx-tencent-ant-funding.html](raw/2026-10-21-zhidx-tencent-ant-funding.html) | 五源资本披露当日最完整的融资稿：8 家投资方、累计 2 亿美元（约 13.36 亿元） |

---

## 2. 时间线（24 条，均可回溯到本库某份材料）

| 日期 | 事件 | 出处 |
|---|---|---|
| 2011 | 齐俊元大三创办健康档案项目（250 万元天使，后失败） | today-018 / today-028 |
| 2012 | Teambition 上线；2014 年买下 today.ai 域名，构想过个人效率助手 | today-003 / today-027 |
| 2019 | Teambition 被阿里以约 1 亿美元收购 | today-028 / today-031 |
| 2025-11 | 从字节离职（此前负责豆包 PC 端） | today-028 |
| 2025-12-08 | 汇翮（上海）智能科技成立，注册资本 100 万元，法定代表人齐俊元 | today-021 |
| 2026-03-04 | 此间无限（上海）智能科技注册，注册资本 1000 万美元，今朝智华控股 100% | today-022 |
| 2026-03-06 | 天使轮（IDG 资本）到位；当时对外口径是"GUI Agent 手机" | today-021 / today-018 |
| 2026-05-13 | 隐私政策生效（2026-08-31 更新） | today-012 |
| 2026-08-03 | 官方发布《Today 是什么》与创始人自述《我们为什么做 Today》 | today-004 / today-023 |
| 2026-08-27 | iOS 版上架 App Store（主体 Today AI PTE. LTD.，新加坡） | today-032 |
| 2026-09-07 | 服务条款生效 | today-013 |
| 2026-09-08 | 全球版公测；硅星人 Pro 发布一周实测 | today-003 |
| 2026-09-18 | 录音功能上线 | today-011 |
| 2026-09-20 | Today Bench（12 维、3 问）发布 | today-005 |
| 2026-09-24 / 09-25 | 国内版上线（晚点记 9-24，官方与媒体多记 9-25，口径不一） | today-001 / today-028 |
| 2026-09-26 | 新浪实测受阻：淘宝、公众号不可达，无法代为通话 | today-024 |
| 2026-10-06 → 10-11 | 官方连发云电脑、品类版图、隐私边界、记忆分层四篇 | today-010 / today-006 / today-009 / today-008 |
| 2026-10-16 | 晚点访谈：主动性自评"二三十分"，留存"做过产品里最好"但两极分化 | today-001 |
| 2026-10-21 | 宣布累计融资超 2 亿美元（A 轮 1.5 亿美元，8 家投资方） | today-028 / today-021 |
| 2026-10-27 | 官方发布竞品解读《Claude Duet 是什么》，开始争夺品类解释权 | today-007 |
| 2026-10-29 | T 媒体发文质疑创始人隐身与方向漂移 | today-018 |
| 2026-11-04 | 钛媒体横评：Today 定位"个人助理"，被应用墙拦在门外 | today-017 |
| 2026-11-15 | App 版本 1.26.0；美区评分仅 16 个（3.75） | today-032 |
| 2026-11-19 | 社区批评集中爆发：一天 3–5 条推送、无关闭选项 | today-020 |

---

## 3. 一手材料清单

**官方原文（14 份可直引）**
- 产品定义与愿景：[today-004](raw/2026-08-03-today-blog-what-is-today.html)、[today-023](raw/2026-08-03-today-blog-meet-today-founder-letter.html)、[today-029](raw/0000-00-00-today-capabilities-spec.html)
- 技术与能力主张：[today-010](raw/2026-10-06-today-blog-why-ai-agents-need-cloud-computers.html)（云电脑）、[today-005](raw/2026-09-20-today-blog-today-assistant-benchmark.html)（自建基准）、[today-008](raw/2026-10-11-today-blog-what-should-ai-agent-remember.html)（记忆分层）、[today-011](raw/2026-09-18-today-blog-introducing-today-recording.html)（录音功能）
- 权限与数据边界：[today-009](raw/2026-10-10-today-blog-ai-agent-email-calendar-privacy.html)（邮件/日历隐私）
- 品类与竞争：[today-006](raw/2026-10-09-today-blog-personal-agent-landscape.html)（版图）、[today-007](raw/2026-10-27-today-blog-what-is-claude-duet.html)（Duet 解读）
- 法律文本：[today-012](raw/2026-08-31-today-privacy-policy.html)（隐私政策）、[today-013](raw/2026-09-07-today-terms-of-service.html)（服务条款）
- 产品页与商店：[today-014](raw/0000-00-00-today-homepage.html)（官网）、[today-032](raw/2026-11-15-appstore-app-store-metadata.txt)（App Store 元数据）

**创始人/团队访谈（3 份）**
- 晚点 LatePost，2026-10-16，程曼祺：[today-001](raw/2026-10-16-latepost-today-ai-interview.pdf)
- 36 氪/智能涌现，2026-10-21，邓咏仪：[today-002](raw/2026-10-21-36kr-ten-core-questions-funding.pdf)
- 赛博禅心（微信公众号原文，2026-09-21），镜像：[today-027](raw/2026-09-21-aicoin-dialogue-today-memory-proactive.html)

**监管/工商/融资（3 份，均非政府原始件，见缺口）**
- 工商：此间无限成立抄录 [today-022](raw/2026-03-05-jinrongjie-company-registration-1000w.html)
- 工商+融资底表：投资界项目库 [today-021](raw/0000-00-00-pedaily-company-profile-financing.html)
- 融资披露：智东西转述五源资本 [today-028](raw/2026-10-21-zhidx-tencent-ant-funding.html)

---

## 4. 受限清单（抓过但没入库，逐条说明原因）

| 目标 | 状态 | 原因与处理 |
|---|---|---|
| 知乎《如何评价……Today？》问题页与回答 | 403 / 空壳 | curl 与 `read.fetch` 均被反爬拦回；未伪造正文，未入库，本条即为其受限记录 |
| 虎嗅《十天实测》4895918、虎嗅《从了解到参谋》4900629 | 405（浏览器 UA 被拦） | `read.fetch` 可读正文，但两篇分别是极客公园、界面·窄播的**转载**；按 SPEC §4.5 不重复入库，已在 today-015 / today-016 的 notes 记明转载 URL |
| m.36kr.com 网页版 | JS 壳（抽出 54 字） | 正文已由 today-002 的 PDF 完整覆盖，不另存 |
| 微信公众号原文《对话 Today AI》 | JS 壳（抽出 60 字） | 改用 aicoin 全文镜像入库（today-027），notes 注明原文出处 |
| reeddaily.com《对话 Today AI》摘要页 | JS 壳（只剩"总结"二字） | 内容不足 100 字，不入库 |
| api.aitntnews.com《原来拥有一个 Personal AI》（十字路口） | TLS 证书不匹配（SSL: no alternative certificate） | 无法取得正文，不入库 |
| news.qq.com（中国经营报融资稿） | JS 壳（抽出 491 字） | 与 today-028 信息重叠，不入库 |
| today.ai `/pricing`（含 `/en/pricing`） | 404 | 官网**没有独立定价页**，这是缺口而非抓取失败 |
| 品玩 pingwest.com/a/317164、知乎专栏转载 DEMO | 200，正文完整 | 与 today-003 同一篇，按转载不重复入库 |

**去重说明**：全库 32 行 URL 无重复、sha256 无重复。同一篇内容最多保留一份，转载 URL 记在原行 notes 里。

---

## 5. 缺口（明知没找到的 5 份）

1. **定价页/订阅档位原文**。官方无 `/pricing`（404），首页不展示价格，App Store 页无内购列表。媒体反复引用的"20 / 200 美元"两档（latepost、36 氪）**至今没有官方页面可核**；国内"现阶段免费 + 送 1 亿 Token / 1 个月 Pro"只在媒体与用户贴里出现（today-030 记录了 1 亿→3 亿的变动）。要补需 App 内付费墙截图或 App Store 内购页。
2. **任何留存数字**。D7/D30 从未公开；"留存是我做过所有产品里最好的"（today-001）与"两极分化"（同篇）是目前唯一的说法，无第三方留存面板、无增长复盘。这是全库最大的证据空洞。
3. **融资公告的原始件**。2 亿美元只有五源资本"披露"经媒体转述（today-028、today-031），没有基金官网新闻稿、没有 SEC/港交所类披露、没有工商股权变更登记（today-021 只到 2 轮/10.17 亿元）。
4. **中国境内合规文件**。生成式 AI 服务上线需算法备案与安全评估，本库未找到 Today 的备案编号公示、个人信息保护影响评估或任何监管文书；隐私政策为英文、运营主体为跨境实体（新加坡 Today AI PTE. LTD.），与境内主体「此间无限」的数据处理关系无官方说明。
5. **英文侧独立深度评测**。除 elsewhere.news 一篇（today-025）外，The Verge / TechCrunch / WIRED / NYT 均未报道 Today；海外社区（Reddit/HN）无有效讨论。这意味着"海外版 9-8 公测"目前只有中文媒体在证，样本极小（美区 16 个评分）。

---

*本 README 与本目录 `sources.csv`、`raw/` 一一对应；`sources.csv` 为机器可读真源，本文件为人类可读索引。*
