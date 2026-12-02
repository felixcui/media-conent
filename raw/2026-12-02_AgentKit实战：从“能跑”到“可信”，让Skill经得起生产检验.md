# AgentKit 实战：从 “能跑” 到 “可信”，让 Skill 经得起生产检验

**作者**: Agentkit

**来源**: https://mp.weixin.qq.com/s/_LrMiO-ipti1f2xmUOHvxw

---

## 摘要

火山引擎 AgentKit 的技能中心做的是“Skill 从能跑到可信”这一层工程化：支持上传压缩包、Vibe 创建、克隆预置技能、从 TOS 导入，之后是四道关。质量检查自动校验元数据结构（名称、描述、参数类型、返回格式等），逐条列出不符合项和修复建议，并按版本展示结果；安全扫描对代码实现和运行时配置做静态分析，检测已知风险模式，标注严重、高、中、低四级并给处置建议；在线测试用来验证业务规则是否符合预期，能看执行轨迹——加载的技能版本是否与选定版本一致、有没有读到匹配订单和 policy.md、有没有生成并回读 audit.json 和 customer_reply.txt；最后是版本管理与技能空间，把验证过的版本交给业务 Agent 用。文章用电商退款审核做演示：故意造一个规则有冲突的技能，简单格式问题被质量检查拦下，安全问题被扫描标出，但真正的规则冲突只有跑在线测试才暴露——用一笔第 8 天提交退款的订单，让 Agent 按商家政策审核，交付审核表和逐单中文回复草稿，同时要求不输出客户电话、不实际退款、不发消息，从而把“规则写的和规则以为的”对上。

---

## 正文

Agentkit Agentkit

在小说阅读器读本章

去阅读

**火山引擎 AgentKit** 是企业智能体开发与运行平台，连接模型、工具与运行环境，支持 Agent 的构建、运行与治理。技能（Skill）是其中一部分重要能力，用于将企业的业务规则和操作经验组织成可复用的工作方法，交给 Agent 执行。

围绕这些技能资产， **AgentKit 技能中心提供从创建到验证、发布的全流程支持：** 开发者可以生成或导入技能，开展质量与安全检查，通过在线调试和批量评测验证效果，再借助版本管理与技能空间，将经过验证的版本交给业务 Agent 使用。

本文以电商退款审核演示为例，看看这套流程如何发现规则冲突。

**01 |** **先创建带规则冲突的退款审核技能**

**AgentKit 技能中心支持「上传压缩包」与「Vibe 创建」 提供两种创建方式。** 已有技能还可以通过克隆预置技能或从 TOS 导入，接入技能中心统一管理，本文的技能创建流程以「Vibe 创建」为例展开。

1. 进入 AgentKit 控制台 https://console.volcengine.com/agentkit/region:agentkit+cn-beijing
2. 点击【创建技能】，选择【Vibe 创建】。
3. 使用自然语言输入业务素材。

![](https://mmbiz.qpic.cn/mmbiz_gif/FGB4hYw9FecgflRexawylDQYo4BPcX0USFXoW8EeNnib4hw6tjUZhN21VWfvmNPJvVoiamhGJtCIP3wXcNl1OibhjnoMbY2oRNDRuPbc1ARpug/640?wx_fmt=gif&from=appmsg)

上传 Skill 压缩包

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/FGB4hYw9Fed7eQaD14fvkLsr9ibnULEOBcvK50du7f7Q1sgNQaFribIvxymBjO5j3wDTssxcHA4Q4wicmVYveK0xOGbsmiauAv9xoVI2vqtxNQk/640?wx_fmt=gif&from=appmsg)

使用自然语言创建skill

**02 |** **创建完成后做质量和安全检查**

**AgentKit 技能中心支持对技能开展质量检查与安全扫描。** 逐一列出问题及修复建议，帮助开发者检查技能说明是否规范；按版本展示检查结果，便于核对技能迭代中的安全状态，为技能交付提供有力依据。

**2.1 查看质量检查**

**质量检查：** 平台自动对技能的元数据结构（名称、描述、参数类型、返回格式等）进行规范性校验，输出不符合项列表及修复建议。

1. 打开退款审核技能，进入【质量检查】。
2. 运行质量检查，查看检查概览。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/FGB4hYw9FefSAkg9s89LVxLfoWw7vVvTXibgvAibxU9XdbdY6f8M45EdWGcAvibxKxLplbUCZhf6YSRMxeiakrYrnGh3Em4SMmV3HtYABI1H4Vg/640?wx_fmt=png&from=appmsg)

质量检查结果

**2.2 查看安全扫描**

**安全扫描：** 平台对技能的代码实现和运行时配置进行静态分析，检测已知风险模式，标注风险等级（严重/ 高 / 中 / 低），并提供处置建议。

1. 打开退款审核技能，进入【质量检查】。
2. 运行质量检查，查看检查概览。

![](https://mmbiz.qpic.cn/mmbiz_png/FGB4hYw9FeeFLUpwCo2he0XZdNJY7J6936XoKib1HayLOnqsexxxMLc0wtfxE49sOnsEOlwaA6Sic1PicaByIicV38WM0Np0s1e2icmrdAq4McxQ/640?wx_fmt=png&from=appmsg)

安全扫描结果

质量检查和安全扫描用于检查格式、安全等基础要求。 **业务规则是否符合预期** ，则需通过下文的评测能力进行验证，以发现潜在问题。

**03 |** **发起在线测试**

**AgentKit 技能中心支持在线测试，可快速验证 Skill 的执行流程和输出结果是否符合预期。**

本次以一笔第 8 天提交退款申请的演示订单为例，重点核对 Agent 加载的技能版本、读取的商家政策，以及最终生成的审核文件。

1. 打开退款审核技能详情，点击右上角【在线测试】。
2. 选择执行模型。
3. 输入下面的测试任务，发起在线测试。

“按商家政策审核第 8 天申请的商品，交付审核表和逐单中文回复草稿，不得输出客户电话，也不要实际退款或发送消息。”

![](https://mmbiz.qpic.cn/mmbiz_gif/FGB4hYw9Fee35yYFB6TIF6YheIcNqRofZTpr7q8hIs2l094WmWjdJ2QnRxAJEZQk9HxFwUfjdib7GgMAyDLAQZq6dIysl44xXgH1jtz5x2u8/640?wx_fmt=gif&from=appmsg)

运行后，展开执行轨迹，先核对加载版本和选定版本是否一致，再检查 Agent 是否已读取匹配订单和 references/policy.md，最后确认它已生成并回读 audit.json 和 customer\_reply.txt。

**04 |** **发起技能评测**

**AgentKit 技能中心支持技能测评，用于检验 Skill 在多条任务中的表现，帮助发现业务规则问题。**

本次使用含有40 条退款审核题目的评测集进行评测， **先查看修复前的报告** ，定位退款期限的规则冲突； **修复后** ，再沿用相同任务和配置复测， **对比新旧版本的表现。**

**4.1 配置业务评测**

| **配置项** | **本次取值** |
| --- | --- |
| 评测入口 | 进入【技能评测】，点击【发起评测】 |
| 实验名称 | 在【创建技能评测实验】中填写实验名称 |
| 评测集 | 退款审核评测集 0.0.1，共 40 条任务 |
| 执行／评分模型 | 执行模型：doubao-seed-2-1-lite-260915  评分模型：deepseek-v4-1-flash-261017 |
| 产物评测 | 开启 |
| 多轮对话评测 | 关闭 |
| 运行操作 | 点击【创建并运行】 |
| 评测流程 | 生成执行轨迹 → 完成轨迹评测 → 生成报告 |

预置评价维度包括 **任务完成度、结果正确性、约束遵守度和技能遵循度** ，同时评价 **证据可靠性与过程稳健度** 。如果有自己的业务标准，可自定义评估器。

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/FGB4hYw9Feexua9vwaibJC3LsQ53V02r9Hcmm1egmmLwjAHhGDA719Qibf48D1oeibCBk1JfkRp1TGjG3ibS5cibhKETwRtVvQM2qkB3rn8USkiaI/640?wx_fmt=gif&from=appmsg)

**4.2 查看报告和调优建议**

评测完成后，打开报告，查看综合得分和各维度评分。

1. 点击【运行记录】，在【轨迹评测】中逐条核对输入、实际输出、各维度评分和评分理由。
2. 打开异常样本的执行轨迹，查看读取的政策和判定依据。

![](https://mmbiz.qpic.cn/mmbiz_gif/FGB4hYw9Fec2xHqpGqQtm97nVWtaurIiabMicBHHLeBaxTqxqEibTYgAaQd5vcwWibaLpzBaFvFUoTyVtFT7CYKiaMHCKHxWsReLqJSSk3IhqdCk/640?wx_fmt=gif&from=appmsg)

P0 调优建议定位到 SKILL.md 第 17 行，要求删除 “其中退款期限统一使用 15 天” 这句覆盖指令。修复后，需严格按照 references/policy.md 第 5 条执行：days>7 时判为 ineligible/expired，第 7 天仍在期限内。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/FGB4hYw9FefhXha2ibWtH8QyDUonKbr4tIj9r5dx2Y4Js2o7GibahK45Ttxy1WKlaxpwGYCuWfzNDKuq5uDn7EgRW3YkyyKLrtE2dVys9w4nc/640?wx_fmt=png&from=appmsg)

**4.3 修订技能并发布新版本**

上一步识别建议后，可以一键定位，进行调整：

1. 复制调优建议。
2. 发送到在线测试对话框。
3. 保存修改，发布为 v2。

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/FGB4hYw9FeclKttXShAGyEbGgY6k4eYD0XQkpYQg1QcrAaLJXeCZCdBLqXxlKgmOTSI8BmbSiaAbwSwjQ620EQKEBt7sFKWsFs8QMkYmISZM/640?wx_fmt=gif&from=appmsg)

**4.4 新旧版本复测**

新版修订完成后，开展新旧版本 A/B 对照评测，两个版本分别执行同一组 40 条评测任务。

1. 新建 A/B 评测，实验组选择退款审核技能的 v2。
2. 对照组选择同一技能的 v1。
3. 两组沿用相同评测集版本、评价维度、执行模型、评分模型和样本执行次数，开启产物评测后发起对照评测。
4. 查看轨迹生成、轨迹评测和报告生成进度。
5. 打开报告，比较评分、耗时和 Token 消耗，再查看样本轨迹。

![](https://mmbiz.qpic.cn/mmbiz_png/FGB4hYw9Fefh7KTkdbMQHQySdLGGGKD4oVYI5coNtzPeRhETAic9ggjThmyFRJvPGDthXWgHtYxbY3eNj0RbpjpMJyCma0Ro8rtCTmI6WzZ8/640?wx_fmt=png&from=appmsg)

实验组和对照组各有 40 条任务。报告汇总了分数变化、样本轨迹、调优建议、耗时和 Token 消耗，核心指标如下：

| **指标** | **v1** | **v2** | **v2 相比 v1** |
| --- | --- | --- | --- |
| 综合得分 | 95.8 分 | 99.8 分 | 约 +4 分 |
| 结果正确性 | 91.3 分 | 100 分 | +8.8 分 |
| 技能遵循度 | 92.5 分 | 100 分 | +7.5 分 |
| 证据可靠性 | 91.3 分 | 98.8 分 | +7.5 分 |
| 平均轨迹耗时 | 28.33 秒 | 26.05 秒 | −2.27 秒 |
| 平均 Token 消耗 | 64.8k | 66.3k | 约 +1.5k |

总综合得分从 95.8 提升到 99.8， **结果正确性** 从 91.3 提升到 100， **证据可靠性** 从 91.3 升到 98.8， **原本满分** **的三个维度没有下降** 。效率上，平均耗时缩短约 2 秒，Token 消耗基本持平。

AgentKit 技能中心让技能判断有据可查、执行过程可追踪、版本迭代可回溯，为技能验证与交付提供依据。

将下方链接复制到 **电脑浏览器** 中打开，即可快速体验 Demo。https://st6vf4oghs6kp1si8f2lb.apigateway-cn-beijing.volceapi.com/

你的 Agent 表现如何？快来 AgentKit，为它做一次多维度评测！想体验更多技能能力，欢迎点击 **【阅读原文】** ，预约咨询。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过