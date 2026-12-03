# 面向开发者的Personal Agent，进化成了7×24的AI团队

**作者**: 刘聪NLP

**来源**: https://mp.weixin.qq.com/s/I-afOBT0qbiQc23p5aXjrg

---

## 摘要

Qoder 在“码上 2027 大会”上线 Qbot，一次给 10 个 7×24 在线、自主工作的 AI Bot。每个 Bot 有独立记忆、独立职责、可指定擅长的模型，并且能自己往下委派和交接，所以可以配出“一个总管带几个专职 Bot”的班子。作者的判断是 Personal Agent 正在分叉：一条是生活服务型的大管家，一条是从 AI Coding 长出来的重生产力团队，Qbot 属于后者——它的着力点不是让模型多干一点，而是突破个人注意力对多任务并行的限制。他自己搭的班子是：主 QBot 当老板统筹，底下按人和机器分工，用 Gemini 4 Carbon 的管规划开发、走 Codex 配 GPT 6 Astra 的写代码、专门查资料的、专管家里 RTX Spark 的。有两个实操细节：默认 Bot 只在自己带的云电脑上干活，要调本地机器得去那台设备上打开访问权限；授权之后出门用手机登同一个账号就能看各路 Bot 的进度。文章是内测体验，没给定价、配额和失败场景。

---

## 正文

刘聪NLP 刘聪NLP

在小说阅读器读本章

去阅读

大家好，我是刘聪NLP。

前几天看到 Qoder 说有 10 个新朋友上线，我还在猜是啥

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRPcmcjqop7xVFxFWCBj5BhRibueZ21F4vH6RqgzZLEIn6U5yxtFhiaeVacbwTUz3y5YEEnxo3JymqPiaXDj2EGhRJoias7Wppu3Ipc/640?wx_fmt=png&from=appmsg)

激动的去问在Qoder的朋友，原来是今天在“码上 2027 大会”上线新功能Qbot，10 个 Qbot，哈哈哈哈，我丢

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeROwLwjR7OusJbvskJDyqxiba6J6SiaGr1UriaCE9Gk5RYav4RqsaK9q5MpXY9hz7ouBokBxnJRc2EZoI0y77WfKBB9fXX2k61KaK4/640?wx_fmt=png&from=appmsg)

问都问了， **我就舔个老脸要了内测，**

这是一个7×24 在线、自主工作的 AI 团队，各自带独立记忆、自己委派和交接往前推，可以直接配出一个总管带几个专职 Bot 的班子。

其实，前几天一直在外出差，时间很零碎，

我也不知道怎么了，最近一上车打开电脑就晕车，之前是晕电车，现在高铁都晕了。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRNSPF1Acic2PmPlLUKVbCXIU1bP1dHU1XjU4bDaXniaINwv1H3N9miaCWHa72X1IqYsSpKmlfaKNbREAkZiciaq5vXvALaInzacIQaE/640?wx_fmt=png&from=appmsg)

但又不想浪费零碎的时间，所以真的很需要一个随身的开发团队了。

其实，从年初的龙虾，到各种 Work Agent，到这阵子很火的Personal Agent，再到 DeepSeek 提的Super Agent的概念，都在解决类似的问题，

但你会发现一个问题，大模型单次出活能力已经很强了， **真正阻碍效率的变成了我们自己。**

**再加上，GPT 降智、Google 变强，每个 Agent 可能各有所长，我们也需要一个AI团队来帮我们干活。**

就像前两天也提过，DeepSeek 在《Super-agent 设计探索》里写过一个观察，一个人通常只能同时跟进 3 到 5 个活跃 Session，多任务的上限，卡在人的注意力上。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRNp7ZQaJ7uEQknBAVszMkdDm4W1seR2Z9dicwEiaLkDDSIztsKzWhibcibRghIBJmoyNfa5y4iclXwI2Vh9BNdmJic1iaGJKIibJanf5H8/640?wx_fmt=png&from=appmsg)

并且，最近发现Personal Agent 正在往两个方向分化，

一边是偏生活服务或者单一大管家形态，一个全能助理帮你接住所有杂事，后台默默切会话推进；另一边就是从 AI Coding 长出来的重生产力路线，直接往个人专属 AI 团队走了。

Qoder就是第二条路线，和单一大管家最不一样的地方在于，你可以把不同模型的特长、甚至家里不同的机器直接角色化，拉出几个具名的专职 Bot，各自带着独立记忆和职责，自己委派、自己交接往下推，

**以前网上流行把多 Agent 玩成三省六部制，**

现在用 QBot，直接就能搭出一个主总管带几个专职 Bot 的班子。

这两个游戏，就是我在出差的路上，通过Qoder下发我家各种设备上 agent 跑出来的，

完美晋级时间管理大师～

上手也简单，把 Qoder 更新到最新版，点左侧就能直接初始化第一个 QBot，

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeROXFWxfsuChXibaHkgjYodCp7tumlPHZeekKFK1IQDagb5x9F4zoDNvxHZwuC30crB4N5JeWY6qZA4pGoeajZ3S7XajbRceD4hY/640?wx_fmt=jpeg&from=appmsg)

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeRMX9XpSxuRR214eBJC3anDuxhcWzGNbWRmUkY2NBrQZocXa1x1BSQRTekJ1ic0HdFFBzUfNBTNQPl3pgDicduWTx1wNjkMhIuB4I/640?wx_fmt=webp&from=appmsg)

建新的 Bot，可以在界面里手动点创建，也可以直接在主对话里说一句让它帮你建，不过初始化只能填名字和一句职责，细的分工还得建完再慢慢交代。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeRPqOu8MaIzs10DQ7nnbEk0spXgPHCELiaC5TA9PAgW6V0ptYWmCqbw8KgnGdqcxOIYnia3GyOJyhuLO9A53mQYYUQEoL34NicswBc/640?wx_fmt=webp&from=appmsg)

我这波按各家老板和机器起名，拉了支班子，主 QBot 当老板统筹，底下配了用 Gemini 4 Carbon 管规划开发的哈基米、走 Codex 用 GPT 6 Astra 写代码的山姆奥特」、专门查资料的哈基米南北路多，还有专管家里 RTX Spark 的Spark。

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeRM5icoE01MmGJ8BgiaMQbuxoHDZYfd0acMzREcRvXmuQCE5PUk9hLFaJnZkkC7mQT49115bibx8ICTUG3Vibht3lAOXSUgYjicmxnic4/640?wx_fmt=webp&from=appmsg)

哦对了，默认情况下 Bot 只在它自带的云电脑上干活。

如果想让它调度你的本地电脑，记得去那台设备上的 QBot 右上角名片里把访问权限打开，像我这里就把 MacBook-Pro 和家里的 RTX Spark 都授权连上了

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRPDbAZ4AGMCsic3XEPmEoRsfuicRVGcWKXzosXbJVXWicg9TNDG1OSCqwvBfcfPhZCtP1DQ8gXXibXsThZ3q1Jn4ReEQdUHsNKGaqI/640?wx_fmt=png&from=appmsg)

连上之后，出门用手机登同一个账号也能看到各路 Bot 的进度。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeRMcFgUoZyZI2qEnMX1ewcNok20XMdQ2OaOCpq47410L9R684ib9O2pPsDEOl14ygXhN8ZUN628lJKbiczoXkGp8F7FlotXx1ZKm8/640?wx_fmt=png&from=appmsg)

班子搭好，正好先试一把前面说的多 Bot 调度，

我只跟主 QBot 交代一句，让它们上本机试试各自的工具能不能用、做点简单检查和修改，会直接分给对应的角色

PS：为了截图好看一些，都在电脑端截的图。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRNwgXQGPuIVlOXPrQjF9XnClRBglwedyTDVicwj9jt2ibHl5QqJ8qheDxDd338kqGbqPQHqG1kypIibU7Km9PjOahpe58PSVXlKVE/640?wx_fmt=png&from=appmsg)

之前 Claude 团队的 Felix 写过一篇文章，大意就是大家用 AI 还是不够有野心，目标给得越高，越能激发模型的潜力。

所以要想用好 AI，就得当好老板，要多画饼，哈哈哈，我就直接跟主 QBot 说，

> 我们现在想要做一个 3A 大爆款游戏。你现在是老板，要激发起无穷的野心，给他们部署一些超高的指标。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRNOBOp1N6HBbMoXVNqvic1myTuWjAI8uPxXQTUvyLamJGBosN2kUDy3DS0LACI1XVu0WQytT4Vum3m5Tqo7gDWuk4o7oyCN1YM8/640?wx_fmt=png&from=appmsg)

**接着 QBot 就把开发任务同时分发给了不同的 Bot 并行推进** ，先看山姆奥特曼做的成片《烬行》，死亡细胞味。

第一版打开一看，主角和小怪全是用代码画的黑剪影，我跟主 QBot 吐槽了一句“视听效果很差，主角和小兵的动画都很差”。

**全程我只用对着主 QBot 聊，自己就去传话让山姆重改了，**

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRPSviaP6kJHZyalArnhbabfBsLFRCjp6rP7JcOtpzP7eFYPRGiaUYcBBCX0KahChsjDcrpHx07ScZFwf209LcJICJc4CAxEI3j9M/640?wx_fmt=png&from=appmsg)

重改的时候，山姆查到我 Mac 上本来就装了 ComfyUI，直接调起本机出角色和场景图，顺手还装了个本地 Qwen3-TTS 给旁白和 Boss 配中文台词。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeROfz7vrWyN6VetaEfibibFRcbXsBmIvAG7V67I7SNDkx2rHJdsc0XUW8UkV8kKs4YTIA837KvPuwpepmkgdoS2z9S98BuHep2kQI/640?wx_fmt=png&from=appmsg)

这就是 **基于本机的好处** ，电脑上现成的软件和模型它都能直接拿来干活，

再看哈基米做的《Styx Emberfall》，参考的是 Hades，Gemini 在氛围上确实有一手，主视觉一打开就挺像回事的，

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRMcEpft6gp6SfTcUnG9ia7kNjib4s7g3o9m1okLkXsqX329j7lDT5rtSFicum9zNIILFCG9oiaSXUCAXw7lW1AkZC8JrylJtSqmm2o/640?wx_fmt=png&from=appmsg)

试玩的时候觉得挥砍太素，插了一句让它重做刀光。

它把轻击三连、重击竖劈、冲刺月牙、Boss 大劈的刀光各自分开做了，还用本机的 ACE-Step 配了菜单、战斗、Boss 一二阶段 4 首 BGM，

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRMgNfXAvnDBPmbtXh0GpyXicamic9vhcraT8jqFibSYYbxrQxTPQkosJubOAVZY0v8nJNTbD8ibvtic2EUg7I0EiaLr7qRGKnFkA334c/640?wx_fmt=png&from=appmsg)

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeRPlzqjzo9ibnCZrgG4Ar5KOamt3tEv7S7zoTUWPr7Gib88Qs4AyiaTswn5cCDFBgiaq4DJva14DAwbNONAE1iaM5eWvcUASKTokFmXQ/640?wx_fmt=png&from=appmsg)

另外平时像固定看行业日报、定期巡检这类活，也可以直接跟 QBot 交代一句频率和时间 **设成定时跟进** ，到点它自己在云电脑跑完就会把结果推回对话里。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeRNA5naUg2AiadU0eqjK33DTpZrTZdj4wtouKBoicxGILMIMT6ZfCxTQ3iaJKo8pWr93icFLvZxHapZo427touibRgQIQnicu9unBicDSo/640?wx_fmt=png&from=appmsg)

最后，

这波用下来，QBot 最戳我的就两个字，省心。

不用开一堆窗口，把主 QBot 放前面统筹，

我只管定目标、偶尔画个大饼，剩下的派活、交接、收口它自己就能往下推进。

当然，现在还做不到彻底撒手不管，新 Bot 建出来得调教几轮，跨设备传文件也还得人手点一下，

但，已经可以节省很多项目管理的时间了。

站在 2026 年底回头看，

这其实也是 Personal Agent 和 AI Coding 交汇处的一个明显拐点，

也许是这种人定目标和规则，后台一支多 Bot 团队动态编队、端云配合持续交付的方式，

才能拉开体验的层次。

最最最后， **12 月 2 日至 17 日，Qoder 国际版和中国版的订阅个人和企业用户都可以免费领 1000 QBot 专用积分** ，快薅起来吧～

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过