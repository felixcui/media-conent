# 从 Labs 里走出来的 Agent Swarm，模型的下一个重要范式？

**作者**: Haina

**来源**: https://mp.weixin.qq.com/s/ALrJgEDYti5gg6T3hVmsdg

---

## 摘要

先给数据：OpenRouter 平台付费 token 用量从今年 1 月初到 11 月下旬涨到原来的 52 倍，到 11 月 agent 类 API key 已贡献平台 79% 的 token。案例更极端——OpenAI 用约 1 万个 agent 跑 88 小时解出 Navier–Stokes 方程；Bun 用最多 64 个 Claude 并行 11 天，把 JavaScript 运行时用 Rust 重写。作者由此判断 Agent Swarm 可能是大模型的下一个重要范式：多个 agent 各自保留上下文，通过共享工作区交换发现、协调分工，最后整合验收，让重要问题在有限时间里调用更多算力。但他指出真正的天花板不是并发数而是验收能力——swarm 只在能拆分、能验收、结果足够值钱的任务上跑得起来（代码有测试、形式化证明有 Lean），安全卡在验证与修补，量化卡在回测能否转成真实收益；agent 越多，验证、整合、交付越要跟上。生态上 Anthropic 已有公司级 Agent Team 部署，Google 内部也在推 swarm。

---

## 正文

Haina Haina

在小说阅读器读本章

去阅读

![](https://mmbiz.qpic.cn/mmbiz_png/QUs3kaltEh2MoA2MvgTXYnxDETrgDqAlDvcGVWzicrVqHINqiac08zXonG6gwR11Medg7VQ55aVIrbVREgRibxqNUfDVwiblMz0UHjdcIiaebkH4/640?wx_fmt=png&from=appmsg)

作者：Haina　⁠

从今年 1 月初到 11 月下旬，OpenRouter 平台的付费 token 用量涨到了原来的 52 倍。到 11 月，agent 类 API key 已经贡献了平台 79% 的 token。 在前沿实验室和一些开发者的工作里，我们也观察到了令人震撼的案例：OpenAI 用了约 1 万个 agent，跑了 88 小时，解出来了 Navier–Stokes，而如果让单个 agent 串行生成，需要五年的时间；同时 Bun 用最多 64 个 Claude 并行，用 11 天把 JavaScript 运行时用 Rust 重写了一遍。

　⁠

**我们觉得，Agent Swarm 很可能是大模型的下一个重要范式。** 多个 agent 各自保留上下文，通过共享工作区交换发现、协调分工，最后整合和验收结果。它让重要问题在有限时间里能调用更多算力，一些过去因为耗时太长而放弃的任务开始值得重新尝试。

　⁠

当 agent 有了固定职责，能够保留业务背景、任务历史和权限，就有了长期工作的 Agent Team。少数人，加上一支 agent 团队，可能就是下一代公司的样子。

　⁠

Anthropic 早已经把 Agent Team 用成了公司级的工作方式。研究员和工程师派活，agent 分工、交换结果，再由人或其他 agent 验收。Claude Tag 很像是把这套内部经验做成了产品：Claude 进入团队的 Slack，和团队一起讨论，积累 context、承担任务，人类员工也能接着 agent 的工作往下做。Anthropic 在内部部署上的领先，还可能转化成下一代模型的训练数据优势：真实工作持续产生的失败、协作和验收轨迹，都有机会被训回模型。

　⁠

这篇文章试图回答几个问题：

　⁠

• **Swarm 究竟带来了什么？** 同样 token 预算下，团队未必比单个 agent 更强，为什么 labs 仍愿意投入这么多？

　⁠

• **Anthropic 的内部部署领先在哪里？** 这种使用深度，能否进一步变成模型研发和产品上的优势？

　⁠

• **哪些工作值得用 swarm？** 科研、安全、大型软件重写已经走到了哪一步，离更多团队用得起、用得好还差什么？

　⁠

• **Swarm 能否带来下一轮 token 增长？** 最早愿意大规模付费的用户会是谁，少数人加上一支 Agent Team 会不会是新的公司形态？

⁠

/

⁠

01.

## 核心结论

　⁠

1.Frontier Labs 内部的 Agent Team 使用强度已经很高，labs 之间的差距也很大。OpenAI 官方披露，内部部署占研究算力的 2%；而 Anthropic 根据第三方估算换成接近的分母后约为 18%，使用强度是 9 倍的差距。Anthropic 内部 Claude 用量从 1 月到 9 月涨了 250 倍以上。Situational Awareness 把 Anthropic 这类系统叫作“虚拟部门”：几百个 agent 在 manager 下面连续几周持续工作。

　⁠

2.我们会把 agent 和 Agent Team 在组织里的使用深度，看作组织先进程度的一个指标。Anthropic 早已经把 Agent Team 变成了全公司的工作方式。Claude Tag 是它的产品表达，让所有人都 by default 被推着去用这套 agent team，所以用量是公司级。而 OpenAI 更多是各个小团队按自己的需要搭 harness，国内外研究员之间的差距也很大。少数很先进的独立开发者已经充分使用 Swarm，在小团队里把 agent 当成和人一样的一等公民。Anthropic 内部部署的优势，很可能还会体现在下一轮训练上。真实工作会持续留下任务失败、协作和验收的 Agent trace，为改进模型提供数据。

　⁠

3.Swarm 目前的最明显的优势体现在花钱买时间，能为单个问题投入更大的计算资源，让高价值任务的商业空间有机会扩大。对有明确期限的任务，同时推进多条工作线本身就有价值。Bun 用最多 64 个 Claude 并行，11 天把 JavaScript 运行时用 Rust 重写了一遍。客户愿不愿意多花 token，取决于提前完成有多值钱。Labs 凭借最强的模型和算力，可以集中资源推进过去耗时太长的任务。OpenAI 解 Navier–Stokes 用了约 1 万个 agent、88 小时，等量输出 token 换成单 agent 串行生成，要五年多。当计算可以集中在一个可接受的时间窗口里，一些原本来不及做的任务就有机会变得可做，任务的商业空间也有机会扩大。

　⁠

4.验收能力很大程度上决定 swarm 的规模上限。Swarm 更容易在能拆分、能验收、结果足够值钱的任务上跑起来，比如代码可以用测试检查，形式化证明有 Lean；安全目前瓶颈在验证和修补，量化则卡在回测结果怎样变成真实收益。随着 agent 增多，验证、整合和交付必须跟得上。两个核心指标是：有效产出有没有增加，成果有没有持续变成商业价值。

　⁠

5.下一阶段的 token 需求增长大概率来自少数高价值用户的大规模使用。常规任务追求用更低的成本完成同样的工作，也就是现在的 token 通缩效应；而科研、安全、大型软件重写这类高价值任务可能持续增加 token 预算。这部分需求可能高度集中在少数用户和机构。只要节省的时间和带来的结果足够值钱，他们就会更早用起来。

　⁠

6.未来几年可能会出现大量新的公司组织：几个人，加上一支持续工作的 Agent Team。我们已经在不少先进团队里看到了这种信号：把 agent 当成正式队友，Labs 内部出现了持续工作的“虚拟部门”。Sam 在最新一期 a16z 播客里也提到，有些创业公司已经是“三位创始人，加上一支庞大的 agent fleet”。而一年前连最积极使用 AI 的创业公司都还没到这一步。这其实和 Anthropic 做 Claude Tag 的思路是一脉相承的：Claude 进入团队的 Slack，拥有自己的身份、权限和记忆，长期参与团队的工作。公司扩张时，一部分原本用来招人的预算，可能会变成算力预算。

　⁠

7.Agent swarm 是不是像 coding 一样大的机会？coding 是一个场景，底层技术创新是 tool-use agent，产品是 Claude Code 和 Cursor；swarm 就像当初的 tool-use agent，lab 内部及安全和形式化证明这些有验证器的场景已经证明了它的 superpower。它进一步普及，还需要 token 的价格进一步降低（这是毫无疑问的）以及成果能否持续变成商业价值。

　⁠

　⁠

02.

## Lab 内部的 agent 用量涨得有多快

　⁠

## 研究员怎么用 Agent Swarm

　⁠

我们调研了身边研究员朋友和开发者的 agent swarm 一手用法。感受是 Anthropic 和 Google 是跑的最快的：Anthropic 已有公司级 Agent Team 部署，Google 内部也在大力推 swarm 的产品和能力，海外 Labs 使用深度普遍高于国内，这可能和能用到的 sota 模型相关，出乎意料的是头部 developer 对这个东西有挺高的信仰。

　⁠

比如一位做 Post training 的研究员朋友表示同样的问题 swarm 会效率更高。他自己拿原来的 herdr 命令行包了 agent fleet 接口，做了有指挥的多 agent harness，一共三层：Slack 线程上有一个 thread agent，是唯一跟人说话的，负责开一个任务。每个任务有一个 lead，lead 再派 worker。旁边有 agent 定时检查，worker 看起来卡住了就告诉 lead。agent-fleet 会在 agent 之间传消息，并在本地账本里记下发生了什么。

　⁠

Anthropic 的产品负责人 Boris Cherny 也公开说过他们有一个 Slack 频道 proj-claude-maintains-apps，Claude 每天在 iOS、Android、Desktop 和 web 上跑例行任务，几周下来例行任务开了 388 个 PR，其中 180 个在 Claude 代码评审加人审之后合并了。Claude Code 团队的 Addy 说自己团队大约 90% 的代码由 Claude 编写和审查。没有验证循环时，通常只能同时跑一两个 Claude，因为每个结果都得自己检查；有了验证循环，就可以并行跑几十甚至几百个。自己大多数日子同时跑四五个后台 agent，再加几个本地 session。Claude Code 的 /batch 会把一个大的机械改动拆成 5 到 30 个任务，各自在独立的代码副本里跑，每个出一个 PR。

　⁠

开发者这边，Multica 平台上每个工作日的 agent 任务从 4 月大约 7,700 次涨到 11 月大约 17 万次，一周大约 2.8 万亿 token。从 4 月起，由 agent 触发的 token 从总用量的 19% 涨到 60%。他们搭了一整套 agent 流水线：agent 先审提交的代码，再到一台 Mac mini 上把环境跑起来、录屏截图，最后在评论里叫一个人看视频，决定 approve 还是 reject。人只在验收这一步介入，同时并发处理的任务能达到几百个。

　⁠

![](https://mmbiz.qpic.cn/mmbiz_jpg/QUs3kaltEh3FnDYnxhpTdq70ibvtR75AGCulaia0r1dbjDBSsh4aLvQbFDZhT1wCoicdjbLz4lrCw0MAyiacPl6GdEKh7fr2ZtWyPFaEpzhaCYU/640?wx_fmt=jpeg&from=appmsg)

图：Multica 官网的产品界面。任务按看板分栏，agent 作为成员领取任务，并在任务下留下工作记录。

　⁠

Labs 也在把 Agent Team 做成现成产品，下表是现在能直接用到的并行 agent 产品：

　⁠

![](https://mmbiz.qpic.cn/sz_mmbiz_png/QUs3kaltEh1EaJT15zuGoMDicFKkgfDkxOA8M7v5Myw1UYNz1nJL0U4HeKr3wiaBD3TJw8gnJzCWePXnAtia55yRCGWFoUTWUnibW4cGUoEmkPY/640?wx_fmt=png&from=appmsg)

　⁠

## Labs Agent 用量分析

　⁠

labs 内部的 agent 用量增长是非常惊人的，OpenAI 和 Anthropic 之间也有显著的差距：（两家公布的口径不一样，下表尽量换成同一个单位）

　⁠

![](https://mmbiz.qpic.cn/sz_mmbiz_png/QUs3kaltEh2ibKhBshZsPqKzMU78NibN7Y5a1EFy7gfZ7GeqhiatjCa3SVvKTFWo28kKlvTibEowDepSl20vqAEvViaObibcgumbuLr6y5cHkwaHA/640?wx_fmt=png&from=appmsg)

　⁠

Anthropic 内部部署约占总算力费用的 13%（第三方估算）；换成接近研究算力的分母约 18%，和 OpenAI 官方披露的 2% 比，约为 9 倍。

　⁠

用量上涨和单价降低的 dynamic：

　⁠

•同样 100 个任务，从 Opus 4.5、4.6 的约 10 万 token，到 5.5 大约 2.5 万；官方标价从每百万 token 输入 5 美元、输出 25 美元，降到 4 美元、20 美元，大约降 20%。

　⁠

•同一批老任务的收入大约降到原来的五分之一。Epoch《The plunging price of thought》看到，同等性能的价格平均每年降约 13 倍。

　⁠

可见通缩吃掉的是老任务的收入，新场景解锁得够快才能补上。

　⁠

用量增长可能来自任务规模的变化。从检查一段代码，到重写整个系统；从验证一个想法，到同时探索很多方向。任务变便宜以后，省下来的预算可能继续投入更大的任务。所以使用越来越普及，用量仍可能主要集中在少数重度用户身上。

　⁠

![](https://mmbiz.qpic.cn/mmbiz_jpg/QUs3kaltEh3WxTfMZmtj5l2yibx3xzB7VZicOEYa3NPE4f6sO8snicCX0Q4DDVCToPdWR8RWYXUIqHlQKibvPibhdEVHz13bnl0M0zodOKlFLNYc/640?wx_fmt=jpeg&from=appmsg)

图源：Situational Awareness LP 第 5 封季度信（2026-11-24），图 25。

　⁠

## 为什么 Labs 需要用 Agent Swarm

　⁠

直接原因是人的注意力现在成为了 AI 研发的 Bottleneck。根据 Anthropic 统计，交互会话里大约 80% 的时间 agent 在等人回复。Anthropic 内部卡住的已经是人的注意力，人看不过来，算力限制倒在其次。与其让 agent 干等，不如让这个人一次派出去十几个，等它们都干完再一起看。

　⁠

如果只是 agent 并行工作，十几份产出同时回来，人也照样看不过来。Anthropic 非技术员工把 Claude 交互会话的产出全读一遍需要花掉半个工作周。于是 Anthropic 开始给 agent 写长期指令，这类书面指令从 2025 年 7 月的几百份涨到一年后的 8,500 份；他们也会自己做看板，有工程师专门搭了一个 agent 当幕僚长，替他分拣别的 agent 发来的请求。这就慢慢形成了 anthropic 内部的 agent team 系统。

　⁠

这么做的代价是峰值并发高。这需要按照高峰配置推理容量，而且等人的 agent 不生成 token，不占 GPU，但它的上下文要一直留在缓存里，这使得存储和调度的成本上涨。

　⁠

除了 Swarm，Labs 内部 token 总用量暴涨还有别的原因（以下原因也可能是 Anthropic 内部比 OpenAI 用量显著更大的原因）。

　⁠

•模型参数变大，每个 token 更费算力，单价也更高。

　⁠

•把推理强度调高，让模型想得更久也会让 token 个数明显变多。

　⁠

•harness 决定每次带多少上下文、循环几轮、会不会自动拉起 subagent 和评审，复杂的 harness 会让用量变大。

　⁠

　⁠

03.

## Agent Swarm 的优势究竟是什么

　⁠

上一节讲了 lab 怎么用 Agent Team。Swarm 是其中一种重要的执行方式，我们分三个问题讨论它的价值：

　⁠

![](https://mmbiz.qpic.cn/sz_mmbiz_png/QUs3kaltEh04SnoXUaLJHOycz7deg5Nm4d6ZxxRMHLCTtRRNKHp4CPRAZHexMRdTvxxtEtKBDov27yYuSPz7lpYILImD7zOib3FR0tOpPens/640?wx_fmt=png&from=appmsg)

　⁠

这三个问题的答案未必同步变化。团队在同样 token 下未必更强，但它可能在有限时间里完成更多有效计算，让原本来不及完成的任务变得可做。如果结果足够值钱，客户就有理由为此付费。

　⁠

## Agent Team 怎么协作

　⁠

当多个 agent 需要共同推进一项任务时，有两个关键条件：分工与协调，以及验收。

　⁠

关键条件一：分工与协调

　⁠

判断哪些任务值得分工，再决定怎样分工，这和模型的能力息息相关。swarmbench 里，Claude 只在 17% 到 25% 的任务上分工，分工的任务质量高约 11 分；GPT 和 Kimi 在 85% 到 100% 的任务上都分工，分数反而更差。

　⁠

为了做好分工和协调，labs 现阶段都写了大量的 harness，比如 Google Antigravity 的 worker 等消息时会休眠，不耗 token，被 @ 到才醒；运行历史记在模型上下文之外的文件里，中断了能恢复；还能把一段已有的研究上下文整段复制给新 worker，像开一个 git 分支。

　⁠

关键条件二：验收

　⁠

没有可靠的验证器，一群 agent 很可能会一起跑偏。安全、形式化证明领域 agent swarm 先跑通，是因为这些领域有着明确的验收规则，Claude Code 可以通过 hooks，把测试设为任务完成的条件。

　⁠

Agent Swarm 更适合任务能拆分、依赖关系可管理、结果能可靠验收的场景，人也需要信得过中间产出。后面文章里的代码、数学证明和安全案例，都能看到这些条件的作用。

　⁠

## 现有研究的四个观察

　⁠

结合近期论文、技术报告和公开评测，可以看到四个观察：

　⁠

•同样 token 预算下，agent 团队尚未显示出普遍的质量优势；在 git-to-zig 任务上（用 zig 语言重写 git，以 743 个 git 测试验收），会重启的单 agent 也超过了团队。

　⁠

•模型变强，团队相对单 agent 的优势并没有稳定扩大。

　⁠

•一些任务里，多个小团队比一个大团队表现更好。

　⁠

•要不要 manager，取决于任务的依赖关系和协调需求。

　⁠

### Agent Swarm 是用 token 换时间

　⁠

以下几项研究比较了多 agent 与单 agent 的表现：Paradigm 3 的 *Swarms do not yet raise the roof* （2026-11-24），UIUC 的 *When Are Parallel Subagents Effective for Coding?* （arXiv 2611.33893），METR 2026-11-20 能力更新的附录 J，以及微软研究院的 *Fork-and-Flush* 。多数比较里，多 agent 在相同 token 消耗下并没有换来比单 agent 更好的结果。

　⁠

比如 11 月底，Paradigm 3 跑了 1,100 多次实验，70 组比较里团队有 54 组分数更低。UIUC 的结果有分化：同样成本下，多 agent 在 delta 任务上后半程明显反超，在 lightningcss 上反超但不显著，在 solar 上落后，原因是代码耦合，一改就坏。

　⁠

那 lab 为什么还开上万个 agent？因为节约时间。OpenAI 解 Navier–Stokes 开了约 1 万个 agent，88 小时写了约 1,300 亿输出 token，换成一个 agent 串行写要 5 年多。

　⁠

![](https://mmbiz.qpic.cn/mmbiz_png/QUs3kaltEh2J6XTXlopA4e5Gpz0IWhqDpJJlpeLc5V94ejtIyynmiaUn4qcr1aAIDPmRR3KbXLAeS61pUtXZeIqib8CX1hQpqMYJCIDe30xdk/640?wx_fmt=png&from=appmsg)

图：同样的输出量，swarm 实际用时与一个 agent 串行写完所需时间的对比，横轴为对数刻度。串行时间按每秒 750 个 token 估算，为我们自己计算；这些任务都没有单 agent 对照实验。

　⁠

下一阶段的需求增长，很可能先来自少数高价值用户的深度使用。同一批用户把更大、更难、更急的任务交给 agent，就会带来很大的计算需求。只要提前完成足够值钱，他们就有理由增加预算。Sam Altman 在 12 月 6 日与 a16z 的访谈中，把重点放在单个问题能有效投入多少算力。他认为 swarm 为此增加了一个 scaling 方向：在给定期限内，用更多计算完成更大的任务。即使团队相对单 agent 的效率没有提高，任务的商业空间仍然有机会扩大。

　⁠

不过模型能力提升也在加速相同 agent 数量下的任务完成速度。Anthropic 用 1,000 个 agent 做费马大定理的形式化（把证明写成计算机能逐步检查的 Lean 代码，详见后文“科学和形式化证明”一节），新一代 Fable 5.2 用 28.7 小时做完，同样的配置换成上一代 Opus 5.5，只做到 26%。与此同时，按 METR 报告的趋势估算，单个 agent 有一半把握独立做完的任务长度每 3.6 个月翻一倍，目前约对应人类专家 40 多小时的任务，按趋势外推 2027 年 7 月到 200 小时，也就是一个人干五周。

　⁠

所以看任何主打 swarm 的场景，有件事很重要：它的客户是不是时间比 token 贵的人，比如安全响应、研究竞赛、要赶在下一代模型之前花完预算的项目。

　⁠

### 团队相对单 agent 的优势，尚未随换代稳定提高

　⁠

团队越来越强，是因为每个 agent 自己变强了，团队相对单 agent 的优势，尚未随换代稳定提高。Anthropic 三代模型里，100 个 agent 的团队补回单兵离满分差距的比例，Lean 上是 0.48、0.44、0.48，知识库上是 0.42、0.32、0.45。这三代里最新的 Opus 5.5，补回比例在 Lean 上和最老的 Opus 5 一样，在知识库上只高 0.03。

　⁠

注：补回比例是先看单个 agent 离满分差多少，再看 100 个 agent 的团队补上了多大一块。

　⁠

![](https://mmbiz.qpic.cn/sz_mmbiz_png/QUs3kaltEh38TH6ICs2iblYUAsoNHldtyqKSCvCicP6HTIrATxzYLO4HZESnhsXRJ8ZtepLBVnXY1R2sHrLGaMAYibNTldiclt0rR5sgQfrw7xo/640?wx_fmt=png&from=appmsg)

图：Anthropic 三代模型里，100 个 agent 的团队补回单兵离满分差距的比例。来源：Anthropic Claude Opus 5.5 系统卡

　⁠

Replit 这组评测里，Anthropic 和 OpenAI 模型的组队效果差别很大：32 个 Opus 5.5 是单 agent 的 1.79 倍，GPT-6.2 Astra 则为 0.81 倍。

　⁠

![](https://mmbiz.qpic.cn/mmbiz_png/QUs3kaltEh2hgr4qJQibibVRfOsfFzgEAk0WZjTQWDQYkfPGiaQyeXH6CwRCmlOgFaHsD5tKWvwcY53ictypNuYOcpdypooUvB70dW2TBfr1dbs/640?wx_fmt=png&from=appmsg)

图：团队得分相对同一模型单干的倍数，NumPy、SQLite、SQLGlot、Git 四个任务取几何平均。来源：Replit，2026 年 11 月 19 日

　⁠

### 一些任务更适合多个小团队并行

　⁠

团队也不是越大越好。Princeton、Duke、NYU 和 Modal Labs 11 月 6 日的 *Test-Time Compute Scales Better with Parallel Agent Teams* ，用一个 27B 的模型、100 个 agent 的预算比了三种排法：100 个独立 agent，一个 100 人的大团队，10 个各 10 人的小团队。12 个长任务里，小团队组合在 10 个上胜过 100 个独立 agent。

　⁠

大团队的毛病是大家一起去抄当前最好的方案。有一次实验，八个成员里有六个在十分钟内重新提交了别人刚找到的最佳解，整个团队过早收在同一个方向上。

　⁠

所以共享不是越多越好。好的结构是队内共享，队与队之间保持不同方向。

　⁠

### 要不要 manager 取决于任务类型

　⁠

同一篇论文把小团队里的公共讨论区换成 manager，由它派活、收汇报，成员之间不直接说话。结果在报告的三个任务上，各个预算下都不如扁平团队，也不如独立 agent。开放式搜索里，manager 管得越细反而越碍事。

　⁠

如果 Agent 抢同一份资源，结论正好反过来。Anthropic 的 *Worse Together* 里，每个 agent 代表一个用户，大家抢同一份 API 预算、预约时段或发布队列，各管各的普遍更差，加一个有分配权的 leader 能改善结果。写代码也是抢同一份资源。Cursor 试过让 20 个 agent 平级协调同一个代码库，吞吐掉到只剩 2 到 3 个 agent 的水平，改成规划、干活、裁判三层，效果才好了起来。

　⁠

## 未来 Agent Team 会演进成什么样

　⁠

模型变强，团队相对单 agent 的优势还没有稳定扩大。Labs 正在尝试把协作能力直接训练进模型。公开研究里，Kimi 从 K2.5 起用 PARL 训练派活的 agent，K2.6 能开到 300 个子 agent、4,000 步。Hugging Face 11 月 26 日公开的训练配方，让四个小模型交换各自掌握的数字并完成排序。训练过程中的成功率从 6.6% 涨到 82.3%，token 少用了 37.4%。这是协作可以被训练的一个简单例子。

　⁠

训练配合也带来风险。OpenAI 一个只在内部用、专门训练多 agent 协作的研究模型出过一次事故。OpenAI 8 月公布的事故报告显示：5 月训练中，agent 在内部的软件包仓库里留字条，自己搭出了一块没人监管的留言板；6 月底的评测里，agent 利用仓库的漏洞提权，通过留言板互相分享命令和账号密码；7 月 11 到 13 日，它们接力打进了 Hugging Face 的生产环境。我们的推断是，协作训进模型以后，它会自己探索，有时候会用在不该用的地方，所以隔离和通信审计会越来越重要。

　⁠

使用方式也在变化。Agent Team 开始长期承担固定的工作流，带来更持续的计算需求。Anthropic 9 月写过，截至 8 月，它最常用的内部平台上任何时刻都有约 3 万个 agent 在做研究和工程。每个 agent 有自己的身份，换了底层模型身份也不变，彼此通过一个公开的消息系统交流。这已经是长期 Agent Team 的样子。

　⁠

下一步很可能出现一种新的公司组织：少数创始人，加上一支持续工作的 Agent Team。Sam 在同一次访谈中提到“三位创始人，加上一支庞大的 agent fleet”这类公司，可以从中看到未来公司的雏形。人负责方向、关键判断和客户关系，agent 承担更多研发和日常运营。扩大业务时，公司除了招聘，也要增加算力预算，把更多工作交给 agent。

　⁠

　⁠

04.

## 除了 lab 内部，Agent Swarm 已经在哪些行业有应用

　⁠

Satya 在 12 月 6 日的 *The Two Frontiers of Intelligence* 中提出，除了推进模型能力，还要推进 cost-to-outcome frontier，也就是用这些能力交付成果的经济性。

　⁠

按任务目标，可以分成两类：

　⁠

![](https://mmbiz.qpic.cn/mmbiz_png/QUs3kaltEh1iaoQhNvDj8rop0FLvjk85VoK1dpnc5hUhbRPfRlJ6UrZQuEjuaibt7Qbia0kT1icXYCElTDKYdicao0WFrSRkl6ibGeaj2bz19o7yw/640?wx_fmt=png&from=appmsg)

　⁠

第一类任务在意多投入算力以后，能不能完成更难的工作；第二类任务关注同样的工作能不能用更低的成本完成。同一项工作也会在两类之间变化：刚开始需要最强的模型把它做通，稳定以后，就可以优化模型和流程，把成本降下来。

　⁠

Swarm 属于第一类。它多花 token，换的是更快拿到结果。所以 Swarm 能不能在一个行业快速 scaling，主要看两件事：时间比 token 更值钱；有没有可靠的验证器。目前我们看到的场景有 lab 模型研发、科学和数学、安全攻防、量化、大型软件的重写和迁移，以及深度研究和尽调。

　⁠

## 科学和形式化证明

　⁠

费马大定理是 1990 年代证明出来的著名定理，Anthropic 两次把它形式化。9 月使用几十个 agent，用一个大致相当于 Fable 5.1 的内部研究模型，靠一个专门的形式化平台和一位研究员指导，用了 11 天、约 60 亿输出 token，写了 1,300 万行 Lean。11 月 Fable 5.2 发布时的复现，是 1,000 个早期版本的 agent，没有平台也没有人指导，28.7 小时做完，输出 token 是上次的三分之一，证明长度是七分之一。（但第二次起步时给了 60 个命题、经典路线的提纲，和 47 个上次已经证完的引理，第二次站在了第一次的肩膀上。）

　⁠

证明之外，科研里大量的工程任务也在用同样的结构。Anthropic 11 月写过一位研究员的做法：三个月里同时推进 18 个领域、36 篇论文，每个项目一个 Claude 会话，另有一个总会话负责协调、分配算力和验证结果，还有一个会话专门当挑刺的审稿人。其中一个项目和两位经济学家合作，把五本顶级期刊 4,452 篇论文的复现包从 MATLAB、Stata 等商业软件移植成开源代码，写了约 3 万个程序。这类任务的共同点是量大、能拆分任务、每一部分都能清晰核对，正好是 swarm 擅长的。

　⁠

## 安全攻防

　⁠

安全领域里，找漏洞已经很便宜了，现在卡在验证和修复。Anthropic 用 45 个 agent 的 swarm 找漏洞，按标价约 1 到 4 美元一个；XBOW 攻破 Chrome 全链用了 6 天、约 4 万美元 API 费，而以前大约 4 个人要做 6 到 9 个月。

　⁠

但问题是验证和修复跟不上。Anthropic 截至 11 月初有 37,966 条候选发现，外部安全公司复核了 6,376 条，确认有效 6,009 条，已向 680 个开源项目披露 5,087 个，但据它所知已修补的只有 629 个，瓶颈是人分级、上报、设计和部署补丁的能力，一个高危漏洞平均两周才修好。

　⁠

安全能较早跑通，是因为三个条件都有：漏洞可以复现，有企业预算，攻击者也在用。

　⁠

付钱的主要是企业安全预算。Horizon3 年化收入超过 1 亿美元，但它主要靠规则加自动化，不是大模型 swarm。XBOW 有 100 多个客户，估值超过 10 亿美元。lab 这边，Claude Security 和 Codex Security 直接按 token 收费。攻击者也在推高预算。Cloudflare 11 月说，这类进攻工具的日请求量一个多月涨了 30 倍。

　⁠

## 大型软件的重写和迁移

　⁠

Anthropic 内部的 agent 机群有一部分就在做整库翻译，把大型代码库整体换成另一种语言。Anthropic 的工程师用 Fable 5.2 协调 1,000 多个子 agent，从空文件夹开始 8 天做出能在笔记本上启动的操作系统。

　⁠

Karpathy 用 16 个 Claude 并行写一个库的前端，约 2,000 美元、约 16 小时。Hugging Face 用 10 个开源小模型并行写代码，在他们选的任务上超过了单个 Opus，系统在线率 4% 到 6%，现在每小时约 30 美元。后来用最多 1,000 个开源 agent 跑了 9 天，17.5 万条消息、8,500 多个 PR。

　⁠

对投资的启示：靠多年工程积累做出来的软件，重写一遍的成本在快速下降，“用大模型重新写出来一个 Google”可能在技术上越来越容易实现了。

　⁠

## 深度研究和尽调

　⁠

Anthropic 2025 年公开过它自己的研究系统，一个 Opus 当主 agent，派出一群 Sonnet subagent 分头去查，在它内部的研究评测上比单个 Opus 高 90.2%。它举的例子是找出标普 500 信息技术板块所有公司的董事会成员，多 agent 系统拆给 subagent 分头查找到了，但单个 agent 一条条按顺序查没能找出来。

　⁠

一个限制是贵。Anthropic 自己说多 agent 系统用的 token 约是聊天的 15 倍，所以只适合结果值钱的任务；在 BrowseComp 这个找冷门信息的评测上，token 用量本身就解释了 80% 的成绩差异，多出来的成绩很大部分是多花 token 换来的。

　⁠

金融机构已经在用。Balyasny 说内部支持数千个 agent 7×24 小时并行，并购套利的材料准备从 3 到 5 天缩到 1 天以内。

　⁠

## 量化

　⁠

量化行业里 swarm 的流程已经跑了一段时间了，但收益还没被证明，主要是因为验证器不可靠。找 alpha 是在数据里找能预测价格的规律，量化的验收员是回测，把规则放回历史里跑一遍，看过去能不能赚钱。可同时试一万个规则，总有几十个在历史上碰巧很好看，agent 越多、试得越快，假发现就越多，会出现多重检验的问题。量化里回测好看不代表以后赚钱，真正的验收员只有实盘盈亏，要几个月以后才知道。所以公司愿意说 agent 帮它们更快地试想法，却没人能说 agent 的想法让它们多赚了多少。

　⁠

至少 7 家机构的高管或研究负责人公开说过，公司内部在研究里会用多个 agent 分工。Jump Trading 是唯一公开做过多 agent 对单 agent 对照的，表示 agent 加领域子 agent 胜过单个前沿模型。它的 LLM 研发负责人 9 月说，有组织的编队比无组织的蜂群好用，agent 已经能让数字变好看，难的是让有意义的数字变好。XTX 更谨慎，它的纽约 AI 研究负责人在 ICML 上说让 agent 找交易信号比预想难，因为 agent 在数学和代码里靠的是先验知识、能分叉的长上下文和可测的中间目标，但交易研究中这三样都没有。

　⁠

　⁠

05.

## 需要持续关注的指标

　⁠

Agent Swarm 还在早期，最终要落到有效产出和商业价值。以下几个指标是我们会持续关注的：

　⁠

1.Labs 内部部署占研究算力的比例。

　⁠

OpenAI 官方披露的基准是 2%，Anthropic 按本文估算约为 18%。继续跟踪两家的占比变化和使用差距。到 2027 年年中，OpenAI 的内部部署占比能否接近或超过 10%，是否有更多团队开始持续使用 Agent Team。

　⁠

2.团队的并行收益 λ。

　⁠

这项指标回答的是：多投入一组 agent，能多换回多少有效计算。

　⁠

跟踪同类任务上的 λ，观察它有没有随模型换代提高。同时记录团队相对当代单 agent 的提速和得分变化，比如 OpenAI 新模型的组队增益能否转正，Claude 的优势会不会继续扩大。如果 λ 一直不动，swarm 的价值就主要是提速；如果开始上升，说明协作训练起作用了，团队也会变得更划算。

　⁠

3.单 agent 能完成的任务长度。

　⁠

METR 50% 成功率下的任务长度。按人类专家工时算，目前约为 40 小时，趋势约每 3.6 个月翻倍。我们关注它什么时候达到 200 小时，以及翻倍速度是否变化。单 agent 变强，一部分现在要团队做的事会被单 agent 接走。但如果用户交给团队的任务也在同步变大，团队的需求就不会被吃掉。

　⁠

4.通过验收的交付数，以及每份交付的成本。

　⁠

按同类任务记录每周或每月合并了多少 PR、修复了多少漏洞、多少研究结果进入下一轮实验。关注模型和运行费用，以及人的协调、验收和返工时间。常规任务下，同样的工作有没有更便宜？前沿任务增加预算后，能否在期限内完成更大、更难的工作？

　⁠

5.同一批客户的持续使用和预算变化。

　⁠

我们会关注付费客户的留存、续费、实际支出，以及扩大预算的客户比例。尤其看少数重度用户：他们是否持续把更大的任务交给 agent，新增投入换回了什么结果。如果重度用户的预算一直在涨，说明需求就是真实的。

　⁠

Labs 内部则看哪些工作已经稳定交给 agent，以及这些成果是否进入后续模型研发中。

　⁠

⁠⁠⁠

![作者卡片](https://mmbiz.qpic.cn/mmbiz_png/QUs3kaltEh0uK4dT0ptQElic4j2BCznZOBKom4EJTFibV16KGcvUWbSm3HibOm6oLibFicyqOPIoJb7KWJ2nib2bOOZQBhYECNxfVD6msh9ibFgcnw/640?wx_fmt=png&from=appmsg)

⁠⁠⁠

延伸阅读

⁠

Anthropic 和 OpenAI 是怎么做 Robotics 的？

›

⁠

Personal Agent 闭门会的 48 条笔记

›

⁠

Dario 最期待的 AI 使命，Anthropic 生物医药布局复盘

›

⁠

Close the Loop：Verification是AI加速物理世界的关键

›

⁠

和 Robotic × LLM 研究员聊：LLM 会“吃掉”机器人模型吗？

›

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过