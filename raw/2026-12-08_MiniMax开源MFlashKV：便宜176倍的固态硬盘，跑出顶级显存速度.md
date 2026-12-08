# MiniMax 开源 MFlashKV：便宜 176 倍的固态硬盘，跑出顶级显存速度

**作者**: AI范儿

**来源**: https://mp.weixin.qq.com/s/Kz6jmyh9RXHJyO6IewYRZg

---

## 摘要

MiniMax 开源 MFlashKV，做的事一句话能说清：把 KV Cache 从昂贵的 HBM 下沉到固态硬盘，用便宜 176 倍的存储跑出接近显存的速度。背景是过去一年他们几乎把 80% 的基础设施推倒重搭了一遍，涵盖计算集群、高性能沙盒和存储系统。问题出在多轮 Agent 场景：KV Cache 是模型把前面算过的中间记忆存下来复用，一旦删掉或过期，下一轮就要全价重算；可 MiniMax 用真实任务统计过，单条会话光这份历史缓存中位数就占 5.48 GB，而且这类任务常要停下来等编译、等工具返回，服务器根本不敢删。矛盾就在这里——缓存删不得，HBM 装不下。他们的解法是把这一层放到 SSD 上，让硬盘参与计算而不只是存算好的全局缓存；文章称这是第一次有人在计算时直接调用 SSD。代价是速度，所以整套方案的重点在把 SSD 的读写路径做成近似显存的行为。开源之后，这条路径可以被别的团队复现。

---

## 正文

AI范儿 AI范儿

在小说阅读器读本章

去阅读

这几天 AI 圈最热闹的事，绕不开 MiniMax 刚放出的 2.74 万亿参数开源模型 M4。

模型一发，在第三方盲测 Agent Arena 榜上冲到在榜国产模型第一，30 项公开评测拿了 27 项开源第一。

港股 0100.HK 盘中一度大涨超 45%，海外 X 上也有网友写长帖刷屏感叹它的翻盘。

可很多人只看到这波反弹有多猛，忘了半个月前，外界几乎快把这家公司写进掉队名单了。

昨天上海的 MiniMax 2026 伙伴日上，创始人兼 CEO 闫俊杰站上台，把海外网友 `@dummerspast39` 调侃自己今年“像演短剧一样大起大落”的爆火帖子直接投在了大屏上。

![▲ 图：MiniMax 伙伴日现场，闫俊杰在大屏引用海外网友帖子](https://mmbiz.qpic.cn/mmbiz_jpg/8TRTn7cvcJKm8f2icf99icyKcMMK4Yp0lZ2NE2Rwv2YJBT7wstaaz2aqJ3aHVBQlanwPHowoOnoau7Dpwj2dtlfkJtF8FEIqhd17CbQP4Bg9g/640?from=appmsg)

▲ 图：MiniMax 伙伴日现场，闫俊杰在大屏引用海外网友帖子

▲ 图：MiniMax 伙伴日现场，闫俊杰在大屏引用海外网友帖子

年初上市后，股价一度从高点跌去九成，上代 M3 表现不及预期，质疑声铺天盖地。

闫俊杰在台上没避讳，直接摊开了这一年怎么硬熬过来的：反思以前只有一个部门做模型的教训、重排组织架构。

更狠的是，过去一年他们几乎把 **80% 的基础设施推倒重搭了一遍** ，涵盖计算集群、高性能沙盒和存储系统。

## 先搞懂 KV Cache，就知道他们卡在哪儿了

他们重构底座时撞上的头号麻烦，得先花 30 秒搞懂一个词： **KV Cache（键值缓存）** 。

大模型本身其实挺像“金鱼脑”。

你让一个编程 Agent（智能体）干活，每一轮它都要把系统提示词、工具说明，加上前面聊过的代码和报错，原封不动再发给模型看一遍。

海外开发者 `@Saboo_Shubham_` 前两天算过一笔特别直观的账。

一个 5 万 Token（词元）的 Agent 对话，如果每次都从头重算，在 Gemini 4 Neon 上跑一轮要 0.15 美元，连跑 100 轮就是 **15 美元** 。

可只要服务器把前面算过的中间记忆存下来直接复用——这堆“读题笔记”，就是 **KV Cache** 。

首轮之后每轮只要 0.0075 美元，100 轮总共只要 **0.89 美元** ，直接省了 **20 倍** 。

![▲ 图：为什么 Agent 离不开 KV Cache（据 @Saboo_Shubham_ 测算）](https://mmbiz.qpic.cn/sz_mmbiz_gif/8TRTn7cvcJJaZibuBhfdMBe1Fh1M4x0ymhTrhWRsVuTpnQlXePlVjP24qt3loZ9lLeK5ic9QqFiawZLzvF244eYk84MKKKQ2hF2toibeTzY5lPk/640?from=appmsg)

▲ 图：为什么 Agent 离不开 KV Cache（据 @Saboo\_Shubham\_ 测算）

▲ 图：为什么 Agent 离不开 KV Cache（据 @Saboo\_Shubham\_ 测算）

只要开头不变、新消息往尾巴上追加，就能一直吃这个 20 倍的省钱和提速红利。

一旦缓存被删或者过期，下一轮立刻打回原形全价重算。

可现实里的矛盾偏偏卡在这儿： **这份缓存删不得，但机房根本装不下。**

原来，KV Cache 主要存在显卡旁边的 **HBM（高带宽显存）** 里，读写飞快，模型伸手就能拿到。

到了多轮编程 Agent 时代，MiniMax 拿真实任务统计过，单条会话光这份历史缓存中位数就要占 5.48 GB。

这些任务常要停下来等编译或等工具回结果，服务器根本不敢删缓存。

一个双节点单元挂着 1,700 到 4,000 个会话，光存记忆就要 **9.4 到 21.9 TB** 。

显卡旁边的 HBM 单卡只有一两百 GB（国产卡更是只有海外旗舰一半左右），单 GB 成本高达 220 美元，根本塞不下。

哪怕单台服务器插满 4 TB 主板内存，算下来还是差着好几倍。

![▲ 图：三层存储的成本与容量落差（MFlashKV 论文）](https://mmbiz.qpic.cn/sz_mmbiz_gif/8TRTn7cvcJLCnicV0eek7H4vx8p0hBnwFe4TPdibqvic41cb1gHLgR6E3FGxOSKRocxr7ibv5h6QeS0p0rVGJ5wtCiaQ80289OcmC8vicUcIuCyiak/640?from=appmsg)

▲ 图：三层存储的成本与容量落差（MFlashKV 论文）

▲ 图：三层存储的成本与容量落差（MFlashKV 论文）

这就很像去图书馆写超长论文。

显卡旁边的 HBM 是手边很小但极贵的书桌，伸手就能拿书，多摊几本就满了。

主板内存像隔壁借阅室，每 GB 10 到 34 美元，并发一高照样挤爆。

真能敞开放的，只有地下几层的大书库——每 GB 只要 1.25 美元、能轻松扩到 PB 级的普通固态硬盘（SSD）池。

之前业内也试过把记忆挪去硬盘，可高并发一上来就卡死。

临时去地下书库拿书太慢、硬盘按整箱 4 KB 拉货浪费大量带宽，加上过去还得喊 CPU 当传话筒，CPU 自己先累趴下了。

## 逼到墙角，今天凌晨把绝活直接开源了

正是被这几道现实死结逼到墙角，MiniMax 干脆自己下场重做了一套底层引擎。

昨天伙伴日上闫俊杰刚聊完“拿硬盘分担昂贵 HBM”的思路，今天凌晨，MiniMax 就把这套项目直接开源了。

开源项目叫 **MFlashKV** ，MIT 协议，连带一篇 35 页的论文一起挂上了 GitHub。

![▲ 图：MiniMax 官宣开源 MFlashKV 的成本与实测数据](https://mmbiz.qpic.cn/sz_mmbiz_jpg/8TRTn7cvcJJADWVuwTny1T7F99fUxvWlUOOdtbMsFp5nVNuXkPBjogyiaxREDrs0HtEOib09Ohr6J3j7sYHBSbHLWqM0ANwu9ia13ZLuUyiaWu8/640?from=appmsg)

▲ 图：MiniMax 官宣开源 MFlashKV 的成本与实测数据

▲ 图：MiniMax 官宣开源 MFlashKV 的成本与实测数据

效果很直接：拿每 GB 1.25 美元的普通固态硬盘，去扛原本要塞进每 GB 220 美元 HBM 显存里的上下文记忆，单 GB 成本便宜 **176 倍** 。

速度却没掉链子。拿 2.74 万亿参数的 MiniMax-M4 回放 768 路并发，全存硬盘的单 Token 中位延迟仍是 **14.2 毫秒** ，跟全放 HBM 里一模一样。

而且同一套开源代码，直接同时支持英伟达显卡和华为昇腾 950。

## 三招把普通硬盘跑出显存速度

不讲复杂代码，MFlashKV 能把慢悠悠的普通硬盘跑出天价显存速度，核心就干了三件事。

先治装箱和查书：目录压成袖珍本留桌上，正文刚好装满一箱。

MiniMax-M4 不会每生成一个 Token 都通读百万 Token 前文，而是先扫一遍目录挑重点。

MiniMax 把这份目录压缩了 **14.2 倍** ，变成巴掌大的袖珍本一直摊在显存桌面上，查目录绝不跑地下室。

固态硬盘取货最少拉一整箱 4 KB，过去数据太碎浪费了 93.8% 的运力。

MiniMax 直接在模型里把每 16 个 Token 的记忆压成刚好 4 KB，模型点一块、硬盘拉一箱，一点空气都不多运。

![▲ 图：目录缩 14.2 倍留桌面，正文严丝合缝装满 4 KB 硬盘箱（示意）](https://mmbiz.qpic.cn/mmbiz_gif/8TRTn7cvcJJG9YD4wWNQkWYfKIwtmicwXlELD9HaVicQZ0PNOvKbpEmWItvAiatzVYEa3nVjMwIoEYOibW8PBOMHkMPNdZmY5m88vWBpI76XrXg/640?from=appmsg)

▲ 图：目录缩 14.2 倍留桌面，正文严丝合缝装满 4 KB 硬盘箱（示意）

▲ 图：目录缩 14.2 倍留桌面，正文严丝合缝装满 4 KB 硬盘箱（示意）

接着治跨网等货：训练时就学会提前两层下订单，不靠瞎猜返工。

以前像 Janus 那样不动模型，只能边算边猜下一层要翻哪页，猜错了还得现场停下来补拿，足足有 **23.4%** 的时间耗在干等硬盘。

MiniMax-M4 一共 68 层，你可以想成一座 68 层的流水线工厂。

MFlashKV 在训练时定死规矩： **走到 28 楼时，顺手把 30 楼要用的书挑好并直接下单** ，后面绝不反悔补拿。

趁着 29 楼干活的工夫，后台早就把缺的那几箱书从硬盘运上桌了。

续训适配后，模型数学和多模态成绩基本持平，长程编程任务 DeepSWE 还反超原版 **3.26 个百分点** 。

![▲ 图：传统猜测返工 vs 提前两层下单流水线（示意）](https://mmbiz.qpic.cn/sz_mmbiz_gif/8TRTn7cvcJJynUb6JM2GXIfKpne6LLQ5gKhlDcbvsK2vlyrwavnPFWHbdrfBjcm4G2PAngUrUjyEIog5Sv3JkmeaHBZOtERuQ2e7WlfBceI/640?from=appmsg)

▲ 图：传统猜测返工 vs 提前两层下单流水线（示意）

▲ 图：传统猜测返工 vs 提前两层下单流水线（示意）

最后是少跑腿加绕开 CPU：合用大桌面，显卡自己按响硬盘门铃。

MFlashKV 把全卡剩余显存打通成一张共享大桌，并在每轮答题前把热门资料提前摊上桌热身。

结果 **93.8%** 的内容直接在桌上就能摸到，真正要跑硬盘取的漏网之鱼只剩不到 3%。

取这不到 3% 的数据时，显卡干脆跳过“图书管理员”（CPU），自己拉专线按响远端硬盘门铃。

按完门铃也不傻等，转身接着算手头这一层，快用到了再一把收货，全程 **0 个 CPU 核参与** 。

![▲ 图：CPU 跑腿旧路径 vs 显卡直按硬盘门铃（示意）](https://mmbiz.qpic.cn/sz_mmbiz_gif/8TRTn7cvcJIanApyQOPAuOleo629Fz9YsnwLj8UqvBiapd9ar5VTjYHPWhL8rsRA7ujS7qPTe048xNlu3uzT0QxeStL23rqcAYVWiakYhVrYM/640?from=appmsg)

▲ 图：CPU 跑腿旧路径 vs 显卡直按硬盘门铃（示意）

▲ 图：CPU 跑腿旧路径 vs 显卡直按硬盘门铃（示意）

三招拧到一起放进真实机房压测，并发人数一多，反差立刻出来了。

![▲ 图：768 至 1,920 路并发实测对比（MFlashKV 论文）](https://mmbiz.qpic.cn/mmbiz_gif/8TRTn7cvcJLY9jmTpYd4SKWudhxjQgnVV5rAIVEsIYSlc9TOILNRnrI6P5ib9d0VghKocM5sy2UtvvWwVibzEKL85A32sMCQsSuqgNc7x6iaGQ/640?from=appmsg)

▲ 图：768 至 1,920 路并发实测对比（MFlashKV 论文）

▲ 图：768 至 1,920 路并发实测对比（MFlashKV 论文）

768 人同时跑长任务时，MFlashKV 全存硬盘跑出每秒 3.85 万 Token、中位延迟 14.2 毫秒，跟全显存方案（每秒 3.88 万 Token、14.2 毫秒）几乎打平。

并发冲到 **1,152 人** ，显存彻底装不下，全显存方案被迫不断踢掉老记忆重算，速度从每秒 3.88 万 Token 断崖跌到 **2,100 Token** 。

主板内存也顶满上限，止步在每秒 4.29 万 Token。

只有 MFlashKV 靠着跨机器硬盘池一路往上冲， **1,920 人同时跑时飙到每秒 5.38 万 Token** ，中位延迟压在 23.1 毫秒，等硬盘的时间只占 0.2%。

## 回头看今天的 HBM 市场，才懂这波开源的分量

看懂了 MiniMax 怎么用 1.25 美元的普通硬盘跑出显存速度，再回头看眼下的 **HBM 市场行情** ，反差一下拉满了。

昨天咱们刚聊过，因为 HBM 太紧俏，美光毛利率已经干到 87%，闪迪 85%，做存储的利润率反超了卖显卡的英伟达。

今早汇丰测算的新一代 AI 芯片清单里，海外巨头还在拼命把 HBM 越堆越大。

英伟达 Rubin Ultra 再涨 33%，AMD MI500 涨 78%，谷歌 TPUv9 和亚马逊 Trainium4 直接翻倍。

![▲ 图：新一代 AI 芯片 HBM 容量继续大涨（汇丰测算）](https://mmbiz.qpic.cn/mmbiz_gif/8TRTn7cvcJJrhbIktV6nxicxRJ1SdU4RMVowVUFibXTdvZtZmjmUjXnKqCRrDvrCINLD6PRAEmJvUec48YlNYgABzGafHBE7zjm7Chu8YUia3s/640?from=appmsg)

▲ 图：新一代 AI 芯片 HBM 容量继续大涨（汇丰测算）

▲ 图：新一代 AI 芯片 HBM 容量继续大涨（汇丰测算）

一边是海外大厂砸重金硬叠越来越贵的 HBM，另一边是国内团队在显存受限下，靠开源和软硬协同走出两条互补的路子。

前两天国产五大模型刚全在华为昇腾 950DT 上跑通。

950DT 头一次用上自研高带宽内存，单卡 144 GB、带宽 4 TB/s，进步很大，但跟英伟达旗舰 GB300 比，显存和带宽还是只有对方一半左右。

![▲ 图：MFlashKV 原生双后端与国产大模型两条破局路线](https://mmbiz.qpic.cn/mmbiz_gif/8TRTn7cvcJKLHCZyyo92Xxv9XcxDWib63lPowhRZXhvl9KcefqwnYkdc2etnxNEsNe2bbOgjP04u4mibRldXYWeWWgkiajeqOaIgPBgvubOH1M/640?from=appmsg)

▲ 图：MFlashKV 原生双后端与国产大模型两条破局路线

▲ 图：MFlashKV 原生双后端与国产大模型两条破局路线

**DeepSeek** 走的是“大仓库 + 榨算子”路线：建了超大分布式硬盘池扛住全网重复前缀，把静态常识挪出显存，再开源昇腾底层加速组件把单卡效率榨到 98.5%。

**MiniMax** 走的是“改模型 + 硬盘直连”路线：先靠稀疏注意力把笔记砍掉四分之三，再用今天开源的 MFlashKV 把长历史直接铺进普通硬盘。

正因为把这两步扣死，MiniMax-M4 才能在显存减半的昇腾 950DT 上，单卡每秒解码输出 **1,589 个 Token** ，追平跑在 GB300 上的 1.6 万亿模型。

![▲ 图：华为昇腾 950 超节点展台实拍](https://mmbiz.qpic.cn/mmbiz_jpg/8TRTn7cvcJLZibOWRKsFjPniamibhe8YkOJUDRLXD5EMrXI1sPkNsVxPicf8FNb8oYnibAQcDT1V7Wn7I4mK5Iqfiaib8pV7F3MdCpAaRQKflD4qYY/640?from=appmsg)

▲ 图：华为昇腾 950 超节点展台实拍

▲ 图：华为昇腾 950 超节点展台实拍

当然也别误会，MFlashKV 是给大型 AI 机房准备的重装备。

它需要配合特定模型训练并独占专用固态硬盘，个人电脑装个插件省不了内存。

而且它只是 MiniMax 重构 80% 基础设施后亮出的第一张牌。

昨天伙伴日上，闫俊杰透露 M4 其实两个月前就跑完预训练了，后面两个月全在死磕强化学习，下一代还会把强化学习算力占比从 20% 拉高到 **50%** 。

自研的智能体执行框架 Harness 也准备开源，光工具搜索就能省 48.5% 成本，再过几个月还有望拿出实时交互式视频生成。

哪怕已经交出这波成绩，闫俊杰在内部依然只给现在的 M4 打了 **50 分** 。

当 1.25 美元一 GB 的普通固态硬盘都能跑出显存的速度，往后算 AI 推理这笔账，真不用只盯着单卡配了多大 HBM 了。

这篇就聊到这儿。要是对你有用，点个赞，也分享给需要的朋友。

## 参考资料

01｜GitHub MiniMax-AI：MFlashKV 开源代码仓库与双后端说明文档  
https://github.com/MiniMax-AI/MFlashKV

02｜MiniMax Research：MFlashKV 技术论文（LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving）  
https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf

03｜RyanLee（@RyanLeeMiniMax）：MFlashKV 开源发布帖  
https://x.com/ryanleeminimax/status/2129608621751505135

04｜P Equity Research（@pequityresearch）：新一代 AI 芯片 HBM 容量增长汇丰测算数据帖  
https://x.com/pequityresearch/status/2129400971184799919

05｜GitHub MiniMax-AI：MiniMax-M4 开源仓库与技术报告  
https://github.com/MiniMax-AI/MiniMax-M4

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过