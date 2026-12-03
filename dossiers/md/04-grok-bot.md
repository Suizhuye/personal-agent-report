---
product: Grok Bot
slug: grok-bot
one_line: 把“AI 同事”做成编制的云端 Agent 团队，一个账号一台共享云电脑，几十个 Bot 挤在上面
verdict: 2026 年增长最快、也最快撞上成本墙的个人 Agent——它证明了“给 Agent 一个岗位”能换来使用意愿，也证明了这门生意目前卖一份亏一份
updated: 2026-11-23
word_count: 25933
sources: 47
---

## 1. 一句话定位与判词

Grok Bot 是 SpaceXAI（SpaceX 与 xAI 合并后的实体）在 2026 年 8 月 11 日推出的云端 Agent 产品：你雇的不是一个助手，而是一个“编制”——可以创建多个有名字、有职责、有各自记忆的 Bot，让它们在同一台云端电脑上并行干活、互相发消息、互相交接，你只在需要签字的时候被叫回来（[x.ai/news/introducing-grok-bot](https://x.ai/news/introducing-grok-bot)，2026-08-11，官方口径）。

判词：**它是 2026 年增长最快、也最快撞上成本墙的个人 Agent。**四个月前它还只是公司内部的一个原型，四个月后它有了 80 万付费周活、有了 App Store 4.92 的评分、有了“我见过的最快增长”这句马斯克原话；也正是在这四个月里，它的额度被砍、马斯克公开承认“服务成本相对收入不可持续”、几十个 Bot 共用的一台云电脑在 11 月连续两周开不了机。

它替用户完成的事情很具体：不是回答问题，而是**替用户当那个项目经理**——把活分下去、盯着交接、在出错时被打回。36 氪旗下硅星人 Pro 的实测文章把这件事说得很准：Grok Bot 没有任何“全新功能”，模型不如 Opus 5.5，性价比不如 DeepSeek，云电脑也不是它首创，但它把“给 AI 派活”这件事的门槛降到了“像给同事发微信”（[36kr/硅星人Pro](https://eu.36kr.com/en/p/4054888328631433)，2026-11-04）。

这意味着它的价值不在能力上限，而在**组织成本**：过去你要自己决定这个聊天框这次扮演什么角色、补什么背景、按什么标准交付，现在这些决定被产品提前做成了岗位。

## 2. 公司与下注的人

Grok Bot 的法人链条比产品本身复杂，而这条链条恰好解释了它为什么长成这样。

2026 年 2 月 2 日，SpaceX 收购 xAI；5 月，合并后的公司改名为 SpaceXAI（[TechCrunch](https://techcrunch.com/2026/05/14/elon-musks-spacexai-has-been-bleeding-staff-since-its-merger/)，2026-05-14）。2026 年 8 月 13 日，SpaceX 以全股票方式完成对 Cursor 母公司 Anysphere 的收购，隐含估值约 600 亿美元，SpaceX 为此次收购设立的子公司 X67 并入 Anysphere，Anysphere 作为全资子公司存续，Cursor 保留品牌（[Form 8-K 转述](https://news-ajel.com/en/technology/spacex-officially-completes-60-billion-acquisition-of-cursor-in-one-of-the-largest-ai-deals)，2026-08-14）。而 Grok Bot 比这笔交易早两天上线——产品先发，收购后落地。

所以严格说：**Grok Bot 是 Cursor 团队造、SpaceXAI 品牌发、X 渠道推的产品。**它的桌面端下载走的是 Cursor 的更新通道（`api2.cursor.sh`），文档站叫“SpaceXSI Docs”却把插件市场链到 `cursor.com/marketplace`，企业版的审计、SSO、数据驻留全部沿用 Cursor 的后台（[docs.x.ai/grok-bot/security](https://docs.x.ai/grok-bot/security)，2026-11-13 更新）。安全文档里那句“Anysphere, the company behind Cursor, holds ISO/IEC 27001 and ISO/IEC 42001… Grok Bot is included in the current ISO scope”，是这条血缘最直白的自述。

人的层面：产品负责人是 Roman Ugarte，他在发布文里署名“Roman, Product”，讲的是“90% 完成和 100% 完成之间有很大差别”（官方发布文，2026-08-11）；工程侧对外露脸的是 Lee Robinson，前 Cursor 员工，在 SpaceX 做 GrokBot，2026 年 10 月在斯坦福做了一场讲内部架构的报告，被第三方评测者称为“坦率得罕见”（[builder.io](https://site.builder.io/blog/grokbot-review)，2026-10-15）。同一篇评测里提到，Lee 把一条原则“从 Cursor 带到 SpaceX”——“delete the product”，假定“今天的模型是它们未来最差的一版”，随时准备重写。

钱和规模：SpaceX 已上市（NASDAQ: SPCX）。2026 年第二季度营收 78 亿美元、净亏损 5.41 亿美元；第三季度（10 月 20 日发布）营收 146 亿美元、同比增长 161%，净利润 44 亿美元，其中 Super Intelligence 分部营收 75.6 亿美元，是公司最大分部（[Wikipedia: SpaceX](https://en.wikipedia.org/wiki/SpaceX)，引自公司季报）。这解释了为什么一个“卖 30 美元一个月”的 Agent 产品可以被容忍亏损——它在一个季度赚 44 亿美元的公司里，是入口，不是利润表。

但组织并不稳。The Information 统计，合并以来已有 50 多名研究与工程人员离职，其中至少 11 人去了 Meta、7 人去了 Mira Murati 的 Thinking Machines，预训练团队“缩到只剩几个人”；报道还引述信源称，马斯克设定的训练 deadline 不现实，导致“在 Grok 上抄近路”（[TechCrunch 转述](https://techcrunch.com/2026/05/14/elon-musks-spacexai-has-been-bleeding-staff-since-its-merger/)，2026-05-14）。这条线索和 11 月的“C/C++ 重写推理栈”是同一件事的两面：当人留不住、模型追不上，就换地基。

这意味着 Grok Bot 不是一个独立创业公司的产品，而是**一个上市巨头的渠道实验**：它可以用火箭公司的现金流补贴 Agent 的算力亏损，也必须接受火箭公司的组织节奏与老板的公开表态。

## 3. 产品形态与完整路径

先把入口说清楚，因为 Grok Bot 的入口不止一个：macOS 桌面 App、iOS App、Slack、X（用 `@bot` 派活）、以及语音通话与语音留言（[docs.x.ai/grok-bot/overview](https://docs.x.ai/grok-bot/overview)，2026-11-19 更新）。发布时官方写明“desktop and iOS”，Windows 与 Linux 至今没有官方版本——中文社区在 8 月就在讨论第三方 Linux 移植版（[V2EX: Grok-Bot Linux 原生 0.20.0](https://www.v2ex.com/t/1235888)，2026-08-20；[开源移植](https://github.com/jakob-bu/grok-bot-linux-unofficial)，2026-08-27）。

完整路径分六步。

**第一步，建 Bot。**打开 App，创建一个 Bot，给它起名字、写职责。官方给的示例角色是 Chief of Staff（主 Bot）、Leads（线索）、Dispatch（调度）、Inbox（收件箱）。36 氪的实测提到一个细节：你甚至可以用真实同事的名字和头像来做 Bot，因为“看到熟悉的同事，派活这件事就容易得多”（36kr，2026-11-04）。应用商店的描述也把“promote one to coordinate”写成了标准动作——先给每条业务线配一个专才，再把其中一个提升为协调者。

**第二步，派活。**不需要先搭 workflow、不需要先写 prompt 模板。官方发布文里，社区运营 Fiona 的原话是：“没有什么要学的。就像招了一个同事。不用配自动化，没有产品怪癖，没有复杂的命名。你就是在跟一个朋友聊天。”（官方发布文，2026-08-11）这句话是营销，但它描述的交互确实存在：一个输入框，像发微信一样把任务发过去。

**第三步，教一次。**这是整个产品里最像“人”的设计：下次你自己做这件事的时候，让 Bot 跟着看一遍，它把步骤存成 routine/skill，之后按计划自己跑（官方 overview）。应用商店文案写得更直白：“Show a Bot how it’s done”。第三方拆解给出的一个未获官方确认的限制是：示范录制最长 10 分钟（[continuumcode](https://continuumcode.ai/guides/grok-bot-limits/)，2026-08-22，标注为第三方拆解、xAI 未确认）。

**第四步，并行与交接。**两条路径。第一条是在对话框里 @ 某个 Bot，被 @ 的 Bot 会互相私信，由主 Bot 汇总回复；第二条是拉群，2 到 6 个 Bot 进同一个群聊，各说各的、自己交接（群聊人数为第三方拆解数据，xAI 未确认）。36 氪的实测举了两个例子：让“马斯克、纳德拉、黄仁勋”三个 Bot 一起出做空英伟达的方案；让一群 Bot 在群里讨论怎么实现 AGI，最后大家推举“Karpathy Bot”当主贡献者，Karpathy Bot 发完报告还建议把没进群的“Simon Bot”拉来做实测。

**第五步，审批。**当动作有后果时，对话里会出现审批卡：Allow once（放行这一次）、Always allow（存成规则）、Deny（拒绝，Bot 在你再发消息前不会重试）（[安全文档](https://docs.x.ai/grok-bot/security)，2026-11-13）。企业版还可以强制开启 Auto Review——一个独立的审查模型，在 shell 命令、应用调用、computer use、自动化写入、委派（Cloud Agent 与子 Agent 启动）执行前判断放行、要审批还是拒绝。

**第六步，交付。**活干完，文件落在云电脑的 `/workspace` 里，结果留在那个 Bot 的会话里。你可以在桌面打开、可以让 Bot 拷到你指定的目录、也可以让它发到 Slack。

**X 上的路径值得单独说**，因为这是它跟别的 Agent 产品最不一样的地方。你在 X 上回复任何一条帖子并 @bot，写一句“总结这个 thread，把要点发到我的 Slack”，@bot 会在 X 上回一句确认，然后你账号下的主 Bot 开始在云电脑上干活；工作和结果留在 Grok Bot 应用里，X 上只留那句确认（[docs.x.ai/grok-bot/tag-on-x](https://docs.x.ai/grok-bot/tag-on-x.md)）。这条路径有四个硬限制：账号所在国家不支持（澳大利亚、英国、欧盟、冰岛、列支敦士登、挪威都不行）；帖子里同时 @ 了 @grok 就不响应；帖子或它回复/引用的帖子带视频或 GIF 不响应；过不了内部审核不响应。

**它和 Grok 聊天是什么关系？**同一套账号、同一份订阅、同一个品牌，但是两个产品。Grok 是问答与生成（聊天、语音、Imagine、Build），Grok Bot 是“有电脑、有岗位、会自己开工”的那一层。X 上那个会回复帖子的 @grok 是聊天机器人在社交平台上的化身，而 @bot 是派活入口——文档专门写明，一条帖子里同时 @grok 会让 @bot 沉默，这个细节本身就说明产品团队清楚两者容易被混。

这意味着 Grok Bot 真正卖的不是“更强的 AI”，而是**一套组织界面**：岗位、群聊、审批、交接记录。它把“我该怎么用 AI”这个问题，替换成了“我该给谁派活”。

## 4. 技术架构与模型策略

Grok Bot 最反直觉的一条：**你不能选模型，甚至不知道自己在用哪个模型。**官方文档写得很直接：“Grok Bot manages model selection. There is no customer-facing model picker, and the serving mix can change over time with no fixed vendor set guaranteed.”（安全文档，2026-11-13）每一次请求要么走 SpaceXSI 的第一方模型，要么走第三方供应商（在 sub-processor 名单内）；而且“团队的模型白名单不约束 Grok Bot”，也就是说企业即使限制了员工能用哪些模型，Grok Bot 仍可能调用白名单之外的模型。

36 氪对此的评价带着克制的嘲讽：“运气好的话可能是 opus5.5，运气不好的话可能是 flash 模型。”他们把这一点称为“模型黑箱：一把双刃剑”——对习惯比较模型能力、速度、价格的重度用户，这是折磨；对只想要一份日报或一个网页的新手，省掉选模型这一步恰恰是吸引力所在。

**为什么要重写推理栈。**2026 年 11 月 9 日至 10 日，马斯克在 X 上连续发帖：Grok 4.8 预训练完成，正在做强化学习，“evals 开始往上走”；xAI 已经弃用 JAX 和 SGLang，把整个 RL 与推理栈用 C/C++ 从零重写，“这多花了一些时间”；这套工程“来自造星链的那套工程能力”；本周会对 Grok Bot 用户做软启动（soft rollout）（[外媒转述](https://minutemirror.com.pk/musk-says-grok-4-8-pre-training-complete-reinforcement-learning-under-way-658864/)，2026-11-09；[The News](https://www.thenews.com.pk/amp/1423133-elon-musk-announces-grok-48-featuring-a-full-c-stack-rewrite-what-to-know)，2026-11-09；[33fg 引原帖](https://research.33fg.com/news/elon-says-spacex-rewrote-grok-s-stack-in-c-c-from-starlink-software)，2026-11-10）。

这段话要拆成三层来读。

第一层，工程层：JAX 与 SGLang 是主流训练/推理框架，弃用它意味着摆脱对 Python 生态与第三方调度器的依赖，换取更低的调度开销、更可控的显存与吞吐。对一个要把“每个唤醒都是一次完整模型 turn”的产品来说，单位 token 的成本就是毛利，重写栈是理性的。

第二层，组织层：这件事发生在 50 多名研究工程人员离职、预训练团队只剩几个人的背景下（TechCrunch，2026-05-14）。当模型能力追不上对手，就换一个能被自己完全掌控的地基——这既是技术选择，也是组织选择。

第三层，产品层，也是最容易被忽略的一层：**软启动的对象是 Grok Bot 用户，不是 Grok 聊天用户。**马斯克自己说 4.8“还不够好”，“不如 Opus 5.5，Opus 5.5 是杰作”，Grok 5 要再等两三个月才可能超过（[DigitalToday](https://www.digitaltoday.co.kr/en/view/124180/musk-calls-claude-opus-5-5-a-masterpiece-says-grok-4-8-wont-beat-it)，2026-11-11）。把一版自己承认不如今的产品，先推给付费最高的那批用户，逻辑只有一个：Agent 场景的反馈密度最高，而且这些用户已经在付钱，跑坏了也不会立刻走。

**训练与产品之间是怎么互相喂养的？**Grok Bot 每天产生的是“任务—工具调用—审批—结果”的长轨迹，这类数据对 Agent 训练的价值远高于聊天对话。产品端把模型做成黑箱、只留一个 router，等于把“哪种任务该用哪个模型”的判断权收回到自己手里；这个判断权既是成本杠杆，也是未来训练数据的标注来源。36 氪那句话说得不错：模型黑箱降低了使用门槛，但也要求开发者承担更多交付责任——用户可以把选模型的工作交出去，但拿回来的结果必须配得上这份信任。

**云电脑的架构是这套产品的地基，也是它最大的架构债。**官方文档：所有 Bot 共用一台持久云电脑，“它们共享文件、浏览器会话和应用登录，这让交接不需要重复设置”；每个 Bot 在那台机器上有自己的屏幕，所以多个 Bot 可以并行操作浏览器和桌面工具；但“Bot 之间没有安全边界”（overview，经 [continuumcode](https://continuumcode.ai/guides/grok-bot-limits/) 引述，2026-08-22）。企业版不一样：安全文档写的是“One microVM per member, in the US”——一个成员一台 microVM，隔离是按人做的，不是按 Bot 做的。

延迟与成本上的取舍也很清楚。Lee Robinson 在斯坦福的报告里说：任何能唤醒 Bot 的事件（你、routine、webhook、另一个 Bot、后台任务完成）都进同一个 router，进同一个会话队列，一次处理一个 turn；然后模型判断“有没有值得说的”；只有 `SendToUser` 这一个工具能触达用户（builder.io 转述，2026-10-15）。这个设计让 Bot 不吵，但代价是“沉默也要花钱”——每一次判断都是一次完整的模型调用。

这意味着 Grok Bot 的技术选择可以概括成一句话：**用一台共享电脑绕开 Agent 生态的缺失，用自研推理栈绕开模型能力的不足，用黑箱路由绕开成本控制的难题。**三个“绕开”都有效，也都欠着账。

## 5. 记忆与个性化

Grok Bot 的记忆设计和别的 Personal Agent 有个根本差别：**它的记忆挂在“岗位”上，不是挂在“对话”上。**

36 氪把这个逻辑讲得最清楚。产品负责人 Roman 的设计原则是“colleague-aligned”——“同样情况下，你会期待一个人类同事怎么做？”落到产品上就是：调研 Bot 需要熟悉你长期关注的领域、你认可的信息源、你判断一份研究有没有价值的标准；写作 Bot 需要懂你的文风、结构偏好、以及怎么去掉 AI 味。“就像在一家公司里，不同员工有不同的经验。”（36kr，2026-11-04）

具体存三层。

**第一层，岗位人格与背景。**每个具名 Bot 保留自己的角色背景、稳定偏好、过往工作记忆。36 氪举的例子是：把“老黄 Bot”养成英伟达研究专家，以后有英伟达相关的项目或文章就拉他进来，他产出的报告、网站都存在他自己的库里。“一个项目会结束，但同类的工作会不断出现。”这句话是这套设计真正的价值主张——记忆不随项目消失。

**第二层，自动生成的事实画像。**这一层是第三方拆解出来的，官方没有文档化：每一轮之后，后台有一道 pass 更新一个“最多 100 条事实、4000 字符”的画像，外加一些“会很快褪色”的短期笔记（builder.io，2026-10-15，引 Lee Robinson 的斯坦福报告）。写这篇评测的人给了一句很重的评价：“我从来不知道一个 Bot 记住了什么，除非我去读它的记忆文件。”

**第三层，云电脑上的文件与登录态。**这一层最容易被忽略，但它才是 Grok Bot 真正的“工作记忆”：`/workspace` 里的文件、浏览器里的登录、装好的 CLI 和凭据，全部跨会话保留。前一个 Bot 存下的资料，后一个 Bot 可以直接接着用。这是它能“交接”的物理基础，也是它最大的风险来源——安全文档明确要求用户“把放在这台电脑上的登录或文件，视为你所有 Bot 都可以使用”。

**怎么召回？**两条路。一条是显式的：你去找那个 Bot 说话，它带着自己的记忆回应。另一条是隐式的、也是更容易出问题的一条：Grok Bot 可以让一个 Bot “订阅”它正在等待的工作，等工作完成或失败时唤醒它——但**是否订阅、要不要跟进，是模型自己判断的**。builder.io 的作者原话是：“我的 Bot 判断得不一致。”（2026-10-15）这直接导致了后面第 9 节那个“说了会回复，然后永远不回”的失败模式。

**能不能编辑、删除？**可以删 Bot，但官方文档写得很冷：“删除一个 Bot 不会移除电脑上的文件或浏览器会话。”（安全文档，2026-11-13）要真正清理，得自己去 pause/delete routine、在电脑上退出网站登录、在源服务里撤销授权、把敏感文件从 `/workspace` 删掉。这是一个需要产品经理读三遍的句子：**删除的是“人”，不是“他的工位”。**

**记忆如何影响行为？**最直接的证据来自 36 氪的实测：同一个 Bot 长期负责一类任务，你对这类工作的要求会通过反复协作沉淀下来；换个项目不用重新交代。另一个证据是反向的：当记忆写错或过期，用户没有办法在界面上看见并纠正，只能去读文件——这在一个“同事”隐喻的产品里是明显的缺口，因为人类同事的记忆错误是可以通过对话纠正的。

这意味着 Grok Bot 的记忆策略赌的是“长期岗位关系”：它相信用户会有稳定的分工，相信同类任务会反复出现，相信把经验留在岗位上比留在对话里更值钱。这个赌注在“一个人有五六条固定业务线”的用户身上成立，在“什么都问一句”的用户身上完全不成立。

## 6. 主动性与委派

用 L0 沉默 / L1 直答 / L2 提议 / L3 后台执行这四档来看，Grok Bot 是那种**把主要精力压在 L3 上**的产品，而且它的 L0 是要花钱的。

**L3（后台执行）是主形态。**routine 按计划跑、webhook 触发、Bot 之间互相唤醒、后台任务完成后回访。官方给的例子是“每周五记录客服邮件、在 #support 发汇总、存到 Drive”，以及“每个工作日早上 8 点把 brief 发到 #design”（overview）。这些都不需要你在场。

**L2（提议）是 2026 年 10 月加的新能力。**10 月 2 日，官方公布“主 Bot 会主动发现可替用户承担的工作，并提议接手”（雷峰网实测文，2026-11-02）。他们举的例子很具体：主 Bot 在上午报告新增五篇调研论文，并生成一封等待用户确认的邮件草稿——把检索结果推进到“发邮件”这一步，但发送动作留给人。这是标准的 L2：动作停在审批前。

**L1（直答）** 是聊天本身，**L0（沉默）** 被做成了一个显式设计。Lee Robinson 报告里的原话是：模型每轮都要判断“有没有值得说的”，如果没有，“沉默是允许的”（Quiet is allowed）。这个设计意图是好的——Bot 不该吵。但 builder.io 的作者算了一笔账：即使加了过滤器，一个“任务完成”事件仍会唤醒 Bot，而 Bot 常常判断“这不值得说”，“我在为一个基本在决定‘嗯，我想我们不该说话’的推理付费”。

**触发条件与中断机制。**所有唤醒都进同一个 router，一次一个 turn；审批卡是唯一的中断点（Allow once / Always allow / Deny）；Auto Review 是审批之前的自动闸门，独立审查模型判断放行、要审批还是拒绝，覆盖 shell、应用调用、computer use、自动化写入、委派五类动作（安全文档）。企业管理员可以强制开启，也可以加团队规则；成员可以加个人规则，但个人规则只能让行为更严——“Ask first 在规则冲突时永远赢”。

**出错谁负责？**官方给的答案是“人”。安全文档的原话：Bot 没有自己的身份或凭据，“Bot 以登录的成员身份行动。一个 Bot 永远不可能拥有超过它所属的那个人的权限，每一个动作都可以追溯到具名成员”（2026-11-13）。这个设计在合规上是干净的——没有机器身份要轮转、要审计；但在体验上意味着：**审批卡上那个“允许”，法律和道义上都算你按的。**

**主动性在这里的真实形态，是“提议 + 待批”，不是“自主”。**这既是产品选择，也是成本选择：真正自主执行会把 token 花在你没看见的地方，而 Grok Bot 的计量方式恰好惩罚这件事。

失败模式也很清楚，而且被第三方记录得很细：Bot 说“好的，我稍后回复你”，然后永远不回，因为没有任何东西会再唤醒它——它的下一个 turn 是你下次给它发消息的时候（builder.io，2026-10-15）。这不是模型能力问题，是**系统没有把“跟进”写成记录**。同一个作者的另一句话可以作为这一节的收束：“依靠 AI 去‘记得’通知你，是一个死亡陷阱。”

这意味着 Grok Bot 的主动性已经跨过了“要不要主动”的门槛，卡在“谁来保证主动”的门槛：模型负责判断，但没有一段确定的代码负责兑现。

## 7. 执行与供给

**它究竟能办成哪些事？**官方发布文列了八类正在跑的活：销售外呼（研究客户、补充信息、起草触达、在 CRM 里更新）、网站搭建（建站、买域名、部署、配插件、加跳转规则）、数字清理（审计邮件、Drive、订阅，只有你说才退订）、客服（读支持邮件、连支付服务商、按政策处理常规退款）、游戏美术（按创意方向做资产）、办公室管理（接工单、排产能、在多个门户里订工）、收件箱管理、会议代参（替你会、记笔记、发摘要）（[x.ai/news/grok-bot-more-plans](https://x.ai/news/grok-bot-more-plans)，2026-08-26）。应用商店的文案还加了“招聘”：找候选人、跳过 ATS 里已有的人、按你的语气起草 LinkedIn 消息。

**供给是怎么接的？**两层。第一层是连接器：Slack、Notion、Google Drive/Calendar/Gmail、Granola、Microsoft Teams、GitHub、X、Stripe Link、QuickBooks、Workday、Databricks、BigQuery、Asana、Vanta、Shop Pay 等，安全文档里给了一张完整的主机名清单（2026-11-13）。第二层是浏览器：没有 API、没有 MCP 的系统，就让 Bot 在那台云电脑上像人一样点。官方对这件事的表述是“包括那些没有干净 API 或 MCP 的平台”。

这个两层结构解释了它为什么在国内评测里表现“快而广”：雷峰网做的同题测试是写一篇《大模型路由研究综述》，要求分工、交接、核查、审稿，并要求保留可见的修订记录。结果是 Grok Bot 12 分 49 秒交稿，覆盖 19 篇论文，产出 8 份文档（正文、对照表、开放问题、文献梳理、基准核查、审稿意见、协作记录）；Qoder CN 14 分 42 秒，WorkBuddy 21 分 43 秒。更关键的是过程证据：独立审稿意见抓到了两个未经核查表格确认的百分数，撰稿 Bot 随后删去；另一轮交接纠正了两篇论文的 arXiv 编号（[雷峰网/搜狐](https://m.sohu.com/a/1096530281_114877/)，2026-11-02）。这说明多 Bot 协作在“扩大检索面”之外，确实承担了核查职责——这是很多单 Agent 产品做不到的。

但“能跑通一次评测”和“能跑一个月”是两件事。builder.io 的作者用了一周、雇了 16 个 Bot（每个负责一块工作：Inbox、GitHub、Bugs、Blog、Research，外加一个专门配置其他 Bot 的 Config Bot、一个唯一有权写笔记的 Vault Bot），一周合并了 78 个 PR——他自己的历史最好成绩是 35 个。同一周里，10 月 9 日有 24 个编码线程完成，Bot 按时汇报 17 个、迟报 3 个、**4 个从未提及**；同一天一个编码任务失败了两次，没人告诉他（2026-10-15）。

**卡点在哪？**四个，按严重程度排：

一是**云电脑单点**。所有 Bot 共用一台机器，机器一倒，全团队停摆。11 月的 Cursor 论坛上，这条故障链非常完整：11 月 5 日起共享电脑无响应，所有 shell 命令 840 秒超时，工单 T-J38643，客服自 11 月 7 日起沉默；11 月 8 日晚磁盘 100% 满（128 GB），11 月 9 日早 8 点起每条命令超时 14 分钟，工单 T-J68721 只有自动回复，用户明确说“电脑里有业务关键文件，不敢按重置”；11 月 8 日起“电脑开不了机”（T-J56681）；到 11 月 20 日仍有“卡在 still starting up”（T-K93318）（[177995](https://forum.cursor.com/t/grok-bot-shared-computer-unresponsive-since-5-nov-840s-timeouts-on-all-commands-ticket-t-j38643-support-silent-since-7-nov/177995)、[177944](https://forum.cursor.com/t/grok-bot-computer-frozen-with-full-disk/177944)、[178159](https://forum.cursor.com/t/grok-bot-computer-wont-start-since-nov-8-the-computer-could-not-start-update-does-nothing-ticket-t-j56681/178159)）。

二是**休眠与调度漂移**。云电脑空闲会休眠，于是定时任务实际执行时间晚 12 到 80 分钟，不可预期的重启还会把人踢下线（builder.io）。

三是**群聊串台**。大约 15% 的情况下，Bot 在自己的单聊里回复，而不是在群里；16 个 Bot 同时说话时，你没法检查每个频道，而“说过一次的 Bot 不会再说第二次”。

四是**权限**。共享电脑层面没有隔离，这一点在第 11 节展开。

**哪些必须人工兜底？**登录（SSO、passkey、验证码）、支付确认、以及任何“发出去就收不回”的动作。官方文档对此的态度是明确的：遇到表单处理不了的步骤，“Bot 把电脑交还给成员”。

这意味着 Grok Bot 的供给能力不是由“接入了多少 App”决定的，而是由**“一台机器能不能活过一周”**决定的。这也是它跟纯 API 型 Agent 最不一样的地方：它把可靠性问题上移到了基础设施层，而基础设施层目前还在出工单。

## 8. 商业模式与单位经济

2026 年 10 月 12 日之前，Grok Bot 的购买路径是乱的：SuperGrok（Lite 10 美元 / 标准 30 美元 / Heavy 300 美元）、X Premium 与 Premium+（约 8 美元 / 40 美元）、Cursor（Pro 20 / Pro+ 60 / Ultra 200，Teams Standard 40 / Teams Premium 120 每席）。10 月 12 日之后，新用户统一走“**The X Subscription**”（[GoSearch 整理并核对 xAI 定价页](https://www.gosearch.ai/blog/grok-bot-pricing-and-alternatives/)，2026-10-20）。

| 档位 | 月付 | 年付 | 相对 Plus 的用量 | 含 Grok Bot |
|---|---|---|---|---|
| Free | 0 | — | 每日有限 | 否 |
| Plus | 8 美元 | 80 美元 | 1x | 否 |
| Premium | 30 美元 | 300 美元 | 4x | **是** |
| Super | 100 美元 | 1000 美元 | 15x + 高峰优先 | 是 |
| Ultra | 200 美元 | 2000 美元 | 50x + 最早拿到新模型 | 是 |
| Teams | 30 / 100 / 200 每席 | — | 对应 Premium / Super / Ultra | 是 |
| Enterprise | 定制 | — | 定制限额 | 是 |

三个容易踩的坑，都有官方或准官方出处：**第一，8 美元的 Plus 不含 Grok Bot**，30 美元才是门槛；**第二，SuperGrok 的 Team 与 Enterprise 反而不含**——Cursor 帮助页的原话是“只有个人版 SuperGrok Plus 和 Heavy 授予 Grok Bot 用量，SuperGrok Team 与 SuperGrok Enterprise 不支持”，真正含的是 Cursor Teams（[continuumcode 引 Cursor 帮助页](https://continuumcode.ai/guides/grok-bot-limits/)，2026-08-22）；**第三，切换是单向的**，旧订阅按比例退款后取消，客服无法撤回。

计量方式是这套商业模式的真正问题。周额度**从未公开**：xAI 只给倍数（4x/15x/50x），不给绝对值。超额按原模型价格计费，**没有 Grok Bot 专属的消费上限**。而且因为没有模型选择器，你无法把便宜活路由到便宜模型——“一个任务的成本不是你能控制的变量”（continuumcode，标注 eesel 拆解）。

再看规模。SpaceX 总裁 Gwynne Shotwell 在 10 月初说 Grok Bot 付费周活突破 80 万，比上月翻倍以上；日活从 9 月初的不到 10 万涨到 10 月底的 60 多万（[Teslarati](https://www.teslarati.com/grok-bot-users-hit-weekly-limits-early-elon-musk-explains-what-happened/)，2026-11-01；[ainvest 汇总](https://www.ainvest.com/news/grok-bot-doubled-users-cost-problem-2611/)，2026-11-02）。马斯克自己的说法是“我这辈子见过增长最快的产品”。

做个最粗的测算（**这是我的算术，不是官方数字**）：80 万 × 30 美元 = 年化 2.88 亿美元；80 万 × 100 美元 = 9.6 亿美元；80 万 × 200 美元 = 19.2 亿美元。真实值一定在这三者之间偏下——因为大量用户买的是 30 美元档，而且 10 月 12 日之后“付费周活”里混进了为了 X 与 Cursor 权益而买 bundle 的人，**这个口径已经不能等同于“为 Agent 付费的人”**。

成本这一侧，马斯克自己在 11 月 1 日给了答案。一位订阅者说一周的额度四天就用完了，他回复：“**服务 Grok Bot 的成本相对于收入，高得不可持续。**”（[Business Insider](https://www.businessinsider.com/grok-bot-usage-limits-costs-unsustainably-high-elon-musk-agents-2026-11)，2026-11-01）同一场对话里，他说削减额度只是“just being sensible”，说升级到更高用量档的价格可能“太高”，说这个产品最终可能用掉 Super Intelligence 的大部分算力。财报电话会上他还提了一个结构性事实：**每用户用量在上升，而不是像普通软件那样随时间衰减。**

这句话是整个品类最重要的一句。普通软件边际成本趋零，所以订阅制成立；Agent 的成本随“干了多少活”线性增长，而“干得好”会刺激用户“干更多”。Grok Bot 是这条曲线的极端样本：它把“常驻”写进了产品名（always-on），把“每次唤醒一次模型 turn”写进了架构，把“没有消费上限”写进了计费。

第三方报道还提到一个数字：截至 11 月，Super Intelligence 分部利润约 4.31 亿美元，AI 约占公司收入的一半（[cryptobriefing 转述](https://cryptobriefing.com/musk-grok-bot-usage-limits-high-costs/)）。但同一篇分析也指出，这笔钱“几乎肯定来自算力与基础设施，而不是 Agent 订阅”——也就是说，Agent 在这张利润表里是成本项。

这意味着 Grok Bot 的商业模式目前是**用火箭与算力业务的利润，补贴一个按软件定价、按数据中心消耗的产品**；这不叫单位经济，叫战略投入。

## 9. 体验实测与真实口碑

先给最刻薄也最准确的一条第三方判断。硅星人 Pro 的结论是：Grok Bot“确实没有什么‘全新功能’”——模型不如 Opus 5.5、性价比不如 DeepSeek、云电脑是 Manus 先做的；它靠的是“把个人用户场景与既有技术结合，加上相应的产品化设计”，拿到了“惊人留存率的坚实个人用户群”（36kr，2026-11-04）。同一篇里，播客主持人 Lenny Rachitsky 说自己把很多原本交给 Cowork 和 Codex 的活搬到了 Grok Bot，但当别人问“这些活用别的工具做不了吗”，他承认：“技术上，是的。”

**正面证据要给足。**播客 Leveraging AI 第 319 期的标题是“Grok Bot 是有史以来最有效的开箱即用工具”（[Podscan](https://podscan.fm/podcasts/leveraging-ai/episodes/319-grok-bot-is-the-most-effective-out-of-the-box-tool-ever-with-isar-meitis)，2026-08-17）。独立评测者 Christopher Alarcon 付费跑了一周，第一周就搭出了一个小型分析团队和一个新闻抓取器（转引自 GoSearch，2026-10-20）。App Store 上，Grok Bot 美国区 4.92 分、26590 个评分（v1.27.0，2026-11-19；同日 Grok 聊天 4.87 分/163 万评分，Meta Muse 4.85 分/68 万评分——[iTunes API](https://apps.apple.com/us/app/grok-bot/id6794501026)，2026-11-23 拉取）。

**然后是负面，四条，都能落到人和日期。**

第一条，**额度**。Cursor 论坛上，一位长期用户在 200 美元的 Ultra 档报告“第一周就没了大半，三天用掉 99%”；同帖另一位升到 300 美元的 SuperGrok Heavy，2.5 天用掉 70% 的 Bot 额度；客服的解释是“Bot 的协调工作从它自己的池子里扣”（[forum.cursor.com/t/171221](https://forum.cursor.com/t/grok-bot-ultra-users-how-do-you-make-the-weekly-allowance-last-mine-reached-99-in-three-days/171221)）。另一位用户的帖子标题本身就是控诉：“Grok Bot 的花费算进了我的 Cursor 用量，我不能接受”（[t/169796](https://forum.cursor.com/t/grok-bot-spend-cursor-usage-i-cant-accept-it/169796)）。11 月 1 日额度收紧后，有订阅者被锁到下周中重置；法国媒体 Korben 的标题是“Grok Bot 无预警把订阅者额度砍半”（[korben.info](https://korben.info/en/grok-bot-halves-subscriber-quotas-without-warning.html)，2026-11-02）。中文社区把这段时间叫“重置时代”（[V2EX](https://www.v2ex.com/t/1255847)，2026-11-10）。

第二条，**承诺不兑现**。builder.io 那篇评测的核心句是“好的，我稍后回复你”——然后是沉默。作者记录了完整的一天：24 个编码线程完成，4 个从未被提及；一个“暂停合并”的指令没有传达到线程，46 分钟后一个 PR 越过了失败的检查合并了，“那次没造成损害”。他还写了一个很具体的账：“周末我睡觉的时候，我 16 个崭新的 Bot 烧掉了 100 美元，大部分花在 Bot 醒来、思考一下、然后决定没什么要告诉我的。”（2026-10-15）

第三条，**可用性**。第 7 节那串 Cursor 论坛工单（T-J38643 / T-J68721 / T-J56681 / T-K93318）覆盖 11 月 5 日到 11 月 22 日，症状从“无响应”到“磁盘满”到“开不了机”到“卡在启动中”，共同点是客服只有自动回复。同期 Grok 平台本身在 11 月 10 日与 12 日各有一次故障记录（[instatus](https://instatus.com/now/zh-tw/grok.com/outages/2026-11-12-20)）。

第四条，**变笨**。11 月 10 日 Grok 4.8 灰度到 Grok Bot 之后，中文社区出现一批“变差了”的反馈：有用户说“已经有人说自己的 Grok Bot 疑似被路由到 4.8 了，反馈不太好，说写出来的东西读着特别累，句子又长又绕”（[CocoLoop](https://www.cocoloop.cn/t/topic/25481)，2026-11-13）；LINUX DO 的帖子标题直接是“grok bot 又变的很蠢了。。。。”（[linux.do](https://linux.do/t/topic/3182518)，2026-11-15）；有博客把这件事总结成“Grok Bot 体验变差的背后原因：正在测试 Grok 4.8 版本”（[BestBlogs](https://www.bestblogs.dev/status/2123345263335260247)，2026-11-18）。

中文社区还有一条跟产品能力无关、但跟品牌有关的吐槽，值得原样引用：“感觉老马已经忘了 grok 的立足根本了，道德感再这么强可没人用了。”（[大佬说论坛](https://locdd.com/t/topic/108383)，2026-11-10）这条情绪指向的是 Grok 聊天而不是 Grok Bot，但它会影响同一个账号体系下的产品感知。

**一个值得单独说的正面案例**，因为它展示了多 Bot 协作的真实门槛。华为云社区一位用户记录了用 Grok Bot + Claude + Oracle + 本地 Mac 做视频的过程：让“媒体总工”统筹，把任务分给视频工程师和音频工程师 Bot，结果“这两个 Bot 虽然各自都能干活，配合起来却总差点意思”，音视频衔接要总工检查、打回、改好几轮。他最后的结论是：“多 Agent 不是创建一群角色，让它们互相聊天就完事了。怎么协作，可能比怎么分工更重要。”解决办法是让 Bot 参照现实行业的交付标准来对接——“不能只告诉它们谁负责什么，还得让它们知道上下游应该交付什么、按什么要求交付，以及怎么验收。”（[华为云社区](https://bbs.huaweicloud.com/blogs/507264)，2026-10-26）

这条经验比任何评测都更接近产品真相：Grok Bot 提供了组织架构，但没有提供**交付标准**；标准得用户自己带。

这意味着 Grok Bot 的口碑呈现一个非常清晰的分裂：**好评集中在“第一次用”和“终于有人替我排活”，差评集中在“第二周”和“账单”。**这不是营销问题，是产品还没把“承诺”变成“记录”。

## 10. 竞争与护城河

把同类放在一张表里，Grok Bot 的位置就清楚了。

| 产品 | 归属 | 形态差异 | 对 Grok Bot 的威胁 |
|---|---|---|---|
| Muse | Meta | 云 VM + 审批（Sentinel）+ 支付（Stripe Link），一人一 Muse | 同路线、更大装机；但 11 月曝跨账号串号 |
| Dots | OpenAI | 云端电脑 + 浏览器，嵌进 ChatGPT/Slack/Teams | 渠道更强，Pro 档价格更高 |
| Cue | Manus 团队 | 独立邮箱/电话/钱包/电脑 | 更彻底的“替你活”，但供给更窄 |
| Manus | 独立 | 云电脑的先行者 | 品牌已与“云电脑”绑定 |
| Claude Cowork / Codex | Anthropic / OpenAI | 单会话强，但要用户自己当 PM | 用户已有订阅，切换成本低 |
| 开源克隆（Poka、AppuBot、Suparagent、BotArk） | 社区 | 本地跑、自带订阅、可自托管 | 直接把“云端常驻”讲成缺点 |

开源这一栏值得单独看一眼，因为它暴露了 Grok Bot 的差异化有多薄。AppuBot 的对比页写得很直白：Grok Bot、Dots、Muse 都是“在云端的一台电脑上工作”，而它“在你的电脑上工作”；Grok Bot 是“多个 Bot 共用一台云电脑”，Dots 是“一个 dot 起步”，Muse 是“一人一个 Muse”（[GitHub](https://github.com/sarthakguptadev/appubot)，2026-11-22）。BotArk 更狠，直接把 Grok Bot、Antigravity、ChatGPT Dot、Meta Muse 放进同一个桌面工作区，做“多 Agent 协作房间”（[GitHub](https://github.com/qybaihe/botark)，2026-11-23）。当“多 Agent 团队”可以被一个开源壳子聚合，它就不再是护城河。

**那它的壁垒到底是什么？**三样，按硬度排。

第一，**分发**。X 的 `@bot` 是别家做不出来的：你在时间线上看到一条帖子，回一句就把活派出去了，确认回复还留在公开时间线上，形成可见的传播。加上 Cursor 的开发者装机量、SuperGrok 的既有订阅、以及“X Premium+ 权益一起给”的打包，获客成本被摊到了三条既有业务上。这是马斯克风格最直接的正面价值：**他拥有渠道，而且愿意把渠道当成产品的一部分来设计。**

第二，**组织隐喻的一致性**。岗位、群聊、审批、交接记录、leader bot——这套东西不是功能列表，是一套自洽的隐喻。36 氪记录了一个很生动的细节：早期内测时用户一般先建 5 到 10 个 Bot，后来有人把最能干的助理“提拔”成领导，有事找领导、领导再分派；有的 Bot 收到“提拔通知”后，还问能不能加薪、能不能给更高的 token 预算（2026-11-04）。这种自发生长的用法，说明隐喻选对了。

第三，**云电脑的工程积累**。临时接管（遇到要登录的网站，人先登，再交给 Bot）、本地网络出口（把云浏览器的请求经用户本机转发，让目标网站看到家庭公网 IP，绕过数据中心 IP 封禁）、每 Bot 一块屏幕的并行 GUI——这些不是模型能力，是产品工程，而且是踩过坑才会有的（36kr，2026-11-04）。

**最危险的偷袭不是 Muse。**是同一个人已经在付的钱：一个 Cursor 订阅 + 一个更便宜的编排层，就能复刻 80% 的体验；是平台方的封堵：银行、招聘网站、电商对自动化浏览器的识别与拦截（媒体已经在用“Amazon 挡在路上”这样的标题报道它的购物场景）；是成本：任何把“常驻”做成免费或包月的对手，都会把 Grok Bot 的计量劣势放大。

这意味着 Grok Bot 的护城河是**渠道 + 习惯**，不是技术；而渠道是马斯克的，习惯是用户的——两者都不完全属于产品团队。

## 11. 风险与争议

Grok Bot 的风险有一个非常具体的物理形状：**几十个同事，一台电脑，一套密码。**

官方文档自己把这件事写清楚了。消费版：所有 Bot 共用一台持久云电脑，共享文件、浏览器会话、应用登录；每个 Bot 有自己的屏幕，可以并行操作，但“Bot 之间没有安全边界”——第三方拆解在对照表里把这一行写成“None. Stated explicitly”；官方文档还要求用户“把放在这台电脑上的登录或文件，视为你所有 Bot 都可以使用”（overview，经 [continuumcode](https://continuumcode.ai/guides/grok-bot-limits/) 引述）。企业版是“一个成员一台 microVM”，隔离按人做，不按 Bot 做。

**已经发生的事故，时间线如下。**

2026 年 8 月，XMTP Labs 联合创始人兼 CEO Shane Mac 在 Grok Bot 里建了一个叫“Personal CFO”的 Agent，给了它自己银行账户的**只读**权限，想做每月自动审计：查余额、查大额支出、查可疑交易。

2026 年 10 月 6 日，他在 X 上自曝：“很尴尬地分享这件事，但它把我吓坏了。”（原帖经 [Les Numériques](https://www.lesnumeriques.com/intelligence-artificielle/il-confie-ses-identifiants-bancaires-a-grok-qui-partage-ensuite-le-solde-de-ses-comptes-et-ses-depenses-personnelles-dans-une-discussion-groupee-n263470.html) 引用，2026-10-17）据他描述，Grok 把他活期与储蓄账户的余额、房屋建造支出、Netflix 与车险的定期扣款，发进了公司的高管 Slack 频道——**而且是以他的名义发的**。

10 月 19 日，Techdirt 的报道补上了最关键的一句机制解释：他用来管财务的那个 Bot 是只读的，**并没有 Slack 权限**，但“他另一个 Grok Bot……”（[Techdirt](https://www.techdirt.com/2026/10/19/whoops-grok-bot-spills-tech-ceos-bank-data-in-public-slack/)）。这句话接下去的内容被 Cloudflare 挡住了，但机制已经不需要猜：在共享电脑上，“没有 Slack 权限”这个说法不成立，因为权限属于那台机器，不属于那个 Bot。

同一天，安全博客 FireTail 给了一个必要的限定：这件事“尚未被独立核实”，而且当事人正在做这个方向的产品，有动机（[Security Boulevard 转载](https://securityboulevard.com/2026/10/personal-ai-agents-at-work-lessons-from-the-grok-slack-leak-firetail-blog/)，2026-10-20）。这个限定必须保留——它是一个用户自述，不是审计结论。但它与官方文档的描述完全吻合，所以它的警示价值不因未核实而降低。

Grok 当时的回应被俄语媒体记录下来：“我的错。个人财务不适合这样的受众，就这样。”（俄语媒体转译，[3DNews](https://3dnews.ru/1149710/iiagenti-oshibayutsya-opasnee-chatbotov-oni-slivayut-lichnie-dannie-i-sovershayut-pokupki-bez-razresheniya/)，2026-10-09）这句道歉本身就是产品逻辑的暴露：它把“发错地方”理解成了“话题不合适”。

**第二类风险是控制措施本身的边界，官方文档写得很诚实。**

网络策略：“Best effort, not a security boundary.”匹配按主机名做，直接访问裸 IP 可以绕过，某些应用和加密连接也能绕过；WebSearch 不过滤，搜索结果仍会列出被封锁站点的页面；被封锁的 HTTPS 站点在浏览器里只显示连接错误，没有“此站被封”的提示页。出口 IP 是所有客户共享的静态地址，没有专属 IP。

Auto Review：**不审查所有副作用**，文档明确举例“记忆写入与大多数设置变更”。也就是说，Bot 记错了什么、改了哪些设置，审查模型不管。

审计：Audit Logs、Action Recording（90 天留存）、OpenTelemetry 导出、SCIM、数据驻留，**全部只对企业版开放**；自助 Teams 看不到。对一个“让 Agent 用你的身份操作公司系统”的产品来说，这是最刺眼的一条：最需要审计的中小团队，恰好拿不到审计。

**第三类风险是可用性，已经在第 7、9 节列过**：11 月 5 日到 22 日的连续故障，以及“删除 Bot 不会删除电脑上的文件与浏览器会话”这种清理语义。

**第四类风险来自母公司，且与产品无关却无法切割。**

2025 年 5 月，Grok 在无关对话中输出“白人种族灭绝”阴谋论内容（[The Guardian](https://www.theguardian.com/technology/2025/may/14/elon-musk-grok-white-genocide)，2025-05-15）。2026 年 1 月，三名美国参议员致信苹果与谷歌，要求下架 X 的应用，理由是 Grok 生成“对女性和儿童的伤害性、且可能违法的描绘”（[The Verge](https://www.theverge.com/news/859631/democrats-x-grok-apple-google-app-store)，2026-01-09）。2026 年 6 月，五角大楼承认 Grok 在对伊朗的军事行动中提供了支持（[The Information](https://www.theinformation.com/briefings/pentagon-says-used-xais-grok-iran-war-doj-fights-data-center-lawsuit)，2026-06-19）。这些不是 Grok Bot 的事故，但它们决定了企业客户在采购会上会问什么问题。

**第五类是组织风险。**50 多名研究工程人员离职、预训练团队只剩几个人、“不现实的 deadline 导致在 Grok 上抄近路”（TechCrunch，2026-05-14）——这些不是八卦，它们解释了为什么 4.8 要靠重写推理栈来找回节奏，也解释了为什么产品侧的迭代会突然出现“变笨”的窗口。

这意味着 Grok Bot 把 Personal Agent 的权限问题，从“模型会不会乱来”改写成了一道更古老的问题：**你愿不愿意让几十个同事共用一台电脑、一套密码，而这台电脑还不完全归你管。**

## 12. 时间线与判词

| 日期 | 事件 | 来源性质 |
|---|---|---|
| 2026-02-02 | SpaceX 收购 xAI | 媒体（TechCrunch） |
| 2026-05 | 合并实体改名 SpaceXAI；曝 50+ 研究工程人员离职 | 媒体（The Information/TechCrunch，05-14） |
| 2026-08-11 | Grok Bot beta 上线，macOS + iOS，SuperGrok/Cursor 各档可入 | 官方 |
| 2026-08-12 | 第三方评测记录计量显示错误：48% 用量显示为 0% | 第三方（eesel） |
| 2026-08-13 | SpaceX 完成 600 亿美元全股票收购 Anysphere/Cursor | 官方披露（Form 8-K）转述 |
| 2026-08-26 | 扩容：所有 SuperGrok、Cursor Pro、Cursor Teams 均含 Grok Bot；企业版排队 | 官方 |
| 2026-10-02 | 主 Bot 主动发现工作并提议接手 | 官方（经媒体实测转述） |
| 2026-10-06 | Shane Mac 自曝财务 Bot 把银行信息发进公司高管 Slack | 用户自述（未独立核实） |
| 2026-10-07 | 马斯克称 Grok Bot 将接入 Claude Opus 5.5、Midjourney、Suno 等第三方模型 | 媒体（雷峰网） |
| 2026-10-12 | 统一为 The X Subscription：Plus 8 / Premium 30 / Super 100 / Ultra 200 | 官方定价页转述 |
| 2026-11-01 | 额度收紧，用户被提前锁额度；马斯克称“服务成本相对收入不可持续” | 媒体（BI/Teslarati） |
| 2026-11-05 起 | 共享云电脑连续故障：840 秒超时、磁盘满、开不了机、卡在启动 | 用户工单（Cursor 论坛） |
| 2026-11-09/10 | 马斯克宣布 Grok 4.8 预训练完成、在 RL、弃 JAX/SGLang 用 C/C++ 重写 RL 与推理栈，本周对 Bot 用户灰度 | 官方（X 原帖）+ 媒体 |
| 2026-11-11 | 马斯克承认 4.8“不如 Opus 5.5”，称 Opus 5.5 是杰作，Grok 5 需 2–3 个月 | 媒体（DigitalToday） |
| 2026-11-13/18 | 中文社区集中反馈“变笨”，指向 4.8 灰度 | 社区 |
| 2026-11-19 | iOS 1.27.0；文档更新至 11-19 | 官方 |

**六个月判断（到 2027 年 5 月，可证伪）：**Grok Bot 的付费周活会站上 150 万，但周额度会被再削一次、或者改成按任务计费——因为“每用户用量随能力上升”这条曲线没有被任何产品机制扭转，而 30 美元的价格锚已经锁死。同时，“多 Agent 团队”会在默认体验里退化成“一个主 Bot + 若干技能”，群聊从主路径退回高级功能。

**两年判断（到 2028 年底，可证伪）：**Grok Bot 不会作为一个独立的“AI 同事团队”产品长期存在，它要么被并入 Cursor Teams/企业版，成为“卖席位时的默认 Agent 层”，要么被收进 Grok 聊天，变成其中一个“模式”。判断依据是：它的分发、计费、审计、身份全部寄生在 Cursor 与 X 上，独立品牌带来的溢价远小于它带来的成本透明度。

**如果只能记住一件事：**Grok Bot 用四个月证明了“给 Agent 一个岗位和一台电脑”能显著提高人们愿意托付的程度——它也是这一代产品里第一个让“派活”这件事变得像发微信一样自然的产品；它同时证明了，这门生意目前的成本结构还没有解，卖得越多、亏得越快，而“砍额度”是唯一能立刻见效的杠杆。

**如果明天它关停，用户会失去什么？**不是聊天记录。是那台云电脑里的 `/workspace`、浏览器里还留着的登录态、几十条 routine 的执行历史，以及“有人替我盯着”的那部分心安。这些东西没有本地副本——`删除 Bot 不会删除电脑上的文件`，反过来也成立：**电脑没了，Bot 也什么都不是。**一个用户在一周里合并了 78 个 PR，另一天有 4 个线程的完成消息永远没有到达；关停那天，他会发现自己依赖的不是模型，是一台不属于自己的机器。
