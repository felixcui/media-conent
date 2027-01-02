# 从一个 Agent 到一支 AI 团队 - 如何管理多Agent

一个 Agent 干活，终端就够用。开两个，还能在标签页之间来回切。开到五个，麻烦就来了：两个 Agent 在同一个目录里改同一个文件，谁把谁的改动覆盖了说不清；三个任务同时跑，哪个在等你批权限、哪个卡住了，只能一个个窗口点进去看；晚上合上电脑，第二天发现任务停在半路。同时，在一个团队里，还要解决人与 Agent、Agent 与 Agent 之间的组织协作问题。

当同时开几个 Agent 变成常态，稀缺的就不再是模型会不会干活，而是人的注意力和协调能力。瓶颈正在从 Agent 的执行能力，转移到人能不能把多个 Agent 组织起来。

这些麻烦其实分两层。

第一层是**一个人怎么同时使唤好几个 Agent**：要能并行，要互相隔离，要在一个地方看进度、批权限、审改动，最好出了门还能接管。这是"个人工作台"要解决的问题。

第二层是**一群人和一群 Agent 怎么一起干活**：任务归谁、谁能用哪个 Agent、结果谁来验收、一个人调好的经验怎么变成全队的东西。这是"AI 团队管理"要解决的问题。

本文是基于公开资料整理，没有全部长期深度使用，功能以官网为准。

## 两层问题，各要什么

个人工作台要解决四件事：**并发**（好几个会话同时跑）、**隔离**（各干各的目录和分支）、**收口**（一个界面看清谁在干嘛、谁需要你、改了什么）、**接管**（合上电脑能继续跑，手机上能回一句话）。

团队管理要解决另外四件：**组织**（Agent 有名字有分工，能出现在看板上，会评论会报阻塞）、**权限**（谁能用哪个 Agent）、**流程**（任务怎么排队、状态怎么流转、谁按下最后那个"完成"）、**沉淀**（好用的指令和技能，怎么变成全队的资产）。

下面一个一个说。

## 一、个人多智能体工作台

### Mira：给 Agent 配一个"派活的"

Mira 的定位是"多人一起指挥 Claude Code、Codex 的智能体工作台"，一个人用也完全没问题。

它有两种用法。一种是自己开会话、直接指挥智能体，也就是多会话模式：每个会话一个助手，并排跑，一个在干活，另一个可以去查资料。另一种是说一件事，交给助手去做——Bot 模式。空间里自带一个叫 Mira Bot 的协调助手，它自己不干活，知道每个助手的职责和手上的活，把你的请求交给合适的助手；每件活开一个自己的会话，在某个工作区里跑，做完了结果回到你提问的地方，进度随时可以问它。要你拍板的，进「待你过目」，点决策卡就能定。助手之间不私下传话，消息、会话、事项和文件都在空间里，一个做完，下一个接着看。

![图1](imgs/01-mira.jpg)

> <span style="font-size: 14px; color: rgb(133, 133, 133);">Mira 的 Mira Bot 界面：中间是它接活的地方，右边是「所有助手事项」（图源：Mira 官网）</span>

几个核心特点：

- **不套壳**：原生运行 11 个原版智能体（Claude Code、Codex、Antigravity、OpenCode、Kimi Code 等），不套通用外壳；助手的额度来源可以选平台额度，也可以选自带订阅或 API key
- **不只写代码**：可以免配 API Key 直查 35 个平台的实时数据；说清流程，几分钟做出一个空间应用，空间里每个人从侧边栏打开就用；同事可以进同一个会话、同一个频道一起干，在文档里划一句批注就能交给 Agent 改
- **数据在本地**：聊天和会话、文档都是自己磁盘上的普通文件，带走、删除都由你说了算；桌面端支持 Mac、Windows、Linux，电脑、手机、平板多端同步

**它在这 5 个里覆盖面最宽。** 它是唯一把实时数据查询、空间应用和团队协作都装进同一个工作台的：调研、数据、做小应用、多人协作都往里装。代价是功能铺得很开，要学的东西也多。如果你只想在终端里多开几个 coding agent，它给的东西有点多；如果你想把一天里各种零碎的活都交给 Agent，它准备得最全。

### Orca：把 git worktree 做成主界面的 Agent IDE

Orca 对自己的定义是：一个开源桌面 IDE，让 Claude Code、Codex、Gemini CLI 等 coding agent 并排跑在各自隔离的 git worktree 里。它把这类工具叫 ADE，和传统 IDE 区分开。核心承诺很朴素：**一个任务，一个 git worktree，一个分支，一个 Agent。**

![图2](imgs/02-orca.png)

> <span style="font-size: 14px; color: rgb(133, 133, 133);">Orca 桌面端：左边是项目和 worktree 列表，中间是 Agent 对话与终端，右边是文件树（图源：Orca 官网）</span>

每个任务有自己的 worktree 和分支，Agent 在各自目录里跑。这样就不用 stash、不用来回切分支，也不会丢上下文。界面是侧栏列出 worktree，分屏里放 Agent 终端或对话，再按需要把浏览器、diff、文件摆进同一个窗口。

值得说的几处：

- **对话和终端随时切**（⌘⇧J）：同一段对话可以在 Chat UI 和原始 CLI 之间来回搬，上下文不丢
- **编排**：把一个大任务交给一个 Agent，它自己拆，起 worker agent 在各自的 workspace 里干，结果收回来
- **跑在别处**：本地桌面、SSH 主机、自建的 Remote Orca Server，或者给某个 worktree 单独开一台云 VM。笔记本睡了，Agent 还在跑
- **浏览器**：每个 worktree 可选配一个浏览器标签页，是真实的 Chromium 窗口；点页面上的元素，把它的 HTML、CSS 和裁剪截图发给 Agent
- **Orca Bots**：从它的聊天、Slack、Linear、GitHub 或定时任务接活，用你电脑上已有的 Claude Code / Codex 跑；每个 bot 有自己的名字、记忆和自动化，需要你决定时停在 Orca 里等你；几个 bot 能放进一个群聊房间，给同一个目标，自己分工再带回一个答案
- **支持广**：支持 27 种 Agent（Claude Code、Codex、Cursor CLI、Gemini CLI、Copilot、Grok 等），其他 CLI Agent 也能接；macOS / Windows / Linux 桌面端，iOS 和 Android 有手机端，Agent 需要你时推送，直接在手机上回

它是 MIT 开源；Orca 本身不提供模型，跑的是你自己的订阅或 API key。

**它的根扎在代码仓库里**：素材是分支、diff、PR。不写代码的人要用它，得自己把流程翻译成 issue、分支和 PR。适合每天要审大量 AI 改动、同时开好几个 coding agent 的开发者。

### T3 Code：一个本地服务，加一群瘦客户端

T3 Code 是开源的 coding agent 控制面（control plane）。它的自我定位是：不是又一个 Agent，是给你已有的 Agent 准备的驾驶舱。

![图3](imgs/03-t3code.png)

> <span style="font-size: 14px; color: rgb(133, 133, 133);">T3 Code 界面：左侧是线程列表和各自的分支，标着 Needs input、Approval 这样的状态；中间是线程里的回复和改动（图源：T3 Code GitHub 讨论，界面示意）</span>

它的结构和其他几个都不太一样：在你仓库旁边跑一个小 server，替你启动各家原生的 agent harness（直接对接各家自己的 SDK 或协议，不自己造 agent 循环），把输出统一成一条事件流，再推给桌面、网页、手机客户端。状态存在跑 server 的那台机器的 SQLite 里，客户端只是视图。

这么设计带来几个直接的好处：

- **中途换模型、换 Agent**：输出统一了，就能在一条对话里换模型，或者把任务从 Claude Code 交给 Codex，上下文不丢
- **worktree 内置**：每个线程选"当前检出目录"或"新建 worktree"，分支名从你第一句话生成；同一条消息按住 Shift 点多个模型，会为每个模型分别起一个线程和 worktree，结果摆一起比
- **检查点**：每轮对话周围有隐藏的 Git 引用，可以只回退对话、只回退文件，或者都回退
- **权限四档**：Supervised（改文件、跑命令都请求批准）、Auto-accept edits（自动放行文件修改，命令等动作仍可能问）、Auto（用模型自动审查放行常规动作，有风险才问）、Full access（不弹批准提示）。新线程默认 Full access，可以按线程改
- **子 Agent 和委派**：支持各家原生的子 agent，也能通过 T3 Code 的编排工具把任务委派到同项目的另一个 worktree、本机另一个项目或关联的机器；被委派的 agent 权限不会超过父线程
- **内置浏览器和快照**：右侧面板能开浏览器，可以拾取页面元素、框选区域、录一段操作流程；SnapShots 能把桌面上任意窗口连同文字内容一起附到当前草稿
- **多端**：桌面端、浏览器、iOS / Android，通过局域网、Tailscale 或 T3 Connect 跟跑 server 的机器配对，在手机上批下一步
- **支持面广**：Claude Code、Codex、Cursor、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx、GitHub Copilot，以及任何说 ACP 协议的 Agent

它是 MIT 开源，`npx t3@latest` 可以直接试，不用先装。

**边界也要说清楚**：server 和 Agent 都跑在你这台机器上，电脑睡了活就停，要无人值守得配常开的机器或远程 server。它和 Orca 在能力上重叠不少——worktree、内置浏览器、终端、diff、子 agent 都有——区别在组织方式：T3 Code 围绕线程、权限档位和统一事件流，Orca 围绕 worktree 和分屏的桌面 IDE。它胜在干净、开源、想改就能改，适合喜欢自己掌控工具链的开发者。

## 二、AI 团队管理

个人工作台解决的是"我自己忙得过来"。一旦有第二个人加入，问题就变了：这个 Agent 是谁的？谁能派活给它？它干的活记在哪？出了问题谁验收？下面两个工具，是把 Agent 放进任务系统里，当同事来管。

### Multica：开源的"Agent 同事"工作台

Multica 的定位是"研发团队的 Agent 工作台"：把 Antigravity、Claude Code、Codex 等编码智能体接到同一张共享看板，在自有机器或云端后台跑，每一步由人把关验收。开源，可自托管。

名字有点讲究：Multica 取自 Multiplexed Information and Computing Agent，致敬 60 年代的 Multics 操作系统——分时复用让多个用户共享一台机器；Multica 想的是让多个人和多个 Agent 共享同一个工作空间。

![图4](imgs/04-multica.png)

> <span style="font-size: 14px; color: rgb(133, 133, 133);">Multica 的 issue 看板：Backlog、In Progress、In Review、Done 分列（图源：人人都是产品经理）</span>

它的核心动作就一个：**像给同事派活一样，把 issue 指派给 Agent。** Agent 是一份可复用的配置——名字、指令、模型、技能、访问权限和 runtime，会像成员一样出现在看板上；被指派后自己接手，边做边汇报，卡住了主动说，做完交回来给你审。

围绕这个动作，它补了几层：

- **任务全生命周期**：入队、领取、开始、完成/失败，实时进度经 WebSocket 推出来；每次运行有执行日志，工具调用、命令、报错都带时间戳，可以回放；运行中可以直接回复插话，消息进入当前这次运行，不用等下一轮
- **人来验收**：Agent 默认把活干到「审核中」就停，「完成」留给人（或 GitHub 集成在关联 PR 合并后自动完成）
- **小队（Squads）**：由一名 Agent 队长带领若干 Agent 或人类成员。任务派给小队，先唤醒队长，由它读上下文、点名分派，不是每个成员都各入队一次；也可以设成成员之间直接交接，但有兜底——同两名成员来回 3 轮，或 24 小时内交接 20 次，就交回队长
- **技能复用**：解决过的问题沉淀成 Skill，可以挂给多个 Agent 复用
- **统一运行时**：本机装 daemon，自动检测已安装的 12 款 AI 编程工具（Claude Code、Codex、Cursor、Copilot、Gemini、Kimi、Kiro CLI、OpenCode、OpenClaw、Hermes、Pi、Antigravity）并各注册成一个 runtime；一个面板看在线/离线状态、用量图表和活动热力图
- **自动巡航和收件箱**：Autopilot 按时间表或外部事件触发 Agent，也可以手动跑一次；收件箱只在 Agent 需要你拍板时提醒，不是每一步都来烦你
- **聊天集成**：把 Agent 接进 Slack、飞书/Lark、钉钉、企业微信、Telegram、微信（微信目前只接扫码连接的私聊），在私聊或群里 @ 它，或者用 /issue 直接建任务
- **Git 与部署**：GitHub、GitLab、Gitea、Forgejo（含自建实例）；Docker Compose、单个二进制或 Kubernetes 自托管；多工作区按团队隔离；Agent 的访问权限可以设成仅自己、全工作区或指定人

**它的底子是一套开源基础设施。** issue 驱动，自托管友好，Agent 不算成员席位。前提是你团队愿意把活放进 issue 看板里，否则它的很多设计用不上。

### Paperclip：给 Agent 一张组织架构图

Paperclip 的定位是给 AI Agent 团队用的开源、自托管控制面（control plane）。它有一句很直观的类比：如果 OpenClaw 是员工，Paperclip 就是公司；它管的是业务目标，不是 PR。它是一个 Node.js 服务加 React 界面，MIT 许可证，整套东西围绕组织、任务、预算和治理转。

它和 Multica 都是开源、可自托管的团队工作台，区别在重心：Multica 是"issue 看板 + Agent 同事"，Paperclip 是"一张组织架构图 + 一套公司制度"。人和 Agent 在同一张图里，每只 Agent 有角色、头衔、汇报线、权限和预算；一套部署还能跑多个组织（公司），数据和权限互相隔离。

![图5](imgs/05-paperclip.png)

> <span style="font-size: 14px; color: rgb(133, 133, 133);">Paperclip 的任务详情：左侧是 Issues、Routines、Goals、Workspaces 和 Agent 列表，中间是任务说明和对话，右侧是负责人、评审人、审批人、阻塞关系等属性（图源：Paperclip 官方仓库）</span>

几处核心设计：

- **自带 Agent**：能接 Claude Code、Codex、Gemini CLI、Cursor、OpenCode、Hermes、OpenClaw、Pi、Kimi Code、Grok Build 等，也能用 Process 或 HTTP 适配器接自己的脚本和 Agent；"只要能收到心跳，就能入职"
- **心跳和任务**：Agent 被指派的任务、后续消息或定时心跳唤醒，委派顺着组织架构上下流动。每个任务是一张工单，有负责人、状态和线程，能挂阻塞依赖、文档、附件、评审人和审批人；同一任务只允许一个负责人认领，靠执行锁防止两个运行抢活；任务挂在项目、目标和公司目标下，Agent 能拿到目标上下文
- **预算与治理**：公司、Agent、项目三级预算，花到 80% 提醒、100% 暂停（按已记录的花费算，跑到一半的任务可能略超）；人类角色分 Owner、Admin、Operator、Viewer，成员授权、私有项目和私有任务可以单独设；招聘新 Agent 默认要审批，任何 Agent 随时可以被暂停、改派、终止；46 个连接器和 MCP 服务按动作设成放行 / 先问 / 关闭，新出现的动作先隔离；配置有版本、可回滚，操作留审计记录
- **流程与沉淀**：Routines 按 cron、Webhook 或 API 触发建任务、唤醒 Agent；Skill Studio 管组织级技能，能用保存的输入测试，有版本历史和回滚；验收时可以直接看 diff、截图和测试结果
- **隔离与部署**：任务可选配隔离的 git worktree 和分支，沙箱也能扩展到云端；`npx paperclipai@latest onboard --yes` 一条命令起本地实例（自带内嵌 Postgres），也能接自己的 PostgreSQL、用 Docker Compose 部署；团队接入前要切到认证模式，区分本机信任模式和团队认证模式；界面是响应式 Web UI，能装成网页应用，目前没有原生桌面和手机 App

模型用的是你自己的订阅或 API key，Paperclip 自己不下场跑模型循环。

**它的视角是老板。** 它替你把一支 Agent 队伍排成岗位、发给额度、设好审批线，再记录每一步是谁决定的。适合想让 Agent 以岗位形式进入组织、并且要预算硬上限和审批闸门的团队；代价是概念多，第一次配要花点时间，也不适合只想让两三个 Agent 干活的个人。

## 三、怎么选

| 工具            | 一句话定位                       | 最核心的机制                       | 适合谁                               |
| ------------- | --------------------------- | ---------------------------- | --------------------------------- |
| **Mira**      | 一个人（或小团队）的 Agent 工作台        | 协调 Bot 派活 + 多会话并行            | 不只写代码，想把调研、数据、小应用都交给 Agent 的人     |
| **Orca**      | 并行 coding agent 的 Agent IDE | 一个任务一个 worktree + 远程和手机接管    | 同时跑多个 coding agent、要审大量 diff 的开发者 |
| **T3 Code**   | coding agent 的开源控制面         | 本地 server + 统一事件流 + 多端       | 想要干净、可改、多端接管的开发者                  |
| **Multica**   | 开源的多智能体团队工作台                | issue 看板 + Agent 同事 + 小队和运行时 | 小团队想把 Agent 纳入 issue 流程，最好能自托管    |
| **Paperclip** | 开源、自托管的 Agent 团队控制面         | 组织架构 + 心跳工单 + 预算硬上限 + 审批治理   | 想让 Agent 按岗位进组织、要预算和审批闸门的团队       |

按场景挑，会更快一点：

- 一个人，只写代码 → 先试 **T3 Code**（轻、开源），不够用再上 **Orca**（功能全，但重）
- 一个人，不只写代码 → **Mira**
- 两三个人的小团队，从 issue 开始把 Agent 当同事 → **Multica**
- 想把 Agent 按岗位、汇报线和预算管起来 → **Paperclip**
- 现在只开一两个 Agent → 终端够用，等协调成了瓶颈再说

把这 5 个放一起看，有几件事是共识：

**都不做模型。** 它们只做调度、隔离、审查、协作和治理。Orca、T3 Code、Paperclip 跑的是你自己的订阅或 API key；Multica 支持自带 LLM 提供商；Mira 除了自带账号，也提供平台额度和协作空间。

**隔离各有做法。** Orca 和 T3 Code 都是每个任务或线程一个 git worktree；Paperclip 的任务可选配隔离的 worktree 和分支；Mira 按空间和工作区隔离。

**人都留着最后一道闸门。** Mira 的「待你过目」和决策卡，T3 Code 的权限档位和「需要你回复」，Multica 的「待审核」和验收，Paperclip 的评审 / 审批阶段、招聘审批和工具动作审批，说法不同，意思一样：Agent 可以干到九成九，最后那步由人点。

**好经验要变成资产。** Multica 和 Paperclip 都把 Skill 做成了可共享、可复用的东西，Paperclip 还有 Skill Studio，能测试、留版本、回滚。提示词是消耗品，技能才是资产。

最后说句实在的：这些工具不是让你跑得更快，而是让你管得过来。一两个 Agent 的时候，终端就是最好的工作台；当你的时间开始花在盯窗口、切窗口、收拾残局上，说明该考虑它们了。选哪一个，看你卡在哪一层——一个人忙不过来，还是团队没规矩。

---

感谢你读到这里。如果这篇文章对你有帮助，方便的话点个赞、转发或收藏，就是对我最大的支持。
