# 分享一个超好用工具，让Claude、Gemini、GPT和国产模型完美协同

**作者**: 刘聪NLP

**来源**: https://mp.weixin.qq.com/s/Hsc44P3IIphCKHGmqEr9xw

---

## 摘要

Mira 冲到 Product Hunt 日榜第一，作者的用法是把它当多 Agent 协同台，解决两件 Orca、T3 Code 这类偏写代码的多开工具串不起来的事：一是跨模型接力，二是统一算费用。几个具体能力：不需要先充值，支持自带 Key（BYOK），打开自动只读导入 cc-switch 配置和本机 Claude Code、Codex、Antigravity 等 CLI，不改原配置，聊天和代码都留在本地；内置“全网数据”插件，打通 X、小红书、抖音、B站、GitHub 等 61 个平台 266 个接口，查到结果才按次扣费、空结果不扣钱，抓回的原文和链接直接存本地；支持多宫格同屏做模型 PK；老项目可以直接从 Claude Code、Codex、Cursor、T3 Code、Orca 的工作区导入接着干；跨会话上下文是通的，前面调研、后面改提示词，中间换了智能体也不用从头交代。他的实战是一屏分四路并发：一路去 X 和社区扒一线大佬的提示词套路，另外几路扫近期火热的案例，素材齐了再在同一个窗口里换智能体开跑。

---

## 正文

刘聪NLP 刘聪NLP

在小说阅读器读本章

去阅读

大家好，我是刘聪NLP。

最近不是Google Neon 又好起来了嘛，GPT6.2 Astra 拉成一坨，我前两天还在评论区说了这个事情，

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeRO3Iewlb6N8icxHlZz1sXsTbIb6ibH20w7aQKEkBAGvp5DhXVwL5EfFTg9F7bdMbhH8XuvQSiaQicnFKcvV51OfHEicC65lQdY6GVn8/640?wx_fmt=png&from=appmsg)

其实，你会发现，现在AI 模型迭代太快了，今天你厉害，明天他厉害，

在绝对实力的面前，没有忠诚可言，哈哈哈哈。

前段时间，卡子哥的一个 X 也是爆火，很直给的分析了现在御三家模型的效果和 harness 使用的感受。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeRNXG1S4UYtNJicE70KAusgZgicoKicOYkArCTk84cg34rzVr8ku7ADviahCPKUphf01JTy9r7pOEFlUcWOwmTtzKSDrviaUkaIxpy5A/640?wx_fmt=png&from=appmsg)

我本身国内外模型都用，你可以看到我这里有多少 agent 工具，

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRNmsib6EAq9EqWn76EkeUicn8NAibhQSQcs0qAZ06mlic8icu2jBibjWGMyXA7zNHWUdsqNNBBqcsnnA3tKp2MHrop2mBFCBasC6HGu8/640?wx_fmt=png&from=appmsg)

那如何把这些 agent 工具完美调度起来呢？用起来更舒服，或者发挥更大的效果？

前段时间有很多爆火的工具，比如 T3、Orca等等，但我昨天刷Product Hunt（PH）榜，发现一个Mira的工具冲到了日榜第一，试了一下，有点好用，

特此分享给大家。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeROg7V00mWX9xo0icTbmibxx3lEsMvAzJP2iaTuuWlRiaN65u2lYwTbZjHicsUM08WicVcl8q2jdicraBQTykiaAPRWQt8W0Uwr3PnvdxeM/640?wx_fmt=png&from=appmsg)

我说它好用，首先是它解决的了我多 Agent 工具协同、多模型 API 接入的问题，

你不需要先充值，支持自带 Key（BYOK），打开自动只读导入 `cc-switch` 配置和本机 Claude Code、Codex、Antigravity 等 CLI，不改原配置，聊天和代码全留在本地，

**当然，内部也有按量计费的模型，能用上Claude Fable 5.2🤫**

还有里面还有全网数据打通，打通 X、小红书、抖音、B站、GitHub 等 61 个平台 266 个接口，查到结果才按次扣费，空结果不扣钱，抓回来的原文和链接直接存本地，

我以前还专门开了 Grok Heavy，找付费接口搜小红书，找 case、找选题，开了好多接口，这下子都不用了。

还能可以多宫格同屏进行模型 PK，对我这个老自媒体人来说，有点刚需。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeROyMYUuUDXRaxiaDIzqRg4YswRYnpJP6z90e5H6o2QlwHZ8qvRBnjOcpIrpV2GXRSjU5ANVQUibO8euE1dvoeXRWEfz0ttVsXLKI/640?wx_fmt=png&from=appmsg)

其实，你如果平时纯写代码的话，用 Orca、T3 Code 这类多开工具其实挺好使，也能把几个终端放一屏，但它们主要还是偏写代码本身，

像全网找参考、跨模型接力加上统一计算费用这些没法串在一起。

下面来看具体使用。

一开始使用，先接环境，装完打开按引导把已有模型和本机智能体勾进来就行，不用重登，也不会乱动原来配置

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRMWqZtOHeXLI11BA3AlGlwK2LXfo8AEyNs75Dd5ZBQcdnDOqQtq5bgHC2lTLz6uN9uNVltCk84axczA8BXOibJtvoVNGGRGXvps/640?wx_fmt=png&from=appmsg)

以前在 Claude Code、Codex、Cursor、T3 Code 或者 Orca 里跑着的老项目，工作区点加号也能直接导进来接着干，

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeRMdQGUGbpKmoRia4uF7yZRmptHNlGDInbhH0xyxEk03JicOXxO45y70l13qh83EwyCbfibrpU1XaLgXnpyHlypnaVTcr73j3SJ2x8/640?wx_fmt=webp&from=appmsg)

然后，不知道大家好不好奇，就是用一样的模型，别人能搓出很炫酷的 demo，

我常用的方式就是扒一下全网高赞玩法，然后总结出来提示词套路，再套用到自己想实现的 case 上面，效果会好很多，

**像现在在 xAI 的土豆姐 @poteto 就经常分享带 AI 写代码的实用技巧。**

## 让模型有更好的表现

在Mira上你可以，直接先去插件里面把「全网数据」打开，按搜索次数计费，不需要其他乱七八糟的API Key了，直接消耗 Mira 额度就行，

![](https://mmbiz.qpic.cn/mmbiz_gif/oUDMrTdAeRORicdCOCAkiauq7a3LsP2KfFUFHsqibpGxMeGNfVlZfNnZZEP3Dtx2Vc7amRjwYJqeGu1J4usxgqtcWVPOicBz8RU0ice8lyjLtvtc/640?wx_fmt=gif&from=appmsg)

我直接在 **Mira 同一个窗口里分屏拉起四路并发** ，一路去 X 和社区扒一线大佬的提示词套路，另外几路扫近期火的 3D 游戏和 Code to Video 案例。在一块屏里一口气盯着 4 路的进度，确实非常爽～

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeRN7gCp4QETKrVxZ075IAl2tebxYYicEH2Fg0lOLTaeVRGsh09wegzZUTics1iag5CwuOcsicdQwt2wZfibWqTVS2cChRYHicLeQICYQU/640?wx_fmt=png&from=appmsg)

跑完这些会话和材料，就是下面优化提示词的关键。

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeROY0nPEjsrKticprZWtKxFIHOjPVcYwduBAqCaJuJc5vIMe1mBKvxX8UUgOPPk55E26QsEB6GbUC4kDuNIHjMlotHMd8ZCy013I/640?wx_fmt=png&from=appmsg)

素材齐了就开跑，点开输入框底下就能选智能体，平时用自己的本机账号或 API Key 就行，想试别的模型，最上面也能直接切 Mira 个人额度，

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeRM4qVr4ohvVtzicUF3icn1GCRhYrjbhBpuGojy2JqWkSC0CNiaAbtCaCkvUBibGGcurHk8NqogqagOztdFISxCxjzRqmoQN986QlPM/640?wx_fmt=webp&from=appmsg)

**我们开始对比测试，比如做一个物理拆迁《老厂区拆迁队》的3D 小游戏，**

如果光丢一句想法往往不够，有没有把一线的方法和技巧用进去，最后出来的效果会差很远。

我在 Mira 里新开了一个本机 Antigravity 的 **Gemini 4 Neon** 会话，直接在输入框里 `@` 了前面抓完留着的 **全网数据插件使用咨询** （里面存着刚扒回来的土豆姐 @poteto、Boris Cherny 这些一线大佬的实战方法）和 **AI 3D 建模爆款作品调研** ，让它先结合这些方法和技巧，把原版提示词加工重写了一遍：

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeROvC21p2gib59kENibTiaa9NbF4QMrzY5k2xO6jh7rpmR5DZmRModicvnL7stpBicCg1hCHwzNaic5UKVic5kw0dfbOevCEnTMsmVwwxw/640?wx_fmt=webp&from=appmsg)

加工前后到底差在哪，直接看下面两版提示词的对比就很直观了。原本只是笼统提了个想法，加工后把物理和美术的硬条件写死，还加上了自动脚本跑数据检测和独立子 Agent 看截图挑刺，

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeROjDxeeeHe5H80u1bEVVqIEefspqv2oKRaNIkTSfR79icEUP50ozuicRtc833tO3eKxH3U8a95SBSSJpLvm5s70uibicbED5zNniaDs/640?wx_fmt=png&from=appmsg)

就算前面调研和后面改提示词开了新会话、甚至换了别的智能体，在 Mira 里上下文照样是通的，不用从头交代。

接着我就把改前改后两版提示词丢给同一个 **Gemini 4 Neon** 一起开跑，

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeRPqGEcyCcFWibia7VR4aR2GoFUHcNR7KJUXbQXF8uRYo17ryuPSBZDAQibC5mRMMhduHyms1TlDkO8w8EF1LUXssIgK2rdMcabWRM/640?wx_fmt=other&from=appmsg)

这游戏主打实时物理拆楼，对比很直观，优化前代码 6,785 行，看着像灰白平地加棒棒糖树，一炸砖块还会乱飞升天。吃透调研后重写到 9,500 行，补齐了工业园区远景，整体建模精细了不少，物理效果也更真实，炸断底层的承重柱，整栋楼都会按重心坍塌。

模型本身没换， **只是借着 Mira 把全网跑出过爆款的前辈经验直接搜回来，顺手 ****`@`**** 进提示词里消化了一遍，成品质量就直接拉高了一大截。**

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeROAkbkmOXRkarzvOcHx9LIhibKYbMC3cQFiaic2TFZcFtMYZOGZHIkOT6cEb6orggs8xDWaIsSuVx683rvibvRT78C66tiaeIQbNSBU/640?wx_fmt=jpeg&from=appmsg)

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeRPIEPmaMicnLDgI1PpQG2ZzeT6okkWA069Aa9k0TIicTicFVjJUUzHEUwTl8wFEQgbg79qXxIMmLUticcW4dicU2mibPC8VtnB2BBlyc/640?wx_fmt=jpeg&from=appmsg)

直接看优化前后的视频对比，

**同** 样，再来一个《近地轨道 404 号观测站》，也是在 Mira 里 `@` 同一份 3D 调研把原版提示词加工重写一遍， **这次交给我们国模一MiniMax M4 来跑改前改后两版对比。**

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeROeloPibBVPgdVBR3iaibjfMibWlaoGeLicSnic4HiajC4upT8iaSkZ3tPz1gaa3iads98XYOvcmGduiczBGWv4IE0yk2YF9Se1HUSvdibmDc/640?wx_fmt=jpeg&from=appmsg)

这款是第一人称太空舱探索游戏，先看加工前后的两版提示词对比，

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeRMJrYTyoFsywp0dkia4u9qAwlcDHvmDLyME1gI3brAjE0z3WOSIlhR1noK0NVWyHnjYiaCHfzsfSnlqx1rW9En7aduCohdrONl4w/640?wx_fmt=png&from=appmsg)

说实话，M4 原版做出来的效果就已经很能打，

结果接入调研后，优化版代码直接从 4 千行涨到 1.1 万行，整体材质和光影精致不少，还加上音乐，视听效果好很多，大家可以点开听一下，

两版同场景放一起对比就很直观，左边的场景材质比较素、日出也有些过曝发白，右边优化后舱内和窗外细节丰富不少，日出光线带着真实的大气散射，看着舒服很多。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeROuhsia3OqHdicgwuYrYLoIb9QxjicGpgWg3dnXxQhq2ndlKaXE10VrCOHjTiatbOe62foYI22kNWo1c4rNFFjIdIHDdrbYgsjujo0/640?wx_fmt=jpeg&from=appmsg)

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeRNbicsU4PnoiaSMWqxgbvbrwS8dwib82t1WqQ3I8zyZeH6VShxn4icibTBMfopLB8nul8VwmeiaRrGniaabktEicgRtFxjiatl5iaI9o60AM/640?wx_fmt=jpeg&from=appmsg)

## 多并发同屏测评

还有我们前面说的 **多并发同屏测评** ，这个功能对于我们做模型测试的很实用，

因为经常会测试几个模型之间效果的差异，如果在不同的 Agent 工具里，或者在一个 Agent 工具的多个对话里，切来切去会很麻烦，

比如，进行国模对比的时候，把 **MiniMax M4、DeepSeek Flash、Kimi K3.1 Pro、GLM-5.4** 这四个模型挂进同一个分屏窗口并发跑，各自进度到哪、做出什么成片，直接并排对比着看就行，

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeRPKPGWapibKaHSbziaiaaXXC5QeW3h3ibM7r9lnTukeknONoGXALeQKMNjy92jGzY4rPspNM8Kicre10ZnrKkEnVodGcNQVHs6DSLnA/640?wx_fmt=jpeg&from=appmsg)

比如，你可以看到，DeepSeek Flash 最快 2 小时交卷，虽然有个敌人不会转向的小 bug，但画风和完成度挺高。Kimi K3.1 Pro 跑了 3 个半小时，整体挺稳，枪械建模算里面数一数二好的。GLM-5.4 还是老样子雷霆大思考，硬磨了八九个小时，好在最后的效果不错。MiniMax M4 两个半小时左右交卷，也算是最近的国模新王了。

所以你直接看四家横屏同框和实机演示，会很直观。

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeRNroaHPWvRjbyEFMNic8jsAFibeswAr8U6jkWzldLY4u4A0gOsTK1fHuxaW0oRn1V5mfj69Vp9ia8pJog4KzVkS9DCqa2nxfg3cU8/640?wx_fmt=jpeg&from=appmsg)

## 让模型接力跑，物尽其用

然后我们怎么让模型、或者 Agent 工具接力测试呢？比如我们知道 Fable5.2 审美什么的很好，我是不是可以，让Fable5.2给我做个规划，再让国产模型来实现。

比如我们直接用模型来做一个Code to Video的视频，年终回顾一下国外御三家的模型更新发布情况，

PS：挺感慨的，光是这三家今年就发了 40 多个模型，感觉隔几天就有新的，让我一度以为 GPT 5.5 都已经是很久之前的事了......

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/oUDMrTdAeRMkiaIgh3NhD5c6vpECqHiccJfxAMLTqqjFA4f30aLPyC0m2ZFzFiaxhLmiaI4uVoc0ibhdEumyEZkJ35VvV5icSHiagmjicevdnEzU1Bw/640?wx_fmt=jpeg&from=appmsg)

第一版，先让本机 **MiniMax M4** 直接裸跑，你会发现图上的时间线和模型名倒是全对得上，不过画面和转场会略显得平一些，

然后我们这回直接试跨模型接力，由 **Claude Fable 5.2 负责写规划，MiniMax M4 负责执行** 。不得不说 Fable 5.2 在规划和审美这块确实无敌，几个容易混的模型发布日期一个个都核准了，还顺手拉出整份分镜和计划书。

定完方案直接在同一个会话里切回本机 **MiniMax M4** 跑代码和渲染，最后交出来的成果确实很夯，直接看新成片，

## 其他一些好用的功能

前面这些 case 全部跑完，点开 Mira 的 **会话全景** ，你可以清晰看到整体的花费情况，每个会话挂了几个子 Agent、花了多少都能直接看到， **层级非常清楚，不像 Orca，任务一多起来，就会显得很乱。**

![](https://mmbiz.qpic.cn/mmbiz_png/oUDMrTdAeROxKabpz5ibZF3Rs5k54K3zdfHmQEEyExpG0uLFBpeGexlCHwcA1yg9UhsHmwYRazHGOYnNxffqPEMpCYxibicLokBNKIx9yZJDRs/640?wx_fmt=png&from=appmsg)

原理也很简单，Mira 直连本机不走代理，只读取本地 CLI 上报的用量数据，再帮你换算成 Mira 额度，哪怕走的是本机账号、不扣平台钱，一样能放进同一张账单里对比。

像图里 **Fable 5.2** 跑 16 分钟就用了 8.16 额度以上，下面几条本机调研才 0.8 到 2.1 额度，就知道如何取舍了，哈哈哈哈

改效果的时候还有个挺顺手的地方，右侧预览能直接框选提意见。比如测太空舱那会，我觉得“只有对着极光才能拍照有点扯”，不用去代码里找半天位置，直接在画面上框一块留句话让它改就行，

![](https://mmbiz.qpic.cn/mmbiz_jpg/oUDMrTdAeRPkqmFaROpQyq8gLQ5VY6q0nAY7sB00zccubgsuRjOZWibMdDhBPnnm3ibER314hIvQkoQms2MjL6XWFibn9D6lSqyicQewKdQ8iboQ/640?wx_fmt=webp&from=appmsg)

甚至连生成的 3D 模型都能直接在上面点着评论修改，

![](https://mmbiz.qpic.cn/mmbiz_gif/oUDMrTdAeRMBXPUf9hqoAtw7IPDsLzLcpCOLufMjQeUAvgiacv4fXxA1icia2RG4y1hviaic7H76TszRvqJvhU7riaJEVXb9oUMsZpEc6ThlicasQI/640?wx_fmt=gif&from=appmsg)

东西做好后，想分享给朋友试玩也很省事。直接用 Mira 的 **空间应用** ，转成公开链接发出去，对方点开就能玩。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/oUDMrTdAeRMibuw8uERqibF856iaPf0oKkcByUCHgOiccWRWZws58EgUTfOfQ5LHU8yxQfibrDtntRVgvP3XFKjGy2cc5aaic9XibnP88x1RFX9sjE/640?wx_fmt=png&from=appmsg)

最后，

现在大家早就不缺一个能跑的单模型了，

真正卡人的痛点很现实，一家模型很难把所有活都一把包圆，

手头的订阅和工具一大堆，窗口越开越多，人的注意力被无限分散。

测完Mira 这一整天，我觉得它和 **T3 Code、Orca** 这类偏纯编码的多开终端定位不太一样，

Mira 是在把不改本机配置、多并发调度和跨模型切上下文这些基础开发体验做顺的前提下，又把全网抓案例、统一算账、全产物批注和发外链顺手串进了一张工作台里。

单挑模型的时代确实过去了，

从早期的 IDE 到多开的 ADE，再到现在的 AI 工作台，

把手头这堆模型的长板真正用出来，干活才算真省心。

反正对我这种每天测模型的人来说，Mira 确实挺实用，

也欢迎评论区讨论，

说出你现在怎么并发多模型、多 Agent 工具的？

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过