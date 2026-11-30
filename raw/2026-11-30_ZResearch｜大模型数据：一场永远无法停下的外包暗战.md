# Z Research｜大模型数据：一场永远无法停下的外包暗战

**作者**: Z Potentials

**来源**: https://mp.weixin.qq.com/s/_uiFlutcZq7UT68SeWocVA

---

## 摘要

核心判断是数据供应链在结构性上移：模型厂商的采购清单从早年的静态语料标注，沿“真实世界材料—专家数据—完整任务轨迹—可执行环境”一路往上走。四类供给各自解决不同问题：专家数据把高阶专业经验转成可学习、可评价的训练信号，难点从“能不能解决问题”变成“判断标准的工程化”，还要处理专家之间的分歧；任务轨迹的价值取决于保留了多少真实工作流里的尝试、纠错和中间判断，经过压缩的 Thinking Summary 学习价值明显更低，但要完整细节成本就陡增；可执行环境则跳出单条数据，打包任务设定、工具、初始状态和评分细则，让 Agent 反复练习、Verifier 按 Rubric 判分。供应商角色也跟着前移：从后端按条计价的材料外包，变成参与需求定义、失败分析和验收标准的研究团队。但生意并不因此更好做——公开 Benchmark 变现、价格内卷、免费样本挤压，导致需求上涨而采购金额未必同步放大；买方切换成本趋近于零，光有产品很难拿到长期高收益。海外已分出四条路线：规模化交付与全球运营（Scale AI、Appen、TELUS Digital）、专家网络（Surge AI、Mercor、Turing）、训练基础设施（Snorkel、Labelbox）、内容授权（Defined.ai、Shutterstock）。国内是老牌标注商升级与新锐任务团队并行，且本土预算不等于可服务市场，海内外同类供给价差 7 到 10 倍。

---

## 正文

Z Potentials Z Potentials

在小说阅读器读本章

去阅读

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/f95SMEAicvFttdkR840dCs89Ngp6vv6p3RnP63CYdM5ucdBj4ia0YWkKicx1Dky5PcM8Dzl28S8gJEHM5SMBwYZI2u57p654vEQwwe9MF56luU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=0) ![](https://mmbiz.qpic.cn/mmbiz_png/f95SMEAicvFvpCKrB22hgicgwvcDrBOsz4AMKYiakeianoFnSuHDVoh5N8rDkr2Cibmgk8xfibsCL3Rw35BLwaaansfvLTJgDD0ZMnoI8bCuwqdnA/640?wx_fmt=png&from=appmsg)

## 导语

2026年，大模型数据供应链正在经历一场自上而下的重塑。

模型厂商的外部采购清单，正从早年的静态语料标注，沿着真实世界材料、专家数据、完整任务轨迹到可执行环境的路径持续上移。越来越多数据公司将领域专家与研究工程团队引入一线，围绕模型的能力短板拆解工作流、构建仿真环境与评分细则。数据供应商的角色，正从后端按条计价的“材料外包”，加速前移为参与需求定义、失败分析与验收标准的“外包研究团队”。

但供给越是向研发上游靠拢，这门生意的商业博弈却越发激烈。一方面，公开Benchmark的影响力正直接转化为训练数据的采购需求，吸引越来越多研究员乃至在读博士手握“出题权”下场变现；另一方面，新玩家涌入带来的价格内卷，以及免费测试样本对付费转化的挤压，却让行业陷入“数据需求在涨、实际采购金额未必同步放大”的背离。在买方切换成本趋近于零、中间商转包与撤单损耗频发的现实下，单纯“有产品”已远远换不来长期高收益。

放眼全球，海外数据产业已分化出规模运营、专家网络、训练基础设施与内容授权四条清晰路线；国内则呈现出老牌标注商升级与新锐任务团队并行、本土预算与实际可服务市场错位、海内外同类供给拉开7-10倍价差的独特格局。

当模型能力持续跃升、常规任务加速贬值，数据公司究竟该如何跨越短期订单的波动，把研发投入沉淀为可复用的长期壁垒？

![](https://mmbiz.qpic.cn/mmbiz_png/f95SMEAicvFvTXzY3SQHibf9pgrKzOznrNWuiaYLWSIJDDps2axMMNKDl6jpszGQmeDiaZyEb8MoHiaAKb1euwl7a9J8VAqwE9ZL7pEBDfndlBd8/640?wx_fmt=png&from=appmsg) ![](https://mmbiz.qpic.cn/sz_mmbiz_png/f95SMEAicvFvS7LJZFE6KAYPFgNgNSvhbFCWcicQOnvVx2yBhv9hytB5MLf6ibiaoh1yPHe11AJDGDrFibw9L7fSvSXT46icxmzSnfFG3wp3SHCVk/640?wx_fmt=png&from=appmsg)

\*局部分类公司按照成立时间排序，内容为公开资料整理

## 01 模型厂商在买什么？

随着大模型竞争进入后训练与 Agent 阶段，模型厂商的外部采购清单正在发生结构性变化。从实际用途出发，当前市场上的核心供给大致可分为四类： **真实世界材料、专家数据、任务轨迹，以及可** **执行环境** **。**

**真实世界材料的核心价值，在于补齐模厂内部难以获取的稀缺生产资料。** 例如，停业企业留下的经营记录能够还原真实的组织运行背景，垂类专业知识与用户的长期交互沉淀，则为复杂专业任务和个性化能力提供了难以合成的素材。这类供给的采购价值，取决于三个维度：材料是否足够真实、覆盖的场景是否足够丰富，以及授权边界是否清晰。但原始素材本身并不能直接用于训练，仍需经过“任务化加工”，比如将零散的企业资料重组为相互关联的业务上下文，再转化为模型能够执行、结果能够检验的标准化任务，才能成为可交付的训练产品。

**专家数据的价值，在于把高阶专业经验转化为可学习、可评价的训练信号。** 当模型切入复杂专业任务，领域专家的深度介入成为刚需，生产难点也随之转向“判断标准的工程化”：专家必须理解模型训练的目标，供应商则要建立一致的质量要求，并妥善处理不同专家之间的专业分歧。对供给侧而言，“能解决专业问题”只是起点，将隐性经验制作成稳定、有效的训练材料，才决定最终交付成败。

**任务轨迹的价值，取决于保留了多少真实** **工作流** **中的决策细节。** 模型要学会完成一项复杂任务，依赖执行过程中的尝试、纠错与中间判断；相比之下，经过压缩的Thinking Summary省去了这些关键折返，学习价值会明显弱于完整过程。然而，追求完整细节也意味着成本的陡增：面向长程任务的轨迹不仅需要更高的生成与筛选开销，其真实成本还往往涵盖前置的环境搭建、反复的失败重试以及后端的专家复核。

**可** **执行环境** **则进一步跳出单条数据的交付，为模型提供可反复练习的闭环条件。** 在轨迹之外，供应商还可以打包交付一套包含任务设定、工具、初始状态与评价机制的完整环境：Agent在其中执行工作，环境实时返回状态变化，Verifier则根据Rubric（评分细则）判断结果是否达标。客户可以借此多次运行、批量生成不同轨迹，再将有效经验用于训练。 **模型在更多样化的环境中经过训练，往往也能获得更高的泛化性。**

从静态材料到动态环境，四类供给的演进指向同一个趋势：模型厂商的采购重心，正从按条计价的“原材料”转向深度贴合能力短板与研发目标的定制化方案。这也意味着，数据供给的起点正在不断前移：在回答“怎么造数据”之前，行业更需要先回答“模型下一步该练什么”。

## 02 数据公司：“外包”的研究团队

**需求侧，** 外部公开榜单在显著左右模厂的数据采购诉求。

模型即便在某个垂类具备强项，对外仍需要借助通用榜单来传递能力信号。这一心理直接催生了一种新的供需传导链路： **部分数据供应商跳出被动接单模式，先主动发布公开Benchmark，通过社区运营与行业背书推高其公信力和影响力；当榜单成为市场关注的焦点后，模厂自然会产生针对性优化的诉求，进而回头向这些供应商采购同分布的** **训练数据** **。** 在这一过程中，数据侧的出题经验以及对特定Benchmark数据分布的精准把握，就被直接转化为了难以复制的供给优势。

随着这一路径在业内逐渐明朗，供给侧的参与者结构也在发生外溢。越来越多曾发布过公开Benchmark的研究员，甚至在读Phd，开始意识到“出题权”背后的商业价值，纷纷下场参与卖数据，尝试将既有的榜单影响力直接变现。

供给越活跃，筛选的难度也越高。 这类围绕榜单生产的数据，其真实价值仍需经过泛化任务的检验：很多数据必须真正训过之后，才能判断带来的是能力跃升还是局部过拟合。这也促使模厂的数据采购与算法岗位在职责上逐渐耦合。

供给侧的扩容与买方验真机制的收紧，正在导致数据需求增长与实际采购金额增长出现背离。 **这一背离主要来自两方面：一是供给扩张带来的直接压价，二是免费样本对付费转化的挤压。** 当模厂同时向多家供应商发起测试时，仅凭各家提供的Sample Data作为种子数据，再结合内部数据生产管线，就足以支撑阶段性的训练需求；但对供应商而言，前期制作测试样本往往已产生万元级的获客成本。

从博弈格局看，模厂对数据供应商的切换成本趋近于零，但信任关系仍需长期维护。对于标准化、可替代性高的数据，客户虽然能轻易更换供应商，却依然要承担质量筛选与效果验证成本。可靠的行业声誉和历史交付记录固然能降低客户的试错顾虑，却未必足以转化为长期的定价权。与此同时，模厂日益成熟的采购机制也在重塑新供应商的生存空间：通过前置判断数据价值、约定更严格的验收与付款条件，模型团队得以有效控制试错成本。最终成交往往取决于技术评价与商务谈判的共同结果，单纯“有产品”已不再意味着拥有定价权。

**更进一步看，数据生意的隐性损耗还隐藏在复杂的交付链路中。** 产业链内中间商转包现象普遍，若中间环节未能准确理解终端用途，需求偏差就会造成严重的研发浪费，而返工与坏账风险往往全部传导至底层生产方；即便直接对接客户，对方在口头承诺后取消订单，也会留下无法收回的前期投入。

这也反过来印证：理解需求本身就是核心的交付能力。 优秀的供应商不仅要能生产数据，更要能将模厂模糊的模型能力目标，拆解为清晰的任务定义与可落地的验收标准。随着垂类场景的数据需求不断扩散，具备渠道组织与需求整合能力的参与者，在产业链中仍将保持可观的价值。

## 03 海内外数据产业不同路线

从全球视角看，数据供应链的重构正在分化出清晰的商业路径。如果按核心能力的演进方向拆解，当前海外数据公司大致形成了四条代表性路线。

**第一条路线，以规模化交付与全球运营网络为基础。** Scale AI凭借综合运营能力占据头部身位，Appen、TELUS Digital依托跨地区生产网络承接全球化交付，Innodata、Toloka与RWS/TrainAI也在既有运营体系之上持续向专业任务延伸。这类公司的护城河在于成熟的供应链管理与稳定交付能力，但转型难点同样突出：如何让原本为标准化作业设计的生产体系，真正适应高难度、非标化的前沿后训练任务。

**第二条路线，将专业人才的组织与筛选能力转化为高价值后训练供给。** Surge AI深耕高质量训练信号，Mercor、Turing与Handshake AI直接从专业人群切入，Prolific、micro1及iMerit同样聚焦于连接领域专家与模型训练需求。这一路线的竞争焦点，在于能否将离散的人才网络加工成质量一致、效果可验证的标准化产品，单靠堆砌专家人数难以形成壁垒。专家网络基础设施的搭建是一项长期工程，也是少数能够随时间不断沉淀的护城河。

以Handshake AI为例，它清晰地展示了专业经验进入前沿模型研发的路径：其专业Benchmark均脱胎于真实工作场景，通过将行业经验拆解为可执行任务，并配套建立评价机制：由人才网络提供经验源头，再交由研究工程团队完成向训练产品的转化。

**这一模式背后的核心价值，在于数据供应商得以与模型厂商共同参与研发，从而更早切入需求定义、获取足够具体的模型反馈。** 如果双方合作始终停留在“按规格交付”的外包层面，供应商很难真正理解数据为何有效；只有深入需求拆解与失败分析，才具备持续迭代下一代数据产品的条件。

**第三条路线，把单次数据开发延伸为可持续运行的训练基础设施。** Snorkel AI、Labelbox从数据平台与生产工具起步，Abaka AI与Invisible Technologies深入企业级工作流环境，Touchstone AI则聚焦于研究型任务的构建。沿着这条路线往下走，交付的长期优势取决于训练环境的跨任务复用与持续迭代能力，单批数据的产出效率已退居次要位置。

**第四条路线，依托稀缺内容资产与合规授权体系。** Defined.ai扮演数据持有方与采购需求之间的撮合与组织角色，Shutterstock则直接盘活既有的版权内容库。这类公司的商业基础有别于专家组织或环境研发，其核心价值高度取决于底层素材的稀缺性，以及清晰、可持续的商业授权边界。

视线转向国内及华人创业生态，产业格局可以从两类起点来理解： **老牌供应商将既有资源与生产经验向** **大模型** **升级，新锐团队则直接从高难度专业任务切入。** 两者在当下的产品布局上已开始交汇，但底层能力的积累路径仍有明显差别。

在观察具体玩家之前，需先看清国内市场独特的供需结构。首先是 **需求的阶段性分化** ：部分头部模厂已将重心转向见效更快的后训练环节，但预训练数据需求并未消失，依然广泛存在于持续夯实基座或新入局模型的团队之中；此外，采购节奏高度受制于内部训练计划，模型对外发版的频率并不能直接等同于其真实的内部数据需求。

其次是 **预算与本土收入的错位** ：国内供应商同时面临本土新供给扩容与海外头部厂商的双重竞争，因此 **国内模型厂商的数据总预算，并不能直接等同于本土供应商的可服务市场** ——海外直采与模厂内部自建产线都会切走相当比例的份额。尤其是在算力成本居高不下的背景下，为了用高质量数据换取更高的训练回报，国内头部模厂在稀缺数据采买上往往不惜重金，海内外同类供给甚至能拉开7-10倍的价格差异。

**国内第一类，是向** **大模型** **演进的老牌数据标注与内容服务商。** 海天瑞声、数据堂、标贝科技与拓尔思在行业语料和内容资产上积淀深厚，云测数据、龙猫数据、倍赛科技及澳鹏中国业务则具备长期的定制化交付与平台运营经验。对它们而言，破局的关键在于将既有资产与交付体系适配到全新的训练目标上，最终的竞争力，取决于能否把存量资源真正转化为面向前沿模型的有效任务。

**国内第二类，是以专业任务开发为起点的新一代数据团队，并进一步分化出专家组织、能力评价与环境研发三种侧重。** 与此同步，模型公司内部的需求切分也在精细化，“训练数据”与“能力评测”正越来越多地成为相互独立的采购入口。

从具体路径看，智能知识（Human Intelligence）从专家组织与人机协同流程切入，依托“一面千识”将专业经验转化为可交付的训练材料，重心放在专家网络与工程化产线的衔接；Humanlaya（原壤智能）与UniPat AI则更强调数据与模型能力表现的强绑定，本质上是以能力评价打通需求发现与商业转化。

另一批团队则更直接地切入任务与环境研发：Evolvent AI、Topify（索见智能）、Einsia AI（熠世科技）以及Copula Lab（可普朗智）均从真实工作流或模型失败诊断出发，致力于交付可执行、可验证的训练环境与高难度轨迹。此外，苏州珀瑞缇在公开方向上亦布局了LLM数据与专业评测，但其实际交付深度仍有待更多公开材料进一步验证。

纵观海内外产业地图，无论是海外“重资产式”的“专家网络+仿真环境”，还是国内新老玩家的快速分化，各方都在加速向研发上游靠拢。但热潮之下，一个更核心的商业问题也随之浮现：当数据供给日益成为一门高投入、强周期的生意，数据公司究竟该如何跨越短期订单的波动，建立可持续的长期壁垒？

## 04 数据公司的下一步

**算力受限** **与反蒸馏** **的** **共同** **影响** **下，** 模厂可能因此提高对含CoT轨迹数据的采买预算。

**短期订单与长期壁垒需要分别证明。** 数据公司有收入、有现金流，并不自动意味着能够支撑持续的高估值。长期优势需要落实到可复用的研发能力、专家网络的基础设施及支撑稳定复购率的品牌口碑。

模型能力越强，常规任务越容易失去稀缺性。 **数据公司的长期价值，取决于能否持续找到有效的新任务，并让研发投入沉淀为可复用的生产能力** **，持续** 进军新的垂类领域。

参考资料：

*1\. Reuters. Meta finalizes investment in Scale AI, valuing startup at $29 billion. 2025.* *https://www.reuters.com/business/finance/meta-finalizes-investment-scale-ai-valuing-startup-29-billion-2025-06-13/*

*2\. Bloomberg. Scale Rival Surge AI in Talks for Funding at $25 Billion Value. 2025.* *https://news.bloomberglaw.com/private-equity/scale-rival-surge-ai-in-talks-for-funding-at-25-billion-value*

*3\. Bloomberg. Coatue-Backed Job Platform Handshake Valued at $3.5 Billion. 2022.* *https://news.bloomberglaw.com/mergers-and-acquisitions/coatue-backed-job-platform-handshake-valued-at-3-5-billion*

*4\. Kirk H R, Whitefield A, Röttger P, et al.. The PRISM Alignment Dataset: What Participatory, Representative and Individualised Human Feedback Reveals About the Subjective and Multicultural Alignment of Large Language Models. 2024.* *https://papers.nips.cc/paper/2024/file/be2e1b68b44f2419e19f6c35a1b8cf35-Paper-Datasets\_and\_Benchmarks\_Track.pdf*

*5\. Forbes Australia. This 25-year-old raised US$100 million for his AI startup at a US$4 billion valuation. 2026.* *https://www.forbes.com.au/news/uncategorized/this-25-year-old-raised-us100-million-for-his-ai-startup-at-a-us4-billion-valuation/*

*6\. Bloomberg. Scale AI Rival Invisible Technologies Valued at Over $2 Billion. 2025.* *https://news.bloomberglaw.com/artificial-intelligence/scale-ai-rival-invisible-technologies-valued-at-over-2-billion*

*7\. Zhang J, Zhang Z, Wang Y, et al.. speechocean762: An Open-Source Non-Native English Speech Corpus for Pronunciation Assessment. 2021.* *https://www.isca-archive.org/interspeech\_2021/zhang21x\_interspeech.pdf*

*8\. 品玩. 智能知识相关公司报道.* *https://www.pingwest.com/a/319352*

*9\. Human Intelligence. README.md · human-intelligence-ai/GDPval-CN-Seed-Set at main.* *https://huggingface.co/datasets/human-intelligence-ai/GDPval-CN-Seed-Set/blob/main/README.md*

*10\. Humanlaya. GitHub - humanlaya/OneMillion-Bench: \[NeurIPS 2026\] $OneMillion-Bench: How Far are Language Agents from Human Experts?.* *https://github.com/humanlaya/OneMillion-Bench*

*11\. 新浪财经. 按25亿美元估值 阿里巴巴领投前员工创办的AI评测实验室\_7x24小时财经新闻\_新浪网. 2026.* *https://finance.sina.com.cn/7x24/2026-09-10/doc-inirihnw5362956.shtml*

*12\. 看起来没有壁垒的数据生意，为何如此繁荣？. 2026.* *[看起来没有壁垒的数据生意，为何如此繁荣？](https://mp.weixin.qq.com/s?__biz=Mzg3OTg3NTY1OA==&mid=2247492506&idx=1&sn=7c20e9051563f5dbfb8375d8931f6abd&scene=21#wechat_redirect)*

![](https://mmbiz.qpic.cn/mmbiz_jpg/f95SMEAicvFvPmMdPeYeYr2Dq71cVGbvl5jMSgFP4OaX15I0nnWdRXzFH3U50I5qeOcOHt2Qpt35rwibTcADVCYsibcJjibDYbXBW9ySsH4lGgU/640?wx_fmt=jpeg&from=appmsg) ![图片](https://mmbiz.qpic.cn/mmbiz_gif/f95SMEAicvFuQjScd1SxNvZbjN0ZUPiaePcCsalMFWFhPYfrIPfc0icIDADYJL02DhIT9OXUR6UOteic2pIOVtFm4HDOTOVQzE3l6AEDtiaQfEj8/640?wx_fmt=gif&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=7)

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过