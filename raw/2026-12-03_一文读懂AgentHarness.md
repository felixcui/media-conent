# 一文读懂Agent Harness

**作者**: 镇高红

**来源**: https://mp.weixin.qq.com/s/uI7ItDRWKRZcNyTQsrx9dw

---

## 摘要

这篇是 Agent 系列第一篇，讲的是“模型之外那一层”到底包含什么。作者的说法是：真正能干活的 Agent，除了大模型，还需要运行时、工具、技能、上下文、记忆、权限与安全等一整套工程体系，也就是 Harness。文章先给架构全景，再把组件逐个点名：MCP（接工具与外部系统）、Skills（可复用的工作方法）、Context 工程、记忆工程、网络检索、知识库、存储、工作空间管理。到了多人和生产场景，还要加两件：多租户隔离，让不同用户互不干扰；沙箱，给 Agent 一个受控的执行环境。然后按部署形态分成本地 Agent 与云端 Agent，分别列出各自要包含的模块，并给出业务怎么选的判断依据——本地更省成本、数据不出机器，但隔离、弹性、并发都要自己扛；云端平台把这些包好，代价是数据出域和按量计费。接入方式讲了三种：HTTP，把 Agent 当本机服务，业务应用下发任务、通过 SSE 或流式拿结果；ACP，业务应用以子进程方式拉起 Agent；SDK，把 Harness 当成代码库嵌进自己的程序。最后落到怎么快速搭：用开源框架自建，或直接用云上的智能体平台。

---

## 正文

镇高红 镇高红

在小说阅读器读本章

去阅读

关注腾讯云开发者，一手技术干货提前解锁👇

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5cVljsZaTerseHo0b30q5ACI8PKQZDgtq7iaRpXwCrV8UnWMvP2gXatJwwmsic6wcF404wPNYIBa0PmibGC70MSZISib2VJoD3JRk/640?wx_fmt=png&from=appmsg)

2026 年，Agent 从「会聊天」走向了「能干活」。但一个真正能干活的 Agent，远不只是一个大模型：模型之外，还需要运行时、工具、技能、上下文、记忆、权限与安全等一整套工程，业界把它称为 Agent Harness。 本文是 Agent 系列文章的第一篇，从架构全景讲起：本地 Agent 和云端 Agent 分别由哪些模块组成，业务该如何在两者之间做选择，以及如何借助开源框架和云上智能体平台，快速做出属于自己的 Agent。

## 01

前言

阅读本文章之前，需要你具备一点大语言模型相关的基础知识，尤其是了解 function call（工具调用），如果你没有相关知识，可以阅读我的另一篇文章《 [彻底爆了！一文吃透AIGC、Agent、MCP的概念和关系](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247690930&idx=1&sn=263b511dc0264982953f6c5d784cbaea&scene=21#wechat_redirect) 》。距离写这篇文章已经过去了快一年半的时间了，这段时间里 Agent 已经发生了翻天覆地的变化。

2026 年 1 月 30 日，OpenClaw 发布，此后一路爆火。2026 年 3 月 9 日，WorkBuddy 对外正式发布，标志着进入到全民 Agent 办公的时代。Agent 不再是像“元宝“、“豆包”、“千问”们一样聊聊天，回答问题，而是个人智能助理。

那么将来，如果所有的工作都是 Agent 完成了，我们（人）应该做什么？下面是我的个人答案。但是回答这个问题之前，我们先看看其他行业——工业里面的一个理论，一个机器只能生产出比自己精度更低的机器。那精度最高的机器（工业母机）怎么来，还是靠人手工打造。

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6W37BLhLvIgibA7GPchicdB6icRypBrbCibRXZxpAJkoyfHpPGPibQWv8TiaS8fCOYjEZ8CNKVqiaYnxicrsWjrYSFHLb3Row8XncTGeA/640?wx_fmt=png&from=appmsg)

我理解 Agent 将来也是一样的，所有行业和业务都会做自己行业的垂直 Agent，不可能所有业务都从头开始开发，那么必然会出现开发 Agent 的 Agent。而顶层 Agent （比如既能写代码也能看病的机器人）还是需要人来开发。那么问题来了——既然顶层 Agent 还是要靠人来开发，那我们这些人，到底该站在哪一层？

答案，藏在一个更根本的问题里：Agent 到底是怎么被搭起来的？只有先看清它的骨架，你才知道自己该往哪里发力。所以，我计划用一系列文章，把 Agent 的原理一块块拆开。

## 02

典型的 Agent 架构

本文主要先讲解 Agent 主流架构，目前 Agent 可以分成两类，本地 Agent 和 云上 Agent。

**2.1 本地 Agent**

本地 Agent 的核心功能是代替使用者操作用户机器完成用户需求。

以 WorkBuddy、Codex、Claude Code 这类通用本地 Agent 为例，核心模块包含大模型接入层、Agent 运行时、工具（MCP）、技能（Skills）、上下文 Context 工程、记忆工程、知识库、存储、网络检索、工作空间管理、权限与安全。这些就是我们常说的 Agent Harness 工程。

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6OkHhpPsRteEb3ZoIQqWXO3VIcliaEMWFMEBJ8PkiaM1y4moRjrcY3esDF3YfHGJmyxJShGvqKFGqQNqSUuhHH9Cm2JEcrd4vGA/640?wx_fmt=png&from=appmsg)

**2.1.1 LLM 大模型 —— Agent 的大脑**

大模型主要负责想，不负责做。它理解你的意图、做推理和决策、生成文字或代码，还要判断下一步该调用哪个工具、传什么参数。 **模型只是 Agent 的一个零件，不是 Agent 的全部** 。 很多人误以为 Agent = 大模型，其实模型只相当于大脑——它没有手脚，光有它什么也干不成，必须靠下面这些模块配合。

早期的大模型百花齐放，但是各家的协议都是五花八门，协议之间的兼容性很差，开发过程中在各个大模型之间切换很麻烦，导致 Agent 必须要独立出来一个大模型接入层，用一套统一的协议适配所有的大模型协议。但是现在这种情况改善了很多了，各个大模型厂商基本都会提供兼容 OpenAI / Anthropic 的协议，所以现在的基本上接入层只需要适配这两种协议基本上可以接入大部分模型。

**2.1.2 Agent 运行时 —— Agent 的中枢**

这是 Agent 的「操作系统」，负责把上面的大脑和下面的手脚串起来。Agent 运行时的一个经典流程是 **ReAct 范式** ，它执行一个如下图所示的循环：

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5PPHGjrETR2w2F7eWYcwYEnInduHPSQR2NpagothoPly2mgpgILJ4vXiawHsyYkwicElE5SpvUZU4UTVo19rTeMibQT5ibOFoJOc4/640?wx_fmt=png&from=appmsg)
- **规划** ：把「帮我做一个数据看板」这种大任务，拆成「读数据 → 清洗 → 画图 → 排版」一系列小步骤。
- **反思** ：执行完检查「结果对不对？不对就换种方式重来」。这是 Agent 区别于一次性问答的核心。

ReAct 这套流程本质是单 Agent 的循环，单靠它已经能覆盖大部分常见业务场景。但对于更复杂的场景——比如需要多角色分工、任务有条理地流转——就要轮到多 Agent 系统了，其中就包括子 Agent 委派、工作流编排等一系列方法。这些内容展开来，足够再写一篇新文章。

**2.1.3 能力层——Agent 的手脚**

#### MCP

**MCP（Model Context Protocol）** 是一套标准化的工具接口协议，类比 **USB 接口** ：以前每个设备要一根专用线，现在统一成 USB 插口，插什么都能用。Agent 不用为每个外部系统单独适配，按 MCP 标准接一个工具就能调用。

现在很多 Agent 产品里，MCP 都被归入「连接器」这一类——「连接器」，顾名思义，就是用来连接外部系统的那一层。

#### 技能（Skills）

工具是 **单一动作** （比如「执行一条命令」），技能是 **一套完整流程** （比如「如何做一份合格的 PPT」）。

类比：工具是一把螺丝刀，技能是一张 **装配图纸 + 说明书** 。Agent 遇到某类任务直接按技能指引走，输出质量更稳定、可复用、可沉淀。装的越多，Agent 越「专业」。

曾经我认为 Skills 会完全替代 MCP，但是后面发现这个观点不对。MCP 和 Skills 的应用场景不一样，有些场景甚至还需要相互配合工作。

**2.1.4 上下文层——记忆**

#### Context 工程

大模型的输入输出都有一个上下文 Token 的限制。目前我们的主要关注点还是在输入限制上。模型输入上下文经过好几代的发展，从以前的 K → 几百 K → 千 K几十。现今主流大模型基本都支持到了百万上下文（1024 K）。

在以往大模型只是用来聊天的时代，并没有人关注这个上下文大小。而 Agent 会处理长程任务，我们需要把所有的历史消息和数据都喂给模型，模型才能给我们更好的答案。但是历史记录越来越多就会超过输入上下文。最开始我们只是用简单的滑动窗口方法，只保留最近若干轮对话的数据。但是这样会丢失很多重要信息，效果不好。后来慢慢有了上下文压缩的概念，通过工程的手段来保证喂给模型的上下文必须 **精心挑选和压缩的。**

而怎么压缩效果更好就是 Context 工程要解决的问题。因为有一个 **反直觉** 的事情——输入标称窗口 ≠ 有效窗口。NVIDIA 的 RULER 测试显示，模型实际能可靠用好的上下文，通常只有标称的 50% – 65%；而且窗口越大，注意力越贵、越容易「迷失在中间」。「迷失在中间」是指上下文中开头和结尾的事情更容易被记住，而中间的内容容易被忽略。

#### 记忆工程

Context 工程只是解决了单个会话的上下文问题。而如果要在多个会话中分享信息，就需要记忆工程实现。

- **短期记忆** ：本次会话内的上下文。
- **长期记忆** ：跨会话记住你的偏好、项目约定、之前做过的决定。

**2.1.5 知识层——外部知识**

知识层是模型获取外界信息的主要方式。模型在被训练出来的那一刻，它内部的知识已经定格在那个时刻之前，无法预知未来的知识，只能通过知识层获取外部信息。常用的就是知识库和网络检索， 它们是一种特殊的工具或者 Skills。

#### 网络检索

让 Agent 上网查实时 / 公开信息，弥补模型「知识有截止日期」的问题。

#### 知识库

Agent 的「专业资料室」，存放企业或个人的专属资料（内部文档、规章制度、产品资料等），通过 **RAG（检索增强）** 让模型引用这些知识，而不是凭记忆瞎编。RAG 的技术实现是一项很深很难的技术，这里不过多阐述。

和网络检索的区别： **知识库是「私有、可信、专属」的，网络检索是「公开、实时、通用」的** 。知识库管「内部专有知识」，网络检索管「外部公开信息」。企业场景下，Agent 该用哪个，决定了答案的可靠性。

**2.1.6 数据层**

#### 存储

Agent 的「硬盘」，持久化保存文件、会话记录、中间产物、数据等，让东西「关掉还能在」。它和「记忆」的区别——记忆是「Agent 记得什么」，存储是「Agent 把哪些东西落盘保存下来」。

#### 工作空间管理

Agent 的「办公桌」，管理项目目录结构、当前工作目录、文件的新建 / 修改 / 删除、版本控制等。类比：整理得井井有条的办公桌。桌面越乱，Agent 越容易干错。

**2.1.7 安全层——权限与安全**

Agent 的「安全护栏」。因为 Agent 会 **真的执行命令、改文件、调外部服务** ，所以必须有约束：

- **命令审批** ：危险操作（删文件、发消息、付款）要你确认后才执行。
- **敏感拦截** ：保护密钥、隐私数据不被外泄。

**2.2 云端 Agent**

云端 Agent 和本地 Agent 的核心区别在于，整个 Agent 的运行时和环境都是在云上，端上一般就是 Web 或小程序形式的端侧入口，端上不需要太复杂的实现。云端 Agent 典型的产品就是轰动一时的 Manus，当时让很多人第一次在一个网页中看到 Agent 操作一台电脑干活。

云端 Agent 核心架构和本地 Agent 有一些少许区别， 云端 Agent 会多出来多租户隔离和沙盒模块。主要是为了给每个用户提供一个相互隔离的环境，避免多用户相互影响。云端 Agent 的架构图如下：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7CVkYsNb33NAxms4lkSCKmHZBvomzlEINcnz2YJMLhQO0N5UPkbgFY6h60XcWibL1Pw463NhJGYnibic3B8rfY5xBG2E7gicQLS8Y/640?wx_fmt=png&from=appmsg)

### 多租户隔离 —— 让不同用户互不干扰

云端 Agent 通常同时服务多个用户或组织。多租户隔离负责划分各自的数据、会话、记忆、文件和访问权限，避免信息串用或泄露；同时限制资源使用，防止某个用户的任务影响其他用户。

### 沙盒（沙箱）—— 给 Agent 一个受控的工作环境

沙箱为任务提供隔离的执行环境，让 Agent 在其中运行代码、操作浏览器、读写文件，并限制其能访问的资源。即使执行出错，也能尽量将影响控制在沙箱内。沙箱通常按任务或会话分配，不一定每个用户固定拥有一个。

## 03

如何选择 Agent 架构

每个业务在做 Agent 的时候，首先遇到的第一个问题就是如何选择架构，用本地 Agent 还是云端 Agent 还是混合架构。

我的核心观点： **业务上看“人在不在场”，安全上看“Agent 拿到了谁的权限”；长期看，本地和云端不是二选一，而是同一个 Agent 的两种运行位置。**

**3.1 业务维度：人在不在场**

- **人在场** ：任务短、交互多，需要边看边调整，比如改代码、整理文件、写文档。适合本地：环境是现成的，用户随时能看、能停、能接管。
- **人不在场** ：任务长、需要无人值守，比如跑几个小时的测试、定时处理数据、响应业务事件。适合云端：不依赖个人电脑一直开着，也便于统一调度和协作。

随着 Agent 能独立工作的时间越来越长，“人不在场”的任务会越来越多，云端的比重也会持续上升。

**3.2 安全维度：权限过大 vs 隔离不足**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6noCuiaKNeZMbjrFvghqxwBHmCYibzH5VibRFlWtU8m2kNyxxWicltE5YKeWg2Xg3w3ulfZsq7LOFsgnicR7v0SicZQnNPs1TvKVeew/640?wx_fmt=png&from=appmsg)

**本地 Agent 最被低估的风险，是它默认拥有用户的完整身份** ：已登录的浏览器、SSH 密钥、云平台命令行凭证、企业内网访问权限。一旦它读到被投毒的网页或文件，攻击者就等于在用你的身份操作。靠用户逐条审批也很难兜住——Anthropic 公开的数据显示，用户对权限请求的批准率约为 93%。

**云端 Agent 反而更容易做到最小权限** ：沙箱从零权限起步，凭证可以不进入沙箱。它的难点在于隔离必须做扎实，普通容器不能当作不可突破的边界。

**3.3 两个维度结合：怎么选**

1. **人在场 + 一般数据** → 本地，配合权限审批和目录范围限制。
2. **人不在场 + 业务系统** → 云端，做好身份授权、沙箱隔离和凭证托管。
3. **人不在场 + 本地机器** → **风险最高，尽量避免。** 确实需要的话，把 Agent 放进本地容器或虚拟机里运行，不要直接跑在主力机上。
4. **数据绝对不能出内网** → 选私有化部署，让模型、运行时和数据都在企业控制范围内。

**3.4 终局不是二选一，而是“会话可以搬家”**

头部产品已经在往这个方向走：

- **Devin CLI** 先在本地终端工作，任务变大后可以把同一个会话交给云端继续跑；
- **Manus** 除了云端网页版，也推出了能操作本机文件和应用的桌面端 Studio；
- **OpenAI 的 dots** 有自己的云电脑，但经授权也能连接、操作用户的笔记本。

趋势上，本地和云端不会是两条路线，而会成为同一个 Agent 的两种运行位置。以后用户不会选“装本地版还是用云端版”，只会关心“这个任务现在在哪儿跑最合适”。

**3.5 对今天的业务：先单一，后混合**

- **个人生产力工具** ：先做本地，体验最好、启动最快。
- **企业业务系统** ：先做云端（或私有云），统一管理、授权和审计。
- **混合架构** ：等确实出现“既要操作本机、又要后台长跑”的需求再做。一开始就上混合，会把大量精力耗在状态同步、权限委派和断线恢复上。

**3.6 两个常见误区**

- **“选本地是为了数据安全”** ：如果调用的是云端模型，文件内容照样会上传。本地运行时不能保证数据不出端，要看完整的数据流。
- **“选云端显得更产品化”** ：很多团队低估了云端的隐性成本——沙箱、多租户隔离、资源调度、任务恢复，每一项都是硬骨头。

## 04

如何快速开发 Agent

先说一个事实，很多业务场景可能把自己的业务封装成一个或多个 skills、然后配置一套提示词就可以作为 WorkBuddy 中的一个专家，就已经能完成自己的业务流程了。但是一方面——哪个业务愿意作为别人的附属品呢？另一方面——WorkBuddy 作为通用 Agent ，其在界面的渲染上没有办法支撑到所有业务，比如我们的业务场景是 3D 生成 Agent，生成出来的 3D 模型无法在 WorkBuddy 中直观渲染看效果，所以就必须要单独开发专业的业务定制 Agent。不过先把业务做成 WorkBuddy 专家其实是前期做业务流程验证的一个很快速的路线。

Agent 发展到现在，业务如果想从头开始原生开发 Agent 基本上是不现实的事情了，因为上面提到的 Agent Harness 工程中的每一个模块，单独拎出来都是一块难啃的硬骨头。想要快速开发 Agent，必须站在前人的肩膀上——用开源框架或者云上的平台。

**4.1 开源框架**

先说说开源框架，其实也分好几层。

- 第一层： **LLM 应用开发 / 编排框架，** 比如LangChain、LangGraph、pi-agent-core 等。这一类较早期的开源框架，主要解决了 Agent 运行时的问题，如果基于这些框架开发，其实还是需要自己做很多其他 Harness 模块的事情。
- 第二层： **Agent SDK** ，比如 deep agents（LangGraph同团队）、pi-coding-agent（pi-agent-core 同团队）、OpenAI Agents SDK、Claude Agent SDK、Google ADK 等。这一层自带相当一部分 Harness 能力，但是要接入必须还是只能通过代码嵌入的方式。
- 第三层： **开源 Agent 产品** ，比如 OpenClaw（基于 pi-agent-core）、OpenHands、Codex、Octop（腾讯云最近开源的 Agent 产品、基于 deep agents，据说是 workbuddy 内核，但是目前没有明确证据）、DeepSeek Harness 等。这类产品是既可以开箱即用、也可以作为 SDK 或者服务直接接入的 Harness 项目。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5uiaAiboIDN2tnq9nFIiajn3BRwfGq4cciaMgy0ibzn370wafzibWenf78RibIIy7frEib7XgcuE6FtNDCO68VhzKCkdCzS8yfgpuXCeA/640?wx_fmt=png&from=appmsg)

总体上看，业务如果想快速完成产品，选择第三层的 Harness 完整框架直接接入是最好的选择。那我们应该如何接入，怎么把业务代码和 Agent 框架代码联合起来。我分成本地 Agent 和云上 Agent 两种形态来说。

**4.1.1 本地 Agent 接入开源框架**

#### HTTP 接入：把 Agent 当成本机上的一个服务

#### Harness 在本机以服务方式运行，业务应用（桌面端、浏览器插件、本地脚本）通过 HTTP 下发任务，再通过 SSE 或 WebSocket 接收流式结果。

- **优点** ：与编程语言无关；Agent 和业务应用是两个进程，互不影响，可以各自升级。
- **注意** ：服务只监听 127.0.0.1，并开启 Token 鉴权，防止本机其他程序或网页随意调用；默认账号密码一定要改。
- **例子** ：Octop 启动后提供 Web 控制台，以及 HTTP / SSE / WebSocket API 接口。
- **缺点** ：必须占用一个本地端口，并且容易被其他程序恶意攻击爆破后直接调用，获取到核心数据。

目前 Octop、OpenHands、OpenClaw 都支持 HTTP 方式接入，DeepSeek Harness 有社区做的 dsh-web-service，但是 Codex 目前没有 HTTP 接入方式。

#### ACP 接入：业务应用以子进程方式拉起 Agent

ACP 的全称是 **Agent Client Protocol（智能体客户端协议）** ，由代码编辑器 Zed 在 2025 年发起，随后 JetBrains 等厂商陆续加入。它要解决的是「客户端怎么和 Agent 对话」的问题。

业务应用作为 ACP **客户端** ，以子进程方式启动 Agent，双方通过标准输入输出传递 JSON-RPC 消息。客户端负责界面展示和审批，还可以向 Agent 提供文件读写、终端等能力。

- **优点** ：不占端口，Agent 的生命周期跟着应用走；协议标准化， **实现一次客户端，就能切换不同的 Agent** 。
- **例子** ： `octop acp --agent main` 可以把 Octop 变成 ACP Agent；Zed、JetBrains 等编辑器已经支持 ACP。
- **缺点：**
- 输出流容易被污染：所有消息共用一条标准输出，日志误写、子进程输出、并发写入都会导致消息错乱；
	- 存在队头阻塞：单一管道按序传输，大消息会阻塞取消、审批等关键消息，多会话之间也会互相影响，处理不当还可能死锁；
	- 一个进程只服务一个客户端：Agent 是客户端拉起的子进程，无法被多个应用共用，也不能后台长跑；
	- 调试不直观：无法像 HTTP 那样用 curl 直接调试，问题排查依赖日志。

目前，OpenClaw、OpenHands、OpenCode 等开源 Agent 已原生支持作为 ACP Agent 被调用，Octop、DeepSeek Harness 也自带 ACP 服务；Codex CLI 则需要借助官方适配器 codex-acp 接入。需要注意的是，各家对 ACP 的实现程度不一，例如 DeepSeek Harness 的 ACP 服务主要面向程序自动化调用，不包含计划、终端等编辑器交互能力。Octop 提供的ACP 能力还比较基础 **。** Codex 的 ACP 支持上目前是最完善的。

#### SDK 接入：把 Harness 当成代码库嵌入

在业务代码里直接引入 Harness 的 SDK，创建 Agent，把业务函数注册成工具，在业务流程中调用。

- **优点** ：集成最深，调试方便，延迟最低。
- **例子** ：octop-harness（Python 库）、Codex SDK（TypeScript，用来控制本地的 Codex）、OpenHands SDK。
- **缺点：** 受限于编程语言；和框架版本强耦合，升级成本高；Agent 出问题可能连累业务进程。除非特殊情况，一般不推荐直接用 sdk 方式接入
![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7laskrmYqYymKwLrAC2YVjibkxadMiaFzictMpG37sYXCaJEgTbhTARjMUzbxCGC2VV3KATv9DfObhQAvplW7UTgW6JRKr9Qeickc/640?wx_fmt=png&from=appmsg)

**4.1.2 云端 Agent 接入开源框架**

云端 Agent 如果用开源框架，基本都是建议直接部署 HTTP 形式。Harness 打包成镜像，部署成独立的云端服务。前面用 API 网关做鉴权、限流和租户路由，每个会话分配隔离的沙箱。业务后端调用 API 创建任务，短任务用 SSE 推送进度，长任务用 Webhook 回调结果。前端（网页、小程序）只和业务后端通信，不直接连接 Agent 服务。

- **优点** ：Agent 和业务彼此隔离，可以独立扩缩容；多个业务能共用一套 Agent 服务。
- **例子** ：OpenHands 的 agent server 对外提供 REST / WebSocket 接口，执行环境默认是 Docker 沙箱。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5Dp6Kz7F956Vibia3bafMYcTuaseribDDpYBdtu9e3mS6tQ5Xg8poflicDjibuqzIPkdibXXcxjKV8ibqJpRZojNJYdLVGYBR6nhaxFQ/640?wx_fmt=png&from=appmsg)

**4.2 云上智能体开发平台**

如果没有特殊需求，开发云端 Agent 最快捷的方式是直接使用云上的智能体开发平台。如今，国内的扣子、阿里云百炼、腾讯云智能体开发平台，与海外的 OpenAI Agents API、Claude Managed Agents 一样，都提供了托管的 Harness：平台负责部署运行时、沙箱、会话与记忆管理，开发者只需配置业务提示词、工具和 Skills，再通过 API 调用即可。相比海外产品，国内平台通常支持多家模型、提供私有化部署，并能直接发布到小程序、企业微信、飞书等渠道。

但是也会付出一些代价：

- **数据要上云** ：业务数据会经过平台厂商的服务器，有合规要求的业务需要提前评估，或者选择支持私有化部署的平台；
- **内核改不了** ：Agent 循环、上下文策略、沙箱行为都由平台决定，遇到特殊需求只能等平台支持；
- **按量计费** ：上手成本低，但调用量大了以后，长期成本可能高于自己部署开源 Harness。

## 05

总结

回顾全文，可以归纳为三句话。

**第一，Agent = 大模型 + Harness。** 模型负责思考，Harness 负责把思考变成行动：运行时驱动循环，工具和技能提供手脚，上下文和记忆决定 Agent 知道什么，权限与安全划定它能做什么。同一个模型，配上不同的 Harness，能力可能天差地别。

**第二，本地还是云端，看「人在不在场」，看「权限归谁」。** 人在场、需要随时交互的任务适合本地，人不在场、需要长时间运行的任务适合云端；本地要防权限过大，云端要防隔离不足。长期来看，两者会成为同一个 Agent 的两种运行位置。

**第三，开发 Agent 要站在前人的肩膀上。** 业务验证阶段，可以先把能力封装成 Skills，作为通用 Agent 的专家快速跑通流程；进入产品阶段，再基于完整的开源 Harness 接入——本地用 HTTP 或 ACP，云端用 HTTP 服务化部署；如果没有特殊需求，直接使用云上智能体平台是最快的路径。

回到前言的问题：既然顶层 Agent 还要靠人来打造，我们应该站在哪一层？Harness 正在成为 Agent 时代的「工业母机」，由少数团队打造并开放出来；而大多数人和业务的价值，在于把自己行业的经验沉淀成 Skills、工具和知识，定义 Agent 该做什么、做到什么标准、哪些环节必须由人把关。模型和 Harness 会越来越强，而懂业务、会判断的人，才决定了一个垂直 Agent 的上限。

接下来的文章，我会继续深入 Agent 的各个模块，比如运行时与多 Agent 协作、Context 工程与记忆、MCP 与 Skills 的配合方式等，把这张架构图一块块拆开讲透。

\-End-

原创作者｜镇高红

感谢你读到这里，不如关注一下？👇

![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95UnhD9f7ia4T3ufXM1liaxxffiaEy41n0icohEC2qDS05icapaN4iaTVfsClibPRmqOjNW6q33PZicAVoSOg/640?wx_fmt=png&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=4)

扫码领取腾讯云开发者专属服务器代金券！

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4nU3obq4B4URKhzJMmibw1uR1ZehOtyeel5hYevARgDqdKxqXvtzclLhu7g28g6PBib8M2uaQegic6MrCdBic0SdHh4XUQODQkmKk/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=16) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe979Bb4KNoEWxibDp8V9LPhyjmg15G7AJUBPjic4zgPw1IDPaOHDQqDNbBsWOSBqtgpeC2dvoO9EdZBQ/640?wx_fmt=other&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=7) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95pIHzoPYoZUNPtqXgYG2leyAEPyBgtFj1bicKH2q8vBHl26kibm7XraVgicePtlYEiat23Y5uV7lcAIA/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=11)

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过