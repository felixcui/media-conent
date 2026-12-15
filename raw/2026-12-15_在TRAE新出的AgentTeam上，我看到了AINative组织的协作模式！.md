# 在TRAE新出的Agent Team上，我看到了AI Native组织的协作模式！

**作者**: 花叔

**来源**: https://mp.weixin.qq.com/s/vauumDNJTJN_IzTYAx94Aw

---

## 摘要

作者先讲了一个大家都遇到的现象：你没专门提要求的环节，Agent 会默认它不重要——没说要测试就不认真测，没说先想清楚范围就直接开写，结果只在最低程度上满足需求。而真实产研不是这样：产品先定义需求和范围，设计有规范，写代码前要有架构视野，做完有测试把关，上线前有人核对外口径，成熟产品靠的就是这一道道关。TRAE 上线的 Agent Team 把这件事工程化了：给项目组配一支 AI 团队，产品、设计、研发、测试各是一个有岗位的 Agent，再用一条 Agent Flow 把工作步骤串起来，按规则交接，到关键节点停下来等人决策。他的例子是自建比分 App「赛况」加防剧透功能：打开已结束的比赛默认不露比分，点「揭晓」才逐节展示。他建了个团队叫「赛况编辑室」，跟团队助理（Super Agent）说话由它调度，岗位照真实团队配了六个；Agent Flow 叫「逐节战报复验」，一开始只串研发和验分，后来扩成 8 个节点——6 个岗位各一个，外加「确认产品范围」「上线决定」两个人工节点，前后跑了四次。

---

## 正文

花叔 花叔

在小说阅读器读本章

去阅读

我猜你最近也又刷到了Gemini 4 Neon、GPT-6.3 Astra等各种模型发布的新闻，以及各种社交媒体上，你也总能看到很多人分享用这些新模型做出的demo的炸裂表现。

我自己的体感是，相比两年前模型能力刚刚突破临界点，vibe coding这件事成立以来，模型和Harness工具确实已经进化太多了。现在把一句「帮我做个 xx App」直接丢给一个相对成熟的Agent，它基本都能做出来，也基本能用，没什么bug。而不像前2年，你还需要和agent一起一步步引导，梳理你的需求，解决bug。但现在很容易存在的问题是，一旦你的产品稍微复杂一点，做出来的产品用两下就会发现哪里不太对，说不上来是哪一步没做好。

我自己感受到的原因大概是这样的：你没专门提要求的环节，Agent会默认它不重要。你没说要测试，它可能就不会认真测；你没说先想清楚范围，它可能就直接开写。于是整个过程里少了很多必要的流程规范和审核标准，做出来的东西往往只在最低程度上满足你的需求。

但如果让我们回到现实的产研流程的话，你会发现真实的开发团队不是这样干活的。产品要先定义用户需求和功能范围，设计会有设计的规范，写代码前要有架构的视野，做完了有测试把关，上线前还有人核对外口径。每个职能都有自己的流程要求和评估体系，一个产品能做得成熟、完整，很大程度上靠的就是这一道道关。

所以这一年我用AI做东西，越来越习惯把这套东西搬过来。写文章，写完会启动三道闸，累计6个subagent去审，我的习惯是写的人不评自己；今年年初我做了个背50音图的小产品，也是只掌控流程，雇了一支100多个「专家agent」组成的梦之队，开了kickoff，做完用研、写完PRD，还开起了评审会😂

只不过这些都是我自己东拼西凑搭起来的，我对产研流程的理解也相对有限，并且每次都会重新随机交代一遍。

**TRAE今天上线的Agent Team，做的就是这件事，并且完全把它工程化了** ：给你的项目组一支AI团队，产品、设计、研发、测试各是一个有岗位的Agent，再用一条Agent Flow（把几个Agent的工作步骤串起来的流程）让它们按规则交接，到了关键节点停下来等你决策 **（其实我觉得大家经常聊的AI时代的审美，大部分就体现在决策上，选什么设计，留下什么功能等等都是taste的体现）。**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/aNEfzwzDSWicjOKGPcXrkldMaESDyIJnLiatmzfOHol227JfJWl08F9t9UDzAjrYM29YOPrFKJMWfUhBdEOwxaibOsARnnicpGPZwQTo0buzO3I/640?from=appmsg)

一个人，就是一个团队，这次算是被做成了一个具体的产品。为了给大家讲清楚这究竟是个什么功能，可以怎么用，我就拿自己正在迭代中的App，从头到尾跑了一遍，给你们看看它到底怎么样～

## 一、关于我要做的这个产品

我这个月因为太烦很多体育赛事app社区氛围不好，负能量太多。就干脆给自己做了个比分App叫「赛况」，只看我关心的NBA、五大联赛、欧冠这些比赛，没广告，不用登录，第一期已经装在我手机上了。

第二期想加一个防剧透功能。大家都懂的...如果你很想看一个赛事，但是又错过了直播的话，你非常害怕看到完整的赛果，毕竟知道结果后你就懒得再关注比赛进程了。放到App功能实现来说，就是打开一场已经结束的比赛，默认什么比分都不露，点一下「揭晓」，它才一节一节地把比分逐步展示出来。

听起来就是藏几个数字嘛。可真要做好，产品得想清楚有哪些状态，数据得确认清楚口径，设计上要符合直觉又不能露馅的，以及，当然功能要能跑没bug，测试还得去源码里找有没有漏洞。如果一句话丢给一个Agent，我估计好几步都会被它默默省掉。

## 二、模仿真实的产研体系组队

入口在TRAE左上角，点开下拉，从「Agent」切到「AgentTeam」：

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSWibZfbS9EYvMnzPp5xehGgTexgFcDibGdsOSuCpEd5mTN0PMdhibRSMFYicyiaoqf33G9wSXn8Nl32WtS0uhsJ9qRcZpNAbxicelHkTY/640?from=appmsg)

我建了个团队叫「赛况编辑室」，平时我跟团队助理（Super Agent）说话，它去调度其他人。岗位就照着真实的开发团队配了六个，每个岗位我都交代了它最该关注的事：

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSWicTVJnl93NtABdz47FLXLKV0AnrePUdH0ibAk02DCwP7Hz4J7DJwaeQ2LnKRickZt3dlXqm9Vrlz25p3kEnoBwEEKJ8Hj0elu158/640?from=appmsg)

团队配置分成员、工作规范、代码仓库、云端环境四块：

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSWicQwAXicmicpiapT74somIcR2ukxHSJzDqXssLFWmSNI2WICgPzLpvLGCLLoRePichugT9GgrmO9KQKxDJB4R2akxA3saMW8LUcQKo/640?from=appmsg)

这条Agent Flow是我在对话里让团队助理建的，叫「逐节战报复验」。一开始只串了研发和验分的交接，后来扩成8个节点：6个岗位各一个，外加「确认产品范围」「上线决定」两个人工节点（画布能横着拖，图里只露出前几个）：

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/aNEfzwzDSWic5SU9ibtIewpfG6ZFjFIKIt0kGDJpJ0ZgnIicVDHrG8opvLQUGfzpf2Lmyib4bytiaNjV2ohGnuaGe27xHYfExn8TCaIOGrQGDkuE/640?wx_fmt=gif)

每个节点写的都是要「交付什么」：产品交「状态与范围」，数据交「来源与字段」，设计交「逐态画面与读屏契约」，主程交「可运行实物」，QA「独立复算并可退回」。两个人工节点各有一句强要求：「答复前不推进」「流程不得自行发布」。

一个人做产品，最容易偷懒的就是这两步：自己跟自己确认范围，自己批准自己上线😂 写进流程，就等于是相信机制相信系统的力量了。

用过Claude Code、Codex这类终端Agent的同学应该知道hook：把规则提前挂在某一步上，跑到那儿就一定触发，不看模型当时想不想。人工节点有点像这个，它是流程里实打实的一个节点，跑到这儿就停下来等人。这比在提示词里叮嘱一句「上线前记得问我」严格得多，也管用得多。

## 三、用Agent Flow，让每一步都有人把关

开头说防剧透要做好得过好几步，这回每一步都有专人盯着：Agent Flow把六个岗位按交接顺序串起来，每一步交什么、交给谁都写在节点上。前后一共跑了四次，下面按岗位讲他们分别是怎么起作用的。

**产品，先想到最难的那一屏。** 第一次运行我用的是一场有加时的比赛。产品专门加了个「第四节平分待定」状态，连第5个占位格都不给，多一个空格子，画面就和没加时的比赛不一样了。动画时长、进度条长度、本地缓存，它都列进了可能泄露的地方。

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSWibwcePyl0YJq2t7aTA8Qj1m6lz7Hz4XAQGysnKJ4SNBLyqibDxcJd4NX2SNg9GwmjnaecyQicJR0E43kXhTnWRyDYhicupRujSG4A/640?from=appmsg)

第二次运行，它还老实摆出了边界：懂球的人看到四节打平，照样能推出要加时，要藏这一层就得改范围，「我不动，最后汇报时再摆给你」。

**数据，不替我假定。** 我给的「138:135」没写哪边是主队，数据没有替我假定。整条Agent Flow也是这个脾气，一开场团队助理先跟我要样本，不自己瞎编：

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSWibzoJINj0uhIZicRek3vfIG8bw4LBepkSF3TOKuAFkBJTU1tIzgO1EdiaUJY8WwjhuAYS8v6jIShnhTeArIMIlFJ6yDHhwB6FVM0/640?from=appmsg)

**设计，一点都不能露馅。** 我给设计装了个技能，写清赛况长什么样、我讨厌什么、踩过哪些坑。它用赛况自己的点阵比分和队色出图，还给第四节那屏做了红线对照，打平那场和没加时的那场并排，格子数、按钮都一样：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/aNEfzwzDSW9j3K7AIibzU3mp3HCkoIiahZnxHEIFDJqQ7ONDDmtibpeFnicy7jWzdxiaxp9JDR6ng5WM7dGDZlAyYjn3b9zRmemtl08projia6IV8/640?from=appmsg)

设计的表交回来，团队助理转给主程前还自己对了一遍，比如把按钮「下一步」改回「揭晓」，因为「下一步」会让人猜还剩几步。

**主程，会说清楚功能边界。** 篮球那轮主程交了12个Swift文件，团队助理先把话说在前头：「云端没有Xcode……编译结论只能以你Mac上的结果为准」。换足球时状态机没复用篮球那套，我追问，主程交了份复用说明：要统一得改约300行，「建议单独排一轮重构」。

**QA，我最喜欢的一个岗位。** 建Agent Flow前我先派过一轮任务做网页原型，界面上比分藏得好好的，QA去翻源码，发现脚本里一个常量把四节比分全写进去了，判不通过。这个我自己大概率看不出来。第二次运行，它先是不签字：

> 不予签字放行——不是因为源码级功能缺陷，而是因为交付状态为「未编译、未测试、未装机」，关键项均UNVERIFIED。

自己审读时看错的一处，它也写成「过程更正」放进了结论：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/aNEfzwzDSWibHkD11lI6mJQ2ib2776PYrAWJSQ5UKj2R5PhtISAzGD23PzoMUwmqWiaM8UE9xzFW0mIvd8fXtrpbXNazyo8k5KpLEm4GFHicQxY/640?from=appmsg)

等我在Mac上编译、跑完测试拿出证据，它才签字，范围只限「装进你的iPhone自用」。

这跟我写文章的习惯是一回事：写的人不评自己，评的人只认证据。

**发行，最后一步挑刺。** 红线对照板的副标题写了「实际进入加时」，发行说「这本身就是剧透，只能内部看」。

这些活，我一个人做产品的时候，以及如果不是一个流程机制在起作用的话，one-shot做出来的产品很难关注在这些细节。

## 四、human in the loop

当然，有几件事还是得我自己来。

一是真实环境。12个文件放进工程，编译一次过，测试全过，可模拟器里一点开，揭晓按钮被底部标签栏整个盖住了：

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSW95DFtXm6smdOiad9rhNIZv39l1pLZfGESgQRTWdRa7EaAKNPdLGb05J2kHzTCqIYicwxWeBcSGVZ17gjiaPHibmCRFTK1TRlPwqjo/640?from=appmsg)

原因是我没把赛况最外层的根视图放进主程的知识库，它不知道底下还压着一层标签栏，团队助理把这笔账「记在移交材料不全上」。第一轮没修好，我直接把标签栏源码发过去才对。修完后一节一节点到终场，「加时」只在终场出现：

![](https://mmbiz.qpic.cn/mmbiz_gif/aNEfzwzDSWicaNCz92uB5bXJtqlG1L6bzj0FpqKglvPthGvgrmibnGic8VmdEPSZzoUR3HU9LyRsDm5FmBxSIerUfIvPiakfMajg1kp7wpuTCFc/640?wx_fmt=gif)

装进手机，打开东决G1，整屏没有一个比分数字：

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSW8burtsN2IoX3fze1frjmGFKgTazkhESeIyEiayYXcNZQ47YnvItFZsFicGUc1UE4ODBpwA3b9q0KuvLNbWNVeXtc2j93B4iaMExE/640?from=appmsg)

二是拍板。每次运行都会停在「上线决定」等我：

![](https://mmbiz.qpic.cn/mmbiz_png/aNEfzwzDSW9hKuIgKicO2HZDrEicXN7IC0dkClaIj9PRTneKicARzWCEQlkD4KWGv9GkcrlaDfSN2syNo4e9wlT2KIzRgab53adQhlex8dG3Ys/640?from=appmsg)

开头说审美大多体现在决策上，这一步就是。范围定到哪，这版装不装，网页发不发，它会把选项和建议摆出来，最后选哪个，等我说了算。

连岗位的规矩也是。第四次要发网页，「增长与发行」的设定里写着「默认不发布公网」，团队助理没有自己改，拟了一段改法来问我。我选了只允许TRAE站点，不允许其他公网平台：

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/aNEfzwzDSWicQvj6Mxxm6auIPUB5jQjVvZNgQLiboHxBk3gYCw1GiaC8ffiaZlpvl73xKB2wrvQ2rdEaa86e7yhbwVVicibm4IZLILB7LcUiaI0gok/640?wx_fmt=gif)

## 五、用Agent Flow跑同一条流程

以前我东拼西凑那套，每次都得重新交代一遍。这回团队和Agent Flow搭好，后面每次就是点「运行」，你可以像老板一样给团队提要求，只需要在过程节点做决策就好了：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/aNEfzwzDSW9V01tefZRo7WZHSKCgVF0BhMBK64qFSTq7A0YaHjMoZfqXiaZkS9BG4cicITTyeCjsYlbNCgz3V2vzV4ORKMOmZkOCNK6rUAlB0/640?from=appmsg)

第二次跑到一半，我把客户端整个退出，12分钟后再打开，多了三次交接，都发生在我关掉的那段。这是配好的流程在云端按规则往下走，到了人工节点照样停下等我：

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/aNEfzwzDSWibRYcDopsibvofRHYOMstZ39gD4p8DX2lGSxK4UHY171Gs1803cZupIwPp0RRnuzRNRg59Do6WIq6e81S2OarUf3kEXB0fGcOTE/640?wx_fmt=gif)

每件事做到哪、产出了什么，回来在任务总览里一眼就能看到：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/aNEfzwzDSW85MS8Xb7xRaldKqTkfWnKRPZ7c7AVrvcBQc7tdeVZsC7vicKfQqm36YSlLu3CW7vSuNINDScuu6j6FIjm09QqJwfTjXFvSfmks/640?from=appmsg)

第三次换足球，没重建团队也没改Agent Flow，我Mac上103个测试全过，篮球那31个一个没坏：

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/aNEfzwzDSW9gMGDPmapaWGYweg3btoGVhjRiaUQicHsXzJkkLj9cXYIrQbXic3AoY5BcWMOQNL0pNf6wrvPye2T5gg6pCVPyMa5Uag3LN5AicRM/640?wx_fmt=gif)

第四次做成网页，上线决定先列了五条剩余风险再给选项，我批准后，发行一键部署到了TRAE站点（链接放评论区了）：

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/aNEfzwzDSW9XCpTOGwXshVuNxRlNofPzzD3lGZouszuriaSanxCWhBEtkRzYloDFM21cG50Rj2R2rTiaUmSJaOzZkcrGibjIibDBuyAiaNlUfKEY/640?wx_fmt=gif)

QA又用公网地址把20个状态重走了一遍，没有失败（手动nice😉）

## 写在最后

跑完这四次Agent Flow，我觉得Agent Team最有价值的，其实是把一家公司的组织方式交到了一个人手上：岗位、流程、把关，关键决定留给人。 **现在一个人做产品已经太常见了，毕竟写代码的能力不再稀缺，但我也不觉得一句话做完一个产品是好事。human还是值得in the loop的，你需要在这个过程中表达你的审美，做出你的决策。**

**一句话就能让AI把App做出来，但想把它做好，你得先知道一支好的团队是怎么干活的。**

并且，我也能感受到TRAE做Agent Team，出发点比「一个人就是一个团队」还要往前一步：他们想的是AI native的组织该怎么协作，以后每个人带着自己的Agent，交接、对齐、催进度这些事让Agent之间去做，人跟人之间那些重复又没价值的沟通摩擦就能少很多。

以前上班的时候，我当不好主管，也带不好实习生，总觉得事情要交代得那么清楚，结果还常常不满意，又得反复沟通让对方改，最后不如自己上手。这回跑了四次Agent Flow，交接都发生在Agent之间：团队助理转材料，QA退回，发行挑刺，我只在两个人工节点露面拍板。放到一个小团队里，每个人管好自己岗位上的Agent，同事之间的对齐就变成了Agent之间的交接。界面上已经能邀请成员、让同事当某个岗位的导师、设置Agent Flow的共享范围，团队助理的工牌上也有连飞书的「IM连接」。

TRAE Agent Team今天刚上线，12月14日0点到20日23:59会员用户限免一周：会员在团队助理和个人助理里可以选模型，Seed和DeepSeek系列不消耗积分，其他模型正常消耗。入口在左上角的下拉里，切到「AgentTeam」就是。

TRAE下载地址：https://www.trae.cn/

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过