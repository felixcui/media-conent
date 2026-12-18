# 从 GPT-Live 到 Skydive，实时智能体全双工架构一文读懂

**作者**: AI技术立文

**来源**: https://mp.weixin.qq.com/s/jCybBoJXHcnGMoFIjx9Sfg

---

## 摘要

AI技术立文拆解 OpenAI 两代实时智能体：GPT-Live 去掉独立的轮次检测器，让专用语音模型边听边说（全双工），复杂任务异步委派给后台前沿模型（GPT-Live-1 + GPT-5.5 Instant），并把上下文压缩做成「双实例切换」——后台压历史、预热新实例、短暂并行后接管，避免重做 prefill 卡住语音；再用推测/权威两套视图调和连续语音与离散消息。Skydive 把这套搬到电脑操作：桌面视频连续输入、语音以原生音频 token 进模型，动作执行期间仍能观察并接受改口；同模型对比，反应速度默认档 17 倍、最快档 26 倍，OSWorld 2.1 单任务从约 11 分钟降到约 2 分钟。中途如何接收新输入，文章列了三条路径：token 交错、Moshi 式多流时间同步、分块持续推理（每 100ms 一次观察这个量级），并推测 GPT-Live 偏多流、Skydive 偏交错加事件驱动。结论：Agent Loop 从串行观察-思考-执行，转向感知、推理、执行各走时间线。

---

## 正文

AI技术立文 AI技术立文

在小说阅读器读本章

去阅读

最近，OpenAI 发布的 Skydive 火了。试用之后，最让我惊讶的是，它反应这么快，操作还能这么准。

我们熟悉的 ReAct Agent Loop 通常是串行的。模型先观察屏幕，再决定下一步，等动作执行完，才能看到新的画面。要是每一步都得等上一轮跑完，Skydive 怎么能反应这么快？OpenAI 到底改了什么？它还在用我们熟悉的那套 Agent Loop 吗？

要弄清楚这个问题，我把 Skydive 的核心链路拆成了三块。

1. **端上能力**
	Skydive 在 Mac 上怎么采集屏幕、接收语音、执行操作？最近已经有不少文章通过反编译客户端分析了这部分实现。
2. **后端模型**
	模型内部如何处理连续的音视频输入？我能找到的公开材料有限，模型架构也不是我的专业方向。
3. **Agent 工程**
	模型还在推理，鼠标还在移动，这时候用户改了主意，系统怎么让这条新指令及时影响下一步操作？这是我在这篇文章里最想弄清楚的问题。

要理解第三点，可以先从一个更熟悉的体验说起。

当你和 ChatGPT 语音聊天时，可以在它说话的过程中随时插话。当你使用 Skydive 操作电脑时，也可以在它移动鼠标、切换窗口的过程中，随时告诉它改变目标。

这两个看似不同的产品，实际上面临着同一个技术问题：

**一个正在进行推理和输出的模型，如何持续接收外部世界的新信息，并据此调整自己的行为？**

2026 年 8 月，OpenAI 发表了一篇工程博客，《我们如何在六个月内构建快速响应的实时语音 AI 系统》 <sup>[1]</sup> ，详细介绍了 GPT-Live 背后的持续推理、有状态会话、异步委派和媒体传输架构。

四个月后，OpenAI 发布了 Skydive <sup>[2]</sup> ，将连续的桌面视频和原生语音输入引入电脑操作智能体。

将这两个产品放在一起看，可以发现 OpenAI 正在逐步改变我们熟悉的大模型交互架构。

过去，大模型以一次次请求为单位工作。现在，模型开始在一个持续运行的会话中感知、思考和行动。

## 一、从轮流对话到全双工交互

理解 Skydive，可以先从实时语音系统的演进说起。

早期的语音助手普遍采用级联架构。

![级联系统逐段传递语音](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic2ialldMxeLNwQOen1f0MbkBQ2qnfpJwKOz893gzqyzZtXLH2Gb0rRW5wmRnCmkyZFykCs7g7pEjLnOucpnuD5E08ic853l0SuLc/640?wx_fmt=png&from=appmsg)

级联系统逐段传递语音

三个模型依次工作，前一个阶段的输出成为后一个阶段的输入。

这种设计带来了额外的处理延迟，也会让语调、停顿、情绪等信息在语音转写过程中丢失。

后来，原生语音模型出现了。模型可以直接理解音频并生成音频，省去了中间的文本转换过程。

但交互方式依然存在一个关键约束。

![轮次检测器决定何时放行](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic1XkF9Q8RUMof7oQoCHpvvKexrZul4x0mv13DDaqFXkXHj81kia8qqvhiaZseoy7zoeJIp576dnD6J24qwAiannLRuymlyKrbgQRs/640?wx_fmt=png&from=appmsg)

轮次检测器决定何时放行

系统需要判断用户什么时候说完了一句话，才能启动下一轮推理。

判断得太早，助手会打断用户。判断得太晚，用户又会感到明显的迟钝。即使后面的语言模型非常聪明，它也只能等待前面的检测器做出判断。

GPT-Live 移除了实时音频路径中的独立轮次检测器，让语音模型同时承担听和说的工作。

![说话时，模型仍能听到用户](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic0icZ3Sdk4ZuADBweZA1Ul882lEcNelnlUUruuuTOAJBByPoAqK43DibOIpyp8rPQ0q9XGyjOCSIBwEwjl6CMiccmh43Sia10BUIqk/640?wx_fmt=png&from=appmsg)

说话时，模型仍能听到用户

即使助手正在说话，用户的声音依然可以持续进入模型。

模型可以结合当前语境判断，什么时候应该继续说，什么时候需要停下来听，什么时候只需要简单回应一句“嗯”。

这就是全双工（Full-Duplex）交互。

**过去，轮次是模型推理的前提。现在，轮次可以成为模型交互的结果。**

## 二、GPT-Live 如何一边说话，一边思考

如果一个模型既要保持自然的对话节奏，又要完成复杂推理、网络搜索和工具调用，很容易出现延迟冲突。

一次搜索可能需要两秒，一次复杂推理可能需要十几秒，而自然对话中的回应往往需要在几百毫秒内发生。

GPT-Live 采用了双模型协作架构，将实时对话和复杂任务分开处理。

![语音模型把复杂任务交给后台](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic1u7QbWH9md9oZspCHLXRV9ZspqC0mClwcvibGxLZZKOoqicOtV5rN1WBGiaMl33rs3y6uuCUv3Jf3k1ZrqOoiahgxhUSF8lxU9u1o/640?wx_fmt=png&from=appmsg)

语音模型把复杂任务交给后台

在 OpenAI 公布的示例中，GPT-Live-1 负责维持实时对话，GPT-5.5 Instant 在后台处理需要更深入推理的任务。

例如，用户提出一个请求：

> 帮我查一下明天杭州的天气，看看适不适合去西湖骑车。

语音模型可以立即发起后台搜索，同时继续与用户交流。

假设搜索结果还没有返回，用户又补充了一句：

> 我说的是明天下午，三点以后。

此时，语音模型依然能够接收新的条件，并在后台任务返回后结合最新信息组织回答。

整个过程可以抽象为两条并行的执行路径。

![搜索期间，实时对话仍在继续](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic2W8ObficceRsN9s7DPRAlQz2HBFQqUQdSlv2blQ7LdEFH4h97dGvkBcZxXdXFjJTD7W7ggP80piaHlDbGhp66k0BuxAgLibaibyBs/640?wx_fmt=png&from=appmsg)

搜索期间，实时对话仍在继续

即使后台任务出现延迟，实时音频仍然能够正常流动。

为了进一步降低委派延迟，OpenAI 在语音会话启动时，就会提前为前沿模型创建推理会话，完成初始上下文的预填充（Prefill），并准备好相关工具。

后续委派尽可能复用已有的推理会话和缓存。

这意味着，系统在用户真正提出复杂问题之前，就已经开始为处理这些问题做准备。

## 三、持续推理如何维持一个长时间运行的会话

传统大模型推理通常可以分为两个阶段。

- **Prefill**
	：处理输入上下文，建立 KV Cache。
- **Decode**
	：基于已有上下文，逐个生成新的 Token。

一次典型的交互过程如下：

![每次请求分别完成推理](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic199LkAEeIopSmoEyOzjLzVMveGSZVZSHFE82wZJ0FicibU9fNUnS0CfzlexZV3Lh54Px7HObP7e7wrh040zF2a02b0xGOAF8vyU/640?wx_fmt=png&from=appmsg)

每次请求分别完成推理

即使系统使用了 Prompt Cache 来减少重复计算，应用层仍然可以围绕一次次请求组织工作。

GPT-Live 面临的情况有所不同。

用户可能连续交谈几十分钟，音频不断进入模型，模型也在持续生成新的内容。

![同一会话中持续处理音频](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic2NQlhGe2nniavQJSWsv8lgdwBqKviaHJiasA4XzMvkEtm6QS1E5wPfO5H1pJ7vRicX8o4ZnFfEcUnsjV7lonyu0viauYeCeA8El4bs/640?wx_fmt=png&from=appmsg)

同一会话中持续处理音频

OpenAI 为此构建了一套有状态推理系统（Stateful Inference）。

持续增长的上下文、不断占用显存的 KV Cache，以及推理实例的动态上下线，都需要在会话运行期间得到处理。

其中最有意思的是上下文压缩。

### 上下文压缩也可以在线完成

一个长时间运行的会话，最终可能超过模型的上下文窗口。

常见的解决办法是压缩历史记录，保留重要信息，再使用新的上下文继续推理。

但历史上下文一旦改变，原有 KV Cache 就可能失效，模型需要重新进行 Prefill。

![重新预填充会暂停当前推理](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic1k05d60IsiaHKomC0n4NOf6WgZL3cDCbeq3OxBIu8aotAIWmIKY02aWpSiaufnLbGh6VCevVKF8d99ug0FMCBE5Xc9VI8Ch4qfg/640?wx_fmt=png&from=appmsg)

重新预填充会暂停当前推理

对于文本聊天，这可能只是一次稍长的等待。对于实时语音，用户会听到明显的停顿。

GPT-Live 将上下文压缩处理成了一次模型实例切换。

![新实例就绪后再接管会话](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic1xTMF9QF1gicqjdGdaIyUYEQYdkxniaRQZUqLpKKD2l3PByHagO8oIuic8BjByLfpIaqDGETbLoXtnuVK5R1P62nHUG8A1qmCfy0/640?wx_fmt=png&from=appmsg)

新实例就绪后再接管会话

具体过程如下：

1. 实例 A 继续处理当前会话。
2. 系统在后台压缩历史上下文。
3. 启动并预热替代实例 B。
4. 使用压缩后的上下文完成 Prefill。
5. 两个实例短暂并行推理。
6. 实例 B 准备就绪后接管会话。

这套机制也可以用于推理实例的正常迁移。

它和分布式系统中的在线迁移、蓝绿部署有些相似。旧实例继续提供服务，新实例在后台完成状态准备，最后进行切换。

至于两个实例如何同步迁移期间新增的音频、推理状态和输出边界，OpenAI 尚未公开具体实现。

## 四、连续的交互，离散的消息

GPT-Live 工程博客中还有一个容易被忽略的细节。

虽然语音模型已经能够持续交互，但 ChatGPT 周边的大量系统仍然依赖离散消息。

聊天记录、历史会话、安全分析、数据统计，都需要知道用户说了什么，助手又回答了什么。

假设发生这样一段对话。

![一次插话如何改变对话记录](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic2oAiaA30eyOicGVUbfHmE4SXgIicdacToQQTdOia1E0JkCexZAafOEicBuzd02euNZvqDMabh62Y7MegLnv3121CX9AmwyrkZRWS7c/640?wx_fmt=png&from=appmsg)

一次插话如何改变对话记录

这些声音可能彼此重叠。

助手的“嗯”是否应该单独保存为一条消息？用户前后两段话应该合并还是拆开？用户插话以后，助手已经说出的内容该如何记录？

OpenAI 为此维护了两种对话视图。

|  | 推测视图 | 权威视图 |
| --- | --- | --- |
| 英文 | Speculative | Canonical |
| 目标 | 及时反映当前交互 | 准确记录已经发生的内容 |
| 更新方式 | 允许持续修正 | 确定后保持稳定 |
| 使用场景 | 实时对话界面 | 日志、分析、历史记录 |

服务器根据部分转写结果和时间信息，逐渐确定每段语音的说话者、内容和边界。

实时界面可以先展示尚未完全确定的消息，后续再进行修正。分析和持久化系统则使用已经确定的结果。

![同一段对话形成两种视图](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic2AAB4icMiaB2NnAIAFfCicHDGtZ1HUbzYnDjl5HrgJnF58BQ5mcrRxHMx0HX782M1RPNKstu7u2Q5uXD4vfYOGOewe1ib4geNnclM/640?wx_fmt=png&from=appmsg)

同一段对话形成两种视图

这对 Agent 架构设计有一个很重要的启发。

今天大量 Agent Framework 都围绕一个 `messages[]` 数组组织上下文。用户发送一条消息，模型生成一条消息，工具返回一条消息。

在持续交互系统中，真实发生的过程远比消息列表丰富。

**消息逐渐成为连续交互过程的一种事后表示。**

## 五、Skydive 将全双工交互扩展到了电脑操作

回到 Skydive。

传统 Computer Use Agent 通常运行在一个观察、决策、执行的循环中。

```python
while not task_completed:
    screenshot = await capture_screen()

    action = await model.generate(screenshot)

    result = await execute(action)
```

模型获取截图，根据截图决定下一步操作。客户端执行动作，再获取新的截图，交给模型继续判断。

![执行完动作才能再次截图](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic0WclCedUoskbcknvfMHEibKgibF4G8oicxb2X0GMUqerGqzrsRZruiaqaddLGgPpkibdYzla6UKMFpM02a1IWw5WQlyTtEUUYtLQoM/640?wx_fmt=png&from=appmsg)

执行完动作才能再次截图

这种架构存在一个明显的问题。

模型在思考期间，屏幕可能已经发生了变化。模型在执行动作期间，用户也可能改变了自己的意图。

例如，模型根据一张截图决定点击某个按钮。在鼠标移动的过程中，一个弹窗突然出现，覆盖了原来的按钮。

如果模型必须等到当前动作执行完毕，才能获取下一张截图，那么它就失去了提前修正操作的机会。

Skydive 改变了这一点。

根据 OpenAI 官方介绍 <sup>[2]</sup> ，Skydive 会将整个桌面的实时视频持续传入模型，动作执行期间模型依然能够观察屏幕。用户的语音也会以原生音频 Token 的形式直接进入模型。

![动作执行期间，桌面画面持续传入](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic3htEh9JHdzML28oKapXHNA7LAibbwnE3r5xsK1g9N0zNt9ibugxNsCwXRykE1sqIXOgwFQ01TUxDic5fwicojH4ujIIccdY4Qia1hg/640?wx_fmt=png&from=appmsg)

动作执行期间，桌面画面持续传入

假设用户正在让 Skydive 打开 A 项目的日志。

模型已经开始移动鼠标，用户突然说：

> 等等，先看 B 项目。

如果 B 项目的窗口已经出现在屏幕上，模型就有机会结合最新语音和桌面画面，提前调整接下来的操作。

这里需要区分两个能力。持续感知让模型有机会更早改变决策，已经提交的动作能否撤销，还取决于客户端的执行和取消机制。

OpenAI 公布的性能数据也很值得关注。

| 指标 | 传统 Computer Use | Skydive |
| --- | --- | --- |
| 对比模型 | GPT-6.1 Terra | GPT-6.1 Terra |
| 桌面输入 | 离散截图 | 连续视频 |
| 反应速度 | 基准 | 默认档提升至 17 倍 |
| 最快档反应速度 | 基准 | 提升至 26 倍 |
| OSWorld 2.1 单任务耗时 | 约 11 分钟 | 约 2 分钟 |

在准确率相近、使用相同模型进行对比的情况下，Skydive 将单任务耗时缩短到了原来的五分之一左右。

这些收益来自推理、网络和客户端等多个环节的共同优化。

GPT-Live 让模型可以边说边听，Skydive 则让模型可以边操作边观察。

两者正在打破同一种交互约束。

## 六、模型究竟如何在生成过程中接收新输入

到这里，我们讨论的大部分内容属于系统工程。

WebRTC 解决媒体传输，异步 RPC 解决工具阻塞，有状态推理解决会话延续，双实例切换解决上下文维护。

但还有一个更底层的问题。

假设模型正在生成一句话：

> 好的，我现在帮你打开……

与此同时，用户突然说：

> 等等，别打开！

对于一个正在执行自回归 Decode 的 Transformer，这段新语音究竟如何进入正在进行的推理过程？

目前公开的研究和开源实现提供了几个值得参考的方向。

### 1\. Token 交错（Interleaving）

传统自回归模型通常先处理输入，再持续生成输出。

![先处理输入，再生成输出](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic17rWBjklkek9jw6EEtJibgmuYU4BPsg2DRXoHqkrIPoPkq0BESMCW2jbekb3ddJBxnPlempQYcKBamCPfIkM53DdCUwpaLHG74/640?wx_fmt=png&from=appmsg)

先处理输入，再生成输出

其中 U 代表用户输入，A 代表模型输出。

为了实现持续交互，可以将新的输入和模型生成内容交错排列。

![新输入穿插在输出之间](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic0DdFcuBdUzv3syt3yCxaxThAMl2Qd6hFXZQfS3gEQ5eIRTcTIXrv7zyJfia70KotBialbPfLWXNx3uU9klOicchlgFDnXeZHrntM/640?wx_fmt=png&from=appmsg)

新输入穿插在输出之间

每生成一小段内容，就允许新的外部信息进入上下文。

这样，模型生成 A4 时，已经能够利用 U4 提供的信息，并且可以继续复用此前建立的 KV Cache。

对于多模态模型，这种序列还可以进一步扩展。

![推理过程中加入新的画面和声音](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic3vicTcZIS5jVLfHTibHaa46icLlktcHKcVoJHicNHQ4wtibTAfBXRfDKSpePgXcWLwBdeswuFJLkREibO0GQHuJTDoS7fE6KrpYyvwk/640?wx_fmt=png&from=appmsg)

推理过程中加入新的画面和声音

模型在推理过程中不断获得新的观察结果，后续生成也随之发生变化。

### 2\. 多流并行（Multi-Stream）

另一个方向可以参考 Kyutai 开源的 Moshi <sup>[4]</sup> 。

Moshi 将用户音频、助手音频以及助手内部生成的文本组织成多个时间同步的信息流。

![同一时间步处理多个信息流](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic0WhuwDNc5r1iabPQxiazvj8XLuoicylMI5RK3UibRdaTjAs7FHNf0ns5WNmvzpNNqRbNKjj8G9RW7gVfvDAGx7eoT57ez5NMfxYWk/640?wx_fmt=png&from=appmsg)

同一时间步处理多个信息流

模型沿着时间维度推进，在每个时间步处理不同通道的信息。

这种架构非常适合表达真实对话中的同时发言、停顿、附和和打断。

用户说话时，助手可以保持沉默。助手说话时，用户的声音依然在持续进入模型。

在这样的时间序列中，沉默也成为模型可以学习的一种行为。

### 3\. 分块式持续推理（Chunk-based Streaming）

还有一种值得关注的实现方式，是将输入和推理过程划分成较小的计算块。

以桌面智能体为例，假设系统每隔 100ms 获得一次新的观察。

![分块推理让下一次观察改变动作](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic24mJ4LMyX2eNacJaj2UpBCSCWpIiayjDOibgK2ibSOXR5jmpGFrW1I4p6ltLFZ9PoA6QkuuiaTqU2cxsCnzFt8p6lyXLJaReRXApM/640?wx_fmt=png&from=appmsg)

分块推理让下一次观察改变动作

一个简化的推理调度过程可以写成：

```python
while session.active:

    # 接收推理期间到达的新信息
    if input_queue.has_new_data():
        tokens = input_queue.consume()
        model.prefill(tokens, kv_cache)

    # 推进一小段推理
    tokens = model.decode(
        kv_cache,
        max_tokens=16
    )

    # 解析并异步执行完整动作
    action_parser.feed(tokens)

    if action_parser.has_complete_action():
        executor.submit(action_parser.pop())
```

这里的 100ms 和 16 个 Token 都是示意参数。

关键在于控制单次连续生成的长度，让新到达的信息有机会及时进入模型。

当然，仅仅修改推理引擎还不够。模型也需要经过相应训练，学会理解生成过程中突然插入的视觉、音频和其他环境信息。

MiniCPM-o <sup>[5]</sup> 的流式多模态和全双工实现，为研究这类问题提供了一个很好的开源参考。

这三种方案也可以相互组合。Token 交错和多流并行主要解决信息如何表示的问题，分块推理主要解决什么时候处理新信息的问题。

## 七、GPT-Live 和 Skydive 更可能采用哪种方案

OpenAI 尚未完整公开两个产品的模型内部架构。不过，根据已有技术材料，仍然可以做一些有依据的推测。

### GPT-Live 更可能采用时间同步的多流方案

首先，GPT-Live 需要同时处理两条连续的音频流。输入有真实的采集时间，输出有严格的播放时间要求。即使双方都没有说话，时间依然在推进。

其次，OpenAI 需要在应用层重新构建离散的对话轮次，说明实时交互过程已经能够独立于传统消息结构运行。

最后，GPT-Live 拥有专门的实时语音模型，复杂的推理和工具任务可以委派给其他前沿模型。这为专门优化连续音频建模提供了条件。

这些特征与 Moshi 一类多流架构具有较高的契合度。

不过，时间同步的单序列交错同样可以实现这些能力，因此目前还无法确定 GPT-Live 内部究竟使用了哪一种 Transformer 结构。

### Skydive 更可能采用交错输入与持续推理

Skydive 有一个更加直接的技术线索。

在发布会 05:38 附近 <sup>[3]</sup> ，OpenAI 介绍原生音频和桌面视频如何进入前沿推理模型时，使用了一个关键表述：

**Interleaved with the thinking。**

音频和视频会穿插在正在进行的思考过程中。

这和单纯在后台持续采集视频存在明显区别。即使每秒获取几十张截图，只要模型必须等到当前生成结束才能读取下一张图，新的观察仍然无法及时影响正在进行的决策。

此外，Skydive 的动作输出具有明显的异步特征。

![音频连续播放，动作按需发生](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic2xia2H2HGdd5Eo0BMYnQmIVfV3hOSy7IficZVXAb9vh8a5MbkTBficRrhWQMm3gGdib6ecEeInDV1hxWHkruicRMUpfGsyQQyndR6Q/640?wx_fmt=png&from=appmsg)

音频连续播放，动作按需发生

模型可能需要思考两秒，然后连续点击三次，再等待页面加载。

对于这种稀疏、不规则的动作输出，多模态输入交错与可变长度的分块推理，在工程上是一种自然的选择。

结合两个产品的特点，我更倾向于下面的架构判断。

| 技术层次 | GPT-Live | Skydive |
| --- | --- | --- |
| 模型层 | 专用实时语音模型 | 多模态前沿推理模型 |
| 输入组织 | 时间同步的多流输入 | 音视频与推理交错 |
| 推理调度 | 随媒体时间持续推进 | 分块推理或事件驱动 |
| 输出方式 | 连续语音 | 异步桌面动作 |
| 状态管理 | 有状态推理 | 可能采用类似机制 |
| 任务执行 | 异步委派 | 推理与动作执行并发 |

其中，输入组织和推理调度属于基于公开信息的技术推测，具体实现仍有待进一步披露。

## 八、Skydive 使用了 GPT-Live 吗

现在可以重新回答这个问题。

GPT-Live 工程博客在介绍实时媒体路径与应用逻辑的分离时，已经明确提到，这套架构为 ChatGPT 桌面应用中的电脑控制和智能体协调能力提供了支持。

这篇文章发表于 8 月，而 Skydive 在 12 月发布。

从技术演进的角度看，两者很可能存在基础设施层面的延续关系。

![两种应用可能共享的基础设施](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic1QfDiaMDfSkOAXfSjaJQq5iaWf4lZnEibxfoxGhWnnXgLfWgc24C5e6lzFK9AToYTYoOeYJk35G6xeiajV8qZMoDe9mlx6DX4NotE/640?wx_fmt=png&from=appmsg)

两种应用可能共享的基础设施

这张图表达的是一种可能的技术继承关系。

目前没有足够的公开证据证明 Skydive 直接使用了 GPT-Live-1 语音模型，也无法确认两个产品复用了完全相同的推理服务。

但 GPT-Live 已经为这类系统验证了一套重要的工程思路：让媒体流持续进入模型，让耗时任务独立运行，让会话状态在长时间交互中得到保留。

Skydive 将这些问题进一步扩展到了视觉感知、复杂推理和真实环境操作。

## 九、Agent Loop 正在发生变化

过去几年，我们习惯用下面这个循环描述一个智能体。

![执行动作后重新观察](https://mmbiz.qpic.cn/sz_mmbiz_png/IUJGIjicknic3qib3t1DvPSZtLvOP273ANPfDIgP7NuhVLbOLV4n03gbYThnxI5ewicz4rCVJAwljySEBiagknRa4v9fl18YwUI7AyHXicg5u9tibU/640?wx_fmt=png&from=appmsg)

观察环境，思考下一步，执行动作，再次观察环境。

ReAct、Tool Calling、Computer Use，以及大量 Agent Framework，都可以用这个循环来理解。

它的局限在于，现实世界不会等待模型完成当前推理。

用户还在说话，网页还在加载，窗口可能发生变化，之前提交的任务也可能随时返回结果。

全双工架构让这些过程开始沿着各自的时间线运行。

![感知、推理与执行各自推进](https://mmbiz.qpic.cn/mmbiz_png/IUJGIjicknic2fezwuIItCnqjjHej2icmjelFqIRrK4XegrPQTNa9oDhiaicpQrkxVy5SkCOeTFLCMVkPwwOkgAu0DjRg4ZCvc6kpgGicKLum7M3A/640?wx_fmt=png&from=appmsg)

感知、推理与执行各自推进

观察、推理、执行依然存在，只是它们不再共享同一个严格串行的循环。

随之而来的，是一系列新的工程问题。

- 新信息应该在什么时候进入正在进行的推理？
- 用户改变目标以后，已经提交的动作如何取消？
- 后台任务返回的结果是否仍然符合当前意图？
- 连续视频和音频如何控制上下文增长？
- 推理实例迁移时，如何保持状态和输出的一致性？

这些问题可能会成为下一代 Agent Runtime 的核心职责。

GPT-Live 和 Skydive 给出了两个非常有代表性的例子。

一个让模型在说话的时候继续听，一个让模型在行动的时候继续看。

**当模型能够持续感知一个正在变化的世界，大模型应用的基本运行单位，也就开始从一次请求，变成一段持续存在的会话。**

---

### 参考资料

1. OpenAI，我们如何在六个月内构建快速响应的实时语音 AI 系统  
	https://openai.com/zh-Hans-CN/index/continuous-voice-interaction-with-gpt-live/
2. OpenAI，Meet Skydive  
	https://openai.com/index/meet-skydive/
3. OpenAI，Skydive 发布会技术讲解  
	https://www.youtube.com/watch?v=suIHOhNhgao&t=338s
4. Kyutai，Moshi — Real-time Full-duplex Spoken Dialogue  
	https://github.com/kyutai-labs/moshi
5. OpenBMB，MiniCPM-o  
	https://github.com/OpenBMB/MiniCPM-o
6. OpenBMB，MiniCPM-o 全双工架构设计  
	https://github.com/OpenBMB/MiniCPM-o-Demo/blob/main/docs-app/content/docs/en/architecture/duplex.md

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过