# OpenMAIC：清华开源的 AI 课堂，一句话生成带视频讲解和测验的课程

**作者**: 王平安

**来源**: https://mp.weixin.qq.com/s/wWi5533FjBU1kQEL05bwhQ

---

## 摘要

清华大学 THU-MAIC 团队开源了 OpenMAIC（Open Multi-Agent Interactive Classroom），MIT 协议，论文在 JCST'26，可以自己部署。定位是把任何主题或一份文档变成一场沉浸式课堂：输入一句话或上传文档，一次生成整节课——大纲、幻灯片、测验、交互模拟，以及课堂对话脚本。然后进入多智能体课堂：AI 教师语音讲解，配聚光灯和激光笔，在嵌入式白板上即时板书标注；AI 同学会举手提问、参与讨论、互相辩论。三种环节分工清楚：幻灯片由智能体逐张配音、讲完可一键导出可编辑 PPTX；测验会生成 5 道左右单选、多选、简答，AI 实时判分并给个性化反馈，而且它被设计成课堂里的停顿点，答完才继续；交互模拟是基于 HTML 的实验，导出的离线 HTML 里测验和互动场景也会停下来等学习者操作。AI 统筹编排把讲授、检验、动手、PBL 串成一节完整的课。

---

## 正文

王平安 王平安

在小说阅读器读本章

去阅读

![](https://mmbiz.qpic.cn/mmbiz_jpg/4ONtZwRRHGnaMhr6wwAvEibR0MJlA7yZZdLbaP6DDHkqXF0PC6JcktndXNndf1gicgcl4hicgDO3JL14kxuZ0v9XA/640?wx_fmt=jpeg&wxfrom=5&wx_lazy=1&wx_co=1)

关注 “ **AI 工具派”**

探索最新 AI 工具，发现 AI 带来的无限可能性！

Hi，我是Chris，一个专注于探索各类 AI工具的博主，与大家一起发掘 AI 的潜力。我正在开发 [WiseMindA](https://mp.weixin.qq.com/s?__biz=MzA5MjU0NzQ3Ng==&mid=2651429730&idx=1&sn=14456a0880d01521dbbd6f0e3f82c79f&scene=21#wechat_redirect) ，期待它能成为提升学习好搭子。

大家好，我是 Chris。

今天也是开始体验 OpenMAIC 了，整体感觉很不错，这个产品最近好火，把任何想学习的主题或文档，直接生成一场沉浸式学习的课堂，有教师讲解、测试、讨论等等。

并且还是开源的，可以自己部署，一起来了解看看。

## 工具介绍 🛠️

OpenMAIC（Open Multi-Agent Interactive Classroom）由清华大学 THU-MAIC 团队开发，开源，MIT 协议，论文在 JCST'26。

它的定位是： **把任何主题或文档变成一场沉浸式课堂，幻灯、测验、可交互模拟，再加会讲、会板书、会讨论的 AI 教师和同学** 。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjclRFcr0kfgiaGXd3bud7R2wncib42RtKsNSCQGvC04rDjbniaicZJhUI1Q0q45rOxLqRSKNaQIpVvuPNgfCLdox6gSiaZjycWtCWA0/640?wx_fmt=png&from=appmsg)

三步快速使用这个产品：

1. **描述或上传** ：上传一个 PDF、教材章节，甚至一句话都行，可选启用联网搜索
2. **AI 生成课程** ：一次生成一整节课，包括大纲、幻灯、测验、交互模拟，以及课堂对话脚本
3. **进入多智能体课堂** ：AI 教师和同学做各自的事情，举手、答题、辩论，随时导出 PPTX/HTML

通过 AI 统筹编排，幻灯讲解、测验检验、模拟让你动手、PBL 让你创造。

## 快速上手 🚀

### 第 1 步：开始创建

打开 open.maic.chat。不需要邀请码，也不用先注册就能先看效果。

在首页中间的输入框输入你想要学习的内容就可以了。比如“从零学 Python，30 分钟写出第一个程序”、“用白板给我讲解 RAG 原理”。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjeugVm17ibaEkXl30UvqAOp4wcnIT15ic4lYBI0pXfCdrbAZjfrwicMMOFX2LfByiaXricIAggJP8ryMPqW0Ntau6BdjI9tnyn2EX0k/640?wx_fmt=png&from=appmsg)

可以只给一句话，也可以上传材料，Chris 这里就没有上传了。

**上传材料的时候** ，支持 PDF、Office 文档、Markdown/纯文本、图片和部分音视频。

### 第 2 步：确认需求

接下来 OpenMAIC 会开始拆解任务，然后调用不同的工具， **然后生成一些问题让你回答，根据你回答的内容来提高生成课堂的准确度，更符合你的需求** 。

比如下面这个问题，它就提出了一个页面安排，让我确认。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdVqM6raPw0DwicadibZ9VsbkfcftmuAEibE5Fo1aQ8XicaBBLYW2lVaBS1DX2YaN72X3g788ZbUm5rR57HhoCSe4KpgHiaNVBMN4Ag/640?wx_fmt=png&from=appmsg)

### 第 3 步：进课堂学习

生成完进入课堂。点击右侧学习区域，就可以 **开始听 AI 老师语音讲解** ，配合聚光灯和激光笔， **在嵌入式白板上即时板书、标注** 。AI 同学会举手提问、和你讨论、彼此辩论。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjfo2ic5HSgAtHmUH15Mky83KoOiap084Fm948w9Zic3MlzIfzhZmdPsCFQnibwELOB59BxRkic40zjT0r1jr4Y1cpCd0ic7uPibjCDhmM/640?wx_fmt=png&from=appmsg)

**你可以随时插话提问，AI 老师会用幻灯片、图表或白板解答** ，这种边学习边提问的方式很不错：

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdKwMpibkl1bPic5NW2l58eraNCuBiaBETKqqwCHXgnibMbiaJOf3pXicw5daZukVZawujjHn32KAv0USk751k5jcXLshOKszkEYu1go/640?wx_fmt=png&from=appmsg)

### 第 4 步：交互实验和小测

OpenMAIC 生成的课堂不是简单地看视频讲解知识点，还会有 **交互实验** 跟 **小测** 两个环节。

在交互实验里面，会提供一些比较有意思的交互界面让你操作， **让你加深对知识里面一些原理的理解** ：

比如下面这个交互实验页面，它就可以让你通过调整一些参数，或者选择一些预设方案，去看到 RAG 的效果。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjf8zia9Mhcrqm4YjPseCG3HhXpJDs54hXnRBYSY7ZkaTIaibMtSicrW1PXgeDyHuQVRXqNfqreuacAmEmNpLel6SPvIYv4KZq0Qhc/640?wx_fmt=png&from=appmsg)

比如下面小测功能，它会 **生成 5 道题目来检测你对知识点的理解情况** ，能够很好地帮你进行知识点的测验，有单选、多选、填空等类型题目：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjfDBupDC4iajCHvMk7gxDfxaRlMLotmcqdle6J1dyI7F3A2ddusjxnicPI0Y4mKyqRLoicLX1ZIe7Jm2GOR0DqHj7ic9zHUYbabyN8/640?wx_fmt=png&from=appmsg)

回答完成后，AI 还会进行批改，然后对每一道题目进行解析，方便你知道为什么回答正确或者错误。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjcKyhwFjaZHD8yX0qZmFDDDP79mcdfY0ibdhlrcaZ8DdywrbCbMHiabrdKFOjYibU07uN4mBf835PEMaGh0pIrxs9H1SNhB8M2YUg/640?wx_fmt=png&from=appmsg)

## 核心功能 🔍

### 1\. 四种场景分别干什么

在 OpenMAIC 生成的课堂里，主要包含四种场景：

- **幻灯片** ：智能体为每张幻灯片配音，并在嵌入式白板上即时板书、标注。讲完一键导出可编辑的 PPTX。
- **测验** ：单选、多选、简答，AI 实时判分并给个性化反馈。它在课堂里是停顿点，答完才继续。
- **交互模拟** ：基于 HTML 的交互实验，用于可视化和动手学习。导出的离线 HTML 里，测验和互动场景会停下来等学习者继续。
- **项目学习（PBL）** ：选一个角色，和 AI 智能体协作完成结构化项目，含里程碑和交付物。PBL v3（v1.4.0，2026-11-04）能在课堂里直接打开 IDE 和终端，每个里程碑依次走教学、决策、计划、代码、测试、测验、回顾。

### 2\. 课堂互动怎么用

OpenMAIC 提供四种互动形态，不只是简单幻灯片，而是一场圆桌对话：

- **课堂讨论** ：智能体主动发起话题，你随时加入或被点名
- **圆桌辩论** ：多个不同人设的智能体围绕话题展开，配合白板讲解
- **自由问答** ：随时提问，AI 老师用幻灯片、图表或白板解答
- **实时白板** ：AI 智能体在共享白板上实时绘图，逐步推导方程、画流程图
![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjfNZ2YW6ndvpTlqo0iamm9up2V0OuVAyohUq093Qbzuk89Qy6GP5BkcIY4Jfm2y7Dia7XsTAwVL2ACEGdicNJ9FogPcBr6HOA5WAM/640?wx_fmt=png&from=appmsg)

### 3\. 导出课件

课堂及其媒体生成完成后，点课堂右上角的下载按钮打开导出菜单。四个选项：

1. **导出 PPTX** ：可编辑幻灯片。 **含占位页** （推荐）会把互动、测验和项目式学习场景保留在原位置，每个场景生成一页带“在线打开”按钮和二维码的幻灯片； **仅幻灯片** 不包含这些场景。
2. **导出教学资源包** ：同样可选两种 PPTX，另附每个互动场景的独立网页。
3. **导出为 HTML** ：一个无需联网即可播放整堂课的独立文件，含带字幕的旁白、聚光灯与激光笔、幻灯片视频、讨论卡片和互动场景。可选含旁白和视频（播放效果与课堂一致）或不含旁白（文件更小，字幕按阅读时间推进）。
4. **导出课堂 ZIP** ：课程结构和媒体文件，用于备份或导入到另一个 OpenMAIC 部署。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjc9ycGpgJbyV8Wp1ORT8X3LjzpWFh78cZJQtfEADGoCjah6UyUFr1etEkCs53GlIlcceR8To2eeuiaEKUkqKADLhIkiagaTEL8IQ/640?wx_fmt=png&from=appmsg)

### 4\. 离线播放要注意的

导出 HTML 有几个坑，官方文档有提到：

- 导出的 HTML 需要在启用 JavaScript 的浏览器里打开
- **在 iPhone 上，它无法在微信内或“文件”的预览中播放** ，要用 Safari、Chrome 等浏览器打开
- 如果单个 HTML 会超过 400 MB，课堂会改为导出 ZIP：先完整解压，再打开 `classroom.html` ，并让 `audio/` 、 `media/` 、 `images/` 三个文件夹与它保持在同一目录
- 项目式学习场景在离线 HTML 里只保留项目简介（目标和里程碑），继续完成项目需要联网回到在线课堂
- 导出时提示有资源无法打包的，互动场景中这些部分不会在离线 HTML 里显示，但在线课堂仍可正常使用

### 5\. 内置 24 个高质量教学技能

OpenMAIC 内置了 24 个技能。覆盖 **系列课规划、费曼学习法、螺旋课程、逆向教学设计、最近发展区、深度研究、事实核查、讲授风格、工作坊风格等** 。

设置里能列表、下载、删除、上传技能，用户也能自建。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjeicUGuVYwGVQszQxT0rI2tcE0nXJq47OlQguyVYmD0lSrw0rM6L79SiabkpKvsAmzZIYQsnOdbpSicnFTyR5tedtic8e1bic65FaJU/640?wx_fmt=png&from=appmsg)

使用的时候，在输入框点击“加载 Skill”按钮即可选择使用：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjeduOtHFAdXQvCRs6pc72w6onia8iaJouQBsEt0PIDS1Z1Ubia6QuY7hvkRRLX39H67P2lWzrbK6I4iaAUeYxDSQlKmSugEgNhEoiaQ/640?wx_fmt=png&from=appmsg)

## 总结 💡

OpenMAIC 是清华 THU-MAIC 团队开源的 AI 互动课堂平台，MIT 协议。它能够 **把一句话或一份 PDF 变成一堂完整的课** 。

生成的课堂里有 AI 老师开口讲解、在白板上板书，有 AI 同学举手提问、跟你辩论，讲到关键处还有能动手调的交互实验和 5 道随堂小测，答完逐题给解析。

不用装环境，不用配模型，打开网页输入需求就能用，感兴趣的朋友赶紧试试咯。

小知芽是 Chris 开发的一款微信小程序，帮你把公众号、链接、文件和想法随手存下来，再用 AI 整理重点，方便以后找回来、用得上。 点击下面卡片，试一下吧。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过