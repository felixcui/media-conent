# OpenAI开源mcpfs：MCP工具太多烧token，试试挂成一个目录

**作者**: winkrun

**来源**: https://mp.weixin.qq.com/s/vvGNYzD8apwiOq2rY-dIGw

---

## 摘要

OpenAI 开源了 mcpfs，只干一件事：把一个或多个 MCP server 挂载成只读文件系统——工具变成可执行命令、资源变成文件、技能变成目录。Agent 用 ls 看有什么、cat 读文档、管道把上一条工具的输出接给下一条命令，按需发现和调用工具。要解决的问题很具体：传统 MCP 把工具定义全塞给模型，名称、描述、JSON schema，一个工具几百 token，接五个 server 可能上百个工具，首个请求几万 token 起步，活还没干。另一个麻烦在沙箱里，想用远端工具得装 SDK、配网络、管凭证，每个框架都要重写一遍适配层。mcpfs 把这两件事一起绕过去：工具就在目录里，调用就是执行文件，不需要往上下文里灌全量定义。文章称实测能显著降低 token 成本，任务通过率提升或持平，但没有给出具体比例和测试集。

---

## 正文

winkrun winkrun

在小说阅读器读本章

去阅读

## OpenAI 开源了 mcpfs，只干一件事：把一个或多个 MCP server 挂成只读文件系统。

挂载后的目录长这样：

```
search
resources/foo/a/b/c
skills/demo/SKILL.md
tools/do_stuff
```

工具是可执行命令。资源是文件。技能是目录。

Agent 用 `ls` 看有什么， `cat` 读文档，管道把工具输出接给下一条命令。

## 原来的麻烦

MCP 的用法是把工具定义全塞给模型。名称、描述、JSON schema，一个工具几百 token。

接五个 server，可能上百个工具。首个请求几万 token 起步，活还没干。

工具一多，模型也挑不准。名字相近的两个 search，选错的概率明显上去。

集成成本在另一头。每个 agent 框架都得写适配层，把 JSON-RPC 包成自己的工具调用格式。换框架重写一遍。

沙箱里最别扭。想用远端工具，得装 SDK、配网络、管凭证。

mcpfs 的答案很省事：挂个目录上去，里面全是普通文件。

## 怎么用

Linux 上装好 FUSE，挂 OpenAI 的文档服务：

```bash
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs
```

挂载跑在前台。另开一个终端：

```bash
ls /tmp/openai-docs/tools
/tmp/openai-docs/tools/list_api_endpoints --help
/tmp/openai-docs/tools/search_openai_docs --pretty --query 'Responses API streaming' --limit=1
fusermount3 -u -- /tmp/openai-docs
```

目录里还有个 `search` ，直接查目录快照：

```bash
/tmp/mcp/search 'streaming'
/tmp/mcp/search --tools 'OpenAPI'
```

`search` 读本地快照，不产生 MCP 请求。

工具参数有三种送法，效果一样：

```bash
tool=/tmp/openai-docs/tools/search_openai_docs
"$tool" --query 'Responses API streaming' --limit=1
printf '%s\n' '{"query":"Responses API streaming","limit":1}' | "$tool"
"$tool" '{"query":"Responses API streaming","limit":1}'
```

## 为什么这么做

传统 MCP 把每个工具定义提前塞进上下文。工具一多，首个请求就很大。

mcpfs 改成按需发现。先看目录。再读某个工具的 `--help` 。真要用了才调用。

Strukto 和 Scale AI 在 Cooperation Bench 上比过。287 个 MCP 工具虚拟成 CLI，放进一个虚拟工作区。MCP 方式首请求 219k token，虚拟 CLI 方式 5k。三个 Claude 模型成本降 18% 到 56%，pass³ 有升有降。

![成本与 pass³ 变化](https://mmbiz.qpic.cn/mmbiz_svg/Q3auHgzwzM57qmfQM3pLicATnP8wO4qEbzIaWtlLmAC0xYuegRg4Qfibxq1ZIxtDrpXgpSrV2TdOTxOOPiaou5mdTVYp2f008QIYCW4YLWr6RgbfjFkQ9uN3g/640?wx_fmt=svg&from=appmsg)

AgentVFS 的博客给了更系统的版本。VFS-Bench 1.0 用 200 个任务对比 MCP 和虚拟文件系统加 CLI，平均 token 降 52%，pass@1 从 77.6% 升到 81.6%。

对谁有用，分三种人。

写 agent 的：不用给每个服务写适配层。一次挂载，工具就是命令。协议层没动，后端还是原来那个 MCP server。

用 Claude Code、Codex 这类 CLI agent 的：工具直接进 shell。 `grep` 一下帮助文本、 `jq` 一下输出、写进脚本跑批处理，都不用额外封装。

做沙箱和评测的：只读挂载本身就是一道围栏。能执行挂载工具的进程才拿得到后端凭证，权限边界比在 prompt 里讲规矩实在。

普通用户不用关心这些。工具多了之后，token 账单和选错工具的概率都会降。

## 工程上怎么做的

Rust workspace，5 个 crate。三个二进制： `mcpfs-fusefs` 管本地挂载， `mcpfs-virtiofs` 管虚拟机， `mcpfs` 是 guest 里的助手程序。

本地用 Linux FUSE。要给 VM 用，就走 vhost-user virtio-fs，QEMU 加一个 device，guest 里 `mount -t virtiofs -o ro mcpfs /mnt/mcp` 。

多 server 可以挂一起。合并后的 `tools/` 、 `resources/` 、 `skills/` 里有全部条目。重名工具带 server 前缀，比如 `tools/docs:search` 和 `tools/local:search` 。

工具本身是 Bash 脚本。打开看注释，名称、描述、schema 都在里面， `--help` 打印同一份信息。调用走 ioctl，读脚本不会触发工具执行。

缓存按 server 算。最多 256 条、16 MiB，默认 30 秒 TTL。每次工具调用清掉该 server 的资源缓存。

## 代价

只读。发现结果是挂载那一刻的快照，新增工具得重新挂。

catalog 超过预算就直接启动失败。所有 server 共用 64 MiB，挂载前就把目录处理完。

每次工具调用仍然是一次 MCP 请求。协议没变，只是接口换了。

权限被摆到台面上。能执行挂载工具的进程，等于拿到后端的 MCP 凭证。Gemini 3.8 Flash 在 MCP-Atlas 上的指令违规率是 50%，GPT-6.1 Sol 是 2%。策略能拦下这些命令，越界搜索在文件系统里更容易发生。

仓库自己写了：开发者演示，非生产可用。只挂可信的 server。慢的或坏的 server 会拖慢同一个挂载点的启动。

## 现在要不要用

不过该项目刚刚开始，还属于实验品，不要盲目搬上生产。

当参考实现读最划算。看它怎么把 MCP 的语义翻成文件名、xattr 和三个 ioctl，这套思路能搬到别的地方。

想上手试，先挂文档类、只读类的 server。跑在你自己的机器上，用 `examples/fuse-single/run.sh` 那个 Python fixture 起步。

仓库：https://github.com/openai/mcpfs

关注公众号回复“进群”入群讨论

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过