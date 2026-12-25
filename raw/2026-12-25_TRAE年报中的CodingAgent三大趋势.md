# TRAE 年报中的 Coding Agent 三大趋势

**作者**: 宝玉

**来源**: https://mp.weixin.qq.com/s/Hq7b3bTTySAKfVtI-3nTSQ

---

## 摘要

宝玉对字节《2026 TRAE 产品年度总结》的解读（厂商年报 + 作者点评）。底数：TRAE 一年更新 228 个版本、平均 1.6 天一次，月活 500 万，社区超 30 万开发者。

三大趋势：① 持续化——从执行单次任务到持续推进项目。早期风控靠人点「同意」，人走不开；现在让模型辅助审核权限，全年 1400 万次任务续接、3.44 亿次工具调用自动审核，约 99.95% 无需用户二次干预（每一万次只有 5 次要人再看）；5 月上线移动端，手机也能跟进，一键部署首月超 15 万个站点上线。② 自主化——从等指令到自主交互协同。TRAE 宝当「项目里的管家」，把上下文、任务拆解和子 Agent 调度连起来，人从逐项安排转为交办目标、看进展、验收；再往前是 Agent 团队/Swarm，但因 Token 贵、易失控未普及，作者预计 27 年可能成热门方向。③ 生态化——Skills 补知识、MCP 补工具，今年插件/Skills/MCP 调用超 2 亿次、渗透率 47%，7 月上线插件市场；用得最多的是头脑风暴和测试驱动开发，正好对应「开头定问题、结尾做验收」两头。社区赛事收到 3 万多件作品，作品墙 3500 多件。

作者的落点：人从执行里抽身，精力放在定义问题与验收；建议把重复两三遍的流程沉淀成 Skill，并学会像带团队一样管更多 Agent。

---

## 正文

宝玉 宝玉

在小说阅读器读本章

去阅读

如果你关注这一年 Coding Agent（编程智能体）的发展趋势，推荐看看字节旗下刚发布的《 [2026 TRAE 产品年度总结：Agent 的协同与进化](https://mp.weixin.qq.com/s?__biz=MzkxMTY4NTAyNQ==&mid=2247524919&idx=1&sn=9b8fed3e244e797cdb890cedd3b6764b&scene=21#wechat_redirect) 》。

过去一年，TRAE 累计更新了 228 个版本，平均 1.6 天迭代一次，月活跃用户达到 500 万，社区也汇聚了超过 30 万名开发者。

![TRAE 年报配图 1](https://mmbiz.qpic.cn/sz_mmbiz_png/ZlwY8rlDcFOuicKRzWaFg1YQHNOeNPmaRhCicoibd4LMGHaU3gSZ6DnAUVVDnpnrFxX0qyc3KjT8gJ6k038rIfyaRhEQ8X726pC82zOTicicNUgg/640?from=appmsg)

在国内 AI 编程领域，TRAE 作为国内AI Coding第一生态位的产品，把一手数据和认知拿出来分享，挺难得的。

这一年 Coding Agent 进化得很快，要是你感知还不明显，不妨回想一下“小龙虾”是什么时候火起来的，也就是今年年初的事。不过那时候对于 Coding Agent 还有很多质疑的声音，但现在到了年底，已经没什么人质疑 Agent 的能力了，Agent 能快速高效的完成各种复杂的开发任务。

那从年初到现在，我们的开发方式和使用体验到底发生了哪些变化？

报告把这一年的变化总结成三个趋势：

- **持续化**
	：从执行单次任务到持续推进项目
- **自主化**
	：从等待指令到自主交互与协同
- **生态化**
	：从依赖内置能力到融入开放生态

这个总结跟我自己这一年的体感吻合，这三个趋势有先后顺序，一环扣一环：前一个问题解决了，下一个问题又冒出来了。

![TRAE 年报配图 2](https://mmbiz.qpic.cn/mmbiz_png/ZlwY8rlDcFPE7vCMlAoXIlkOXGxukO6UQwjibZdoKAiaXCUnAncrVLb7ibcrI2XELxeOt5UYeMR8uURBbBgBefvc8cDbhlkx4WddYDAb5JKSXA/640?from=appmsg)

## 一、持续化：人不用守着了

早期模型能力不够，经常会误删用户的代码或者系统文件。所以人不放心什么都交给 AI，就设了层层确认。看起来安全多了，效率却受影响，因为人走不开，得守在旁边随时点“同意”。

这样真的安全吗？也未必。跟“狼来了”一样，确认多了人就麻木，后面看都不看就放行，或者像我这样懒一点的就直接给完整权限不确认。

后来的做法是让模型来辅助审核权限，反而比人盯着靠谱。报告里有一组数据：

> 2026 年 TRAE 累计完成超过 1400 万次任务续接；累计完成超过 3.44 亿次工具调用的自动审核，其中约 99.95% 的调用无需用户二次干预。

99.95% 也就是说每一万次自动审核，需要人再看一眼的只有 5 次左右。

> “持续”还有另一层意思：任务不被设备和环节打断，你离开电脑了也照样能干活。TRAE 把电脑端、网页端、手机端连了起来，今年 5 月上线了移动端，人不在电脑前也能跟进任务进展。需求、编码、调试、验证、部署，也都放进了同一个工作台。一键部署上线第一个月，就有超过 15 万个站点部署上线。

Agent 能长时间自己跑下去，不用人频繁确认，开发者的注意力才能放到两头：前面定义问题，后面验收结果。

**持续化解决的是单个任务的效率问题。**

## 二、自主化：人不用一个个派活了

人不用守着一个任务，自然就会同时开好几个。新的麻烦跟着来了：人成了瓶颈。

要并行安排多个任务，要在任务之间切来切去看进度、给指导，最后还得一个个验收。

今年 Agent 有两个产品方向很火，都跟这件事有关。

一个是 Personal Agent，以 Muse、Grokbot 为代表。只有几个固定会话，不用管理项目和会话，跟助手聊天一样简单直接。

另一个是 ADE（Agentic Development Environment），比如 Orca、T3code。它把各家模型整合编排到一起，自动调度，不用自己操心什么任务该用哪个模型、哪套工具。

两个方向底层是同一件事： **让 Agent 多管一点，人少管一点。**

TRAE 本身就是一套完整的 Agent，不用像 ADE 那样去协调好几家的工具，可以专心做 Coding 这一个场景。它的做法是 TRAE 宝，报告里叫它“项目里的管家”：

> TRAE 宝将项目上下文、任务拆解与子 Agent 调度连接起来，让用户从逐项安排执行，转向交办目标、跟进进展与验收结果。

以前每个 Agent 干什么都要你来派。现在你把目标交给管家，它去拆任务、分给子 Agent，你只看进展和结果。

不过一个人能管的 Bot 终究有限。再往前一步是 Agent 团队，也有人叫 Agent Swarm（智能体蜂群）：你指挥的是一个军团，成百上千个 Agent 同时为你工作。

26 年各家在这上面做过很多尝试，但 Token 消耗高、成本大，还容易失控，所以没有普及开。按现在模型的发展速度，27 年模型能力再提高、成本降下来之后，这可能会是一个热门方向。

![TRAE 年报配图 3](https://mmbiz.qpic.cn/mmbiz_png/ZlwY8rlDcFNR4CC2oBneibhgtic0M7tK1p4qud6PRjJZWpN5hM2Osd5X4ec9lQmvBOo8cBbUvjJKpN0IeNGPP0gPtBiblCXAxhDcFaCwp1OqgU/640?from=appmsg)

TRAE 在推的 Agent Team 就是在为这个方向做准备。报告里还提到一层：

> 职能 Agent 可以在团队里共建、共享、统一调度，一个人调教好的 Agent，整个团队都能接着用。

**自主化解决的是多任务和多 Agent 的管理问题。**

## 三、生态化：人和 Agent 都不用单打独斗了

Agent 能自己跑、能自己组织分工之后，接的活越来越杂，下一个问题就来了：光靠模型自带的知识和内置工具不够用。

所以今年 Skills 和 MCP 一直很火。 **Skills 是给模型看的技能说明，补的是专业领域的知识。MCP 是给模型用的工具，补的是内置工具覆盖不到的地方。**

这两样现在是所有 Agent 的标配。报告里说：

> 今年 TRAE 用户累计调用插件、Skills、MCP 超过 2 亿次，渗透率 47%。7 月 TRAE 还上线了自己的插件市场。使用频率排前五的插件是：头脑风暴、测试驱动开发、两个界面设计类插件，还有代码提交。

![TRAE 年报配图 4](https://mmbiz.qpic.cn/sz_mmbiz_png/ZlwY8rlDcFP7jFdQWibwy09Jdf8VnrcKzfMUTBlCEPYiaYjdnJicXjLWL8rLb7Q0ibsyTickmV9icvFSosKnQbmwaQeZT9u14jRZmaDnibYajibuYrM/640?from=appmsg)

注意排在前面的两个，头脑风暴和测试驱动开发。一个用在开头，帮你把要 Agent 做什么想清楚。一个用在结尾，让 Agent 学会用自动化测试自己验收。

这正好对应前面说的“两头”。 **中间写代码的部分 Agent 已经可以帮你做好了，大家的精力都放在了定义问题和验收上。**

生态化还有另一半：人和 Agent、人和人之间，怎么围绕作品协作和交流。

想象一个以前的场景：设计师做好一版设计稿，发给同事和老板看，收到一些意见，再自己动手改。

现在的场景是：团队成员（不一定是设计师）让 Agent 出一版稿子，发给同事和老板看，收到意见后让 Agent 直接改。

![TRAE 年报配图 5](https://mmbiz.qpic.cn/sz_mmbiz_png/ZlwY8rlDcFPy1tSgSy7fHjzhvhfFJ9PNrcib18sLiaxozIiajBbWaCrfUeia0UyzfficIG4XX5NIx48cPyopEbdQz7fY7GTweLKRC2ep4Emy1nVg/640?from=appmsg)

以前的软件都是给人设计的。以后 Agent 来操作软件、人来审核和评论，可能反而是主流。

另外现在 Coding 效率太高，产出速度很快，传统的发布流程跟不上。作品一多，好作品也容易被埋没。

报告里的社区数据能看出这个数量上的变化：

> 今年 TRAE 各类赛事收到 3 万多件作品，作品墙上汇集了 3500 多件，有人直接从别人的案例入手，复刻出自己的版本。

TRAE 即将上线的应用星球做的就是这件事，把应用的发布、体验和复刻连起来。报告里说，希望一个人的作品能成为更多人继续创造的起点，并且朝“面向 Agent 使用的应用分发市场”这个方向探索。

![TRAE 年报配图 6](https://mmbiz.qpic.cn/sz_mmbiz_png/ZlwY8rlDcFMqJL2ktngdE58f9ta7chedQbFWR0qEldYcnbOGs9ib1QmSiaemv9CsySS0BXmFLCas9Vibu2R8oArV7klTViaZM9oGeWaDMgxVNtQ/640?from=appmsg)

**生态化解决的是能力从哪来、人和 Agent 怎么围绕作品协作交流的问题。**

## 三个趋势是同一件事

把三个趋势连起来看，是人一步步从具体执行里抽身：

- 持续化：人不用守着任务
- 自主化：人不用一个个派活
- 生态化：人不用什么能力都自己造，作品也能拿出来跟人和 Agent 一起协作、交流

人从琐碎的任务中抽身之后可以更多聚焦在两头：开头定义问题、做关键判断，结尾验收结果。

这也是报告里“从 AI 开发到 AI 协作”的意思：人管方向和结果，Agent 管中间的执行。

![TRAE 年报配图 7](https://mmbiz.qpic.cn/mmbiz_png/ZlwY8rlDcFNagGYImgdGpk0pCURoEoE2GkzdzhGaez2jBce2fTLmUvB6hxDCyOJiaOgewqBjYcibFybsVqfxVDIH5ErP1dFRyFxnajzrL3NKU/640?from=appmsg)

对开发者来说，接下来值得花时间练的也是这两头：怎么把问题定义清楚，怎么判断交回来的东西行不行。

另外还有两件事。一是把流程沉淀成 Skill：同一件事交代过两三遍，就把步骤、容易出错的地方和检查方法写下来，Agent 下次照着做，同事也能拿去用。

二是学会管更多的 Agent：跟带团队一样，派活前想好任务怎么拆、怎么验收，过程中靠约定好的检查点跟进。

27 年可以留意两件事：Agent 团队的成本能不能降到普通开发者用得起，面向 Agent 的应用会长成什么样。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过