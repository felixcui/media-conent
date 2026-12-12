# 从0到1带你速通Google Antigravity，最新版完全攻略来了。

**作者**: 数字生命卡兹克

**来源**: https://mp.weixin.qq.com/s/JQ46HMbVTNYuuIWl6LHPBQ

---

## 摘要

作者的态度有一个明确转折：Antigravity 刚出时他没推荐，理由是体验还不够；经过近三周高频迭代，最核心的缓存机制大幅优化，他作为 200 美元的 Ultra 会员，明显感觉最近两周额度耐用很多——“怒干了好几天，还剩 20% 左右”，于是认为到了可以心安理得推荐的程度，前提是你喜欢 Gemini 4 系列模型。文章顺带讲清了一个容易混的点：Gemini 是面向日常聊天和创作的产品，Antigravity 是专门为 Coding 和复杂 Agent 任务做的产品，两者额度目前分开计算；他专门夸了这一点，并吐槽 OpenAI 正打算把 ChatGPT 的思考模式和 Codex 的额度合并。安装形态上，Gemini 客户端内置的 Antigravity 和独立版功能、界面差别不大，但独立版可选模型更多。其余是完整教程：安装、配置、使用与产品特色。他唯一的抱怨是更新这么多版，还没有中文界面。

---

## 正文

数字生命卡兹克 数字生命卡兹克

在小说阅读器读本章

去阅读

最近Gemini的热度，真的是直线飙升。

连带着Google家的Agent产品Antigravity，讨论的人也越来越多了。

周活用户，甚至都已经突破500万了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWNMrIibAAhJoWtzP1eZ7Y8oHztwjgdtr9rm4ZJjxpj0rQyorkP0uoPk0D4CgE1DUjMAQwOibpSU4c253OOdCib6GGA7iaaDoBiaI9o/640?wx_fmt=png&from=appmsg)

老粉应该都知道，我之前一直觉得Antigravity真的一言难尽。

Gemini那么好的一个模型，配上这么个难用的Harness，每次用着我都替他觉得可惜。

不过呢，好在Antigravity最近更新的频率很高，几乎每天都有新版本，干了将近3周的超高频迭代。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqWRDcnHZmTGibkoq1Okq5of24SBfOexGPCtBSTtbRuf9Zpdhkdtura11EcsHuevg31HRB3uFSKBK1cNEgjiajWFJaKj836jJdjxQ/640?wx_fmt=png&from=appmsg)

最核心的缓存机制，也有了大幅的优化与提升。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqXDJicDwdPGDPzflnHsicC8chE90eEicFa9yomGVxQkx8f0Hqfz4zv0BARa5tQ4seicIgNZ3W2mqkYZyjdFkr302QGlIK7icxmgia4uE/640?wx_fmt=png&from=appmsg)

我是200刀的Ultra会员，明显感觉最近两周耐用了很多，怒干了好几天了，也还有20%左右。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWic2Bia7zJy50IdhE1bDU4Weic2ByB8BjO3QnoxKRDErLtyc1aqicMKWEtQSeyKBmVo0lerCTd2hCtIZcP5JeUH7iaM6LPLXkWfWOo/640?wx_fmt=png&from=appmsg)

到今天为止，Antigravity整个产品的体验终于我觉得是到了一个用着还不错的地步了。

正好这段时间，评论区里也一直有朋友催我，啥时候给Antigravity安排一篇教程。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUQ34ibIdCuBf5oVPrR3RZSckP48OpIicuoDxAOhR3uqOX7He6RThxQcpAkEDFJ39uDvvJoaibolQicBjPguqt8g7tic3icUJEXKkFUY/640?wx_fmt=png&from=appmsg)

今天我觉得到时候了，Antigravity我觉得也到了可以心安理得推荐给大家的地步了，所以如果你喜欢最近的Gemini 4系列的模型，也非常推荐你使用。

这篇教程除了最基础的安装、配置和使用之外，我也花了一些的篇幅，来给大家讲讲Antigravity这个产品，一些自己的特色。

希望对大家有用。

话不多说，我们，开始。

一、安装

想用上Antigravity，目前有两种方式。

第一种，就是直接下载Antigravity的独立客户端，目前Windows、Mac和Linux都支持。

链接在此：https://antigravity.google/download

进去之后你会发现，Google给了你好几个东西可以下载。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVzGpULIDzK9gA9JfYPfeic5uDFJp0N5oFiauRvnicqd6u58rpxC9NIx1KZXrAJDialL4B6icquiatDcbZfQ8wMB1X7Zvy4sJRIslmH8/640?wx_fmt=png&from=appmsg)

大家根据自己的电脑系统，下载第一个Antigravity App就行，下面那些CLI、IDE版本，咱们都不用管。

第二种，如果你已经下载过Gemini的客户端且你是Mac用户。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqWNdcbib6RDl9cuMHcryxkLjvuSfzF5nbvNK44TSibJFWvxWn1jLIPytUc57d3rPgCVPrs1bQTaC9w3ibic1ILialDcMMic5dSADI93g/640?wx_fmt=png&from=appmsg)

点击Gemini客户端右上角的这个按钮，就可以直接切换到Antigravity的界面了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVhjLgOXTFXeWa25Kpk2VHO8Q7ZzTD5fx3WzFB7ghickOo1uom0fegoibejwictqxj9dMxj8mTaJZwYSF2coKve1OxkELF0XH75KI/640?wx_fmt=png&from=appmsg)

这里我也再简单解释一下Gemini和Antigravity的区别。

其实跟ChatGPT和Codex的关系一样。

Gemini更多的是面向我们日常聊天、创作使用的产品，而Antigravity则是专门为Coding和复杂Agent任务做的产品。

而且目前这两个产品的额度还是分开算的，这点真的好评。

隔壁OpenAI那个大聪明，最近刚开始准备把ChatGPT的思考模式和Codex的额度合到一块去，就真的挺烦的。。。

希望Google好的多学学，这种东西就别学了。

Gemini客户端里内置的Antigravity和独立版的在功能和界面上基本上差不太多，但是还是有一些差异。

比如，独立版可选的模型更多。

所以，这次教程呢，我们还是以独立的Antigravity客户端为主，我也比较推荐大家去用这个独立的客户端。

二、认识界面

安装完，登录进去以后，你看到的就是这么一个界面。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqUIYvH2drfPualBAz29yHbroicJiaibH8ibqwBXgglslViaDPpciatFQianZXmgmOAG2cxZX8s1KP7DeyzVyGWSsnsEgaRSJNia7JCBgwU/640?wx_fmt=png&from=appmsg)

这里我还是得吐槽一下Google，都更新这么多版本了，到现在居然还没给Antigravity整一个中文界面。。。

不过好在，平时我们能用到的按钮其实也就那么几个，多点几次也就熟悉了。

实在受不了的朋友也不用慌，这一趴的最后，我也会给大家推荐Github上的汉化项目。

先简单带大家认识一下这个界面。

中间就是我们跟AI对话的地方。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWP13MCVLtx3UG43XlfCsoicbAdMQG8YGmb24XGnTqjD6RVSvicncfM1rYfVHMpDgb1YMHzdLcTh8JGVxHEHR8wsNrCwvmS1ic5Q0/640?wx_fmt=png&from=appmsg)

左上角有两个比较重要的功能，一个是自动化任务，另一个是插件。

自动化任务的具体用法，咱们放到后面再讲。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUT9M6pIZWtMRdYMiclfM7WHdcvTBAIoBaGZYiarT8fHePz262Qr2OkLY6yhFQLfGpicK6YT9CuibiakQXic57mjJnia5tH4VBxcQjIUo/640?wx_fmt=png&from=appmsg)

先来看Plugins，点击进去，就能看到Antigravity的整个插件商店了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVSGjIicicH7VQPEhuV5NNmlyZvbzWeibbOJgpvB9lhdXRPr5AkSet9CbBibMnQDNKfrDK3icoA7mkNN379XBlsC8ez2kPeJWYhXnL0/640?wx_fmt=png&from=appmsg)

这块的使用逻辑跟其他Agent其实没啥区别，安装插件、导入Skills啥的，大家应该也都比较熟悉了，我就不多展开了。

下面的对话列表，默认是按照任务的运行状态来分类的。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqX7cicnV2K5YNVrql2z4kBX4wXF6Hs80AtMcyk5FnXxuRBDdIJ8AcLYpprxWxLG9XwcicPjEiaXueWMpYbNFiaVrwpK0C7SE4R3qdc/640?wx_fmt=png&from=appmsg)

你也可以点击右上角来切换、比如选择Project，就能够回到Codex、workbuddy都一样的分类方式，同一个项目里可以开很多个独立的对话。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWw39A6IFmGat1FKa0iaTTOWTa25vPOldJWIM9xk7NIO8FEZzUeLP9UfOUV0XEceCGeYZ6QOYC9QmZuhKXI9wia3XuxytXZ9ApOo/640?wx_fmt=png&from=appmsg)

至于怎么新建项目，除了左侧边栏，也可以直接在中间的对话框上方，点击New Project，选择一个本地文件夹作为你的项目目录。

如果是一些零碎的小任务，也可以选No Project。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUfs9zM5skSng9Noq6icwkHcbHvCULkExW31fSBj80AXStsVQk6PdsO3iamKN37N4rtvNVhyFx7W5vPIlghuvkjmJBqibO2htMyCs/640?wx_fmt=png&from=appmsg)

如果你的项目有Git，旁边还会多出来一个Work in a New Worktree的选项，也就是新建工作树。

就是让Agent在一个独立的工作目录里干活，不影响你原来的项目文件，也方便多个Agent并行开发。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqVK7hqlCXZNgXkvbBKYesiajDefkHahPWhwDcqrZJpFtMiaIQ9yC68HR1H1MBIN7A8Lq3wdT8OuuewH7oqadQgfzetyHyqZDbSibY/640?wx_fmt=png&from=appmsg)

Codex在这块做得还蛮好的，会自动清理旧的Worktree，但Antigravity目前的清理机制还不够完善。

所以，如果你没有什么特别的并行开发需求，咱们日常直接用Local Checkout就行，有并行的那就无脑Worktree吧，开个定时任务没事清理一下就行。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqUFx3gQm9TDRejmY9BTQLv5psAsCyUa9wsoxcUjKuRUicNvSo95XdVZWwQwxFnT02xLBf3jdIyQM7cJOtdHMwyzfGaDg3KgRqss/640?wx_fmt=png&from=appmsg)

然后，我们来说模型。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqX2SpFziasTg1ZwXlRibm7E7iaHkygj0SsUaMjmWmw4srQW1DcZFb6ibcOHQuKrImhXvEE5PZDmwiboK5YYhIqEaoLZtEd87licbQRrg/640?wx_fmt=png&from=appmsg)

Antigravity有个很香的地方，就是除了Gemini自家的Neon、Carbon和Hydrogen之外，如果你是付费的Google AI Pro或者Ultra会员，还能用上Claude Sonnet 5.5和Claude Opus 5.5。

至于模型的思考等级Low、Medium、High、Extra这些，根据任务的难度来选就行，我自己一般都是High，偶尔xhgih，因为Gemini的模型幻觉稍微严重一点，多思考一下比较好。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqUJmboicjDMtJwJcGjViaqdVIGnmIEPvK8Xia7hPVNDPrR5678TyVMjfWyf1vNmrK8yMoibndIlbFviahs354lYfRhpFBbUEgjGPUno/640?wx_fmt=png&from=appmsg)

这里还有一个特殊的选项，叫Orchestrator，也就是编排模式。

你可以让一个更聪明的模型负责规划和审查，让另一个更快、更便宜的模型负责执行。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqXeoplFlOXNhfqicNN256AtXcfEx1yibTMGibCZbtibmVg8XIjZkDBfKgAiat3TuLBkmia8xjvibVGj1QXdFGJSUyx6Woj0xXMhZib9H6s/640?wx_fmt=png&from=appmsg)

理论上，既能保证任务质量，又能省一些额度。

不过呢，理论归理论。

因为两个模型中途会频繁的来回切换，这时候就会导致，之前的缓存失效，大量已经计算过的上下文，需要重新计算一遍，反而更更加费额度。

甚至Google这个草台班子，你在途中改模型的思考深度，都会导致缓存失效，因为Antigravity目前将 `thinking_level` 放在整个Prompt前缀的开头，所以改变思考深度都会导致100%的前缀缓存失效。。。

所以现阶段，我极其不建议大家使用Orchestrator这个模式，还是建议大家直接用Neon就够了。

然后就是大家比较关心的额度了。

点击模型菜单里面的View Usage，就能看到自己还剩多少额度。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqXxJOxt3YATVEqW0YsCvicQBiaIqyuVHl9xvcLswGwjRXkcF1aHL7z5gD17RdxeibF7MgghhZibd16q6esneWOWYSzF22pibz1j8QPs/640?wx_fmt=png&from=appmsg)

目前比较烦的是，Pro和Ultra会员，都有5小时额度和周额度，即使是200刀的会员也有。

然后就是权限。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUwGW00icJy3XsEkzzMfQDvzLY70JvqI7wnmSOVV5doriajL3QdibYpIE1qVNIlRrMxEJC4pNichYSVuHv7ibC2TJibqmMbyvENmrPicA/640?wx_fmt=png&from=appmsg)

目前有三个选项。

Request Review，相对保守的模式，动不动都需要你来点审批。

Auto，AI会自己判断操作的风险，碰到风险比较大的操作再来问你。

Turbo，基本就相当于Codex的完全访问权限，可以直接操作你电脑上的所有文件。

我一般都直接选Turbo，省得点来点去的。

当你正式开始一个对话之后，右上角还会出现几个按钮。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWesyrXKsEW3VH0L8VPfmMrCwFg6njQWhlibMFa1eiamibELKcf9xQjgIJBvK1EOrck6Cn2iaj45wqI0xNdSg987C7eDauLDYb1ibS4/640?wx_fmt=png&from=appmsg)

第一个，点击可以看到当前会话的更多操作，比如重命名、置顶、归档、远程控制、分屏等等。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqU1BXdcQsryGrPx1F0tSBDSMRIpwxkOib3z2uaN7OMYSicXavfCibuSibM9Z3Jgia4npCkwNDBewogDTXleqMUpQo1HmKx59WuzXBd0/640?wx_fmt=png&from=appmsg)

第二个是Overview，也就是当前任务的总览。

你可以在这里看到AI改了哪些文件、启动了哪些子Agent、有哪些正在运行的后台任务，以及生成的开发计划和各种产物。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqXpEm3oaibnXrZtf6OQwLXRiadI38fwDgo3r6Sn2dhoXyPclJgxTeL64ONtqbXOMgH2ug12rvvnPZzFbMS66npCNpm3ofWjZ83lA/640?wx_fmt=png&from=appmsg)

第三个是Side Panel，也就是右侧的工作面板。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqXiciaBf1O332gdTlRx1KUXlUicIoibBGM3oKZyJiaL2kY491AuZt1k67iafWQSSkXxF2XKYKhc04icJeLoZuQAkv24BydUv1a40YII7U/640?wx_fmt=png&from=appmsg)

你可以直接在这里打开文件、查看代码等等。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVl3UlIqykUpYuykG4EB0gtokXh57P1OcqgEytcvn2MjgQaB3gjOEfwQQbycU0Tlkf7UpG70rFicrxgR3ognstc6jKfuibFqKGtw/640?wx_fmt=png&from=appmsg)

那如果你想装一个汉化项目，已经有大佬做了一个Antigravity的一键汉化项目。

可以直接跟你的Antigravity说，帮我安装：https://github.com/antigravity-cn-community/Antigravity-Chinese-Localization

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUnUqN67OIYCE94R9Gar60IJyZFdHIYGnaVZQ6zgXUYsZNkBbQBpr7rF8kdxicYic5eWq5JzDQsoD1ia61HRuUqVgoKORxPJr0Kbc/640?wx_fmt=png&from=appmsg)

OK，界面基本就这些东西了。

三、修改设置

我知道很多人已经急着想上手玩了，但是咱们先别急。

还有几个设置，我强烈建议大家跟着我过一遍。

点击左下角的Settings，进入设置界面。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqU5FIp3xCp3whF9K5fsS8f3JUaqGNVzLMiagQd2ZJOO0ibgiaKeD5yRus9tcjiagk93tl8JRC6Ikb47D5851M15Tib30s1tyiaAtMYU0/640?wx_fmt=png&from=appmsg)

先来看General里面的Interface Layout，也就是界面布局。

这里有两种模式，Knowledge Work是知识工作模式，Software Engineering是软件工程模式。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVib4UpqRwVsLma0685YSsKsVJp7ibenhSGFS8fO3CSUk7vg6HmkIJQjyicBZO67icrRwLnjKwRXRPibhsRGyfQ70vZE4ypA9icjcHQs/640?wx_fmt=png&from=appmsg)

如果你平时主要用AI简单处理一些办公任务，就可以选知识工作模式，整个界面会更加清爽。

软件工程模式则会保留完整的思维链和信息。

我也给大家做了个界面的对比。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqVIicIl1iaKHcIHpcDYrPJ8NfH6xxskKHia5ZtSOMRBibHRSSQnADMUia322JIrOkvL19qtgqSEXec56FITtr1IwOibpnpDOXkVLrlW4/640?wx_fmt=png&from=appmsg)

大家根据自己的使用习惯来选就行，后面的教程，我还是以Software Engineering模式来给大家做演示。

我们接着去Application应用设置里，把Prevent sleep这个防休眠的开关打开。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVU4H8JFAC6tnmokK6xKCWyM6O3clDzaUsHiaibCA79htZNcibibeh0raawdcqWT5U3EkbviclgOM8ib9t9cYzaYwL1reQ3GnpJN2cUg/640?wx_fmt=png&from=appmsg)

如果你平时还有用手机远程干活的需求，可以顺手把下面的Enable Remote Control也打开。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqXRibRFyYHXsMiaVsbly1ESCibv1kfemGPQkOlAXRb85xMedRib5RTF9gf0UXgtPvgzj8T74WFzjYgR04iaKG6B3H3TFkV7DE8Q0BBQ/640?wx_fmt=png&from=appmsg)

然后进入Appearance外观设置，找到Conversation steps，这个是用来控制对话过程的展示详细程度的。

这里我还是挺推荐大家把Default默认模式切换成Verbose详细模式。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUgBHO859mqk12JuV0M8Bx2VQ3qt9M46bEF0pBnNO7TCEibtibpfaPUxxSk10EiaxibnjYOtYWFhufoZibyPGiczbW9oE469cHYP297E/640?wx_fmt=png&from=appmsg)

改完之后，AI中间的思考过程、调用了什么工具，你都能看得更清楚一些。

不然这货经常自己在那闷头库库干了半天，交互感极差。。。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqUKZZQOAGfJUksYSUIoldoMxcLrQHYMWauMXmib4MO4SL8geheibeoibAzEibPrCAKznUGLKLeVh9wzxvN6THATndFvHVqZhRM2tYA/640?wx_fmt=png&from=appmsg)

再往下翻，展开Advanced Settings高级设置，打开Context and Quota Indicator，也就是上下文和额度的开关。

这个功能社区里之前催了好久，Google前几天终于给加上了。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqUia1MBZicgMQao4bVeBfuIA3hA0zDUu89VtCib8DFMwYxOkgWy0bVFenkFetO62Zqb0CGM0hFVD2ErBzu8wy313qeV4OrVGeJAmA/640?wx_fmt=png&from=appmsg)

打开以后，就可以直接在对话框右下角，就能看到上下文用了多少，点开还能看到自己的剩余额度。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUj0BXpbcxsyw6NOOSPjoUKuM3dvxY1niaY9gxCtxBBovAt993WPthOrg3Mia9MpKenLWnh5zyEjR0COnoic9d9GUyOCzl9TIxv0k/640?wx_fmt=png&from=appmsg)

方便多了。

四、做个好玩的东西

现在，我们终于可以大展身手，开始搓东西了，我用一个非常简单的小任务，来给大家看一下流程。

先新建一个项目文件夹。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqXrkxyeB6Er2ylibI5jrXjEQbaGXacIHLMx60OVDvHiaJP9gbA99dGWqA0qPsrO1ktUokKGBiaMoMiafsia9ovbD40BD6mcib1cUPfkc/640?wx_fmt=png&from=appmsg)

为了整点好玩的，我提前用AI生了张图，把奶龙和坤坤融合了一下。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqXzsI5RE7U4OR2jcfyP6WILRZNB7ks2UUyQibExU2EuZicbN6bnfVibmVSGMdoNkkG70LGct6thw37DicT0zZAibQibN8SylckMUAEOA/640?wx_fmt=png&from=appmsg)

顺带提一嘴，Antigravity现在已经可以直接调用Nano Banana 3来生成项目里的图片素材了。

这里先给大家介绍一个我现在离不开的斜杠命令，/grill-me。

Grill me，翻译过来就是拷问我。

这玩意其实就是那个Matt那个爆火的Skill，Google直接在Antigravity里把它做成了内置的斜杠命令，Meta家的Muse Code也内置了类似的/grill。

本质，其实就是我之前经常跟大家聊到的苏格拉底式追问。

你只需要给AI一个大概的想法，它就会开始反过来问你问题，帮你把自己的想法和需求彻底理清楚。

我直接把奶坤的原图扔进去，选上/grill-me，然后口喷了一段需求过去。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqXSicOR3ibT8MVPDD8mAA9zCUfeIP1a0cCZR3E3KpMr79674AAgQYRbwbKrlyWZ6L6LydTdoGmGPAqzIUzbmbBOZJh3EEsVDp1V4/640?wx_fmt=png&from=appmsg)

然后，它一口气问了我6个问题。

每个问题它都会给你几个选项，并且标出它自己推荐的方案，如果都不满意，你也可以直接输入自己的想法。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWs1eqibicnxQlctTPQsHdEXt7LHZz1MvrkF8HTwgKTuLxiarrRf1Q1w2Dn7nUjAhITh4tzRek14UJibweC2ic1dLh47AxxyZ8qM3PQ/640?wx_fmt=png&from=appmsg)

回答完这6个问题之后，它就开始库库干活了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVoJsWhGibL4DCor258fcvMwsSzOpqS0PVr0n9tSJxhrXrrAPoicpS5Ric0oofufkMonJN8JicEzzvd4qCfBJ6klU2TNhNvtK2CtE4/640?wx_fmt=png&from=appmsg)

最后，给大家看看，这位奶坤的效果。

五、进阶玩法

刚才用到的/grill-me，其实只是Antigravity众多斜杠命令中的一个。

里面还有不少挺有意思的玩法，也是我觉得Antigravity比较有特色的地方，值得单独拿出来跟大家聊聊。

在对话框里输入一个/，就能看到所有可用的命令了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUuwWW7icjpVic8WeRLgHic1fXFhg11qE449n07FHhiaKNR9ouvXg0g8PuibAEibBsbw5QOawUSDxnLsqApPKOzBHibh3feGaOppYeicZw/640?wx_fmt=png&from=appmsg)

/migrate-agent-settings

一个专门用来迁移其他Agent配置的命令。

如果你之前用Claude Code或者Codex，有一些Skills和规则，直接用这个，就可以把兼容的配置打包成一个插件，迁移到Antigravity里。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUd1eFUJGcE0jNkTUPnTQhcYDLb7qZE4wHOFHGbx32NhmUv8IPDzHVtHoyzdDw1L4ToBf2mF8mfWxib4vCLO6efKkLxZ20DhSyo/640?wx_fmt=png&from=appmsg)

相当方便。

/swarm

前两天，我也给大家推荐过这个。

就是Antigravity的蜂群模式，直接对标的就是Claude Code的Agent Teams，可以让多个Agent分工协作，同时干活，做的可能是我觉得整个Antigravity里完整度最高、效果也最好的功能。

用一个项目来举例子。

比如我们内容团队一直想做个素材库，把过去两年在飞书里积累的素材、前端Case和各种有趣的选题，都整理到一块。

所以，我们就可以直接把/grill-me和/swarm组合起来，然后就口喷了这么一段话过去。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqXoGXPicHdyjHM9kgNicm5jGq16PUVwiaKUialugWSAwHxJtjUknicgCOqrBabX8wAOgRdemqU3TqicBxT4bWAM9SnAJOsZx5HQAtibYc/640?wx_fmt=png&from=appmsg)

老规矩，拷打完我之后。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqVNc86HlToTPEXupIoUbHKtKEPp4KwNpXyaWvK46YB29lXNcQCwmFAhicBmq5yVgXy3vHO7IQbwa9GXRZLugz5VCTrKdpKf5Qgs/640?wx_fmt=png&from=appmsg)

Swarm就正式开始干活了，一共拉了5个子Agent出来。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWhgHic4vBHzASgS91TB13ia96skfNOfAicVg5Kl7HMWIoxUFg2ozb2ViarMM3YpryGQLRdjDoZgRkOVfH3y0jQI6wY1OABfJiagc5M/640?wx_fmt=png&from=appmsg)

在右侧的面板里，我们还可以实时看到每个Agent的工作状态。

这玩意叫蜂群模式，可视化做的特别有意思，还真给你整了一窝小蜜蜂出来。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWyFAV4qJkHr6fOKbcDblibEXYhujvMhpuChuJFkrVqjR5MjOJtLmTyjuYQVib2J58GuAQJs7M5u45F9djbY9SXRwRDkkfLn4XZM/640?wx_fmt=png&from=appmsg)

中间那只叫Coordinator，主要负责拆任务、协调其他Agent。周围5只各有各的分工。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqWlW9U5zEGOmt9BccIeIYw38UEst04FUAlYJ1NqZ5oLaKyL2z8J1eJwa6siatFKMbhPQNnSWru4gIL5lg7zDWr07g4mtayQOa4Y/640?wx_fmt=png&from=appmsg)

整个过程中，点开Overview，就能随时看到每只小蜜蜂在干啥、活干到哪一步了。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUM6XzibpQQCqTUc9DSHXDCAhzPgdVcDAEeR6fNpYjRRnRn1efY14kg46Uce8xPjVhocFmksicicL1krkX3piaHtClVV8ibjlLwVZcs/640?wx_fmt=png&from=appmsg)

并且你还可以在Graph里看到调度的连线可视化，如果是稍微复杂一点的任务，那个连线就非常的震撼，每次我看到时候，都觉得巨爽无比。

比如长这样的。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqW83icmYjsMPsbckIxic7OhecZnWDQM6KS6IYwAFnIib2ps3HsoRiaHpQxTPmSODmTvxf4kdV2HKAzGgKjwwgiajfPhltrJqQOdgLPA/640?wx_fmt=png&from=appmsg)

/swarm还有一个非常有意思的玩法，赛马。

比如你想做一个网站，那你完全可以让5个Agent同时去做5种完全不同风格的前端，最后你直接挑一个自己最喜欢的就行。

甚至技术方案、产品设计、商业策略，都可以用类似的思路，让多个Agent独立出方案，再互相辩论和验证。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqWtCdb60usAZVl2aoLyFIlSa7nS18DbCJgVk1zfbvT7DGLuVsPODYaOwlonHo5saxGDialBwEXMQF4MuNE2UywicZKJg6UZ2FTQw/640?wx_fmt=png&from=appmsg)

当然，简单的任务就别这么玩了，毕竟烧的都是你的额度。。。

/run-workflow

不过，/swarm虽然很好用，但有些事情，其实并不需要一群Agent天天开会商量着干。

比如，回到刚才那个素材库。

素材库虽然已经做出来了，但是我们过去两年在飞书里积累的大量历史素材，还没有整理进去。

而整理素材这件事，其实是一件流程非常明确的事情。

先找到飞书里的所有文档，过滤掉已经入库的文档，然后阅读每篇文档，提取里面有价值的Case，分类、去重、下载配图，最后写入素材库。

整个过程，你甚至都不需要一个Coordinator去思考应该怎么分配任务，因为怎么干，我们早就知道了。

那为什么不直接写个程序，来管理这些Agent呢？

这就是/run-workflow。

你只需要口喷一下你想要的工作流程，Antigravity就会直接帮你写一个Python脚本，用代码来控制Agent的调用、并发、顺序、循环，以及各种条件判断。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVl6tpGzPLv3VdFSGqA4kGfS0upDHWIXQZw3stAYHneibZYI4JSIu1JEjBeMTkXpYMA7Faz5FHy2pe6K6symjDJq1qyicwwWHNc4/640?wx_fmt=png&from=appmsg)

它很快就自己写好了脚本，把整个流程拆成了5个步骤。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVNKtia4hN0a2FxlVicw0WEZKNA7VfIXdvCicr6C0IQ4CoQThR1qQUD4fw5HxMKbicF9Z50j5JnhKJ8ibia4IScxMmsZmLbkyhTDkDng/640?wx_fmt=png&from=appmsg)

而这块，也是我觉得整个功能设计得最妙的地方。

**它只在真正需要智能的地方，才调用AI。**

比如获取飞书文档、过滤已经入库的文档，这些事情，传统的代码就能做得又快又好，压根没必要消耗Token让AI去思考。

但是到了理解文章内容、判断哪些Case有价值、给素材分类、判断两个素材在语义上是不是重复的时候，传统代码就很难搞了。

那就在这个环节，直接拉起一堆Agent。

从右边的Overview可以看到，14个子Agent正在库库干活。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqWkia3Xxqfiaefk9icXNugbSZxYDczWX9FKNqqI7LEJV5zawFvbNaobicv97J3ictEAWcAPFkYbHuyhichxruw8RbZg85Gdpcydw7TicI/640?wx_fmt=png&from=appmsg)

而这些Agent甚至都不需要知道其他Agent的存在，它们只需要干好自己手上的活，然后把结果按照规定的格式返回给Python脚本。

等这批Agent干完活，程序就会继续往下执行，下载配图、合并数据、同步到飞书多维表格里。

整个过程，什么时候需要AI，什么时候需要传统代码，什么时候需要并行，什么时候必须等上一步做完，都由程序来控制。

而且最爽的是，这套工作流最后是可以直接存成一个Python文件的。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqUArdu7dlKmCkx356WIlLKVHXr28x9GKoFbZRWZPQ4AJsVY1eY7fVVpF6iakaNg6pO3PlYmp4gYMauaxTzYYK3aQNlHhW56yicBs/640?wx_fmt=png&from=appmsg)

以后我们飞书里再有新的素材，直接把这个工作流重新跑一遍就行，甚至都不需要AI再重新思考一遍这件事应该怎么做。

所以，/swarm和/run-workflow虽然都是让一群Agent来干活，但两者其实有一个非常本质的区别。

**/swarm是让AI管理AI，而/run-workflow，是让代码管理AI。**

前者更像是组建了一支项目团队，后者更像是建立了一条由AI和传统程序共同组成的生产流水线。

确定性的事情交给代码，不确定性的事情交给AI。

我个人非常喜欢这种设计。

/boost

这个功能，我愿意称之为Agent层面的深度思考。

大家在Vibe Coding的时候，应该都遇到过一种情况，一个Bug，AI来来回回修了十几轮，死活修不好，甚至还会陷入自己之前的思维惯性里，或者在做一些深度研究的时候陷入了死循环。

/boost的思路，就是引入多个拥有独立上下文的Agent，接力死磕同一个问题。

一个Agent提出方案并执行，接下来的Agent独立审查、寻找反例、修正方案、重新测试。最后，主Agent还会独立验收，必要时再开启新一轮迭代。

相当于在模型的推理能力之上，又通过Agent的协作机制，额外增加了一层推理能力。

比如我们这个素材库在做的过程中，就是有一个bug，怎么修都修不好，于是我就上/boost了，然后就顺利解决了。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqUpyJZ8B4kVZd34F6XibuKibMRYQGsJREGYiajofut5p8YHFgicxvDJcGscPSZcYIKiab22K50m7KV0FRYibSEtSVhR0TicHTD29asLlE/640?wx_fmt=png&from=appmsg)

如果遇到极其复杂的Bug、算法优化、架构难题，或者一些单个Agent始终搞不定的问题，可以试试这个功能。

/teamwork

如果你有一些特别大的项目，需要Agent连续干上几个小时，甚至好几天，就可以试试/teamwork。

可能有些朋友已经有点晕了，怎么又来了个多Agent的命令。。。

那我就用最直白、最直接、最不绕弯子、最不废话的方式帮大家区分一下。

/swarm，解决任务的广度，让多个Agent分头干活。

/boost，解决任务的深度，让多个Agent反复推理和验证。

/run-workflow，解决流程的确定性，用代码来调度Agent。

/teamwork，解决任务的长度，让一个Agent团队能够持续数天，高质量地推进一个大型项目。

![飞书文档 - 图片](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVOVI4j75Hen4twZoetlt5vfE1dE7pHPiatTbibtTGgOlFPF7QHsRjM2ZYh1oPDqu8En7IDia1OKfB6EogaaAPGKq4FKia6oxVuhibA/640?wx_fmt=png&from=appmsg)

长程任务其实有两个特别大的问题，一个是错误会随着项目推进不断累积，另一个是上下文越来越长，Agent逐渐忘记自己最初要干什么。

所以/teamwork引入了两个非常有意思的机制。

一个叫阶段性审计。把整个项目拆成多个里程碑，每个阶段都有独立的Agent负责审查、找反例、验证测试结果，甚至检查其他Agent有没有偷偷篡改测试来完成指标。

另一个叫上下文交接。通过文件记录项目的进度、决策和成果，让拥有全新上下文的Agent接力干活。

相当于整个项目可以持续推进，但负责管理项目的Agent，可以不断换人。

如果说/swarm给了你一支AI项目团队，那/teamwork甚至给这支团队建立了一套管理制度。

Google Research在11月13日公布的一项研究中，研究人员就借助/teamwork，证明了信息论领域悬而未决了13年的Courtade-Kumar猜想，甚至用Lean 4完成了机器可验证的形式化证明。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqW6gsOhgOTpIen41zf0SasrvgLWJCUQWUnrzaOpnYPuIJsVJsicHum2d73DR7wG6S1m2qXuDHvNgweCjeFzuxPiby11ZXeWNbehI/640?wx_fmt=png&from=appmsg)

当然，/boost和/teamwork目前都仅向付费用户开放，而且非常烧额度。

大家量力而行。。。

/browser

Antigravity把浏览器操控单独做成了一个子Agent，你甚至可以让几个子Agent同时开着不同的网页，分头测试。

像刚才做好的素材库，我就可以让它自己打开网页，把所有的功能和交互都实际体验一遍，再给我录个功能演示视频。

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqWwy5jlnmh6V241E5bdViayQBdibVhzzX4z1ZibMzjianx7vg9xVcBoicmTSj6UTMOGOac1Mu2VWpNNEM7SmT0DuSDeE9c4Ficbssbas/640?wx_fmt=png&from=appmsg)

直接放效果吧。

/automation

这个就是Antigravity的自动化任务功能。

你可以给Agent设定一个任务和执行时间，让它在某个指定的时间，自己去干活。

因为我们每周都会开选题会，也会不断积累新的Case。

所以，我用/automation，创建了一个自动化任务。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2jjfQoZLoqVNKozfFLNbLKRr1suO97XVbsF3br51E0Odq7YXsLClHj8TOFrnI6hliaIVibsy8DrUQWZuf3eRnkbw2bNx3hkeLMkWvCzP0oXOg/640?wx_fmt=png&from=appmsg)

这里注意一下，还需要去左侧的Automations里面，把这个任务启用

![](https://mmbiz.qpic.cn/mmbiz_png/2jjfQoZLoqULwMXT0iaba2mj8cBibom7zqehekGpFg0LaSicsXFblwxicFkop81XWh1F6GexuuDDNfE2emhW8w1hia75dVM034OJyu1xt5HVjMEs/640?wx_fmt=png&from=appmsg)

OK，至此，咱们的素材库就算是做完了。

后面再把它部署到我们自己的飞书中台，公司所有的小伙伴就都能用上了，这部分我就不在文章里展开了。

整体差不多就是这样了～

至此，你也精通Antigravity了。

写在最后

其实写完这篇文章，我自己还挺感慨的。

今年2月份的时候，我写了第一篇Codex的教程，那时候的Codex才刚刚有桌面应用，很多功能都还不完善。

然后就看着Codex开启了爆更模式，几乎每天起来，都能看到它又更新了点什么。

就这么一点一点的，变成了今天我用起来极其顺手的一个产品。

而Google这边，经历了大半年的跌跌撞撞之后，也终于靠着Gemini 4 Neon，重新回到了牌桌上。

虽然现在Antigravity的使用体验，还有一些草台班子的地方，但整体来说，我对Antigravity还是蛮有期待的。

毕竟，模型已经足够好了，接下来就看Google怎么把这么好的模型，做成一个真正好用的产品了。

也希望再过几个月，我能在文章里面，非常开心地跟你们说一句。

这玩意，现在用起来是真的爽。

最后，希望大家，Coding愉快～

以上，既然看到这里了，如果觉得不错，随手点个赞、在看、转发三连吧，如果想第一时间收到推送，也可以给我个星标⭐～谢谢你看我的文章，我们，下次再见。

\>/ 作者：卡兹克、可达

\>/ 投稿或爆料，请联系邮箱：wzglyay@virxact.com

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过