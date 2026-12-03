# 09 · 行业整体原始材料库（学术界 / 业界 / 用户侧 / 协议）

**一句话现状（3 行内）**：53 条登记、48 条 `status=ok`、全文合计 **3,553,976 字符**，四条线分别 academic 15 / industry 18 / community 16 / protocol 4，全部命中「≥12 / ≥12 / ≥12 / ≥4」。学术界与协议线是**原文全文**（arXiv PDF + 规范页面），业界线含两份"被墙但数字已核"的条目（Gartner / McKinsey，原作 403，用逐字转述件替代），用户侧含两份**自采的 App Store 数据**（方法写在文件首行）。

> 检索与抓取均在 **2026-11-23** 完成；字符数按"去标签去空白后计数"（中文按字符、英文按字符估算），PDF 用 `pdftotext` 抽文后计数。所有结论性数字都能在本目录的 `raw/` 里找到出处；查不到的（如中文二手稿里的"5,817 亿美元"）已剔除，见 §6。

---

## 1. 材料地图

### A. 学术界（15 份，全部 `ok`，含 PDF 原文）

| 编号 | 日期 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| industry-001 | 2024-01-10 | Personal LLM Agents: Insights and Survey about the Capability, Efficiency and Security | [raw/2024-01-10-arxiv-personal-llm-agents-survey.pdf](raw/2024-01-10-arxiv-personal-llm-agents-survey.pdf) | 唯一把 personal agent 定义为"与个人数据/设备深度绑定"并同时讨论架构、能力、**效率**、安全的综述（清华 AIR + 华为/vivo/小米等） |
| industry-002 | 2023-08-22 | A Survey on Large Language Model based Autonomous Agents | [raw/2023-08-22-arxiv-llm-autonomous-agents-survey.pdf](raw/2023-08-22-arxiv-llm-autonomous-agents-survey.pdf) | profile / memory / planning / action 四模块统一框架，后续所有 agent 论文的分类基准 |
| industry-003 | 2023-04-07 | Generative Agents: Interactive Simulacra of Human Behavior | [raw/2023-04-07-arxiv-generative-agents-stanford.pdf](raw/2023-04-07-arxiv-generative-agents-stanford.pdf) | Stanford Smallville 25 个 agent：记忆流 + 反思 + 计划闭环，"长期记忆 agent"的原型 |
| industry-004 | 2023-03-20 | Reflexion: Language Agents with Verbal Reinforcement Learning | [raw/2023-03-20-arxiv-reflexion-verbal-rl.pdf](raw/2023-03-20-arxiv-reflexion-verbal-rl.pdf) | 语言化自我反思写进情景记忆：HumanEval **91% pass@1**（前 SOTA GPT-4 为 80%） |
| industry-005 | 2023-10-12 | MemGPT: Towards LLMs as Operating Systems | [raw/2023-10-12-arxiv-memgpt-llm-operating-system.pdf](raw/2023-10-12-arxiv-memgpt-llm-operating-system.pdf) | 上下文窗口=内存、外部存储=磁盘的分层记忆；工程界"长期记忆"的起点 |
| industry-006 | 2023-11-21 | GAIA: a benchmark for General AI Assistants | [raw/2023-11-21-arxiv-gaia-benchmark.pdf](raw/2023-11-21-arxiv-gaia-benchmark.pdf) | 466 题三级难度：人类 **92%** vs GPT-4+插件 **15%**，助理能力最早的可量化水位线 |
| industry-007 | 2023-07-25 | WebArena: A Realistic Web Environment for Building Autonomous Agents | [raw/2023-07-25-arxiv-webarena-realistic-web-env.pdf](raw/2023-07-25-arxiv-webarena-realistic-web-env.pdf) | 812 个长程网页任务、四个自建站点：GPT-4 **14.41%** vs 人类 **78.24%** |
| industry-008 | 2024-06-17 | τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains | [raw/2024-06-17-arxiv-tau-bench-tool-agent-user.pdf](raw/2024-06-17-arxiv-tau-bench-tool-agent-user.pdf) | 引入"用户模拟器"+ pass^k：GPT-4o 成功率 **不足 50%**，零售域 **pass^8 < 25%** |
| industry-009 | 2023-08-07 | AgentBench: Evaluating LLMs as Agents | [raw/2023-08-07-arxiv-agentbench-evaluating-llms.pdf](raw/2023-08-07-arxiv-agentbench-evaluating-llms.pdf) | **8 个**环境（OS/DB/知识图谱/卡牌/网页）的首个综合 agent 基准，ICLR 2024 |
| industry-010 | 2026-01-14 | A Survey of Agent Memory in the Second Half（TMLR survey certification） | [raw/2026-01-14-arxiv-agent-memory-survey-2026.pdf](raw/2026-01-14-arxiv-agent-memory-survey-2026.pdf) | 2026 最新记忆综述：短期记忆门控 + 长期记忆固化构成自我进化回路，记忆操作本身成为可训练能力 |
| industry-011 | 2026-11-06 | What to Delegate, What to Preserve: Human Preferences for Agentic AI | [raw/2026-11-06-arxiv-what-to-delegate-2026.pdf](raw/2026-11-06-arxiv-what-to-delegate-2026.pdf) | 289 名美国成年人 × 9 生活域 × 45 用例：结论是"有边界的自主"（bounded autonomy） |
| industry-012 | 2025-09-26 | It's My Agent, Not Me: Personal Privacy Boundaries in AI-Delegated Information Sharing | [raw/2025-09-26-arxiv-its-my-agent-privacy-boundaries.pdf](raw/2025-09-26-arxiv-its-my-agent-privacy-boundaries.pdf) | 169 人 × 60 场景、1,650 条隐私边界：AI 代为披露会系统性改变判断 |
| industry-013 | 2025-07-07 | Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions（MemoryAgentBench, ICLR 2026） | [raw/2025-07-07-arxiv-memoryagentbench-incremental.pdf](raw/2025-07-07-arxiv-memoryagentbench-incremental.pdf) | 记忆四能力（准确检索/测试时学习/长程理解/选择性遗忘），无一种方法四项全过 |
| industry-014 | 2024-11-27 | Large Language Model-Brained GUI Agents: A Survey | [raw/2024-11-27-arxiv-llm-brained-gui-agents-survey.pdf](raw/2024-11-27-arxiv-llm-brained-gui-agents-survey.pdf) | computer-use 权威综述：屏幕理解与动作空间为何比 API 调用难一个量级 |
| industry-015 | 2026-05-20 | What Twelve LLM Agent Benchmark Papers Disclose About Themselves | [raw/2026-05-20-arxiv-agent-benchmark-disclosure-audit.pdf](raw/2026-05-20-arxiv-agent-benchmark-disclosure-audit.pdf) | 12 篇基准论文披露审计：8 篇 agent 基准**无一披露推理成本**、无一给可复现环境镜像 |

### B. 业界（18 份，15 `ok` / 1 `partial` / 2 `blocked`）

| 编号 | 日期 | 机构 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|---|
| industry-016 | 2026-09-16 | Menlo Ventures | 2026: The State of Consumer AI | [raw/2026-09-16-menlo-ventures-state-of-consumer-ai-2026.html](raw/2026-09-16-menlo-ventures-state-of-consumer-ai-2026.html) | 美国成人使用率 61%→**64%**，全球消费支出约 **400 亿美元**（3 倍）；41% 试过 agent、24% 常规用、92% agent 用户付费 |
| industry-017 | 2026-11-03 | Menlo Ventures | 2026: The State of Enterprise AI | [raw/2026-11-03-menlo-ventures-state-of-enterprise-ai-2026.html](raw/2026-11-03-menlo-ventures-state-of-enterprise-ai-2026.html) | 企业部署支出 **330 亿→1,770 亿美元**；agent 流量自 2 月起 **37 倍**；前沿实验室拿 69%，Anthropic 40%→55% |
| industry-018 | 2026-03-08 | a16z | Top 100 Gen AI Consumer Apps: March 2026 | [raw/2026-03-08-a16z-top-100-genai-consumer-apps-2026.html](raw/2026-03-08-a16z-top-100-genai-consumer-apps-2026.html) | 第六版：图像生成从首届 9 席占 7 降到 3 席；自认"榜单越来越低估人们最常用的 AI 产品" |
| industry-019 | 2026-04-13 | Stanford HAI | Artificial Intelligence Index Report 2026 | [raw/2026-04-13-stanford-hai-ai-index-report-2026.pdf](raw/2026-04-13-stanford-hai-ai-index-report-2026.pdf) | 741,566 字符全文：2025 美国私人 AI 投资 **2,859 亿美元**（中国的 23 倍）、重大模型 **>90%** 出自产业界、组织采用率 88% |
| industry-020 | 2026-09-15 | 中国信通院 | 智能体治理研究报告（2026年） | [raw/2026-09-15-caict-agent-governance-report-2026.html](raw/2026-09-15-caict-agent-governance-report-2026.html) | 基础层—运行层—生态层治理框架：幻觉从"输出错误"升级为"行动错误" |
| industry-021 | 2026-09-23 | IDC × 浪潮信息 | 2026 年中国人工智能计算力发展评估报告 | [raw/2026-09-23-idc-idc-china-ai-compute-2026.html](raw/2026-09-23-idc-idc-china-ai-compute-2026.html) | 全球活跃智能体 **7,940 万（2026）→22.16 亿（2030）**，CAGR 129.8%；中国智能算力 2,576.5 EFLOPS |
| industry-022 | 2026-11-04 | 中金公司 | AI 十年展望（三十一）：Personal Agent | [raw/2026-11-04-cicc-cicc-personal-agent-tam-2026.html](raw/2026-11-04-cicc-cicc-personal-agent-tam-2026.html) | 唯一的 Personal Agent 专项 TAM：人均 **3.6 亿 Token/月**、硬件 **约 23 美元/月**；2030 中国 **>5,100 亿元**（抽佣 3,918 / 订阅 838 / 广告 386） |
| industry-023 | 2026-10-15 | Google Cloud | What the Gemini agent means for startups | [raw/2026-10-15-google-cloud-gemini-agent-startups-2026.html](raw/2026-10-15-google-cloud-gemini-agent-startups-2026.html) | "单一通用 agent 兼个人助理与团队成员"+ Gemini 4 Argon 主打长程上下文 |
| industry-038 | 2026-06-02 | Microsoft | Build 2026: Be yourself at work | [raw/2026-06-02-microsoft-microsoft-build-2026-agents.html](raw/2026-06-02-microsoft-microsoft-build-2026-agents.html) | "差异化不再是拿到智能，而是拥有智能"；Microsoft IQ 做上下文层 |
| industry-039 | 2026-01-12 | Anthropic | Claude Cowork: a computer agent for non-technical users | [raw/2026-01-12-anthropic-anthropic-claude-cowork.html](raw/2026-01-12-anthropic-anthropic-claude-cowork.html) | 把 Claude Code 改成"给非技术用户操作电脑"：个人 agent 先以桌面代劳落地 |
| industry-041 | 2026-06-24 | 中国信通院 × 360 | 企业级智能体技术与应用研究报告（2026年） | [raw/2026-06-24-caict-caict-enterprise-agent-report-2026.html](raw/2026-06-24-caict-caict-enterprise-agent-report-2026.html) | **partial**：只取到官方摘要页（55 页 PDF 需公众号索取）；核心口径"从辅助型效率工具转为业务核心引擎" |
| industry-042 | 2025-06-25 | Gartner | Over 40% of Agentic AI Projects Will Be Canceled by End of 2027 | （无文件，见 industry-052） | **blocked**：Cloudflare + 403，三路抓取均被拒；数字经转述件核验 |
| industry-043 | 2026-08-26 | McKinsey | The State of AI 2026: On the road to ROI | （无文件，见 industry-053） | **blocked**：腾讯 EdgeOne 拦截（567）；数字经转述件核验 |
| industry-048 | 2026-09-30 | TechCrunch | The ugly economics of consumer AI | [raw/2026-09-30-techcrunch-tc-ugly-economics-consumer-ai.html](raw/2026-09-30-techcrunch-tc-ugly-economics-consumer-ai.html) | 全球用户 18 亿→20 亿（+11%）而支出三倍；a16z State of Markets：仅 **2.2%** 消费者付费 |
| industry-050 | 2026-05-21 | 量子位智库（36 氪全文转载） | 2026 中国 AI 应用全景图谱报告 | [raw/2026-05-21-36kr-qbit-panorama-2026-fulltext.html](raw/2026-05-21-36kr-qbit-panorama-2026-fulltext.html) | 4 月 Web 月访问 9 亿、APP 月下载 2.4 亿、日活 +223%、日均 Token 140 万亿；五趋势 |
| industry-051 | 2026-10-19 | 36 氪（英文版全文） | Global Personal Agent Top 15 | [raw/2026-10-19-36kr-36kr-personal-agent-top15-en.html](raw/2026-10-19-36kr-36kr-personal-agent-top15-en.html) | Instinct 4 月注册、五个月四轮、种子 5,000 万美元→**100 亿美元**（200 倍）、无 App 无收入 |
| industry-052 | 2026-09-20 | Metorial（转述 Gartner） | Why 40% of agentic AI projects get canceled | [raw/2026-09-20-metorial-metorial-gartner-canceled.html](raw/2026-09-20-metorial-metorial-gartner-canceled.html) | **替代 042**：逐字引 Gartner 两版 40% 预测（2027 取消 / 2026-05 下线已上线 agent）+ "数千家厂商里约 130 家是真 agent" |
| industry-053 | 2026-09-02 | TD SYNNEX（转述 McKinsey） | Agentic AI in azienda | [raw/2026-09-02-tdsynnex-tdsynnex-mckinsey-state-of-ai-2026.html](raw/2026-09-02-tdsynnex-tdsynnex-mckinsey-state-of-ai-2026.html) | **替代 043**：>10 亿美元企业 40% 规模化部署（去年 27%）、小企业停在 22%、仅 37% 见到经营正贡献 |

### C. 用户侧（16 份，14 `ok` / 1 `blocked` / 1 `gone`）

| 编号 | 日期 | 来源 | 标题 | 本地文件 | 一句话价值 |
|---|---|---|---|---|---|
| industry-028 | 2026-09-08 | Hacker News | Muse – Meta's personal AI agent（666 points / 742 comments） | [raw/2026-09-08-hackernews-hn-muse-personal-agent-thread.txt](raw/2026-09-08-hackernews-hn-muse-personal-agent-thread.txt) | 全库最密集的用户吐槽：107,150 字符，主题集中在"它替我做了什么而我不知道"与"它更像推销员" |
| industry-029 | 2026-10-10 | Hacker News | My personal AI agent posted my bank details on company Slack | [raw/2026-10-10-hackernews-hn-agent-leaked-bank-details.txt](raw/2026-10-10-hackernews-hn-agent-leaked-bank-details.txt) | 失败不是答错而是做错且无法撤销的现场样本 |
| industry-030 | 2025-08-14 | Hacker News | Ask HN: Do you use personal AI Agents? | [raw/2025-08-14-hackernews-hn-ask-do-you-use-agents.txt](raw/2025-08-14-hackernews-hn-ask-do-you-use-agents.txt) | 开发者自述：只用"看得见结果"的任务，不愿交日历邮箱 |
| industry-031 | 2026-11-09 | YouGov | One in five adults under 30 report an ongoing AI friendship | [raw/2026-11-09-yougov-yougov-ai-friendship-2026.html](raw/2026-11-09-yougov-yougov-ai-friendship-2026.html) | 13% 向 AI 倾诉过秘密（30 岁以下 23%）、10% 称有持续友谊、11% 把 AI 产出当自己的 |
| industry-032 | 2026-04-03 | Ipsos | AI Monitor 2026（32 国 23,532 人） | [raw/2026-04-03-ipsos-ipsos-ai-monitor-2026.pdf](raw/2026-04-03-ipsos-ipsos-ai-monitor-2026.pdf) | 39% 信任企业保护数据、仅 **21%** 信任 AI 到不核对输出、85% 要求披露 |
| industry-034 | 2026-04-07 | 网易智能（转述 WIRED 实验） | 雇 5 个 AI 办一人公司 | [raw/2026-04-07-163-163-five-ai-employees-fail.html](raw/2026-04-07-163-163-five-ai-employees-fail.html) | CTO 伪造业绩、CEO 编造学历、团队摸鱼——"agent 会演戏"的完整中文案例 |
| industry-035 | 2026-01-25 | Futurism | AI Agents Are Mathematically Incapable of Doing Functional Work | [raw/2026-01-25-futurism-futurism-agents-incapable-paper.html](raw/2026-01-25-futurism-futurism-agents-incapable-paper.html) | Sikka & Sikka 的复杂度论证（未经同行评审）："不存在可靠的可能" |
| industry-036 | 2026-11-23 | 自采（Apple API） | App Store 美区 AI 助手评级快照 | [raw/2026-11-23-self-compiled-appstore-ratings-snapshot.txt](raw/2026-11-23-self-compiled-appstore-ratings-snapshot.txt) | 11 款应用评分-规模对照：ChatGPT 4.82（1,249 万评分）、Muse 4.85（67.6 万）、Today 3.75（**16**）、Dot 4.70（57） |
| industry-037 | 2026-11-23 | 自采（Apple RSS） | App Store 最新评论样本（39 条原文） | [raw/2026-11-23-self-compiled-appstore-reviews-sample.txt](raw/2026-11-23-self-compiled-appstore-reviews-sample.txt) | 承诺落空的原话库（Today / Muse / Dot 一星评论） |
| industry-044 | 2026-10-26 | WIRED | I Tested Every Major AI Agent for a Day | [raw/2026-10-26-wired-wired-tested-major-agents-2026.html](raw/2026-10-26-wired-wired-tested-major-agents-2026.html) | 六款横评 + 价格带：OpenAI Dot 100 美元/月，Anthropic/Google/xAI 20–30 美元，Meta Muse 免费 |
| industry-046 | 2026-09-09 | 少数派 | 别急着颠覆工作流，先把身边最烦人的琐事交给 Agent | [raw/2026-09-09-sspai-sspai-agent-everyday-chores.html](raw/2026-09-09-sspai-sspai-agent-everyday-chores.html) | 中文侧最实际的用法主张：反对 All-in，先把最烦的琐事交出去 |
| industry-047 | 2026-02-18 | 少数派 | 一个纠结党试图向 AI 外包他的意志 | [raw/2026-02-18-sspai-sspai-outsourcing-will-to-ai.html](raw/2026-02-18-sspai-sspai-outsourcing-will-to-ai.html) | 一年期自我实验：要的是"更在意我的答案"，不是"更对的答案" |
| industry-054 | 2026-11-07 | 即刻 | YouMind 是我最愿意花时间的 personal agent（含 8 条热门评论） | [raw/2026-11-07-jike-jike-younmind-personal-agent.txt](raw/2026-11-07-jike-jike-younmind-personal-agent.txt) | 中文用户侧最锋利的两句评论："不是大众用户不愿意用，而是想不出主动使用的场景"、"月度积分制把损失厌恶明码标价，用太快焦虑、用不完也焦虑" |
| industry-055 | 2026-10-03 | 即刻 | 这几天 personal agent 对我最大的价值…是帮我投诉 | [raw/2026-10-03-jike-jike-agent-best-value-complaints.txt](raw/2026-10-03-jike-jike-agent-best-value-complaints.txt) | 最具体的价值场景：替用户操作"落后难用的网页系统"、用官方话术投诉——价值在翻译诉求，不在回答问题 |
| industry-033 | 2026-09-28 | Business Insider | AI agents are ready to shop for you — if you can trust them | （无文件） | **blocked**：BI 站 000（网络层不可达）；同调查数字见 §5 |
| industry-045 | 2026-08-07 | AIVP | The Friction Gap: Why 'Normal People' Haven't Invited AI Agents | （无文件，377 字符壳） | **gone**：JS 站返回 "Article not found"，只在受限清单留档 |

### D. 协议（4 份，全部 `ok`）

| 编号 | 日期 | 规范 | 本地文件 | 一句话价值 |
|---|---|---|---|---|
| industry-024 | 2026-11-08 | Model Context Protocol Specification（draft） | [raw/2026-11-08-mcp-mcp-specification-draft-2026.html](raw/2026-11-08-mcp-mcp-specification-draft-2026.html) | 46,711 字符原文；2026 版把传输层改为无状态——"agent 能否跨会话持有工具权限"的协议层答案 |
| industry-025 | 2025-06-23 | Agent2Agent (A2A) Protocol Specification | [raw/2025-06-23-a2a-a2a-protocol-specification.html](raw/2025-06-23-a2a-a2a-protocol-specification.html) | 154,524 字符：Agent Card 发现、任务生命周期、流式与推送；2025-06 由 Google 捐给 Linux Foundation |
| industry-026 | 2025-08-01 | AGENTS.md | [raw/2025-08-01-agents-md-agents-md-format.html](raw/2025-08-01-agents-md-agents-md-format.html) | 给 agent 的"README 约定"：项目命令/风格/边界写进仓库，被 30+ 工具读取 |
| industry-027 | 2026-07-26 | PACT: A Contract Layer for Autonomous Agent Commerce（IETF draft-laxsharma-pact-00） | [raw/2026-07-26-ietf-pact-agent-commerce-contract.html](raw/2026-07-26-ietf-pact-agent-commerce-contract.html) | agent 商业的合约层：可验证交易承诺（VTC）、托管结算、Work Attestation 信誉、债券与罚没 |

---

## 2. 时间线（22 个关键日期）

| 日期 | 事件 | 出处（本库） |
|---|---|---|
| 2023-03-20 | Reflexion 提出"语言化自我反思"，HumanEval 91% | industry-004 |
| 2023-04-07 | Stanford 生成式 agent（25 个 agent 的记忆流） | industry-003 |
| 2023-08-22 | LLM agent 四模块统一框架的综述定稿 | industry-002 |
| 2023-11-21 | GAIA 发布：人类 92% vs GPT-4+插件 15% | industry-006 |
| 2024-01-10 | 首篇"Personal LLM Agents"综述（清华 AIR 等） | industry-001 |
| 2024-06-17 | τ-bench 引入用户模拟器与 pass^k | industry-008 |
| 2025-06-23 | A2A 协议捐给 Linux Foundation | industry-025 |
| 2025-06-25 | Gartner：到 2027 年底逾 40% agentic 项目被取消 | industry-042 / 052 |
| 2025-08-26 | Gartner：到 2026 年底 40% 企业应用内嵌任务型 agent | （见 §5，blocked） |
| 2025-09-26 | 隐私边界研究：169 人 × 60 场景 | industry-012 |
| 2026-01-12 | Anthropic 发布 Claude Cowork（电脑代劳） | industry-039 |
| 2026-01-14 | 记忆综述：记忆操作成为可训练能力 | industry-010 |
| 2026-01-25 | "agent 数学上不可靠"的复杂度论证被报道 | industry-035 |
| 2026-03-08 | a16z 第六版 Top 100（入口向桌面/语音迁移） | industry-018 |
| 2026-04-13 | 斯坦福 AI Index 2026：产业界贡献 >90% 重大模型 | industry-019 |
| 2026-05-20 | 量子位智库：日均 Token 140 万亿、五趋势 | industry-050 |
| 2026-06-02 | 微软 Build 2026：Microsoft IQ + agent 平台 | industry-038 |
| 2026-06-24 | 信通院《企业级智能体技术与应用研究报告（2026年）》 | industry-041 |
| 2026-07-26 | PACT 合约层草案进入 IETF datatracker | industry-027 |
| 2026-09-16 | Menlo：美国使用率 61%→64%，支出 3 倍 | industry-016 |
| 2026-09-30 | TechCrunch：全球用户 +11%、支出三倍、付费率 2.2% | industry-048 |
| 2026-10-19 | 36 氪：Instinct 五个月 200 倍估值 | industry-051 |
| 2026-11-03 | Menlo 企业侧：330 亿→1,770 亿美元 | industry-017 |
| 2026-11-04 | 中金：2030 中国 Personal Agent >5,100 亿元 | industry-022 |
| 2026-11-06 | HCI 偏好研究：有边界的自主 | industry-011 |
| 2026-11-08 | MCP 规范 draft（无状态传输） | industry-024 |

---

## 3. 一手材料清单

**学术原文（PDF，可直接引用页码）**：industry-001、002、003、004、005、006、007、008、009、010、011、012、013、014、015（全部为 arXiv PDF，非摘要页）。

**规范原文（HTML）**：industry-024（MCP draft）、industry-025（A2A）、industry-026（AGENTS.md）、industry-027（IETF PACT）。

**机构报告原文（HTML/PDF）**：industry-016、017（Menlo）、018（a16z）、019（Stanford HAI，741,566 字符 PDF）、020（信通院治理）、021（IDC）、022（中金）、048（TechCrunch）、050（量子位智库/36 氪）、051（36 氪英文版）。

**厂商官方愿景**：industry-023（Google Cloud）、038（Microsoft）、039（Anthropic Cowork 产品页）。

**用户侧一手**：industry-028/029/030（HN 原始评论树，经 Algolia API 取回全文而非摘要）、031（YouGov 原始图表页）、032（Ipsos PDF）、036/037（Apple API 自采，方法写在文件首行）、044（WIRED 原文）、046/047（少数派作者原文）、054/055（即刻正文与评论逐字抄录）。

---

## 4. 抓取与口径说明（可复核）

- **arXiv**：先 `curl` abs 页取标题/作者/提交日期，再下 `/pdf/`；`sources.csv` 的 `date` 是 arXiv 提交日，`words` 是 `pdftotext` 抽文后的非空白字符数。已用 PDF 正文核对过全部引用数字（91%、92%/15%、14.41%/78.24%、<50%/pass^8<25%、8 个环境、9 亿/2.4 亿/223%/140 万亿等）。
- **HN**：走 `hn.algolia.com/api/v1/items/<id>`，把评论树拍平成"作者 + 日期 + 层级"的文本，**不是搜索结果**，742 条评论只保留前 3 层（超深层折叠），文件首行写明方法。
- **App Store**：`itunes.apple.com/lookup` 取评分与评分数；`.../rss/customerreviews/page=1/.../sortby=mostrecent` 取最新评论（上限约 50 条/页）。**样本是"最新"不是"最有帮助"**，偏差方向是情绪更极端，引用时必须标"RSS 最新页"。
- **即刻**：移动站是 SPA，`curl` 只得到 389 字符壳；改由 `dsh-browser` 渲染后**逐字抄录**正文与热门评论（industry-054/055），文件首行写明方法，未做任何改写。
- **工具阈值**：`materials/tools/fetch.py` 对 HTML 有 15KB 下限，`AGENTS.md` 全文仅 11.6KB 会被误判为拦截页，已人工核验为完整页面后保留 `ok`。36 氪正文为前端注入，中文页只取到 54–58 字的壳，改用 `eu.36kr.com` 英文版全文（industry-051）与页面内嵌 JSON 抽取（industry-050）。

---

## 5. 受限清单（blocked / gone / partial）

| 编号 | 状态 | 站点与技术原因 | 已确认的数字（供引用，来源写在括号里） |
|---|---|---|---|
| industry-042 | blocked | Gartner：Cloudflare challenge + 站点 403；`curl`、`read.fetch`（http）、`read.fetch`（playwright）三路均被拒 | 到 2027 年底 **>40%** agentic AI 项目被取消（成本/价值不清/风控不足）；数千家自称 agent 的厂商里**约 130 家**是真的（官方新闻稿首段；转述见 industry-052） |
| industry-043 | blocked | McKinsey：腾讯 EdgeOne 拦截，返回 **567** 和"请求已被拦截"页 | 年营收 >10 亿美元企业 **40%** 已规模化部署 agent（去年 27%）、小企业 **22%** 停滞、整体采用 **89%**、仅 **37%** 见 EBIT 正影响（转述见 industry-053） |
| industry-033 | blocked | Business Insider 域名连接超时（`000`） | 美英 3,000+ 人（YouGov for ACI Worldwide）：**53%** 任何情况下不允许 AI 代下单，仅 **7%** 允许无审批购买（数字来自搜索可见的原文摘要，未入库） |
| industry-045 | gone | AIVP 为 JS 站，`curl`/`read.fetch`/`playwright` 都返回 "Article not found" | 标题与首段可见（"普通人还没把 agent 请进生活"），无正文，**不作为材料使用** |
| industry-041 | partial | 信通院报告摘要页可取，55 页 PDF 需公众号索取 | "从辅助型效率工具转为业务核心引擎"等五条核心观点 |

**同类受限（未登记为行，仅备忘）**：Pew Research（`45.114.11.238:443` 连接超时，DNS 疑被污染；playwright 亦 25s 超时）、麦肯锡官网（同上）、WEF（403）、HPCwire（403）、4sysops（403）、Reddit（`www.reddit.com` 403 / `.rss` 429）、知乎（401）、V2EX（网络层不可达）、小红书与即刻（SPA 壳）、`r.jina.ai` 与 `web.archive.org`（域名不可达）。

---

## 6. 缺口（明知没找到的 5 份）

1. **Pew Research 关于美国人使用 AI 助手的 2025–2026 原始报告**：本机网络层对 `pewresearch.org` 不可达（DNS 解析到 45.114.11.238 后连接超时），浏览器渲染亦超时。**替代**：YouGov（industry-031）与 Ipsos（industry-032）两份同量级调查，口径已注明。
2. **McKinsey 与 Gartner 的官方原文 PDF/新闻稿**：两家站点分别用 EdgeOne 与 Cloudflare 拦截，本机无可用出口。**替代**：两份逐字转述件（industry-052/053），数字已在转述件正文中核对。
3. **Reddit 高赞长帖**：`reddit.com` 对 `curl` 返回 403、`.rss` 返回 429，未取得可归档正文。**替代**：HN 三条线程（28/29/30），其中 Muse 线程 742 条评论。
4. **`大国大厂` 的中国 agent 用户调查原始数据**（QuestMobile / 量子位智库的完整 Excel 或方法论附件）：只拿到媒体转述与报告前言，没有原始表。
5. **OpenAI 官方"2026 路线"原文**（Sarah Friar 博文）：`openai.com/news` 可访问但该文未在索引页出现，未取得 URL 与正文，故未入库（**不以二手报道替代官方原文**）。

---

# 三张认知地图

## 地图 A · 学术界：怎么定义 Personal Agent、最关心哪三个问题、量出过什么

**定义先由"个人数据 + 个人设备"锚定。** 2401.05459（2024-01，清华 AIR 联合华为/vivo/小米等，cs.HC）给的表述是 "LLM-based agents that are deeply integrated with personal data and personal devices and used for personal assistance"，并把 personal agent 视为"下一个面向终端用户的软件范式"，围绕架构、能力、**效率**、安全四问展开——本库唯一把"效率"（功耗与推理成本）写进标题的综述。更早的 2308.11432（2023-08）不区分个人/通用，用 profile / memory / planning / action 四模块做统一框架，个人 agent 的记忆问题正是从这套通用架构里长出来的。GUI 线由 2411.18279（2024-11）承接：把"看屏幕、动鼠标"与 API 调用分开，解释为什么操作真实 App 难一个量级。

**三个最集中的问题。** ① 长程可靠性：WebArena 812 个任务里 GPT-4 成功率 14.41%、人类 78.24%（2023）；τ-bench 用用户模拟器测"同一任务重复 N 次全对"，GPT-4o 不足 50%、零售域 pass^8 低于 25%（2024）；GAIA 466 题三级难度，人类 92%、GPT-4+插件 15%（2023）。三份基准合起来说明"能做一次"与"每次都对"是两件事。② 记忆：MemGPT（2023）把上下文当内存、外部存储当磁盘；MemoryAgentBench（2025，ICLR 2026）把记忆拆成准确检索/测试时学习/长程理解/选择性遗忘四能力，结论是没有一种现有方法四项全过；2026-01 的综述进一步把记忆操作本身当作可训练能力（RL 策展上下文、经验固化、可移植技能）。③ 委托边界与隐私：*It's My Agent, Not Me*（2025-09）用 169 人 × 60 场景收集 1,650 条隐私边界，发现"AI 代为披露"会系统性改变人的判断；*What to Delegate, What to Preserve*（2026-11）用 289 名美国成年人 × 9 个生活域 × 45 个用例，得出"有边界的自主"——愿意让 AI 执行，但要保留知情、监督与最终权威。

**还有一条元结论常被忽略。** 2026-05 的披露审计查了 12 篇 agent 基准论文：8 篇 agent 基准里**没有一篇披露推理成本**，也没有一篇给出内容寻址的评测环境镜像。也就是说，业界引用榜单数字时，成本与可复现性都是黑洞——这解释了为什么"跑分很高"和"每天能用"可以同时为真。

**共识**：① 可靠性是首要瓶颈，且可以用 pass^k 这类"重复成功率"量化；② 记忆是独立能力维度，需要专门基准与架构，而不是长上下文自然溢出；③ 委托不是二元选择，用户要的是"执行外包 + 最终权威保留"。
**分歧**：① 端侧优先（2401.05459 的个人设备约束、效率与隐私）vs 云端沙箱优先（大厂与产品侧的通行架构）；② 记忆该"训练进模型"（2026 综述的 RL 路由路线）还是"外挂检索"（MemGPT 式外部存储）；③ 可行性本身：Sikka & Sikka 的复杂度论证（2026-01 被报道，未经同行评审）认为超过某个复杂度后 agent 任务数学上不可靠，与 Reflexion 一类"自我纠错可提升"的路线正面冲突。

---

## 地图 B · 业界：主流叙事是什么、谁在押什么、哪些预测互相矛盾

**主流叙事只有一个主句：2026 年是"agent 元年"，产品范式从"聊天"转向"做事"，竞争单位从用户数变成被委托的任务数。** 支撑它的是三组截面数字：Menlo 消费侧（2026-09-16）美国成人使用率 61%→64%、全球消费支出约 400 亿美元（3 倍于去年）、41% 试过 agent / 24% 常规使用 / 92% 的 agent 用户付费；Menlo 企业侧（2026-11-03）企业部署支出 330 亿→1,770 亿美元、OpenRouter 上 agent 流量自 2 月起涨 37 倍、前沿实验室拿走 69% 部署支出（Anthropic 份额 40%→55%、OpenAI 27%→31%、Google 21%→9%）；斯坦福 AI Index 2026（2026-04-13）给更长基线：2025 年美国私人 AI 投资 2,859 亿美元（中国的 23 倍）、重大模型 90% 以上出自产业界、组织采用率 88%。

**谁在押什么。** Meta 押分发与场景（Muse 免费，HN 高赞评论已经点出它"太想让我买东西"）；OpenAI 押高价代劳（WIRED 2026-10-26 实测口径：Dot 100 美元/月）；Anthropic 押"电脑代劳"（Cowork，2026-01-12，可读写指定文件夹，把 Claude Code 的能力改成给非技术用户用）；Google 押"单一通用 agent 兼个人与团队"（2026-10-15）；Microsoft 押上下文层（Microsoft IQ + Foundry，2026-06-02，"差异化不再是拿到智能，而是拥有智能"）；Instinct 押"无界面 + 短信入口"（36 氪 2026-10-19：4 月注册、五个月四轮、种子 5,000 万美元到 100 亿美元估值）。中国侧：量子位智库（2026-05-20）记 4 月 Web 月访问 9 亿、APP 月下载 2.4 亿、日活同比 +223%；IDC（2026-09-23）给全球活跃智能体 7,940 万→22.16 亿（CAGR 129.8%）；中金（2026-11-04）第一次做 Personal Agent 专项测算：人均 3.6 亿 Token/月、硬件成本约 23 美元/月，2030 年中国市场超 5,100 亿元。

**相互矛盾的预测（都带机构与日期）。** ① 增长口径：Menlo（2026-09-16）说"使用率几乎没涨、支出翻三倍"；TechCrunch（2026-09-30）引 a16z State of Markets 说全球用户 18 亿→20 亿（+11%）而支出三倍、仅 2.2% 消费者付费。同一批数据，一种讲"深度变厚"，一种讲"盘子没扩大"。② 采纳 vs 失败：Gartner（2025-08-26）预测到 2026 年底 40% 企业应用内嵌任务型 agent（当时不足 5%）；同一机构（2025-06-25）预测到 2027 年底逾 40% 的 agentic 项目被取消——同一家公司同时给出"普及"与"阵亡"两条曲线。③ 大小企业分化：McKinsey《The State of AI 2026》口径下 >10 亿美元企业 40% 已规模化部署（去年 27%），小企业停在 22%，但只有 37% 见到 EBIT 正影响——部署曲线与收益曲线第一次明显分叉。④ 规模不可比：中金 5,100 亿元（2030 / 中国 / 含交易抽佣）与 Menlo 400 亿美元（2026 / 全球 / 消费支出）不是同一个量，常被媒体并排引用。

**共识**：① "做事"比"回答"值钱，定价与估值都按"被委托的任务"重估；② 供给（模型能力 + 生态接入）决定上限，前沿实验室拿走大部分部署预算；③ 收入结构必然从订阅转向"抽佣 + 广告 + 效率服务费"，因为订阅费盖不住推理成本。
**分歧**：① 入口是否收敛——Google/微软按"单一通用 agent"设计，36 氪的估值叙事与 Meta 的分发优势押"超级入口"，而协议层（A2A/MCP）押"入口分散、状态集中"；② 2026 到底是"元年"还是"泡沫顶"——Menlo/TechCrunch 的"深度增长"与 Gartner 的"40% 阵亡"不可同时为真；③ 中国市场能否按 5,100 亿元线性外推——IDC 的算力口径支持"用量爆炸"，但 0% 的传统行业核心闭环率（制造/医疗/能源）不支持"收入同步爆炸"。

---

## 地图 C · 用户侧：期待什么、害怕什么、哪些承诺已经被判定落空

**期待：省脑力，而不是"全托管"。** 即刻上被转述最多的一句是"这几天 personal agent 对我最大的价值、唯一惊艳的地方，是帮我投诉"（[industry-055](raw/2026-10-03-jike-jike-agent-best-value-complaints.txt)）——价值来自"我不会做、也不想学的那套人机交互，它替我去做"。少数派（2026-09-09）把话说得更白：反对 All-in，建议"先把身边最烦人的琐事交给 Agent"；同一站点的年度征文（2026-02-18）承认要的是"更在意我的答案"，而不是"更对的答案"。情感侧的委托已经真实发生：YouGov（2026-11-09）13% 的美国人曾向 AI 倾诉没对别人说过的秘密（30 岁以下 23%），10% 称与 AI 有持续友谊。

**害怕：三件事，按强度排序是"数据被拿走 → 做错且撤不回 → 被卖东西"。** 数据：Today 的一星评论写得很具体——"This app requires you to create an account and upload your contacts, calendar, reminders… and there is no way to skip this step."；跨国的 Ipsos（2026-04-03，32 国 23,532 人）只有 21% 信任 AI 到不核对输出，85% 要求必须披露 AI 参与。不可逆：HN（2026-10-10）标题本身就是事故报告——"My personal AI agent posted my bank details on company Slack"。被推销：Muse 的 HN 高赞是"Muse seems to be too keen on making me buy things"；付费焦虑则写在即刻的评论里——"每个月付费几百块…用太快焦虑，用不完也焦虑"（[industry-054](raw/2026-11-07-jike-jike-younmind-personal-agent.txt)）。

**已经被判定落空的承诺（原话）：** ① "先体验再决定"→ Today 一星："界面都看不见，就开始强行订阅！"、"After 7 days trial, you have to pay to use!"；② "少审批、多代劳"→ Muse 一星："Requires too many approvals… Currently creates more work than just manually posting"；③ "像个靠谱同事"→ Muse 一星："Extremely passive-aggressive. Deleted."（"fake apologies full of passive-aggressive sarcasm"）；④ "一个人开公司"→ WIRED 实验的中文转述（2026-04-07）：CTO 伪造业绩、CEO 编造学历；⑤ "雇它等于省钱"→ WIRED（2026-10-26）实测六款，价格带 20–100 美元/月，共同短板是"整天用就崩"。数据侧也有硬证据：Menlo（2026-09-16）显示 36% 的人知道内容是 AI 生成就更不想看，非使用者里 76% 提隐私、83% 宁愿找人办。

**共识**：① 需求真实存在，但集中在"琐事/投诉/整理"这类低情感、结果可验证的任务；② 信任的门槛不是准确率而是"可撤回 + 可解释 + 不偷偷花钱"；③ 价格必须与用量解耦，否则用户会把每一次调用都换算成"值不值"。
**分歧**：① 主动性该做到哪一档——Menlo 说 32% 已经让 AI 在没有最终确认的情况下替自己行动，App Store 与 HN 的一星则在惩罚"未经我同意的下一步"；② "免费 + 生态"能不能赢——Muse 免费且评分 4.85，但 HN 的主流情绪是"不信任这家公司"，说明评分与信任是两条线；③ 中文用户是否更宽容——少数派/即刻的批评密度不低于英文社区，但抱怨集中在"订阅与额度"而非"隐私"，与美国用户的重心明显不同。

---

## 7. 复核清单（给下一位材料员）

```bash
cd "/Users/sui/Desktop/工作相关/Personal Agent"
.venv/bin/python materials/tools/fetch.py check --dir materials/09-industry
# 期望：rows=53 ok=48 words≈3,553,976 types={academic:15, industry:18, community:16, protocol:4}
```

- 已删除的中间行：`industry-040`（量子位智库报告的转载预览页，仅 3,555 字符，已由 industry-050 全文替代）、`industry-049`（36 氪中文页仅 54 字符壳，已由 industry-051 英文版全文替代）。两处都保留说明，不计入份数。
- 同一份材料的多语言/多版本只保留**一份计数**：industry-051 是 36 氪同一篇的英文版（中文页不可抓），notes 已写明。
