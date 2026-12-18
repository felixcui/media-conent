# JEV决策模型落地TencentDB Agent实践：从凌晨三点告警说起

**作者**: 谢宇

**来源**: https://mp.weixin.qq.com/s/ZQbXpd9s-fVH8eLABadgUQ

---

## 摘要

腾讯云谢宇的落地复盘：TencentDB Agent 进客户生产环境后像「聪明实习生」——每条告警都全力诊断，交出一份结构完整但已经不需要的报告。根因是它只有「系统二」：分钟级轮询加全上下文推理，单次调用 20K–100K token、一次诊断 10–100 轮模型调用，而一个正常实例的告警频率以周乃至月计，绝大部分 token 都在空转；降频又会漏报。两条解法：① Harness 渐进式披露，把问题收敛到「命中场景 + 执行层约束」，路由用的 SKILL 压到几百字符；跨场景和随机取数交给 tencentdb-common-api 统一入口（此前一次 API 访问要重试几次到几十次）。② JEV 当「系统一」：不生成自然语言，只回答调用方预先声明的类型化问题（要不要管、风险等级、是否单点毛刺），一次调用返回概率——示例 0.87 该管、2.05 偏急、0.12 非毛刺，超过阈值才唤醒 Agent 做深度诊断。效果：token 成本降数以千倍，判断速度到压秒级，平均诊断时间压到 100 秒左右，客户开始愿意付费。

---

## 正文

谢宇 谢宇

在小说阅读器读本章

去阅读

关注腾讯云开发者，一手技术干货提前解锁👇

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5cVljsZaTerseHo0b30q5ACI8PKQZDgtq7iaRpXwCrV8UnWMvP2gXatJwwmsic6wcF404wPNYIBa0PmibGC70MSZISib2VJoD3JRk/640?wx_fmt=png&from=appmsg)

凌晨三点，手机响了。不是紧急的故障，是一条指标告警——它每天要响几十次，绝大多数时候什么都不用做。 这样的夜晚，做过生产环境维护的人都不陌生。真正的问题从来不是告警太多，而是没有人能替你先回答一句：这条，到底要不要管。 今年我们把 TencentDB Agent 推到了客户的生产环境里，也把它推到了这些深夜的告警面前。它很能干，却常常像一个刚入职的聪明实习生：对每一条告警都全力以赴，最后交给客户一份结构完整、逻辑严密、而可能已经不需要的诊断报告。 这篇文章讲的是我们怎么让它学会「先判断，再动手」。一条路是 Harness——把「数据库问题」收敛成一个个能命中、也能被验证的场景，让它答得更准；另一条路是 JEV——在 Agent 动手之前做一次快而轻的判断，让它知道什么时候根本不必答。 中间有在今年客户实践中踩过的坑，有至今还没解决的问题，也有几个回头看仍然觉得有意思的瞬间。如果你也在维护生产环境，或者正打算把 Agent 推进某个垂类，这篇大概会有几段与你共鸣。

## 01

我们应该有共同的经历

**这条告警到底要不要管** ：晚上 10 点刚准备下班，突然来一堆问题告警；凌晨 3 点睡得正香，电话告警叫醒了我；客户收到了告警，请我们查一下原因。这些告警，有可能只是偶发性的毛刺，也有可能是持续的恶化或连续的偏高。例如CPU被打满，在关系型数据库中是属于较为异常的情况，而在向量数据库密集计算阶段属于正常现象。无论如何，我们都需要全程待命。类似的问题时间长了会让大家麻木，告警本身会变得名存实亡。在大厂通常有足够的资源去治理告警规模，不过很多客户未必能有这样的多的投入。

**这次变更怎么又出故障了** ：根据多年来的行业经验，生产环境绝大部分故障是变更引发的。所以大家会通过加强各阶段的全面测试验证、灰度、变更过程的细化、发布后自动化测试来达到目的，但依然无法完全规避一些隐藏问题。例如某些变更的 SQL 走的索引不太好，或者变更的 DDL 导致索引不太好；发布阶段通常选择业务低峰期（如夜间），大概率不会爆发问题；发布后的自动化测试通常也偏功能性，问题会被延迟到业务量上升时才爆发。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5uVfMicfC1c6v8FiblZuVtVamElRGfJoB6X5Pqg3Xwh2BCQhQ0MtYrBREKkib8uFG597ZdibRWStJMweNXJU7AEgm42dGudKbrl0U/640?wx_fmt=png&from=appmsg)

## 02

AI Agent时代的到来，一切有了新的变化

在非AI的时代，这里面很多事情我们靠大量的人力在硬抗，我们的客户何尝不是如此？

✅ 非AI时代面对上述问题，大家都会去根据问题现象，去分析可能的模块链路上下文（需要一定的经验），在止血的基础上，分析问题原因。可能会查文档，拉监控，分析历史势图，仔细思考和推导10分钟、20分钟乃至更久，最后给出一份结构完整、逻辑严密、但你可能已经不需要的诊断报告。

AI Agent 时代到来，数据库垂类的 TencentDB Agent（简称 DB Agent）也在今年应运而生。早期的DB Agent依赖于开源Agent（OpenClaw） + 大模型，客户需要主动发现问题并深度诊断根因时，需要通过配置定时任务轮询 + 数据库领域提示词/SKILL + 数据库工具集等方式组合起来完成。这个方法确实行得通：对客户来讲，用自然语言配置处理方式非常简单；Agent 自带的轮询任务，也实现轮询拉取监控指标数据，做综合风险和根因判断。但会面临一些比较大的问题：

**Agent 在持续不断做大考** ：如果 Agent 高频拉取监控数据来保证告警分析的及时性（如 1 分钟 1 次），即使近期没有任何异常，也需要 Agent 带着全部上下文和监控数据交给大模型深度分析（单次调用会有超过20K~100K的token），通常1次诊断需要拉取更多相关指标的历史数据，并进行多轮（10-100轮）次调用大模型，获得结果的“速度慢”且“成本极度昂贵”。

现实中，1 个正常实例不会频繁发生告警，其频率最少以周乃至月为单位。这将意味着在这种通用Agent的模式下工作，昂贵的token推理绝大部分还是无意义的“ **空转式大考** ”。

如果降低轮询的频率，又会导致真正出现问题时无法被及时发现。

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr58OcVSyogKibnqz3Ud2IPSWnmW1Uo5Qj7Ijmu1B2MZlUApIzgoSVJoW7EOnIrBTL99UwT9hMP3BaGACVywV7q0TXibsYQfWGCl8/640?wx_fmt=png&from=appmsg)

因此传统通用的 Agent + 大模型结构，在一些专业垂类问题上显得越来越力不从心。业界也有一些通用的优化Agent效果的手段，例如通过 Memory 记忆增强，对沟通过程“基础共识”、“原则基础”会越来越达成一致，模型本身的回答依旧是多样化发散为主，在“ **领域认知** ”层面并没有大的变化，因此它很难帮客户在垂类深度问题上做出“ **更准确的判断** ”。这就像传统的视觉模型应用到自动驾驶中，它可以帮助识别障碍物，但无法判断在什么时候需要刹车；在智能制造领域，可以帮助发现产品的缺陷，但很难进一步确定具体的改进或停止生产。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5GdEn0ib1Xc6eH1qIrjpRWCicXjBGJeDs6uk6icardJ0wRXe5kn5SxWvR12zm54IN7zguvrqyCJL49cyKtbLZ0wibibBy3Trnv6AAI/640?wx_fmt=png&from=appmsg)

## 02

让AI在垂类领域内“认知”更高

**2.1 领域内的认知**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4QXA1CS0DH9yZWxNpheVEWHUVSiaBXXmSkUVcicB0T6Wm7oOg5iaibxgibkI2dbEFOacMotSa2wLoxTjp2v8AorxyIdajJ22kXVibAE/640?wx_fmt=png&from=appmsg)
- 对事情的判断：判断事情的对错，判断方向的对错，判断用什么方式做更合，判断做事情的成本和收益，取舍牺牲，判断什么事情更重要，判断必须要做什么，什么是未来的方向。
- 对未来的预测：基于现状对未来的判断，以及做出相对激进或保守的决策，或在学术领域推导下一步的可能演进。从而进一步决定介入的时机，那些事情要先做，那些事情要慢慢打牢基础，那些事情要快速出结果，那些方法是最有效最直接的，那些是可以快速出成果的打法等等做出判断。
- 区分根本和边界：区分现象效果、数据变化、本质原因、运行规则。可以区分自己可以做的边界在哪里，什么是可以自己闭环的，什么是必须协作的等等。
- 责任意识与主动性：识别关键风险是什么，那些是重点不容失误的事情，那些是需要放开逻辑勇于试错且不一定会有短期结果的，那些是在快速试错中不断迭代演进的，那些事情我需要更及时去主动跟进避免问题发生，那些事情后果会很严重，那些是不合理的事情需要去挑战和重复验证的，那些事情需要和别人对齐思路方法的等等。

反之则会顺着提问者的情绪价值去构造很多答案，更多是偏向于让提问者开心和认同。但在垂类领域的解决方案上，很多时候需要相对准确的认知判断。

**2.1 通用Agent + 大模型**

大多是被动接受1个问题，通过自身学习的知识进行概率推导出一些结论，这个结论可能有重要的和不重要的，有对的和不对的，都会反馈给客户，很多事情需要交给人来完成这样的判断。实际情况下，客户通常有以下问题：

❓客户对早期的DB Agent给出结论抱有“不可信”的态度，它不得不自己通过DBbrain和监控平台，叠加自身的经验再做一遍判断，来论证Agent的结论是否正确，且在当时多种实际场景下确实论证了结论的不可靠性，这可能使得Agent并未给客户带来真实的价值。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4v7IAGRUTmIVnZbENKMAMwziavjSriaOAicqCLln6G5XyUbptbE0UicXAzZudOhZdIljTN8QjibSibiahib33lHckiclcRhFC9ic5Aew4DM/640?wx_fmt=png&from=appmsg)

❓客户的另一个抱怨点是：“ **我自己都把问题判断出来很久了，你们DB Agent为什么8分钟了还没出结果，都出故障了，我还在这干等着，！** @#￥#￥R￥#%￥……%￥&\*（@# **#** @！#%#！…………

***15 minutes later。。。。。***

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6G3OJVWSTa7x7q995wtibdGIzdhSBs5bHMB4fBnE2owUo0iaC5ZwPp7B3DME0Nb1zeHMB1WNqAe15ruNUoVGbYU2Ma5GLpZ1Ndc/640?wx_fmt=png&from=appmsg)

**这最终结果，结果，结果，好像不太对啊！！！%#&！** @#&（￥……%（！￥%………………

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4fuwys8XlS0kJXFaUcw4ZFlwRgbm1Bza80Sqq4riauAS4NV3nhlcH7Bfp7L2rcDXhkxLUPwebhA5MeQsRRITEXTiaAPOqrAqJrE/640?wx_fmt=png&from=appmsg)

综合上述诸多问题，我们认为单纯的通用Agent+通用大模型，在数据库垂类领域还不足以去帮助客户实现较高的价值收益，核心问题： **结果不可信、诊断速度不达标、问题感知不及时、大模型空转上下文太浪费Token** 。或者说： **不够聪明，体感上是“领域认知太单薄”** 。

我们希望给客户构建一个足够有“领域认知”（聪明）的“工作伙伴”，所以我们从分别从2条路去走：

- 通过Harness的设计思想，让Agent + 大模型在一定的领域约束下，数据库本身的问题处理路径更加明确和严格，更加符合在云端排查问题的整体思路。
- 通过JEV可以在Agent之前，帮助我们做出期望的决策，让整体变得更及时、更准确、更低成本。可以帮助客户去区分“这条值得半夜叫醒人”还是“这条上午再看就行”，这个是测试环境的告警先不处理、某个 tag 下的实例只看高风险的，这个告警仅仅是一个“偶发性的毛刺”或者“正在持续恶化，即将发生风险和问题”。

## 03

DB Agent-它开始有点聪明和积极了

**3.1 垂类Agent-命中场景&执行层约束**

Harness 的思路是渐进式披露：我们不指望模型一步到位地“懂数据库”，而是一层层把范围收窄，最后落到一个具体场景上，在场景内通过自然语言 + 工具，对数据采集和执行逻辑进行相对适中的约束和开放性，让模型可以保持一定边界的基础上自由发挥。

采用这种方式，一方面可以快速锁定具体的场景的工具和执行步骤，避免大量无边界的发散扩展。同时通过对路由中间层的SKILL描述精简到几百字符，在单次诊断中，整体上下文得到有效的控制。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5qjzNv9GgCXYZUDVClPIsdUhxGRWQWJn7Aq8aySAFSkGibibv9ic7js6kfb8pFC7hOs83blhqPNx0fabn9zicdBUbShEUOooUaWF4/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5THiasoT4kzUpGm1HnGlibLpaftqm3oicJr1FFwtX2f8tMdUH1pcN0VeDdTnL6HHs5AK0ZqknmPH1B7iaQ0OUdNicet9siaXdhMiacibY/640?wx_fmt=png&from=appmsg)

**跨场景、跨数据库类型、场景未覆盖问题**

上述为单场景，我们认为是在拉高Agent解决垂类问题的上限，它基于客户的问题累计和腾讯数据库架构师的多年经验积累，足以覆盖绝大部分常见场景的解法逻辑。但是实际用户的问题可能比较宽泛，涉及多个不同的数据库或不同的场景，乃至于用户的问题就是一些常规的数据库数据获取，我们也需要应对客户，不然一旦脱离单一场景，就会显得很“傻”，我们需要进一步提升智能的下限，即使在非命中场景也不太笨。

- 跨场景和数据库：例如 “帮我看下广州地区的CDB实例近1小时是否有问题” 或者 “上海地域的cdb和redis的负载都很高，你帮我分析下原因”，这些都是跨数据库或跨场景的，我们通过组织一个单独的SKILL，用于分解问题覆盖面，再组织不同数据库和场景下的SKILL来组合完成，最终形成综合汇总报告
![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7f9uc38oQ8K5pzU8dIDvGjIuN2bVWA3WuL6jXZn8jsibsSBkRTm0SP5N3POMZo7U1zibibpwReSo7NlU2HWouzN50uDEvicanHCek/640?wx_fmt=png&from=appmsg)
- 场景根本无法枚举覆盖：例如 “北京地区有多少数据库实例？请给我清单并分类汇总。” 或者 “广州地域的CDB过去1天的CPU负载峰值清单” 。这类问题属于客户根据实际情况进行随机性取数，这种场景无法通过经验和问题进行收敛归纳。采用默认通用Agent + 大模型直接处理方式，其学习+记忆+猜测去调用各类API取数，通常会产生大量的失败和重试。这些失败通常是因为API不存在、名称大小写、入参不正确、入参格式不匹配、返回值格式不兼容、返回格式太复杂导致各类模型幻觉。

✅ 在TencentDB Agent的客户早期实践经验中，1次API访问可能会出现几次到几十次重试，给客户感知是DB Agent很“笨”。

- TencentDB Agent为此提供了tencentdb-common-api的方式，它收敛不同产品的API入口地址，以及通用API的规范、容易犯错的点、犯错后处理的严格方式，最常见的API清单和入参/返回值格式样例、查阅全API文档的位置信息等等，这样很好的缓解了客户非场景命中类日常问题。
![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr65GSGSEDZhKphgq3DeJicxy7dFjHowAXKouXmUb0sr7rzoibicUSNDcD6aufSOEt9Dt1dM0PoRSMck1NHAKic0ReWf3bE9HeUxczQ/640?wx_fmt=png&from=appmsg)

基于上述方式，TencentDB Agent基本拉高了很多基础问题的回答下限。这部分维护也是基于自然语言，随着持续维护和升级完善，上限会逐步提升，客户使用体验也会越来越好。

即使如此，还有两件事情很难解决：“问题感知不及时”和“Token 空转”。这两件事本质上不是答得准不准，而是 **该不该答** 。

**3.2 垂类Agent-先判断该不该做，再决定怎么做**

其实在 Agent 动手之前，我们希望先做一些决策：区分“这条值得半夜叫醒人”还是“这条上午再看就行”；测试环境的告警先不处理；某个 tag 下的实例只看高风险的；这条告警仅仅是一个“偶发性的毛刺”，还是“正在持续恶化，即将发生风险和问题”。这些事情 Agent 本身也可以做，但这显然并不是它最擅长的，而且让 Agent 来判断，成本依然是高昂的。

这一切，JEV 给我们带来了惊喜。它似乎是因为看到了大模型在 Agent 应用中的痛点而诞生的神来之笔，让我们看到了一些新的思路和方法。

✅ 心理学里有个很好用的说法：人的思考有两套系统。系统二慢而深，负责推理、规划、写方案； 系统一快而轻，负责直觉和筛选——走在路上看到影子先躲一下，这个动作完成时，系统二还没被唤醒。

我们过去的 Agent 只有系统二。它逐步变得很强，但每次都要被唤醒，而且唤醒很贵。 那能不能给它配一个系统一？

JEV 就是这样一个 System One 决策模型。 它有一个非常克制的设计：不生成任何自然语言，只回答调用方事先声明好的类型化问题。 问题只有三种形态：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4EkoetwIUTunkSIEqjc1ZXXMMOicxGo9yJzzzwA8eVribJrOq41Rc8dvfWGlWCEoEbnm3g6GyhYGl2nqd8cWhR0Mr2KTmQV3FiaU/640?wx_fmt=png&from=appmsg)

JEV没有长篇大论，没有客套话，只有结构和概率。这个约束看起来像缺点，实际是整个方案成立的关键： 因为输出是结构化的，它可以直接驱动流程——超过阈值就往下走，没超过就静默； 因为输出带概率，它可以表达「我不太确定」，而不是硬给一个押注。

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7QIGO0xwLq0aZ9jyZGDfDsqM3T6hCxTmZUUEEHQzWkEzUYJUrRn8MOJZJhKrbcOvbMDLTRHFnaKB33bSvUAEr1wW5M2EpQGhc/640?wx_fmt=png&from=appmsg)

一次调用可以把几个问题一起问完，形态大致是这样（示例为示意，非真实告警数据）：

```javascript
// 请求{  "state": {    "alert":  { "product": "CDB", "metric": "CpuUseRate",                "level": "warning" },    "series": { "5m": [ … ], "1h": [ … ], "1d": [ … ] }  },  "questions": {    "need_handle": { "type": "noul",      "instructions": "这条告警是否需要立即介入处理？" },    "risk":       { "type": "score", "instructions": "风险等级",      "criteria": [ "低", "中", "高" ] },    "is_spike":    { "type": "noul",      "instructions": "当前指标是单点毛刺，还是持续恶化？" }  }}
// 响应{  "answers": {    "need_handle": { "type": "noul",  "noul": 0.87 },    "risk":        { "type": "score", "score": 2.05, "confidence": 0.81,                     "legend": { "0": "低", "1": "中", "2": "高" } },    "is_spike":     { "type": "noul",  "noul": 0.12 }  },  "usage": { "input_tokens": …, "output_tokens": … }}
```

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4YIDNzShIIomTBJ9zpczRC1mSsBSgK36sRicGeg2B5M4RvrOA3OibCcBicVMaMmeOBx2Bwib9qibE12gQ8symyMIu510nlfIgWVqSQ/640?wx_fmt=png&from=appmsg)

结果很像是大脑前置的三层过滤：要不要管（0.87，管）、有多急（2.05，贴近「高」）、 是不是假警报（0.12，不是毛刺）。三个答案加起来消耗的 token 非常少， 而它已经替 Agent 决定了一件很贵的事——这次要不要真的动手。

✅ 这套做法的目标不是「诊断得更准」，而是把昂贵的深度诊断收敛到少数真正需要的告警上， 从而同时改善两件事：告警响应的及时性，以及单位告警的处理成本。

前面的实践经验提到，单一数据库实例，出现问题告警的概率是极低的，相对通过分钟级轮询并进行大模型推理的方式，客户的token成本会得到数以千倍的下降，同时还能满足即时性的要求。

接下来结合整体链路，来看如何解决及时性和空转的矛盾：

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7W6jEPPBvvyVRPr57KCCxwficYACicoFA2jAQcT21CSMbIVQ7ZibAicvFVRntvGlyaSiciaDNP4kn5qdS3rSyqoOa1JxohibXrBLKib0U/640?wx_fmt=png&from=appmsg)
- **客户有了更灵活的自然语言过滤配置满足各类自定义处理方式** ：通过客户的告警平台和DBbrain对各类异常分析告警，及时发现问题并主动补齐部分核心指标后交给JEV进行预判断。客户可以通过自然语言配置过滤和加强规则，将不再因为指标之间的复杂关系，使得配置告警太过发散或漏掉的现象；而对于DBbrain产品内部的异常判断规则，每一种数据库有大量的代码规则判断，导致永远无法收敛客户的这类需求，未来都可以只做基础标准的判断，进一步灵活的判断，可以交给客户通过自然语言来控制。
- **快慢思考结合外部考试持续正向循环** ：随着JEV不断加强，可以预处理判断的能力也将会越来越强，JEV的判断速度是压秒级，对整体链路延时影响很小，结合大模型分流各类场景和深度诊断，可使得最终客户使用体验和效果持续正向变好。

**3.3** **垂类Agent-** JEV判断在DB Agent中的实践

JEV在DB Agent首个版本已具体落地，这里基于前面提到的样例，展开一些实践的内容和效果。首先在平台级整体运行流程如下：

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr546BOSGNjGFicQwk9pB7JQjIuS2SwRX5etnYibicUJkmENTmvDkFfOZA9juB2vZE2KIMJib8K7XDQFxCtfKSu42qQvBNCGEvT7wYE/640?wx_fmt=png&from=appmsg)

**核心行为上主要有3个步骤** ：

- 用户可以在DB Agent中配置1-N个任务，每个任务可以配置不同的JEV提示词，用于处理不同数据类型、不同团队分组、不同告警类型的处理，并生成1个告警回调地址。
- 监控平台和DBbrain可配置某类告警的触发上述回调地址，DB Agent收到告警后，由于告警内容通常只有告警内容结果，DB Agent本身会再去提取与告警相关的近期监控指标 + 核心监控指标 + 用户配置的任务提示词交给JEV综合去判断，由JEV决定一系列的返回后并把判断信息交给客户。
- 如果第2步JEV决定需要深度诊断，才会去调用Agent进行“深度大考”，并将诊断的结果反馈给客户，否则只通知客户告警内容 + 一系列的中间判断结果交给客户，然后由客户进一步决定是否要做诊断或进行什么样的诊断。

**JEV提示词样例模版如下：**

```markdown
消费 Webhook 回调推送的告警信息，进行告警订阅分析。判定参数：1. 速判开关：是2. 处理范围：仅处理redis实例的告警3. 深度分析范围：DBbrain的致命告警，可观测平台的告警，速判风险为高4. 深度分析推送格式如下：**【告警深度分析】**报告链接：[查看完整报告]({{cos链接}})，使用 markdown 链接格式分析时间：实例信息：告警概要：一句话概述告警概要信息分析概要：一句话简述{{core_issue}}+{{key_evidence}} 建议：{{action}}
```

**实际创建任务如下：**

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5V34GxBbWvpKfSFNibDiaye9m1xwYQE8BpxhAxmUPez4PmdoA0SSqDla5e3f9tbEKsljKic10b2FwmYGv0OqOTnf1tqDyzIypXMg/640?wx_fmt=png&from=appmsg)

**创建成功后会生成一个回调地址，这个回调地址，可以配置到告警平台和DBbrain中进行推送：**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr73xA03Bd1Ar3tcM74HbV2RS40CzYyoiclkTiaX5u0wu4wmeOt9hNBb2ibpDlFlNwTfQxpezm4V5by3fbEwdrqhElzLRxNCNiaLh8A/640?wx_fmt=png&from=appmsg)

**客户在收到告警时，会多收到一些速判项：**

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7achJVfaBaMQJUfunGGjiamsiaGqhGAG5e2CX7GfmSibjWHFt4doIRCeB9icYGtp0Z4rZwmZVPnia71g2LpHgibMGe7qTvAu5I0mbqs/640?wx_fmt=png&from=appmsg)

**经过大模型分析后的结果会多出一个诊断的详细报告，点击即可打开详细的报告内容，如下所示：**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4zCElHiaZurp4YicZbQk3K2zby4RzyibRrHCBKMgl59zNsYEOXMGPF4YJ8JeeqFFDjQnHCUyGqL8RhGeQ75yu1K6oT3s9fdYC818/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7VP1XtOiab8ROAlfxKRiaChZMVTcy7VhUtW7OIsWpnfNM8SicfXWRiaXCB8E0n2MeLaRAliaicCL9dKDQBSGF4ehYTCgj2aK1Cf4OGY/640?wx_fmt=png&from=appmsg)

**3.4 垂类Agent-持续提升效果**

随着测评体系、深度思考、快判断的持续迭代（也包含Agent本身问题的修复），整体评分和效率有巨大提升，绝大部分满足现有客户的效果预期，平均诊断时间压缩到100s左右。从客户侧遇到的效果和性能问题也越来越少，从内部的监控来看客户遇到的各类问题也得到大幅收敛，不少客户也开始愿意为此付费。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6Dib2FrzUwHicqAbP6RTlX0af0ZK6iaNItEn5kxiadnZHX3ia7LY8xqSqcq9JhUe2Xm5kjlTJ6hWeRe65Oa6Aw8uEVBfoUw5HEibiaFE/640?wx_fmt=png&from=appmsg)

## 04

未来-希望它真正成为客户的数据库信赖搭档

JEV判断和过滤告警是我们的一个初步的探索，这种快而轻的思考，可以做更多的：

- **新的场景-变更值守** ：当客户对数据库进行DDL变更、配置变更（版本升级、扩缩容、主备切换等）、海量数据修改、代码修改，均可能造成故障发生。我们将会为客户提供变更后接入主动值守的API或系统触发机制，在变更后就会有 **Agent主动为客户进行几小时到几天的变更守护** ，通过JEV分钟级发现各项指标是否有异常风险，如果出现风险则进行深度诊断分析并主动告知客户，从而解放客户的生产力。
- **已有场景-判断的衍生** ：现在可以按标签判断、毛刺、风险等级简单方式判断，未来可以继续衍生判断：同类告警的判断、搜集数据的大致时间范围判断、原因快判（先快速判断大致原因分类）等等。
- **快慢思考的组合** ：快思考帮助慢思考提前预处理一些选择，例如前面提到的数据库选择、场景选择，更多的场景还需要进一步探索。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7r6icibvfyq3QqKwonfQU2PtyWwhNMa13ethkgiaSEaTsom4aBibUA6M8NKbKDXj8DQBzDWsr6W2GyhOqhClSrFoLr8CGCqnM8Yiao/640?wx_fmt=png&from=appmsg)

除上述判断的衍生外，持续迭代数据库领域的深度场景和强化测评体系，以及对Agent架构升级和优化，持续不断的追求给客户提供更优的服务品质，成为客户越来越信赖的AI工作搭档，给客户创造实际的生产价值。

\-End-

原创作者｜谢宇

共同作者｜兰瑞洪，卯志

感谢你读到这里，不如关注一下？👇

![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95UnhD9f7ia4T3ufXM1liaxxffiaEy41n0icohEC2qDS05icapaN4iaTVfsClibPRmqOjNW6q33PZicAVoSOg/640?wx_fmt=png&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=4)

扫码领取腾讯云开发者专属服务器代金券！

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4nU3obq4B4URKhzJMmibw1uR1ZehOtyeel5hYevARgDqdKxqXvtzclLhu7g28g6PBib8M2uaQegic6MrCdBic0SdHh4XUQODQkmKk/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=16) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe979Bb4KNoEWxibDp8V9LPhyjmg15G7AJUBPjic4zgPw1IDPaOHDQqDNbBsWOSBqtgpeC2dvoO9EdZBQ/640?wx_fmt=other&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=7) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95pIHzoPYoZUNPtqXgYG2leyAEPyBgtFj1bicKH2q8vBHl26kibm7XraVgicePtlYEiat23Y5uV7lcAIA/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=11)

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过