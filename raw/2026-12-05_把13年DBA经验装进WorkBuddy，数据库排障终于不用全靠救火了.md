# 把13年DBA经验装进WorkBuddy，数据库排障终于不用全靠救火了

**作者**: 腾讯云数据库

**来源**: https://mp.weixin.qq.com/s/RngIgRxz4CqK8i4gCNs4dQ

---

## 摘要

腾讯云数据库专家智能体接进了 WorkBuddy，不用去控制台建实例，搜“TencentDB Agent”就能直接对话。用法是把三件事说清楚：哪个实例、什么时间范围、出现什么异常，它就自动采集性能指标、慢日志、会话与连接信息，再逐项核查行锁等待、MDL 等待、死锁和长事务，最后给一份结构化报告——哪些实例异常、诊断依据是什么、建议怎么处理，并按 P0 到 P2 标出优先级。查多台实例时，它先筛出指标异常的再展开。作者把背景写得挺实：告警负责把人叫来，原因还得自己查，监控、慢日志、会话列表依次打开，查到一半还可能碰上“索引我明明建了”这种事；现在变成先让智能体收集证据、完成只读诊断，人拿着报告一起往下看。权限边界划得很清楚：查询状态、查看指标、执行诊断这类只读操作自动完成；涉及配置调整、终止会话这类变更，要先看方案与风险说明，再确认是否执行。报告还能直接转给团队，大家对着同一份证据讨论。

---

## 正文

腾讯云数据库 腾讯云数据库

在小说阅读器读本章

去阅读

关注腾讯云开发者，一手技术干货提前解锁👇

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5cVljsZaTerseHo0b30q5ACI8PKQZDgtq7iaRpXwCrV8UnWMvP2gXatJwwmsic6wcF404wPNYIBa0PmibGC70MSZISib2VJoD3JRk/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5f8yX3ByUcWTe6STImPPEkcKCT2Cu3JOtURS2rH2HDFQO6pd9muxYE20Q2kic2N0IBYmVRXTnu5oYHkX42nEpUPVYkHVo3xibOg/640?wx_fmt=png&from=appmsg)

想象一下：你正准备合上电脑，群里突然弹出一句：

> “数据库有点慢，帮忙看一下？”

好，电脑先别合。

监控、慢日志、会话列表依次打开，排障模式启动。CPU 为什么高？有没有锁等待？哪条 SQL 在拖后腿？查着查着，还可能碰上一句：“索引我明明建了。”

熟悉的配方：问题只有一句，待查项却能列出一屏。

这回，可以先在 WorkBuddy 里找个排障搭子。打开「腾讯云数据库专家」，把实例、时间范围和异常现象交代清楚，让它先收集证据、完成只读诊断，再拿着报告一起往下查。

下面就从打开 WorkBuddy 开始，走三个日常场景：告警来了怎么查、“明明建了索引”的 SQL 为什么慢，以及怎么让诊断结果直接进群。每个案例都按“案例引入 → 操作 → 总结”展开，跟着步骤就能找到对应入口和检查项。

## 01

先在 WorkBuddy 里，把排障搭子请出来

先找到人，再交代事。通过 WorkBuddy 使用「腾讯云数据库专家」，无需先到控制台创建智能体实例，按下面几步就能开始：

1. 打开 WorkBuddy，先到左侧找到「专家·技能·连接器」。
2. 在右上角搜索框中输入 TencentDB Agent，找到专家入口。
3. 单击「腾讯云数据库专家」卡片，开始对话。搭子就位。

![WorkBuddy 中查找腾讯云数据库专家的三步路径](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6Ac0EAwTQFiaCNeoPovFVvQGFhzwDUqbhwyVOOc6wr4ibmtWJmsGjQ0eUvNWVXxnKSCE0IlU551tTeQm99E7vBibOEKs6r6Uu2W0/640?wx_fmt=png&from=appmsg)

WorkBuddy 中查找腾讯云数据库专家的三步路径

4. 接下来，把问题说具体一点。比如，要检查锁等待、死锁和长事务，可以这样问：

```js
分析 cdb-puaw1hkf 近 24 小时是否存在锁等待、死锁或长事务。
```

把示例实例 ID 换成自己的目标实例即可。在对话输入框中，也可以通过「+」选择「腾讯云数据库专家」，再把排查任务发过去。

![在 WorkBuddy 中选择专家并输入排查需求](https://mmbiz.qpic.cn/sz_mmbiz_jpg/ZRhjO8xAWr6VTOfbiavpdrGBElWqia2wvYv4dKb1pqcyuiaEBnacnCficwnhkez6VEt9SxwRPiaibkFIQtYsWV3Y4lRjwLz3jB12iasZsv68Bhjde4/640?wx_fmt=jpeg&from=appmsg)

在 WorkBuddy 中选择专家并输入排查需求

问题发出去了，接下来看看它怎么查、查到了什么。先从这条锁等待检查请求说起。

## 02

三个日常场景，跟着走一遍

**2.1 案例一：告警响了，先把情况摸清楚**

#### 案例引入：群里一句“帮忙看看”，从哪儿看起？

CPU 飙高、锁等待、长事务……告警负责把你叫来，原因还得继续查。监控要看，慢日志要翻，会话也要核对，查完还得给群里的同事一个交代。

本例就沿用刚才那条请求：检查指定实例近 24 小时是否存在锁等待、死锁或长事务。范围明确了，排查也就有了着落。

#### 操作：让专家查证据，你来看结论

请求发出后，先看它做了哪些检查：采集性能指标、慢日志、会话与连接等信息，再逐项核查行锁等待、MDL 等待、死锁和长事务，汇总根因与处置建议。如果查的是某个地域的多台实例，则先筛出指标异常的实例，再展开分析。

查到的信息会整理成一份结构化报告：哪些实例有异常、诊断依据是什么、建议怎么处理，并按 P0–P2 标出处置优先级。看报告时，可以沿着这些证据继续追问。

![锁等待、死锁与长事务的逐项核查过程](https://mmbiz.qpic.cn/mmbiz_jpg/ZRhjO8xAWr4b6FYmr5dkeFd8jHhEXDZB3P5AkTtjCP1KwIWXnYQ4NuDGdhkca0icDsPicSqRNVvnpu8ecYich3ovG0C4FMWe5pCuZdxq0hJeCI/640?wx_fmt=jpeg&from=appmsg)

锁等待、死锁与长事务的逐项核查过程

![诊断结论、处置建议与报告文件](https://mmbiz.qpic.cn/mmbiz_jpg/ZRhjO8xAWr72ANfNsPlicaUTwSS3MXXiaGB73ocibqpeyVFkIRSJyFXPfiax8aV0Jia3tiaLvIfSrTyiaksCmusLedH1v13Ko0C4JxmKcFS1kz9d60/640?wx_fmt=jpeg&from=appmsg)

诊断结论、处置建议与报告文件

#### 总结：提问别只写“慢”，把范围也带上

报告拿到后，可以转给团队，大家对着同一份证据讨论。查询状态、查看指标、执行诊断等只读操作自动完成；涉及配置调整、终止会话等变更时，要先查看方案与风险说明，再确认是否执行。具体边界见案例二。

这个案例的提问方式可以直接复用： **实例或地域范围 + 时间窗口 + 检查项** 。把“帮我看看”补充成一个有范围的任务，后续核查、追问和同步结果都会更清楚。

**2.2 案例二：“索引明明建了”，为什么 SQL 还在全表扫描？**

#### 案例引入：索引“明明建了”，优化器怎么还不买账？

这次的问题更具体：表上“已经有 idx\_platform 索引”，SQL 却依然很慢。第一反应很自然：是不是执行计划没走索引？

先把问号留着。把实例、SQL 和观察到的现象一起交给 Agent，连“索引已经建了”这个前提也一起查。毕竟，“我记得”和“库里有”，中间还隔着一次 SHOW CREATE TABLE。

#### 操作：带上 SQL，让执行计划和表结构说话

##### 开始前：准备控制台实例

这个案例切到腾讯云控制台，方便查看目标实例的诊断与执行过程。首次使用，先完成账号授权和实例创建；已经配好环境的同学，可以直接跳到提问步骤。

**先确认账号与权限**

通过控制台或 IM 群使用前，需要：

- 拥有腾讯云账号，并完成实名认证。
- 已被授予 QcloudDatabaseClawUserFullAccess 或 QcloudDatabaseClawAdminFullAccess CAM 策略。

**再创建实例**

1. 打开数据库 AI 服务控制台，登录自己的腾讯云账号。https://cloud.tencent.com/login?s\_url=https%3A%2F%2Fconsole.cloud.tencent.com%2Ftdai%2Fclaw%2Finstance
2. 在左侧导航栏选择「数据库智能体 > 实例管理」。
3. 找到「创建 TencentDB Agent」，单击进入创建页面。

![创建 TencentDB Agent 实例](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7vzAc9fT26OQVP5Mntu1QKG3VPibibUEibHeVUDndq7fIGTfyic2wajTyfA8EEYPVnN8BZOibNyrMScWNB1DtqUcwPdIM2tuP9a3Ow/640?wx_fmt=png&from=appmsg)

创建 TencentDB Agent 实例

4. 把配置检查一遍，确认后单击「创建服务」。
5. 在弹出的窗口中阅读服务授权信息和安全承诺，单击「同意并创建」。

![确认服务授权与安全承诺](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5u8tL9tm68VVzJfMuj1WsmWuWvuQrqSnSsTPIKRUEicL3CgKj4SniaoJ5jWZ66iaONjpM7LEo9SygzNL3HBFAUCPicI1Z79A2xOfo/640?wx_fmt=png&from=appmsg)

确认服务授权与安全承诺

6. 创建成功后会自动回到实例列表。等状态从「创建中」变成「运行中」，就可以继续了。

##### 第一步：把 SQL 和你的疑问一起贴上来

1. 在腾讯云控制台进入「数据库 AI 服务 > 对话」。
2. 在左侧会话列表中选中目标实例的主会话。
3. 把实例 ID、表名、完整 SQL 和观察到的现象一并贴上来，再说明自己的疑问。这次就问清楚：这条 SQL 为什么没有用上预期的索引？

如果希望直接开始只读分析，可以补上一句：“直接开始只读诊断，无需逐步确认。”这句话只适用于只读诊断，涉及变更的操作仍需按相应流程确认。

![控制台中选中实例并提交 SQL 与现象](https://mmbiz.qpic.cn/mmbiz_jpg/ZRhjO8xAWr6jDpsiaq3oGg6R8M5fwQBvb1cZG9xGibZYCUgW8JMic12LiavJtLadrSLlXzRWPUMiamAhQI26picBaQeyXMiccqUSZqhm4MNEGtXWHQ/640?wx_fmt=jpeg&from=appmsg)

控制台中选中实例并提交 SQL 与现象

##### 第二步：查执行计划，也查“我以为”

把问题发过去后，Agent 会解析实例与地域，接着采集执行计划和表结构。先看它拿到了哪些证据。

![解析实例与地域后启动执行计划诊断](https://mmbiz.qpic.cn/sz_mmbiz_jpg/ZRhjO8xAWr5k5xicWcQwBxibCBiaYYPia2POM3uGnShrTnUlNy4DfCUgbSMnfoAGf3OOLMArFf3cCCAJFrJ8Ubu1hZqK8eV4hScm5OhNia7pxS88/640?wx_fmt=jpeg&from=appmsg)

解析实例与地域后启动执行计划诊断

案例中的执行计划包含以下信息：

```makefile
type          = ALLpossible_keys = NULLkey           = NULL扫描行数      = 960190（约 96 万）
```

type=ALL、key=NULL，执行计划里的全表扫描已经很明确了。接着往下查：预期中的索引，真的在这张表上吗？

建表语句给出了答案：这张表只有 PRIMARY KEY，没有 platform 相关索引。“已经有 idx\_platform”这个前提，与当前表结构并不一致。

优化器：这锅我不背。

![执行计划与表结构的交叉验证结果](https://mmbiz.qpic.cn/mmbiz_jpg/ZRhjO8xAWr4Vplb55AiaDnDcBO0MABNAlfn6H1tnusroXcFQibLXlwateibwdBtq1EDy8MEiaHbK1QehgmkupUpUjdqDDWd2CJjISakDr2eKbPM/640?wx_fmt=jpeg&from=appmsg)

执行计划与表结构的交叉验证结果

接下来就能沿着索引缺失这个方向继续排查、制定方案了。前提查清楚，优化才不会跑偏。

##### 第三步：拿到优化建议，动手前再核实

案例中给出的优化方向是新增 (platform, config\_value) 联合索引，同时附上 EXPLAIN 验证语句。报告还给出了减少约 19 万次回表随机 I/O 的估算；这属于该案例的分析结果，实际效果仍需结合目标 SQL 和执行计划验证。

![联合索引建议、EXPLAIN 验证语句与 DDL 提醒](https://mmbiz.qpic.cn/sz_mmbiz_jpg/ZRhjO8xAWr5iaACcXOibnxVcJ8mrWWfmlibP9Iqpl7XDrFiaFuxia34K8TtnggQAMkdvjElpM0QRicGHp9eGswRL4kGvyg2EXCqhly6Sib2PGj7Htg/640?wx_fmt=jpeg&from=appmsg)

联合索引建议、EXPLAIN 验证语句与 DDL 提醒

准备动手时，先用 SHOW CREATE TABLE 再核实一次当前表结构。新增索引属于 DDL，Agent 提供方案，由用户确认后自行执行。方案可以拿走，执行这一步要自己把关。

#### 总结：“我记得建过”，也值得查一下

这次排查把“表上已有索引”也纳入了核查范围。先分析执行计划，再核对表结构，最后讨论优化方案。排障时，多验证一个前提，能让后面的判断更有依据。

##### 查库和改库，权限要分清

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4wBibxYpNoRbgqsoP1L8EqC78UYeUy2DIm10tkxAvbvSAgjQ0icK4SMiaRvfjRqOFUAos16vlhQS79pdUgepD0zwJrMIDR0nLOds/640?wx_fmt=png&from=appmsg)

记住这个边界就好：只读诊断可以自动开展，涉及数据库变更的操作仍需按相应流程确认。底层权限与审计机制放在文末说明。

**2.3 案例三：少切几次窗口，把诊断和协作搬进群**

#### 案例引入：控制台查完，再回群里解释一遍？

告警来了，去控制台查实例；查到结果，回群里发结论；同事追问一句，再切回去看日志。控制台和群聊之间的来回切换，也是一项排障“体力活”。

这个案例把定时告警分析与企业微信 Channel 接起来：先完成诊断，有风险再推送。收到消息后，团队成员在同一会话中追问、确认后续处置，少一些来回搬运信息的步骤。

本例继续使用案例二中创建的智能体实例，并为它接入企业微信 Channel。飞书、钉钉在 TencentDB Agent 侧的操作步骤相同，区别主要在 IM 平台侧的凭证获取和可见范围配置。

#### 操作：先接机器人，再安排定时检查

##### 开始前：接入企业微信 Channel

先把机器人请进来。实例运行后，可以接入企业微信、飞书或钉钉机器人。这里用企业微信演示，分两步：获取机器人凭证，再到 TencentDB Agent 控制台完成绑定。

**先拿到企业微信机器人凭证**

1. 打开企业微信，在「工作台」中找到「智能机器人」。如果没看到这个入口，先将企业微信升级至最新版本。

![企业微信工作台中的智能机器人入口](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr75pVnYnFJUGcnIhDDdAfW2ECJcQ0nXxQScJ5ZO6a2gcI7aAyS08Nst1XY5Jick8vUSJkXN53yg09rw2cZZ9PHicl7qtckbIoedo/640?wx_fmt=png&from=appmsg)

企业微信工作台中的智能机器人入口

2. 单击「创建机器人」。

![创建企业微信智能机器人](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr52cNc5QqjPyVKljc44DarXGNkz9HWhLrR7HyTYaYK7LZIVaY2wCaat2R8ricDmjVD3q7ia436iaqNn2XtRJY0IOIAopj5icbM4R4U/640?wx_fmt=png&from=appmsg)

创建企业微信智能机器人

3. 设置好头像、名称和简介，选择「API 模式」。在「API 配置」区域，把连接方式设为「使用长连接」。复制页面生成的 Bot ID 和 Secret，妥善保存，下一步绑定时要用。

![配置 API 模式与长连接，获取 Bot ID 和 Secret](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5ZDsHQxjqcw8iar4xSaGxZEMosqAicOPgdFjOYHcjicZFk66zYAQVntI8nXJw0Y0kh0LXQEMknfVJiayJdQOmrichiaa6Kicug4KvmG4/640?wx_fmt=png&from=appmsg)

配置 API 模式与长连接，获取 Bot ID 和 Secret

4. 确认配置后单击「保存」。在「机器人详情」页核对 API 配置、使用模式及可使用权限；需要修改时，单击「编辑」。

![企业微信机器人详情与权限配置](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6fQNnkfSOXcBADVzubRSWgEicq9RVBMiaEJMRNaZHbWKmLzgYLiaLo4RgeSMiaR6xhJWlcvcBqnjq2r9OUDQ9iaAFBsu8IXHH9NVR8/640?wx_fmt=png&from=appmsg)

企业微信机器人详情与权限配置

**再把凭证填回 TencentDB Agent**

1. 登录数据库 AI 服务控制台，进入「数据库智能体 > 实例管理」。https://cloud.tencent.com/login?s\_url=https%3A%2F%2Fconsole.cloud.tencent.com%2Ftdai%2Fclaw%2Finstance
2. 单击目标实例卡片，进入对话页面。
3. 单击右上角工具栏中的「Channel」。
4. 在弹窗中找到「+ 接入 Channel」，单击继续。

![TencentDB Agent 中的 Channel 接入入口](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6GbJibrnFMTDR85d463jRzTrP5efwBRrh33xXmiaz9eLz8lIxayiadVPcvJzWrZp1epk81MJ7t7wzQLh1ViciaDRicICBoljnL4lDTM/640?wx_fmt=png&from=appmsg)

TencentDB Agent 中的 Channel 接入入口

5. 将 IM 类型选为「企业微信」。

![选择企业微信 Channel 类型](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4szVDTHdBtviaDXKNMB6IN7AURAkgnWsLn1OJ35SqvtD61XkNms6ic6UpCGJxia25sZwIOKMDswXDiau8dmQuqYmj0RDt87HnnYMM/640?wx_fmt=png&from=appmsg)

选择企业微信 Channel 类型

6. 将下面几项填好，单击「添加并应用」，完成绑定。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7rK16XurIwahTmoCynuVCnrBK7sHvK2GLk9Ma6aloqv7Nicrdia7Vyrph6aWcYic5ErYJIyfBTAh9OVGo5czDpZJ2q4G9UHn0Jzc/640?wx_fmt=png&from=appmsg)

![填写企业微信 Channel 绑定参数](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5vB6w2TRU3j9kWichd8kAn6KFuuovGXSgYSGTkICiaN2BOlMMMcwTMYus2Hhg4NepfMWmQRG91LEunLmNKhaSrUpp1Pe2uqej5E/640?wx_fmt=png&from=appmsg)

填写企业微信 Channel 绑定参数

绑定完成，就可以在企业微信中 @ 这个机器人，与对应实例对话了。

##### 第一步：给告警检查排个班

1. 登录数据库 AI 服务控制台，进入「数据库智能体 > 对话」。
2. 在页面顶部选好目标实例，再单击右上角的「定时任务」。

![实例对话页面中的定时任务入口](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7mDlcMRIsZUfqyJNLpXeV4HymoecTC8cQGmJus9xrlck8E0DnAR13JscibNR95xTZKqdUyCiasGnPibejeXodCv43ib83Jhlso8Ck/640?wx_fmt=png&from=appmsg)

实例对话页面中的定时任务入口

3. 进入任务列表后，单击「+ 创建任务」，给这次检查安排执行周期。
![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6d07uH1PMPD02AHL1snbVGf2FteHwzias2t2qIGribEgvDCiaJ3iaZnzpIIPquUx9aQeW1efWFVK7bmOKdv3GJd1xJ7VSYILWJC54/640?wx_fmt=png&from=appmsg)
4. 参考下表填好配置，确认后单击「确定」。
![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6KquNndEZCLG2g8W5MA5QeDGUmj4GXrShU3pPibdRXz217Pcv35rkj1geb2AfS4qIgpRgkDhFFibgpN6fU2OMQM7uHDj37VgGHs/640?wx_fmt=png&from=appmsg)

![告警订阅定时任务的参数配置](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7gcqPts1ob6pQVib5P27RGlTvsHORyjStNLvPmEj95M1SfD7mica47iaOMXF3xMlC68qsIpv1Zj8kfOfPNmSU9zx1lHEuTWiaEtM4/640?wx_fmt=png&from=appmsg)

告警订阅定时任务的参数配置

“执行内容”就是交给它的任务说明。下面这份模板可以直接参考，再按需调整地域、数据库类型、告警等级和推送格式：

```markdown
对广州地域所有 MySQL 实例进行告警订阅分析，仅订阅高危告警（DBbrain 的致命告警、可观测平台的 Serious 告警）。分析后按以下格式推送结果：
**【MySQL 告警订阅分析】****报告链接**：[查看完整报告]({{cos链接}})，使用 Markdown 链接格式**分析时间**：**实例范围**：**分析窗口**：**数据源**：显示订阅的告警数据源与告警策略等级**告警概要**：一句话概述告警分布与涉及实例数
无风险跳过推送；如有风险，按以下格式逐条推送：
**{{instance_id}} - {{告警概述}}**> 实例：{{instance_name}}> 分析：一句话简述 {{core_issue}} + {{key_evidence}}> 建议：{{action}}
```

任务创建后默认开启。后续想暂停，用列表中的开关即可；需要调整配置，也可以编辑或删除任务。

![创建成功并开启的告警订阅任务](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5x8icSuTtENgRTyu2EicHP44ULKrn5YFGkuTc40c5qzPkzibicdoxlibBbzrgia6icBmGpaKSEibIvmgia3QbTBeroul1qe2sUyFyxxf6w/640?wx_fmt=png&from=appmsg)

创建成功并开启的告警订阅任务

这里安排的是每 30 分钟执行一次，后续检查和推送按这个周期进行。

##### 第二步：到群里接收诊断结果

到了执行时间，任务会拉取腾讯云可观测平台（Monitor）和数据库智能管家（DBbrain）的告警，开始分析。接下来可以从两个地方看结果：控制台看执行记录，企业微信看推送。

1. 回到「定时任务列表」，单击「展开记录」，看看这次什么时候执行、状态如何，以及推送了哪些内容。

![定时任务的执行记录与内容摘要](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5J4aHF8ibZAapjIj7zmTQ38gUic39yRBt16ez80dYcamdEVoowAO5C5BY5LjpdUicT7G1fJepKG2psmNxMKbIPict2nLN0EfWT9a0/640?wx_fmt=png&from=appmsg)

定时任务的执行记录与内容摘要

2. 打开投递目标对应的企业微信会话，查看机器人推送的分析概要、风险实例、关键证据和处置建议。当前分析窗口内无风险时，跳过推送。

![企业微信群中的告警诊断推送](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr57rMZZkdZ9SjOcuyQgbiabZsbHtH3a7pX2hSX1ia3Dg6R1RgQJYLrzL1cKJNic7pvnWJH2NLsSsr1BZt53EXlD57IVPmpoibiccos0/640?wx_fmt=png&from=appmsg)

企业微信群中的告警诊断推送

3. 想继续往下查，单击消息中的「查看完整报告」，查看执行摘要、告警全景概览和 Top N 深度诊断。

![完整 MySQL 告警订阅分析报告](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6y2ibXcnapUdXoe0Dr3M7cGepHPwYyBLwkiaxXj6OVJnuoLwb81v2vHd4icgrrg9jkvCzW1B28iakSArXUD8ANibFsq0JzRmmCgKYE/640?wx_fmt=png&from=appmsg)

完整 MySQL 告警订阅分析报告

##### 第三步：有疑问，直接在群里追问

报告看完还有疑问？直接在群里 @ 机器人，继续查会话详情、SQL 或执行计划，把判断所需的信息补齐。

确实需要处置时，DBA 可以在同一会话中下达终止会话、SQL 限流等指令。机器人会先生成二次确认卡片，确认后才执行，再把结果回写到群内，并保留审计记录。

#### 总结：让告警带着诊断结果来报到

这个场景把原始告警、诊断证据、处置建议和执行结果放进了同一会话。有风险再推送，有疑问接着问，需要变更再确认。业务人员和 DBA 对着同一份信息沟通，后续进展也能在群里跟上。

## 03

最后，认识一下这位排障搭子：TencentDB Agent

前面忙着查指标、看 SQL、整理报告的“搭子”，背后用的是腾讯云数据库团队打造的 TencentDB Agent。它提供故障诊断、慢 SQL 分析、日常巡检等能力，可通过 WorkBuddy「腾讯云数据库专家」、腾讯云控制台和 IM Channel 等入口使用。

![TencentDB Agent 能力与操作权限总览](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4ibzAzn6bCQ8qvXdnyGZ1gZguWe8Bj7wI3pYG8dIR2owuqZuF88KmLwK0yRXRcyHXIpmRLAeibG56eBsDFJmBSD3viawtkdybLto/640?wx_fmt=png&from=appmsg)

TencentDB Agent 能力与操作权限总览

**3.1 能力与工作方式**

TencentDB Agent 将腾讯云 DBA 团队 13 年运维经验和 10 万级真实工单沉淀为可复用的专家 Skill，按“感知 → 分析 → 决策 → 执行”的流程组织任务。

DBbrain 为诊断提供指标、慢日志和事件等数据；1600+ OpenAPI 覆盖 MySQL、TDSQL-C、Redis、MongoDB、PostgreSQL 等 14 款腾讯云数据库。主要使用场景包括：

- 事前检查：智能巡检、容量预测、版本压测分析。
- 异常处理：故障诊断、慢 SQL 分析、空间分析和处置建议。
- 经验沉淀：将处置经验回流为 Skill 和实例级、客户级、决策链三层记忆，并通过评测持续迭代。

**3.2 部署、权限与审计**

Agent 部署在用户 VPC 内，业务数据不出域，只有脱敏后的推理请求出网。权限与 CAM 对齐，操作受用户授权范围约束。

操作管理采用 L1–L4 四级分权，并结合意图识别、AI 护栏、资源与数据库账号权限、审批确认和审计留痕。只读诊断、需确认的变更以及不代执行的高危操作，边界见案例二。

![TencentDB Agent 产品架构与能力说明](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7e2Y9iaUrnORAOKYpficEINmoshZYJHTsiaaPEZuu55C3JANexOCe30Wh7Oakt5MGicCmibr2uSKxCKvZicYArdayCXEpEbJXtvIGrI/640?wx_fmt=png&from=appmsg)

TencentDB Agent 产品架构与能力说明

**3.3 按场景选择入口**

从临时诊断到团队协作，可按实际需求选择入口，也可以配合使用：

| 入口 | 适合的场景 | 使用方式 | 需要准备什么 |
| --- | --- | --- | --- |
| WorkBuddy「腾讯云数据库专家」 | 临时排查异常，获取可转发的诊断报告 | 在「专家·技能·连接器」中搜索 TencentDB Agent | 无需先创建智能体实例，按第一节打开专家 |
| 腾讯云控制台「数据库 AI 服务」 | 围绕具体实例分析慢 SQL，查看诊断与执行过程 | 进入「数据库 AI 服务 > 对话」 | 完成账号授权和实例创建，见案例二 |
| IM 群（企业微信 / 飞书 / 钉钉） | 接收诊断结果，在群内追问和协作处置 | 在群内 @ TencentDB Agent 机器人 | 完成账号授权、实例创建和 Channel 接入，见案例二、三 |

- WorkBuddy：在「专家·技能·连接器」中搜索 TencentDB Agent，选择「腾讯云数据库专家」。
- 腾讯云控制台：进入数据库 AI 服务 > 对话，选中目标实例。
- IM 群：完成 Channel 接入后，在企业微信、飞书或钉钉群内 @ 机器人。
- 产品文档：查看 TencentDB Agent 产品文档（https://cloud.tencent.com/document/product/1813/130681），了解特性和计费说明。
- 操作指南：查看 TencentDB Agent 详细操作指南（https://cloud.tencent.com/document/product/1813/130537），了解实例创建、对话管理和定时任务等配置。

**3.4 版本与计费**

TencentDB Agent 提供体验版（免费）和企业版（付费）。两个版本的核心功能能力一致，包括实例管理、智能对话、数据库巡检、诊断分析等，差异主要在实例数量、积分额度和技术支持等方面。具体以官网计费概述（https://cloud.tencent.com/document/product/1813/133016）为准。

\-End-

感谢你读到这里，不如关注一下？👇

![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95UnhD9f7ia4T3ufXM1liaxxffiaEy41n0icohEC2qDS05icapaN4iaTVfsClibPRmqOjNW6q33PZicAVoSOg/640?wx_fmt=png&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=4)

扫码领取腾讯云开发者专属服务器代金券！

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4nU3obq4B4URKhzJMmibw1uR1ZehOtyeel5hYevARgDqdKxqXvtzclLhu7g28g6PBib8M2uaQegic6MrCdBic0SdHh4XUQODQkmKk/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=16) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe979Bb4KNoEWxibDp8V9LPhyjmg15G7AJUBPjic4zgPw1IDPaOHDQqDNbBsWOSBqtgpeC2dvoO9EdZBQ/640?wx_fmt=other&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=7) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95pIHzoPYoZUNPtqXgYG2leyAEPyBgtFj1bicKH2q8vBHl26kibm7XraVgicePtlYEiat23Y5uV7lcAIA/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=11)

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过