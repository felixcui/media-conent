# Tim 说影视飓风用 MCP 操作 AE 提升效率，下一步可能连 AE 都不用了

**作者**: 宝玉

**来源**: https://mp.weixin.qq.com/s/AOFNv8NblNEFe2_LZijq2A

---

## 摘要

观点文（宝玉）。起因是影视飓风 Tim 说公司用 MCP 自动化操作 AE 和 Blender 做动效，宝玉认为这仍属旧路径依赖——MCP 绕一圈，最后跑的还是代码：Blender MCP 的 execute_blender_code 就是把 Agent 写的 Python 发进开着的 Blender。而且软件得一直开着、成果存工程文件，Agent 想知道改成什么样还得再问一条。

替代方案：Blender 自带 Python 接口，一行 `blender -b -P intro.py -a` 就能后台渲染；示例片头约 50 行脚本，改效果只改两行参数，960×540 十几秒出片。AE 脚本离不开本体，平面动效可换网页技术：Remotion（React）、HeyGen 开源的 HyperFrames（HTML），无界面 Chrome 逐帧渲染再用 FFmpeg 合成。剪辑同理——Timeline 本质就是 EDL 表，Agent 直接改表、用 FFmpeg 裁切拼接。将来人只做两头：说清要什么、看成片插标记；微调可让 Agent 一次出三版、或说话指挥（OpenAI 12 月的 Skydive）。他承认 AE 模板插件存量多、特效只有 AE 有，先用 MCP 合理；从零做片头字幕图表可先让 Agent 写代码试一版。

---

## 正文

宝玉 宝玉

在小说阅读器读本章

去阅读

影视飓风 Tim 说，公司现在用 MCP 来自动化操作 AE 和 Blender 制作动效。

这肯定比人操作 AE 更高效，但也属于旧时代的路径依赖，加速的主要是人操作软件的那部分。

前些天我写过一个类似的观点，当时说的是剪辑：

> 让 Agent 通过 Timeline 剪辑视频是一条歪路，是人操作视频剪辑软件的惯性思维。
> 
> Agent 用代码和命令行直接剪辑视频才是正道。
> 
> 人也不需要用 Timeline 编辑器去审查编辑结果，视频播放器加标记工具就足够了。

![左右对比，两边都是 Agent 和人。左边打红叉，Agent 拖着鼠标剪，人拿着放大镜审查，两根箭头都指进同一个 Timeline 编辑器。右边打绿勾，Agent 指向一个写着代码的命令行窗口，人指向一个带小旗标记的视频播放器，一根箭头把视频从命令行窗口送到播放器](https://mmbiz.qpic.cn/mmbiz_png/ZlwY8rlDcFNunHKMqUGiaRyr8zxp9tAd3jlOIGq5mvoOqwiaag4zYKOhln4wJebeN7dNj5n2KV09bIe8IhM9dHowepD90iax1ZXhkyt8icglCp8/640?from=appmsg)

左边，Agent 和人都挤在 Timeline 编辑器里。右边，Agent 用代码剪，人用播放器看、做标记

做动效也是同样的道理。

这篇就接着这个观点展开说说：让 Agent 去操作软件，到底绕在哪里？直接写代码，能做成什么样？以后人又要做什么？

## MCP 操作 AE，绕在哪里？

AE 和 Blender 的界面都是设计给人用的，因为人更熟悉和习惯图形化界面，用鼠标点、用键盘输入。

但 Agent 操作图形化界面是很低效的。如果用 Computer Use，它得先截一张图，看懂当前的界面，找准要点的位置，然后再去点。

MCP 要好一些，它不需要看着屏幕找按钮，通常是把指令直接发到软件里面去执行。但软件还得一直开着，做出来的东西也存在软件的工程里，Agent 想知道现在改成什么样了，得再发一条指令去问。

软件开着当然也有用，人可以随时预览、反馈，还可以自己动手微调。但这些都是对人的用处，界面 Agent 是用不上的。

有意思的是，MCP 绕了一圈，最后跑的还是代码。

GitHub 上有个第三方的 Blender MCP，里面有个工具叫 execute\_blender\_code，做的事情就是把 Agent 写好的 Python 代码，发到正开着的 Blender 里去执行。几个开源的 AE MCP 也差不多，发进去的是 AE 的脚本。

既然最后跑的都是代码， **那为什么不让 Agent 直接写代码呢？**

![上下两行，起点都是 Agent，终点都是视频。上面一行中间隔着 MCP、一直开着的 AE 窗口和工程文件，要走四步。下面一行 Agent 写好代码，一根长箭头直接渲染到视频](https://mmbiz.qpic.cn/sz_mmbiz_png/ZlwY8rlDcFOLd5rNVGzO2nOhr0LMcojfLicLH4CykT8Dp70MBsjqApgiakb7V3EVEVX8wyJq0P4x5L9zTqCrdiclpO4etWhtpUjv0FicSU2n71U/640?from=appmsg)

同样是出一段视频，上面要绕过一整个软件，下面写完代码直接渲染

## 不用打开 Blender，一行命令就能出视频

Agent 最习惯的方式就是命令行和代码，因为模型最熟悉、成本最低的还是文本交互。

Blender 正好支持这么做。它本身就带了一套 Python 接口，按官方文档的说法，能用按钮改的设置，都可以用 Python 来改。

而且它可以不打开界面，直接在后台运行，一行命令就能把脚本变成视频：

```
blender -b -P intro.py -a
```

\-b 是在后台运行，-P 是执行后面这个 Python 脚本，-a 是把整段动画渲染出来。

比如下面是 Agent 写的一个 3 秒的片头，标题从上面掉下来，弹一下，然后停住。文字、灯光、镜头、动画全都在一个 50 行的脚本里，这里只放和动画有关的几行：

```
LAND = 20                      # 第几帧落地
BOUNCE = 0.35                  # 落地后弹起多高

# ---- 动画：掉下来，弹一下，停住 ----
for frame, z in [(1, 5), (LAND, 0), (LAND + 6, BOUNCE), (LAND + 12, 0)]:
    title.location.z = z
    title.keyframe_insert("location", index=2, frame=frame)
```

如果你看完觉得字落得太慢、弹得太高，跟 Agent 说一句“落快一点，弹轻一点”就可以了，它要改的只有两行：

```
-LAND = 20
-BOUNCE = 0.35
+LAND = 12
+BOUNCE = 0.15
```

然后重新渲染一遍，960×540 的画面，在我电脑上十几秒就好了，从头到尾没有打开过 Blender 的界面。

![上下两排画面，每排四格，是同一段片头在相同时刻的样子。上排是原来的，标题到第四格才落地。下排是改过两行以后的，标题在第二格就已经落地](https://mmbiz.qpic.cn/sz_mmbiz_png/ZlwY8rlDcFMCHTd0s1PibrjV5icuTWVFxCCfTIbfUKYInmbV2SMlN9gsCEg6tC1ejdmaI7OVgDxH1K0z5IzJ6QoOFaiagpA3ibiaJG07GUdExFWw/640?from=appmsg)

第 8、12、16、20 帧的画面，上面是原来的，下面是改了两行以后的

也就是说， **整个片头就是一份文本，要改效果，就是改几行字** ，而这正好是 Agent 很擅长的。

## AE 离不开软件，那就换成网页

AE 的情况不太一样。它也有脚本，但脚本要在 AE 里面执行，命令行工具 aerender 渲染的也是已经做好的 AE 工程，都离不开 AE 本身。

所以要做平面的动效，更直接的办法是不用 AE，换成网页技术来做。比如 Remotion 是用 React 写视频，HeyGen 开源的 HyperFrames 是用 HTML 写视频，它们都是用没有界面的 Chrome 把网页一帧一帧渲染出来，再用 FFmpeg 合成视频。写网页正好又是 Agent 很擅长的事情。

用代码做动效也不是什么新鲜事，3Blue1Brown 的那些数学动画，用的就是作者自己写的 Python 动画引擎 Manim。

只是以前要自己写代码，对大部分人来说门槛太高了，还不如在 AE 里拖关键帧来得快。 **现在写代码的换成了 Agent，这个门槛就低了很多。**

## 剪辑也一样，不需要 Timeline

上面说的都是动效，Tim 也澄清过，说的不是剪辑。但就像我前些天写的，剪辑也可以直接用代码来做。

剪辑里最基本的操作，记下来就是用哪个素材、从第几秒到第几秒、接在什么位置，比如这样一张表：

| 顺序 | 素材 | 从 | 到 |
| --- | --- | --- | --- |
| 1 | 采访.mp4 | 00:12 | 00:31 |
| 2 | 空镜.mp4 | 00:05 | 00:09 |
| 3 | 采访.mp4 | 00:45 | 01:10 |

行业里就早有专门记录这些的 EDL（剪辑决策表，Edit Decision List），现在很多剪辑软件也还支持。

Timeline 上那些长长短短的色块，主要就是把这些信息画出来，方便人去看、去拖。 **Agent 不需要看图，直接改这张表就可以了** ，改完再照着它用 FFmpeg 裁切和拼接。

![左右两块，中间一个等号。左边是给人看的 Timeline，一条轨道上三段颜色不同、长短不同的色块，上面有预览画面，鼠标正拖着一段的边。右边是给 Agent 改的表，三行，每行前面的色块和左边的三段颜色一一对应](https://mmbiz.qpic.cn/mmbiz_png/ZlwY8rlDcFOOVwCvdwgkHtQ8uGiadj64o3HCgoFyfB1ibscvk2QHcpc3EUOMXF6BALadlmglrtChBQH7icuqMJNjiaOnmfwzSJy5c0VvUBv8Wxs/640?from=appmsg)

左边的 Timeline 和右边的表是同一份内容，颜色一样的就是同一段

真正难的是选哪一条素材、节奏对不对，但这些靠的是判断，跟是不是在 Timeline 上操作关系没那么大。

## 那以后人还要做什么？

我觉得未来的视频编辑会是这样的：人说清楚想要什么，Agent 去写代码、渲染，自己先抽几帧检查一遍， **人只要看编辑好的结果** ，哪里不满意就说哪里，Agent 改完再出一版。

![一个循环。左边橙色是你，说想要什么。中间蓝色的大框是 Agent，写代码、渲染、抽帧自查三步都在里面。右边橙色还是你，看成片，在播放条上插一面小旗。一根橙色箭头从右边绕回中间的 Agent，带着你的意见](https://mmbiz.qpic.cn/mmbiz_png/ZlwY8rlDcFPNBG4fPNcZ6MXJwBN8VcRw5XECEfKYc0rjU8JRJ2oMlDn1UhPLZG4hFQ5gmpYwdZjOEGgd13nsWAse6ibTXMvIPOsSUEl7uDP4/640?from=appmsg)

橙色是人做的，蓝色是 Agent 做的：人只在两头，中间都交给 Agent

前面说过，软件开着，人可以预览、反馈和微调。这三件事，换个方式一样可以做：

- **预览**
	　有一个视频播放器就够了。
- **反馈**
	　加一个标记工具，哪一秒不满意，就停在那里写一句“这里快一点”。
- **微调**
	　Agent 照着标记去改。“快一点”到底是快多少说不清楚，就让它一次出三个版本，快慢各不相同，挑一个就好。

可能有人会说，微调还是自己动手拖更快。

现在还要自己微调，一方面是习惯，另一方面是 Token 成本，哪怕就想快几帧、慢几帧，让 Agent 改一轮也要花 Token，自己拖一下就不用。

真想自己一边看画面一边调，也不用动手去拖了。像 OpenAI 12 月推出的 Skydive，你对着电脑说话就可以，它会一直看着屏幕，替你在软件里点击和输入。

它可以直接去操作软件的界面，也可以只是指挥 Agent 去改代码。你说一句“这里快一点”，Agent 直接就帮你改了， **微调用语音指挥就够了** 。

慢慢地，微调都会让 Agent 去做。等习惯改过来了，Token 成本也降下来了，需要自己动手的场景会越来越少了。

## 什么时候还用 AE？

现在还没到可以把 AE 扔掉的时候。如果你手上已经有很多 AE 的模板和插件，或者想要的特效只有 AE 里才有，那么用 MCP 去操作 AE 是合理的，重新用代码写一遍反而不划算。

但如果是从零开始做一段新的动效，比如片头、字幕动画、数据图表这些，可以尝试不用 AE，先让 Agent 直接用代码做一版看看。

**参考资料**

- Tim 的澄清：凤凰网科技 https://www.sina.cn/weibo/detail/5381126685459153.html、21 世纪经济报道 https://www.sina.cn/weibo/detail/5381157308598181.html
- Blender Python API 入门：https://docs.blender.org/api/current/info\_quickstart.html
- Blender MCP（第三方）：https://github.com/ahujasid/blender-mcp
- AE MCP（第三方）：https://github.com/a-y-ibrahim/after-effects-mcp、https://github.com/kumoproductions/mcp-aftereffects
- After Effects 脚本指南：https://ae-scripting.docsforadobe.dev/introduction/overview/
- Adobe 关于 aerender 的说明：https://helpx.adobe.com/after-effects/using/automated-rendering-network-rendering.html
- Remotion：https://www.remotion.dev
- HyperFrames：https://github.com/heygen-com/hyperframes
- Manim：https://github.com/3b1b/manim
- EDL：https://en.wikipedia.org/wiki/Edit\_decision\_list
- OpenAI Skydive：https://openai.com/index/meet-skydive/

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过