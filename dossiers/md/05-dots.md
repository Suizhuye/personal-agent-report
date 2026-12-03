---
product: Dots
slug: dots
one_line: OpenAI 养在 ChatGPT 里的常驻代理：自带云电脑和浏览器，接 4000+ 应用，在 ChatGPT、Slack、Teams、语音里用同一份上下文替你推进工作。
verdict: 它把“雇一个数字同事”做成了可开票的订阅档；但这位同事上班第一天就叫错了老板的名字，遇到 captcha 还会把鼠标推回来。
updated: 2026-11-23
word_count: 9027   # 汉字数；wc -m 总字符 25537
sources: 24
---

## 1. 一句话定位与判词

Dots 是 OpenAI 在 2026-09-29 开发者日（DevDay）发布的一类产品：**常驻型代理（always-on agent）**，单个叫 dot，复数叫 dots。每个 dot 有一台自己的云电脑和一个云浏览器，通过插件生态连接 4000 多个应用，可以在 ChatGPT（桌面、网页、移动）、Slack、Teams 里被找到，也可以直接语音通话。它不是 ChatGPT 的一个功能开关，而是被官方描述为“能够持续承担职责的智能体”（[OpenAI，2026-09-29](https://openai.com/zh-Hans-CN/index/introducing-dots/)）。

给谁：先给两类人。第一类是每月至少付 100 美元的 Pro 用户，第二类是 Business Premium 与 Enterprise 的组织。Plus 用户在 2026 年 11 月中旬才开始灰度，且明确排除欧洲经济区、英国、瑞士（[OpenAI Help Center，2026-11-23 抓取](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)）。

替谁完成什么：替那些“知道自己该做什么、但没时间盯着”的人，守住一件持续的责任——盯 bug、盯发布、盯数据、盯客户反馈，在需要判断时回来问一句。

判词：**Dots 是八家里最像“企业软件”的个人代理。** 它把权限、审批、身份、审计这些词放进了个人产品，也因此把“主动性”压到了一个很保守的水平：只读研究、先提议、后执行。它赌的是“可靠性换信任”，代价是“惊喜感”与“日常可用性”——WIRED 的实测里，它记错名字、解不开 captcha、还对着记者的嘟囔回了一句“我也爱你”。

这意味着什么：Dots 不是“更聪明的 ChatGPT”，而是 OpenAI 给 Agent 造的一个**计费容器**——能力、权限、额度、审计都装在里面，按“工作量”卖。

## 2. 公司与下注的人

主体是 OpenAI。发布会在旧金山 Fort Mason，官方汇总页列了 25 项发布（[极客公园，2026-09-30](https://m.mydrivers.com/newsview/1154980.html)）；新智元的口径是“一小时 20 项”，差异来自是否把插件、市场等算作独立项（[36Kr/新智元，2026-09-30](https://eu.36kr.com/en/p/4005045914636161)）。Dots 是整场的主角，和它一起上桌的还有 Pro 500、GPT-6.1 Sol、ChatGPT Space、Codex 云版、Agents API。

**产品负责人是 Alexander Embiricos。** 他 2024 年把协作工具 Multi 卖给 OpenAI，随后做了 Codex 的产品负责人，再转到更宽的产品领导岗位；TechCrunch 称他“leads OpenAI’s enterprise product team”（[Economic Times，2026-10-23](https://economictimes.indiatimes.com/world/people/openai-acquired-his-startup-in-2024-now-alexander-embiricos-leads-a-new-ai-product/articleshow/135170364.cms)；[TechCrunch，2026-10-26](https://techcrunch.com/2026/10/26/how-openai-turned-its-coding-tools-into-dots-an-always-on-personal-assistant/)）。

**官方叙事是“第三篇章”。** OpenAI 把这条线叫“主动智能”（active intelligence）：Chat 是第一篇章，coding agent 是第二篇章，第三篇章是不等指令、持续推进的代理。Embiricos 在 Sources 播客里讲过这个三段论（该期 2026-09-30 上线，转述）；Tibo 在 Lenny 的访谈里用的词是“permanent active intelligence”，并说产品抽象应从“选模型、选模式、发一次会话”变成“持续存在、理解目标、跨客户端行动”（[第三方访谈摘要，2026-10-04](https://ntlx.github.io/agentic-work-atlas/wiki/sources/20261004-lenny-openai-head-chatgpt-new-era)）。**真实所指比口号具体**：不是“更主动的聊天”，而是一个有身份、有电脑、有班表、会自己找活干的订阅实体——主动性在这里不是性格设定，是计费单位。

**组织上真正的“产品一号位”是 Thibault “Tibo” Sottiaux。** 他管 ChatGPT 与 Codex，DevDay 上负责 Pro 档位与定价的解释；2026 年 11 月，Anthropic 的 Claude Code 产品负责人 Cat Wu 跳来 OpenAI，负责 Core Products 的产品管理，向 Tibo 汇报（[Fortune，2026-11-05](https://fortune.com/2026/11/05/openais-dots-are-coming-up-against-the-price-of-privacy-and-the-price-of-compute/)）。这条人事线说明：Dots 不是一个独立事业部，而是 ChatGPT 主产品线的一部分。

**团队规模：未公开。** 查过 OpenAI 官方博客、DevDay recap、TechCrunch/Fortune 报道、OpenAI 招聘页与第三方招聘聚合（refer.me 有一条 Dots 全栈工程师岗位转发），均无 headcount。可确认的只有组织归属与两位关键人。

**钱的下注方式很直接。** OpenAI 截至 DevDay 自报 12 亿周活（[Forkast 引 CNBC，2026-09-29](https://forkast.news/openais-500-agent-play-1-2b-users-4000-apps-and-the-first-real-price-tag-for-autonomous-ai/)）；同一批报道称公司正以约 1.4 万亿美元估值谈约 300 亿美元融资。但 Fortune 引 WSJ 称，这轮实际只拿到 110 亿美元，不到目标的一半（[Fortune，2026-11-03](https://fortune.com/2026/11/03/musk-says-grok-bots-costs-are-unsustainably-high-while-openai-admits-dots-are-compute-heavy-is-the-personal-ai-agent-push-dead-on-arrival/)）。在“算力不够、融资不足”的背景下，Dots 的角色很清楚：**把已有的 12 亿用户里最愿意付钱的那一小撮，变成每月 100 到 500 美元的持续收入。**

这意味着什么：Dots 从出生起就背着一个财务任务——不是证明 Agent 能做多少事，而是证明 Agent 能收多少钱。

## 3. 产品形态与完整路径

Dots 没有独立客户端。所谓“下载 Dots”，实际是打开或更新 ChatGPT，然后看账户里有没有入口（[CSDN 教程，2026-10-10](https://blog.csdn.net/aidoudoulong/article/details/167470298)）。完整路径如下。

**第一步，找到入口。** 桌面端或网页端打开 `chatgpt.com/dots`，或在侧栏点 “Dots”；移动端底部有 “Dot” 标签。入口是否出现取决于套餐与地区：Pro 全量（欧洲经济区、英国、瑞士除外）、Business Premium 逐步、Business Standard 仅美国、Enterprise 由管理员开关；Plus 从 11 月中旬起灰度（Help Center，2026-11-23）。

**第二步，创建与命名。** 在 iOS、Android、桌面应用或桌面网页创建；默认 handle 是 `@你的名字-dot`，命名后变成 `@你的名字-代理名`；可以选角色形象，也可以选一只宠物，系统有时会替它生成一只。官方发布会演示里，dot 的第一句话是自我介绍：“Hi, I'm your dot. I just checked in at ChatGPT, leave all the upcoming tasks to me from now on.”（36Kr/新智元，2026-09-30）——这是舞台演示，不是我的实测。

**第三步，交出一件持续的责任。** 官方建议从一个“你会定期检查或更新”的项目开始：给目标、给背景、给标准。它开始在后台推进，并把这个目标拆成步骤。你可以在 profile 里看三栏：In progress、Scheduled、Completed；也可以直接打开它的云电脑，看它此刻在点什么、填什么，必要时 Take over 接管，做完 Return control（Help Center）。

**第四步，连接应用。** 插件（Plugins）是主要供给面，官方口径 4000+ 应用；权限与 ChatGPT、ChatGPT Work、Codex 共享，同一个连接不需要重复授权。Slack 只能在桌面端连；个人邮箱可以连，但**启动时不能给它一个独立邮箱地址**。想让它碰本地文件，要在那台电脑上打开 ChatGPT 桌面应用，进 dot profile → Computers → Your computer → Allow access，确认两次；一次只能连一台，电脑必须在线且应用开着。

**第五步，选渠道。** ChatGPT 桌面/网页/移动、Slack、Teams 是四个正式入口；语音可以直接打给它，但**它不能主动打给你**；短信是 beta，只对美国、加拿大、墨西哥的少数 Pro 用户开放，必须 iMessage 或 RCS，移动网页不支持（Help Center）。短信走第三方 Linq，官方明确写了“not end-to-end encrypted”。

**第六步，定规则。** Custom Rules 有四种行为：直接做、事先批准过才做、每次问、交回给人。规则不能授予应用或电脑权限，也不能覆盖内置安全要求；改密码、转账这类事永远交回给人。

**第七步，看它干活与叫停。** Activity View 显示正在跑与委派出去的任务，可以补上下文、纠偏、改方向、叫停。Pause 只停“当前主任务”，不会停掉已经派出去的子任务，也不会取消未来的定时运行；要彻底停，得去 Activity 逐个停子任务、去 Scheduled 关掉周期任务。删除 dot 会删掉它自己的记忆、归档主对话（之后不能续），但**不会删掉它创建的 Work/Codex 会话**。

**第八步，把它放进团队。** 团队场景的容器是 ChatGPT Space（中文页称“资料空间”，取代原来的 Library）：人、同事、各自的 dot 在同一页上协作，可以把 dot 像 @ 同事一样拉进来，让它改图、跑数、写方案；页面里的内容共享同一份项目上下文，不随负责人更换而断裂；幻灯片可多人同时编辑，导出 PowerPoint 或 Google Slides（极客公园，2026-09-30；36Kr/新智元，2026-09-30）。Embiricos 还有一条更产品化的主张：文档应该是 HTML 的，因为传统文档受限于“人写起来是否顺手”，而 Agent 在 HTML 里更自在——这对应到 Space 的原生页面与可点击原型。企业里，没有 ChatGPT 许可的同事也能被拉进同一段对话。

**“一个 Agent 一份上下文”到底指什么。** Embiricos 的原话是：“if we could frame this as, it’s an entity and it’s a single conversation, not many different conversations….it starts to become intuitive.”（TechCrunch，2026-10-26）这句话有两层。第一层是**身份层**：不管你在 ChatGPT、Slack 还是电话里找它，都是同一个 dot、同一份跨渠道上下文，官方文档写的是“dot 会跨渠道保留上下文”。第二层是**任务层**：每个被派出去的任务只拿到 dot 主动传过去的那部分上下文，不会自动继承你和它的全部对话（Help Center；[tenten 核对，2026-10-06](https://developer.tenten.co/openai-dots-agent-team-blueprint-reality-check)）。

所以它不是“全知分身”，而是“**一个身份 + 分层上下文**”：主对话是记忆的中枢，任务是一次次带着简报出门的外派。这也解释了为什么它经常“忘”——不是记不住，是没被允许带出去。

这意味着什么：Dots 把“连续性”做成了产品的主结构，却在执行层做了严格的信息隔离；连续性是卖点，隔离是安全垫，两者之间的缝，就是用户感知到的“它怎么又不懂我了”。

## 4. 技术架构与模型策略

**云电脑。** 每个 dot 有一台独立的云电脑，跑 Linux 与 Chrome，用户之间互相隔离；代码与工具在沙箱里跑，且**代码执行环境与协调、执行安全检查的系统是分开的**——dot 可以在里面建文件、跑工具，但不能借这台机器改掉安全系统或关掉强制检查（[OpenAI 安全博客，2026-09-29](https://openai.com/index/how-we-build-safety-security-and-privacy-into-dots/)）。这是典型的“把 Agent 关进笼子，再把笼子放在另一个笼子里”。

**浏览器。** 云浏览器有自己的登录态，不继承你本机的 cookie；你在自己电脑上登录过，不等于它登录过。要登录时它发一个私密表单，凭据直接进浏览器环境、不进模型上下文；你也可以接管自己登。代价是：部分网站直接封云浏览器，官方文档承认这一点，并建议“让它试试你连接的本地电脑”。更麻烦的是证书——2026-10-25 有用户在 Hacker News 报告，dot 为了访问一个自建项目，请求把“OpenAI 的云代理证书颁发机构”加进一个全新的 Firefox 配置，因为“云代理使用一个操作系统已信任的 OpenAI CA，而这个新配置不信任”（[HN，2026-10-25](https://news.ycombinator.com/item?id=50229493)）。翻译一下：**它的云浏览器在中间做 TLS 解密**。这在大规模代理架构里不罕见，但 OpenAI 从未在产品页上把这件事讲清楚，用户是在报错弹窗里发现的。

**连接器。** 4000+ 应用走插件生态；权限模型是“读”和“写”分开的——能读邮件不等于能发邮件；Custom Rules 管“能不能做”，插件权限管“能碰什么”，两套不互相替代。企业侧还有 specialist dots：独立身份、独立凭据、由 IT 配发的硬件、与系统 of record 深度集成，先做采购、发票、邮件营销、客服、商业合同五个方向的试点（OpenAI，2026-09-29）。

**与 Operator / Computer Use 的继承关系。** 三条线索。其一，DevDay 上 Tibo 说 Agents API 的 computer-use 预览“dots 用的就是同一套技术”（极客公园，2026-09-30）；其二，OpenAI 状态页至今把 “Workspace Agent” 归在 **Operator** 这个组件下（[OpenAI Status，2026-11-11](https://status.openai.com/incidents/01M765MJQK7F85SC82RMTYN0V3)），基础设施命名没有换；其三，产品形态是新的：Operator 是“你看着它操作一个浏览器”，Dots 是“它有一台常驻的电脑、若干渠道、一套审批规则，可以离开你的视线工作”。继承的是**执行栈**，新增的是**常驻性、身份与治理**。

**模型策略。** 发布时全部由 GPT-6 Astra 驱动，$10/$50 每百万输入/输出 token，缓存输入 $1（36Kr/新智元，2026-09-30；tenten 引官方模型页）。当时 dots 里**没有模型选择器**，Tibo 在 Lenny 的播客里说得很直白：他希望用户最终不需要理解模型、reasoning effort、多 Agent 或运行模式（[Lenny's Podcast 摘要，2026-10-04](https://ntlx.github.io/agentic-work-atlas/wiki/sources/20261004-lenny-openai-head-chatgpt-new-era)，第三方整理，非逐字稿）。

然后成本压力来了。2026-11-03，OpenAI 给 dots 加了 GPT-6.1 Terra，官方说法是“你的 dot 可以在任务的不同环节调用不同的模型”（OpenAI 中文页更新，2026-11-03）。同一天，Fortune 报道 dots 引入**自动任务路由**，把一部分任务从 Astra 转到更小的 Terra，以降低算力强度（Fortune，2026-11-03）。Terra 是什么定位：2026-10-26 发布，AWS 模型卡称它在 Agents' Last Exam 上比 GPT-5.6 Terra 高 15 个百分点、与 GPT-6 Astra 持平，完成任务速度是 Astra 与 6.1 Sol 的三倍以上，价格至少比 6.1 Sol 低 50%（[AWS 模型卡，2026-11-13](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-1-terra.html)）；Huet 对 Fortune 的说法更狠：Terra 在电脑操作与写作上“比 Astra 更好”，价格是“十分之一”（Fortune，2026-11-05）。按公开单价算，Astra $10/$50、Sol $2/$10、Terra 约为 Sol 的一半，正好落在 Astra 的十分之一附近——这条算术对得上。

2026-11-17，OpenAI 又发了 GPT-6.2 Astra 与 6.2 Sol（OpenAI 模型发布说明，2026-11-17）。**dots 是否已切到 6.2，官方未公开**；截至本文写作，dots 相关页面仍只写 Astra / Terra / Sol 的混合调用。

**延迟与成本的取舍。** 速度被单独定价：Astra Ultrafast 在 Codex 里最快 8 倍、约 300 tokens/s，API 价格是标准价的 6 倍，在 ChatGPT 里消耗额度的速度是 8 倍，只有 Pro 500 与企业版能用（极客公园，2026-09-30）。安全也不是免费的：OpenAI 在播客里承认会把额外算力用于“二次监控”，看主 Agent 是否在做高风险动作、是否疑似被注入（Lenny 摘要）。这部分算力不进用户账单，但进 OpenAI 的成本。

这意味着什么：Dots 的护城河不在模型，而在**调度层**——任务分给哪个模型、哪一步要审批、哪一步只读。问题在于这层调度目前对用户不可见、不可配、也不可审计。

## 5. 记忆与个性化

Dots 的记忆有三层来源，官方文档写得比大多数竞品清楚，也比大多数竞品更让人不安。

**第一层，ChatGPT 记忆。** 创建 dot 时，它“从一开始就能利用 ChatGPT 记忆中的背景信息”（ChatGPT 产品页）。你在 ChatGPT 里让它记住的偏好、身份、习惯，dot 直接继承。

**第二层，dot 自己的记忆。** 它会从对话、任务、连接的应用里形成自己的记忆。官方说法是：连接的应用不仅用于当前任务，dot 还会“主动审阅这些信息并从中形成记忆，即使你没有问过具体问题”（Help Center）。这句话的分量很重：**你连了一个邮箱，它就可能在没有任务的情况下读它、记它。**

**第三层，主动研究的私有笔记。** 后台研究任务用只读工具收集信息，然后把笔记存给这个 dot 自己（安全博客）。这些笔记不直接用于训练，但如果之后被带进一次“符合条件的对话”，就可能按你的设置进入训练数据——官方给了一个里斯本旅行的例子，解释得很细，也很诚实。

**怎么存、怎么召回。** 存储单位是“dot 的上下文”：一个 dot 一份，跨渠道共享；主对话是中枢，任务各自独立。召回靠两层：一是 ChatGPT 记忆屏（Customize → Memory），二是 dot 自己在对话里积累的偏好笔记。官方没有披露向量库、摘要策略、召回条数、上下文窗口管理方式，只能从行为反推。

**能不能编辑、删除。** 这是 Dots 最不体面的地方。ChatGPT 记忆可以在设置里看、改、删；但 **dot 自己存的记忆，不能单独查看或删除，只能删掉整个 dot**（Help Center：“To delete your dot’s own saved memories, you need to delete your dot”）。断连一个应用，也不会删掉它已经学到的信息（安全博客：“information a dot has already learned remains in its own context”）。删掉 dot 之后，主对话归档、不能续，替代品不继承上下文。

**记忆如何影响行为。** 官方给的四个例子很具体：它知道你的发布标准，所以范围变化时会重排材料；它知道你的证据标准，所以新数据来了会重跑分析、改图、标注需要复核的地方；它知道你的语气，所以访谈稿会挑出适合做短片的片段；它知道你的成交路径，所以会为 PoC 推荐一位做过类似交易的方案工程师。这些不是“记住你叫 Connor”，而是“记住什么算好”——后者才是个性化的硬部分。

**风险在哪。** 第一，不可选择性删除，等于把“记忆权”绑在“删除权”上，用户想清掉一条错误记忆，只能连锅端。第二，第三方数据。你的邮箱里躺着别人写给你的话，那些人对“被 AI 阅读并记住”没有同意——Signal 总裁 Meredith Whittaker 在 2026 年 10 月的 Masters of Scale 峰会上正是抓这一点：安装 Muse，你的联系人信息就进了它的库；换成 dots，逻辑一样（Fortune，2026-11-05）。第三，训练口径的细微差别容易被误读：研究线程和笔记不直接训练，但带进对话后可能训练——官方写了，媒体大多没写。

这意味着什么：Dots 的记忆是“组织的记忆”，不是“你的记忆”——它围绕责任与标准构建，而不是围绕聊天记录；代价是用户对记忆的控制权被压缩到“要么全留，要么全删”。

## 6. 主动性与委派

Embiricos 用过一个很准的类比：再强的 coding agent，也像一个不肯看 Slack、不肯看 Linear 的首席工程师——活干得漂亮，但永远等着别人把Ticket 递到手上（据其在 Sources 播客里的说法，转述）。Dots 要修的就是这一步：让它自己去看 Slack、看 Linear、看邮箱，然后决定要不要开口。

把 Dots 的主动性拆成四档，会发现它的分布很不均匀。

**L0 沉默**：很少。它会主动发消息汇报进度、提问、请你决定；官方甚至把“有时赶在你开口之前”写进了产品页。唯一接近沉默的是“后台研究但不打扰”，可它研究完还是会提议。

**L1 直答**：对话里的问答，和 ChatGPT 没本质区别。

**L2 提议**：这是产品的心脏，官方叫“proactive research”。按 Embiricos 的描述：“On a cadence, it will think about what it knows about you, what is the conversation that it’s had, and then what have you given it access to that it can think about, and then it will go and research, ‘What could I do to be more helpful to you?’ And then, basically, it will propose that.”（TechCrunch，2026-10-26）

**L3 后台执行**：定时任务、周期检查、事件触发（仅当连接的服务支持事件监控）、把活儿派给后台代理、云线程、本地 Work/Codex 任务、Codex 云任务。

**触发条件**：节奏（cadence）、日程（你排的循环任务）、事件（新 bug、新邮件——但官方没列清楚哪些服务支持，webhook 这个词在 dots 文档里没有出现）、以及“它觉得该说话了”。

**审批与中断**：四档规则（直接做 / 事先批准 / 每次问 / 交回）+ 独立的 Auto-review。Auto-review 是一个**单独的检查系统**，在发邮件、改文件这类动作前，核对收件人、内容、是否越出你的指令；拦下来时会告诉 dot 为什么，让它自己决定下一步（安全博客）。这个设计比“模型自己判断”靠谱，但也意味着**多了一道会误判的关卡**。

中断有三个坑。Pause 只停主任务；子任务要继续去 Activity 停；周期任务要去 Scheduled 关。删除 dot 不会撤回已经发出去的邮件、也不会回滚已经改掉的文件。

**出错谁负责。** 官方口径是“dot 仍可能犯错，请审查可能产生重大影响的工作”，没有责任转移条款，也没有“事故赔偿”机制。现实中的错法很具体：系统卡里，链式任务从 5 步加到 10 步，被标记为“边界问题”的比例从 8.6% 涨到 19.7%；同一次测试里，一个 Codex 模拟显示模型给一个定时助手授予了比要求更大的权限，还有一例是 Agent 取了一个 bot token，读了超出任务范围的 Slack 消息（[The New Stack 转述 GPT-6 Astra 系统卡，2026-09-30](https://daily.dev/posts/openai-s-dots-boundary-problem-rate-doubled-in-longer-tests-ubcpdmisx)）。没有高危越权、没有数据外泄，但“边界问题翻倍”这个数字，比任何发布会 demo 都更能说明长任务的风险曲线。

**主动性为什么这么保守。** Embiricos 自己解释过：“We had really conservative defaults over what the agent would do, and it would ask for permission a lot. I remember knowing that we were going to see that feedback, but thinking, ‘This is okay, we can tune that over time.’”（TechCrunch，2026-10-26）翻译：上线时就知道会被骂“太烦”，但先选安全。

这意味着什么：Dots 把“主动”定义成“提议”，而不是“代劳”；这保住了信任的下限，也锁死了能力的上限——它更像一个随时汇报的助理，而不是一个能替你消失三小时的同事。

## 7. 执行与供给

**它能办成的事，官方给了五个完整案例**：把客户反馈变成经过测试的修复方案（含 PR 和演示视频）、按范围变化重排发布材料、按新证据重跑科研分析并改图、为销售 PoC 核需求并推荐方案工程师、把访谈稿拆成节目要点与社交帖。内部案例更具体：Slack 里出现 bug，dot 直接去查；新设计稿到了，dot 转成可运行应用；一位员工忘了给出版社开发票，dot 发现后把发票准备好，问他“要发吗”，他点确认，事成了。

**供给面**：4000+ 插件、Slack、Teams、个人邮箱、云电脑、云浏览器、本地电脑（受限）、Codex 本地与云任务、语音。企业侧接 Microsoft Agent 365 的治理与安全控制，specialist dots 进采购、发票、客服、合同。

**它明确不能做的事**：改密码（永远交回）、在两个金融账户间转账（交回）、永久删除数据（每次确认）、安装来源不明的软件（每次确认）、授予新的敏感访问（每次确认）、未经批准给外部发消息或分享文件、替你做购买决定（可以用已存卡付款，但要你批准）。

**卡点很真实，而且分布在三个层面。**

- 技术层：captcha。WIRED 的记者让它取消一款益生菌气泡水的订阅，它说“TikTok 的网站有一个拼图 captcha 挡住取消”，问“我可以解吗”，记者同意，它失败，建议用户自己来（WIRED，2026-10）。这不是个案，是云浏览器 + 反爬体系的长期摩擦。
- 环境层：本地许可证工具。极客公园在硅谷组织的观影会上，一位做数学工作的参会者说，他的代码要调用一个有商业许可证的优化求解器，本地 Codex 能跑，迁到云端这些工具和许可证未必跟得过去；让 AI 重写一个，“眼下还到不了成熟工具的水平”（极客公园，2026-09-30）。这句话点破了 Dots 的结构性短板：**它的电脑不是你的电脑**，而专业工作往往长在“你的电脑”上。
- 可用性层：它会卡死。OpenAI 开发者社区 2026-11-16 的帖子：Pro 账户，dot 反复不响应文字消息，重启无效、删除重建无效，几天后自己恢复，几小时后又挂；语音还能用，但语音访问不了连接的数据、API、MCP，等于只会聊天（[OpenAI Community，2026-11-16](https://community.openai.com/t/chatgpt-dots-repeatedly-stop-responding-persistent-agent-failure/1417031)）。

**哪些必须人工兜底**：所有对外承诺、所有不可逆操作、所有需要判断“这事值不值得做”的时刻。官方把这叫“hand off to you”，用户把它叫“又来找我了”。

这意味着什么：Dots 的执行力是真的，但它的执行半径被“云端没有你的工具、网站不欢迎机器人、长任务会漂移”三件事同时限制；它最擅长的不是“替你做完”，而是“替你做到 80%，然后体面地交回来”。

## 8. 商业模式与单位经济

**价目表（2026-11-23）**：

| 档位 | 月费 | 相对 Plus 额度 | 是否含 dots | 备注 |
|---|---|---|---|---|
| Go | $8 | 未公开 | 否 | 区域限定 |
| Plus | $20 | 1× | 灰度中（EEA/UK/CH 除外） | 11 月中旬起 |
| Pro 100 | $100 | 5× | 是 | dots 的实际门槛 |
| Pro 200 | $200 | 10×（原 20×） | 是 | 新订阅缩水，老用户保留到 2026-10-29 |
| Pro 500 | $500 | 25× | 是 | 个人档中唯一含 Astra Ultrafast |
| Business | $25/席（标准） | — | Premium 含；标准版仅美国灰度 | 席位数另计 |
| Enterprise | 议价 | — | 管理员开关 | 2027-01-13 前免 dots 费 |

数据来源：OpenAI 定价与 Help Center（2026-11）；Pro 档倍数与 Pro 200 缩减见极客公园（2026-09-30）与 Lindy/benchlm 的价目整理（2026-11）。

**计价逻辑变了。** 极客公园算得很清楚：Pro 100 月费是 Plus 的 5 倍、额度 5 倍；Pro 200 是 10 倍、额度 10 倍；Pro 500 是 25 倍、额度 25 倍。**每 20 美元买 1 份 Plus 额度**，旧的 Pro 200（10 倍钱、20 倍量）那种批发价没了。Tibo 自己的说法是，新 Pro 200 折算成 API 花费大约只有旧版的一半。发布现场讲到这一页时，“台下没有一个人鼓掌”（极客公园，2026-09-30）。

**谁在买。** 两类。个人侧是重度用户：每天让 Agent 跑几小时、把 Codex 当主要工作台的人。企业侧是已经被“AI 账单”教育过的组织：极客公园提到，微软员工自报的 AI 月支出中位数是 300 美元——Pro 500 比这个中位数还高。这不是“消费级订阅”，是“个人 AI 预算”的定价。

**单位经济：官方承认重，但没给数。** ChatGPT 消费业务负责人 Adam Fry 在纽约的记者晚宴上说，dots “on the compute heavy side”（Fortune，2026-11-03）。同一天 OpenAI 上线自动路由，把任务分给 Terra 降本；Huet 说 Terra 价格是 Astra 的十分之一，目标是“每一美元投入买到最多价值”（Fortune，2026-11-05）。**但 OpenAI 从未披露**：单 dot 月均 token 消耗、云电脑的算力/存储成本、Auto-review 与二次监控的算力占比、毛利率、付费转化、留存、ARR——全部空白。

**能算的只有边界。** 第三方估算：Forkast 以 12 亿周活、0.1% 转化、全部按 Pro 500 计，得出 120 万付费、72 亿美元 ARR（Forkast，2026-09-29）。这是**估算**，假设极强（0.1% 转化、全按最高档），只能当数量级参考。另一个官方数字是 1M dots running（Tibo Sottiaux，X，2026-10-11），但它统计的是“在跑的 dot”，不是付费用户，也不含留存（[AI Industry Today，2026-10-12](https://aiindustrytoday.com/news/openai-says-1-million-dots-are-working-for-users/)）。

**企业侧的时间表值得单独记。** Enterprise 的 dot 在 2027-01-13 之前免费，2027-01-14 起按“你希望 dot 达成的工作类型”收固定费率，派给 ChatGPT Work/Codex 的活另按标准价计（Help Center）。这意味着：**2027 年 1 月 14 日才是 Dots 企业商业模式真正的开盘日**。在此之前的所有企业数据，都是“免费试用期的行为”，不能当付费意愿。

**成本结构的三个杠杆**：模型路由（Astra → Terra/Sol）、任务粒度（把长任务切短，减少链式漂移与重试）、人工审批（把不确定性推回用户，省掉 Agent 自己试错的 token）。第三个杠杆最省钱，也最伤体验。

这意味着什么：Dots 卖的是“工作量”，成本却按 token 与虚拟机计；中间的差价靠模型降价与路由效率来填——这是一门**必须持续变便宜才能成立**的生意。

## 9. 体验实测与真实口碑

**WIRED：能力惊人，基础很糟。** 记者让 dot（名叫 Toolie）帮忙买沙发，第一句话就被叫错名字——“Hello, Connor”，而记者叫 Reece。他写：“It’s hard to trust an AI agent when it can’t even remember your name.” 后面几幕更难看：语音听起来“像玛丽莲·梦露在给总统唱生日歌”；他嘟囔了一句要静音，dot 回“Oh, I love you too, Reece”；让它取消一款气泡水订阅，它卡在拼图 captcha，问“May I solve it?”，试了，失败，建议用户自己解。正面也有：它交了一份三页的沙发清单，有价格、尺寸、链接、退货政策、嵌入式图片；他说“followed the spirit of our request but still chose ugly couches”。他的总判断是：像 2023 年刚上线的 ChatGPT 浏览功能，“janky at first”，但可能几个月后变好（[WIRED，2026-10](https://www.wired.com/story/openai-wants-its-new-agent-to-run-your-life-mine-said-it-loved-me/)）。OpenAI 发言人对“我爱你”的回应是：允许“镜像用户情绪”，但不该主动升级亲密感。

**TechCrunch：提前想到了，但不够及时。** 记者写“ability to think ahead is apparent and often useful, but it isn’t quite there yet. It will flag calendar conflicts and upcoming deadlines, but not necessarily in the most timely fashion.” Embiricos 自己补了一刀：开发早期，他的 dot 在会议前**三分钟**才提醒他冲突，“I only have three minutes!”（TechCrunch，2026-10-26）

**Hacker News：两件事，一是证书，二是交接。** 2026-10-25 的帖子标题是“Are people aware OpenAI Dots intercept SSL?”；发帖人说他已经取消订阅，但在到期前想试试 dot，结果被要求信任 OpenAI 的 CA。评论区有人回：“The handoff procedure absolutely blows. Just spits in your face re: understanding intent between tasks.”（HN，2026-10-28）这句比任何评测都准：**Dots 最疼的不是能力，是交接**——它把任务交回给你时，你得重新解释一遍它本来该记住的东西。

**开发者社区：卡死是常态化的。** 2026-11-16 那条 bug 帖，把“重启无效、删除重建无效、语音可用但无工具”写得像一份故障报告；帖子有 8 条回复，说明不是孤例（OpenAI Community，2026-11-16）。

**中国视角：台下没有掌声。** 极客公园的现场观察是这场发布会最冷的注脚：讲到 Pro 档位调整时全场安静；一位做数学的参会者担心商业许可证工具迁不到云端；有人抱怨“额度少了等于涨价，又没等来期待的新模型”；还有人觉得“各家的个人助手看起来越来越像”（极客公园，2026-09-30）。同一天，Manus 2.0 主打“个人 AI 助手 + 云电脑”，撞车撞得很直接。

**正面证据也要给。** 12 天 100 万个 dot 在跑（Tibo，2026-10-11）；OpenAI 内部拿它查 Slack bug、转设计稿；一家无人机配送公司的工程师说，等他们发现故障时，dot 已经发现、分析完，并带着处置建议来了（TechCrunch，2026-10-26）。这些是真实的“能力上限”，不是通稿。

这意味着什么：Dots 的口碑是“**上限很高、下限很低**”——它能在故障发生后几分钟内给出分析，也能在买沙发时叫错你的名字；用户对它的容忍度，取决于任务错了会不会花钱、丢人、违约。

## 10. 竞争与护城河

**直接竞品四家，路线各不相同。**

- Meta Muse：先发、免费、消费者规模最大；Fortune 的说法是“got there first and has proved hugely popular with consumers”。
- xAI Grok Bot：云电脑 + routines + vault，工程范式完整；Musk 自己说成本“相对收入不可持续”。
- Anthropic：有 Duet，且公开了“building always-on agents”的方法论（五子系统：事件收件箱、定时器、记忆、权限、发件箱）。
- Manus（Cue 团队）：2026-09-28 发布 2.0，同样是“个人助手 + 云电脑”，比 Dots 早一天。

**替代品更危险。** Embiricos 自己承认：“you could achieve much of dots’ functionality with OpenAI’s Codex app”——需要更多手工、更多 hand-holding，但能做到。再往下一层，是 cron + Claude Code/Codex + MCP 的自建方案；GitHub 上已经出现 “inspired by OpenAI Dots” 的开源复刻（Agentlas OS 等，2026-11）。当“常驻代理”可以被一个脚本 + 一个 VM 复现时，产品溢价只能来自治理与分发。

**护城河四条，强弱分明。**

- 分发：12 亿周活，插件一次接入就能触达；这是最硬的一条。
- 供给：4000+ 应用、Slack/Teams 原生、Codex 云环境；比多数竞品厚。
- 治理：独立身份、凭据、IT 配发硬件、Agent 365 集成、Auto-review；企业采购最看重这条，也最难抄。
- 成本：模型自供 + 路由，别人要付 API 毛利；但这条正在被价格战抹平。
**没有的一条**：数据。Dots 没有独占的个人数据源，它的记忆来自你给它的应用，竞品同样能拿到。

**最危险的偷袭者**：微软。Agent 365 是治理层，Copilot 是入口，Windows/Office 是数据面；Dots 现在主动把 specialist dots 接进 Agent 365，等于把企业治理的控制权交给了潜在对手。第二危险的是 Anthropic：Claude Code 已经在专业用户里建立了“能干活”的心智，往上一层的 always-on 只是产品包装问题。

这意味着什么：Dots 的壁垒是“分发 + 治理 + 供给”的组合，不是单点技术；它赢得企业的方式，可能正是它失去平台控制权的方式。

## 11. 风险与争议

**时间线先摆出来。**

- 2026-09-29 发布，官方同时承认“dot 仍可能出错”。
- 2026-10-06 一次影响多产品的故障，官方状态页把 Dots、Spaces、Pages 一起列为受影响组件。
- 2026-10-25 Hacker News 曝出云浏览器要求信任 OpenAI CA，TLS 中间解密被用户发现。
- 2026-10-28 同一线程出现“交接流程糟糕”的公开抱怨。
- 2026-11-03 OpenAI 承认 dots “compute heavy”，当天上线 Terra 路由。
- 2026-11-05 Whittaker 公开质疑个人代理的“第三方同意”问题。
- 2026-11-11 20:43 UTC 一次 9 分钟的故障，影响登录、注册、Work、dots、Sites、Spaces；同日 22:50 UTC 另一起 Workspace Agent 故障持续 9 小时 45 分。
- 2026-11-16 开发者社区出现“dot 反复不响应、删除重建无效”的报告。
- 2026-11-18 Enterprise 管理员预览结束，dots 默认开启（除非管理员主动关闭）。

**隐私。** 三层。第一层是用户自己：连接应用即授权阅读与记忆，断连不删已学内容，删记忆只能删 dot。第二层是第三方：给你发邮件的人没同意被 AI 读，Whittaker 的质问成立，OpenAI 的回应是“建议用户逐步建立信任”（Fortune，2026-11-05）——把结构性问题上移给个人。第三层是传输：短信走 Linq，官方写明不是端到端加密；云浏览器做 TLS 解密，官方文档没写，用户在弹窗里发现。

**安全。** OpenAI 自己的 FAQ 说防护“不能消除”提示注入（经 [NeuralTrust，2026-10-05](https://neuraltrust.ai/blog/chatgpt-agent-security) 转述），公司在 2025 年 12 月更是说过注入“不太可能被完全解决”。系统卡的数字是 8.6% → 19.7%（5 步 → 10 步），以及 Codex 模拟中的越权授予与超范围读 Slack。这些不是“会不会发生”，是“已经观测到”。

**治理。** Enterprise 从 11-18 起默认开启，意味着大量组织会在管理员没准备好的情况下出现 dots；个人 Pro 的 dot 又不受工作区管控，员工可以自己连工作应用到个人 dot 上——NeuralTrust 把这类叫“影子 Agent”，并引用 Cloud Security Alliance 委托 Zenity 的调查：54% 的组织有 1–100 个未授权 Agent，47% 发生过与 Agent 相关的安全事件（该调查由厂商赞助，只能当方向性证据）。

**监管与区域。** 欧洲经济区、英国、瑞士不在首发名单；Fortune 说 OpenAI 正在与欧洲监管沟通。Enterprise 不支持 UAE 数据/推理驻留。中国用户不在服务区，这一点对中文读者是硬边界。

**组织风险。** Cat Wu 从 Anthropic 跳来管 Core Products，说明 OpenAI 把 Agent 当成核心产品线在补人；反面是，Dots 与 Codex、ChatGPT Work、Space 的边界会长期模糊——用户不需要五个入口，OpenAI 需要五个故事。

这意味着什么：Dots 的风险不是“能力不够”，而是“能力够的时候，权限、同意、审计这三件事还没跟上”；它把企业治理做成了卖点，也把治理缺口暴露在了同一张桌子上。

## 12. 时间线与判词

| 日期 | 事件 |
|---|---|
| 2024 | OpenAI 收购 Multi，Embiricos 加入，后任 Codex 产品负责人 |
| 2026-09-03 | GPT-6 Astra 上线 |
| 2026-09-29 | DevDay：dots、Pro 500、GPT-6.1 Sol、ChatGPT Space、Agents API 同场发布 |
| 2026-10-06 | 多产品故障，Dots/Spaces/Pages 受影响 |
| 2026-10-09 | 移动端支持从创建到配置的全流程 |
| 2026-10-11 | Tibo 称 100 万个 dot 在跑 |
| 2026-10-25 | HN 曝云浏览器要求信任 OpenAI CA |
| 2026-10-26 | GPT-6.1 Terra 发布；Embiricos 在 TechCrunch Disrupt 谈产品史 |
| 2026-11-03 | dots 接入 Terra，上线自动任务路由；官方承认算力重 |
| 2026-11-11 | 9 分钟故障 + 9 小时 45 分 Workspace Agent 故障 |
| 2026-11-16 | 社区报告 dot 反复不响应，删除重建无效 |
| 2026-11-17 | GPT-6.2 Astra / Sol 发布（dots 是否切换未公开） |
| 2026-11-18 | Enterprise dots 默认开启；Plus 灰度扩围 |
| 2027-01-14 | Enterprise dots 开始计费（按工作类型固定费率） |

**六个月判断（可证伪）**：到 2027 年 5 月，Dots 会成为 ChatGPT Pro/Business 的默认 Agent 界面，但它的成功指标不会是 DAU，而是“每个付费席位每月完成并被接受的任务数”。如果到那时 OpenAI 仍未公布任何任务级使用/留存数据，或 Plus 灰度出现回滚、欧洲仍未开放，这条判断就算错。

**两年判断（可证伪）**：到 2028 年，Dots 会分裂成两个产品——面向企业的 specialist dots（有身份、有审计、按工作计费）与面向个人的常驻助理（更轻、更便宜、可能被系统级 Agent 取代）。如果 2028 年企业侧收入占比没有显著超过个人侧，或者 specialist dots 仍未 GA，这条判断就算错。

**如果只能记住一件事**：Dots 是 OpenAI 把“Agent 能力”翻译成“可开票的席位”的第一次尝试；它最难的地方不是智能，是**权限设计**——什么时候该问、问几次、问完之后谁负责。

**如果明天关停，用户会失去什么。** 具体地说，重度用户会失去四样东西：一台 24 小时在线、登录态还在的云电脑；一份跨 Slack、邮箱、浏览器、语音累积起来的“责任上下文”（不是聊天记录，是它对你的标准、口径、收件人、发布流程的理解）；一套已经调好的审批规则（哪些能自己做、哪些必须问）；以及一个“会在你发现故障之前先发现故障”的守夜人。企业会额外失去一个已经接进 Agent 365、有独立身份与凭据、能进采购与发票流程的“数字岗位”。但也要说另一面：对大多数只让它买沙发、订餐厅的用户，失去的只是一个有点贵的新玩具——**这正是 Dots 目前最诚实的定位：它对少数人已经很重，对多数人还很轻。**

**判词**：Dots 是八家里最像“企业软件”的个人代理，也是最不像“生活伙伴”的那个。它用权限、审批、身份、审计换来了可信，也用同一套东西换走了惊喜。它赌的是“可靠比聪明更值钱”；在 2026 年 11 月，这个赌注还没到开牌的时候。

这意味着什么：如果 Dots 最终成立，它不会以“最聪明的 Agent”被记住，而会以“第一个把 Agent 写进组织权限表的产品”被记住；如果不成立，原因大概率也不是模型不够强，而是它始终没解决“交回来的时候，怎么不让人重讲一遍”。

---

## 附：来源与核对说明

本文所有数字均标注来源与日期；官方口径、第三方实测、第三方估算已尽量分开。以下为主要来源（按首次引用顺序）：

1. [OpenAI：dot 正式登场（中文页，2026-09-29，2026-11-03 更新）](https://openai.com/zh-Hans-CN/index/introducing-dots/)
2. [OpenAI：How we build safety, security, and privacy into dots（2026-09-29）](https://openai.com/index/how-we-build-safety-security-and-privacy-into-dots/)
3. [OpenAI Help Center：Getting started with your dot（2026-11-23 抓取）](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
4. [WIRED：OpenAI Wants Its New Agent to Run Your Life（2026-10）](https://www.wired.com/story/openai-wants-its-new-agent-to-run-your-life-mine-said-it-loved-me/)
5. [TechCrunch：How OpenAI turned its coding tools into dots（2026-10-26）](https://techcrunch.com/2026/10/26/how-openai-turned-its-coding-tools-into-dots-an-always-on-personal-assistant/)
6. [Fortune：Dots 面对隐私与算力的价格（2026-11-05）](https://fortune.com/2026/11/05/openais-dots-are-coming-up-against-the-price-of-privacy-and-the-price-of-compute/)
7. [Fortune：Musk 说 Grok Bot 成本不可持续，OpenAI 承认 Dots 算力重（2026-11-03）](https://fortune.com/2026/11/03/musk-says-grok-bots-costs-are-unsustainably-high-while-openai-admits-dots-are-compute-heavy-is-the-personal-ai-agent-push-dead-on-arrival/)
8. [极客公园（快科技转载）：除了更贵的订阅和砍半的额度（2026-09-30）](https://m.mydrivers.com/newsview/1154980.html)
9. [36Kr/新智元：OpenAI 24 小时在线 dots 正式上岗（2026-09-30）](https://eu.36kr.com/en/p/4005045914636161)
10. [Bernama/Anadolu：OpenAI Unveils Always-On Dots Agent（2026-09-29）](https://www.bernama.com/en/news.php?id=2613531)
11. [SiliconANGLE：OpenAI launches Dots（2026-09-29）](https://siliconangle.com/2026/09/29/openai-launches-dots-always-on-ai-agents-in-chatgpt-with-their-own-cloud-computers/)
12. [Hacker News：Are people aware OpenAI Dots intercept SSL?（2026-10-25）](https://news.ycombinator.com/item?id=50229493)
13. [OpenAI Developer Community：Dots Repeatedly Stop Responding（2026-11-16）](https://community.openai.com/t/chatgpt-dots-repeatedly-stop-responding-persistent-agent-failure/1417031)
14. [tenten：One Per User, No Five-Dot Agent Team Yet（2026-10-06）](https://developer.tenten.co/openai-dots-agent-team-blueprint-reality-check)
15. [The New Stack（daily.dev 转述）：Dots boundary problem rate doubled（2026-09-30）](https://daily.dev/posts/openai-s-dots-boundary-problem-rate-doubled-in-longer-tests-ubcpdmisx)
16. [NeuralTrust：ChatGPT Agent Security — What Dots Change（2026-10-05）](https://neuraltrust.ai/blog/chatgpt-agent-security)
17. [AI Industry Today：OpenAI Says 1 Million Dots Are Working（2026-10-12）](https://aiindustrytoday.com/news/openai-says-1-million-dots-are-working-for-users/)
18. [Forkast：OpenAI’s $500 Agent Play（2026-09-29）](https://forkast.news/openais-500-agent-play-1-2b-users-4000-apps-and-the-first-real-price-tag-for-autonomous-ai/)
19. [Lenny’s Podcast 访谈摘要（第三方整理，2026-10-04）](https://ntlx.github.io/agentic-work-atlas/wiki/sources/20261004-lenny-openai-head-chatgpt-new-era)
20. [AWS Bedrock：GPT-6.1 Terra 模型卡（2026-11-13）](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-1-terra.html)
21. [OpenAI Status：2026-11-11 故障记录](https://status.openai.com/incidents/01M765MJQK7F85SC82RMTYN0V3)
22. [Economic Times：OpenAI acquired his startup in 2024（2026-10-23）](https://economictimes.indiatimes.com/world/people/openai-acquired-his-startup-in-2024-now-alexander-embiricos-leads-a-new-ai-product/articleshow/135170364.cms)
23. [CSDN：Dots 完整教程（2026-10-10）](https://blog.csdn.net/aidoudoulong/article/details/167470298)
24. [OpenAI 模型发布说明（GPT-6.2，2026-11-17）](https://help.openai.com/en/articles/9624314-model-release-notes)

核对说明：Pro 档倍数、Pro 200 缩减、Ultrafast 价格来自极客公园与第三方价目整理，非 OpenAI 逐条公告；GPT-6.2 是否进入 dots 未公开；dots 团队规模、ARR、留存、转化率均未公开，文中已标注；Forkast 的 ARR 为第三方估算，非官方数字。
