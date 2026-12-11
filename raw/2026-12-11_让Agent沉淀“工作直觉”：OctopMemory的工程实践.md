# 让Agent沉淀“工作直觉”：Octop Memory的工程实践

**作者**: 陈婴宁

**来源**: https://mp.weixin.qq.com/s/NADispKxgtYcAeC3_nlomQ

---

## 摘要

Octop Memory 把 Agent 长期记忆的问题拆成两件事，并认为主流两种做法都不够：一是手写 Markdown 档案，像 LightClawACE、OpenClaw、Hermes 早期那样把偏好和约定放在 USER.md、MEMORY.md 里整份加载，直白可控，但会话一长、项目一多全靠人工维护；二是全量对话进向量库的纯 RAG，接得快，但几周后就越记越蠢——寒暄、被推翻的草稿和正式拍板混在一起，新旧结论互相打架，召回一堆似是而非的片段污染提示词。它的分法是治理层管“什么配被记住”、检索层管“怎么取出来”。治理层先落原始证据 RawEvent，再经抽取与规则过滤沉淀成可追溯、可替代的权威事实 AtomCard，存储只用标准库加 SQLite/FTS5，零第三方依赖；AtomCard 是唯一事实权威源，记忆树只存 atom_id，旧卡停用时同步解绑，从机制上避免重复写入与口径分裂。检索层默认纯词法加实体字段核验，2 毫秒级、守住专有名词和项目隔离；需要时再开 Embedding 混合召回，但向量索引只覆盖治理后的权威事实，共享同一套实体、时间与准入门槛。最值得注意的是它对迁移用户的处理：保留手写 USER.md/MEMORY.md 的最高优先级，让人写规则和自动沉淀在同一套机制下对齐。

---

## 正文

陈婴宁 陈婴宁

在小说阅读器读本章

去阅读

关注腾讯云开发者，一手技术干货提前解锁👇

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5cVljsZaTerseHo0b30q5ACI8PKQZDgtq7iaRpXwCrV8UnWMvP2gXatJwwmsic6wcF404wPNYIBa0PmibGC70MSZISib2VJoD3JRk/640?wx_fmt=png&from=appmsg)

> 人类最大的优势，是可以把反复验证过的经验沉淀为直觉。对 Agent 来说，能在恰当的时候想起、核对并更新过往经验，才能称得上好的 Agent 记忆。

在构建开源多智能体框架 Octop 的过程中，我们最想解决的问题之一，就是怎么让 Agent 长出这种“工作直觉”：做写作助理时，它能记住“少用套话，多讲具体场景”；做研发搭档时，它能默契延续上次刚拍板的技术选型。

但真正用进长周期协作才发现，最难记的从来不是一句孤立偏好，而是多轮讨论里磨出来的结论。

想象一个研发日常：你和 Agent 讨论了十几轮——你提出兼容约束，它给出方案对比，工具跑完接口检查，最后你拍板：「v2 新接口统一返回 JSON，旧接口保持原样。」三天后新需求进来，你顺口问一句：「旧接口要跟着改吗？当时为什么这么定？」

如果记忆系统只存了一句被压缩失真的「接口统一返回 JSON」，模型就会自信满满地让你去改旧接口，直接埋下线上事故。

行业里解决长期记忆通常有三种常见做法，但各自都有明显边界：

- 模式一：手写 Markdown 档案。 像 LightClawACE、OpenClaw、Hermes 等许多 Agent 的初期记忆模式一样，直接把用户偏好和项目约定维护在 `USER.md` 、 `MEMORY.md` 里，对话时整份加载进上下文。这种方式直白、可控，但会话一长、项目一多，全靠人工维护很快就会写漏写旧。
- 模式二：全量对话进向量库（纯 RAG）。 接入最快，但用不了几周就会“越记越蠢”——寒暄、中途推翻的草稿和正式拍板全混在一起，新旧结论互相打架，检索召回一堆似是而非的片段直接把 Prompt 污染。
- 模式三：全权交给大模型自主调工具读写。 看似最优雅，但不同模型在判断“何时该记、何时该查、要不要回头核对”上能力断层巨大；小模型经常漏查关键约定，强模型频繁调工具又拉高延迟和 Token 成本。

Octop Memory的解法，是把「记忆治理」和「检索引擎」彻底拆开：

- 治理层管“什么配被记住”：所有对话先落原始证据（ `RawEvent` ），再经抽取与规则过滤沉淀为可追溯、可替代的权威事实（ `AtomCard` ），同时平滑兼容传统 Markdown 手写档案。底层核心零第三方依赖（Python 标准库 + SQLite/FTS5，按需扩展 PostgreSQL）。
- 检索层同时支持纯词法与可选 Embedding 语义召回：两者不是二选一，而是分工协作——默认纯词法 + 实体/字段核验零依赖开箱就能跑在 2ms 级，牢牢守住专有名词、项目隔离和精确约束；按需开启 Embedding 混合召回后，向量索引只覆盖经过治理的权威事实，共享同一套实体、时间与准入门槛，用来补齐“换个说法、字面零重合”的口语改写，而不退化成塞满闲聊的黑盒 RAG。

下面我们就顺着那条「新旧接口约定」的完整生命周期，拆解这套架构的四个核心命题：边界怎么画、结论怎么记、召回怎么把误注入压到 0% 并与 Embedding 配合，以及不同能力模型下策略如何动态退让。

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/ZRhjO8xAWr6eYGdJFB09H0TNt3tPNKSmZyEMvuBzXuPQqgRLQice25uQRHvmRqdiavshKY52icgbl0YH9oQm23shvMA5e2aicvCgovqz8yvzfCg/640?wx_fmt=gif&from=appmsg)

## 01

架构定界：为什么先画清“记忆底座”与“宿主策略”？

做长期记忆最容易犯的错，是把“存储治理”和“业务策略”焊死在一个黑盒里。但现实中，个人写作助理和高风控研发搭档、4B 本地小模型和强推理云端模型，对什么时候提炼、要不要人审、需不需要自动预取的诉求完全不同。

因此，我们在架构上先画死了最核心的边界： **Octop Memory 只负责把底层记忆机制做稳、做可审计；具体怎么触发写入、选哪套召回组合，完全交给宿主（Octop、终端编程工具或其他 Agent 框架）按场景编排。**

![](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5CRbZz6VrLvciaDngNOrI8CN0wj1tJZ9Yc8EvmE4SVlgPSwicbQbtYUQelEzKJFHpiaqCdnqfpKqv9hOnicDIcJicPHHl3dlcPIJE0/640?wx_fmt=png&from=appmsg)

在这个骨架里，有三条底线贯穿始终：

1. RawEvent **是证据，不是垃圾桶：模型提炼出的结论绝不替代原始对话，被候选、原子事实或情节引用的原话会受到清理保护，随时可供溯源核对。哪怕在带图片的多模态对话里，索引层也只提取纯文本配文建索引、剥离图片序列化占位符，同时完整保留 L0 原始证据供按路径回读。**
2. **AtomCard 是唯一事实权威源：记忆树只负责组织视图，树叶仅存** `atom_id` ，查询时 JOIN 权威事实卡，旧卡停用时同步解绑树叶，从机制上避免重复写入与口径分裂。
3. 平滑兼容传统 Markdown 手写模式：针对从 **LightClawACE、OpenClaw、Hermes** 等初期记忆模式迁移过来、或习惯直接手改 `USER.md` / `MEMORY.md` 的用户，系统保留手写文件的最高优先级，让“人写规则”和“自动沉淀记忆”在同一套机制下对齐，而不是二选一。

## 02

写入与治理：一条「接口约定」，如何活着进库而不被扭曲？

回到开头那个场景：团队刚拍板「v2 新接口用 JSON，旧接口保持原样」。围绕这条信息怎么进门、怎么过审与变更、以及怎么和团队手写的规范和平共处，我们把它拆成了三道关：

**2.1 第一关：进门先分流——主动锁结论、被动留原话，顺手分类零开销**

![](https://mmbiz.qpic.cn/mmbiz_gif/ZRhjO8xAWr7fGDrvKeaxI3JxBqSH5qOlIDEmRtksn9Qx93SnFicZcReTrJJXBibAgNpQqwje0Bnib4eSE9grvcXsoDwGFLbufJtxmEfwoFSURs/640?wx_fmt=gif&from=appmsg)

信息进入记忆库分两条独立路径： **被动留存（ `capture_turn` ）** 和 **主动保存（ `memory_save` ）** 。

如果手动保存全部默认存为普通 `Fact` ，写作偏好、架构决策和待办任务就会混在一起；而如果在入口额外挂一个小模型做四分类，又会给每次保存平白增加一次 LLM 延迟和失败点。

Octop Memory 采用 **调用方顺手分类** ：在 `memory_save` 工具 schema 里直接暴露 `kind = Fact | Preference | Decision | Task` ，让当前正在对话的主模型在发起工具调用的同一步顺手选出类别。不新增模型调用、不改表结构、不触发历史回填，同时保留完整的用户来源证据与事务保障。

在复杂研发场景下，两条路径正好打配合：Agent 用 `memory_save(kind="Decision")` 当场锁定生效结论，宿主同时用 `capture_turn` 静默留存整段讨论原话（宿主还可以通过 `keep_rules` / `skip_rules` 自定义后台提炼“该留什么、跳过什么”），兼顾“即时生效”与“日后有据可查”。

**2.2 第二关：过审与变更——规则挡住大部分噪音，规范变了绝不原地覆写**

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/ZRhjO8xAWr75Fw8UouP6C4ZukAibupSRHDoxoHsFMQqL6fkT1ic0dwUZGSzePQ6Jo8McoPzAKicO6ZZA2roeY76HQ7L8EZot7NNzASmfy6AYrM/640?wx_fmt=gif&from=appmsg)

后台从 `RawEvent` 分批增量提炼出 `Candidate` 后，怎么决定哪些能晋升为正式 `AtomCard` ？如果每条候选都再调一次大模型“审稿”，成本和延迟会随会话量线性爆炸。

我们的策略是 **确定性规则管道先行（只降级、不擅自替补）** ，第一条命中终态即短路，把昂贵的模型判断与人工注意力严格收敛在“实体歧义”“可疑引用”和“真实冲突”这几类高价值节点上：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4yCcibsMcNI3mXibHaz23Mv41NWo2Re51LeicIRC6DKmibNVdumYBpcG5zgZWfV30mgqHGrK1DIGt1ae4FN22MrGbd3vOeXZcnB8Q/640?wx_fmt=png&from=appmsg)

这条链路里守着三个克制的工程原则：

- 可疑引用与冲突不静默处决：如果模型疑似编造了一个 L0 查不到的事件 ID，规则会挂入 `needs_review` 暴露给人工核查；遇到结构化标记的运行期错误来源（ `payload.octop_runtime_error = true` ）则直接过滤，避免靠脆弱关键词误伤正常排障讨论；遇到互斥冲突时绝不擅自顶掉旧卡，而是挂起为 `conflict` 等待仲裁。
- 提取器无持久化副作用：后台按批（默认 100 条事件 / 20,000 估算字符）调用模型，只要有一个批次失败，整轮候选与增量游标（ `extracted_ids/v1/<session>` ）一律不提交、原子回滚，彻底避免“游标往前走了、记忆却丢了一半”的幽灵状态。
- 规则真的变了，只追加停用、绝不原地覆写：假如一个月后团队决定「旧接口也统一改返回 JSON」，最省事的 SQL 是直接 `UPDATE` 改掉旧卡。但我们明确禁止原地覆写——无论人工审批采纳冲突、手动纠偏还是高置信手写档案对账，一律采用 **追加新卡 + 软停用旧卡** （写入 `superseded_by` 与 `deprecated_at` ，同步解绑旧树叶），并与 `Journal` 决策日志包在同一个事务里提交，演进链路完整可回溯。

**2.3 第三关：跟手写档案对齐——兼容传统 Markdown，高优生效但不卡对话**

很多从 LightClawACE、OpenClaw、Hermes 沿用下来的工作流，习惯把核心约定直接写在 `USER.md` / `MEMORY.md` 里。当用户亲手修改了这些文件，如果系统之前自动提炼的旧记忆不退位，就会在召回里和手写规范唱反调；但如果把语义核对塞进同步 `save()` 路径，前台对话又会被卡死。

我们用 **异步对账 + 极严门槛 + 快照去重** 解了这个结：

- save() 只发一个非阻塞通知，由宿主后台 worker 批量异步调用 `review_new_memory` 与当前手写文件核对；
- 只有高置信、同主体同范围互斥、且模型能给出 **完整真实原文引用** 的结论，才允许把冲突旧卡软停用并生成待审替换候选；拿不准的一律标记 `uncertain` ，绝不武断删记忆；
- 召回层按 **当前会话实际加载的 Markdown 快照** 做去重，既不重复注入，也不把新版文件偷偷塞进正在进行的旧会话造成上下文撕裂。

## 03

召回设计：把误注入压到 0%，再让词法与 Embedding 分工配合

治理守住了入库质量，而召回链路决定了三天后 Agent 面对「旧接口改不改？当时为什么这么定？」时到底带回什么上下文。在默认词法检索底座上，我们围绕精准度、项目隔离与零误注入设计了三层机制：

**3.1 硬切分自动预取与主动溯源：宁可零召回，也不拿原话凑数**

![](https://mmbiz.qpic.cn/sz_mmbiz_gif/ZRhjO8xAWr4kEy5WHkhOveuWR2NfqmWsabl2T8P3thsNDiaB2asUyKyruhde3PFkeJs1OwC11GicWkcXmR1ux9X8Z6qicD52rZPsyzFKI3w6vo/640?wx_fmt=gif&from=appmsg)

如果在 `AtomCard` 没命中时让自动预取回退去拉 `RawEvent` 或页面摘要凑数，普通闲聊和未定稿草稿就会频繁混进 Prompt。

我们在自动注入入口 `recall_for_prompt` 上做了硬切分： **被动预取默认只读经过治理的 `AtomCard` （含可选的向量 Atom 命中），没有匹配就诚实返回空。** 而 `RawEvent` 原话、实体汇总页和宿主文件全部留给 **主动检索工具（ `memory_search` / `memory_get` ）** ——当用户追问「当时为什么这么定？」时，Agent 再主动穿透回看原始讨论证据。

同时，针对词法检索里“撞上一个高频词就把整条无关记忆放进来”的问题，我们增加了可选的词法覆盖率准入底线（ `min_token_coverage` ，默认关闭、按需开启），并严格在实体名额、近似重复抑制和 raw 回退判断之前执行过滤，不让低质候选挤占名额。

**3.2 实体归属消歧与双路并取：兼顾跨主体关联与项目隔离**

单一路径检索天然存在两难：

- 只按实体名过滤，会漏掉“关于 Hermes 项目的验收签字，但记录在成员叶青名下”的跨主体事实；
- 只做全库检索，不同项目里的同名字段（如回滚方案、签字人、日志保留期）就会互相串台。

为此，我们在写入和召回两端同时收紧： **写入端** 仅在同类型实体唯一匹配（正式名或已确认别名）时自动归属，歧义或自造别名一律转人审； **召回端** 改为 **实体内 + 全库主题双路并取** 并用 RRF 融合排序，跨主体命中必须强校验正文或引文明确指向目标实体，遇到歧义实体名时自动召回主动留空。

对比单路词法基线，仅这一层就将 PostgreSQL 的 Hit@5 从 **19.2% 提升至 88.5%** ，同时将 SQLite 跨项目串扰从 **5/22 降至 0/22** 。

**3.3 主体词保全、近义短语索引与字段级证据核验**

为了进一步解决长尾换说法漏召回和高重合误注入，我们在零额外模型调用的前提下叠加了三项克制的检索约束：

- 完整保留复合主体词：在千级记忆（1,171-Atom）干扰规模下，如果查询扩展把已识别的复合项目名拆成短词碎片，共享碎片的无关记录容易把正确事实挤出 Top-K；完整保留已识别主体词后，目标事实在千级规模下仍能稳定排在首位；
- 抽取器顺手产近义检索短语：从 `Extractor v2.5` 起（当前 `v2.6` ），在原有的那次提炼调用里顺手为每条候选生成最多 3 个近义检索短语写入词法索引。短语严格只助检索、无权替实体挂靠或提供答案值，纠偏更新时自动作废，注入 Prompt 的永远是原始事实；
- 高频字段级证据核验：针对“问负责人电话却召回同项目签字人”这类词法重合高但答非所问的负例，对联系电话、邮箱、附件大小上限、日志/备份保留期、周报/月报格式等典型字段核验断言中是否确实包含对应类型的具体值与适用范围——不满足即果断弃权，宁空勿错。

### 消融对比数据与正在建设的公开 Eval

> **测试说明** ：以下数据可直接通过仓库脚本 `python -m evals.recall.entity_cases` 复现。我们用一套固定的模拟题库（19 条核心事实 + 干扰记忆，分别构造 115 条和 1,171 条两种规模，含 26 道可答题与 6 道无答案题），在 SQLite 和真实 PostgreSQL 16 上做了同口径对比；延迟为关闭内存结果缓存后，本机单线程连续执行 512 次真实数据库召回的实测值。

#### 表 1：三层召回机制消融对比（SQLite & PostgreSQL 双后端，零向量纯词法）

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr44MUSh3iaubrPXVG1yCGCNqicefO5Ddn9icXyWy7JCEzLqVdgM7UUkZxmmuUkluvgVfiaQOoibSiau8bzKRleeibZAu8svWrziaPWz97A/640?wx_fmt=png&from=appmsg)

在规模放大 10 倍的 **1,171-Atom 干扰回放** 中，阶段三在 SQLite 与 PostgreSQL 上均实现 **26/26（100%）首条命中** ；在独立的 13 题通用 SQLite 套件上保持 **Precision 0.808、MRR 0.846** 。

#### 表 2：512 次无缓存召回延迟实测（对比 200ms 总预算 / 50ms Atom 上限）

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr72OaRkRLicNHYtLJe25ficFtudEKGFsIrJBFNckox46nic3LJjwsAn0N4BjYxIoKzYwNSKlArmw1iabAbUfGmdfVE37Tq1oDxwFVA/640?wx_fmt=png&from=appmsg)

精度大幅跃升的同时，延迟几乎没有代价——双后端 P50 稳在 **2.1ms** ，PostgreSQL 的 P95 甚至从 **4.80ms 降至 3.66ms** 。

不过我们自己也很清醒： **这套 115 / 1,171-Atom 回归集只是一把“防退化的工程游标卡尺”，远不能拿来当记忆系统的终局成绩单。** 所以我们正在同步建设面向社区的 **公开记忆评测体系（Public Eval）** ——一边对接 HaluMem-Medium 等公开长对话基准做强/弱模型横向对照，一边把真实业务里踩出的脱敏 Bad Case（大跨度口语改写、同实体跨主题强干扰、多轮动态冲突）持续沉淀为公开测试集，让后续每一轮词法与向量升级都能公开接受检验。

### 词法 + Embedding 怎么分工配合，才不会退化成黑盒 RAG？

上面三层机制构成了纯词法底座的上限，但从检索技术本身看， **纯词法和 Embedding 解决的是两类完全不同的问题，记忆系统需要两者配合** ：

- 词法 + 实体/字段层擅长精确匹配与硬约束：比如机器名 `quartz-17` 、端口号 `8088` 、项目别名、数值与保留期限；它零外部依赖、单次只需约 2ms，而且天然容易做可解释的准入控制；
- Embedding 语义层擅长跨表述的意近匹配：当记忆里存的是「发票报销必须提交纸质原件」，用户问的却是「差旅费用凭证能用电子版吗？」，或者存的是「客户会议尽量排在午饭之后」，用户问「上午方便约客户吗？」——这种字面几乎零重合的口语改写，词法再怎么优化也接不住，必须靠语义向量补位。我们在下文提到的 HaluMem-Medium 164 题开放长对话实测里也亲眼印证了这一点：纯词法下，事实卡存的是 `"I was born on 1996-08-02"` ，提问 `"What is Martin Mark's birth date?"` 因为 `"born on"` 与 `"birth date"` 字面不重合直接空召回；面对大跨度泛化提问时，高频主体词还会淹没语义意图，导致云端模型虽守住了低幻觉（15.2%），但保守漏答（Omission）高达 48.2%。

为什么我们坚持先打牢治理和词法底座，再把 Embedding 叠加进来？ **因为如果底层的事实治理没做好（旧结论不退位、实体归属混乱、没有宁空勿错的准入门槛），直接上向量只会把噪音以更高的相似度灌进 Prompt。**

所以在设计 Embedding 混合召回时，我们用三道护栏把它和“全量对话进向量库的黑盒 RAG”彻底拉开差距：

1. SQL 永远是唯一真相源，向量只是可选索引投影：Embedding 只索引经过治理的权威 `AtomCard` ，不碰原始闲聊；写入在 SQL 事务提交之后触发，并支持按表扫描断点补齐（切换模型或维度时按模型与版本隔离集合，不维护第二套失控的事实库）；
2. 向量命中走同一套“验身 + 约束 + 门槛”：召回时先拿断言指纹回查 SQL 里的实时 `AtomCard` ，确保已停用或被纠偏的旧记忆绝不借尸还魂；同时强制叠加实体范围、时间范围过滤与余弦相似度底线，不达标照样拦下；
3. 有界超时降级，不拖死主链路：Embedding 服务冷启动或网络抖动时，受控的向量线程池自动超时让位，让 2ms 级的词法命中照常返回（主动搜索则可单独配置更宽裕的向量预算）。

目前这套可配置的 Embedding 混合召回（支持 OpenAI 兼容模型与本地持久化 Chroma，并已验证 `sqlite-vec` / `pgvector` 原生近邻能力）已在开发分支跑通双后端的中文语义改写验证——“上午方便约客户吗”“差旅费用凭证能用电子版吗”这类零字面重合问法在 SQLite/PG 上均能命中 Top-5，无关无答案题保持 0 误注入。结合公开 Eval 完成不同模型的相似度阈值校准后，就会作为默认关闭、按需开启的标准能力正式合入主线。

## 04

策略退让：不同模型，该配完全不同的记忆方式

不同模型在推理余量、工具调用自觉性和抗噪能力上差异巨大，这也决定了记忆策略不能写死在库里。我们在公开长对话评测基准 **HaluMem-Medium** （单用户即含 65 场会话、2,806 条消息、164 道题）上跑出的一组 **本地小模型 vs 云端大模型对照实测** ，直观印证了这一点。

为什么我们既测本地超小模型，又上云端大模型？因为真实业务里这两端都会遇到：前台对话大家舍得用云端大模型，但后台高频提炼和隐私敏感的本地 Agent 往往跑在轻量小模型上；而且先拿超小模型当“下限照妖镜”，剥掉强模型的推理余量，最能看清记忆架构本身的底线。

在 **同一套无向量纯词法、默认保守治理** 配置下，两档模型跑出了截然不同的反应：

- 本地超小模型（ **`qwen3:4b` 提炼/裁判 + `gemma:2b` 作答，早期 v1.0.5 前 46 场 / 119 题）：像个容易紧张的新人——靠严格准入守住了** `Memory Boundary` **92.9%（26/28）** ，但一旦召回上下文不够全，2B 回答端很容易顺嘴编造，总幻觉率高达 **46.2%** ；长会话提炼也频繁触发输出截断，需要评测侧额外拆批重试和加 JSON 约束。
- 云端大模型（ **`hy4-flash` ，v1.0.7 全量 65 场 / 164 题）：像个克制严谨的搭档——** **总幻觉率直降三分之二至 15.2%（25/164）** ， `Memory Boundary` 稳在 **84.6%（33/39，0 漏答）** ，39 道冲突题里仅出现 2 次幻觉；没看到确凿依据宁可保守拒答（ `Omission 48.2%` ，正好指向前文说的开放改写需靠可选 Embedding 补齐）。更有意思的是，规则管道在 65 场对话里精准拦下了 **34 次新旧冲突** ——但也因为默认策略坚持“遇冲突挂起待人审、绝不擅自覆盖旧事实”，在无人值守的自动评测里没人去点“采纳”，这 34 条更新全停在了待审队列里。

（注：这组数据仍是纯词法无向量 + 冲突人工挂起下的基线快照， **后续叠加可选 Embedding 混合召回并跑透全量 20 位用户后，我们会单独发布完整的公开 Eval 评测报告** 。）

同一套记忆引擎，换一个模型、换一个无人值守还是人工把关的场景，最优策略就会完全分叉。正因为此，我们把不同模型适配成了三个截然不同的协作方式：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6hDNgETXntglMTV2D73uNXbicuCZnAqDmJibh39jHh3v2PR6SeJOR36SbYB6ZR1PUeqlpt3icdyfZ9IkOBMrqgia0leibnjAQTotTo/640?wx_fmt=png&from=appmsg)

### 一：端侧 / 轻量小模型（如 4B–8B 本地隐私助理）——“替它托底，帮它做减法”

小模型自己很难稳定判断“什么时候该主动调工具翻旧账”，经常聊着聊着就忘了查；同时它的上下文抗噪能力弱，只要往 Prompt 里多塞两条无关闲聊，幻觉率就会瞬间拉高。

**适配策略** ：系统主动站在台前“替它托底”——开启 **被动预取** ，但准入必须极严（只注经治理的 `AtomCard` 、宁空勿错）；后台提炼尽量靠确定性规则把低价值、重复与冲突先拦在门外，绝不把复杂的跨轮状态裁决硬压给小模型。

### 二：主力中/大模型做高风控研发搭档 ——“双路留证，冲突停在人审台”

回到开篇那条「v2 新接口用 JSON，旧接口保持原样」的团队约定。研发协作最怕的不是漏记一条闲聊，而是模型擅自把一条有适用边界的架构决策改写失真、甚至悄悄覆盖团队手写的规范。

**适配策略** ：采取 **主被动双路并行** ——拍板时由 Agent 调 `memory_save(kind="Decision")` 立刻锁定结论，同时宿主用 `capture_turn` 静默留存整段讨论原话，配合 `keep_rules` / `skip_rules` 约束后台提炼口径；遇到新旧冲突和实体歧义一律停在 **人工审核台** ，并与团队的 `USER.md` / `MEMORY.md` 异步对齐；平时预取核心约定，遇到「当初为什么这么定」的追问，再由模型主动穿透回看 L0 原话。

### 三：强推理旗舰模型（深度推理 / 自动化编码搭档）——“退后一步，把方向盘还给它”

面对顶级推理模型，硬在每轮对话前塞一堆自动预取的片段，反而容易打断它的思考链；同时，正如上面 `hy4-flash` 跑出 34 条挂起冲突所启示的——在无人值守或高信任的个人自动化场景里，如果事事卡在人工审核台，新旧事实反而无法及时滚动更新。

**适配策略** ：记忆系统主动“退后一步”——关掉冗余的被动预取，把上下文空间留给推理本身，只开放主动保存、按需检索（词法 + 可选 Embedding）和 L0 原文溯源工具；在治理侧，可按业务风控级别把更高自主权交还给模型（例如我们在 Codex 终端接入里已支持由当前对话模型逐条附原话证据复核记忆，明确变更可直接推进更新，仅把模棱两可的冲突留给人审），系统只负责守住底层的一致性、追加替代审计链和毫秒级检索体验。

#### 表 3：不同模型与场景下的记忆策略收敛组合

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4T5IPAe7xFTtmicibOsC3eiaXyTE2UPzNenbdAIgz1bDChdz5Eq0v9oeLtQPUxABCfozyhLaNx3beVgibYk2196sbPZ8Eq5iacLMjM/640?wx_fmt=png&from=appmsg)

归根结底，Agent 记忆的上限，不在于向量库塞进了多少万条对话，而在于准入够不够狠、证据能不能回溯、策略能不能随模型能力动态退让。

## 05

结语：用上今天的 Octop Memory，一起奔赴 Octop Memory 2.0

目前，这套实践已经在 **Octop** 中完成产品级默认适配，同时 **Octop Memory** 作为独立解耦的开源记忆引擎（当前 `v1.0.7` ），今天就可以直接以多种形态开箱使用：

- 嵌入 Python 应用（核心零依赖）： `pip install octop-memory` ，仅靠 Python 标准库 + SQLite/FTS5 即可跑通写入、治理与毫秒级全文召回；
- 多编程终端共享同一份长期记忆（独立 HTTP MCP）：运行 `octop-memory serve` ，按空间隔离数据并为每个终端签发可轮换、可撤销的独立 Token，一行安装命令即可接入 **Claude Code、Codex、Cursor、Kiro、DSH** （其中 Codex 已支持由当前对话模型或配套服务逐条附原话证据复核记忆）；
- 跨宿主无缝迁移：支持 JSONL 与 `.hmpkg` 便携包，可在 **Octop、OpenClaw、Hermes** 等宿主之间迁移长期记忆—— **值得记住的事，留得住，经得起查证，也带得走。**

### 面向 Octop Memory 2.0，我们正在推进的四件事

`v1.x` 帮我们打牢了“可审计治理 + 零误注入词法底盘 + 多终端 MCP 接入”；面向 **Octop Memory 2.0** ，我们正在重点推进四件事：

1. 全面公开的记忆评测体系（Public Eval）：一方面跑透 HaluMem-Medium 全量 20 位用户，后续公开完整的强/弱模型横向对照评测报告，持续校准提炼完整度与动态更新准确率；另一方面把真实场景里的负例（客套确认、同实体跨主题干扰、大跨度口语改写）沉淀成社区可复现的公开基准；
2. 可选 Embedding 混合召回的正式落地与校准：把已在开发分支跑通的语义投影召回（含模型相似度阈值校准与 `sqlite-vec` / `pgvector` 原生检索适配）纳入公开 Eval 验证后正式发布，补齐纯词法覆盖不了的口语改写，同时不破坏“宁空勿错”的准入底线；
3. 持续优化各类 Agent 的接入体验：进一步降低 Claude Code、Codex、Cursor、Kiro、OpenClaw、Hermes 及自研应用接入 Octop Memory 的配置与维护门槛，让多终端共享记忆、凭据管理、复核流与跨宿主迁移真正做到开箱即用；
4. 面向真实场景 Case 的深度记忆调优：围绕个人助理、研发协作、长周期决策等高频场景持续收集真实 Bad Case，针对性打磨提炼保真度、冲突更新机制与召回排序，让长期记忆在具体业务里越用越顺手。

### 一起打磨 Octop Memory 2.0

如果你也在搭建长周期 Agent，踩过“越记越蠢、新旧打架、误注入毁掉 Prompt”的坑，欢迎加入 **Octop Memory 2.0** 共建——无论是参与检索排序与 Embedding 混合召回开发，还是成为 **「Octop 记忆官」** 、直接向仓库提交脱敏的 **Bad Case Report** （一段“本该记住却忘了”或“把建议记成了决定”的真实案例，被采纳进官方评测回归集后将在 `CHANGELOG` 与 `ACKNOWLEDGMENTS` 中署名致谢），都非常欢迎！

![](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7IAgPL678nk2miaNBjwYC71GztA4P4Xr1MxjsJSYJydqL2PXPL7EXTcJXPFepRyibQzibjzsLvd6Sibs1Wr7grUK0ayc0DOXmubZk/640?wx_fmt=png&from=appmsg)
- Octop 开源地址：https://github.com/TencentCloud/octop
- Octop Memory 开源地址：https://github.com/TencentCloud/octop-memory

\-End-

原创作者｜梁居宝

感谢你读到这里，不如关注一下？👇

![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95UnhD9f7ia4T3ufXM1liaxxffiaEy41n0icohEC2qDS05icapaN4iaTVfsClibPRmqOjNW6q33PZicAVoSOg/640?wx_fmt=png&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=4)

扫码领取腾讯云开发者专属服务器代金券！

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4nU3obq4B4URKhzJMmibw1uR1ZehOtyeel5hYevARgDqdKxqXvtzclLhu7g28g6PBib8M2uaQegic6MrCdBic0SdHh4XUQODQkmKk/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=16) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe979Bb4KNoEWxibDp8V9LPhyjmg15G7AJUBPjic4zgPw1IDPaOHDQqDNbBsWOSBqtgpeC2dvoO9EdZBQ/640?wx_fmt=other&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=7) ![](https://mmbiz.qpic.cn/mmbiz_png/VY8SELNGe95pIHzoPYoZUNPtqXgYG2leyAEPyBgtFj1bicKH2q8vBHl26kibm7XraVgicePtlYEiat23Y5uV7lcAIA/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&tp=webp#imgIndex=11)

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过