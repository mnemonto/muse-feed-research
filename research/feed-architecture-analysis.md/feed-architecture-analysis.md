# Muse Feed 功能解析：设计意图、生成机制与产品架构

日期：2026-12-29 ｜ 作者：老班（研究汇总）｜ 状态：v1.1（2026-12-29 修订：合并班迪 Drive 修订——第一节标题改「产品经理的设计意图」、第二节标题改「希望用户的操作方式」、一句话结论拆为竖排五行；新增第五节「学术逆向：先留存，后渐隐」，时间线索引与主要来源顺延为第六、七节；与《Muse Space 功能解析》同系列、同体例）
引用方式：正文上标数字为引用小标（淡色，不干扰阅读），对应文末「七、主要来源」编号；引用分两种——直接引述与转引，来源清单里注明转引路径。
来源分级：
- 【官方】Meta Newsroom / 官方发布走查 / Meta 官方账号原文；
- 【一手转引】媒体、播客摘要转引当事人原话或官方活动；
- 【实测】第三方上手实测（截图、界面指南）；
- 【内部口径·用户复现】feed.md 系 Muse 的 Agent 面向文档（内部口径），由用户于 2026-12-25 在 Medium 全文复现而公开，部分内容被 GitHub 归档的 Muse 文档佐证；Meta 未正式公开发布，对外引用按未证实处理；
- 【未证实】其他第三方说法，与上列口径冲突者单独标注。

## 一句话结论

Feed 是 Muse 五个标签页（Chat、Feed、Ideas、Goals、Library）之一，
它是「你的 Agent 按一份你可编辑的 brief、按系统排期、为你一个人新写短帖」的阅读面
它不聚合、不订阅外部来源，每帖全新撰写；你能改 brief、能对每帖反应、讨论、删除、重排，
你关不掉、也调不了生成节奏。
官方对 Feed 的专属表述只有设计负责人 Alex Cornell 在 2026-09-08 发布走查里的一段；其余机制细节主要来自一份被用户复现公开的内部文档 feed.md，证据等级必须分开看。

## 一、产品经理的设计意图

### 1.1 唯一的 Feed 专属官方表述：Cornell 发布走查【一手转引】2026-09-08

Muse 首席设计师 Alex Cornell 在 2026-09-08 的官方发布走查里这样介绍 Feed（英文原话）:"The next tab is the feed. And this is where Muse will find content for you that it thinks you'll find interesting. And you can help define what that is using the prompt in the top of the screen. And you can be very specific. So if you want to see finance news in the morning and nonfiction book recommendations in the evening, you can do that. Each one of these posts will be written just for you."³

- **定义**：Feed 是 Muse 为你找它认为你会感兴趣的内容的地方；
- **控制点**：用屏幕顶部的 prompt 定义要看什么，可以非常具体；
- **例子**：早上看财经新闻、晚上看非虚构书单；
- **关键句**：每一帖都是「只为你写的」（written just for you）。

同一走查把整个 App 框为 "your personal agent who's always working for you"（一个始终在后台为你工作的个人 Agent）；Feed 是这份后台工作的阅读面，与 Ideas（基于对话的主动建议）、Goals 分工不同。³

### 1.2 Cornell：Feed 是「设计好的原生面」，还不是全生成式 UI【一手转引】2026-10-12

2026-10-12，Cornell 在播客 How I AI 上说：Feed 可以用 prompt 按不同兴趣定制，它是「一个由个性化驱动的、设计好的原生界面，还不是完全生成式的 UI」；更大的原则是 Muse 个性化的是稳定的界面组件，而不是为每个用户重建界面——这样 AI 显得个人化，又不让界面变得不可预测。⁴

### 1.3 Cornell：标签栏的框架作用【一手转引】（原帖日期未确认）

Cornell 在 X 上写过标签栏的设计理由（镜像未显示日期，确切发帖日未确认）：

- **起源**：标签栏是最初原型里最早的东西之一，最初的 App 就是三个标签（feed、chat、library）——Feed 在最早的原型里；
- **核心收益是 framing（框架）**：Agent 能做的远比人们意识到的多，标签栏把这些能力面露出来，让人在概念上和物理上都够得着；
- **范围**：该组帖子里他逐个讲了 Ideas 与 Goals，没有给 Feed 单独的理由。⁵

### 1.4 Sarantakos：主动性原则，但未提 Feed【官方】2026-09

产品负责人 Mona Sarantakos 与 Christine Awad 合著的设计长文《How We Designed Muse》（2026-09）是 Feed 所处的主动性框架的出处，但全文没有点名 Feed 标签：

- **宗旨**：Muse 系统提示词的第一句是「让用户的生活变得更好」；²
- **主动性门槛**：「Muse 也是主动的……主动消息的门槛必须很高，必须真正有帮助、值得打扰」；可以关小、关大——指的是主动聊天消息，不是 Feed 生成；Feed 的内部口径恰恰是无关闭开关，两者不能混；²
- **Ideas 的口径**：长文说 Ideas 基于用户的目标、模式与对话中学到的东西生成——那是 Ideas，不是 Feed。²

她在 Lenny's Podcast（2026-11-15）讲过一个最接近 Feed 的源头轶事：2026-01 下旬（月份内具体日期未确认），她周末用 OpenClaw 在树莓派上搭了一个设置，周一它自动从学校通讯、门户、邮箱和日历里拼出一份没人要求的 digest，她称之为 magical。这是「主动简报」的灵感来源，不是 Feed 的官方起源表述；该访谈未见 Feed 专段。⁶

### 1.5 Zuckerberg 与 Newsroom：只有整体定调，无 Feed 专论【官方】2026-09-08

- **Newsroom 发布文**（2026-09-08 发布，2026-12-18 修订）：Muse 是「一个安全、私密的个人 AI agent，主动帮人达成目标、提出想法」，「记得对一个人重要的事，能不经提示地给出建议、处理只提过一次的细节」；检索到的正文未描述 Feed。¹
- **Zuckerberg 发布帖/短视频**（2026-09-08）：个人 Agent「理解你的目标、24/7 为你工作」，是通往 personal superintelligence 的起点；未见 Feed 专属表述。⁸

### 1.6 Alexandr Wang：个人超级智能框架，无 Feed 专属表述【一手转引】2026-10-11

2026-10-11，Alexandr Wang 在 Founders 与 David Senra 对谈：Muse 的赌注是个人（而非编码）Agent，事务分「不得不做」（have to do）与「想做」（want to do：兴趣、朋友、家人）两类，根子在 Zuckerberg 2025 年夏的「Personal Superintelligence」信。未找到 Wang 关于 Feed 的任何专属表述。⁷

### 1.7 「personal newspaper」不是官方口号

- **流传面**：「个人报纸 / 个人杂志」的说法遍布二手指南与 Muse 自述的转述——如 2026-09 的非官方用户指南写「Feed: a personal newspaper Muse writes for you about topics you choose」¹⁷，2026-12-24 的 HNEST 指南称其为 "personal magazine"¹⁶；
- **核查结果**：未找到任何 Meta 发布页或帮助页用 "personal newspaper" 形容 Feed；
- **结论**：「personal newspaper」是转述修辞，不是核实过的官方口号，引用时按转引处理。

## 二、希望用户的操作方式

### 2.1 它是什么：多来源定义

- **Instagram for Creators 官方口径**（2026-09-08，经 The Sidenote 转引）：Feed 是「基于这个人与 Muse 的对话、目标和给 Muse 的指引的个性化 feed」。¹²
- **Korea Times**（2026-12-10，实测报道）：「一个提供用户兴趣个性化更新的 Feed 标签」。⁹
- **TechPP 界面指南**（对应 Muse v20.0.0，2026-12 更新）：「Muse 基于你的兴趣和对话为你写的短帖，组成的个人 feed」。¹⁰
- **CybeautyOne**（2026-12-11，截图实测）：「Feed 是 Muse 为你写的新闻 feed，跑在一份可编辑的 prompt 上；默认要求是 'a feed about my interests'，改写它，它就变成一份每日简报」。¹¹
- **归档 Muse 文档 muse.md**（内部口径·归档）：「Feed：你按排期版本（scheduled editions）为用户写的短编辑帖」。¹⁴

### 2.2 brief：顶部的一份可编辑 prompt

- **位置**：Feed 顶部有 prompt 编辑器——移动端在 Feed 设置里（可显示/隐藏），Web 端在页面头部，全新 feed 则是初始 prompt 卡；¹⁰ ¹³
- **只影响未来帖**：任何改动只适用于未来帖子，已发布的帖子不会自己改写；¹⁰ ¹³
- **改动即起新帖**：编辑真的改变了文本，保存后立刻起一篇新帖，就绪后追加到 feed 顶部；原样重存，不起任何新帖；¹³ ¹⁶
- **聊天里也能改**：在聊天里用平话指挥即可，内部口径给的例子是 "less crypto, more F1"；¹³
- **Generate 入口**：Web 上全新 feed 的 prompt 卡带 Edit 对话框和 Generate 按钮；brief 已改过的空 feed 显示 "Generate now"；一旦已有帖子，就不再有按钮；也可以在聊天里让 Muse 重新生成、或写一篇指定的帖。¹³

### 2.3 逐帖操作

- **Love / Like（点赞）**：告诉 Muse 你喜欢这帖，它会多写这一类；¹⁰ ¹³
- **Discuss**：打开一个携带这帖的聊天——是私聊消息，不是公开评论串；¹³
- **Let's Do It**：让 Muse 按这帖建议的去做；¹⁰
- **Why I created this（Post Info）**：Muse 解释为什么写这帖，只在带此项的帖子上出现；¹⁰ ¹³
- **Delete**：把这帖从你的 feed 里删掉；¹⁰ ¹³
- **重排**：可以调整帖子的顺序，排法如何留存见 3.5；¹³ ¹⁶
- **搜索**：过去的帖子可由 Agent 搜索；Web 的 feed 头部没有搜索框。¹³

### 2.4 Getting started：新读者的固定入门帖组【内部口径·用户复现，归档文档佐证】

- **内容**：全新读者的 feed 打开先是一组固定默认帖，介绍 App 本身——brief、Ideas、Goals、Library 标签、side chats、avatar；¹³ ¹⁴
- **出厂而非现写**：这组帖随构建版本出厂，不是为这个读者现写的；
- **不取任何来源**：不搜网、不用社交平台，尤其不用邮箱、日历或任何已连接账号的数据；
- **口吻与识别**：以 Muse 的口吻写，邀请读者「ask me about any of it」；以 kicker 与 category 均为 `Getting started` 识别；
- **只播种一次**：每台机器只播种一次、永不改写——读者删掉一篇，就保持删除；
- **可当普通帖操作**：可以反应、讨论、重排、删除；
- **Agent 纪律**：不得声称或编造这些帖背后的研究。¹³ ¹⁴

### 2.5 限制与开关

- **没有关闭开关**【内部口径·用户复现】：没有任何 App 开关能关停或开启 Feed 生成；若生成被远程停用，用户侧也没有重新打开的控制；能做的只有改窄或缩小 brief 的覆盖、删掉已有帖、或者干脆忽略这个标签；生成暂停期间，已有帖仍可读、可搜。¹³ ¹⁵ ¹⁶
- **新帖静默到达**：新帖安静地出现在 Feed 标签里，没有推送通知，也没有聊天消息宣布。¹³
- **无官方 Help Center 页**：2026-12-29 检索未找到 Muse 官方帮助中心关于 Feed 的页面；App 内有 Help Centre 入口，但没有可经公开搜索取得的 Feed 控制/限制说明文。本节的限制口径因此来自内部口径复现与实测指南，不是官方帮助页。

## 三、生成机制与数据面

本节机制细节主要来自 feed.md（内部口径·用户复现），来源性质与证据等级见第四节。

### 3.1 一篇帖子可以取的四类来源【内部口径·用户复现】

- **实时网络**：真实搜索与页面阅读；
- **社交平台**；
- **用户已连接的服务**：如邮箱、日历、金融、健康类 App；
- **用户自身上下文**：brief、profile 与 memory、正在进行的 goals、过去的帖子（用于避免重复）。

帖子引用链接必须原样照研究时浮现的链接给出，禁止编造 URL。Getting started 帖是例外：四类来源都不取（见 2.4）。¹³

### 3.2 不是聚合器：每帖全新撰写

- **不聚合**：Feed 不是聚合器——不摄入、不转载外部来源，没有任何办法把某个站点、RSS 或来源清单订阅进来；¹³
- **全新撰写**：每篇生成的帖子都是新写的；研究是输入，帖子是新写作，附实际浮现过的链接引用；作者就是 Agent 本人，由 brief 引导。¹³ ¹⁵

### 3.3 taste summary：品味学习不读聊天记录原文

- **不读原文**：写 Feed 的一方不直接读聊天记录，它读的是一份 taste summary（品味摘要）；¹³
- **摘要的来源**：
  - 用户对帖子的反应（如 Love）；
  - 用户在 Discuss 这帖时说的话；
  - 用户最近与 Muse 的主会话对话；
- **读过不算数**：仅仅读过一篇帖子，不是品味证据；
- **边界**：摘要只从主会话构建（不含 side chats），其内容不与其他读者共享，帖子也永不把摘要引为来源；
- **间接通道**：聊天还通过 memory 与 brief 间接影响帖子。¹³ ¹⁶

### 3.4 排期：系统控制，用户不可调

- **系统排期**：后台进程按系统控制的排期生成帖子，不是用户、也不是 Agent 能定的；¹³
- **不可调**：用户不能加速、不能自设排期；feed 的 prompt 只决定下一次生成写什么；¹⁵
- **活跃度只影响频率**：用户聊天和阅读的多少，只影响写帖的频率——活跃读者得到更多帖子；¹³
- **按需路径是异步的**：应要求重新生成（feed.regenerate）、指定写一篇（feed.unit_create）、Web 的 Generate 按钮（仅新/空 feed）——请求立即返回，帖子稍后完成，没有宣布；¹³ ¹⁵
- **下次时间只是估计**：feed.status 给出的下次生成时间是估计，不是承诺；¹⁵
- **互动不改排期**：与 Feed 互动可以促发新帖，但不是按需触发，也不改变排期。¹³

### 3.5 排序

- **按日、最新在前**：帖子按天展示，每天内最新在前；¹³
- **用户重排留存**：用户重排某一天后，其排法停在那天的顶部，之后发布的新帖排在其下；¹³
- **编号即所见**：feed.unit_list 的编号顺序，就是用户上次看到的顺序。¹³

### 3.6 数据面：Agent 侧的工具口【内部口径·用户复现，能力总览佐证】

- **brief 读/改**：feed.prompt_get / feed.prompt_update；
- **单帖增改删与重排**：feed.unit_*；
- **过去帖子搜索**：feed.search；
- **状态与下次生成估计**：feed.status；
- **重新生成**：feed.regenerate；
- **idea 型单元**：多一个 idea-build 动作；Discuss 是携带帖子的私聊，不是公开串。¹³ ¹⁵

### 3.7 远程停用

- **口径预设**：内部口径写明了「生成被远程停用」的情形——即 Meta 侧可以暂停生成，用户侧没有重新开启的控制；¹³
- **公开记录**：未找到任何公开宣布过的此类暂停。

## 四、证据分级与未确认项

### 4.1 证据分级

- **第一级·官方**：Meta Newsroom 发布文¹、《How We Designed Muse》²、Zuckerberg 发布⁸——但三者都没有 Feed 专属描述；
- **第二级·一手转引**：Cornell 发布走查³（唯一的 Feed 专属官方表述，经转引获得）、How I AI 访谈摘要⁴、Lenny's Podcast⁶、Wang 对谈摘要⁷；
- **第三级·实测**：TechPP 界面指南¹⁰、CybeautyOne 截图实测¹¹、Korea Times⁹——与内部口径在操作层面互相吻合；
- **第四级·内部口径·用户复现**：feed.md 全文复现¹³——本文第三节与 2.4、2.5 的主要来源，性质见 4.2；
- **第五级·归档佐证**：GitHub 归档的 Muse 文档（muse.md、client-surfaces.md）¹⁴，与源自同一批文档的能力总览¹⁵，部分佐证 feed.md。

### 4.2 feed.md 的来源性质（必须显性标注）

- **它是什么**：feed.md 是 Muse 的 Agent 面向文档（内部口径），不是 Meta 面向公众发布的帮助文档；
- **它如何公开**：一位用户于 2026-12-25 在 Medium 全文复现，机制细节由此进入公共领域；¹³
- **部分被佐证**：GitHub 上归档的 Muse `~/docs/`（muse.md、client-surfaces.md）引用并概述了它¹⁴；一份 2026-10-03 的能力总览源自同一批共 29 份文档¹⁵；
- **Meta 未发布**：在检索到的来源里，Meta 本身没有发布过 feed.md；
- **引用口径**：第三节等机制细节应表述为「内部文档原文如此写」，不能表述为「Meta 官方确认」；该复现是否为 2026-12-29 的现行版本，未确认。

### 4.3 冲突项

- **「排期由你控制」**：少数二手指南称 Feed 按用户控制的排期发帖（如 Medium、BitDoze 的解说），与内部口径（排期系统控制）及能力总览直接冲突，判为未证实、很可能错误，不采信；
- **「排序优先临近截止/未看条目」**：二手指南有此说，内部口径原文无此内容，未确认。

### 4.4 未确认项清单

- **官方 Help Center 的 Feed 页**：2026-12-29 未检索到；若存在于 App 内帮助中心，未能经公开搜索取得；
- **Mona Sarantakos 的 Feed 专属表述**：未找到（设计长文未点名 Feed）；
- **Alexandr Wang 的 Feed 专属表述**：未找到；
- **Zuckerberg 的 Feed 专属表述**：未找到；
- **生成间隔/频率**：内部口径未给固定间隔，每小时、每天之说均未确认；
- **生成成本/token**：内部口径未给数字，未确认；
- **Cornell 标签栏 X 帖的日期**：镜像未显示，未确认；
- **feed.md 复现的现行性**：是否为 2026-12-29 现行版本，未确认；
- **Instagram for Creators 的 Feed 定义原文**：经 The Sidenote 转引获得，未直读原页。

## 五、学术逆向：先留存，后渐隐

- **记录日期**：2026-12-29（班迪提出并定口径）；
- **状态**：留存，未启动；优先级低，不急着做；
- **做法**：
  - 用其他 Agent 对 Muse 等 AI Native 软件做简单的学术逆向——反逆向学习，分析其本地实现的做法；
  - 再加上工程模块层面的理解，把实现做法拆到模块一级看清；
- **留存方式**：先在文档里留下来，后面慢慢隐藏；
- **定位**：理解与掌握，不是公开展示；
- **目的**：
  - 加深对 AI Native 软件架构的掌握；
  - 为未来做 FDE 做准备。

## 六、时间线索引（供速读与 Agent 抽取）

- **2026-01 下旬**：Sarantakos 周末用 OpenClaw 在树莓派上搭出自动 digest（日期为其 2026-11-15 访谈转述，月份内具体日未确认）——主动简报的灵感源头。
- **2026-09**：Sarantakos 与 Awad 发表《How We Designed Muse》——主动性原则，未提 Feed。
- **2026-09-08**：Muse 发布（Newsroom）；同日 Cornell 发布走查给出唯一的 Feed 专属官方表述；同日 Zuckerberg 发布帖；同日 Instagram for Creators 给出 Feed 定义（经转引）。
- **2026-10-03**：能力总览（源自 Muse 文档）成文，含 Feed 的 CAN'T 清单。
- **2026-10-11**：Wang 与 David Senra 对谈（Founders）——个人超级智能框架，无 Feed 表述。
- **2026-10-12**：Cornell 上 How I AI——Feed 是设计原生面、非全生成式 UI。
- **2026-11-15**：Sarantakos 上 Lenny's Podcast——digest 轶事与目标框架，无 Feed 专段。
- **2026-12-10**：Korea Times 报道 Muse 进入韩国市场，述及 Feed 标签。
- **2026-12-11**：CybeautyOne 发布带截图的创作者指南（截图日期）。
- **2026-12-18**：Newsroom 发布文修订（页面修改时间）。
- **2026-12-24**：HNEST Feed 指南发布（2026-12-28 更新）。
- **2026-12-25**：用户在 Medium 全文复现 feed.md——机制细节进入公共领域。

## 七、主要来源

1. Meta Newsroom, Introducing Muse, 2026-09-08（2026-12-18 修订）— https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ 【官方·直接引述】
2. Sarantakos & Awad, How We Designed Muse, 2026-09（原发 muse.ai/blog，此为镜像）— https://introducing-muse.com/ 【官方·直接引述】
3. Alex Cornell 发布走查，2026-09-08 — 转引：LinkedIn 转载走查文字稿 https://www.linkedin.com/posts/aiengineformarketers_meta-has-launched-muse-a-personal-ai-agent-activity-7503365608416104448-PU0s ；带时间戳的走查说明（Feed 在 01:09，页面时间 2026-09-29）https://postcutoff.com/v/meta-muse-full-tour/ 【一手转引】
4. Alex Cornell, How I AI 访谈，2026-10-12 — 转引摘要：https://podwire.ai/podcasts/how-i-ai/how-meta-designed-muse-an-ai-agent-people-actually-want-to-talk-to-alex-cornell-6cd09b6f ；https://www.soundcast.cc/shows/how-i-ai/how-meta-designed-muse-an-ai-agent-people-actually-want-to-talk-to-alex-cornell-design-director 【一手转引】
5. Alex Cornell X 帖（标签栏），镜像未显示日期 — https://xitter.gq/alexcornell 【一手转引】
6. Mona Sarantakos, Lenny's Podcast, 2026-11-15 — 转引：https://podcasts.opennash.com/shows/lenny-s-podcast/metas-muse-how-we-launched-the-most-successful-consumer-product-this-year-mona-s-32e038/ ；节目页 https://www.lennysnewsletter.com/p/metas-muse-how-we-launched-the-most 【一手转引】
7. Alexandr Wang, Founders（David Senra）, 2026-10-11 — 转引摘要：https://atlas.haoli-agi.com/talks/2026-10-senra-alexandr-wang/ 【一手转引】
8. Mark Zuckerberg 发布帖/短视频，2026-09-08 — https://www.facebook.com/reel/2281597032594351/ ；https://www.instagram.com/reel/DdCYVC5Bjca/ 【官方】
9. Korea Times, Meta's Muse enters Korea as AI agent race heats up, 2026-12-10 — https://www.koreatimes.co.kr/business/tech-science/20261210/metas-muse-enters-korea-as-ai-agent-race-heats-up 【实测报道】
10. TechPP, Muse 图标与符号指南（Muse v20.0.0），2026-12 更新（日期取自页面时间）— https://techpp.app/explained/muse-icons-symbols 【实测】
11. CybeautyOne, Meta Muse Agent for Creators, 2026-12-11（截图日期）— https://cybeautyone.com/articles/meta-muse-agent-for-creators/ 【实测】
12. The Sidenote（转引 Instagram for Creators 2026-09-08 的 Feed 定义）— https://www.thesidenote.in/blog/muse-ai-agent-everything-we-know-about-metas-new-personal-ai-agent 【转引】
13. feed.md 全文复现：Myuchan's Owner, Muse's Feed, Explained, Medium, 2026-12-25 — https://medium.com/@myuchan_owner/muses-feed-explained-6e81a67cb6c6 【内部口径·用户复现】
14. GitHub 归档的 Muse 文档（muse.md、client-surfaces.md）— https://github.com/win4r/MuseAI-Skills/blob/main/home/hatch/docs/muse.md ；https://github.com/win4r/MuseAI-Skills/blob/main/home/hatch/docs/client-surfaces.md 【内部口径·归档佐证】
15. Muse 能力总览（源自 Muse 29 份文档），2026-10-03 — https://docs.muse-dev.online/capabilities.html 【内部口径·转引】
16. HNEST, Muse Feed 指南，2026-12-24 发布、2026-12-28 更新 — https://hnest.jp/blog/en/posts/muse-feed-guide/ 【二手指南】
17. Brenda's Unofficial Muse User Guide, 2026-09 — https://cdn.beacons.ai/user_content/drABCBAQxsQuT8n5ZLEqT8GBXGm2/store_files/2077d5bc-ab5b-424a-8cec-65354aa460ec__a29a5f57-bf9c-47d8-93bf-4e817b023c90.pdf?t=1790791951268 【未证实·非官方指南】

研究口径：本篇事实均来自 2026-12-29 读取的公开来源（见上），未在登录状态的 Muse 账号内实测；内部口径部分以 feed.md 复现文本为准.
