# Agent越来越能干，我反而更忙了？Super Agent的注意力解法

**作者**: 李锡坤

**来源**: https://mp.weixin.qq.com/s/hPHTOYmtF5c2dpwC9Cawew

---

## 摘要

作者是产品经理，日常同时跑十几个 Agent，真实的忙不是等结果，而是几个动作反复叠加：记住哪条需求跑在哪个 Session、把文件从一个 Agent 找出来转给下一个、在不同会话间重建上下文。任务少时每个动作都不长，十几个并行时真正卡住的是“必须一直记着这些事”。他读 10 月 31 日 DeepSeek Harness 那篇 Super-agent 设计后认同其架构（Router、Worker、事件驱动、把 Session 管理和任务协调从人手里接过去），但接着追问产品层的问题：Session 退到后台后，人前台该看到什么？一件事在哪发起、推进、验收？第一轮试错是把调度后台摆上台面，结果变成监控大盘，满屏规则、Agent、线程，同一条需求的分诊和梳理被拆成两条线程，想补一句话还得翻 Session 列表。第二轮推翻重来：前台只留一个固定对话入口，藏起 Session 和规则，只暴露三个概念——对话（怎么说）、事项（以业务对象聚合全过程，底层 Session 降级为二级视图）、产物（PRD、报告、表格这类可交付成果）。对话做成异步合批，连发三句等两秒收拢成一次思考。随后又发现单入口会退化成拥挤群聊，于是定下铁律“每条消息只去一个地方”：要你动手的进待办，告知的进收件箱，带时间点的进日程，Agent 回话留在对话。他给了一个判断标准：衡量 Agent 系统不能只看自动跑完多少任务，要看人为做成一件事付出几次注意力、每次重建多少上下文。目标不是更强的全能 Agent，而是重新划分人与系统各自承担的管理职责。

---

## 正文

李锡坤 李锡坤

在小说阅读器读本章

去阅读

关注腾讯云开发者，一手技术干货提前解锁👇

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5cVljsZaTerseHo0b30q5ACI8PKQZDgtq7iaRpXwCrV8UnWMvP2gXatJwwmsic6wcF404wPNYIBa0PmibGC70MSZISib2VJoD3JRk/640?wx_fmt=png&from=appmsg)

Agent 越来越多，人越来越忙，是否能有一个答案？

## 01

从一个忙碌的早晨说起

每天早上抵达工位，我的第一件事是打开电脑，挨个叫醒我的 Agent 小伙伴们：

- 打开客服质检目录，启动前一天咨询数据的打标……
- 打开需求管理目录，扫描前一天是否有新的 MRD……
- 打开运营管理目录，扫描前一天是否有新的白名单申请……
- 打开 Agent 管理目录，评估前一天的 trace 是否有优化点…

靠着前期建好的知识库、Skills 和各个垂类 Agent，我每天绝大部分的日常执行工作，都已经能由 Agent 承接了。但随着手头的 Agent 越来越多，我却陷入了一个反直觉的困境： **Agent 能独立完成的事情越多，我反而越忙了。**

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5cwAe4eTH772bztcbVpibq3TM9SfJc2ticucdfnv7MxkoRbM162er2wYtibXdg2iboHBWRfmwJNZWY5cQHQdCtiarYm5QIkc33jtEQ/640?wx_fmt=png&from=appmsg)

以最常跑的「需求管理」为例。 Agent 已经能串联起「需求发现 ➡️ 需求分类 ➡️ 需求梳理 ➡️ PRD 输出 ➡️ 设计稿输出」的完整链路。

理想状态下，我应该只在关键节点做一次业务拍板（比如判断某个需求该不该进流程）；但实际上，为了伺候并跑通这条链路，我每天都在干这些活：

1. **到处捞信息** ：从企业微信群聊/私聊、在线文档、会议纪要里收集零散需求；
2. **当人肉路由器** ：做完初步判断后，整理好背景喂给对应目录下的 Agent；
3. **脑子记账** ：记住哪条需求跑在哪个 Session 里；
4. **反复巡逻** ：隔一段时间就去点开看看有没有卡住、有没有报错、需不需要补充回答；
5. **搬运结果** ：等上游 Agent 跑完，把文件找出来，再复制转交给下游 Agent。

每个环节单独拆开来看的话，其实耗时都不算长；但如果有十几个任务同时并行，真正变成卡点的，是 **必须一直记着这些事，并在不同任务之间不断重建上下文** 。

| **角色** | **表面上的分工** | **实际上承担的工作** |
| --- | --- | --- |
| **Agent** | 独立干活 | 局部执行 |
| **人类** | 决策与验收 | **架构师 + 调度员 + 传话筒 + 人肉进度看板** |

10 月 31 日，惆怅中的我读到了 DeepSeek Harness 团队发布的《 [Super-agent 设计探索：迈向更自主的 Agent 系统](https://mp.weixin.qq.com/s?__biz=MzY4NzM3MTkxOQ==&mid=2247483844&idx=1&sn=1e93a1f1dc5ae0996f9c45794b896495&scene=21#wechat_redirect) 》。他们一针见血地把这个问题归因于 **人的注意力瓶颈** ：当模型完成单个任务越来越不需要人工干预，多任务的上限，就不再取决于模型能力，而取决于 **人能同时管理多少个会话（通常只有 3~5 个）** 。

他们给出的解法是一套底层系统架构——通过 Router、Worker、事件驱动等机制，把 Session 管理和任务协调从人手里接过去。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7KlpHUhT32PibpsiaibDyL6rmbTHftaML7OmP0iabh9wqpUG42B4GqPVFX6JD4iaVtY4ib3W6iaXahq0UhxtpSa259OPMZp4yGjcImoM/640?wx_fmt=png&from=appmsg)

这套架构与我对人机协作的判断不谋而合：未来的团队必然是「为结果负责的人类 Owner + 负责各类执行的 Agents」。

但作为产品经理，我紧接着追问了下一层问题： **当 Session、规则和执行 Agent 都退到后台之后，人类前台应该看到什么？一件事应该在哪里被发起、被推进、被验收？**

底层调度架构解决的是「系统怎么转」，而我们要回答的，是 **「配得上这套架构的产品形态长什么样」** 。

## 02

第一轮试错：把调度后台摆上台面，救不了注意力

为了回答这个问题，我的第一步尝试是「统一人机交互入口」。但迈出的第一步，就踩了坑。

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5axCbJnpGL8DRN5IV2QiaEyZcelnyeMDFdvPtvUmlUic6poO6cslic2K7AGyiafm1tchqwgeyKVjwjVZCnHJ3CsVjOtoMibL4l55IE/640?wx_fmt=png&from=appmsg)

我在管理后台里新建了一个模块，把所有规则、Agent 和事件监测源都集中注册进去。

然而任务真正跑起来后，这个页面变成了一个「调度内核的监控大盘」：满屏都是规则、Agent、线程（Session）和运行轮次；每派一次活就多一条线程，每次定时巡检又刷出一堆处理记录。

从工程实现看，这些信息都是客观存在的；但从用户体验看，它要求人类 **先理解系统是怎么调度的，才能找到自己该处理的地方** 。

比如同一条需求的「分诊」和「梳理」会被拆成两条线程；我想对正在跑的需求补一句话，还得先在左边密密麻麻的 Session 列表里翻出当时的执行现场。

**把多个入口合并成一个复杂的后台，并没有减少人的心智负担。**

## 03

少发几条通知，就等于节省注意力了吗？

痛定思痛，我开始重新拆解问题。 以前讨论 Agent 的自主性，很容易把目标窄化为「尽量少发消息打扰人」。但如果只是单纯捂住 Agent 的嘴，人类依然要主动找入口、查状态、补背景、传文件，注意力照样被切得稀碎。

我把人在多 Agent 协作中的注意力消耗，拆成了 5 类：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7aZ9H08vqYdWicvz7IM6lGgN6gqyBTibcXAryNAxqWuPcAwjSlic02Lew4yt4urLzeuuVl7XhSxyGCAjAR9zhKNiclib3WP5MKlibAA/640?wx_fmt=png&from=appmsg)

这 5 类消耗指向同一个判断标准：衡量一个 Agent 系统好不好，不能只看它「自动跑完了多少任务」，更要看 **人类为了做成一件事，中间付出了几次注意力、每次又要重建多少上下文** 。

这也让我看到了「上下文问题」的另一面： DeepSeek 文章里的 Inline、Spill、Chain of Recall，解决的是 **模型如何找回记忆** ；而产品层必须解决的是 **人如何少记东西** 。

模型记得再多，如果工作状态、任务进度、个人偏好和产出文件没有清晰的产品归属，人就永远得给 AI 当索引。

所以，我们的目标不是做一个「更强的全能 Agent」，而是 **重新划分人与系统各自承担的管理职责** 。

## 04

第二轮进化：从「一个入口」到「每条消息只去一个地方」

**4.1 先做减法：用「对话、事项、产物」替代「规则与 Session」**

回想一年前 Skills 概念刚出现时，最让人惊艳的是它的「渐进式披露」——Agent 按需加载技能细节，而不是一股脑塞进上下文。那么， **系统呈现给人的信息，也应该是渐进式的。**

于是我们推翻了初版的调度面板，前台只保留 **一个固定的对话入口** 。无论是企业微信还是网页端，面对的都是同一个前台协调角色（超级 Agent）：你只需要用自然语言说目标，由它去理解意图、查状态、选 Agent 派活。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5MGg6whoiaA9uNibdicN03sXWvjKdDFveRPXHm7zvlEMeSFUbBnIVp3RXR51iau5MME90TN6C0GxbbwpcaSh8CgoHjicS9UQ6Fl35k/640?wx_fmt=png&from=appmsg)

而且真实沟通中，人说起话来，往往像连珠炮一样——发出去一句，突然想起漏了条件又补两句。如果系统每句都同步阻塞处理，后两句就会报错「正在忙碌」。因此我们把对话做成了 **异步合批** ：输入框永远不锁定，你连发三句，系统会自动等两秒收拢成一次完整思考，只给你回一条干净的交代。

而在信息组织上，我们彻底藏起了 Session 和规则，只向用户暴露三个最符合直觉的概念：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr67RC43z9TYSKyDAIoGpdpeoKgclyRU7qQS0ED7u9bBqm8YTOKHmrg0y6sDwfEDyK9ZibsYqejF8ytv6BIibShkajvZOY05vqKrc/640?wx_fmt=png&from=appmsg)
- **对话（我要怎么说）** ：用来表达意图、补充要求、原地拍板，不必关心背后调了哪个 Agent。
- **事项（事情咋样了）** ：以业务对象为单位聚合全过程。同一个需求的分诊、梳理、追问、进度档和最终结果，哪怕背后跨了多个 Agent、跑了十几轮，全都收在同一个「事项」下；底层 Session 则降级为二级视图「处理过程」，排查问题时才点开。
- **产物（结果在哪里）** ：Agent 的回复只是沟通，PRD、分析报告、表格才是可交付的工作成果。产物作为独立卡片回到对话、挂在事项下，随时预览与流转。

**4.2 再做分流：每条消息只去一个地方**

但当这套「单入口 + 事项」真正跑起来之后，我们很快遇到了 **第二个大坑** ： **单入口 ≠ 把所有消息都塞进同一条聊天记录里。**

如果例行巡检的告知、派活完成的汇报、卡住等我拍板的提问、以及未来的排期计划，全都源源不断地涌进同一个对话流，单入口就退化成了一个更拥挤的群聊——我依然得每天爬楼，分辨哪条只是「告诉我结果」、哪条是「等我决策」。

于是，我们在对话与事项之上，确立了一条最核心的产品铁律： **每条消息只去一个地方。** 围绕这条铁律，工作台被切分成了四个职责极其纯粹的视图（对话流依然保留完整故事线，但你不再需要靠爬楼来管理）：

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7GB4zxIpReAkjK3rRiasfXoPOcJSZRNNichOSFRMANLxZC9BVibLoD6sujxJzmJAnLPrARQXuXBOibroyZ0ActrNRT5tePricBib5hw/640?wx_fmt=png&from=appmsg)

**要你动手的进待办，告诉你一声的进收件箱，带时间点的进日程，超级 Agent 回你的话留在对话。**

一条记录绝不会既让你标已读、又让你点完成——人的注意力边界，在界面上展示得清清楚楚。

待办&收件箱：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr68iaPWKJria3nHXrTKXd0xyGvtLmicnDK9hrEEm7b1tqpSBUaUEsicfftIYbEZ06NMeMbhoaiav3UUdib23rAEiczM5ZG9qGm6LSka60/640?wx_fmt=png&from=appmsg)

日程：

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5u3EGzVfkWUqDJd6HdCh5ROicmeV843QIpF15ZzgQM9Md6G9rUudH4B5yhDibuEBYgM1sps4nHGODuKjuszeWCYJSHDjd9Jxrt8/640?wx_fmt=png&from=appmsg)

## 05

核心设计：如何真正减少「盯、配、讲、传」？

产品框架确定以后，具体到每一次交互，我们用四组设计把人从繁琐的协调动作里摘出来：

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4aEicBQtia8cOGicr5c6rQfZ4y1icSePI4FqQicF7dthpPEUAsFTa6Gmctmo9RIoAPXpjXXrm81pwomfwsU29meC8oNWA3KrEOey1w/640?wx_fmt=png&from=appmsg)

**5.1 减少「盯」：从持续盯守，到「系统替你盯 + 按节奏汇报」**

让人敢于放手的前提有两个：

- **第一，任务出问题或做完时系统一定会找我；**
- **第二，没事的时候别拿垃圾消息刷屏。**

之前我们遇到过一个很头疼的现象：有时随手派个活，半小时没动静，点进去也看不出是在排队、跑挂了、还是做完了没关连接；哪怕看见它「正在运行」，我想补一句要求也会被系统拦住报错。这种不确定性逼着人不得不反复回去刷新。

现在，我们在后台加了一层常驻的 **「盯梢与分级回传」机制** ：

- **状态说实话，卡住有人催** ：系统把含糊的「运行中」精确拆解为 `排队中（明确告诉你前面排着哪几件事）` 、 `没跑成·等自动重试` 、 `进行中` 、 `失联` ；派活发出 60 秒没被领走会自动重发，排队超 3 分钟或运行超 20 分钟会主动发消息说明。而且 **任何时候你都可以直接追加指令** ——如果当前轮正在跑，新指令会自动排进下一轮接续执行，再也不会把你拒之门外。
- **通知有节奏，不拿勤奋刷存在感** ：你亲手派的活做完了，立即推企业微信闭环；但例行巡检产出和普通业务告知，默认全部收进 **每日 12:00 和 18:00 的午/晚间汇总** （合成一条消息发给你），夜间 `22:00–09:00` 自动进入 **免打扰** 压到次日早晨；只有真正卡住活的提问、失败告警和你自己约的提醒，才拥有「立即打扰你」的特权。
- **原地拍板，但模型绝不越权** ：遇到业务判断或高风险写操作时，提问卡直接推到当前对话和企业微信，点一下按钮或回句话就能让任务接着跑。同时我们守住了一条安全底线—— **「模型只提议，平台代码执行」** ，超级 Agent 可以帮你查事项、派活、记补充说明，但绝不能替你按下拍板按钮。

**所谓主动性，不是 Agent 找你的次数越多越好，而是每一次找你，都恰好对应一次只有人类能做的判断。**

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr60f94wne5iawt1FeiciaBicMLtsDggIfvKRRHyia7WukywEkuebraFdagbuxFX7aw5jsACRibFYoLXmLtr7DibcEiaJmiaSsvgwjicKder0/640?wx_fmt=png&from=appmsg)

**5.2 减少「配」：从编写调度规则，到「选场景、答四个问题」**

日常工作中，大量任务是重复出现的模式：定期扫需求池、每天汇总进展、监控告警后自动做根因初筛。如果每次都从零口述，启动成本永远降不下来；可如果让人去配事件源、触发条件和并发参数，又等于逼着业务同学学工程。

「场景化」就是把高频工作提炼成稳定的产品模式（如 **「盯 ➡️ 判 ➡️ 办」** 、 **「定时产出」** ）。启用一个新场景时，你只需要用自然语言回答四个业务问题：

1. **盯什么** （数据源与触发时机）
2. **按什么口径判断** （业务筛选标准）
3. **希望怎么处理** （交给哪个能力、产出什么）
4. **哪些动作必须先问我** （先问清单护栏）

超级 Agent 会协助你补齐参数、生成场景提案；你在网页上对照差异预览、点下「批准」后，平台才会把它编译成底层的确定性规则（且新场景默认开启观察期）。 **大模型降低了表达成本，而固化的场景骨架保证了跑起来的规则可控、可维护。**

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7sib0HRVP8nYPPNUBib8HSuzsl4IdxFCLEWdzkA5XQxuLFXDEK7sm5Cb0uZhia3pekAvu2OlN8OzCqCdstlKt3Uvj5me9ssOHuoo/640?wx_fmt=png&from=appmsg)

**5.3 减少「讲」：个人上下文 + 事项进度档 + 每周回顾**

如果每换一个 Agent、或者隔了三天接着聊同一件事，人都要重新把前因后果复述一遍，那么「多 Agent 协作」就只是把记忆负担转嫁给了人类。我们用三层记忆彻底消灭「重复讲」：

- **跨 Agent 的个人上下文（关于我 + 决定）** ：长期偏好、业务口径和历史拍板决定，由所有 Agent 按需共享。你在处理提问卡片时顺手勾一下 **「选这个并记住」** ，这次拍板就会沉淀为长期决定；如果某条决定触碰到了「先问清单」里的高风险边界，系统还会弹出二次确认护栏，防止顺手放行。
- **跨轮次的「事项进度档」（长任务不失忆）** ：一件复杂需求往往要跨好几天、跑好几个会话。过去换个会话，Agent 只记得上一轮的一句话摘要，细节全丢。现在，每个 Agent 在每轮结束时都会自动交接一份结构化的 **「事项进度档」** ——记录 **已做什么、还剩什么、卡在哪、关键链接指针** 。无论隔了多久、换了哪个会话接着说，系统都会自动把最新进度档喂给下一轮；你点开事项页顶部，也能一眼看到「这件事进展到哪了」。
- **每周五的「周回顾」（系统帮你做复盘沉淀）** ：你不需要特地花时间去维护个人档案。每周五下午，系统会自动把这周所有事项、对话和你的拍板记录过一遍，带着 **可点击核对的原话证据** 向你提议：「这周你连续三次要求 PRD 必须附带埋点表，是否沉淀为长期决定？」同时自动揪出 30 天未命中的过时决定建议清理。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5QHRdfRdYMhE5HYgEC2Dcp2paOibOBj8FzZS0bR0JHnlxWVKfwFicXuJOKIhvL94P1iczzE6zxDTEsUqxIfXNOBOmJVKFPkMk7RU/640?wx_fmt=png&from=appmsg)

**5.4 减少「传」：从到处找文件，到「产物独立流转」**

早期最割裂的体验是：Agent 兴冲冲地回复「PRD 已经写好啦！」，但文件其实躺在它自己的远端工作区里——我得自己去翻路径、下载到本地，再手动上传发给下一个做评审或写用例的 Agent。 **Agent 的执行结束了，我的搬运工活儿才刚开始。**

现在， **产物（Artifact）成为了与对话、事项并列的一等公民** ：

- Agent 产出的文档、表格或外部在线文档链接，都会通过统一协议自动入库，变成一张 **独立产物卡片** 挂在对话和事项右侧；
- 支持直接在网页工作区里沙箱预览、下载、一键存入资料库，并且天然带着「属于哪件事、哪个 Agent 在第几轮产出、当前是第几版」的完整血缘；
- **一件工作的完成标准，不再是 Agent 最后回了一句「做好了」，而是产物已经摆在台面上，随时能被你验收、或被下游 Agent 直接取用。**
![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5AcWYqtPjG1OtCzhsPlaepiblKXOR0CZicsausmwjuY35cAjMsQFlYmiaicVUhu6fBgqymbrbMWkavjs45uRd2LlVyib7Y1luV6NdA/640?wx_fmt=png&from=appmsg)

## 06

回到那个早晨：现在一条需求是怎么走完的？

把上面这些设计串起来，开头那个让我焦头烂额的「需求池到 PRD」流程，现在变成了这样：

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5jVZTZLPEPKc2XS81LxZUCefseejU2QqBPXYKEVSzJlibsWnlGpyWib5gbIMSvM0zMhMlKNp5UmNM2YspfqhczSLN4Sg4daknPc/640?wx_fmt=png&from=appmsg)

整条链路里，任务状态由系统盯梢，工作进度由进度档接续，结果文件由产物库托管。 **我没有退出流程，但我终于不再是那个在流程里跑腿传话的人了。**

## 07

从「凭感觉提效」到「洞察看板」：让系统自己度量注意力 👀

我一直不想用「单个任务快了百分之多少」来给这次探索画句号。因为如果 Agent 干活变快了，代价却是人每天要被它打断 50 次、点开后台查 30 次进度，那这套系统只是把复杂度换了个地方藏起来。

在设计之初，我曾列下过一组最想观察的「注意力指标」；而在最新版本里，我们已经把这套指标直接做进了工作台的 **「洞察」模块（打扰看板 + 花费看板）** ，用真实数据回答「它到底有没有帮我省心」：

1. **每日打扰次数与收敛漏斗** ：直观对比每天产生了多少条消息、有多少被「午/晚间汇总」和「免打扰」静默消化、真正立即推到企业微信打断我的只有多少条。在通知设置页调整规则时，系统还会直接用过去 7 天的真实数据做 **回放预览** —— *「按当前设置，过去 7 天企业微信只会收到 23 条（原为 61 条）」* 。
2. **人工介入的「纯度」（业务判断占比）** ：自动拆解所有找我拍板的提问里，有多少是真正需要人类拍板的业务决策，又有多少是权限未配、环境报错等本该被系统消掉的技术噪音。
3. **等待我处理的时长 & 零介入完成率** ：统计事项卡在我手里的中位时长，以及从头到尾无需人工盯守即可交付产物的事项占比。
4. **重复提问率与决定命中率** ：核查 Agent 的提问是不是其实早就有过「历史决定」，配合每周五的「周回顾」持续把重复解释压向零。
5. **单轮 Token 开销拆解** ：把执行器每轮约 17 万 Token 的消耗，拆解为底座固定开销、系统提示、个人上下文、事件资料和输出，清晰看见钱花在了哪件事、哪个场景上。

## 08

最后，疑惑的人类并没有停止脚步

回头看这短短几周的密集迭代： 从最初把调度内核直接甩给用户的「线程监控台」，到「单入口对话 + 事项 + 产物」，再到如今遵循「每条消息只去一个地方」的待办、收件箱、日程与洞察工作台——我们其实一直在做同一件事： **把属于机器的复杂度塞回后台，把属于人的注意力还给人。**

这既是 Super Agent 的探索，也是 Personal Agent 的探索。

我期待着——最终每个人面前都只有这么一个固定入口，它拥有你的全部上下文、全部工具与明确授权的边界，默默替你托管日常运转；只有真正需要人类行使判断力与责任的时刻，它才带着整理好的选项出现在你面前，由你来补足 AI「缺少欲望与方向」的那块拼图。

我更期待着——当每个人都有了自己的 Personal Agent，未来人与人、人与 Agent、Agent 与 Agent 之间，最终都能用同一种自然、连续、不内耗的方式去沟通与协作。

\-End-

原创作者｜李锡坤

感谢你读到这里，不如关注一下？👇

![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95UnhD9f7ia4T3ufXM1liaxxffiaEy41n0icohEC2qDS05icapaN4iaTVfsClibPRmqOjNW6q33PZicAVoSOg/640?wx_fmt=png&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=4)

扫码领取腾讯云开发者专属服务器代金券！

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4nU3obq4B4URKhzJMmibw1uR1ZehOtyeel5hYevARgDqdKxqXvtzclLhu7g28g6PBib8M2uaQegic6MrCdBic0SdHh4XUQODQkmKk/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=16) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe979Bb4KNoEWxibDp8V9LPhyjmg15G7AJUBPjic4zgPw1IDPaOHDQqDNbBsWOSBqtgpeC2dvoO9EdZBQ/640?wx_fmt=other&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=7) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95pIHzoPYoZUNPtqXgYG2leyAEPyBgtFj1bicKH2q8vBHl26kibm7XraVgicePtlYEiat23Y5uV7lcAIA/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=11)

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过