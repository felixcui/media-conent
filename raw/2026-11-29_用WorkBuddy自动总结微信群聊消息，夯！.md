# 用 WorkBuddy 自动总结微信群聊消息，夯！

**作者**: 苍何

**来源**: https://mp.weixin.qq.com/s/rJUijN1DN4HVf-s4tNenYg

---

## 摘要

作者用 WorkBuddy 新上线的 Computer Use 操作微信：像人一样看屏幕、移鼠标、点按钮、输入文字，把指定群聊的近期消息整理出来、转发到微信流，再调用之前做的“公众号文章提取 Skill”提炼有价值的内容存到本地知识库。他的组合是 Computer Use 抓界面 + CLI 处理文件 + 场景 Skill 做提炼，也在 DeepSeek 交流群这类信息密集的群里实测过。前提是给 WorkBuddy 开启辅助功能和屏幕录制权限。他之前用 Codex 的 Computer Use 操作微信会出现闪退，换 WorkBuddy 比较稳定；但速度确实慢，只跑通链路，于是又设了每天早上自动整理的定时任务。文章末尾他自己也说，有点慢，而且如果全自动化了也是个麻烦事，这种玩法不建议大家使用。另外，文章后半段还顺带演示了让它检查开机启动项、生成电脑体检报告。

---

## 正文

苍何 苍何

在小说阅读器读本章

去阅读

这是苍何的第 627 篇原创！

大家好，我是苍何。

前段时间，我们发布了 **微信流** ，可以把微信聊天消息交给 Agent 进行分析、提炼和沉淀。

这其实也是困扰我很久的一个问题。

**每天打开微信，几千条未读消息，看着就头大。** 有时候群里聊了一些很有价值的内容，还没来得及看，就被新的消息刷过去了。

甚至有时候朋友还会打趣我。

> 「你怎么这么高冷，都多久了，还不回我消息。」

哈哈哈，是真没看到啊。

![image.png](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaAhMf8UeB401EHOnY6vnYDBanYgGf7J2bx0bTtvaCxsAuRtb8ZQ5IB6HwPZSicOXJuDdkGPw9B11fNpO0Wz6UiaibnCxVMkCQlBQg/640?from=appmsg)

不过之前使用微信流的时候，还需要自己选择聊天记录，手动转发，多少还是有些麻烦。

最近我用 WorkBuddy 新上线的 **Computer Use** 能力操作微信，帮我整理重要群消息，配合微信 cli 然后再沉淀到自己的上下文。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCujTo3w3XdqzmhskJndxePXtpia1KnQYnbbZeOA0ibwu2kNGQqTR5DSzTJRoicDn2bUlzX60waDicSibUGdWibmENiaY2T7OZvlc2bqI/640?from=appmsg)

简单来说，Computer Use 就是让 AI 拥有操作电脑的能力， **可以像我们一样看屏幕、移动鼠标、点击按钮、输入文字和操作软件** 。

我还尝试让 WorkBuddy 帮我把指定群聊的消息转发到微信流，提炼里面有价值的内容，并保存到本地。

![image.png](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDicOVl9vXjSiblxDaMSyNN2vbmkuEveXibyAjwibMTHicdLibUicecgkGnrjydKI5jC6A1rvqM7QVpIQ3CSzrLpsVgqqvCKLtcC6B9OY/640?from=appmsg)

之前我也尝试过用 Codex 的 Computer Use 操作微信，不过会出现微信闪退的情况。用 WorkBuddy 就比较稳定。

还得是腾讯生态啊，哈哈哈。

> 接下来给大家分享一下我是怎么做的。

打开 WorkBuddy 的 **设置** ，找到 **智能体** ，在里面找到「电脑应用操控」，点击安装。

然后给 WorkBuddy Computer Use 开启 **辅助功能** 和 **屏幕录制** 权限。

配置完成，你的 Buddy 就可以操作电脑了。

比如这里让 WorkBuddy 帮我整理 **DeepSeek 交流群** 的最近消息，转发到微信流，并调用 **公众号文章提取 Skill** 进行处理。

打开桌面一看，整理好的内容已经 **沉淀到指定文件夹** 里面了。

这里我把 WorkBuddy 的 Computer Use、CLI 和我们之前在微信流里面做的场景 Skill 结合起来。

比如群里有人分享了一篇不错的公众号文章，就可以调用微信流里面的 **公众号文章提取 Skill** ，将文章内容提取出来，整理到本地知识。

![image.png](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDicOVl9vXjSiblxDaMSyNN2vbmkuEveXibyAjwibMTHicdLibUicecgkGnrjydKI5jC6A1rvqM7QVpIQ3CSzrLpsVgqqvCKLtcC6B9OY/640?from=appmsg)

当然，你也可以直接把聊天记录转发给 WorkBuddy，让它帮你分析。

**实测下来，通过 Computer Use 操作微信的速度确实有点慢** ，不过好在 **整个链路已经跑通了** 。

于是我又让 WorkBuddy 给我设置了一个 **定时任务** ，每天早上帮我整理指定群聊的消息。

群友分享的技术文章、开发经验，也可以通过微信流里面不同的场景 Skill 进行处理和知识沉淀。

以后早上起来打开电脑，就可以 **直接看整理好的内容** 了，也不用挨个群去翻聊天记录。

配合自己的上下文后台，将微信资产变为自己的上下文资产。

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaD7shnZbSLf13GWibwgkB2a3WXZwkquNrsibdCHrWEEt85UWVDv8YvQV0e2UYG6WtkHMrXEDFxpf9W0ZE9oTiacYroPDDgmm0vV2U/640?from=appmsg)

然后我又想，既然可以整理消息，能不能帮我发消息呢？

这里我直接让它给苍何发一条消息，过了一会， **消息成功发送了** 。

![image.png](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCIfyZiaB0icMe5cS7C72JwRZ7PMGUkooIPqKiaObu1carOqr3bW6uIwEJ6jf0b0vMcTyrLKCjOibMzOCic2oHBtR8nGUojibn6BY0cM/640?from=appmsg)

在 WorkBuddy 的对话框右侧，可以看到它操作电脑的过程。打开微信，还能看到它的鼠标光标。

**搜索好友、打开聊天窗口、输入文字、发送消息，整个过程都不需要我动手。**

这个能力对于销售、运营来说，其实还挺实用的。

比如销售每天需要回复客户的产品咨询、发送资料、同步订单进度，运营也经常需要回复活动咨询、通知社群成员。这些工作里面有不少重复性的沟通内容，都可以尝试交给 WorkBuddy 来处理。

甚至还可以结合自己的业务资料和常用回复话术，让 WorkBuddy 根据不同的消息生成对应的回复，确认无误后直接发送，省去来回复制粘贴的操作。

但老实说，有点慢，哈哈哈，不过如果全自动化了，也是个麻烦事，这种玩法也不建议大家使用了。

其实 WorkBuddy 的电脑操控能力完全可以用到其他更多实用的场景，接下来我分享几大实用场景。

> 后续也会同步到我们的开源蓝皮书，欢迎大家 star 呀。https://github.com/AlephAITech/WorkBuddyGuide

![](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaDdvb6RZUJ9K3fRAx8fulcfYwqkqYsscPcCUsCvzYwN6PC8XFeeUh8L64p43qYictJLa27CTggoSIhCU4pqZun4NHeqnMOibxLhg/640?from=appmsg)

## 整理电脑

说起来，最近我的电脑用起来特别卡，文件也越积越多，已经很久没有认真整理过了。

于是我让 WorkBuddy 给我的电脑来了个 **大体检** 。

![image.png](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaDsgOEZZia6NFpqPpU8Fh5tIWN31MltCuSenTVmcYJaFNXOh2ElQ1QY6UlEsf7raT8P3ITTvr5vT4EQxyVkibxSmqs4ffGdp2xnc/640?from=appmsg)

大概等了几分钟，它就给我整理出了一份 **电脑体检报告** 。

里面包含 **磁盘空间、长期未使用的大文件、系统性能、开机启动项、电池健康情况** ，还有具体的优化建议。

![PixPin_2026-11-26_15-31-33.gif](https://mmbiz.qpic.cn/sz_mmbiz_gif/zw8bZHsVSaCAZAoMd69BWnTF4nUHdU7vSZ8ewZqj3U8CicgjtHNjxeHicupyia3cWib2MlrJmkU4Al1xUmAQqCIKJ6U4WPhiciaDCRAjHA02hPqXg/640?from=appmsg)

通过这份报告，可以了解到电脑内存压力和系统负载偏高的可能原因，以及有哪些地方可以进行优化。

![image.png](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCFVCxpyqIq0kic3v7yrTyEvcRa5bict3tutNlnIu6OGarDehiarUzxibM5DoSfVCiaaoqqWCgeCJ0hyzeazVnGLAlzVAxwhAQobBX8/640?from=appmsg)

光知道问题在哪还不够，积攒了这么久的文件也该清理一下了。

我又让它把可以清理的缓存和临时文件整理成一份 **待确认清单** 。

浏览器缓存、应用缓存、安装包、开发日志、崩溃报告，都整理得挺详细。

![PixPin_2026-11-26_15-37-54.gif](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaDeHNAPqrEPcAUQMPECONYPxfD6GFgrTicFmUxIpL3uGUaVygEBrctPedw7s9GyFshEs0EsppEJRnxoGjAgLCF5lCPPwiaS2DOOs/640?from=appmsg)

确认清理范围之后，就可以让 WorkBuddy 把对应的文件移动到废纸篓。

> ⚠️ 这里提醒一下大家：涉及文件删除的操作， **一定一定一定要仔细检查** ，重要文件提前备份！

![PixPin_2026-11-26_18-07-50.gif](https://mmbiz.qpic.cn/mmbiz_gif/zw8bZHsVSaAXTbJWibJCJBwzkB5OezYNic9EN2NUgmL4Ihj4FpM0BTX9ZQ9KGf0Uhzw0YiarfDz6V5DohAKeHnIKoE96pHhI4m96t7SVhkxSlA/640?from=appmsg)

既然已经开始给电脑做体检了，索性把 **开机自启动项** 也检查一下。

有时候电脑开机慢、后台占用资源多，就可能和这些启动项有关。

![image.png](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaDyFMictm2RGAl6JibSjg5nkjHsF79TU43jo1OsOf46VgtOuQ1rj5z8O8Y77XdAoXqaRnfyPjxHGBSAm09TNwM8l1iaB3YV56Ric3I/640?from=appmsg)

WorkBuddy 自己打开了 Mac 的系统设置，进入 **登录项与扩展** 页面，检查登录启动项、后台活动和应用更新器，并标注了相关程序的用途。

**有些软件平时几乎用不到，却一直在后台运行** ，不整理一下还真不知道。

## 数据清洗和分析

除了操作系统设置，像 WPS 这种我们平时经常使用的办公软件，也可以交给 WorkBuddy 来操作。

比如我桌面上有一份 **销售明细表** ，需要进行数据清洗和分析。

我直接告诉 WorkBuddy 文件的位置和处理要求。

它自己在桌面上找到了对应的文件，通过 WPS 打开表格，完成数据清洗和处理，并 **将结果另存为一份新的表格** 。

**以前使用一些 AI 工具处理表格，还需要自己找文件、上传文件，处理完了再下载回来。**

现在直接告诉它文件在哪里、需要做什么，处理完成之后， **打开本地文件就可以查看结果了** 。

## 整理文件

除了文件清洗，在日常工作中还有一个事情就是整理文件了，打开桌面乱七八糟，要用的时候找不到。

例如我有一个文件夹，里面放了很多乱七八糟的 PDF，有扫描件、旧版本的文件，还有从微信保存下来的图片。

需要打印的时候，还得自己打开文件检查内容、调整页面方向、合并文件，挺费时间的。

于是我直接让 WorkBuddy 打开这个文件夹， **帮我整理出一份适合打印的 PDF** 。

它把相关 PDF 进行了合并，甚至连里面 **横版的页面也进行了竖版处理** ，整理完成之后就可以直接拿去打印了。

不过目前 WorkBuddy 的操控电脑能力还在众测阶段，相信后面随便产品的不断优化，会更加丝滑。

我也挺期待 WorkBuddy 接下来与腾讯生态的深度结合。

微信、企业微信、腾讯会议、腾讯文档，本身就是我们日常工作中高频使用的产品，这里面还有很多值得挖掘的 Agent 应用场景。

**Computer Use 的价值，也在于让 Agent 参与到我们已有的工作流程中，帮我们处理那些每天都要做、却又很琐碎的事情。**

我是苍何，我们下期见！

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过