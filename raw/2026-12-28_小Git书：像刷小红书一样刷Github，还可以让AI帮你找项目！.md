# 小Git书：像刷小红书一样刷 Github，还可以让 AI 帮你找项目！

**作者**: 王平安

**来源**: https://mp.weixin.qq.com/s/fABQXGZbaAmmL3LtFLM1BQ

---

## 摘要

AI 工具派 Chris（博主推介，文末带自家小程序「小知芽」推广）介绍开源项目「小Git书」：以小红书式的信息流浏览 GitHub 项目，有发现、热榜、收藏、自定义标签主题和 AI 探索；纯前端为主（HTML 约 85%、JavaScript 约 13%、CSS 约 2%，原创代码 MIT 许可），收藏、点赞、留言、AI 用量都存在当前浏览器或宿主本地存储，不同步 GitHub、不同入口也不共享。三种用法：打开 bigww41.github.io/xiaogit 或本地打开 docs/index.html 离线用；装 Node.js 22+、占 5178 端口跑 npm start 起本地服务（只监听本机）；作为插件装进 DeepSeek Harness、WorkBuddy 等 AI 客户端。无需 GitHub 账号，AI 功能需自备 DeepSeek 密钥、默认模型 deepseek-flash；AI 探索会先从需求里提关键词再搜（如「好看的图标库，React 用」抽出 React icons）。热榜含累计 Star 榜及最近 7 天、30 天新建项目，作者提醒按累计 Star 排序不是日增量。

---

## 正文

王平安 王平安

在小说阅读器读本章

去阅读

![](https://mmbiz.qpic.cn/mmbiz_jpg/4ONtZwRRHGnaMhr6wwAvEibR0MJlA7yZZdLbaP6DDHkqXF0PC6JcktndXNndf1gicgcl4hicgDO3JL14kxuZ0v9XA/640?wx_fmt=jpeg&wxfrom=5&wx_lazy=1&wx_co=1)

关注 “ **AI 工具派”**

探索最新 AI 工具，发现 AI 带来的无限可能性！

Hi，我是Chris，一个专注于探索各类 AI工具的博主，与大家一起发掘 AI 的潜力。我正在开发 [WiseMindA](https://mp.weixin.qq.com/s?__biz=MzA5MjU0NzQ3Ng==&mid=2651429730&idx=1&sn=14456a0880d01521dbbd6f0e3f82c79f&scene=21#wechat_redirect) ，期待它能成为提升学习好搭子。

大家好，我是 Chris。

今天刷抖音刷到一个有意思的项目，让你逛 GitHub 找项目，就像刷小红书一样，比如打开发现、热榜、收藏等等。

这个项目还有一个 AI 探索的功能，让 AI 来帮你推荐项目，另外整个项目还可以在 DeepSeek Harness、WorkBuddy、本地服务使用。

## 工具介绍 🛠️

小Git书用来 **浏览 GitHub 开源项目，按兴趣探索、收藏、创建自己的标签与热榜。** 项目以纯前端为主，HTML 约占 85%，JavaScript 约 13%，CSS 约 2%，原创代码用 MIT 许可。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjd9QFicibXtJTlk39ZjbsW2R56rQmRlhUbMF98IEKYnu1MgibeXKeOE9c1dDdStrdSLjMUEXQ1iaw0liboIAZGPa4QRaNE9MTsAf76s/640?wx_fmt=png&from=appmsg)

收藏、点赞、关注、留言、设置和 AI 用量都 **保存在当前浏览器或宿主的本地存储里** ，不同步到 GitHub，不同入口之间也不共享。

想先在网页里看看效果，打开 bigww41.github.io/xiaogit 就行。

点击任意项目后，就可以 **打开一个像小红书帖子详情页一样的页面** ：左侧可以看项目的图片、视频，右边看项目的信息，还可以去 **写留言、转发、分享、收藏、点赞等** 。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjf8FDpaazEwAHBkK6hzZics4mf7ahaC5ZmpsORicdNWfhv9fv5uhXpzlic5p42zYd2gwMkyniaoUntyWG31FUL3m8yzNsDYVoRm6js/640?wx_fmt=png&from=appmsg)

## 快速上手 🚀

小Git书 使用起来非常简单，直接打开就能使用了。 **不需要 GitHub 账号，也不需要一上来就配 API Key** 。

1. **网页版** ：直接打开 bigww41.github.io/xiaogit，或者把仓库里的 docs/index.html 下载到本机用浏览器打开，就能完全离线使用。适合先看看界面长什么样。
2. **本地服务** ：装好 Node.js 22+，确认 5178 端口空闲，然后按顺序执行：
```
git clone https://github.com/bigww41/xiaogit.git
cd xiaogit
npm ci --ignore-scripts
npm start
```

打开 http://127.0.0.1:5178/ 就能用，服务只监听本机。

3. **装进 AI 客户端** ：支持在 DeepSeek Harness 、WorkBuddy 中使用。

DeepSeek Harness 安装插件的话可以用下面命令就可以了：

> dsh plugin --profile desktop add <dsh-xiaogit.zip解压的文件夹路径>

安装完重启 DeepSeek Harness，就可以在 DeepSeek Harness 中刷小Git书了：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjcHITtiacE0G4icCUgicO7UeAg4mkUUyZtW1gic4AueVXSZz8cFnYOCCKQdKpvG80muQ4E5KhSlLvzFZun7YlzdUMQC7hgoQwcfRW0/640?wx_fmt=png&from=appmsg)

真要用 AI 功能，再去设置页填自己的 DeepSeek 密钥（刷新即清除），或者给本地 Node 进程配 DEEPSEEK\_API\_KEY。 **默认模型是 deepseek-flash** ，也能换兼容的自定义接口，前提是对方能允许浏览器跨域。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjeibejEYefzVKYG1kab0iaJqQZDDMmicV6J8BVKw2Uj8z1Ajyk1bb06UJZGibuPDOD5fZRXMxrrp4jJPJ07dxX7ytCUufZEh3HpN5Y/640?wx_fmt=png&from=appmsg)

## 核心功能 🔍

### 自定义主题

在这个项目上，默认会推荐一些常用的主题，比如人工智能、硬件设计、效率、编程等，你还可以自定义一些关注的主题。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjedAIoMpqM5icmI6picmeCQ7DaKtOsGrJkFZZWnYv1JZQ93PSKR0edNQSQoa8NGRT8kpGibp2R07WXNxbLqsHxZrfbCPJtWr7gibgk/640?wx_fmt=png&from=appmsg)

点击主题标签后面的加号，就可以新建自己的主题，比如我这边增加一个“ChatGPT”主题：

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjdJHY4AagSz4FVFkRclQsbmOgWMWDGY95BhiaTQpMCTebEbpR5FmS4PH1qhOYFcD7xy1WAhuhKdoC1PREOdIAjgCBHu9uKVd3V4/640?wx_fmt=png&from=appmsg)

之后首页就可以打开这个主题，看到我们关注的主题内容了：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjd3OibT5U42qvF2kjY8liaYeCaGTIzpzOMIavwicyg09u7MhMTuQcRwNIicwtxORibYzxiaTCfSNyq1iakdbj8Xt0cz199hUdP9ryB4yM/640?wx_fmt=png&from=appmsg)

### 首页精选榜

首页还有一个热榜，这里精选了一些项目 star 排行榜，还有最近 7 天创建的、最近 30 天新建的一些热门项目，都会一起列出来。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjfpJZ0leS7Qy67MiaLdIbXxPS2TE51aEJCoK80la8rsW63j2bQCnJian4kibBV4LsgLPpLu4JgDkrGnzs8z62u6P5AnP8qyPXCH3E/640?wx_fmt=png&from=appmsg)

**精选榜按累计 Star 排序，不代表每日增量** ，别拿它当今日涨幅榜看。这里就可以看到最近挺火的 Markitdown、openclaw、DeepSeek Harness 等等。

### AI探索

这个功能比较有意思，就是你可以在前面配置好 AI 的 API key 后，在这里输入你今天想要找的一些项目或者需求。

比如我输入下面内容：

> 我想找一个好看的图标库，在 React 项目使用。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjeKLLaut35P1pHicThAqbRDeaAqYvjXIBbYW7gc0b7r3RsrICtj2qE6gEMG9CWPuMB2g332AIZBQz4r3zfMSibbYmjImpCCkjtVY/640?wx_fmt=png&from=appmsg)

这时候就能看到它的搜索结果，这边可以发现一个细节： **它会从我输入的提示语里面提取关键词进行搜索** 。

比如说我上面输入的提示词，它提取出来的关键词是 React icons，这个就非常重要了，它不是简单地把你的需求全部拿去搜索。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/L3QFuGxENjd2MUSod3b2sKNzbMIYfDfHkMs0N48s9WLLDA7JsMdVZCrHTQ6c8qIRdbjBqbiaCUxwKpbekSJWN1NqlKVJPQ4sgf8Shnb7dNP0/640?wx_fmt=png&from=appmsg)

### 项目搜索框

按 / 就能快速聚焦搜索框，这时候就可以输入一些项目名称来快捷搜索，搜索出来结果也很直观。。

![](https://mmbiz.qpic.cn/mmbiz_png/L3QFuGxENjcCzO21WXqh45xRlChpdIzqqvjficB2F3tXzSfxTFgSInFJib3MQod8lnEIPH2TUxHj1rib036iaIKIRjciaGeicmMadajO13KRicXCWo/640?wx_fmt=png&from=appmsg)

## 核心价值 💡

**小Git书把"逛 GitHub"从被动刷榜，变成了一个不用注册、随处可开、数据留在自己手里的轻量入口。** 它没往大平台的方向做，反而把注册、云同步和客户端打包都省了，连安装都能交给 AI 完成。

适合长期在 GitHub 找灵感和轮子的开发者、做技术选型调研的人，以及需要持续筛项目的内容创作者。需要团队协作、跨设备同步收藏、企业级权限管理的场景，这套纯本地存储的结构就撑不住，项目自己也写明不同入口的数据不共享。

用之前还有几件事要留意：网页与插件由浏览器匿名调用 GitHub，受频率限制和跨域规则约束；密钥别填在不信任的页面，本地服务也别暴露到公网。

## 总结 📝

**小Git书是一个面向发现开源项目有意思的工具，网页打开直接用，所有数据都保存在自己的本地中，还能按自己的条件建标签和热榜。**

GitHub 官网刷累了，就可以试试这种放松。

Chris 觉得这个 AI 探索很有意思，因此今天推荐给大家，可以玩一玩试一下。

小知芽是 Chris 开发的一款微信小程序，帮你把公众号、链接、文件和想法随手存下来，再用 AI 整理重点，方便以后找回来、用得上。 点击下面卡片，试一下吧。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过