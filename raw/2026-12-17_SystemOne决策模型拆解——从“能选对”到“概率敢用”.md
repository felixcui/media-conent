# System One 决策模型拆解——从“能选对”到“概率敢用”

**作者**: 百度Geek说

**来源**: https://mp.weixin.qq.com/s/XBbA501W19A9RlTgswg2cw

---

## 摘要

百度 APP 研发中心拆解 System One 范式：同一骨干一次 prefill 直接读出候选概率，据此决定自动执行、升级到 System 2 还是转人工。核对三个开源项目（Kev 1.0、JevAny、JEV-27B-VL，骨干为 Qwen3.5/3.8），差异归到三个旋钮：多题隔离决定成本、读出头决定部署而非精度（pointer 与 verbalizer 差不到 1pp，后者换来原生 vLLM 与同引擎 System 2）、监督分布决定校准（硬标签小模型温度要调到 2.2–2.4，蒸馏分布约 1.01，事后调温度补不回）。TriviaQA 只答最有把握一半：按自报置信挑 87.2%，按概率挑 96.4%。问法决定上限：机械臂 8 选 1 全败、改二值二分 20 局 15 胜；浏览器操作只给编号 10%、带元素文本 95%。自有审核任务只换口径文本 F1 提升 6.6 点，共享前缀把时延降 36%。

---

## 正文

欢迎关注的 欢迎关注的

在小说阅读器读本章

去阅读

![图片](https://mmbiz.qpic.cn/mmbiz_gif/5p8giadRibbOib5eKA9DvsnapbBokh883cWMjGKcouP64pz9gW7ayIktXwzlApWmhiawhw9RdHV0cHIv7ubnatc8lQ/640?wx_fmt=gif&wxfrom=5&wx_lazy=1&tp=webp#imgIndex=0)

点击蓝字，关注我们

作者 | 百度APP研发中心-陈亿

导读

introduction

Agent 和审核流水线里，大部分步骤不需要写一段答案，只需要在几个明确的候选里选一个。用生成式大模型做这种选择，每一步都要生成 token，模型自报的置信度也对不上真实正确率。System One 换了一种做法：只做一次 prefill，直接读出候选上的概率分布。

本文分两部分。第一部分拆解这一范式下三个可以拿到源码的代表项目： ****Kev 1.0**** （开源模型族，训练和评测代码最完整）、 ****JevAny v0.3.0**** （开源框架，把同一范式接到多家骨干和多模态上）、 ****JEV-27B-VL**** （开源发布的 27B 多模态决策模型，推理设计最完整）。我们核对了三者的源码、配置和结果文件，把它们放进同一条流水线，拆出决定成本、部署和校准的 ****三个旋钮：① 多题隔离、② 读出头、③ 监督分布**** ；再用项目公开的机械臂和计算机操作日志复算失败案例，说明为什么问法和候选才是上限。第二部分是我们自己的实践：把一个线上多模态内容判定任务从固定类别分类器改造成 System One，记录训练、口径、推理部署和阈值标定上哪些做法有用、哪些有代价、哪些没用。

文中外部项目的数字未特别说明的均为项目自报，"我们复算"指用项目公开的结果文件重新统计；实践部分的业务指标只给相对变化。

*全文 13156 字，预计阅读时间 12 分钟*

GEEK TALK

01

问题定义：很多决策并不需要"想一遍"

**1.1 大部分步骤是"从候选里选一个"**

工单该分给哪个部门、下一步调哪个工具、网页上点哪个按钮、一条内容属于哪一类、两个回答哪个更好，这些步骤有三个共同点：候选是明确的，结果可以验证，同类决策会反复出现。

用通用 LLM 生成答案来做这类选择，有两个代价。第一是慢和贵：每一步都要生成 token，开了思考就更多。第二是置信度不能用：生成式模型嘴上说的"我有 90% 把握"，和它实际的正确率对不上。第一个代价可以靠加机器缓解，第二个代价加机器也解决不了，而它恰恰决定了模型的输出能不能直接拿去自动执行。

**1.2 自报置信度挑不出"最有把握的那一半"**

JEV 的幻觉检测实验把这个问题量化了。TriviaQA 1000 道题全部回答时准确率 71.2%。如果只回答最有把握的一半：按 System 2 自报的置信度挑，准确率 87.2%；换成 System 1 一次前向给出的概率来挑，准确率 96.4%。

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy7nmicjyzJNicN0FDUlric1IXEobh5C69OGVwTG4ZQjjdsWCv7W9QVHnts1ftWfhibkwRSVHrPCFYYAaZGDtCiaR8PP7SfwCdKicnDJA/640?wx_fmt=png&from=appmsg)

也就是说，模型并非答不对，它只是不知道自己什么时候答得对。System One 要解决的就是这件事：

****System One = 同一个骨干只做一次前向，给出候选上可以直接设阈值的概率，再用这个概率决定"自动执行、交给更强的模型、还是转人工"。****

**1.3 接口约定：输入、输出、约束**

三个项目共用 TypeSafe System One 的接口语义。下面这个工单例子会贯穿全文：

```json
{  "state": "I was charged twice. Please fix this ASAP.",  "questions": {    "department": {"type": "choice", "instructions": "Which team should handle this?",                   "criteria": {"billing": "Charges and payment problems",                                "returns": "Refunds and wrong items",                                "shipping": "Delivery delays"}},    "urgent": {"type": "noul", "instructions": "Does this need urgent human attention?"}  }}
```

- ****输入**** ：一段共享的 `state` ，加上若干道带类型的题。题型有三种： `noul` 是非题， `choice` 从命名候选里选一个， `score` 有序等级。
- ****输出**** ：每道题在候选上的概率分布。 `choice` 另给 confidence = (p\_max − 1/K)/(1 − 1/K)，K 是候选数。
- ****约束**** ：候选由外部给出，模型不能凭空造出候选之外的动作；一次前向，不生成 token；同一请求的多道题共享 state，但看不到彼此的题干和选项；概率要能直接拿来设阈值。

**1.4 为什么选这三个项目**

System One 的接口最早来自 TypeSafe 的闭源托管服务 Jev，公开资料只有接口文档和博客。社区里能拿到源码、能复现或部署的同类项目，我们找到的就是下面三个。它们恰好代表了三种形态：一个模型族、一个框架、一个发布模型；骨干都是 Qwen3.5/3.8，接口语义也一致，所以可以放在一起比较，差异基本都能归到设计选择上。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy650OiaTmdUkDIX4LhqISY5K0xRmyqUf6kovemcibFYA99ZpKAGl06U3ncsiaL5Zpxzg80Zia3K5bBnZfDOLn0NncNianuoVKLYtFsw/640?wx_fmt=png&from=appmsg)

需要说明的是，三者不是同一代码库的继承关系：Kev 的代码里没有提到 JevAny，JEV-27B-VL 也不是用 JevAny 训练的。

**1.5 本文要回答的问题**

- 读出头有两种做法，它们差在精度还是差在部署？
- 训练上那么多花样，哪些改动真的有用？
- 输出的概率什么时候能直接设阈值，什么时候不能？
- 落到自己的业务任务上，哪些结论成立，还要额外补什么？

GEEK TALK

02

全景：一条流水线，三个旋钮

**2.1 三个项目都能放进同一条流水线**

把三个项目的代码摊开看，处理流程是同一条：输入经过编码协议标出候选边界，骨干做一次 prefill，读出头从隐状态里取出每个候选的 logit，候选内 softmax 加温度得到概率，最后交给上层做路由。差别只落在三个位置上，我们把它们叫作"三个旋钮"：

****旋钮① 多题隔离（决定成本）**** ：一个请求有 Q 道题时，state 要算几次。

****旋钮② 读出头（决定部署）**** ：logit 从哪里取，决定能不能用现成的推理框架。

****旋钮③ 监督分布（决定校准）**** ：训练目标是硬标签还是分布，决定概率能不能直接设阈值。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy4xracd7IceKSO7BjlqibhQwnXTqgiaXZXBR6w0X8LR35OBttctvnvqFRFSNMs0bmMjhibwib0mib95bZvMW7kFYDDuZeFQ1zn0V3Nw/640?wx_fmt=png&from=appmsg)

第 03 章按这三个旋钮逐个展开，图 4、图 5、图 7 的标题上也标了对应的旋钮编号。先把几个术语对齐：

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy5NicOehKw3Jj7700R9CJNv7gYUrDpk0hC3BCObRsMV6c9EomulWk9dS33JHLcoibFP6a126csjyqeMxlcCKpKhOVpN9iaVBS6YSg/640?wx_fmt=png&from=appmsg)

**2.2 演进主线：每一代解决了什么、留下了什么**

按要解决的问题排列，三个项目正好前后衔接：

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy63yrL0HGS326kKSfaa43JJ5feuPLjC6OI9wR92gpXHSGHeDudUQ0pACay2pS8ibpVtx7Kic55TpSoZKqw5PGAXMSvfCX9yhP5N0/640?wx_fmt=png&from=appmsg)

Kev 1.0 解决"生成太慢、没有分布"。 它在序列里用结构 token 标出每个候选的边界，只做一次 prefill，再用 pointer head 读出分布。留下三个问题：主力骨干 Qwen3.5 是混合结构，不能把多道题打包进一个序列；小模型训练后过度自信，发布时要配 T≈2.4；只支持文本。

****JevAny v0.3.0 把同一范式做成框架。**** 它用 BackboneAdapter 接入 Qwen、Gemma、GLM、Llama、Mistral 及其视觉版本，支持原生图像和视频，还加了实验性的 RLCR 阶段，想直接训练"知道自己有多确定"。代价是多模态记录只能有一道题且逐条前向，RLCR 没有带来增益，视频上 ECE 高达 0.40。

****JEV-27B-VL 换了读出方式和监督来源。**** 它在 lm\_head 上加 LoRA，读 24 个固定标签 token；训练目标是蒸馏 TypeSafe Jev 1.13 的输出分布；文本版的决策 LoRA 原样装到 Qwen3.8-27B 的多模态权重上。换来三样东西：直接用 vLLM 部署，System 1 和 System 2 在同一个引擎里，只用文本训练的决策能力迁移到了图像。代价是训练配方不公开，训练过的标签只有 16 个，vLLM 的 LoRA 路径在 batch 超过 8 条时会输出错误的概率。

三家都没解决的问题有三个：中段置信度偏高，候选质量差时模型无能为力，跨领域上线时阈值要重新标定。

GEEK TALK

03

机制拆解：逐个旋钮看取舍

**3.1 编码协议：让候选边界无法伪造**

三家都把请求编码成"state + 题干 + 带边界的候选 + 决策位置"：

```xml
<state> 共享状态<q> 题干 <opt> 候选1 </opt> <opt> 候选2 </opt> … <decide>
```

- ****Kev**** 复用 Qwen 词表里 5 个现成的稀有 token（ `<|fim_prefix|>` 、 `<|box_start|>` 等），不新增 embedding。用户文本里形如 `<|x|>` 的内容会先改写成 `<¦x¦>` ，防止有人在输入里伪造结构标记，单元测试专门覆盖了这种恶意输入。
- ****JevAny**** 思路相同：骨干有可复用的 token 就复用，没有就新增 5 个 embedding 一起训练。
- ****JEV-27B-VL**** 不用任何特殊 token，只用裸文本模板，选项一行一个，所以选项文本里不能有换行：

```css
[kind] choice[state] …[question] Which team should handle this?[options]A) billingB) shippingC) tech support[decision]:
```

还有一个容易漏掉的细节：Kev 给每道题的位置编号都从 state 结束处重新开始。这样同一个候选不论排在第几道题，位置编码都一样。

**3.2 旋钮① 多题隔离：DeltaNet 让"打包"失效，只能靠缓存补回来**

****回应旋钮①：一个请求有多道题时，state 要算几次。****

约束是"state 共享、题与题互不可见"。纯 attention 骨干可以用一张 block-causal mask 把所有题打包进一次前向：位置 i 能看到位置 j，当且仅当 j≤i，并且 j 属于 state 或与 i 属于同一道题。Kev 用测试验证过，在纯 attention 骨干上打包和逐题计算的误差小于 1e-4。

问题出在主力骨干上。Qwen3.5/3.8 的 DeltaNet 层把历史压进一个递推状态，没法像 attention 那样"屏蔽"某几个位置，所以只能走 row form：每题单独一行，Q 道题就把 state 前向 Q 次。Gemma 也是同样的情况。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy64U7ic18rOeETJD2Dk1ke3fumubQI2D62DwtoS0Sg4QbKgmhhyXW8v2R5WIebefSrv1y2XibicnEuMn6Q6XdibgRTn8Pia4tT46ITU/640?wx_fmt=png&from=appmsg)

能把成本省回来的是共享前缀：

- ****训练时**** ，Kev 在全参训练里实现了可微的 `shared_prefix` ，把 attention 的 K/V、因果卷积末端的窗口、DeltaNet 的递推状态一起当作前缀交给每道题继续计算，梯度能回传到 state。fp32 下它与 row form 的 logits、梯度误差约 1e-5。
- ****推理时**** ，Kev 和 JevAny 用 LRU 前缀缓存（Kev 默认缓存 4 个 state、共 65,536 token）；JEV 用 vLLM 的 `--enable-prefix-caching --mamba-cache-mode align` 。JEV 的模板把 `[kind]` 写在 state 前面，我们推断不同题型的请求之间因此无法共享前缀。

****要注意 JevAny 的现状：它的前缀缓存只在 fp32 下开启，用 bf16 部署时实际没有走缓存。**** 我们在自己的任务上补了一版共享前缀推理，见 5.4 节。

**3.3 旋钮② 读出头：两种做法精度相当，差别在部署**

****回应旋钮②：logit 从哪里取。****

****Pointer head 是 Kev 和 JevAny 的默认做法。**** 记 `<decide>` 位置的隐状态为 h\_d，第 i 个 `</opt>` 位置的隐状态为 h\_i：

```ini
q = Q(h_d),  k_i = K(h_i)          # Q、K 都是 Linear(d, 256)z_i = k_i · q / √256p   = softmax(z / T)               # 训练时 T=1，发布前单独拟合
```

骨干输出先转成 fp32 再进 head，27B 的 head 约 2.6M 参数。JevAny 还有一个零初始化的残差评分器 `R(k_i ⊙ q)` ，默认关闭，只有发布的 27B 打开了。好处是候选数只受上下文限制（API 上限 255），代价是要自己写推理服务。

****Verbalizer 是 JEV-27B-VL 的做法，JevAny 里叫 Direct-Token。**** JEV 的 `decision_head.json` 定义了 24 个槽位： `false/true` 给 noul， `0–5` 给 score， `A–P` 给 choice。推理只生成 1 个 token：用 `allowed_token_ids` 限定在候选标签里，读这些 token 的 logprob，加 bias，除以按题型拟合的 T，再在候选内做 softmax。决策 LoRA 也加在 `lm_head` 上，整个 adapter 225.7M 参数，约占 27B 的 0.8%。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy6ZynopMbaqSFIJibSdEy1XNsmI8Utia00t0Zws8DWCyW1hQvibf56ULOGQ5nHlvNRr8BR4R3Llvl3MnxATQbg4hxDfF1uBjS5Tz0/640?wx_fmt=png&from=appmsg)

两种读出的精度差不多。JevAny 的 4B 上，pointer 和 Direct-Token 在 Transfer 上是 78.68 vs 78.20，在 JevBench 上是 80.09 vs 80.95。Kev 的研究记录里还有一个实验：拿 LM head 去读同一个已经适配好的骨干，日期类题目的得分和 pointer 一样。作者的结论是能力存在表征里，与读出方式无关。

部署形态的差别则很大：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy6aicom5WaGiaeaicu5oJUveI7JMJEBP24nJt4EAumsty5OSQhB1joAzbEwZJhDm2YBzcuV0DeYRVZLWcviaS0rXA3Ps5MgrDQLLxA/640?wx_fmt=png&from=appmsg)

超过 16 个选项时，JEV 提供三种策略： `single` 一次读完； `tournament` 每 16 个一组打分，组内胜者进决赛； `permute` 原顺序加 3 个随机顺序，概率取平均。

**3.4 训练：数据增强逼模型读语义，花式损失基本无效**

这一节和下一节讲旋钮③背后的训练细节：损失、数据增强和数据来源。

默认损失是候选内的交叉熵；样本带软目标 t 时换成 `−Σ t_i log p_i` 。Kev 还实现了 label smoothing、Brier、focal、有序题的 RPS、换序对称 KL（perm-KL）、向冻结基座零样本分布靠拢的 anchor KL。 ****这些损失都做过实验，但没有一个进入发布版。****

真正保留下来的是数据增强，Kev 和 JevAny 的配置几乎一样：每个 epoch 重新打乱选项顺序；以 0.10 的概率删掉正确选项、插入 "None of the above" 作为答案；以 0.12 的概率插入 "None" 作为错误选项；以 0.15 的概率插入无关干扰项；"None" 准备了 13 种措辞；再构造只差"正确选项在不在"的最小对（none-pair，Kev 主线配方取 0.25）。目的是让模型依据 state 和题干做判断，不去记位置或固定措辞。打乱顺序也没有完全消除顺序影响：JEV 报告 16 个选项时约 7% 的答案会随顺序改变。

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy5zlDIbUoTBWqMfGf9H1UialeSAhADV4gxc9EHibTZDBFmic0rHc0xFFQ8jE0XqD1KRh5J2xJHyV2oWztRuOlZictAan16vaZTGHNY/640?wx_fmt=png&from=appmsg)

****RLCR 是 JevAny 的实验性阶段。**** 奖励为 `r = c − (q − c)²` ，c 表示是否答对，q 是模型对所选答案的置信度。它不做生成采样，而是以 pointer logits 为中心每题采 32 个高斯扰动（σ 从 0.4 衰减到 0.1），用组内平均奖励当基线做 REINFORCE，同时保留 0.5 权重的 CE 防止决策漂移。结果在 27B 上相对 SFT 是 −0.096pp，95% CI \[−0.58, 0.39\]，所以默认发布的仍是 SFT 版。

****数据来源差别很大，这是三家校准差异的根源。****

- ****Kev 小模型**** ：主训练集 decision-v7 共 12,576 条记录、15,576 道题，其中 10 个公开集（AG News、Banking77、BoolQ、MNLI、SST-5 等）各 1000 条，另有 896 条 policy 记录和 1680 条程序生成的规则结构；之后还有日期/证据缺失、长文档/难题两个增量阶段，state 最长 7552 token。软标签来自开源 teacher：teacher 以 ≥0.6 的概率和公开标签不一致时，目标改为 (1−λ)·onehot + λ·teacher。项目明确规定不使用 Jev 的输出。
- ****JevAny**** ：发布语料 177 万条记录、218 万个决策，只公开到类别层面；可复现的构建脚本只转换公开数据集，代码里没有 teacher 蒸馏逻辑。
- ****JEV-27B-VL**** ：数据集 `jev-distill-corpus-v3` ，目标是 TypeSafe Jev 1.13 的分布。留出集上与 Jev 的 KL≈0.017，choice top-1 一致率 95.8%。超参和算力没有披露。

**3.5 大模型训练：LoRA 为主，27B 全参靠 fp32 master 和权重插值**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy7fuE4GWE6eHeIClvXOBUDeXsne2viazZYLrFlibuYXRqS5g9YgmRrcvKq0gQpbJVkgicwCYFxKcmmyGvWjicUortPU2DNhibcric9fw/640?wx_fmt=png&from=appmsg)

Kev-4B 上，冻结 DeltaNet、只训 dense 层的版本在 transfer 上低 1.9pp，ECE 从 0.038 升到 0.056，所以 ****DeltaNet 投影也要一起训**** 。

Kev-27B 是三家里唯一的全参训练：8×H200，FSDP2，1 个 epoch 共 1140 步，每步 128 条记录；backbone 学习率 2e-6，head 1e-4；state 最长 32,768 token；共 129 GPU·h。有两个工程细节值得记下：

- ****fp32 master 权重。**** bf16 权重直接做 AdamW 更新时，很多小步长会被舍入误差吞掉。 `MasterAdamW` 给每个参数维护 fp32 的 master 权重和一阶、二阶矩（每参数 12 字节）。多卡时按 FSDP2 分片，每卡约 38GB；单卡时放在主机内存（约 310GB），用 pinned 内存双缓冲流式传输。
- ****权重插值（WiSE-FT）。**** 最终权重 = 0.85 × 全参版 + 0.15 × 早期 LoRA 版，插值全程在 fp32 下算，最后只转一次 bf16，head 用全参版的。比例是在 dev 上从 6 个候选里挑的。

****教训是：同样的数据上，全参反而让短状态集掉了 3.0pp。**** 收益主要来自更宽的数据，全参本身贡献不大。

**3.6 旋钮③ 监督分布：温度大小反映了监督方式**

****回应旋钮③：输出的概率能不能直接设阈值。****

三家都是训练时 T=1，发布前在留出数据上拟合一个温度写进 checkpoint。温度只改变分布的尖锐程度，准确率不变，变的是 Brier、ECE，以及"错误率 5% 以内能自动处理多少样本"。Kev 在 0.25–4 之间取 121 个对数等距点做网格搜索，最小化 NLL。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy6d2Iu06LibnW10nItSfibyfTaPTOP2TQkYIaTTCA5X1tbabuE2YkMVueqthLTJYEmHTl6eYDlAD031K2fTeC6YmPiaYbYE14AHPI/640?wx_fmt=png&from=appmsg)

把两家的发布温度放在一起，规律很清楚： ****Kev 小模型用硬标签训练，温度要调到 2.2–2.4 才不过度自信；JEV 蒸馏 teacher 的分布，按题型拟合出的温度都在 1.00–1.02 之间，事后校准几乎不起作用。****

拟合温度用什么数据同样要紧。Kev 第 19 轮实验里，在同分布数据上拟合出 T=0.955，到新数据集上 ECE 是 0.059；改在留出数据集上拟合后，ECE 降到 0.0085。它的 `calibrate_checkpoint.py` 默认拒绝用训练同分布的数据拟合温度，但发布版的 0.8B 和 4B 仍是在同分布 dev 上拟合的，只有 9B 和 27B 用了 648 道题的留出集。

JEV 的"校准"也要读仔细。它的温度以"和 Jev 分布的 KL"为目标拟合，choice 题拟合前 KL 0.04536、拟合后 0.04530，几乎没变。所以 JEV 的概率准不准，取决于 teacher 本身准不准；模型卡也承认，图像任务上的校准"没有系统测量过"。另外，JEV 幻觉检测实验的可靠性分箱显示：置信度 0.97–1 的样本实际正确率 99%，这一端可信；0.6–0.9 的样本实际正确率只有 62%。

****结论：要可用的概率，得从训练目标下手（软标签、分布蒸馏），事后调温度做不到。**** 无论用哪家，上线前都要在自己的留出数据上重新标定阈值。

**3.7 多模态：冻结视觉塔、只改 LM 侧，文本决策能力就能迁移到图像**

- ****Kev**** 没有图像输入，API 里没有 media 字段。
- ****JevAny**** 走各骨干原生的 `AutoProcessor` 和视觉编码器，视觉塔和 merger 全部冻结，只对 decoder 加 LoRA。限制有三条：一条多模态记录只能有一道题，逐条前向、不做 batch；Qwen 路径下所有图片共享约 512² 像素的总预算，13 张图时每张只剩约 19 个视觉 token；视频抽 8 帧（Gemma 4 抽 4 帧）。效果上，图像（MMStar 1330 题）准确率 74.5%，把图换成空白后掉到 29.0%，说明模型确实在看图，ECE 0.066；视频（MVBench 3 个子任务）准确率 33.5%，ECE 0.40，置信度 ≥0.9 的样本里 84% 是错的。
- ****JEV-27B-VL**** 的决策 LoRA 是在纯文本的 `Qwen3_5ForCausalLM` 上训练的（见 adapter\_config 的 auto\_mapping），视觉塔没有动过。把这份 LoRA 装到原样的 Qwen3.8-27B 多模态权重上，图像决策就是零样本：在社区 Jev Decision Index 0.3 视觉榜 20 个模型里排第一，13,695 条样本准确率 77.8%，ECE 0.019。这个榜单是用作者自己的 `serve.sh` 跑的。

我们的判断是："纯文本训练、零样本迁移到图像"成立的前提，是骨干本身经过原生多模态预训练。在这个前提下，决策头学到的是"读表征、在候选里排序"，与模态无关。多模态真正的瓶颈在校准，看不看得懂图倒在其次。JevAny 在视频上的数据就是例子：看得懂，但置信度不能信。

**3.8 服务：用概率做路由，System One 的价值才能兑现**

前面几节都在讨论怎么得到可信的概率，这一节讨论怎么用它。JEV 把路由直接做进了服务： `/v1/decide` 的 `thinking` 参数有 `off` 、 `on` 、 `auto` 三档， `auto` 表示 System 1 的最大概率低于 0.8 时才让原基座先思考。思考后用基座读出 System 2 的答案分布 p2，与 System 1 的 p1 按 `p = 0.5·p1 + 0.5·p2` 融合；不直接用 p2，是因为它接近 one-hot、过度自信。代码注释承认，这组默认值在 JEV-27B 上"还没验证"，只在另一个模型的 1754 道题上拟合过。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy4KfVRobDRB1Int6BAYSVxadVFkvLj24d0eQYAiaWTB6mxQsR9Nrn28sA26viboxVCIbuT2jYah3BEMy8iaoZt38btSOWJicKP6U8k/640?wx_fmt=png&from=appmsg)

图 8 左边是项目自报：System 1 置信度低于 0.70 的约 30% 题转给 System 2，准确率从 0.792 提到 0.892，接近全部思考的 0.917，平均耗时却低得多。右边是我们用 JEV 公开的计算机操作日志复算的：只给编号框时，35 次"过早宣布任务完成"里有 27 次概率低于 0.8；而全部 63 次正确的"任务完成"判断，概率都不低于 0.977。 ****门槛设在 0.8，能拦下大部分过早结束，正确判断一次都不会被拦。**** 概率其实已经提示了风险，只是调用方没有用它。

延迟数字各自的设置不同，不能横向比：

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy7FGbUNIuAQeSU8awxxKjMMlW2VuqAdK5mMGOx0zpC0CWfIsw8PGVtbF4WPmovyx3oeQb9lkficRZgSUibt6YgTOzibHo72OdT7ng/640?wx_fmt=png&from=appmsg)

README 写的计算机操作每次点击约 0.26 s，和结果文件里的 0.73 s 对不上，硬件条件也没有说明。另一个安全提示：Kev 的服务只有设置了 `KEV_API_KEY` 才校验 bearer token，默认对外开放，内网部署时要自己加鉴权。

GEEK TALK

04

效果与失败

**4.1 关键数字：同一张表内可比，跨表不可比**

****JevAny 发布表。**** Transfer 是 Kev 冻结套件 transfer-v9 中 1,046 道 clean 题；JevBench 是 public-v1.4.2.2 的 231 道 dev 题；校准指标都在 Transfer 上计算。

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy7IRPrae13iaX4kaial0nc6p8DZbIDtjv9oeXTfbaoOPwibJN6xJ34HEeBjFkO4KZv0F4Ug0YkjDruvibKRvlqFhswx21ACJXNgVrA/640?wx_fmt=png&from=appmsg)

27B 版用 32×H200 训练了 39.4 小时，共 1262 GPU·h。

****Kev 自报表。**** transfer-v4 是 6 个从未训练过的公开源加留出的 policy 结构，共 656 道题；dev 和 test 都用各模型自己的发布温度（经项目 CI 对照报告核验）。

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy7KB5xgmlRK7H27yrHuGq8qBjiakbEI2rlwKm1ZngscAqzFAolAPpnnrTxpmic0FN7wOuQrMmhoyZM7qPLJ2pSv381GWUiboWF3vs/640?wx_fmt=png&from=appmsg)

Kev-27B 在 JevAny 的表里是 82.31，在自己的表里是 0.889。两套 "Transfer" 不是同一个集合（656 题 vs 1046 题）， ****不能把两张表的数字放在一起比**** 。规模趋势在两边是一致的：4B 到 9B 几乎不涨，到 27B 才有明显提升。

****JEV-27B（文本版）对比 teacher。**** 六项公开决策基准平均 84.07，Jev 1.13 是 83.85；但在独立的 decision-models-under-pressure（800 条人工金标）上，2、4、8、16 个选项时都略低于 Jev，例如 16 个选项时 0.740 vs 0.769。学生整体追平了 teacher，没有超过。

**4.2 失败案例：问法和候选决定上限**

JEV-27B-VL 的 demo 目录里保留了完整的机械臂和计算机操作日志。我们逐条复算后发现，同一个模型只要问法或候选一变，完成率就能从 0% 变到 75%、从 10% 变到 95%。

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy5zG5OPibdwEToDqPmjyHQx8wVo74nGA9BhX10hfGicslh00tYwQibicYCM7gE1FbiaibDUC4zeSbyic1VSmD2KWE8G0oE0W0jP2jibw60/640?wx_fmt=png&from=appmsg)

****机械臂：只问看图就能判断的事，规划交给代码。**** 失败的问法是从 8 个电机指令里直接选一个，10 局全部失败。日志里模型在"左移→下降→闭合→上升"之间反复循环：没对准就去抓，抓空了再来一遍；全部动作里"下降、闭合、上升"出现最多，分别是 96、86、78 次。这道题要求模型一步里同时做三件事：看清目标和夹爪的相对位置，把位置换算成指令，判断现在能不能下爪。后两件已经是规划，没法单凭看图判断。

成功的问法每一步只问两道二值题："目标在夹爪左边还是右边""在上方还是下方"。机械臂按答案移动一个步长；某一维的答案和上一步相反，就说明走过头了，这一维步长减半。这本质上是二分查找：模型只回答"在哪一侧"，走多远、什么时候下爪都由代码决定。结果 20 局完成 15 局，平均每局 48.9 次决策。失败的 5 局抓取位置都偏了 3.0–3.7 cm。我们推测，夹爪贴近目标后顶视图分不清左右，答案来回翻转，步长被反复减半，最终卡在约 3 cm 的误差上。

****计算机操作：候选要写出内容，不能让模型拿编号去图里反查。**** 实验流程是：真实浏览器截图，所有可点击元素画上编号框；每一步出一道 choice 题，候选是"点击元素 1…N"加上"任务已完成"；模型选一项，浏览器执行，再截下一张图。两种设置只差候选的文字：只给编号框时候选写成 `click element 8` ，元素 8 是什么要模型自己去截图里找；编号框加元素文本时候选写成 `click element 7: Grace Lee server outage (list row)` ，相当于把无障碍树里的描述一起给出。结果分别是 10% 和 95%，只给编号框的 10% 甚至低于 JEV-9B 的 37%。

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy5EcJu5UaNiaFCLEFdxVP103eVzGiaPvgdZib0wlD1iavwRyiaBJCrMp6H8UseJaicNLON5yg1fcaNFQm0txpFaJdI1pKGBwtCaFf1PE/640?wx_fmt=png&from=appmsg)

这两个例子说明，只给编号框时模型多数时候点得对，错在判断不了"是否已经完成"：只看截图，它分不清当前是购物车页还是已经结账。54 次失败里有 35 次是过早宣布完成，而这 35 次里有 27 次概率低于 0.8（见图 8 右）。

****失败的原因不在候选多。**** 同一个模型在 CLINC150 上一次面对 150 个候选，准确率仍有 89.5%，8 个电机指令并不算多。意图分类的对照也指向同一个方向：在 MASSIVE（59 类）、BANKING77 和 CLINC150（各取 64 类）上，每个意图单独问一次 yes/no，准确率分别是 78.0、67.0、82.0；把全部意图放进一道 choice 题，分别是 83.2、78.8、94.5，而且只要一次前向。

****System 1 擅长在内容清楚的候选之间做比较，前提是答案能从输入里直接看出来；它不擅长在一步之内同时完成感知、规划和时机判断。**** 决定上限的是题目怎么问，候选多少影响不大。

**4.3 给候选写一句"use when"描述就有用**

项目还做了提示词层面的对照：给每个选项加一句"什么时候选它"的描述，BANKING77（64 类）+4.8pp，CLINC150（150 类）+4.3pp。在一句描述之外再写三倍长度的规则、或给每个选项配两个例子，没有进一步提升；改题干措辞、改用 JSON 格式，变化都在 400 句样本的噪声范围（±1.8pp）内；直接用数据集自带的通用意图描述也没有用。描述要写的是"这个选项和相邻选项的区别"。候选描述是 System One 里成本最低的一个杠杆，我们在自己的任务上也观察到了同样的现象（见 5.3）。

GEEK TALK

05

我们的实践：把一个多模态内容判定任务改造成 System One

前四章讲的是外部项目。这一章讲我们自己怎么用：把一个线上的多模态内容判定任务，从固定类别的分类器迁移到 JevAny 的 pointer 方案上，一路做到训练、上线和容量评估。业务指标只给相对变化，任务用"维度 A/B、任务 C、质量维度"代称。

**5.1 任务与改造：类别和口径从模型结构挪到输入里**

原来的线上模型（下称"旧分类器"）是 VLM 骨干加 LoRA，取末 token 池化，接两个固定的 MLP 分类头：维度 A 若干类、维度 B 若干类。它的效果是达标的，但有三个问题一直绕不开：

- 类别写死在头里，改一个类别就要改结构、重训；
- 判定口径只存在于标注规范里，模型从来没看到过口径文字，口径一更新，只能重新标数据；
- 想新增一个判定维度（比如另一个判定任务 C，或一组质量打分维度），要重新设计头和损失。

System One 正好对着这三点。我们的映射方式是：

- ****一条内容 = 一段共享 state。**** 按资源类型拼入标题、正文、OCR 与 ASR（带时间戳）、水印、附图说明，图片是封面加抽帧。
- ****一个判定维度 = 一道题。**** 维度 A、维度 B 和任务 C 是 `choice` ，每个类别配一句口径描述；质量维度是 `score` ，有序档位。
- ****服务只返回概率。**** 阈值、分群阈值、分数映射都放在下游，模型和策略可以分开迭代。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy7mbicruPSU6uT4icWiaTzbicumEaWWDyP7ibhphQiaG4K9FQyPDUziaLzIrTv3XcHZ7R2KRzCBHt2xPibcBcMUfCIH1PAMmd4JEa8bDtA/640?wx_fmt=png&from=appmsg)

骨干用 Qwen3.5-4B，冻结视觉塔和 merger，只对 LM 侧加 LoRA，8×A800 上训练。迁移时先踩到的是框架本身的两个限制。第一，JevAny 的 Qwen 路径让一条记录里所有图片共享约 512² 像素的预算，13 张图时每张只剩约 19 个视觉 token。我们改成训练前按单张图预缩放图片。第二，JevAny 默认的最大 state 长度是 1024 token，训练集里 45.6% 的样本超长，超长样本会被直接丢弃，所以必须调大上限并检查准入报告。

还有一个环境上的坑。Qwen3.5 的 DeltaNet 层要走快速路径，必须同时装 `flash-linear-attention` 和 `causal-conv1d` ，缺任何一个都会静默退回 torch 实现。训练时我们实测每个优化步从约 546 s 降到约 190 s，相差近 3 倍。日志里只有一行 "fast path is not available" 的警告，很容易漏看。

**5.2 训练：损失和标签比读出头重要**

图 11 把实践中做过的训练和口径改动按"有用 / 有代价 / 没用"分成三栏。每一条都是各自的配对对照，数字不能横向比。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy58iah2830ZoGcITWGL1fxVXuRXglY1xA9B48HZdpiatiax5tECO6qpiapEtkmuPmpl2lBljvP9FZJicCliaicHt19K6l2Bpzwf8LGNKw/640?wx_fmt=png&from=appmsg)

****类别极不均衡时，损失要按类别频次加权。**** 第一版直接用 JevAny 默认的候选内交叉熵，两个维度都不如旧分类器，少数类吃亏最明显。换成 class-balanced focal 后，固定召回下的精确率分别提升 4.4 和 8.5 个点，补回了与旧分类器差距的六到九成。这和 Kev"focal 无效"的结论不矛盾，Kev 的消融是在类别相对均衡的公开集上做的。实现上有一个细节：JevAny 按记录数平均损失，类别权重必须按数据均值归一到 1，否则有效学习率会缩小约 45 倍，看起来像"训不动"。

****软标签比硬标签好，这一点和外部项目一致。**** 我们用外部大模型做联合标注，按一致程度给出软目标，和同数据、同配置的硬标签版本对照：两个维度 F1 分别高 1.2 和 1.0 个点，精确率提升更明显。质量打分维度没有大规模人工标注，我们让多个外部大模型分别打分作为教师。试标时发现所有教师都比人工严 0.3–1.1 档，所以先在人工集上校准档位再投票，才拿来做软标签。训练后 4 个质量维度的排序一致性（PNR）都超过了线上原模型。

****数据更多不一定更好，新增数据的标签一致性更要紧。**** 训练集从约 1.2 万条扩到约 5.6 万条后，维度 B 明显变好，维度 A 却变差：相邻的两个类别之间漂移加重。我们判断是新增数据里这两类的标注口径和老数据不一致。后来按统一口径用外部大模型重新联合标注，这类漂移的错例从 109 条降到 17 条。

****读出头和模型规模不是杠杆。**** 我们按 JEV 的模板训了一版 verbalizer 读出做对照：整体精度没有更好，选项倒序后 argmax 翻转 11–13%，pointer 版只有 3–4%。领域微调过的基座直接做免训练字母读出也不行，候选字母的总概率只有约 1e-4，排第一的是换行符。27B 在同数据上比 4B 高 1.1 和 2.6 个点，但训练每条慢 4.4 倍（共 43 小时），推理慢 3.5 倍；下一轮 4B 换上新数据后，多数指标反而超过了 27B。末几个 checkpoint 做权重平均也几乎没有收益：OneCycle 末段学习率趋近 0，这些 checkpoint 已经在同一个盆地里。

****多任务合训没有互相拖累。**** 任务 C 和维度 A、B 合在一个模型里训练后，维度 A 和 B 没有退化。在任务 C 自己的人审验证集上，4B 一次前向的 AUC 是 0.867，原来的 9B 生成式模型是 0.855。不过在原模型的工作点上，4B 召回相同时精确率低 0.8 个点，只能算追平。原模型每条要先生成几百个 token 的分析再给结论；System One 一次前向就能同时给出所有维度的分布，部署上的收益更大。

**5.3 口径就是候选描述：先做零训练检查，再决定要不要训**

4.3 节提到，给候选写一句"use when"描述是成本最低的杠杆。在业务任务里，这句描述就是判定口径。改造后口径写进了输入，口径更新的第一步就可以只换文本、不训练。

****只换口径文本，收益和续训一轮相当。**** 一次口径更新里，有一类边界内容的判定从"不算"改成了"算"。我们在按新口径标注的验证集上对照了三种做法：

- 旧权重 + 旧口径：基线；
- 旧权重 + 新口径文本，不做任何训练：维度 B 的 F1 提升 6.6 个点，AUC 提升 2.8 个点，图文类内容的召回提升 16 个点；
- 按新口径改标数据再续训一轮：F1 提升 5.9 个点。

续训在文本之上没有再提召回，换来的主要是更高的精确率。这说明模型训练时已经学会了"读口径"，口径一变，判定就跟着变。旧分类器做不到这一点，它从来没见过口径文字。

****文本是双刃剑，改动必须先验证。**** 另一次修订里，一版删掉了几条规则的口径草稿，在零训练检查中让主验证集 F1 掉了 5.3 个点、召回掉了 9.4 个点，想修的那类误判也几乎没降，我们因此放弃了这一版。从那以后，口径改动都先过一遍零训练检查：旧权重配新文本，在主验证集和目标子集上各跑一遍，再决定是只换文本、补数据，还是改阈值。

****修一个子群，优先用文本加分群阈值，最后才加难负例。**** 某一类来源的内容被大量误判（误判率约八成）。我们先补了一批这类内容的难负例续训：目标子群的误判率降到 9%，但主验证集 F1 掉了 2.3 个点，图文类的精确率也明显下滑。原因是难负例把一部分"文末样板话术 + 领取福利"的真正例也推向了负类，阈值随之放宽，引入了新的误报。换一种做法，旧权重加新口径文本，再给这类来源单独设一个更高的阈值，就达到了同样的子群效果，主验证集不掉。

**5.4 推理与部署：省时间靠少算**

改造的代价是输入变长、前向变多。同一批视频在 A800 上，改造后的模型最初比旧分类器慢 5.6 倍：输入 token 是旧分类器的 2.8 倍（口径描述、带时间戳的 OCR/ASR、更多抽帧），多分支结构又带来约 2 倍。图 12 是我们做过的推理改动，每项都是相对各自基线的单独对照。

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy4mHtNZaxD2Yg5mjPVpanZZkh4Iyicb3Bpyic35OOnmiasfUKwwdBskNe2icNMIxNAPVvD0LF2pQ4BOEBZMIbyianAhHsWD5CbPJDXE/640?wx_fmt=png&from=appmsg)

****共享前缀：图片和 state 只前向一次。**** JevAny 原生不支持这条路径，它在多模态、bf16 和 Qwen 骨干上都禁用了前缀缓存。我们按 3.2 节的思路自己写了一版：先用 `get_rope_index` 算出前缀的多模态位置编码，前向一次得到包含 DeltaNet 递推状态的缓存，再为每道题复制一份缓存，接上题干和候选继续算；分支的位置编号从前缀最大位置加 1 起连续编排。在 540 条样本、1080 道题上，与逐题计算相比概率最大偏差 0.012，判定 0 翻转，单条时延从 1145 ms 降到 729 ms（−36%）。

****启动时合并 LoRA。**** 服务启动后在 GPU 上做一次 `merge_and_unload` ，单条时延 −26%，概率最大偏差 0.011。

****打分题题干前置，跨请求缓存。**** 质量维度的题干很长，每题 1.5k–4.9k token，原来跟在内容后面，每个请求都要重算。我们把"各维度题干"放到内容前面，题干块按资源类型只算一次并跨请求缓存。视频全部打分维度的耗时从 1.55 s 降到 0.74 s，图文和动态也都接近减半。但输入顺序变了，零样本切换时排序能力几乎不变（几何平均 PNR 7.26 → 7.15），档位却整体下移（argmax 一致率 60.2% → 52.1%），所以我们按新格式重新生成了下游的分数映射表。

****几项看起来有用、实测没用的改动：****

- ****跨任务公共前缀（LCP）。**** 让两组任务共享"图片 + 资源类型"这段公共前缀，只快 4%。多出来的一次前向有固定开销，把省下的计算抵消了。
- ****分支批量化。**** 把多个题目分支拼成一个 batch，只快 3–8%，另一种输入布局下反而慢 21–46%。每个分支约 64 ms 的固定开销省不掉。
- ****依赖取舍。**** 去掉 `causal-conv1d` 推理只慢 6%，因为它在部署镜像里安装成本高，我们就去掉了；去掉 `flash-linear-attention` 会慢 46%，必须保留。

****容量估算有一个好用的经验公式。**** 在 L20 上，串行实测拟合出的单条耗时约为 0.033 s + 输入 token 数 / 8000。把各资源类型的 token 分布和峰值流量代进去，就能在压测前估出卡数，压测再用来校核。

****服务和训练侧逐条对拍。**** 部署代码不依赖训练框架，是自包含重写的：bf16 骨干、fp32 pointer head、共享前缀。上线前在约 2000 道题上与训练侧推理逐条对拍，概率偏差小于 5e-6；前端图片缩放与训练侧逐字节一致。换卡型（A800 → L20）后概率最大偏差 0.044，一级判定 0 翻转。

**5.5 校准与阈值：每次改动都要重新标定**

3.6 节说过，阈值要在自己的数据上标定。我们的实践把这句话变成了一条硬规定： ****换模型、换损失、换口径文本、换输入格式，任何一项变了都重新标定阈值。****

- ****换损失或扩数据后，概率分布会整体偏移。**** 有一次扩数据后，模型的概率整体偏向正类，沿用旧阈值时精确率大幅下滑。
- ****验证集正例少时，"按 F1 最优选阈值"本身就不稳。**** 某个维度的验证集正例只有几十条，bootstrap 重新选阈值后，同一个模型在测试集上的召回 p10–p90 区间宽 15 个点。我们一度以为模型退化了，复查后发现在同一阈值下新模型并不差，只是选中的阈值落在了一个偶然点上。所以报告里同时给出阈值区间和不依赖阈值的指标（AUC、固定误报率下的召回）。
- ****阈值和映射放在下游。**** 服务只返回概率。下游先用锚点映射把新模型的概率对齐到旧分数的分布，原有的处置规则可以不改；按来源分群的阈值也在下游配置。这样模型迭代和策略调整可以各自上线。

这一章的经验可以归成三条： ****最便宜的杠杆是候选描述，其次是损失和标签；推理上省时间靠少算；每次改动都重新标定阈值。**** 这和前四章从外部项目里得出的结论是一致的。

GEEK TALK

06

选型与风险

**6.1 横向对比**

![](https://mmbiz.qpic.cn/mmbiz_png/D0qMsFCrMy5pcg8a7dD8k2ic1AM6PysvK0Iaia9CS03mBiaLVlOAwiaZib6UaJPrbAVjic59XTyP87U0fMVvDHxtAPRoB6Nkr55IrSJhEv7QH3jQw/640?wx_fmt=png&from=appmsg)

**✓ 支持；✗ 不支持；◐ 部分支持或有明显前提。**

一句话： ****想自己训练，用 Kev 的方法论加 JevAny 的骨干适配；想直接用，用 JEV-27B-VL 的部署形态。**** 三家里没有一家同时做到"训练可复现 + 原生多模态 + 概率经过系统校准"。

**6.2 选型建议：先问部署环境，再问读出头**

pointer 和 verbalizer 是同一件事的两种实现，都是"一次 prefill + 候选内 softmax"，区别只在 logit 从哪里取。能力存在骨干表征里，读出头决定的是能不能复用现成推理框架。所以选型的顺序是：

- 要 System 2 兜底、要多模态、要用 vLLM，选 verbalizer；
- 候选数多（超过 16 个且不想用分组策略）、要完全控制服务，选 pointer；
- 要可用的概率，在训练目标上投入（软标签、分布蒸馏），别指望事后调温度；
- 题目设计优先于模型选择：只问能从输入里直接看出来的事，候选写出内容，相邻候选配一句区分描述；
- 从固定类别分类器迁移时，先确认口径能写成候选描述、阈值有人负责重标，再投入训练和部署改造（见第 05 章）。

**6.3 风险**

- 候选集质量是上限，System 1 选不出候选之外的动作。
- 中段置信度偏高，阈值一定要在自己的数据上标定。
- 项目自报的榜单大多由作者自己跑；不同协议之间的比较（例如生成字母 vs 读 logprob）存在系统差异。
- JEV 要求 `--max-num-seqs` ≤8，依赖 vLLM 开发版，吞吐受限：B200 上约 13 条/秒（每条 6 张图）。
- JEV 蒸馏的是闭源托管模型，teacher 的偏差会原样继承，还有授权问题；Kev 明确规避了这一点。
- 迁移到业务任务后，输入变长、分支变多，未优化时单条耗时可能是旧分类器的数倍，上线前要把共享前缀、合并 LoRA 这类优化做掉（见 5.4）。

GEEK TALK

07

结论

System One 的关键不在让模型更快地给出答案，而在给出一个可以直接拿去做决策的概率：高置信自动执行，低置信交给更强的模型或人工。三个项目的骨干、协议和训练共识远多于分歧，真正的取舍集中在三个旋钮上；我们自己的迁移实践也验证了这一点。

本文的核心论断可以压缩为三条：

- ****旋钮② 读出头决定部署，不决定精度。**** pointer 和 verbalizer 在同一骨干上相差不到 1pp；verbalizer 换来原生 vLLM 和同引擎 System 2，pointer 换来不受限的候选数和更低的选项顺序敏感度。
- ****旋钮③ 监督分布决定校准，事后调温度补不回来。**** 硬标签训练的小模型发布温度要到 2.4，蒸馏 teacher 分布的模型温度约 1.01。我们的实践里，软标签和按类别加权的损失都带来了稳定收益，换读出头、换更大的模型、做权重平均都没有。无论哪种监督，换任何东西都要重新标定阈值。
- ****问法和候选决定上限。**** 同一个模型，只改问法和候选文本，完成率能从 0% 到 75%、从 10% 到 95%。在业务任务上，候选描述就是判定口径：只换口径文本不训练，F1 就能提升 6.6 个点。旋钮①则决定这一切的成本，混合骨干上要靠共享前缀把 state 的重复计算省回来。

### 附：几个容易读错的细节

![](https://mmbiz.qpic.cn/sz_mmbiz_png/D0qMsFCrMy7we8vCcTjBialGIvricbByaAWu93ZFpe5b43tCwXLMkEQ0xIIqa3N2Iicib1v7QbbHGxuY0JK9ic5JAlYdJXHIYDoMRLrmAVl104Nc/640?wx_fmt=png&from=appmsg)

END

**推荐阅读**

[基于多智能体 RSI 自进化的百度垂类搜索智能诊断系统实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607933&idx=1&sn=4dca1215bc0bc98f6044c27b841f3c3c&scene=21#wechat_redirect)

[浏览内核 M142 升级的 AI 提效实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607913&idx=1&sn=2b00a8823d802e1285fb74471543ca89&scene=21#wechat_redirect)

[面向 AI 可消费性的 Query-aware Highlight 摘要技术实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607899&idx=1&sn=f8dfe281bd700fd6aa39ba9f999bcf17&scene=21#wechat_redirect)

[AIGC原生视频的双螺旋 Loop Engineering 实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607882&idx=1&sn=29dc274865dbd06fd48a35d98aff7593&scene=21#wechat_redirect)

[System 1 决策模型在Feed场景的应用](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607860&idx=1&sn=1f04106b3b4d662432c293597aa459d4&scene=21#wechat_redirect)

![图片](https://mmbiz.qpic.cn/mmbiz_png/5p8giadRibbO9x9T3iaxknhz6B4v4PPxvGEAlXibefUzgTftSnnT6QficHvz0w4T1CtHpDD8ZDU7NiaAjkHFssZN9IYA/640?wx_fmt=png&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp)

一键三连，好运连连，bug不见👇

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过