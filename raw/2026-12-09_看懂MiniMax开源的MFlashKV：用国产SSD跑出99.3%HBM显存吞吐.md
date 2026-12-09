# 看懂 MiniMax 开源的 MFlashKV：用国产 SSD 跑出 99.3% HBM 显存吞吐

**作者**: 金色传说大聪明

**来源**: https://mp.weixin.qq.com/s/T1uC11cjV4r6GCQOQFFKQQ

---

## 摘要

这篇把 MFlashKV 的数字和技术路径都摊开了。核心对比：存 KV Cache 的成本从 HBM 的 220 美元/GB 降到 NVMe SSD 的 1.25 美元/GB，降幅 99.4%（按 2026 年 11 月均价估算，换算约 8.38 元/GB），速度几乎没让步——在 M4 的 768 并发编码 Agent 回放里，SSD 方案每个 token 的中位生成耗时 14.2 毫秒、与全 HBM 一致，吞吐达到全 HBM 的 99.3%。技术上四件事拼起来：一是目录压缩，训了一个带权重的 Softmax Pool，每 4 条相邻目录合成 1 条时用每层学出的探针打分、保留最重要的，再量化成 FP4 存显存，目录长度降到四分之一；二是把 CPU 从数据通路上移开，在装 SSD 的机器上挂一个轻量内核模块 mflashkv_target.ko，启动时接管 NVMe 控制器，把提交队列、完成队列、暂存格和 4 字节门铃寄存器暴露给网络；三是 GPU 自己驱动网卡，把 64 字节的 NVMe 读指令写进远端 SSD 的提交队列，SSD 控制器读 4 KiB 页面进暂存格，再由 GPUDirect RDMA 搬回显存；四是整套跑在 3 万亿参数的 M4 生产集群上（16 路数据并行解码节点、4 个节点共 32 块 NVMe），回放真实 DeepSWE 编码会话。并发从 768 拉到 1920 时，768 档 MFlashKV 等盘时间只占 1.7%，吞吐是 Janus 的 1.71 倍，中位每 token 耗时低 48.9%。开源部分还包括 GPU 与华为昇腾直连读写 SSD 的底层引擎。

---

## 正文

金色传说大聪明 金色传说大聪明

在小说阅读器读本章

去阅读

众所周知，现在 HBM 显存贵上了天

而在周日的 MiniMax 伙伴日上，MiniMax 的 CEO 闫俊杰公布了一项黑科技： **为了少依赖 HBM 显存，把 3 万亿参数级别 MiniMax M4 的 KV 计算搬到了 SSD 固态硬盘上**

而现在，又来了一项堪称壮举的事情：

**MiniMax 把 MFlashKV 开源了**

![https://github.com/MiniMax-AI/MFlashKV](https://mmbiz.qpic.cn/mmbiz_png/jXSGuwJvpdg3kpEEz19icQN3H6C04GUjkZW6R1icKlfTahTFZO65Ep8kXuib2tvYQNoyBMic0Cw3NALHk3iaRNMovMjUVNibYNVLMFSibtUz0lrMRQ/640?from=appmsg)

...真的...瑞思拜

作为对比，用来储存大模型 KV Cache（你可以理解为上下文）的成本，被从 HBM 的 `$220/GB` ，一路杀到了 NVMe SSD 的 `$1.25/GB` ，降了 `99.4%`

**而在这过程中，速度并没有受到影响** ，在 M4 的 `768` 并发编码 Agent 回放里， **SSD 方案每个 token 的中位生成耗时只有 14.2 毫秒，和全 HBM 一致，吞吐达到全 HBM 的 `99.3%`**

![](https://mmbiz.qpic.cn/mmbiz_png/jXSGuwJvpdhYcnFTNQJEicssU0j1hFJCXFFvLOzItgPvn2lw4ktM4t8nu5sR2aYC6EsjGLibBx3O4CxUMdBLCcscnRB6icYx68skvIxTzqGl2w/640?from=appmsg)

而且今天的这份开源，能够让 GPU 和华为昇腾芯片直连读写 SSD 的底层引擎，牛逼！！！！！

那么就让我们一起通过本文来看看，MFlashKV 时如何利用比显存慢几个数量级的固态硬盘，跑出旗鼓相当的速度

---

## 为什么显存会被撑爆

平时跟大模型聊天，聊得越久，系统占用的显存就越大。大模型每读进一段话，都会把算出来的中间状态存下来，也就是常听到的 `KV Cache` ，这样每生成下一个 token 时，只需要翻前面存好的记录，省得把几万字历史从头算一遍

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/jXSGuwJvpdjqCGEslP1Cc30ibMQUwrXVnKeStgFpjiaMV1ibO5J4Har1Wib8wl2lic1x0CJ4ao4fiap0ToQw0ejb60tmNbrQwKd9l1Tvp1bNa5ibfw/640?wx_fmt=gif)

单轮问答聊完就可以清掉，但多轮 Agent 是另一回事，Agent 动辄几十轮的雷霆大思考，会把各种信息都塞进上下文。在 MiniMax 回放的编码任务 `DeepSWE` 里，单个会话的历史 KV 中位数就占了 `5.48 GB`

在这个过程中，并发也是一个更为棘手的问题，服务器会同时跑着成百上千个 Agent 的对话，其中的很大一部分正卡在等待外部工具调用、查接口等暂停状态，而在这个过程中，其 KV Cache 必须得留存着，避免下轮恢复的时候需要进行重新计算

以常规的排队规律算下来，一组双节点推理集群同时挂着 `1700–4000` 个活跃和暂停的会话，光存历史 KV 就要吃掉 `9.4–21.9 TB` 。对于 `3 万亿` 参数级别的模型，GPU 里那点 HBM 显存大半已经被模型权重占满；就算把历史搬去服务器内存 DRAM，一台机器顶多也就 `4 TB` ，同样很快塞爆

![](https://mmbiz.qpic.cn/mmbiz_gif/jXSGuwJvpdhrdYPkaOEzMkEydohTBibuhFWRX9UZRV3v42oA1Htoxk3QZanyfRiaTicgPAHLkhSkq4ibWK8V5W72hkmB4FiaptPkoC3KRZ2K2ErE/640?wx_fmt=gif)

好在现在的长上下文模型普遍用上了稀疏注意力（MiniMax 自研的是 `MSA` ）。每生成一个新 token 时，模型只从庞大的历史里挑出最相关的少数几块拿进芯片算，比如前天闫俊杰举的例子里，长 Agent 任务每次只需算大约千分之二的数据

但每次挑中的 KV 块位置都在跳着变，很难预测下一轮对话的时候是从哪一段开始进行，因此完整的历史 KV 需要圈梁保留

![](https://mmbiz.qpic.cn/mmbiz_gif/jXSGuwJvpdjGTibXdS2LmX2KJdz5QWkWzdVoHxV9L7cWIcWarsalFGGWZPMqmNBa3x0fOxEQBYZ78tTPaZGddXsJtbcUnLHmGa5T2cnibXeZQ/640?wx_fmt=gif)

虽然绝大部分历史 KV 平时躺在那里不动，只在被点名时才被读取。但你仍然需要花费高价格把它们留在内存里

这些数据如果是都留在 HBM 里面，此时的成本需要 `1475.61元/GB` ，DRAM 则是 `67.07–228.05元/GB`

但如果换成 SSD 呢？堆到 PB 级的 SSD 池的话，成本只需要 `8.38元/GB` ，存储介质单价一下子便宜了 99.4%（按 2026 年 11 月均价估算）

![](https://mmbiz.qpic.cn/mmbiz_png/jXSGuwJvpdia5Nbp5yzRZBeSuqgMcvRjYfVbAlDuBxibEOXniczkhic6SSlMtq1RFtrGgFqdCXPDicu8JutvPoBXFx1dMibNulPNN8qbPugtoS3nc/640?from=appmsg)

---

## 硬盘延迟怎么藏起来

SSD 的价格会显著低于 HBM，但速度上是有明显差距的

举个例子，读一次 `4 KiB` 的 SSD 数据，中位延迟就要 `32.3` 微秒；到了生产集群，需要应对多轮 Agent 在不同机器上的漂移，以及全局的前缀复用，SSD 就得做成跨节点的共享存储池。这个时候，遍历一遍网络单次读盘的延迟就要翻倍到 `65.6` 微秒

**然后，MiniMax 搞出了一个小妙招，从模型结构上往前抢时间**

MiniMax M4 在推理时一共有 `68` 层，MFlashKV 则会把选块的时机往前挪了两层：当第 `N-2` 层刚算完注意力、准备进入 MoE 专家计算时，第 `N` 层的选块器就顺手跑起来，定好第 `N` 层要读哪几块 KV。接着第 `N-1` 层照常往前算，数据就在后台同步从 SSD 往显存里搬。等计算走到第 `N` 层时，需要的 KV 块已经到齐了

这一步凭空抠出了 `1.5` 层的计算时间，刚好把选块和跨网读盘的耗时藏在计算后面

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/jXSGuwJvpdiafMtdCysWdZymXYWiavz4Na7Esia7as4uHDWxLXnGxuCNjITeyoXURc3icib2ZIC0NfpZM0OzuTe5yATibf9Zic01wOo3seX6pfyQEU/640?wx_fmt=gif)

以前业界没这么干，是因为大家习惯把训练好的模型当成一个不能动的黑盒

拿此前代表性的 SSD 方案 `Janus` 来说，它也在尝试提前预取，做法是「先猜后补」：拿前面一层的状态去猜下一层要读哪些块，先从本机 SSD 搬过来；等真正算到目标层时，再用目标层自己的状态重新算一遍清单，猜漏的块临时停下来去 SSD 补读

但如果直接采取这样的方法，其代价就会非常高

以在 MiniMax 上的实测为例，如果拿前两层状态去选，平均每层会漏掉 `16%` 的目标块，最差的层甚至漏掉一半；要是不补读硬往下算，长文多关键信息检索准确率会从 `81.8%` 掉到 `70.2%` 。可一旦停下来补读，高并发下 `Janus` 有超过 `20%` 的解码时间耗在等硬盘上，预取省下来的时间又被补读抵消掉了

**于是，MiniMax 干脆把选块时机变成了模型训练的一部分** 。他们拿 M4 的中间检查点做了继续训练，同时把梯度隔离开，只调整选块分支，让第 `N` 层的选块器学会看第 `N-2` 层的状态去挑块。训完之后， **提前两层选出的清单，就是最终拿来算的唯一答案** ，目标层照单去算，省掉了二次扫目录和临时补读

![](https://mmbiz.qpic.cn/mmbiz_gif/jXSGuwJvpdiaqcSiaE9xCicDgc9LHu3fr4eB8wCsuwQB755CXxyPkH69ndlArI2dGGK0YiaFM0vv9VtxlKuhCTRONpztZ5wGMdSKicGWwhj1aNqw/640?wx_fmt=gif)

继续训练约 `4200 亿` token 后，模型的长上下文检索分数全部恢复。走完相同的微调流程后，数学推理和多模态评测分数与原版持平（相差都在 `1.2` 个百分点以内），而在上下文动辄几十万 token 的编码 Agent 测试 `DeepSWE` 上，完整版 MFlashKV 拿了 `43.48%` ，比原版基线（ `40.22%` ）高出 `3.26` 个百分点

---

## 选块和读盘怎么提速

`1.5` 层的计算窗口抠出来了，还得把两件事压进这个窗口里：前半段「选块」要在 `0.5` 层（第 `N-2` 层的 MoE 计算期间）内干完，后半段「读盘」要在 `1` 层（整个第 `N-1` 层）内搬完

先看前半段。稀疏注意力虽然只读少数几个 KV 块，可负责挑块的索引器，每一步都得把整段历史的目录从头扫一遍打分。随着对话变长、并发升高，扫目录越来越慢：上下文到 `100 万` token、单卡并发 `128` 时，光扫目录就占掉单层解码时间的 `63%` 。而且主 KV 搬去 SSD 后，留在显存里的未压缩目录反而成了大头，吃掉单请求显存 KV 空间的 `53%–95%`

同行以前试过把相邻 `4` 条目录简单求平均来缩短长度，结果每 `4` 条里真正关键的那一条被旁边三条稀释了，不重训就套用时，长文检索准确率从 `81.8%` 跌到 `28.2%`

MFlashKV 在模型里训了一个带权重的合并方式（ `Softmax Pool` ）：每 `4` 条相邻目录合成 `1` 条时，用每层学出来的探针给它们打分，最重要的那条权重最高，合并结果几乎保留了关键信息的特征，再量化成 `FP4` 存进显存。这一套下来，目录长度变成原来的四分之一，每块体积从 `4096` 字节压到 `288` 字节，缩小 `14.2` 倍。完整目录常驻在 HBM 显存里，扫描时间正好塞进第 `N-2` 层 MoE 计算与卡间通信的空档中

![](https://mmbiz.qpic.cn/mmbiz_gif/jXSGuwJvpdj12pzQ3zRLQKlicWM9YYVic7GwIhBHiaYvQ2swcgmQWM0q5k9DF0bqTvVibyp0wmSQ3xIjczL4N7QBFpBfgGCSiafReaZWA30ziabiaM/640?wx_fmt=gif)

再看后半段读盘。固态硬盘有个硬脾气，最小读取粒度是一整页 `4 KiB` 。如果模型按单个 token 挑零散数据，一个 token 的 KV 只有 `256` 字节，去 SSD 读它照样得搬走整整 `4 KiB` ，剩下 `93.8%` 的带宽都在搬空气

MiniMax 让模型结构迁就了硬盘页大小。M4 的主分支采用共享 KV 设计，全部 `128` 个注意力头共享每 token `256` 字节的 `FP8` 数据（前 `64` 维加位置编码当 Key，后 `192` 维复用成 Value）。再把 `16` 个连续 token 编成一个选择块， `16 × 256` 刚好等于 `4096` 字节，严丝合缝填满 SSD 的一页 `4 KiB`

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/jXSGuwJvpdj4zicdJr5xp7HCIl8upHCLUGY5DnaTuYgRDIibibyQJrZ27gQcSSmySoVnnn7pVdLjUZgIpR9Qria6iaK8LuSA8ht7CuVXYUj7sWGc/640?wx_fmt=gif)

选块单位、显存缓存格子、硬盘读取页从此完全对齐，缺一块就读一页，一点都不浪费

---

## 显存缓存，减少九成读盘

窗口有了、每页也对齐了，可真让几十上百个并发请求每层都跑去 SSD 读几百块，再快的硬盘也扛不住这么高的读盘量

于是，MFlashKV 树立起了第二道防线：尽量少去碰硬盘

MiniMax 回放了 `1533` 条生产环境的解码轨迹，发现模型每步翻看的 KV 块高度集中：配合投机解码，一个请求单层单步虽然挑出 `1024` 次块，去重后只落在 `294–311` 个块上，到了下一步，其中大约三分之二还是刚才那批块

于是 MFlashKV 把每张解码卡放完模型权重、压缩目录和前两层 KV 之后， **剩下的显存全合并成一个全局缓存池，跨层跨请求共享** 。以前的做法喜欢给每个请求、每一层各自划死一个小格子，结果新来的短会话格子空着浪费，长会话和最忙的那几层（比如第 `5–8` 层和第 `64` 层）却频繁装不下、反复读盘

在打通成一个大池子、按最近使用顺序动态置换后，热点块会留在显存里，让很久没访问过的信息自动腾位置，让最忙那一层的读盘量降了 `30%` ，整体命中率达到 `93.8%` 。到了大并发的固定压测里，去重缺页率只有 `0.9%–2.32%` ，SSD 只需要补读极少数没命中的信息

![](https://mmbiz.qpic.cn/mmbiz_gif/jXSGuwJvpdgVuHfP1F4XgRlicjl2NVYL3kiaQpYN08Bzibfa4Bn1ia0Jj7yoQIJxuEmc7FO4Xfa3BdKxOjAu4H7TWBE22ID21P81uOb0h9xLicSQ/640?wx_fmt=gif)

这套缓存池在刚接手新请求时会碰到一个冷启动问题。现在的推理集群普遍把「读题」（Prefill）和「逐个生成回答」（Decode）拆在不同机器上跑。一个长对话刚读完题目交到生成节点时，生成节点的缓存池里是空的，第一步缺页会飙到平时的 `12` 倍

MFlashKV 顺手加了「交接前预热」：读题节点手里本来就握着这一轮完整的 KV，它在算完输入末尾最多 `512` 个 token 时，顺手记下这段尾巴最常翻的 KV 块，在交接前通过显卡间的高速网络提前写进生成节点的显存缓存池。哪怕这一轮只追加了 `16` 个新 token，第一步命中率也能立刻提到 `61%` ；用满 `512` 个 token 的尾巴，第一步命中率冲到 `84%` 、第二步到 `90%` ，把整个生成阶段的 SSD 读盘量又砍掉了四分之一

![](https://mmbiz.qpic.cn/mmbiz_gif/jXSGuwJvpdjIREspQiaEKVUdNWNP0ibFiatibXJEhTY9rjbpxL1GdoqCgr0mA6LnwzkUtuap8QMQSVlfO4ovGPrDbKiajfZBP1suLKf0s6U2fTY4/640?wx_fmt=gif)

---

## GPU 绕开 CPU 直读硬盘

靠全局缓存和预热挡掉绝大部分读盘后，剩下那百分之几必须从跨节点 SSD 池拉回来的块，就交给了今天开源的底层 I/O 引擎

跨机读 SSD 慢，很大一部分冤枉时间花在了两边的 CPU 身上。传统路径里，GPU 想读远端盘，得先通知本机 CPU，发网络找对面服务器的 CPU，对面 CPU 读完 SSD 放进内存，再打包发回 GPU。面对稀疏注意力这种海量 `4 KiB` 随机小读，CPU 很快会被中断和转发拖垮——在 `8` 块本地 SSD 的随机读压测里，传统路径跑满 `20.6 MIOPS` 吞吐后，再加任务就会吃掉 `42.4` 个等效 CPU 核，吞吐却纹丝不动

MFlashKV 把 CPU 从数据通路上移开了。他们在装 SSD 的机器上挂了一个轻量的 Linux 内核模块（ `mflashkv_target.ko` ），启动时接管 NVMe 硬盘控制器，把硬盘的提交队列、完成队列、暂存格和 `4` 字节的门铃寄存器全部注册暴露给网络

真正跑推理时，GPU 自己驱动网卡，隔着网线把一叠 `64` 字节的 NVMe 读盘指令写进远端 SSD 的提交队列，再按一下远端 SSD 的门铃寄存器。SSD 控制器收到门铃信号，自己从闪存把 `4 KiB` 页面读进暂存格，GPU 随后通过 GPUDirect RDMA 把数据搬回显存。 **整条跨网读盘路径里，两边的 CPU 全程不经手** ，对面 CPU 干脆在旁边挂机躺平了

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/jXSGuwJvpdhl11onRRKWlZulWOcjwiaWmkGSAscLVM8HvZYdLWx77bJm0BMawBY1l567NnaD0XTIYjGxJSEr4kGt7NcbppkRiaHNOYw6Qp5ibc/640?wx_fmt=gif)

绕开 CPU 以后，下一个瓶颈是零散读盘的网络往返。如果缺了十几块还是一张一张串行去读，每块都要走一遍往返， `16` 块读下来要花 `802.1` 微秒，差不多抵得上整个解码层算一遍（ `812` 微秒）

MFlashKV 把历史 KV 按 `4 KiB` 均匀打散存在多台机器的 `32` 块 SSD 上，每层缺页一次性打包发给对应硬盘，一次按门铃触发整批读取。实测里，单块远端盘打包读 `64` 块只要 `137` 微秒，平摊每块只要 `2.1` 微秒；撒到 `8` 块远端盘上一次读 `512` 块，整批也只要 `176.13` 微秒

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/jXSGuwJvpdgcicprCKD6icD86Yw1GW08RbIbPsPkv6HictlnGDG10xkBaZz3n4VwK59qYAQd7jHnsjk9P6vysH9Zgicw8FCbnGA5kYiaJSxmljibs/640?wx_fmt=gif)

以前的 GPU 直读方案还有个麻烦：GPU 线程发完读盘请求后，就得原地死循环轮询等数据回来，白白占着一排计算单元干站着。MFlashKV 把一次读盘拆成 `submit` （发单）和 `finish` （收货）两个独立阶段

发完单后 GPU 线程立刻退场，全部计算单元回去接着算第 `N-1` 层的模型；等快走到第 `N` 层要用数据时，再调一次 `finish` ，把完成标记和 KV 数据顺着同一条 RDMA 链一次收进显存。算下来，这招又给每步解码省出 `2.7%–4.4%` 的时间，而且整套流程完全留在 GPU 侧，可以完整录进 CUDA Graph 里反复回放，连每层回 CPU 同步一下缺页列表都省了

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/jXSGuwJvpdglqvcp9BtiaQQ5Or1eexUjEnAyicTDFGMpKODiaibybYTyrGO8822icLAz9RBMMBYlhghxxN5A3hej3YhdOtvGNCX6N5wUURYQb9X4/640?wx_fmt=gif)

---

## 实测能跑多快

把前面四环拼在一起，放到 `3 万亿` 参数级别的 MiniMax M4 生产集群（ `16` 路数据并行解码节点、配 `4` 个节点共 `32` 块 NVMe SSD），回放真实 `DeepSWE` 编码 Agent 会话，先看固定单卡并发数的压测

每卡并发在 `10` 到 `40` 个请求时，MFlashKV 的吞吐紧贴着全 HBM 跑，达到全 HBM 的 `95.1%–97.5%` 。并发拉到 `40` （ `46.0K tokens/s` ）时，HBM 显存满了，全 HBM 方案到头；并发到 `64` （ `51.2K tokens/s` ）时，每台解码节点 `1.4 TB` 的主机内存也装满了；只有 SSD 方案还能继续往上加并发，一路拉到单卡 `128` 并发，把吞吐推到 `59.1K tokens/s` ，比内存方案的最高点高出 `15.5%`

![](https://mmbiz.qpic.cn/sz_mmbiz_png/jXSGuwJvpdiaqDiczBkJM62Cclk3sa5XSSMgkqVV0YxibRuxSghbZksLoDm6sqYO1w2pwfel0nvUSum8PqBEfBMxOkpJr61ZjFNeuuMkUbSib38/640?from=appmsg)

再看更贴近线上的动态并发测试，并发会话从 `768` 一路拉到 `1920` ：

- `768` 会话时，所有方案都还没撑爆显存，MFlashKV 的解码等盘时间只占 `1.7%` ，吞吐是 `Janus` 的 `1.71` 倍，中位每 token 耗时比 `Janus` 低 `48.9%`
- 拉到 `1152` 会话，每卡要存约 `770 万` token 的历史，超过了 `545 万` token 的 HBM 容量，全 HBM 方案把旧会话踢出显存、下一轮被迫重算，吞吐掉到 `2.1K tokens/s` ；靠主机内存兜底的缓存方案在 `600` 秒里来回搬了 `29.9 TB` 数据，吞吐卡在 `38.6K tokens/s` ；MFlashKV 靠全局缓存和 SSD 池，把吞吐抬到 `47.6K tokens/s` ，等盘时间降到 `0.8%`
- 继续拉到 `1920` 会话，MFlashKV 吞吐涨到 `53.8K tokens/s` ，并发越大计算窗口越充裕，等盘时间反而进一步降到 `0.2%` ，每秒完成 `70` 个 Agent 请求，是 `Janus` （ `42.9` ）的 `1.63` 倍

卡在 `25` 毫秒的中位每 token 延迟线下比最高吞吐，MFlashKV 比内存版方案高 `25%` ，比全 HBM 和内存缓存方案高 `39%` - emmm...存储单价降了 `99.4%` ，最后跑出来的吞吐上限反而还更高，主要是省出显存后单卡能同时塞进更多并发请求，芯片的算力利用率更高了

---

## 最后

MFlashKV 的底层 I/O 引擎已按 MIT 协议开源，

![https://github.com/MiniMax-AI/MFlashKV](https://mmbiz.qpic.cn/mmbiz_png/jXSGuwJvpdg3kpEEz19icQN3H6C04GUjkZW6R1icKlfTahTFZO65Ep8kXuib2tvYQNoyBMic0Cw3NALHk3iaRNMovMjUVNibYNVLMFSibtUz0lrMRQ/640?from=appmsg)

具体的技术细节都放在了相关的论文里，并已开放

![https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf](https://mmbiz.qpic.cn/mmbiz_jpg/jXSGuwJvpdiaanfiblUwKQic75UYSpBFhQYRlxThQ8GPeicWmjsE4w2KetLhjl6qvSYq68gWZJdXKx8JuAjRhBEhQ4KcvxCibk3G7B6miabWI441Y/640?from=appmsg)

同时，这些技术已经完成了不同硬件的适配：

- 英伟达 Hopper 及以上 GPU（通过 `DOCA GPUNetIO` 走 `RoCEv2` 跨网直读）
- 华为昇腾 `950DT` / `950 AIV` （通过 `UDMA` 直读本机 NVMe SSD）

我打算 3 倍做空海力士了，元芳们怎么看？

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过