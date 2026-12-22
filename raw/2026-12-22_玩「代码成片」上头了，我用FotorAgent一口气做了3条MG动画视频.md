# 玩「代码成片」上头了，我用 Fotor Agent 一口气做了 3 条 MG 动画视频

**作者**: 苍何

**来源**: https://mp.weixin.qq.com/s/EeeWbX5u6zZF5EM62GeKLg

---

## 摘要

苍何对 Fotor Agent 的实测推广文（产品向、带推介）。9 月 Opus 5.5 带火「代码成片」后，Fable 5.2、Gemini 4 Neon、MiniMax M4 都卷了进来，X 上一条西方文明史动画两天破 1500 万播放。原因是 MG 动画里文字、数字、图表本身就是内容，而 AI 视频模型常把字生成乱码，吐出的又是一整段焊死的 mp4，改一稿只能重抽卡；用代码定义画面则字不乱码、每一帧元素都能单独改。作者的痛点是这套此前只在 Coding Agent 里跑得通——Opus 国内用不了、容易封号、按美元计价，开源工具还要搭半天环境还老报错。Fotor Agent 今年 8 月先在海外上线、10 月国内上线，不用写代码配环境，脚本、配音、分镜、多轨时间轴在一个页面走完。三个案例：45 秒 4K 软件发布片（14 个分镜、十几分钟出一套工程）、数字人口播加 MG 包装、8 段共 4 分半实拍剪成 50 秒科普。最值钱的是改稿那段：第一版 4 段翻车，可以像改 PPT 一样在画布上拖，可以对话点名批量改——只重做那 4 段、其余 9 段和旁白音乐不动，也可以拉多轨时间轴微调；视频、音频、动图、静帧和工程文件能分开导出，还能导 Premiere 工程。

---

## 正文

苍何 苍何

在小说阅读器读本章

去阅读

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDKJQxOY8FSaFRnvh5HIS98o6W9GseOpCyY00GmoatnJrGK1ykn7yh3fLmrQpcLL3icADichazAhrszibCEALNUOIpoHKv5yBnZIM/640?from=appmsg)

这是苍何的第 644 篇原创！

大家好，我是苍何。

这阵子玩 **Code to Video** ，真是越来越上头。

自从 9 月 Opus 5.5 把 **「代码成片」** 技术带火之后，

Fable 5.2、Gemini 4 Neon 包括 MiniMax M4 都卷进来了。

前段时间，X 上还有人做了条西方文明史动画，两天内播放量直接冲破 1500 万。

这玩意儿为什么这么火？看完这段视频你就懂了：

《感冒时，你的身体里发生了什么？》MG 动画知识科普视频

一段旁白，配上跟着讲解变化的文字、图形和数据，把一个抽象的知识点拆成了能看懂的画面。

**而这些灵动的文字和数字、会动的图表和图形就是 MG（Motion Graphics）动画。**

在 AI 时代来临之前，要做这样的动画可不容易。

自己用 After Effects 做，门槛高不说，工序还多，流程也长，

最后还得逐层、逐帧去对齐，做起来还真的挺费时费力的。

后来 AI 时代来了，有了视频模型，但能生成不等于能交付：它们主要用于 AI 短剧、漫剧，

画面精致，文字和数字却常乱码；放到信息密度极高的 MG 动画里，这个问题会被直接放大。

而且视频模型吐出来的是一整段焊死的 mp4 文件，想改稿就只能“抽卡”重新生成，费时费钱。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBVdgUzgUBpKCPcLGGHb2l9XJSo22gxgapIhOLDsWB7nrWvamibT08uO1T3oKnl5jOeiaRGa0QLDzmaDDrmh4Kl0TvxTXMZIrRQ0/640?from=appmsg)

AI 视频模型生成的视频中的 MG 动画出现的“文本乱码”

「代码成片」的本质是用代码定义画面：文字、图形、动效各自写成指令再渲染成动画。

所以字不会乱码，每一帧里的元素都能单独改。所以天生适合用来制作 MG 动画视频。

不过，之前在 Coding Agent 里玩这套，离顺手出片还差得远。

懂得都懂，一来 Opus 在国内本来就用不了；二来就算把流程跑通，A 厂那边也常封号，

没法稳定用下去；三来全是美刀计价，钱包确实有点撑不住。

**过去的一段时间里，沿着这个的思路，**

**我尝试过不少宣称基于「代码成片」技术制作 MG 动画的开源工具与 Skills，**

**也亲自验证过它们的局限：环境搭建与参数配置往往要耗费大半天，**

**真正运行起来时却频繁报错、行为不稳定，甚至直接中断。**

**直到一款国产、产品级的「代码成片」应用出现，才真正承接住我的需求，**

**并把 MG 动画制作过程中的上述痛点逐一化解。**

它叫 **Fotor Agent** 。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCcutQ4H6gA4jRPaw0BkLjkLymicJsqJqW9MdzzgxOJIiaia2eC4feMdhvLMQKCSp6Kvvxd8qfT61JSk2T7KttWedokWqVGWvFBg8/640?from=appmsg)

Fotor Agent 首页

Fotor Agent 今年 8 月就先在海外上线了，比 Opus 5.5 早一个多月。

10 月国内版正式上线，国内打开网页就能直接用。

它不是又一个 AI 短剧工具，

它是面向商用宣传、教育培训、知识科普这类以信息输出为主体的视频的新物种：

文字、数值、图表本身就是内容，而非画面氛围的补充。

它的能力集中在 MG 动画制作，覆盖两种核心形式：

一是生成完整的 MG 动画成片。

Fotor Agent 官方制作的 MG 动画视频

二是以已有成片为底稿，为其叠加上 MG 动画包装。

Fotor Agent 官方制作的原视频 + MG 动画包装的商用宣传视频

创作者不用啃 AE，也不用写代码、配环境或装各种插件和 Skills，

打开网页用大白话输入创意就能开启创作。

脚本、配音、分镜、多轨时间轴全在一个页面走完，做完还能像改 PPT 一样直接改。

先给结论：我自己上手下来，最直观的感受有五个：

- 零门槛：不用啃 AE，不用写代码、配环境、装插件，打开网页丢段大白话就能开工；
- 精准可控：文字、数字、表格、图形这些高密度信息零乱码，动效卡点稳稳踩在旁白上；
- 原生 4K：720P 到 4K 随你导，矢量渲染拉满，细节照样扛得住大屏；
- 可编辑：出片后每个字、每个颜色、每个数据都能单独改：画布直接改、对话指定改、多轨微调都行；
- 多模版：官方给了一堆调优好的风格和场景模板，新手会选就能跑。

接下来，我用三个教程，手把手带大家用 Fotor Agent 做视频创作。

提示词和素材全公开，跟着看就能学会。

## 案例一：微信流宣传片，一条龙直出 4K

前两天我给开源产品「微信流 WeChatBridge」做过一条 MG 动画宣传片。

这次直接扔进 Fotor Agent，从脚本、配音一路出到 4K 成片，先看效果：

使用 Fotor Agent 制作的「微信流 WeChatBridge」MG 动画视频

#### 制作流程

做法比想象中简单得多。

打开官网，主页「快速上手」按场景分好了入口。做产品发版宣传片，直接点底部的「软件发布视频」。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaBa3FFLCFqymLEBl99RvgTcOibvB98w7NezYJzKibib22pr3CuuUXZlUaKJGnvYzfibQ6c4BMYSAIjERaGMGzeNnmw9HIE7Ug5KMVo/640?from=appmsg)

Fotor Agent 首页「软件发布视频」入口

进创作台后，按照配置顺序，从上往下完成配置：

输入产品名称、上传官方 LOGO 和微信流产品介绍 PDF、贴上提示词，

再选好视频比例 16:9，点击「生成发布视频」就能开跑。

这里多说一下，创作台另设「产品链接」输入项，值得单独说明。

从选项设计看，填入链接后至少可预期两件事：一是不再依赖手动上传，

由 Agent 直接取用页面上的商品素材；二是以该产品既有的配色与视觉规范作参照，

使成片贴近其品牌口径。两者属对设计意图的推断，具体覆盖范围仍以实际输出为准。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaBPTOKib5soT1uJ5ct1YAQabFoM64HNklApevfDlIa8nLQB7TYr17zFoPRUwNWUUF9dEd1EuWlGupJ6EibM82eurW0eHliaxsiamDw/640?from=appmsg)

Fotor Agent 首页「软件发布视频」创作台

上传的素材 & 输入的提示词

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaABS59XVdCfj6CMx6UGKuDMjnG6cdOsaLmjzW91ZP515pyYxrgpFA4bwbDl8Io0a49HsuhDO1Wk2KcoyQfJE4drlekDkktGIf4/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaAeLibGmgUZw80p5WgzGWnWVCnicdD6b4kib9kmHxA4icHLRuZFFY3ca2DbLicAy3rlOYd8R1vXbwG7fs2J0iaB5VWAANUbVSXeshric8/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaD3B7kkJV5W55HmbmJ1NTTp9BknQGeiaAh9ZgYrTyBssLIPaxP83bhfocebevohCtz2HkWHN1wib7qnDPssOmDg9ibK6YshiacWhw8/640?from=appmsg)

微信流产品介绍 PDF 与微信流 Logo

```
●●●为开源工具「微信流 WeChatBridge」制作一条 45 秒的高燃纯 MG 动效软件发布宣传片，横屏 16:9（全程用代码级矢量 MG 动效与动态交互 UI 呈现，不要调用写实视频，不要做成静态图文轮播或 PPT）。附件包含产品介绍 PDF 和官方 LOGO。请参考苹果/前沿 AI 工具发布会风格，做出极高动效密度与商业质感：1. 视觉基调与转场：前半段用深炭黑高对比暗场表现「在微信里反复复制粘贴聊天记录给 AI、上下文散落丢失」的混乱痛点；中段用微信绿（#07C160）能量光束与色块横扫遮罩转场，切换至深浅交替的高质感科技舞台，搭配荧光青、极简灰白和高对比大字主视觉。2. 丰富的 MG 动画元素（每镜都要有明确动态交互与图形演变）：   - 痛点开场：多条凌乱飞舞的微信聊天气泡与断裂的剪贴板碎片在暗场中碰撞破碎，配合节奏感大字快闪；   - 品牌揭示：碎片急速聚拢变形，微信流 LOGO 弹跳点亮并释放绿光涟漪，全屏主视觉大字遮罩滑出「一次原生转发，整段上下文送达」；   - 核心交互（一键发 AI）：绘制精致的动态微信转发弹窗 UI，带虚拟鼠标光标移动、悬停高亮与点击波纹反馈；选中后聊天气泡化作发光数据粒子流，沿三条霓虹路径同步飞入 Codex、Claude、豆包三张 2.5D 悬浮动态卡片，同时落入「聊天归档 + 场景提示词」双模块；   - 场景与知识库：多张场景标签卡片扇形展开又利落抽出一张加载；随后节点连线延展，文本、图片、附件图标被吸入动态旋转的 Obsidian 知识星图网络；   - 本地安全与跨平台：动态盾牌与闭合霓虹光环切断通往云端的虚线，亮出「本地处理 · MIT 开源」徽章；最后 Mac、Windows、iPhone 矢量设备轮廓依次形变切换，大字与 LOGO 利落落版收尾。3. 镜头间全程使用缩放穿越、遮罩擦除、图形变形（Morphing）衔接，不要简单淡入淡出，所有动效卡紧配音与鼓点节奏。
```

指令提交后，Agent 并不直接生成成片，而是先按提示词拆出各环节的方案，逐项交由你确认。

第一步，先出五段旁白脚本，哪句拗口当场就能改，直接点击「旁白脚本」表格就能自定义修改。

「旁白配音」支持传 5 秒人声复刻，我直接选了系统预置男声「Kian」，清亮稳重。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDwoLRfYYVvpZFt8RhhKJ5TtUNDs2EAt7yabYoFQ0zTs5jIiaV7kqhd6u1ln2FSv0ibiafx9FgpTqPyMEfFDvzCVPMh3Pd2sctuTI/640?from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaDDgvywu4gHEqpwRJO5XYv78NePFZibjhmgMTotW6ulpOkSibw4RzQhmv52qh6gkckiabOicfqJRH3xuWeQCaI5TfYSqmFY2UsET0U/640?from=appmsg)

Fotor Agent 对话框「旁白脚本」、「旁白配音」

确认完「旁白配音」以后进入下一步。

这里有个细节挺意外：它发现 PDF 里缺实机界面，自己去官网收了真实截图补进来，

动效还全程保持矢量 MG 风格。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaDwfBsVny66QOkE7oiagicCs97Uc1iaeScQwzCIrib1QXYJQPGWVnAib8ZUurqicVicLo82J5lGQrPs2ficibvEBYQVVYQB37GzPRPTw3hg/640?from=appmsg)

Fotor Agent 对话框，Agent 任务自检

在工程页左侧的「项目资产」库中，可以看到 Agent 依据方案自行从网络取回的素材，

包括矢量 Logo、产品界面截图等。检索与归集均由 Agent 完成，全程无需手动上传或干预。

![](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaC7PESTb9oLeHRa2J2JRyBEM96rjNtBdZicwQ63TaDQIiadpC52tTps8VcsflJlYHv6ydCVyCyYpkSgN4G7sJ51LTKNQj6Ov99ws/640?wx_fmt=gif&from=appmsg)

Fotor Agent 项目资产库

接着按方案出「分镜方案」：共 14 镜，每镜内容都已列清。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBzBT6FbuibvkoX6n6eM9cQHLdXpg3jw4dW3mtXooCyNuOMQflAyfhTkq87bE7sJsjm2icrycJc7EsKibfKewibYwKgfCp3mia7T3PM/640?from=appmsg)

Fotor Agent 「分镜方案」

继续往下翻，分镜方案的底部藏着个挺实用的功能「 **时间线预览** 」。

它把所有分镜标题 **按时间顺序铺成一条线** ，哪个时间点讲什么，一眼就能看全。

![](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaA7AfWg2DmpqTv2aAuDCPrNIlDwB2XE2cicQL7sZLCib2rRXiagE400YOZVj0ZruIcjH4ReGjyniacXkwDrj3GNXqibg51ehMAgN19U/640?wx_fmt=gif&from=appmsg)

Fotor Agent 「时间线预览」

「分镜方案」确认后 Agent 开始生成素材。

十几分钟跑完，交付的是一套视频工程而非单一成片：素材按卡点对齐，自动编排进多轨时间线。

14 段可编辑 MG 动画、5 段旁白、配乐和音效各占一轨，全程没切过第二个软件。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaAVqib5o01EvTvSmYtK1sVPA98kpxdmJPXicSooXiaZUicRgFCUgYfGh7CUYWhvsgmgmHUSIr3bSCbm0QNriaNDGYEFsibsib95RPQp1c/640?from=appmsg)

Fotor Agent 工程页

核对完没错字，直接导出。分辨率从 720P 一路给到 4K，全免费，我直接选了 4K 导出。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDic1J1ZxDwLB15YMRzPSSpfrekDxzZP6Zla1gaww68tib12Oicia0794PEg1jwv4BZ0icBlTLy0QIUUrHqrs22KIuevQ2lHXYcQGwM/640?from=appmsg)

Fotor Agent 导出页

## 案例二：新书推荐，数字人口播视频 + MG 动画包装

我做自媒体，平时出得最多的其实是口播。

正好我的第一本纸质书《Codex 从入门到精通》刚上市，冲上了京东图书日榜第一，

第二条拿它测了 Fotor Agent「数字人口播 + MG 动效包装」。

先看成片：

使用 Fotor Agent 制作的《Codex 从入门到精通》 数字人口播视频 + MG 动画包装

#### 制作流程

在 Fotor Agent 首页，入口换成「真人/数字人口播+MG动画」。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCUpmGgGp0vUcFu0JBzmSWQIZHsuuqTaWZUQPZcdMH3CIeD77kobfNOhiaAA88wMk82I96Qvb8nkLHCKa4IFj8hTatIOxVcGXcA/640?from=appmsg)

Fotor Agent 首页「真人/数字人口播+MG动画」入口

在创作台上传虚拟主播图，贴下面这段口播稿，音色选「Kian」。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBUIaKWKL4eFwtiaibDPR4vn9fOoSZLVRtfS9nNicWDeqGY7ewszvxzib5bP7KDicvN8dIFtTEYrVQyOkTjnDIICLZ0AZU2NDKW3uDw/640?from=appmsg)

Fotor Agent 首页「真人/数字人口播+MG动画」创作台

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaAcseUgbVBia7Qw0s0ib2wsRjo49xXY1fjPEpIbSeFTChZKI9ibIfkr91d7tCGoAya1Xp3LicK3X6IIg7su0r0hgu4pRU5qAugLYSI/640?from=appmsg)

上传素材：虚拟主播图

输入提示词

```
●●●Codex 到底该怎么学？教程一大堆，真上手还是不知道从哪开始。今天给你推荐一本书：苍何老师的《Codex 从入门到精通》。这是他的第一本纸质书，人民邮电出版社出版。它不讲空理论，就讲一件事：怎么把 Codex 用进你每天的工作里。从装好 App、跑通第一个任务开始，到写文档、做图表、生成视频，连上浏览器和飞书，再到用规则、Skill 和 Automation，把好方法沉淀下来，让它自己重复跑。全书 8 章、240 页，跟着案例一步步做就行。刚上市，它就冲上了京东图书日榜第一。想系统学 Codex 的朋友，去京东搜书名加「苍何」就能找到。关注苍何，带你把 AI 用明白。
```

点击「生成口播视频」进入下一步。

和之前制作 MG 知识科普那条视频不同的流程主要是以下两点：

1. 在 Agent 会在生成「口播文本」之前提供 MG 动画风格的选择，你可以自定义输入，也可以选择 Agent 给的方案；
2. 在跟 Agent 生成完口播音频以后，会进入「口播形象」的确认，这里主要是对数字人的背景场景、口播形态等方式的调整。因为我上传的数字人形象图片中已经包含了场景，这里我就让 Agent 直接用我上传的图片。

进项目后挑了「折纸动画」风格，顺手把头像和书封面传进素材库。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBHJfc2x9pZ5yZiaG6kVjQReBkyeEfXkIHzywAiaf5RLPAmYU5AqM9CsedtUYLLlDFPgHU2CAIaC9T77WfynqMpicqgXBLcBJQEOg/640?from=appmsg)

Fotor Agent 首页「MG 风格」选择

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zw8bZHsVSaDrRF9t4rJ3XSKdZHfmnsEgbzaS6xnSh2YYP30Fn2xzUBPUhg6B9axpB3nz0KjTE3Pyibo525MufibPcVcPOq72hZW7rnSUWDYPw/640?from=appmsg) ![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaAe3EY0RsvrTSRQRHXFSgMETkBibibyljfcuic0Whu6Ak1MaLlzssmmmbialCj4wtyFD8Q9rGLibkIgZbqAONRjjeQaEyIgvGddTLC8/640?from=appmsg)

补充上传的图片素材

上传的素材我没作具体的交代，封面放第几秒，头像什么时候出来，

全是 Agent 自己按照规划融进了整段视频中。

接着跟 Agent 确认生成「口播音频」，选择「口播形象」。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaAPibzZ28bXAXmKwV1gEib6FPH9ZUKsEGTofXEkaXmMC15pRFU8SMDUB4RSIpAfmI9PqeplACHsMr7f71fOEIhUfOT5KDOIibKgib4/640?from=appmsg) ![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDlErYqrrUXot67FZnribibMEf5icLNvOkWvUMpVsJFYuPibd9QL6SjOsI0R4ccwvBut8I1uibaeIZLfET8saibz4Z5HCoHTuhicJs0s4/640?from=appmsg)

Fotor Agent 对话框

确认完以上两点后，Agent 就开始了数字人的制作。

数字人制作完毕后，就是我们熟悉的「分镜方案」，直接确认。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaB3ORv7xpa7zHtR57MTSwAyZvA0gGGlFkG8KZMVemyZ0iao2A9ibsBML5ddibkI7VYgheIyBzyNAvCoRwL6jrR34ibvwReneuhu2gY/640?from=appmsg)

Fotor Agent 「分镜方案」

前后十来分钟，Agent 就把成片生成好了，把所有视频素材在多轨时间轴上自动卡点编排好。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaAic4lGPpC01yGTjvZUNJDXbOnZCUXia6mOABC9KNX2Y6ic4rw8pcJcz3FX6nveLicnicRTp76W8qBbNGBNKlb45vJ5qNcBa7L9PoLA/640?from=appmsg)

Fotor Agent 工程页

跟之前一样，预览没有问题就直接导出成片。

说实话，成片效果确实能打。

**回头看我这边干的事，不过几句大白话、几张图，输入端的全部家当就这些。**

**从把话递进去到成片出来，一直待在 Fotor Agent 一个界面里，连窗口都没切过。**

**中间那些细活反倒不用我管：创意往哪走、视觉定什么调子、动效踩在哪一拍、元素什么时候进什么时候退，**

**Agent 照着我那几句需求自己排完，我全程只当了个看客。**

![](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaBnUjjGsRNM48sr7dqp9qbngMCwictSyNYib3DibeBlib29icecYn1d5xK4EqQiaYH3P4HQGCzGhbcNuqzelZEcS7fe3kc9Yk7zRv2PY/640?wx_fmt=gif&from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaByibuAAC9ors4tjCibIs3RicgKyZQUHwYNWSeIVbNJdZy1zPdPJtVb0VMyQicnODOEOV5NdGHvh3nXR1ceWA9L9P0ytiaoibPJ8XJ1A/640?wx_fmt=gif&from=appmsg)

纯口播与叠加 MG 动画后的效果对比

**对比一下纯口播就能感觉出来，像商用宣传、教育培训、知识讲解这类信息型视频带不带 MG 动画，**

**观感差别挺大的。**

**光靠嘴念数字，观众听完转头就忘；把 MG 动画叠加进画面里，质感上去了，**

**信息也能更精准的传递给观众。**

**关键是观众愿意停留，视频完播率自然就上去了。**

## 案例三：黑熊科普，实拍混剪与 MG 动画包装

手里攒了一堆实拍素材、又懒得自己剪的朋友，可以试试「智能剪辑 + MG 动效包装」。

第三条我做了个 50 秒的动物科普，主题是「黑熊的三个误会」。

来看成片：

使用 Fotor Agent 制作的「黑熊的三个误会」原视频 + MG 动画包装

本次实测的输入为 8 段实拍视频，总时长接近 4 分 30 秒。

系统依据自然语言指令解析画面构成并识别语音内容，完成高光选取与废料清理后自动组接，

输出成片约 50 秒。

**制作流程**

回到 Fotor Agent 首页，入口换成「智能剪辑」。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaD2b3I4O37UOpfzAQ6icics0yKicyiclA42mnaQiaqZdFgpyBdibIXpXmlqs8woZhibicziaGJNSjic4qLKWVc963wXzYAHe8VojYXFKnZTM/640?from=appmsg)

Fotor Agent 首页「智能剪辑」入口

同样进入创作台，我上传了提前准备好的森林空镜、黑熊近景等 8 条实拍视频，贴上下面的提示词，

特意叮嘱别放大裁切凑数，也别挡住熊。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCTQs4BP6Ym0CXYOsibA7j22nbfQsh02owtTAZbw5GOWTXEVbCXED7SYaXn7J5NxnNicwE0qpoDaPThgib5dLcNc8LT4Q8f04DP44/640?from=appmsg)

Fotor Agent 「智能剪辑」创作台

输入的提示词

```
●●●请用我上传的熊类素材进行混剪，制作一条约50秒的横屏动物科普MG混剪视频。主题是“别被外表骗了：黑熊的三个误会”，依次讲清黑熊不一定是黑色、黑熊是杂食动物、看着可爱也不能当宠物，最后结合熊靠近和进入汽车的镜头，提醒不投喂、收好食物与垃圾。请配自然有逻辑性的中文旁白,文案前后连贯，每句话都匹配对应画面，适当结合一些风景空镜头。同一镜头不要重复出现，不要靠放大裁切假装换镜。画面设计穿插超大字、整屏文字、圆形及斜切遮罩，跟着旁白重音切镜、突出关键词，不要全程底部标题加字幕，设计丰富的mg画面。保留阅读时间，避免遮住熊。搭配合适背景音乐，最后输出完整成片。
```

基本的流程跟之前差不多，Agent 的规划顺序：

「旁白方案」➡️「旁白配音」➡️「分镜方案」➡️ 视频素材生成&剪辑

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaC1Lp04GUfp3IxFAt8AiaPqMj0LxZbpclicocaw5jHcK6kvVSKPTXyhlpwXFsXM2xicsWS70DURArOmjkRiaP0RhxOzSmz1av1icGxQ/640?from=appmsg)

Fotor Agent 「分镜方案」

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDlObLkI9Y8dqBbhTwUxJZ4ibxBAzme2c1icmiaATKFthQAF4wqs1kag2G20oIJsFQSibceL4rthGoLA99x4mDbdnD4ib2DWkpicEP0o/640?from=appmsg)

Fotor Agent「旁白配音」

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaAR9LNrW9ZvUaVLvribQRynzTddSibObf9OaeTGicicWBfricp5iaLAib7Gg2jiamlj2Cwu5KybHFRNJQepIxVxlhjYzicxdaOhHuzZyvtk/640?from=appmsg)

Fotor Agent「分镜方案」

确认完「分镜方案」后，Agent 没急着闷头干活，它先把 8 条实拍逐条看过，

摸清可用镜头才排分镜和配乐。最后再根据规划生成 MG 动画。

点击画布下方的「播放」按钮进行预览。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaCbibFfNMA4EIoKnGBJEr70aGmF8SrXtmicYpgSiaOoqQXGcKRoHpUiaX3xAvP8Az6km0YOIfe9icF80jtPgq6awxVg5KaTt5424dhg/640?from=appmsg)

Fotor Agent 工程页

但实话实说，第一版跑出来有 4 段翻车了：第 6 段的字还是挡住了熊，

第 12 段熊钻进汽车被框进小圆窗，没露全。

我就借此机会测试一下 Fotor Agent 的改稿能力。

恰恰是这次返工，测出了 Fotor Agent 最值钱的地方。

### 视频素材随时可复用和修改，才是进工作流的门槛

做过视频的朋友们都应该明白： **靠一句提示词一次出完美成片，基本不现实。**

工具能不能进工作流，全看成片之后：资产能不能复用，最后 20% 好不好改。

先说复用。视频、音频、动态图形、静帧、工程文件都能分开导，做得好的 MG 片段直接留着下次用，

还能导 Premiere 工程。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBjFPDopib8jaibtwLs9G9fB5dhTONOsaWzOnFicWXQdvqGJyOeibgibQxZjyRI6LzEd2t9L5kmS0DldE9mepubTnOZgz8nLVSRPxto/640?from=appmsg)

Fotor Agent 导出页

再说修改，有三种改法，正好接住不同范围的改动。

**第一种，画布直接改，像改 PPT 一样指哪改哪。**

比如「黑熊的三个误会」的 6 个分镜，第一版跑出来，MG 动画文字和图形把黑熊的脸挡住了。

在画布上双击需要修改的元素，直接拖动到新的位置，右侧顺手调字体颜色和大小，立刻生效。

我个人觉得这一点是整场的亮点，修改的体验跟 PPT 差不多。

用过的同类工具里，能在视频画布上这样直接点着改的，目前就它最顺手。

Fotor Agent 画布上直接修改

**第二种，对话让 Agent 定向批量改。**

如果涉及批量修改的需求，直接跟 Agent 说，让它帮你改。

拿黑熊第一版翻车的 4 段举例：

我在对话里点名换背景、把字挪到上下窄边别挡熊、取消小圆窗把车内画面露全。

它只重做了这 4 段并原位替换，其余 9 段和旁白、音乐纹丝不动，不用整条重抽卡。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaAhic0xFTm8feFduoWKb4ibDrVV5C4Dkk6txtsfwZtQfqgibicjPIibJzRbxPoP3MiaAZiabgnDpQjDhL5Bx0cqVcByVzn1icy68SQxcL8/640?from=appmsg)

Fotor Agent 对话框批量修改

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/zw8bZHsVSaDqxKCQKibFaRn7a76h5N3zDQIhU3HK3PkKUg7iapFdia3ubkBOCTINxbmlZz2SsJJGCa6Nv1UwoZhiaxNkXDHm1MkCIHUbUSEcFzc/640?wx_fmt=gif&from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaCaLfQ3dSvBuX8jDOqMzzjhQdzSg3fUVvp1ibpZx5EVwLcXAyaQcAfd4Q8NGLiaz1bKcYJyh8vQejfmSaGK3k2L7tFDCJ9GJ7icYo/640?wx_fmt=gif&from=appmsg)

「黑熊的三个误会」第 11 个分镜修改「把黑熊进入汽车的画面展示全一点」前后对比

更牛的是， Agent 能精准识别你输入的“模糊指令”，并执行修改。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaC22TZMNBwib3NHRzzsB9sibk2B5BOmbXSHlviaZ84jiaFic8rMFqbWtZ2DQP3NTd0rNLIJsAarOiaeia9E82oeD2rXjYCDcKogaHWGOg/640?from=appmsg)

Fotor Agent 对话框模糊指令修改

![](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaCwfdE9pZnVL2HD76G0tJYIeqxlXmCdBnkmeBaHbcPlpnL0vNMq2yiaUX3hic3wGWchssvAtdeaZ1RDu6qm06l6ozwvG7GVtkO9o/640?wx_fmt=gif&from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaB20SxcNB6y0icnLssmGDgOG7TOlMKqkicCl8h0xkibax4BuMoaqiaC1ATdhtma8WzpSMSomo5uhKuSVIHkSKrSk4pVV1IUgck9hKo/640?wx_fmt=gif&from=appmsg)

「黑熊的三个误会」第 4 个分镜修改前后对比

**第三种，拉多轨时间轴，把最后 10% 的节奏捏到位。**

时间轴沿用剪映、Premiere 的通用交互，不另学一套。

画面、音频、字幕、MG 动画各占一轨，剪切、拖动、替换、对齐都在轨上做，

节奏和画面调整不必切换面板。

Fotor Agent 多轨时间轴上修改

## 商用宣传视频也能做

Fotor Agent 的应用潜力远不止于知识讲解以及口播视频的制作，

在品牌宣传视频、产品推广视频等商业内容的制作中，同样能够大展身手。

对于商业宣传视频来说，出色的视觉效果只是基础，如何在提升画面质感的同时，

让核心信息更直观、更有效地传递，才是关键。

原视频 + MG 动画包装这种形式恰好能够在这两方面发挥优势。

在 Fotor Agent 首页找到「视频叠加 MG 动画」入口，就能开启创作。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBbcAqic0SgMaomvnwwWxOZHkiaPYJb8DgSnM0rvjuETvxp0KEVGX0Makd6xUDiagD22sYaLbKXwqTa74cxfsWwdBogpNgJR5IibNs/640?from=appmsg)

Fotor Agent 首页「视频叠加 MG 动画」入口

过去，制作这类商业视频，往往需要依赖专业设计团队，或由内部人员投入大量时间，

通过 AE 等专业软件进行制作。如今，借助 Fotor Agent，

不仅能够直接生成原生 4K 高清视频，还可以利用前面提到的多层级编辑功能，

对画面细节进行灵活调整。

这意味着，商用宣传视频的制作门槛被大幅拉低：没有专业动画经验也能上手，省下时间和人力的同时，

还能稳定产出贴合品牌视觉规范的片子。对小型商业团队尤其友好。

**接下来，分享两个 Fotor Agent 的官方制作案例，**

**看看它在实际商业宣传中的创作能力究竟能达到什么水平。**

Fotor Agent 官方制作的商用宣传视频

Fotor Agent 官方制作的商用宣传视频

## 写在最后

当然，Fotor Agent 也不是甩一句提示词，就能躺着收片的魔法按钮。

从前期的脚本构思、配音设计，到分镜规划、画面调整，每一个环节依然需要我们自己参与和把关。

Agent 可以帮你大幅提升制作效率，但最终作品能不能打动观众，能不能准确传达你想表达的内容，

依然取决于创作者本身。

在我看来，Fotor Agent 真正改变的，并不是创作这件事本身，

而是它降低了过去那些难以跨越的技术门槛。

以前需要花费大量时间学习软件、搭建动画流程才能实现的效果，现在有了更多触手可及的可能。

但门槛被拉平之后，真正能够拉开差距的，反而是你的创意、审美，以及你是否真正想清楚了自己要讲什么。

你平时做视频或 MG 动画，哪步最烦？评论区聊聊，工具地址放评论区了。

我是苍何，我们下期见！

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过