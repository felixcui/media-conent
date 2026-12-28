# Claude Code 之父又来亲自教我们用 AI 了

**作者**: 刘小排

**来源**: https://mp.weixin.qq.com/s/Tz1RHeCrY34t_IbNvI7mdg

---

## 摘要

刘小排解读 Claude Code 之父 Boris Cherny 12 月 24 日凌晨在 X 发的 12 条新用法（到 25 日下午 1080 万浏览、15.6 万收藏）。他把今年 1 月那 13 条与这次对比：至少 5 条作者自己已不再这么做，比如不再专门分写代码和验收的 Agent，「让 Claude 自己想办法」。四条要点：①别教它怎么干——现在说清要什么结果即可；官方发布 Opus 5 时把 Claude Code 系统提示词删了 80%，测过写代码成绩没变差；提示词多写一句「每单仔细」成本涨约 11%，派个模型盯每一步涨 89% 且成绩没变好。②清理过期说明书：作者的 CLAUDE.md 有 1028 行，按官方 12 月 16 日清单可删近 800 行（写完稿用 7 分钟删到 101 行，另一个没看过旧版的 Claude 只读这 101 行答 10 道题全对）。③把模型查不到的写给它：PRODUCT.md、DESIGN.md、SECURITY.md。④让它自己验收：写一个 verify skill。还建议挑「觉得 Claude 干不了」的活再试一次——他说用真付钱外包项目考 AI，Opus 4.5 是 100 个成不到 4 个，Opus 5.6 将近 53 个。

---

## 正文

刘小排 刘小排

在小说阅读器读本章

去阅读

哈喽，大家好，我是刘小排。

Claude Code 又来亲自教我们用 AI 了。

12 月 24 号凌晨，Claude Code 之父 Boris Cherny 在 X 上一口气写了 12 条，讲他现在怎么用 Claude Code。到 25 号下午，1080 万次浏览，15.6 万人收藏。

![Boris Cherny 12 月 24 日凌晨的帖子：现在的用法跟一年前不一样了](https://mmbiz.qpic.cn/sz_mmbiz_png/q6aOmBZKAbPHiaQYfaqMjAiaxf3xmWa9wG3va7DZWZq8sg38cMBNh01DCV5zCjX1bSt4ejJb8X2nic8X0RWIzXDesZwBBnNI9Z4TamjNgVNHzg/640?wx_fmt=png&from=appmsg)

说「又」，是因为今年 1 月 3 号他就写过一次，那次是 13 条。这次他开头先说了一句，现在的用法，跟一年前不一样了。

我让 Bot 把两次对了一遍，又翻了他前几天上的一期播客。 **1 月那 13 条里，至少有 5 条，他自己已经不这么干了。**

![Boris 1 月在 X 上教的 13 条，红线划掉的 5 条他自己已经不这么干了](https://mmbiz.qpic.cn/sz_mmbiz_png/q6aOmBZKAbPsFt2micgNzD6O2Bal0djMRyUD7eicxl4ibRWwYxGK8pJ24UV9nQOibyTicaxzEsMouS24FicC7hfUSAtmBr3AqiclicHibEIcCddC2bqM/640?wx_fmt=png&from=appmsg)

1 月的前两条，用 Orca 的朋友不用急着划。Boris 自己也说，很多同事还是喜欢用终端，没有一套办法适合所有人。我现在也还是 [用 Orca 在自己电脑上跑](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247504043&idx=1&sn=7f91cddd84ebbe242db3ffd778dad2ea&scene=21#wechat_redirect) 。

1 月的第 8 条，我得跟着他划掉。去年 8 月，我带着大家给 Claude Code [一口气装了 73 个子 Agent](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247498588&idx=1&sn=238649b5bfb0e0ea775bcc10b219c775&chksm=e9f37541de84fc57029655d01b9b3867f57248b1defff4cd0eb9f70daee72b1f383e7fc89316&scene=21#wechat_redirect) 。这次有人问 Boris，写代码的 Agent 和验收的 Agent 要怎么分开，他回了一句：我不再专门分 Agent 了，让 Claude 自己想办法。

这次的 12 条，我就不一条一条讲了，挑四条。

## 一、别教它怎么干

这次的第 6 条，Boris 放了一个坏的提示词，一个好的提示词，都是让 Claude 去修那些时好时坏的测试。

![第 6 条：坏的提示词和好的提示词](https://mmbiz.qpic.cn/mmbiz_png/q6aOmBZKAbN6FaEXaQ1XyaQNuNo7RZVskDA1ibTnxZy8GTVAjlqWqicdicSwUWhqGJnmquUpWbBSf5ibhpGAiaRgx4GyaiaeTHjLxPWPWkZF9dr7E/640?wx_fmt=png&from=appmsg)

坏的那个写了一大串：挨个查，每个跑 5 次，结果记到文件里，再开一个新 Agent 核对，最后列给我，我来定修哪些。好的那个只说要什么：全都从根上修好，每周做一次。

以前的模型，你得像坏的那个一样一步一步写，还得盯着它，不然它真的做不对。现在说清楚你要什么就行。

Boris 自己还闹过一个笑话。他在播客里说，前些天他在公司内部的版本里看到一个新功能，特别喜欢，就去反馈频道里夸：不管是谁写的，谢谢你。

同事回他：Boris，我觉得是你写的。

![Boris Cherny 在 Lex Fridman 播客上讲这件事的时候](https://mmbiz.qpic.cn/mmbiz_jpg/q6aOmBZKAbP9DKhFHNKibB1bfv1fkpZX9jLkWygE8ZfLPns4gf0Lib23CdM7DEfF5jg1l8nWB6t8IOSkv5Xkiay0ADLsZXjoWvolA5WDTIYRIc/640?wx_fmt=jpeg&from=appmsg)

原来前一天晚上，他对着 Bot 嘟囔了一句，后来就忘了。

他们改 Claude Code 自己，也是这个思路。发布 Opus 5 的时候，他们把 Claude Code 的系统提示词删掉了 80%，到 Opus 5.5 又删了一轮。第一轮删完他们测过，写代码的成绩没有变差。Boris 还说，再过几年，也许连 Claude Code 也可以删了。

![Lex Fridman 第 507 期官方逐字稿，1 小时 8 分 37 秒](https://mmbiz.qpic.cn/mmbiz_png/q6aOmBZKAbM553nrvcXr2723ibazOicCuuxzIGImoicRt6TGQLTek7ICyl9ulvMVxK17wuiaKtm2uryhFRdTQAO3C04SscznkHibZg1s5b7x0rgE/640?wx_fmt=png&from=appmsg)

不删，反而要多花钱。官方做过一个小测试，让 Opus 5.5 去当客服，提示词里多写一句「每一单都要格外仔细」，成本大概涨 11%。换成派一个模型盯着它的每一步，涨 89%，成绩还没变好！

## 二、我自己的，1028 行

上个月我写过一篇 [《Harness没啥用，模型才是爹》](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503839&idx=1&sn=881bc822f806bb45b939c0580c6a7f4e&scene=21#wechat_redirect) 。12 月 12 号我又 [劝过大家](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247504018&idx=1&sn=1908976f315cb5f412ac3fb8ae163c9b&scene=21#wechat_redirect) ，把祖传 AGENTS.md 里那些伺候老模型的话删干净。

那我自己删了没有？

写这篇的时候，Bot 去翻了一下 Raphael AI 的代码仓库。里面有个 CLAUDE.md，就是写给 Claude Code 的说明书，它每次开工都要先读一遍。我们这份有 1028 行。

12 月 16 号，官方博客列过一张表，哪些话可以从这份说明书里拿掉。

![Claude 官方博客 12 月 16 日：哪些话可以从 CLAUDE.md 里拿掉](https://mmbiz.qpic.cn/mmbiz_png/q6aOmBZKAbPMcv0ibUX4Nt8tyL7dcBVBJzbMOVrxt7aqyYnDlTRNY414EkECfmPvMWrW1lDNaR3d6ibrs6Bf3DCCFDITMxgfrfHwXnp2BIaGU/640?wx_fmt=png&from=appmsg)

翻译一下：代码长什么样，「认真想」「仔细点」这种话，全大写的 IMPORTANT（规矩可以留，好好说话就行），一步一步的操作步骤，几个月前给某个错误打的补丁，还有工具就能查出来的格式问题。

Bot 照着数了一遍， **1028 行里可以删的，有将近 800 行** 。

这将近 800 行，几乎全是我提交的，九成多是去年七八月。看开头那句英文，第一版应该是 Claude Code 自己用 /init 命令生成的。所以现在的情况是， **今年的 Claude 每次开工，都要先读一遍去年的 Claude 写的说明书** 。

去年的 Claude 都教了些什么呢？有一节叫「调试技巧」，第一条是查看浏览器控制台错误。往上翻几十行，还写着「目前项目无测试」，可是代码里现在有九百多个测试文件。

![Raphael AI 的 CLAUDE.md 节选](https://mmbiz.qpic.cn/mmbiz_png/q6aOmBZKAbMJXiaj3WJL3ibK6D1iaXqGWHSj9wcEqMXNbgch9Il8D6bMKeOu3YsEC1r2CzbN6vCyBKbvgWvHYaXNVian3DqYjUasibarxw0ibwv34/640?wx_fmt=png&from=appmsg)

同事后来加了 85 行，大部分该留着。比如，方案没定之前只做中英文，定了再翻译 32 种语言。比如，说了「上线」才准部署，只说「提交」就别动线上。还有哪些后台不许打开，哪些密钥不许看。

## 三、把它查不到的告诉它

这次的第 8 条，Boris 讲的是同一个道理。他最近开始试着在代码仓库里放三个文件，PRODUCT.md、DESIGN.md、SECURITY.md，写的是产品的原则、设计的原则，还有安全上最担心什么。不写的话，模型会按它自己以为的样子去做产品。（Raphael AI 现在只有 DESIGN.md，另外两个还没有。）

所以一句话该不该写进去，我觉得可以这么判断。

**假如你今天招到一个全世界最好的程序员，第一天来上班，你写的这句话，用不用跟他说？**

「出了错先看浏览器控制台」，他会以为你在骂他。「方案没定之前只做中英文」，你不说，他真的不知道。

官方还提醒了一种，做错了撤不回来的，也要留。代码写错了能撤，数据删了、钱花了、消息发出去了，就撤不回来了。不过你写了「绝对不要」，听不听还是看模型，真不能碰的，要去权限设置里直接拦掉，比如不许读放密钥的文件。

想查自己的，Claude Code 里有一个命令，/doctor prompt-audit，先更新到最新版再跑，它只提建议，不动你的文件。我现在写代码的主力是 GPT-6.3 Astra，它读的是 AGENTS.md，一样要查。不用 Claude Code 的朋友，把下面这段话发给你的 Agent 就行，Bot 拿 Antigravity 试过，能用。

「  
读一遍这个项目的 CLAUDE.md 和 AGENTS.md，对照代码逐条核对，分四类列给我：  
1、你读代码就能知道的  
2、已经过期，或者前后打架的  
3、教你怎么写代码的  
4、代码里查不到、只有我知道的，还有做错了撤不回来的  
前三类建议我怎么删，先不要改文件。  
」

## 四、让它自己验收

这次的第 4 条，给 Claude 一个办法，让它检查自己的活。1 月那次的最后一条，写的就是这个。Boris 说，可能只有这一条，今天还跟一年前一样管用。

我说的验收，是活干完了，让它自己从头到尾试一遍，跟每一步都派人盯着是两回事。

Boris 的做法是写一个叫 verify 的 skill（就是一份它会照着做的说明），把项目怎么跑起来、怎么从头到尾试一遍，都写进去。

你不用自己写，跟它说一句

「给这个项目写一个 verify skill，以后改了功能，上线前都照着跑一遍」

就行。

Raphael AI 这边，同事 12 月 9 号也加了一条差不多的规矩：每次上线以后，Agent 要拿着测试账号，去线上的网站真的点一遍，光是页面能打开，不算。

Boris 说，他大概半年前就不看代码了。

嗯，我也是。

不仅如此，我还特别想问问那些要坚持人工审核AI代码的人：

有啥代码还需要你人工审核？

是因为你技术比Boris强？

是因为你产品的用户比Claude的用户多？

是因为你公司业务复杂度比市值两万亿美元的Anthropic公司高？

或者，你只是担心自己没价值，害怕老板把你开了？

## 五、去年没干成的，再试一次

Boris 的最后一条，他说是大家最容易搞错的。很多人用 AI 的办法，还跟刚开始用的时候一样，可是模型每隔几个月就聪明一截。

![第 12 条：专挑觉得 Claude 干不了的事交给它](https://mmbiz.qpic.cn/sz_mmbiz_png/q6aOmBZKAbOzFqYkwFBYKxibaZ3vJsGlor6jRhOqrn6wsQZKkFicDWWMX8dSELMGd6YTMzxMDzWzIArAyzWro8micROmchGKDZmoyqvpuD76qU/640?wx_fmt=png&from=appmsg)

他让大家把活往大了派。别只让它修一个 bug，让它盯着用户反馈，来一个修一个。别只让它写一小块，让它把整个东西设计好、做出来，关键的决定你来拍板。今天干不成的，过一两个月再试，说不定就成了。

我 24 号 [提过一个测试](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247504163&idx=1&sn=8c32a56425e5ee9644d77cf3635f7db1&scene=21#wechat_redirect) ，拿客户真付钱的外包项目去考 AI。去年底的 Opus 4.5，100 个里干成不到 4 个。前几天刚测的 Opus 5.6，将近 53 个！！

CLAUDE.md 过期了，还有个命令能帮你查。其实我们心里也有一份，写着哪些事 AI 干不了。

**你心里那一份，是哪年写的？**

1 月那 13 条是 Boris 自己写的，不到一年，有 5 条他自己都不用了。造 Claude Code 的人都在重新学怎么用它，我们重新学一遍，不丢人，也不晚。

去年折腾得最多的人，今年要划掉的也最多，比如我。现在才开始的朋友，你反而什么都不用划，直接上！

正好这几天， [三家都在送额度](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247504216&idx=1&sn=daba208136176c4b1d337f457a7bb518&scene=21#wechat_redirect) 。今晚就干两件事吧。

第一件，把上面那段话发给你的 Agent，看看你的说明书里，有多少行是写给去年的模型看的。

第二件，把你去年想做、没做成的那个东西翻出来，整个交给它，再试一次！

我先来。Raphael AI 的 CLAUDE.md 和 AGENTS.md，加起来 1263 行，写这篇的时候一行都没删。稿子一写完，我就让 Bot 去删，7 分钟交回来一版， **只剩 101 行** 。

又找了一个没看过旧版的 Claude，只读这 101 行，考了它 10 道题，全对。

你的有多少行，能删掉多少？评论区报个数。第二件要是成了，一定回来告诉我！

还有一个星期就是 2027 年了。

别让 2027 年的 AI，还照着你 2025 年的说明书干活！

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过