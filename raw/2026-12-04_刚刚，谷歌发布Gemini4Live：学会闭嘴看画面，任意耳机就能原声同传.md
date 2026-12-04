# 刚刚，谷歌发布Gemini 4 Live：学会闭嘴看画面，任意耳机就能原声同传

**作者**: AI范儿

**来源**: https://mp.weixin.qq.com/s/_pDlzk8uHDMTZHjXoZjscg

---

## 摘要

谷歌发布两个实时音频模型：Gemini 4 Live 和 Gemini 4 Live Translate。前者把快速响应和深度思考合成了一个接口，开到 High 思考档首音频延迟 0.39 秒，比上一代快三倍多，Big Bench Audio 推理准确率 98.3%，在 AA 的散点图上处于最快的左上角。0.39 秒的秘密不是想得快，而是先垫话：它先用极短时间把话接住，把思考步骤和非阻塞工具调用放到后台异步并行跑，算完再顺着往下说，等于用一句开场白换人的等待感。在 τ-Voice 2.0 上——考的是订机票、退货、改电信套餐这种要边听插话边连续调工具的真实客服任务——得分 79.6%，比上代涨 14.5 个百分点，已贴近 GPT-Live-1 Astra 的 80.4%，开口还快三倍多。但它也有代价：真人盲测里高思考版因为开场白拖沓、显得啰嗦，排名反而靠后，谷歌因此把 thinking_level 交给开发者按场景调。另一款 Translate 专做实时同传：70 多种语言的起译等待从上一代 3.20 秒压到 1.83 秒，官方文档列了 78 个语言条目、合起来超过 4900 个语言对，配合任意耳机就能用，并强调保留原声而不是机械音。

---

## 正文

AI范儿 AI范儿

在小说阅读器读本章

去阅读

今天凌晨一点多，谷歌发布了两个实时音频模型，Gemini 4 Live 和 Gemini 4 Live Translate。

之前谷歌自己的语音接口也拆成两个来卖，一个管快，一个管深度思考。

这回 Gemini 4 Live 直接合成了一个接口。开到 High 思考档，首音频延迟压到了 0.39 秒，比上一代 3.8 Live 快三倍多。

![▲ 图：AA 语音推理与速度帕累托前沿](https://mmbiz.qpic.cn/mmbiz_png/8TRTn7cvcJInibwXtNICwDc8VMJ1kicw3E6nPiavgAmHaia9ILrRKBsRibnvnNRCAxTPOra5x71gJrOnNj08bWibxAG7R5l6FuBu3A3bQkmZUIu7c/640?from=appmsg)

▲ 图：AA 语音推理与速度帕累托前沿

▲ 图：AA 语音推理与速度帕累托前沿

用过语音 API 的人基本都碰到过这个麻烦。

挑小模型回话是快，一查库、一调外部工具就容易答乱。

换成带思考的模型，说完一句得在电话那头干等一秒多。

看 AA 这张散点图，Gemini 4 Live 开 High 档，0.39 秒开口，Big Bench Audio 推理准确率 98.3%，直接跑到了最左上角。

右边 1.2 秒往外，GPT-Realtime-2.1、GPT-Live-1 Astra 和谷歌自家的 3.8 Live 思考版都在那儿排着。

API 定价倒是没动，跟上一代 3.8 Live 保持一致。

## AA扒出的0.39秒秘密

我刚看到高思考只要 0.39 秒开口这个数字，心里也犯嘀咕，复杂推理怎么可能不到半秒就想完。

AA 随后发的评测线程把里面的做法说出来了。

Gemini 4 Live 开到 High 档以后，有 95% 的回答都会先蹦一句极短的开场白，比如“Let me...”。

跟平时打电话找客服差不多，对方不会闷头算两秒再理你，一般先应一声我帮你看看，手上同时去查系统。

它先在 0.39 秒把话接住，后台把思考步骤和非阻塞工具调用放到异步线程里并行跑，算完再顺着往后说。

![▲ 图：0.39 秒开口垫话与后台并行工具调用机制](https://mmbiz.qpic.cn/mmbiz_gif/8TRTn7cvcJJ9ert7Uj1YEWPAmjdcOXMTulib5qrFRN9qb13T8sdsGoqTCfjA36wlNKe5caqO0skSoTI4ibGklxtlKP7XIC1u9tOdpfNMicC40s/640?from=appmsg)

▲ 图：0.39 秒开口垫话与后台并行工具调用机制

▲ 图：0.39 秒开口垫话与后台并行工具调用机制

干复杂任务的时候，这套做法还真管用。

AA 跑的 τ-Voice 2.0 考的是订机票、退货、改电信套餐这类真实客服对话，得一边听人插话一边连续调工具。

上一代 3.8 Live 不开思考只有 35.6%，开了扩展思考也就 65.1%。

Gemini 4 Live 直接到了 79.6%，涨了 14.5 个百分点，已经贴近 GPT-Live-1 Astra 的 80.4%，开口速度还快三倍多。

![▲ 图：τ-Voice 2.0 复杂语音任务准确率对比](https://mmbiz.qpic.cn/sz_mmbiz_png/8TRTn7cvcJLxjF5IA8PiaU7EsdKVzz5BPaiaLPIxVw3p9hJbZd118apG1qseZMtB0hYwK6DXMsQZnyEOowuOm2WyQPqCR89bJrss5cu43zLRw/640?from=appmsg)

▲ 图：τ-Voice 2.0 复杂语音任务准确率对比

▲ 图：τ-Voice 2.0 复杂语音任务准确率对比

但是往下翻 AA 的 Speech Agent Arena 真人盲测榜，名次一下就掉下去了。

高思考版 Gemini 4 Live 只排第 19，945 分，跟 3.8 Live 思考版的第 18 名紧挨着。

没开深度思考的老款 3.8 Live 反而排第 4，拿了 1081 分。

平时就闲聊几句或者问个简单问题，每回都先听它来一句“Let me...”再绕回来，真人盲听肯定觉得拖沓。

谷歌这次把 thinking\_level 留给了开发者自己调，普通聊天用默认或者 MINIMAL 档就行，跑多步工具任务再切 High。

另外翻 DeepMind 模型卡的时候，还看到一个底座细节。

Gemini 4 Audio 这一套主要基于 Gemini 3 Pro，叠加了 Gemini 4 Hydrogen 的扩展能力。

知识截止日期停在 2025 年 1 月，并没有拿更重的 Carbon 或者 Neon 直接塞进语音里。

## 真实账单：小时费不到GPT四成

算语音 API 划不划算，光看百万 token 单价不太好对比，拿 AA 语音总榜和 Big Bench Audio 实测小时费摆一块看最直接。

![▲ 图：AA 语音总榜排名与实测每小时音频账单](https://mmbiz.qpic.cn/mmbiz_gif/8TRTn7cvcJIB9UZhGFR5WqichE8z1Dmz0a93PlzcTMbUVrskEpibJ5IsJw0ic1khicdqOB6Z642uJe1VYoMtgLwtXWnKZ0lpvFJxrI9aLeia4lJc/640?from=appmsg)

▲ 图：AA 语音总榜排名与实测每小时音频账单

▲ 图：AA 语音总榜排名与实测每小时音频账单

AA 语音综合榜上，Gemini 4 Live（High）拿了 83.4 分排第 4，把图里 OpenAI 两款主力都压在后面。

每小时实测账单是 4.15 美元，不到 GPT-Realtime-2.1 High 那 10.75 美元的四成。

官方单价里，音频输入输出跟 3.8 Live 持平，图片和视频输入降到每百万 token 1 美元，比 2.5 Flash Live 省了三分之二。

纯拼电话客服，榜首 Phonic 1.1 一小时 4.20 美元依然很专精。

不过谷歌这套能顺便看摄像头、挂搜索，今天 AI Studio 免费档就能试，Paid Tier 3 上限也提到了每分钟 1500 万 token。

## 最吸引我的，其实是它学会闭嘴

除了提速，这次还有个叫 Proactive Video（主动视频）的新功能。

以前给模型开摄像头挺别扭的，得一直追着问拍到啥了，不然它要不不说话，要不对着画面自己聊个没完。

现在镜头一直开着，平时它安安静静不出声，等画面真出现需要帮忙的变化，它再自己开口。

下面是谷歌和盲人辅助应用 Aira 合作做的分屏原型，左边是手机视角，右边出实时文字。

▲ 视频：Aira 盲人辅助主动视频原型演示

用户前面只交代过一次要找清洁布，后面镜头扫到地毯，模型认出黑布位置就自己开口指路，举起衣服也会报出颜色花纹。

![▲ 图：OmniInteract 流式主动音视频交互对比](https://mmbiz.qpic.cn/sz_mmbiz_png/8TRTn7cvcJIh2LA8jqxuf11Xxg8grpx10MgLxPRicMKlMibib1gVwzT9U7sNo2v20txib7W8qoW3cmBXbhicQoAFBdGTNLntp1KaXIN2r7nUfywI/640?from=appmsg)

▲ 图：OmniInteract 流式主动音视频交互对比

▲ 图：OmniInteract 流式主动音视频交互对比

DeepMind 放出来的两项主动视频测试成绩，差距都很大。

测 250 段真实视频流的 OmniInteract，Gemini 4 Live 得了 0.620，比 MiniCPM-o 4.5 高出近七成，快到 Qwen3.5-Omni Flash RT 的两倍。

另一个实时主动问答测试 ProactiveVideoQA（覆盖占全集 82.7% 轮次的 WEB 和 EGO 子集），它拿了 49.8 分，第二名只有 33.5 分。

现在进 AI Studio 拨一下开关就能开这个模式，Live API 也已经上了预览。

## 1.83秒原声同传

同场发布的另一款模型叫 Gemini 4 Live Translate，专管实时语音翻译。

以前用实时同传，说完半天没动静，好不容易出声了还是个跟本人毫不相干的机械音。

谷歌这回把 70 多种语言的起译等待时间，从上一代 3.20 秒压到了 1.83 秒。

官方文档具体列出了 78 个语言条目，合起来超过 4900 个语言对。

DeepMind 在 1500 条语音片段、12 个语言对上测了五个模型，我把核心指标做成了下面这张动态图。

![▲ 图：实时同传 5 模型起译速度、质量与原声保真对比](https://mmbiz.qpic.cn/mmbiz_gif/8TRTn7cvcJKWt55FMmjC3pQdVtywgPtu1IJH2lvABvvkUWuD4r97NiagFkyrk4pKiaoM2RmD8gJMNqx6ZqRzxtAI0opWeh0A9ibV0ln6hCls0U/640?from=appmsg)

▲ 图：实时同传 5 模型起译速度、质量与原声保真对比

▲ 图：实时同传 5 模型起译速度、质量与原声保真对比

起译速度 1.83 秒排五个系统第一，比 Qwen 3.8 快将近一倍，比 GPT-Live-1 快出四秒多。

翻译质量（S2S AutoMQM）提到 0.64，紧挨着 Qwen 3.8，说话中段的词级滞后是 4.81 秒，比 Qwen 3.8 的 6.96 秒更跟嘴。

最显眼的还是底下的 WavLM 原声相似度。

Gemini 4 Live Translate 拿了 0.24，是 GPT-Realtime-Translate 的两倍，到了 Qwen 3.8 的八倍。

你讲英语，对面耳机里传出来的印地语或中文，声音和语气还带着你自己的底子。

谷歌博客放了段芝加哥河游船的实拍，导游在吵闹的船上用英语解说，手机里直接流出一串地道的印地语口语。

▲ 视频：芝加哥游船英语实时转译印地语演示

自动回声抑制这次也专门加强了。

以前用手机外放或者开放式眼镜做同传，麦克风老把刚播出来的译文又收回去重翻一遍，现在这个问题被压下去了。

![▲ 图：同传翻译质量与初始等待时间对比](https://mmbiz.qpic.cn/mmbiz_png/8TRTn7cvcJIvZuUrUf2WZTo9j5nq4ZRJPibPyQGibKDALM9iaZtqH9icloQWIl0KtBiaQ6NyTNy5S2hM9vfiaCfl6JozdwSACOeWFPcLo0DwZk45o/640?from=appmsg)

▲ 图：同传翻译质量与初始等待时间对比

▲ 图：同传翻译质量与初始等待时间对比

定价跟上一代持平，音频输入输出合起来每分钟约 3.68 美分，一小时大概 2.21 美元。

单看纯翻译文本分和音质自然度，Qwen 3.8（AutoMQM 0.66、UTMOSv2 3.23）稍微高一点。

放到面对面说话的场景里，不到两秒起译加上保留原声，谷歌这套顺手得多。

## Antigravity、任意耳机和下周发货的眼镜

这次更新很实在的一点，是直接接进了几个马上能用的产品里。

对我自己来说，最想试的是 Google Antigravity 桌面端和 CLI 新上的原生语音模式。

我最近所有工作都切到了谷歌模型，天天都在用 Antigravity。

以前安排复杂改动得敲一大段字，现在直接开口讲需求，后台 Agent 跑着还会实时语音报进度。

中途跑偏了插嘴叫停转向就行，删文件这类高风险动作才留着手动点确认。

普通用户今天就能用到新版 Google Translate App（Android 和 iOS 全球推送），连任意一副蓝牙耳机就能跑 70 多种语言的同传。

Gemini App 也同步换了底座，新增美、英、印、印尼、韩、巴六国本地口音。

Search Live 未来几周全球推送，边聊边在屏幕上给对比卡片和分步指引。

开发者这边的音色库扩到了 2000 多个预设音色，进 AI Studio 按语种、音高和场景就能直接试听。

![▲ 图：Google AI Studio 新增 2000 多个预设音色库界面](https://mmbiz.qpic.cn/mmbiz_png/8TRTn7cvcJL7J1baiaZOAwibCMIox6FxIyZLm2YCO6vBdtR7Nic1z1atvGvUJkUTUGyAmxnMD19BdgZUI1uLdStiaLiblbI4VRM8fKz9fDsHYBCk/640?from=appmsg)

▲ 图：Google AI Studio 新增 2000 多个预设音色库界面

▲ 图：Google AI Studio 新增 2000 多个预设音色库界面

自定义音色复刻也开放了，不过门槛卡得比较严。

必须付费 API 升到 Tier 3，也就是累计消费满 1000 美元且首付满 30 天。

同时还得上传真人朗读授权声明的录音，防止被人乱克隆声音。

还有一个离我们只剩一周的硬件：谷歌联合三星、Warby Parker 和 Gentle Monster 做的智能眼镜，12 月 10 日就在美韩开售。

Warby Parker 起售价 395 美元，Gentle Monster 449 美元起，机身约 41 克，带 1200 万像素超广角相机和 9 小时续航。

Gemini 4 Live 和 Live Translate，其实就是给这副眼镜备好的核心能力。

▲ 视频：智能眼镜拿起燕麦奶语音加购演示

上面这几秒演示里，拿起一盒燕麦奶随口说一句“加进购物清单”，眼镜看一眼直接记进列表，不用掏手机。

![▲ 图：Warby Parker 与谷歌三星联名智能眼镜](https://mmbiz.qpic.cn/mmbiz_png/8TRTn7cvcJIBN76EnIohzUsfo84YJ3GZ4Mib9tADWcFkFibRia3J7jwiauqrD5yTbkouj8XrzeIibZBkNaGpoL0VISVcibbpgRj57ZQnkOGLcMuc0/640?wx_fmt=png)

▲ 图：Warby Parker 与谷歌三星联名智能眼镜

▲ 图：Warby Parker 与谷歌三星联名智能眼镜

等下周眼镜正式发货，主动看画面、0.39 秒开口和免回声同传这几项，就真到日常环境里接受检验了。

选档位其实挺简单。跑复杂客服、查库调度或者语音编程，直接把 Gemini 4 Live 拉到 High 档，4.15 美元一小时很划算。

平时图个轻松聊天，记得把思考档降下来，免得老听那句“Let me...”出戏。

我今天最想先试一下的，还是 Antigravity 里的免提语音写代码。开发者今天进AI Studio和Live API就能调。普通用户：Live已接入Gemini和Antigravity语音，Search Live随后推送；同传版已在谷歌翻译全球上线，陆续推给Google Meet，下周装进首发智能眼镜。

你更想先拿它来动嘴改代码，还是连上耳机当随身翻译？

这篇就聊到这儿。要是对你有用，点个赞，也分享给需要的朋友。

## 参考资料

01｜Google 官方博客：Introducing Gemini 4 Live and Gemini 4 Live Translate  
https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/

02｜Google DeepMind：Gemini 4 Audio Model Card  
https://deepmind.google/models/model-cards/gemini-4-audio/

03｜Google DeepMind：Gemini 4 Live & Live Translate Evaluation Methodology  
https://deepmind.google/models/evals-methodology/gemini-4-live/

04｜Google AI Studio：Gemini API Pricing & Changelog  
https://ai.google.dev/gemini-api/docs/pricing

05｜Artificial Analysis：Speech-to-Speech Leaderboard  
https://artificialanalysis.ai/speech-to-speech

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过