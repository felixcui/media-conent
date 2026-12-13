# 换个AI就得重讲一遍上下文？Persom想让所有Agent共用一份“工作记忆”

**作者**: 有新

**来源**: https://mp.weixin.qq.com/s/tIduSuNxpHbD6mdfPMyG7w

---

## 摘要

Persom 想解决的是“换个 AI 就得重讲一遍背景”。做法是在 Mac 端通过系统辅助功能接口和屏幕文字识别抓信息（正文缺失时用本地 OCR 补齐），做分钟级的归一化、去重和时间线整理，沉淀成本地优先的个人数据库。它不是按日期堆截图，而是把同一个项目涉及的人、决定、下一步动作关联起来；输出分两层：给人的是精炼摘要，给 Agent 的是完整细节加原始来源。可靠性上有两条设计值得记：事实与推断分离，原始记录和模型派生判断分层，记忆候选与正式写入分开，避免误判被当成事实。它还会从日常工作和 Agent 对话里总结常用 workflow，沉淀成可复用的 playbook，并能分享给别人。例子很具体：报销不只记“谁报了多少”，而是记下找票、填表、交人确认的完整路径，下次自动从新票里提取日期金额附件填好，最终提交仍由人把关。团队也承认早期做过主动提醒，但信息太杂、时机不准，反而变成打扰，于是回头先把个人数据库打磨好。

---

## 正文

有新 有新

在小说阅读器读本章

去阅读

![](https://mmbiz.qpic.cn/mmbiz_png/PQ3MNFbl39fiaBLf3LFLZWpYF7GHh9VuGEO7jpsazrwsf6egVLGmzFibqljbjpBe9gnLqV83NTIbPG1oJeGrdLfZviapw2UW35QVezA0JYxxkQ/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/sz_mmbiz_png/PQ3MNFbl39fNdBJNMgIIJunv0AhicibJnE6ERUJtgG8nsgnRGdpoKQIos3J7VFThV1RwakMVKbBbKMRUVr7sibicBZeyib7C3VKqv0cKxicWYul9U/640?wx_fmt=png&from=appmsg)  

“一个人可以把自己的书籍、记录和通信都存进去……它是个人记忆的一种贴身延伸。”——范内瓦·布什

刚让一个 AI 理顺周会材料，转头打开另一个 AI 做 PPT，却发现第二个 Agent 根本接不上话——改过的方案、定下的口径、散落在微信和文档里的最新进展，全得靠人肉在窗口之间切来切去，再把前因后果重新交代一遍。

这是 Persom 创始人 Cecilia 过去在 Manus 负责红人营销时的日常。单看某一步，手头的 AI 工具各有各的强项；但放到同一个项目里，上下文全散落在不同的对话框和软件里。

Cecilia 对 Persom 的判断很直接： **别再劝用户换一款更强大的 AI 了，而是先让他手上的工具真正打通。**

之所以现在的 AI 总是断档，是因为每个 Agent 都只守着自己的一亩三分地：聊天记录记住了「上次问了什么」，却接不住跨应用流转的「后来发生了什么」。写代码还能靠模型本身变强直接提效，但跨文档、跨人协作、卡交付节点的办公场景，模型再聪明也绕不开当下的工作上下文——不知道这摊子事改到哪一步，活就接不下去。

Persom 押注的，正是把这些散落的工作背景收拢起来，让用户真正拥有自己的Personal database，而不是把数据锁死在某一个工具里。当你在 Codex 或 Claude Code 里接着改方案时，它们可以直接读取 Persom 整理的会议决定和修改意见，不用来回切窗口，也不用从头解释。

▍从Context开始，让 AI 主动为你搭建复利系统

为了把散落的信息串起来，Persom 团队以「制定下周团队计划」为例。写计划本身不难，难的是凑齐材料：群里临时改的会议时间、没闭环的待办、微信、飞书和邮件里交代的注意事项，还有另一个 Agent 聊了一半的思路——只看某一个 Agent 对话框里的上下文，或者只看某个 Workspace 的记录，根本看不全。

Persom 采用的解决方案是，在 Mac 端通过系统辅助功能接口和屏幕文字识别抓取信息（缺失正文时由本地 OCR 补齐），经过分钟级归一化、去重和时间线整理，沉淀成 **本地优先** 的 personal database（个人数据库）。

它不是按日期粗暴堆砌截图，而是把同一个项目涉及的 **人、决定和下一步动作** 关联起来，并针对人和 Agent 做双层输出：给看的人提供精炼摘要抓重点，给干活的 Agent 提供完整细节与原始来源。

为了防止 AI 把草稿或别人的随口一说当成定论，团队在工程上做了严格的防污染隔离：

- **事实与推断分离** ：原始记录与模型派生判断分层，记忆候选与正式写入分开。
- **防误判机制** ：同一句话在不同会话出现会被视作独立上下文；别人说的话不会武断记成“用户已完成”；像“个人习惯”这类判断，必须凑齐至少 3 个独立日期的证据才会成立，一旦用户纠正，系统立即重新核对。

除了整理 context，Persom 还会自动从你的日常工作和 Agent 对话框中，帮你总结出常用的 workflow，沉淀成可复用的 playbook，而且这个 playbook 还可以直接分享给别人使用。

![](https://mmbiz.qpic.cn/mmbiz_png/PQ3MNFbl39chAa9zIJIbWibpkxe4Ific5UibC4gg1aBFlPE0kT6CBn1HicPX2EV4ic4jaHDuNia8iaRUYvedkPCicddwjobrd1EriaS62SoCCibX2V2RA/640?wx_fmt=png&from=appmsg)

*Persom 个人数据库*

以发票报销为例，常规工具只记“谁报了多少钱”，Persom 则把找票、填表、交人确认的完整路径记下来。下次报销新发票时，它不会机械地重播鼠标点击，而是沿用这套 playbook，自动从新票里提取日期、金额和附件填好（最终提交仍由人把关权限与审批）。

Persom 发票报销演示

这种能力在复杂研究里差别更明显。团队曾用同一套行研材料和 PPT 模板做过《茅台为什么这么赚钱？》的对照测试：直接让 AI 生成，它只能堆砌现成结论和图表；但注入 Persom 沉淀的专家级研究 playbook 后，Agent 才知道先拆解收入结构与基酒工艺周期，再对比同行利润率并回溯原始数据核对。

Persom 财务分析案例

这套沉淀下来的方法论，不仅能留给自己复用，未来经授权还能直接交给同事和他的 Agent 照着干。

![](https://mmbiz.qpic.cn/mmbiz_png/PQ3MNFbl39eibP05S0zGBVJ8y0yEYEYApgDQ7qBUib92dSUQdRqOLcaDSBBwwIt5r8fwFXibvKEw0xcoCYJrDfEXfSLFm9sbiaWpV4cuDicQY7WU/640?wx_fmt=png&from=appmsg)

Persom 里 Playbook可以分享给好友

当收集到电脑端的context之后，Persom 还能进一步成为对外交互的入口：用户可以让对方直接与自己的 Personal Agent 对话。它既能替 Founder、运营或超级个体挡掉产品理念、业务介绍等高频重复问答，也能在授权范围内同步你最近在思考什么、推进哪些 project，甚至顺便帮你判断一个人是否值得重点聊、并安排会议。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/PQ3MNFbl39eWbdzdOQChI6FBlM4yqOAwdVFsRXsSolE0KgZxTNLb7M2K4nmsncQfrtsibiaDssgVsSWxKscnXKdCZCErhTMiawf6I3tZo6KD04/640?wx_fmt=png&from=appmsg)

Persom代替Cecilia承接初步对话

当日常轨迹越积越多，它甚至能延伸出效率之外的温度——比如深夜翻出几年前写下的随笔，或是通过“朋友卡片”、每周自动整理的 Shared Moments 以及写给朋友的一封信，留住那些容易被琐事冲散的社交瞬间。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/PQ3MNFbl39cDtQWEq2VZwpjmlORNKAqqmTBqM9wPCq5WoZRJ3DvKSicibGCcNDSXOt03qibeyffFJhJJEf4FejqGicNcQWEA07RUCSWSoKfcvco/640?wx_fmt=png&from=appmsg)

在Persom 里收到好友Jing的来信

这背后其实藏着一个很现实的行业落点： **工** 具迭代越来越快，但很多人不会写提示词、不会拆任务，也没有时间自己去搭工作流、写配置。 **与其总是逼着人去学 AI，不如让 AI 理解人平时是怎么主动工作的，然后由它主动去搭建。**

对于非技术背景、但已经在用 AI 的知识从业者来说，不需要自己拼装复杂流程，也能 **从日常工作中逐步积累属于自己的上下文与复利系统。**

### ▍Personal Agent 的基础，是 Personal Database

这套“先收好上下文、再执行任务”的产品逻辑，源于团队在前沿探索中的一线体感。

联合创始人张天翊回忆，项目在 5 月启动之初，团队瞄准的是 主动式的Personal Agent （主动式个人助手）这一方向——希望 AI 能主动观察并帮人分担工作。

但在实际验证中他们敏锐地发现，每天从用户屏幕上经过的信息极其庞杂，在系统还没摸清用户当下最在意哪件事、手头任务推进到哪一步之前，贸然触发的主动提醒往往因为时机或内容不准，反而变成了多余的打扰。

团队很快意识到， **要让 Personal Agent 真正发挥作用，前提是先解决它对用户意图和工作背景的理解问题** 。因此，团队决定把阶段性重心聚焦在 **personal database** （个人数据库）的建设上，沉下心来打磨个人上下文的收集与结构化的基础建设。随后几个月，团队推出了开源项目 Personal Model——这也成为了 Persom 的技术原型。

这种产品演进路径，也决定了 Persom 最先服务的人群画像：它面向的肯定不是只开一个 AI 聊天窗口、工作资料全集中在一处的单线程用户，而是 **同时推进多个项目、每天在消息、文档和不同 Agent 之间高频切换的多线程工作者** 。

在商业化设想上，Persom 团队则采取了一种更轻巧、不与现有工具冲突的切入方式：美国市场的基础订阅费约为每月 20~30 美元，用于支撑 personal database 的持续构建与记忆调度；而当具体任务交由用户已接入的外部 Agent 执行时，则按任务计费，或直接消耗用户自己的模型额度。

这种设计理顺了用户与不同 AI 工具之间的付费关系——用户不必为了使用 Persom 而放弃原本顺手的执行类 Agent，而是让外部工具专注负责“把活干完”，Persom 则作为底层的记忆中枢，专注提供“找资料、补背景、记做法”的核心价值。

### ▍四款 Personal Agent，四种切入路径

观察当下的 Personal Agent 赛道，比起单纯统计各家的融资总额，更有参照价值的是：顶级风投在面对同一命题时，为什么会连续押注截然不同的技术路线。

2026 年，a16z 先后披露了三笔相关投资：6 月领投 Town 的 5500 万美元 A 轮，10 月宣布领投 Conway Research（后更名为 Loyal，原名 Underdog）首轮融资，11 月宣布投资开发 Second 的 First Person Labs。这三笔投资都在围绕 Personal Agent 展开，但各自的切入痛点与产品起点并不相同。

![](https://mmbiz.qpic.cn/mmbiz_png/PQ3MNFbl39cSVQYb79o3Kkq3FVx2ozTmORkfKldZziaj7XBM8XuEGBzAPsibhOPddYU4Y2juefP9bjNEc0NMsqfVcMezOUc6ZP9A8Zr01cibJU/640?wx_fmt=png&from=appmsg)

a16z 的投资切入点

**a16z 投资 Town 时，切入的是团队协作中的信息断层。** 在日常办公中，用户问完 AI 后，往往还要自己去翻找截图、邮件和文档补齐材料；等它给出可用答案，又得手动复制回工作流里。

Town 的做法更像在团队里引入一位有独立工位的同事——它直接接入邮箱、日历、Slack 和文档，把 Agent 放进团队工作台。无论是跟进招聘流程，还是整理手写的资助申请，它的重点不在于先为个人建档，而是让协作者在同一条任务线程里，把“找材料、提下一步和动手执行”串联起来。

**到了投资 Conway Research（Underdog）时，a16z 的关注点转向了设备边界与数据信任。** 创始人 Sigil Wen 曾经历过邮件应用故障导致私密邮件被其他用户看到的事故，由此引出一个很现实的矛盾：Agent 要替人办事，就必须读取更多私人信息；但读得越多，用户就越在意这些数据究竟在哪里处理。

Loyal（原 Underdog）给出的解法是让 Agent 直接运行在用户自己的设备上，把个人数据控制权和端侧运行放在首位（部分能力甚至支持离线使用），并从邮箱、日程等高频入口切入，直接代办整理收件箱、核对日程或购物调研等个人事务。

**而到了 First Person Labs（Second），a16z 追问的则是多 Agent 时代的记忆归属问题** ——假如一个人未来会同时使用多个 Agent，关于他的偏好、目标与手头事务，是否应该由每个工具各自存一份？Second 选择围绕电脑活动，把对人的理解提炼成用户可以查看、带走并授权给其他工具调用的“用户模型”，由调用方决定如何执行，让用户自己掌控数据权限。

把 Persom 放进这三款产品的坐标系里，它与 Second 最为接近，但两者的核心交付物截然不同：Second 沉淀的是可供调用的 **用户模型** ，Persom 则从个人电脑轨迹切入，将 **工作背景、personal database（个人数据库）与可复用的 playbook** 交给已接入的执行工具。

![](https://mmbiz.qpic.cn/mmbiz_png/PQ3MNFbl39dD7YJrTV9TrefWiagNIT9dQRFkXwulPDb14fxUV5qC2Guvsnb3ibDFC2ESp8prsLPvf6Waynw5lQ90kTUZBWKoib3EicJ5CibQRC2Y/640?wx_fmt=png&from=appmsg)

四款 Personal Agent 对照

两者关键的区别在于： **它记录的是用户平时怎么做事，还是眼前这件事进行到哪一步** ——前者帮助 Agent 写得更像你，后者则让 Agent 清楚哪封邮件已经发过、从而避免重复发送第二次。

这也解释了为什么 Persom 不去跟执行类工具比拼写代码或生成内容的速度：对用户而言，多订阅一个写代码的 Agent 未必划算，但省下每天在多窗口间反复交代背景的沟通成本，以及复用成熟 workflow 带来的确定性，才是真正的效率增量。

至于与 Town 和 Loyal 的差异，则体现在起点与价值锚点上：Town 切入团队协作流，Loyal 侧重端侧隐私与个人杂事代办，Persom 则专注解决个人在多工具高频切换时的上下文断档。四者并非非此即彼的替代关系，而是沿着不同路径演进的解法。

资料来源

\[1\] 对话 Persom：记下你在电脑上的完整轨迹，这还不是 Context 层的共识，Founder Park

\[2\] Persom 0.1.229，Persom

\[3\] Investing in Town，a16z

\[4\] Investing in Conway, the Creator of Underdog，a16z

\[5\] Investing in First Person Labs，a16z

\[6\] Ships，Loyal

**✦** **精选活动** **✦**

![](https://mmbiz.qpic.cn/mmbiz_jpg/PQ3MNFbl39deOsyS6Xq0ROSNAqLb4m7yIhDGCPRKPQC2yQh7CNOBKPElEN2viacdh6yYAYbIGZCAEiaZuWOBM2eUib2cMxsoUZjmRzibkEiaSdlI/640?wx_fmt=jpeg&from=appmsg)

**✦** **精选内容** **✦**

**[四家上市公司超亿元押注，打造机器人“物理 Claude Code”](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503607&idx=1&sn=4a316500989fd25e026d5592730ea15b&scene=21#wechat_redirect)**

**[阿里HappyWan遇上OiiOii，0.075元每秒切入更高价值的电商与TVC](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503586&idx=1&sn=03690caba89121f6a9d0bb3a46134d92&scene=21#wechat_redirect)**

**[再获国际评测突破，千诀登顶RoboMME-Plus机器人记忆评测](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503585&idx=1&sn=e33228d396563b51018d7df9e6f9f528&scene=21#wechat_redirect)**

**[Sam Altman对话a16z：我们正站在奇点前夜，AI该以什么速度自我进化？](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503489&idx=1&sn=5d347eed8fd6f1d3aebd24521f2b0528&scene=21#wechat_redirect)**

**[Cognition新一轮融资超30亿美元，估值780亿美元，AI编程要抢外包生意了](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503432&idx=1&sn=da09ca7d3448b1514994ea22efed62f1&scene=21#wechat_redirect)**

![](https://mmbiz.qpic.cn/mmbiz_png/PQ3MNFbl39cWjXFaSNHSSTejrdUeN3GRfDic9HcFgTgrEV9xEExS7B7XDrMMBMETR4ibqIBXbLuNLj5P4lFWQ1vYUBVpL8HBoQkeWkOhcwM0k/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_png/PQ3MNFbl39d45nB0UrXRrcQic6uEW8ia5SsKAyicRafceHnYnx7aaGrDGJLiaZXX969HMg00BL5xxYj2EkCAWICCXGYlX4nC8riaIT4up2JibXwyc/640?wx_fmt=png&from=appmsg)

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过