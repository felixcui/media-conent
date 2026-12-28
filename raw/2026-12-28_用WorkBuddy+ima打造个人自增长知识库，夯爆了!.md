# 用 WorkBuddy + ima 打造个人自增长知识库，夯爆了!

**作者**: 苍何

**来源**: https://mp.weixin.qq.com/s/qUssgD-jhxvMx4bz-m5vFA

---

## 摘要

作者苍何（第 642 篇原创，自述经验）演示 WorkBuddy + ima 的个人上下文工作台，全程不写代码：ima 建 4 个私有库分别放作品、读书笔记、收藏、灵感——分开存是因为同一句话在不同库里意思不同（收藏只代表感兴趣，认不认同看批注，讲过什么要翻发过的文章）。素材底座是他自己的数据：555 篇公开作品、150 多万字，读 62 本书花 285 小时、划 2589 条线、写 89 条想法，再把阅读量、互动反馈、健康数据和足迹交给 Agent 理解近况。

在 WorkBuddy 左侧「资料库」通过 Buddy One 免费绑定 ima 即可检索。他让 WorkBuddy 只从这四个库找一个选题、限定不联网不写回，先看库清单、从 7 条灵感里挑线索再读原文，最后出题《AI 写得快，审得慢：一个人怎么审 AI 写的代码？》；核对时发现提纲里的耗时数字是模型自己估的，要求删掉，再把提纲存回 ima（灵感 7 条变 8 条）。他特意交代「先别往回写」：怕模型估的数字被存进去，下次被当成实测数据。

存资料的原则是「在哪儿看到的，就在那儿存」；录音卡 c-one 转写后入库，ima 自带「AI 速记」可免费录 3 小时，新用户领 500 算力。

---

## 正文

苍何 苍何

在小说阅读器读本章

去阅读

这是苍何的第 642 篇原创！

大家好，我是苍何。

前段时间我还挺焦虑的，每天被新模型、新工具推着跑，忙得忘了成长，也忘了生活。

后来我跟 AI 一起梳理了这几年做的事，它建议我聚焦主线，把自己的工作流打磨好。

![image-01](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zw8bZHsVSaCicdXlf26UwUMqllibHpzHLD5YuEavgXjN6cfYzBcsye1NHDKfgu4PKdulJjnD4u3RLicOtOXZtVG9CgI28zCXt0lUQ53yTxpByk/640?from=appmsg)

那条动态发出去，很多朋友对我截图里的「个人上下文工作台」挺感兴趣。

下面就带大家看看，顺带聊一聊我是怎么做的。

先看作品集，555 篇公开作品，150 多万字，按时间排在一起。👇

![image-02](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBbXLeSjX1JyooRbtwtjUQshbD1q3jmBw4xHRO9aSfk7nibqjwv6jiaejjC16rCIaphcIDJ2icG1tXMmPpmHBJ8KToJ3Zgukda4icU/640?from=appmsg)

文章发出去以后，阅读量、互动数据和大家的反馈，我也会放进来。

回头改写作 Skill 时，我可以对照原文看，哪些地方讲清楚了，哪些地方大家看完还有疑问。

![image-03](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaCicdquvCRbf4gBGVgw3UB0PYkbqoIb6lEMiayedtK38icjXjic1L4aQRwytic5wV5MUAUlm2gos9xgbMndhmYkgDIGcFY4nLJIIpl4/640?from=appmsg)

再给大家看看我的阅读记录。

读了 62 本书，花了 285 个小时，划了 2589 条线，写了 89 条想法。

![image-04](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaD0bwQhwzPHUdWD4QOZFgibq7TK6LK8KsY1fSG0tkp27rsTvpNqsrRFlUk79FR0cibulZfSqD3eburibBJ3I9X7NdIpPiaHLCoqXibY/640?from=appmsg)

这里面有条两年前的批注，这次居然用上了。要我自己去翻，估计连翻哪本书都想不起来。

平时随手存的文章、用录音卡记下来的分享，我也都放进了工作台。

我甚至还让 Agent 参考我的健康数据和足迹，了解我最近的状态。

![image-05](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaC1lWIpAlfF9ibsicdohXJK9UuSH9GOqic6icQ7B2Pujr7m7hVPeKLFoNpze3A3HzmnaTRKnvDZib5WjXhaQx43KKPpB8ZTJwXdR4XQ/640?from=appmsg)

这两天跟朋友吃饭，一屋子人围着台电脑，看小互演示他是怎么收集个人上下文的。

大家平时都在用差不多的模型，凑到一起，聊得起劲的反倒是各自怎么攒资料、怎么用。

![image-06](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zw8bZHsVSaA7WynEpMoIlsuiaSR4HPqOSBKYOgaEu5CGlDs0DEpCyF1GyHB1PLw7yeTcmRFY3BF2Ilhwd9tKibXpyqd9IdjU49YxS7u61MFYw/640?from=appmsg)

我自己是开发者，写点脚本搭个本地工作台，倒也乐在其中。

可要是你就想把微信里收藏的好文章、群里收到的文件用起来，怎么弄最省事？

我试了下 **ima + WorkBuddy** ，整个过程不用写代码。

我在 ima 建了四个私有库，放作品、读书笔记、收藏和灵感。留意下，灵感库里有 7 条。

![image-07](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCfwFhjhoCwqILCicMg8uW9vkxZBtRib8bfkCuTpzvKNXPk8U6AvCictVZIswuiaWibwkCAIxy6D03Ce6N1XmL6iaNl6VQWX4gu5G0Zg/640?from=appmsg)

为什么要分开存？拿这次找选题来说，同样一句话，出现在不同的库里，意思差远了。

我收藏了一篇文章，顶多说明我对这个话题感兴趣。至于我认不认同，还得看我自己的批注。

想知道我跟大家讲过什么，就得去翻我发过的文章了。

![image-08](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCib5vS2wdRowrBX5RL61PExlia9dQQVUlkHowtibp4ticDy6th6HhekIC48eUdK0EUaexciaJzveYXqLyg9Dm8mkZ2X5upJXuATyjg/640?from=appmsg)

资料存在 **ima** ，有活儿要干，再让 **WorkBuddy** 去相应的库里找。

在 WorkBuddy 左侧点「资料库」，选 ima，通过 Buddy One 就能免费绑定。

同一个账号还能用腾讯文档、腾讯会议和网盘，积分也通用。

![image-09](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaD2BN0BvMEqol2N6Oib1npiamGHVFGxEvdwibDtia9YGprsgicDibZKPRCbAZAHbn89zmr4CafUuJAK4nMO5yw60KNhKjnFwicVnVZ38g/640?from=appmsg)

绑定好，再打开「资料库」，就能看到刚才建的几个库了。

![image-10](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDjj5troWL90O3kfjVv8MKePe7aiarXCnkiaJgiaOF0HibW652AzSXoxx7SBa9sDEKu5TIwRBGLmPmIYib63b8j89iclTMfLqf7Gjrrw/640?from=appmsg)

接下来，我让 WorkBuddy 帮我找一个值得写的公众号选题。

我特意加了个条件， **只给一个，找出最接近的一篇旧作，告诉我还有什么没讲透。**

范围也限定好了，只查这四个库，不联网，不翻本地文件，先别往回写。

原文和推断得分开，标清出处，找不到就直说。完整提示词放这儿了。👇

![image-11](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCzLaPGiajEYvibop2iaNQJWfjLIzWgibtIVZjnicBnNpqtZReaTqxBiaKl4UkUGwThe6E1icicaWBiadvmPdyREktcg7tJvOFsZOV4GpcI/640?from=appmsg)

这里有个细节，作品集里有 555 篇文章，这次检索用不着把全文都塞进对话框。

WorkBuddy 先看四个库的清单，从 7 条灵感里挑出线索，再去搜相关的旧作，读原文。

![image-12](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaC9XYEk46XiajUibH7KLPssiacmK913d2RibvGL2WpiagAFz7GnrzzSRIPNTCA4GPicSsc7cpwAcD5JRSvzicqIoy2kL0KqMYUO1ZGkiaI/640?from=appmsg)

最后选中的是 10 月 23 日的一条分享总结。我早忘了自己还记过这事。

大家看截图最后一行。

AI 写代码快了，人读懂、审完代码的时间可没少。碰上不熟的模块，还得先弄清楚来龙去脉。

![image-13](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaDGseNk83Jy9SqsiamYqmuaDeicUMCbvib7N4XrI62JqgibarBu2OibEX844jj4h1yOWVeZonCbSpPuicicr96Uyb55oywqHYyda4icAr4/640?from=appmsg)

接着，它翻出我 12 月 2 日收藏的帖子，讲 Claude Code 团队怎么做代码评审。

还有我 2024 年读《程序员的底层思维》时写的那句批注，「有方法论的成功才可复制」。

再看第 612 篇。我写到一个人做产品，最容易卡在判断上。可拿到 AI 写的代码，具体怎么判断？

它给的选题是《AI 写得快，审得慢：一个人怎么审 AI 写的代码？》

![image-14](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaATIeD1PTFTicDxEwqtoBGhq8n4hn21RUyQrH5RFIjc1ZiaYlYzMjdmB3eI7Mia1QuT8fm875icjnBJXfeVJaukbIibxWAiavjCAaURg/640?from=appmsg)

这题我还真想写。团队里有同事帮你看代码，一个人做产品，谁帮你看第二遍？

提纲里有个办法，把改动交给另一个模型，让它只列问题，最后由我决定改不改。

不过，第一版里有几个耗时数字。我追问出处，发现是它自己估的，就让它把数字删了。

核对完，我让 WorkBuddy 把提纲存回 ima。再看灵感库， **7 条变成了 8 条** 。

![image-15](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaBSJsJjsd59IAMzwuzstGUibJbn2yZg511DqvZicI6klvLn81U9FdGUibQLgheAcTLro85icxmSwmeR10UrLvgkA2IOJDXvUAT3zwU/640?from=appmsg)

为什么我在提示词里特意交代，先别往回写？

假如把那几个估出来的数字也存进去，下次 AI 再搜到这条笔记，没准就当成我的实测数据了。

至于平时怎么攒这些资料，我的原则就一条， **在哪儿看到的，尽量就在那儿存。**

微信文章、群文件、网页和本地文档都能存进 ima，手机、电脑上都能看。

![image-16](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaCDdiaGevxMpG1neQjTOEQIvAklia7j4wvPjBgxIxicHz8zRsHicO3OChNTRM8lOfMF44sxBl7bwBVKPUbVRxeZckPeKU63O6Aic3q4/640?from=appmsg)

资料多了，点「我的 copilot」让它帮忙归类。新用户还可以领 500 算力。

想看看同行整理了哪些资料，点左侧的指南针，就能逛 **ima 发现广场** 。

里面有高校老师、行业专家和机构分享的知识库，也有 Skills 和 MCP。

搜一下 MCP，还能找到我的《MCP 进阶之路》。

![image-17](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCWdYxdCG6nB3VUSCeKicibsQR6Cr72LyxF0cZXEiaIQWc3zRqllbSvdrrKsaQ4wqKSEkm4JItxjgunQkiaUyj30pvukGt6ibVjTxO8/640?from=appmsg)

这次用上的那条 10 月 23 日的灵感，就来自一段录音。

我用 c-one 录音卡，先转写到本地，再让 WorkBuddy 把内容存进 ima 灵感库。

没录音卡也行，ima 自带的「AI 速记」支持电脑内录和外录，可以免费录 3 小时。

![image-18](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaAIeBaicaBejEqRqRu6tibb9Yia7QftVKHxpt8IghDL17uDEGYglN4Z2nWSlWWQu6GmRyicufZbxT7DxTM4F8wfNLicJ2mOTrZibrDLE/640?from=appmsg)

听完一场分享，录音和转写稿就进了知识库。下次做项目，WorkBuddy 也能直接查。

![image-19](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaATLJHicwb3FJzY59aehQIjGrpm9GiaD1ZicsZ0PE4lia4J9cEMFfgFAnB2jCxOhAibGPXYRcxicwBWxvcot0eoeV7T8rYCtQhibiayK1g/640?from=appmsg)

想试试的朋友，可以先挑一篇自己写过的文章，再找几条和它有关的收藏或随记。

把资料放进 ima，再问 WorkBuddy 一句。

> 我在这篇文章里挖了哪个坑还没填？找出原文，再结合我的随记，给一个续篇选题。

至于四个库里分别放什么，我整理成了一张图，大家可以照着搭。

![](https://mmbiz.qpic.cn/mmbiz_jpg/zw8bZHsVSaCoHtbxz0tpyaNp4IiaWU9zUXibwntqtJWDia4AicA3XxLAfWTNbczqFGWc5XEFv1lff75Iqiaiaia8jjBccfptiaqRaib4ljGPjWjEibJtI/640?wx_fmt=jpeg)

写到这儿，我又想起前段时间那股焦虑。

每天都有新工具出来，光是挨个儿试一遍，时间就过去了。

10 月 23 日那条随记，跟 25 日写的那篇文章，只隔了两天。我隔了两个月才把它俩联系起来。

要接着写，我想从一个具体的问题聊起。AI 提交了代码，你得看完哪些地方，才敢点「合并」？

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过