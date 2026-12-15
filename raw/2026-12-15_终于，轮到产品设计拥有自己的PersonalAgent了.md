# 终于，轮到产品设计拥有自己的 Personal Agent 了

**作者**: 苍何

**来源**: https://mp.weixin.qq.com/s/5bKEpKGrjR77kPkT07sWCw

---

## 摘要

作者用自己开源的 GPT-Image 图库站做样本：Vibe Coding 能把代码很快堆出来，但产品的上限卡在审美和判断上——通用的 Personal Agent 给不了设计意见，它不知道你的项目原来长什么样、为什么这么排。他试的 OJO 是设计领域的 Personal Agent，关键是接了三块拼图：一是用 GitHub Connector 接入真实项目上下文，不是靠你贴截图描述；二是有一个“设计总监”Glim 做判断层，先评审现有设计、指出问题、给方案，而不是直接开写；三是方案交给设计 Agent Team 执行重构，分工改视觉和交互。跑完之后网站的效果明显不一样，作者据此认为设计类 PA 缺任何一块都不成立——没有上下文只能给通用建议，没有判断层只会照做，没有执行团队就停在方案上。

---

## 正文

苍何 苍何

在小说阅读器读本章

去阅读

这是苍何的第 640 篇原创！

大家好，我是苍何。

不得不说有 Vibe Coding 之后，做开源项目和独立产品都比以前快多了。

写代码、修 Bug、接接口都有 Coding Agent 帮忙干，一天跑出个能用的站早就不稀奇了。

可越往后做越发现，卡住上限的成了 **审美和判断** ，很多站点一眼仍是 AI 味。

![01-原站首页](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaCl5kpA7kc03m2l37cjp712nw7618RapXZqd3EEfOLLvO26p1y8TNFiatzicRmiaOU5lBhvs6OGqSiagJJgJgtsxBzYI65FXgiciaQT0/640?from=appmsg)

上面是我开源的 GPT-Image 图库站，现在 GitHub 也已经 36 k+的 star 了，还曾登顶过 GitHub 日趋势榜 TOP 1.

但这个当时让 GPT 6 做的网站的审美就挺一般，而且设计简直一言难尽，快哭了。

现在通用的 Personal Agent 很多，我觉得设计领域其实更需要懂你项目和风格的 **Personal Agent** 。

正好最近试了一款产品，叫 OJO，非常有意思，直接入住了我的项目，充分了解我的喜好需求后，评审现有设计，给出方案，和我一起讨论完成后，再调用设计 Agent Team 帮我完成设计重构。

大家可以感受下 OJO 设计重构后，我的网站的效果。

对比之前做的，档次一下子就上来了，无论是开屏动画还是视觉交互特效，提升了非常明显。

特别是这个图片画廊鼠标悬停动画效果，有非常多的视觉呈现，我太喜欢了。

![03-新版五列图墙](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaBJcrJVGwv13wIGhQ4IwPCl8L2UB9TNfiaxXdT2vBaD8Q5RDlGZbvn2jAsv2Er8vvxt4ETfzLC3wHvkqfoibslJOP7xJLzxU5SqA/640?from=appmsg)

OJO 更像是有顾问层的个人设计空间，更为重要的，它具备设计领域 PA 的三块关键拼图。

第一块是真实项目上下文，现在可以直接通过 **GitHub Connector** 快速连上自己的 GitHub 代码仓库，等于说直接把入口拉进了代码库。

![04-OJO-Connector接入GitHub](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaCjMRokZplWyicFLe61QiaoEdDltuhNC774NkicTHmPDDOx4K3bM2oqpUGeSqwZwyH8CTAF2DAkLLSu66oXI3ficrLW2EGVy8QibMl4/640?from=appmsg)

真正的 Personal Agent 得活在你手头的真实工作流里，让你从半成品继续打磨。

还可以用 Figma Connector 接设计稿，我直接把我的这个开源仓库授权给了 OJO。

我先让原型团队读取仓库信息，尝试先在 OJO 里面还原整个网站原先的设计，方便后面做上下文的铺垫。

![05-OJO-读取GitHub仓库](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaBbEzs0WEw4uZibiaJsX9fjYrD0SgbK3BqwGek0kCmPjcvPpicG1aPFicX9eCiahYUg84jxdoyiborliaFRNcgcdCTYib3SkN6Q41MmBuI/640?from=appmsg)

原型团队调用 10 个 skills 读完代码和 cases.json，很快搭出可交互页面。

吃透项目现状后，右上角立刻弹出提示： **设计总监 Glim** 发现了设计提升点。

![06-OJO-原型就绪与Glim提示](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDoHo6LTsmda7LxM5ccHHPk7iatxwLHKTG6Le9q0f94xpqBib6jicqsjbdbtRT1PiawOOySibbKvwVfbr4jpfzp32ENOBG6vk0cG0Co/640?from=appmsg)

这正是设计领域 PA 的第二块拼图，在执行团队之上加一层真正懂业务的顾问与判断层。

Glim 据说是取自 *glimpse* ，意思是帮你在纷杂界面里一瞥看见可能，再调度团队落地。

我给它定了下具体任务，提示词是这样的：

> 新访客 10 秒内找到醒目活动海报并复制完整提示词，先评不改。

第一次画布截图没传过去，Glim 直接拒评拒绝硬编，然后我补发后，它自己分析了整个项目的设计，打出 47/100 的"高分"，果然，连及格线都达不到，太惨了。

![07-OJO-Glim初评47分](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaASGO1kQcXCqnrqW97jQMQW4Q9hiaib21COqHiaZQMl2d97L4QJaelDt0KzhDX7MzrdoasFhjqxe9YZI1lIUBf1aSE8Ypt94I2VCY/640?from=appmsg)

它一眼查出还原缺口问题，首屏写 546 条，网格却拿 8 条循环 200 张，提示词也被截断。

手机端搜索被挤到 700px 下，分类截断在「海」字，海报入口整个藏了起来。

看清问题后，设计 PA 还得解决第三件事，怎么让它清楚你想要的风格，而不是去靠空白抽卡。

我打开 OJO 里的 **Inspiration Hub** ，这里有非常多的设计风格可以参考，看了非常多的风格后，我觉得 Foldmere 这个还蛮符合当前网站的。

![08-OJO-InspirationHub-Foldmere](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaB5zowmCiaiaO7RgaiaTuianiaODka7RHoA6qts37ICd47kUvDruNZMjibtSkKn3mlq6eby5KTRIMJwIQMCEm7zvziaAJ0RBymqrkzclk/640?from=appmsg)

它把高完成度 Showcase 变成起点，我只需要点「去画布编辑」就能一键 **Remix** 。

我在独立副本去掉英文跑马灯，先拿它对齐纸色墨绿、留白和细线图注。

![09-OJO-画布一键Remix](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaAMMUSVW9J69yoPMt336chic6vH3bGxSWTGOeoyempy17IBoxBS2gZNO2nhzFuWRndoUnqBUKf4zI6HN0Lx7OQFM2FrIybJvUOo/640?from=appmsg)

然后把风格带回主项目，Glim 结合代码拆出五项计划，我确认后点「交给主 Agent」。它就会把这个任务给到设计 Agent Team 去执行。

顾问层管目标和方向，执行团队按单落地，这是非常好的一种方式。

![10-OJO-Glim五项改造计划](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBvg6zjib9r2xZK1PJrAfpADYXgBq1yGqwibWia338Yl8C3MiaR8rOPWTicNHK0UUyM8IKPwbldIlA7oLQARQGqEsAp4ibg54msic5zCY/640?from=appmsg)

左侧 Agent 团队接任务后，核对了所有真实案例和完整提示词，禁止循环样本输出。

每项改动都拆成可验收的清单，这样子及不用再靠我嘴上喊「再高级一点」去反复碰运气了，非常舒服。

![11-OJO-主Agent接手执行](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDuMuw4q7ia1TibUPiaHib6PxQezH8cSrY9zhgQTKBUiciaicYgRJfdp5dEbciac2PRsPOLAJ9fcaMCgDXXMNdGVy9e1yBlw7g6ibaRicTdY/640?from=appmsg)

纸色墨绿的《图像志》很快出炉了，真实线上数据全进来了，手机首屏也能一眼看到作品。

可我自己逛了两圈，干净归干净，辨识度反而比深色原站弱了一些。

![12-中间方案-图像志](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaAHdrjsuGBNq0X1NEhSQyS6ZHz8LUJDicz2ppZoPtmfuy3mKXY2WQqvwWwldKrIx1LCP5Pp6pYwLvuaXwxtQEXjuI6RvQHpsibt8/640?from=appmsg)

靠谱的设计总监型 PA，最值钱的就是在你觉得「好像还行」时敢泼冷水。

我请 Glim 做独立复评和动效专项，居中单图版只得 **51/100** ，动效 **50/100** 。

这两轮评的是不同中间稿，不算提分，最终落地的图墙也没沿用这两套分数。

> 首屏中间那张海报换成任何一张图，页面就认不出是苍何的图库了。

![13-OJO-Glim独立复评51分](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCiaugJ7z1jJ2JK9Cj46VyFdiaYgprSE6JVeV7XuGyPHEr54vPIsSDDX9D0g91ArmSQx4MjtYOvQzUsFc4WIgicQPfSia224MTraVM/640?from=appmsg)

动效专项直接能从源码揪出毛病：

> 手机横滑松手才翻页，详情切图关闭竟跳回最初那格。

设计 PA 最省时间的地方，往往是在砸代码前，先帮你把平庸方向果断毙掉。

我把 Vibeshot 摄影和 Codrops 图墙观察喂给 Glim，请它重写提案。

![14-OJO-Glim交互动效50分](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaDZbtTiajhpO0BFhmSRdRAXtUB0qqJ0mlWqrEubmGad9QXGKcYk4VMAbAgicn1TmVn99toibLoOA3gGepZ4ukZpDWQGqh6EZAKV50/640?from=appmsg)

OJO 里 Glim 会管上下文、试版、方向拍板和桌面适配兜底补丁都在他的所有上下文里。

Glim 说为了我的网站有质感，建议直接在开场动画中放一段极具表现力的视频片段，并给了提示词，我直接拿到 LIBTV 里用 Seedance 2.5 ，生成了视频，参考图来自本身网站的案例图片。

![15-花信追风-分镜检查](https://mmbiz.qpic.cn/mmbiz_jpg/zw8bZHsVSaC1IT44ALChbichFaYvrj77t01icKktTwNKFbgX2bwwu6KpmvaAuTiaplBWGPNZ09WcXJnZaKuowVSEoQZB6S0fK7QP9uDl4DhPRg/640?from=appmsg)

从视频到图片画廊的转场，需要三联画，收进五列图墙，然后定位到女孩子的图片，这个设计细节 OJO 完成的非常棒。

前十张各配了不同悬停动效，连续翻图后退出都能精准归位。

![16-花信追风-三联画转场](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaDufa6tIdDRrdRBBEvdswhpZ6eiclopnG4FECTHJ7TIrVjcURticYXicy8Cj5HONicQZfVfMyVHggZFhDficOqq64lrpmIP9mgvoNBU/640?from=appmsg)

我发现在 Codex 里连接上 OJO 后，通过 Codex 也能很方便的调用 OJO 来完成设计。

这个多图的切换效果也是 Glim 帮我想到的，它从我的项目记录中找出，我喜欢这种风格。

![17-新版单图详情518](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaCKBngdPJrVYibIAt8Jiafr7dlnOIRCPClibpq7H85wETvQfuPMMCviau5PDAGdW1QVbFUfFDp9WVDeB0HuMk7k5Zy37159juvEhGw/640?from=appmsg)

点「生图测试」直接复用原站提示词编辑与额度窗口，核心功能完成保留的同时，整个交互设计变得不一样了。

![18-新版复用生图窗口](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCI0iaUNzNDvIejJ7OvaQKJ8ia9d18QPHKKjsdmxKbXWia3ZILLbx7zX7BgU6Pib500hPNNm9Qk3U3z4VS0fU3HIM48AvAY5FrsqUw/640?from=appmsg)

是那种，不让你一眼看出是 AI 做的网站的质感，其实还有蛮多的小细节的

![19-海报检索验证139](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaBSvibj14WeT1NDCG5NkWhrseZla11MggBc9I2fGy6RrG5B8vALZJViciaUYs81ggewicIWniayceQXBTBtVHgA28HC6u2eZPHMnLcE/640?from=appmsg)

窄屏上也帮我做了适配，现在刷网站，本身就是一种很爽的事情了，不一样了。

![20-窄屏新版图墙](https://mmbiz.qpic.cn/sz_mmbiz_png/zw8bZHsVSaCzUsWSNO3NJNfbWXa7yxdVZibNic1TZeljV1qOxibFichZFj3G1jXXjPQqiapRryf4CEbdC6NkX6YJibQvnk7vHjUNalKPheBKqiaXdM/640?from=appmsg)

不过客观说，站在完整 PA 的标准看，OJO 目前还有两块更重要的拼图没补齐。

一块是 **长期后台工作** ，另一块是 **主动推送** 。

真正的产品设计 PA，平时应该在后台持续盯着你的仓库和线上页面，代码一更新就顺手巡检体验。

发现布局跑偏，或刷到契合你品位的新风格时，它直接把诊断和改版提案推到你面前，等你拍板。

![21-设计PA-后台巡检与主动推送](https://mmbiz.qpic.cn/mmbiz_png/zw8bZHsVSaCfuLcLpfI1U9BgyCBiblvpZOl3H51cdicoOcuEH4YnsPiajut6Jz5DY9iaiaFv5QibUo3vZaUiatnCpibsbkYSyxfD0A62iaOFibHollNdA/640?from=appmsg)

好在 OJO 已经先把上下文、风格坐标和判断层这三块做好了，后面的演进非常值得期待。

改完这个站，我越发觉得，AI 编程把「做出来」的门槛打穿后，行业正在迎来一次审美洗牌。

模型越卷越快，一天起十个站都很轻松，结果满大街全是同质化的「AI 味」页面。

到了这个阶段，通用聊天框很难救场，它不了解你的代码、业务和挑剔的点，越快越容易跑偏。

真正稀缺的，是像 OJO 这样长在工作流里的设计 Personal Agent。

上下文、风格坐标加上判断层，让 **Taste can be engineered** 落地了。

短期看它在帮你拉高交付上限，长期看，每次改版都在把你的审美偏好沉淀成复利。

工具接住审美和判断，正是那句 **You build more than you can** 。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过