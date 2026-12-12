# 电脑里装了十多个 Agent？试试让 Mira 来管理它们！

**作者**: 王平安

**来源**: https://mp.weixin.qq.com/s/3kQ90w_mH5oFUZ_hzkuXxQ

---

## 摘要

Mira 的定位说得很清楚：它不自己做智能体，而是把用户电脑上已装好的 Claude Code、Codex、Kimi Code、DeepSeek Harness 等原版 CLI 并排放进同一个工作台统一管理。每个会话是一个窗格，输入框下方分别选智能体、模型和推理强度，再下面是会话运行的文件夹；左边是七个页面：消息、会话、事项、文件、工作区、成员、自动化。两个细节值得记：模型是按会话选的，相邻两个窗格可以各用一个模型、结果对着看；额度也能按智能体分开配——选自己的账号或 API key 就不花 Mira 额度，选 Mira 额度则开箱即用、不用另外登录，一份余额可用 Claude、OpenAI、Gemini、Grok、Kimi、DeepSeek、GLM。工作区支持从 Cursor 导入历史记录；「成员」里的“助手”其实就是绑定了某个智能体加某个模型的独立职责单元。客户端支持 macOS、Windows、Linux、安卓、iOS。需要说明的是，本文含邀请链接与邀请码（可多领 15 美元额度），属推广内容。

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

前两天刷 Product Hunt，看到一个叫 Mira 的产品挂在日榜第一的位置上。它的 slogan 是“Build anything with anyone. At 100x throughput.”，意思是“ **与任何人协作，创造无限可能，效率提升 100 倍** ”，看起来还挺有意思。

## 工具介绍 🛠️

Mira 是一个共享的 AI 智能体工作区，同月拿到 Product Hunt 日榜第一。它要解决的事是：现在写代码的智能体太多了，Claude Code、Codex、Kimi Code、DeepSeek Harness，一个项目里常常要同时开好几个， **Mira 就是把这些智能体并排放进同一个工作台** 。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjfAMLc6zdibX0Qj40Rg7ichWnA5iclzjrQWlPGJyK7ia1hnqmaT7RvkA454vkzoA7e86ggMIHpt4FrMKUeY3Czmn5tLKeXLrXP8KibI/640?wx_fmt=png&from=appmsg)

**它自己不做智能体，跑的是你电脑上已经装好的原版 CLI** ，所以智能体自己更新了，Mira 这边跟着就能用上。官方文档也提到，没装的智能体可以在设置里直接装，不用敲命令行。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjeZy9zxAtkcs1DZJkwUkKiapHTgTicsiaM7jNZWDboJd57E54kcZfricdRW6182FsOeicZXxxVibUGxVJRXQcRkAOF77ITUmsgPsdNLY/640?wx_fmt=png&from=appmsg)

每个会话是工作台里的一个窗格，输入框下面选智能体、模型和推理强度，再下面是会话跑的文件夹。窗口左边是七个页面：消息、会话、事项、文件、工作区、成员、自动化。

## 快速上手 🚀

首先到官网下载客户端，支持 macOS、Windows、Linux、安卓、iOS 下载安装。当然，也可以把下面这句话复制给电脑上的 Claude Code 或 Codex 就行：

> Install Mira on this machine. Follow mira.pro/install.md

然后可以使用 Chris 的邀请链接 **https://mirasim.ai/r/a-ja2cbkkv** 或邀请码 **JA2CBKKV** ， **可以多领取 $15 的额度，所有模型都可以用** 。

登录完成后，按照新手引导进行初始化操作即可：

### 1.安装智能体

Mira 支持很多智能体，比如 Claude Code、Codex、DSH、Antigravity 等都支持，可以一键装推荐，其余在“更多智能体”里。按照需要使用的智能体点击安装即可。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjfAOW8YWukbj9U3jw8tw7bwNUuxicib4Cdzshw5PxueFaAXWufEGTwibYDaDwiaRKECNicgazgia6TZkMaU07cBmALUTJLYkJa9w9J6A/640?wx_fmt=png&from=appmsg)

### 2.额度配置

Mira 在使用时，可以 **为每个智能体设置使用额度的方式** ，比如选自己的账号或 API key 不花 Mira 额度，选 Mira 额度就是开箱即用，不用另外登录。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdSibTl7kCYqRWDN0rvHwXyjXKOQjzHACsKOIAV9Xx0h4n7G72Vupiaeb3HtvWV0HoRjaY87oXlbIQVOto39cN5Z7pKheprxsTV8/640?wx_fmt=png&from=appmsg)

### 3.选一种用法开始

从消息开始把事交给 Mira Bot，或者从会话开始自己指挥智能体，两种用的是同一批智能体和额度。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdLFwez99E4ckyJYQ9aqh1quQrVnKWkvgFbgvribA4jDsh5FdRnhz9CB8e5CuZxZ1rqpOYL3VP7vNDTBxCmcFhAG0L4Pj3Xicgrg/640?wx_fmt=png&from=appmsg)

已经在 CC Switch 里配好模型的电脑，会先弹一张欢迎卡片，点一下全部导入，不用再填一遍 key。

## 核心功能 🔍

### 1\. 导入其他智能体对话

在更换编程工具最麻烦的就是历史对话没办法同步到新工具上，Mira 就有 **支持从其他智能体导入历史对话进来** 。

点击下面“创建工作区”按钮，选择你需要的方式就可以，Chris 这里点击“从 Cursor 导入”，毕竟在 Cursor 重度用户了，有很多历史记录。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjc0TIxlDMUBAztyib6l4L5vpj4LrylVrRNuor5lJn3KQDrzHg1HDMbiaxopCa8P5zUAR6kMiappjX173Dib2HsL4YakWicefUPaiaApY/640?wx_fmt=png&from=appmsg)

接下来等待导入完成就可以：

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdpB5k8HPRTJy8fzxYdpIx2kcjLV8BahDPiaibFribqCDPFXgQibjdchmUCdcemV6JOUiaf792iao1qDkmuHkTGcibxVD8BswG8jQU8to/640?wx_fmt=png&from=appmsg)

这里选择你需要导入的项目即可：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjeBwO8TwzqGDqjiabibKqF6uvHJrzRuGwCYf6ribOyzDhGibB1lFfDiapMtZA25BatmEicXVn1rJ5zfGMoibUOJbRtiaSpQb3WibZCfEhmE/640?wx_fmt=png&from=appmsg)

### 2\. Mira Bot 和助手

Mira 还有 2 个重要功能：

1. **Mira Bot** ： 是空间自带的协调助手。它自己不干活：它知道每个助手的职责和手上的活，把你的事交给合适的助手，进度随时问它。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjfXyYemZoWqbUiaAFljZofZicrTjibvoKQxTosBXCqQAvCV8QmPaUQHrPO0I7YDOcrPE5zPsjLMXNpZXkVsINjmjgj3ITK2eLOTqQ/640?wx_fmt=png&from=appmsg)

2. **助手** ：是一个个独立有职责的智能体。每个助手背后是 Claude Code、Codex、Pi 这样的智能体，加上一个模型，能力和你自己开会话完全一样。助手都列在「成员」里。
![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjcaRuj3c1Aiaz8r1vGpxCcb2voyz7VoaKSWh4vJZy7yFqdg86QQ6NJZvGWenum8d90SKUMxw9E68zn3GAFNVcmd6icoEXBjItiaib0/640?wx_fmt=png&from=appmsg)

### 3\. 并行多个智能体

每个会话有自己独立的智能体进程、对话记录和队列，会话在不在屏幕上都在跑。 **官方也有说并发不设上限** ，也可以在设置的运行规则里给"同时运行的会话"设个上限，超出的会显示“等待名额”，前面的结束就自动开始。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjcLwgkUiaf74bS97HR5FFCGibNFH9ndFaka4dZgAuzuUcEOWBPCQChTz52zazhEB9a2XfCCNQzlSS0zqjwDCKjyPRhuibmFsh0kia0/640?wx_fmt=png&from=appmsg)

中途换智能体的时候，切换后之前的对话会一并带过去。

### 4\. Worktree 同时修改一个仓库

多个智能体同时改一个仓库，最怕互相冲突。Mira 目前也是使用主流的 Git worktree 方案，给每个会话单独开一个 Git worktree，各自在自己的分支上干活，你看 diff 决定怎么合。

### 5\. 全景和灵动岛

Mira 这里有两个很有意思的功能：

1. 右边栏的“全景”把所有会话按发起人排开，所有助手按谁给它派的活排开。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjeYKAeNKfVW6SjzH0NtZXANiaKj2hE5eWNdJBU7zhdDiaXnr9d7jIyfv0Sib7bP49oQtSDeBCjjU049gd5AOgxKxcsKibic5ULfcPO8/640?wx_fmt=png&from=appmsg)

2. 屏幕顶上的灵动岛， **会显示你发起的每一轮在跑、在等你还是跑完了** ，权限请求和简单提问能直接在上面回答，默认是关的，在外观里打开后。鼠标放上去会显示完整的进度。
![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdZrCP77RMsqAzmIsQocGqibvRYCNfxp3nYDeLXrWTiaO5nfUc1iaic3RZk5O6LSb0jgYALqiaFoCF0dq8aicib9ruBt1tvKic3ia2Qic5tw/640?wx_fmt=png&from=appmsg)

### 6\. ⌘K 搜得到对话正文

命令面板按 ⌘K 打开，会话按"等你处理、运行中、最近活跃"排。输入满两个字符之后会开始检索对话正文，空格分词，加引号当整体匹配。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjeNXESoibbQ4Rp3IicXI4XouI2Q9MgvaiaiaToBIDFJNsrnHghypTBE3iakD0ibrj94XcIkW3ia2yaWUiaVYL6Mh8jNq7iaOic5K57VnickKE/640?wx_fmt=png&from=appmsg)

### 7\. 一份余额使用所有模型

模型按会话选，相邻两个窗格可以各用一个模型，结果对着看。不仅可以用自己的订阅或 API key 不花 Mira 额度，还可以用 Mira 额度就是一份余额，去使用 Claude、OpenAI、Gemini、Grok、Kimi、DeepSeek、GLM 模型。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdhxayMwwQNcDY9HdYZwNpzQqT1VfKEX7RhXtSLITZ9hV8sQB7MUVt3I9kvNguNTd0PBOvTMFDjD6RoIpkymibLyJRgic0icuDupc/640?wx_fmt=png&from=appmsg)

## 订阅购买 💰

最后这里，Chris 在补充下，Mira 对中国用户还是非常友好，官网和客户端都有中文，并且 **支付方式也支持微信支付** ，这个就值得夸一下，不错不错。

这样就可以用微信支付购买，使用 Claude、OpenAI、Gemini、Grok 等国外的最新模型了。

另外，大家可以使用 Chris 的邀请链接 **https://mirasim.ai/r/a-ja2cbkkv** 或邀请码 **JA2CBKKV** ， **可以多领取 $15 的额度，所有模型都可以用** 。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjeUia0gb79xJx9wtS5RFtib5q95icuUSQOyUJQNjj6cSic1WP87MBD3ecLTGVt68awSn9WEp7hWdhFNMYvVz8FCdbahibvO3dtque1E/640?wx_fmt=png&from=appmsg)

## 总结 📝

Mira 最核心解决的是：将各种智能体并排放进同一个工作台，11 个原版 CLI 直接运行，不重写一遍。

其中，有几个不错的地方：

1. 安排任务不用自己开窗口，事情丢给 Mira Bot，它自己拆活分给助手，你只管在关键处拍板。
2. 多个窗口管理方便，并发不设上限，每个会话独占一个 Git worktree 互不冲突。
3. 可以用自己的账号或 API key 不花 Mira 额度，想省事就用 Mira 额度。
4. 旧工具里的项目和工作区能只读导入，不动你原来任何东西。
5. 对中国用户也算友好：官网和客户端都有中文，支付支持微信支付。

Chris 的邀请链接 https://mirasim.ai/r/a-ja2cbkkv 或邀请码 JA2CBKKV，可以多领 $15 额度，所有模型都能用。

小知芽是 Chris 开发的一款微信小程序，帮你把公众号、链接、文件和想法随手存下来，再用 AI 整理重点，方便以后找回来、用得上。 点击下面卡片，试一下吧。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过