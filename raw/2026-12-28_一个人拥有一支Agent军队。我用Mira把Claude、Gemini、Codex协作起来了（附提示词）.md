# 一个人拥有一支 Agent 军队。我用 Mira 把 Claude、Gemini、Codex 协作起来了（附提示词）

**作者**: 成峰

**来源**: https://mp.weixin.qq.com/s/8fQs1MRDrOs_H6hbB6NRog

---

## 摘要

成峰（产品向教程，推广 Mira 工作台）把 AI 分三代：对话；Agent（能动手，但「跑了几十个会话根本点不过来」）；第三代 Agent 协作——一个 Agent 去用另一个 Agent。他用的 Mira 是「不绑定哪一家」的工作台，能接 11 款 Agent（Gemini 在里面叫 Antigravity），可选登录自己账号用自己额度。协作两种方式：①写一个 skill 让它们自己互相调用——他举例「做视频」：Gemini 照资料写稿存稿子.md→自己开会话找 Codex 做 3D→再找 Claude 剪辑→做完来找我，拿不准先互问、定不下来再问他；②同一会话里换模型接着做。还能把 Agent 升级成 Bot（「助手」）：各有自己的上下文、规矩和 skill，可指定「可以调用」谁；他建了「公众号数据」「选题」和一个「董事会」Bot——别的 Bot 做关键决定先给它看是不是在浪费时间，选题挑了 5 个它划掉 2 个。手工边界只有一句规矩：要花钱的、删了找不回来的、要发出去的，先问我。他自述几十个 Agent 干活时自己只做两件事：定目标、拍板；手机 App 能看能回，活还在电脑上接着跑。结语是「以前学的是怎么用 AI，往后要学的是怎么指挥 AI」。

---

## 正文

# 一个人拥有一支 Agent 军队。我用 Mira 把 Claude、Gemini、Codex 协作起来了（附提示词）

我最近用 Mira 做了很多东西，这就是一支“军队”嘛。

我有 Claude、Gemini、Codex、豆包工作，还有其他的 Agent。

豆包工作帮我搜索数据。

做视频，Codex 做 3D，Gemini 写稿，豆包配音，Claude 剪辑：

![图片](https://mmbiz.qpic.cn/mmbiz_png/7e6H2ZjkupxEGdOu9ghvMqzhKeenAbadJK4NAsmUdwN0jIILHUuibcHqSwbiaBwrWB1xVmKVrgNMTnweQBFYWmZd3kphctiaib1H0WzHTgTicVias/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

以前，这得一整个团队来做。

**现在，我一个人就够了。**

**AI 进化到第三代，玩法全变了**

**第一代**是 AI 对话，也就是一开始的 chat 模型。

我一次盯一个窗口，问一句，它答一句。

**第二代**是 Agent，也就是能自己动手干活的 AI。

我交代一件事，它自己就能做完，会话就越开越多。

比如 Codex，一开始用，挺开心的。但用多了，就发现一个问题：

**我跑了几十个会话，根本点不过来。**

**第三代**是 Agent 协作：一个 Agent，能去用另一个 Agent。

模型之间能协作，会话之间也能协作，我才顾得过来：

![图片](https://mmbiz.qpic.cn/mmbiz_png/7e6H2Zjkupx8XicyiaGNeUyVnrksUYaSGIyvW8Gm2JBEVGs3EOfog80XUAgALWsTweWUcHQnd531gvBouVqWmQsaRNncITn70o96wK0VIAfD0/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

Agent 用得越多，越会走到这一步。

**一个 Mira，装下 11 款 Agent**

想让几个 Agent 协作，先要放到一起。

Mira 就是这样一个工作台：**不绑定哪一家**，11 款 Agent 都能接进来。

我在一个窗口里，就能用上 Claude、Gemini 和 Codex。

**我现在能直接召唤无数个 Agent，上限就是我电脑的上限。**

这真的很爽。

**第一步**，去官网下载 Mira，装好登录，Mac 和 Windows 都有。

**第二步**，点左下角自己的头像，选「智能体」，挑你要用的，点「安装」。Gemini 在里面叫 Antigravity：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/7e6H2ZjkupzQTjLjLQNNBhKgwuYzg4mweAJE9EPYVZQKPs190Ize9W7zVuwBl30ItQV0PrKZoqbkNkaW98b1pE6uicSKy3MEXAoiaaXj71q4w/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)

**第三步**，选用谁的额度。

我选的是「Agent/Model 账号」，登录自己的账号，就不花 Mira 的额度。

没有自己的账号，也可以直接买官方的 API 额度。

**Agent 互相协作，不用我传话**

**Agent 互相协作，说白了，就是一个 Agent 做完，直接把活交给下一个 Agent。**

比如做一条视频。Gemini 写完稿子，自己去找 Codex 做 3D；

Codex 做完，再去找 Claude 剪辑。

协作有两种方式。

**第一种，写成一个 skill，让它们自己互相调用**

谁负责什么、做完去找谁，都写在里面。

点左边的「会话」，再点左上角的 +，开一个新会话，把这段话发给它：

帮我建一个 skill，叫「做视频」，让三个 Agent 互相协作：

Gemini 写稿：照我给的资料写，没有的别编，存成「稿子.md」。写完去找 Codex。

Codex 做 3D：照稿子里写的画面做，存进「素材」文件夹。做完去找 Claude。

Claude 剪辑：照稿子把素材剪成一条视频。做完来找我。

要找谁，就自己新开一个会话，把活交给它，不用等我。

有拿不准的，先互相问；还定不下来，再来问我。

以后要做视频，就说一句：

用「做视频」这个 skill，资料在「\_\_\_\_」里。

稿子写好，Gemini 会自己新开一个会话，去找 Codex：

![图片](https://mmbiz.qpic.cn/mmbiz_png/7e6H2Zjkupy2iawibGaia2NzNal88hibEPialXUAsthLTdrpxk0BialibCGX3xUqkI77V7abqpiczWoR3ibC4FqEWqL1BKiaxvflnbtdHYWOONk2ib3LNU/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)

**第二种，在同一个会话里换模型**

点输入框下面的模型名字就能换，前面聊的都还在。

比如先让 Codex 想一个 3D 开场画面，再换成 Gemini，照这个画面写开场白：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/7e6H2ZjkupzmnUWCoLI4ansgSYNQAVHuIxibCA5VEpJj89AxMficXib3ibRfuKbibxd8yibdy0RDV0NF22p8LmvuvmU44GDWMqhGxRdZjIEK03tDA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)

要好几步才做完的，用第一种。

只想换个 Agent 接着做，用第二种。

**Agent 升级成 Bot，知道自己该干什么**

有些任务是长期在跑的，以前都是杂在一起的。

在 Mira 里，我能把 Agent **升级成 Bot**：一类事一个 Bot，分开放，很方便。

这是我真的很喜欢的一个功能。

每个 Bot 都有**自己的上下文**：管什么、守什么规矩、会哪些 skill，它自己都记着，每次开工都带上。

Bot 在 Mira 里叫“助手”，背后还是 Claude、Gemini 或者 Codex，哪家拿手就用哪家。

比如帮我看公众号数据的这个，左边跟它聊，右边是它自己的职责、规矩和 skill：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/7e6H2ZjkupydGmNHSdiceaoeX97Hib2sVPibd14uEDxyNI4lmqVOatqh0ET3tAoewXcMcpoNkBInJfiajcoG1AxfNVZBabsnEUJJJS7Cnb7xYvA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=5)

建一个也很简单，点左边的「成员」，再点「新建助手」，写一句它管什么，选好模型，点「创建」：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/7e6H2ZjkupyBUILiboEEJkW3TXkNqjnVME0xia6PaWicaOFTZUk1DxibkBRxUDLOhDsLJ6TsREsWAw7W8F2ibbicpvicj2aAgaudYCkqAPI20IqlMQ/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=6)

它能用哪些 skill、花谁的额度、谁能用它，也在这一页选。

再把要求发给它，横线上填数据放在哪个文件夹：

你帮我看公众号数据，数据在这里：\_\_\_\_。

以后我让你看数据，就看每篇文章的阅读和转发率。

哪篇突然涨了、哪篇不对劲，挑出来告诉我，再说说为什么。

它会记成自己的规矩。下次我说一句“看看数据”，它就知道该看什么。

挑选题也一样，我再建一个，两边各记各的。

**Bot 之间，也能互相协作**

一个 Bot 做完，能自己去叫下一个。

“公众号数据”看完哪类文章转发高，就交给“选题”，照着挑 5 个题。

点左边的「成员」，打开“公众号数据”，在「可以调用」里勾上“选题”，点「保存」：

![图片](https://mmbiz.qpic.cn/mmbiz_png/7e6H2ZjkupwRl3ve7D56Ax40U92Aic9lYeTiaVg0B0wLABm5r4Ftw6PGGV3CBMDJ6U9Q22zI1Ku1ZP6ZOIq813Tib12j1LgpdLxXwsJDliciabOY/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=7)

再点「消息」左上角的 +，选「创建频道」，把两个 Bot 拉进来，说一句：

@公众号数据 看一遍这两周的数据，哪类文章转发最高，讲完交给选题。

选题照着挑 5 个题，发给我。

**我给自己建了一个董事会**

我现在很喜欢做一件事，就是盯自己的注意力，因为我是个注意力比较分散的人。

那怎么盯呢？我建了一个“董事会”，它也是一个 Bot。

别的 Bot 做了关键决定，都要给它看一眼：

**这事是不是在浪费我的时间。**

“选题”挑了 5 个题，它划掉 2 个，留下 3 个给我。

建法跟前面一样。建好以后，把这段话发给它，横线上填你的目标：

你是我的“董事会”，不干具体的活。

我今年最要紧的目标是：\_\_\_\_。

我交代一件事，你分给合适的助手去做，做完汇总给我。

别的助手做了关键决定，你先看一遍：帮不帮得上这个目标？帮不上的，告诉我是哪件、为什么。

再打开“董事会”，在「可以调用」里勾上“公众号数据”和“选题”，它就能给它们分配任务：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/7e6H2Zjkupx39O0R6iaM3VL9BHl1VovTb1ErSDkYwHnlSlgeYLeyKke0rFiagRA8o3VAmAlbTWbhvtOvPHtFhgvyx7cOoVedWCxswYDBGDMYw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=8)

**大事，等我拍板**

几十个 Agent 各做各的，我只做两件事：定目标，拍板。

现在很多任务，我只要跟“董事会”沟通就好。

它自己会去分配任务，做完再汇总给我。最要紧的那几件，我自己开会话做。

哪些算大事，我提前说好。这段话发一次，它就记成规矩：

以后，要花钱的、删了找不回来的、要发出去的，先问我。

别的你自己定，把理由记下来就行。

拿不准的，它会列好选项来问我，我点一下，它接着做。

比如两个 Bot 都在盯阅读和转发，没人管涨粉，“董事会”就来问我，要不要补上：

![图片](https://mmbiz.qpic.cn/mmbiz_png/7e6H2ZjkupwyiaSFb9QYb21prVnfaamibjpAGxCias3UvRYpCCYezRibt9EtFiaxFW0bXIw6q7qibxo8bzwuCKL9XG9mowtwHRhTZwy9W7wvaR6ZY/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=9)

离开电脑也行。手机 App 打开就是「消息」，在手机上就能看、能回，活还在电脑上接着跑。

**一个人，就是一支军队**

以前学的是怎么用 AI，往后要学的是怎么指挥 AI。

**一个人，加一支 Agent 军队，就是超级个体。**

想试试，就拿手上正要做的一件事，让两个 Agent 协作一次：一个做完，交给下一个。

超级个体，就从这里开始。