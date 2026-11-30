# HyperFrames折腾3轮，我终于把公众号文章变成了视频

**作者**: 小泺

**来源**: https://mp.weixin.qq.com/s/c3_mYdpan58wtS1UNpJkUQ

---

## 摘要

HyperFrames 是一个用 HTML 生成视频的开源渲染框架，作者的理解是：画面、字幕、图片、音频、时间点、轨道关系都在它的组织范围内，相当于跟 Agent 说一句“帮我做个视频”，它能从配画面、配字幕、配音乐到配转场一条龙做下来。他的三轮实践很典型：第一轮 Skill 装好了，但生产视频时戛然而止，原因不详；第二轮重启 Claude 后成功产出，画面元素精准、转场丝滑、排版有层次，但配音、字幕和画面三者对不上；第三轮靠三件事基本解决——补充提示词把节奏和同步要求讲清、规定固定的工作文件夹、提前把图片文字背景音乐统一打包好。他给的参照是：自己手动剪到同样效果，耗时不止一小时。文章还附了用 Claude Code 加 DeepSeek 安装技能、建素材文件夹、逐步实操的流程。

---

## 正文

小泺 小泺

在小说阅读器读本章

去阅读

这几天，我折腾了一件事，

**把公众号文章变成视频** 。

最开始，是我在公众号看到一个博主分享的内容，用 `HyperFrames` 制作视频。

于是，我萌生了一个想法，基于公众号文章内容，制作可读性更好的视频内容。

这就有了今天这篇文章👇

## 🎬 HyperFrames是什么？

我先在浏览器和公众号上搜了一圈，

把两个对我有帮助的文章链接放在这里，也方便大家更快速了解：

HyperFrames：用 HTML 生成视频的开源渲染框架 – silenceper：

https://silenceper.com/article/2026-05-02-hyperframes-html-video-rendering/

写HTML就能出视频？HyperFrames安装使用教程及资源分享-CSDN博客：

https://blog.csdn.net/weixin\_41961749/article/details/160257825

然后又问了下 WorkBuddy：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/2R7YUxib0GxLsu27AtNaSiaVCL4IhIgXUlSLETq8mesqVg70iaTmCQzobtJGknczHbWITkpdYRH7Cc3KpHto2NYKF6vnsRINIyHcInGD5b1SmE/640?wx_fmt=png&from=appmsg)

**HyperFrames，我感觉就是一个能够让 Agent 帮你完整生产视频的框架。**

从画面、字幕、图片、音频，到时间点、轨道关系……全都在它的组织范围内。

相当于你跟一个 Agent 说"帮我做一个 XXX 视频"，配画面、配字幕、配音乐、配转场，它真的能从头做到尾。

可以说真的很 **全面** 。

---

我一共折腾了三轮。

## 第一轮：直接翻车

原因不详…… Skill 安装得很成功，但在生产视频的过程中，戛然而止。

**AI 做视频，果然不是"一句话就能搞定"的事。**

## 第二轮：有惊喜

重启 Claude，这次跑出效果了👇

说实话，对于结果是有惊喜感的。

毕竟如果我自己手动剪辑到这种效果，耗费的时长可不止 1 小时。

**1\. 画面读取精准**

我没告诉它哪些图片该放到哪个文字段落，它自己安排的，而且很准确。

**2\. 动画转场丝滑**

不生硬，是那种流畅的过渡感。

**3\. 文字排版有层次**

标题、正文、重点，分得清清楚楚。

但问题也很明显——

**配音、字幕和画面，对不上。**

声音说着第一段，画面可能已经跳到第二段了。

## 第三轮：基本对了

在第二轮基础上，我做了以下一些调整：

首先是 **提示词** ：把上一轮视频的缺点补充上。

其次是一些小的点，包括给它 **规定工作文件夹** 、 **提前把所有素材打包好** 。

下面来分享我的完整实操过程：

### 工具安装

我用的是 **Claude Code + DeepSeek** 。

如果你也想装 Claude Code，可以参考这篇：

## 全网最简单的Claude Code安装教程，小白也能0门槛拥有最强Agent

写得很详细，我就是跟着一步步装上。

装好之后，就可以进入 HyperFrames 的使用。

### Step 1：安装技能

打开对话框，发给它这段：

```
安装这个 skill：npx skills add heygen-com/hyperframes
```
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/2R7YUxib0GxL0K6dwqJiarQtvia0UWaoG3PsYsryGh4krU1bKR3liazw1zVG9gs4nQxqh2OGRgS3yALo3iaDYlvT2xzu5s12icTAfMyAz7F6QDW20/640?wx_fmt=jpeg)

然后就是一直 `yes` ……

![](https://mmbiz.qpic.cn/mmbiz_jpg/2R7YUxib0GxJ1R3wre5QljagC0zoPovFlapNvbwxtYZWDIhalvBpo3alHYLHibUAmfm9hoicmUZ6MjicrHJpCOTjrPZIyvJGYDEgicdlibwZdpe1c/640?wx_fmt=jpeg)

等待一会，我就看到它已经安装完成了。它安装了5个skill。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/2R7YUxib0GxJ8aiaC8XLAPvvmGmdjdLrtdx5GIhI8E5LGGnmDBFrJ2HQA4Ze6VwfQkv7lTMvPtLtZibNtbOKhHbNu67A6dtac3OZEsd1gqOPW0/640?wx_fmt=jpeg)

### Step 2：建好素材文件夹

先把素材文件整理好，包括图片、文字内容、背景音乐等等，统一打包好放在一个文件夹。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/2R7YUxib0GxJricKS82VOFpuwbpic6BY8TcEtJYnnYhw5zjENE0nPtoOiblRPVE88zffa9QWaXzN5tILibqUgLGsMjfvF6ibbVOVACLOw1X3WKGfI/640?wx_fmt=jpeg)

> 这里插一句，如果你缺素材的话，
> 
> 可以去逛逛这个网站：Pixabay
> 
> 里面有丰富的音乐素材，还有海量的图片、视频和插图素材，都可以 **免费商用和免登录下载** 。
> 
> 如果你的 Claude Code 找不到背景音乐，或者想丰富你的视频素材，都可以在这里选，然后提供给它。
> 
> ![](https://mmbiz.qpic.cn/mmbiz_png/2R7YUxib0GxIuV9FIvd9FlOlH2zKcgohFJlYCOpxVnrdnz4pyA4b2HIAchdGzjiaf6DnZK5JR9SmC9rVCw6Or6QttGCiaiax7NFpEpG0c7BV64c/640?wx_fmt=png&from=appmsg)

接着，给它指定一个专门的工作文件夹。

我直接用大白话跟它说：

```
C:\Users\HONOR\Desktop\视频剪辑 这是你的工作文件夹
```
![](https://mmbiz.qpic.cn/mmbiz_jpg/2R7YUxib0GxK5Iict33haibLAqOTibGeATXdn8ibQKB7MckOw2K8lP4Y3WAhmBicx1n9ZcnMXX2Ys6TnicEiczC6Lb3ufmhzwBqLP98P1rLQxiboe7GI/640?wx_fmt=jpeg)

这样它只在这个文件夹里干活，不会乱读取其他内容，上下文更干净。

这一点是第二轮折腾出来的经验。

### Step 3：发提示词

这是我参考其他博主的提示词，然后自己修修改改后的版本。

```
用 /hyperframes 帮我做一个 60s-90s 的介绍 Kimi K2.6 的抖音风格短视频，
包含文字快闪效果、图片切换，视频比例 16:9，
需要包含 C:\Users\HONOR\Desktop\视频剪辑\视频剪辑素材 这个文件夹里面的所有主要内容。

具体要求如下：
（1）视频要有炫酷的动画效果，转场要丝滑。要能够吸引观看者的注意力。
（2）颜色背景你根据文章内容自己定。恰到好处即可。要有高级感，主要颜色不超过三种。
（3）字体有颜色、大小等的层次变化，以便区分句式结构的层次。
（4）视频要有配音和字幕，配音和字幕要对应，且字幕不能挡住主要内容。
（5）找一些开放版权的纯音乐作为背景音乐。
（6）视频内容要根据文章的逻辑顺序进行。
（7）视频图片出现顺序要按照文件夹里面的。
（8）配音和字幕要与视频画面内容同步对应，请检查一下，是否有画面和配音、字幕对应不上的情况，如果有请调整。
（9）视频里的文字或图片出现的时间要合理，不要太快一次性全部出现，一定要避免视频中有超过 1.5s 无动画的情况。

总之要有高级感。注意这个视频是要把这篇文章转化成视频，因此，你需要提取文章中的关键内容进行转化，你可以先生成一个时间轴的字幕文件，再根据这个字幕文件生成视频。
```

**这一步我最大的感受是：不要吝啬你对 AI 说的话。**

要求越详细、越具体，它越不容易"乱搞"。

把提示词发过去之后，我看着它写时间轴脚本、写html。验证质量……

![](https://mmbiz.qpic.cn/mmbiz_png/2R7YUxib0GxKvjiaff1aiaUict3zuw8ibWFJ6WEZ1z6tvickY2ZiaQbYdlVuo0vmTekhSHhbwRgP2L0GAZYgIQoqeGBKgma8vwJKdVgMUqGGVBxzAE/640?wx_fmt=png&from=appmsg)

历时1小时左右，它给我发了这个👇

![](https://mmbiz.qpic.cn/mmbiz_png/2R7YUxib0GxJHEce5sgt7ibL3D1916pHkzm46h5jBiaj85Dn0ZSANiaiaBltstPxYoWq1nYB2UZvedTeSkeibdPLz8fbibZtEPe8YEiaqibUJVTJuNg0/640?wx_fmt=png&from=appmsg)

我告诉它要弄成MP4，然后它又开始干活了。

一会后，终于完成了。来看看效果：

- **画面效果：** 符合预期，配色干净、观感舒适。
- **动画效果：** 转场、动效都对了。
- 上一轮的 BUG 解决了—— **配音、字幕、画面，终于对齐了。**
- 不足就在于AI味比较重、视频少了点交互。

---

#### 总的来说

这个skill还不错的，是吧？

虽然折腾了三轮，但仍是一个很愉快的探索过程。

毕竟全程我只用做三件事：

**装技能、建文件夹、发提示词。**

剩下的，放手交给它。就能得到一个不错的视频版公众号文章。

---

当然我的理解还不够深入，后面还会继续探索。

最后的最后，放上GitHub项目主页：

GitHub - heygen-com/hyperframes: Write HTML. Render video. Built for agents.

感兴趣的可以去深入研究，或者等我的后续探索成果吧~

---

END

你试过用 AI 做视频吗？

可以评论区聊聊

点赞+在看，我们下期见👋

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过