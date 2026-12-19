---
title: DeepSeek Harness 最实用的 8个神级插件来了！
date: 2026-12-18
source: https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&amp;mid=2247731772&amp;idx=1&amp;sn=1fe7f223fffd4dad1561467d49e4aabe
account: Datawhale
fetched_at: 2026-12-19 18:00:06 CST
article_id: 1fe7f223fffd4dad1561467d49e4aabe
---

原创 Datawhale 2026-12-18 23:36 浙江

  
  
*[图片]*

  
  
Datawhale干货

**插件：DeepSeek Harness**

四个月前，DeepSeek 刚把自家的 Agent 执行框架 **DeepSeek Harness**（简称 DSH）开源出来时，很多人只把它当成一个本地跑模型的网页脚手架。当时我们第一时间写过[安装教程](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247725248&idx=1&sn=0c8e38c40f227dcd27d8106827bb9683&scene=21#wechat_redirect)和 Cordis 微内核解析，文末还专门提了一句：框架刚发，社区插件还在起步。

*[图片]*

没想到短短一百二十天，这个生态彻底长成了庞然大物。截至 12 月中旬，deepseek-ai/deepseek-harness主仓库在 GitHub 上已经狂揽 **29.5 万星**，社区精选目录 awesome-dsh-plugin 收录的插件突破 **8,200 个**，可视化市场索引的社区包更是超过 1.2 万个。

所以，我们整理了 8 款值得安装的 DeepSeek Harness 开源工具，其中包括 7 个实用插件，以及一款能让 DeepSeek Harness 直接跑在手机上的开源客户端。

每款工具的使用场景和安装方法都整理好了，大家可以按需选用。文末还附了一张版本速查表。

一、DeepSeek Harness 的插件市场

面对这么多的 DSH 插件，怎么找到自己需要的那一个？

有人专门为此做了一个插件，叫 `dsh-market`。哪怕不知道插件名，也能直接在聊天框里告诉它你想做什么。

开源仓库：`dsh-market/dsh-market`（14,761 星，MIT 协议）

*[图片]*

安装时，在桌面版或网页版左侧的「插件 → 添加插件」里输入 `dshmarket`，注意包名中间没有短横线。网页版也可以用下面的命令，装完重启 `dsh web` 即可。

dsh plugin --profile web add dshmarket

启用后，点开左侧的「插件」，就能看到「插件市场」。大部分前端和工具插件点一下安装，刷新网页就能生效。

*[图片]*

比如，你希望 Agent 跑完任务能提醒你。在聊天框里输入 `/find-plugin 能在任务跑完时给我发通知的插件`，模型就会从目录里筛选插件，给出推荐理由。筛选过程不会占用主对话的上下文。

点「确认安装」前，建议先展开「它会做什么」。`dsh-market` 会列出静态扫描发现的文件读写、联网请求和命令执行等行为，默认不运行第三方插件的构建脚本。即使没扫出问题，也不能保证插件安全。万一装了不兼容的插件导致程序启动时闪退，崩溃恢复页会标红报错的插件，点一下就能停用。

*[图片]*

二、把聊天界面变成开发工作台

用 DeepSeek Harness 写代码，想看 Agent 改了哪几行、后台还跑着几个任务，常常得切回 VS Code 或系统终端。`dsh-better-sidebar` 把这些信息放到了聊天页的右侧和底部。你也可以随时切回原版界面。

开源仓库：`omdsh-dev/DSH-better-sidebar`（5,489 星，MIT 协议）

*[图片]*

仔细看下图，左边的对话已经显示「Completed」，右下角却还有两条命令在跑。点开右侧的 `Tasks` 页签，顺着任务树就能看到主 Agent 把活分给了谁，还有哪些子任务没跑完。

*[图片]*

切到文件与版本管理页签，文件树会用颜色标出 Git 状态。你可以用内置的 CodeMirror 编辑器就地修改和保存文件，也能实时预览 Mermaid 图。Git 面板里的多泳道提交图（Git Graph）是只读的，不用切分支就能点开历史提交查看代码 Diff，还能单独筛选「本轮 AI 改动」。「线索收集」面板可以把本地文件、飞书文档和 GitHub 资料打成 `.cluepack` 资料包，跨会话直接 `@` 引用。

*[图片]*

装侧边栏前，先看一下 DeepSeek Harness 的版本。如果是 `0.3.0-rc.1+`，可以直接运行下面的命令。

dsh plugin --profile web add dsh-better-sidebar@latest

如果还在用 `0.2.2-rc.3+`，把命令末尾的 `@latest` 换成 `@0.33.0`。使用 `0.2.1-rc.1` 到 `0.2.1-rc.5` 的用户需要锁定 `dsh-better-sidebar@0.28.2`。装完按 `Ctrl+Shift+R`（macOS 按 `Cmd+Shift+R`）硬刷新浏览器。

三、手机版 DeepSeek Harness

`dsh-Go` 是一款独立的手机客户端，支持 Android、iOS 和鸿蒙。除了远程连接电脑，它也能在手机上直接运行 DeepSeek Harness。

开源仓库：`ccch1mneyyy/dsh-Go`（54,575 星，AGPL-3.0 协议）

*[图片]*

在手机上运行。预留约 1 GB 存储空间，就能在手机上运行 DeepSeek Harness `0.3.0-rc.1` 引擎。比如把月度账单 CSV 交给它，手机就能跑 Python 算出各类花销的占比，生成 Excel 表格和趋势图。

远程连接电脑。不用在手机上装引擎，点开「切换主机」，通过 SSH 或加密通道连上电脑。下图里，用户在手机上发了一句「登录按钮连点会重复提交，帮我修一下，顺便补个测试。」这次任务用时 35 秒，电脑上的 Agent 改了两个文件，12 项测试全部通过。在手机上点「查看改动」就能看具体改了哪几行。

*[图片]*

在手机上安装 `dsh-Go`，请从项目的 GitHub Releases 页面下载。Android 可以直接安装 `arm64` APK，iOS 和鸿蒙需下载未签名包自行签名。

想远程连电脑，又不想折腾公网 IP 和路由器端口转发，可以在电脑上装配套插件 `ds-harness-remote`（`liguobao/ds-harness-remote`，4,648 星）。它支持基于 Noise IK 的端到端加密 P2P 直连，也能接入本机的 Codex、Claude Code 和 Cursor 工作区。

下面这条命令在电脑端运行，用来安装远程插件。

dsh plugin --profile desktop add -w ds-harness-remote

手机开启系统级屏幕操控权限时，务必保留默认的密码与支付页面拦截保护。

四、接入微信、飞书和钉钉

如果只是想在手机上发个任务、处理审批，可以省去装客户端这一步。给电脑上的 DeepSeek Harness 装上 `dsh-im`，就能在常用的聊天软件里和 Agent 对话。

开源仓库：`xmanrui/dsh-im`（4,095 星，MIT 协议，获 DeepSeek Harness 官方赞助）

*[图片]*

目前支持九种渠道，包括微信、飞书、钉钉、企业微信、QQ、Slack、Telegram、Discord 和 WhatsApp。

*[图片]*

以飞书为例，在群聊里 `@机器人` 提需求，机器人会自动创建话题，绑定一个独立会话。在话题里追问，不用反复 `@` 它。把群聊记录「合并转发」给它，最多能自动展开 100 条，作为引用资料读取。任务进度会在同一张卡片上更新。遇到需要审批的命令，在手机或电脑网页端点「批准一次」就能继续。

安装时认准完整包名 `@xmanrui/dsh-im`。下面是网页版的命令，桌面版把 `web` 换成 `desktop`。装完重启 DeepSeek Harness，就能在左侧或设置页看到「IM 机器人」入口。

dsh plugin --profile web add -w @xmanrui/dsh-im

五、让纯文本模型也能看懂图片

做前端时，弹窗的位置偏了一点，贴张截图往往比打字描述清楚得多。可手头的模型只接受文字，怎么办？

`dsh-vision-toolkit` 可以把截图交给另一个能看图的模型处理，再把结果传给正在写代码的模型。

开源仓库：`Anionex/dsh-vision-toolkit`（958 星，MIT 协议，dshfind 评分 94 分）

*[图片]*

装好 `dsh-vision-toolkit`，在「设置 → 视觉工具」里配好视觉模型凭据。回到网页版粘贴截图，右下角的模型栏会自动切到带 `(Vision Toolkit)` 后缀的模型。内置的 `vision-skills` 会引导 Agent 按需调用长截图 OCR、坐标定位、局部裁剪或像素级比对工具。你也可以给它一张手绘草图，让它照着搭出前端页面。

*[图片]*

如果本机没有 Python 3.11 或更高版本，插件首次启动时会自动从国内镜像下载约 35 MB 的独立运行环境。桌面版用户不要在系统自带的终端里执行下方命令。请从系统托盘打开「Open DSH Terminal」，把命令中 `--profile` 后面的 `web` 换成 `desktop`，再执行这条命令。

dsh plugin --profile web add @anionex/dsh-vision-toolkit

六、长对话的 Token 优化神器

在同一个会话里反复改代码，每一轮都可能带上前几轮的工具输出。等上下文窗口快满了才一次性压缩，容易丢掉细节，还可能影响前缀缓存的命中率。累计下载超 370 万次的 `billion-context` 让模型边做边整理。做完一个步骤，就可以用 `compress` 把过程折叠成摘要。后来要核对某一行代码，再用 `decompress` 恢复原文。插件还提供了 `search_context` 和 `acp_status` 两个工具。

开源仓库：`ranxianglei/billion-context`（9,395 星）。另有配套诊断插件 `bowenliang123/dsh-context`（5,822 星）。

*[图片]*

下图记录了一次长会话。509 次请求实际输入了 28.8M Token，面板显示压缩节省了 63.3M Token。按这两个数估算，原本要输入 92.1M Token，这次省了约 69%。截图时，上下文只占 869K 窗口的 5%（41K），缓存命中率为 96.0%。

*[图片]*

安装 billion-context 时请使用下面的 npm 包名。填 GitHub 仓库地址会装到未编译的源码。插件启用后会关闭 DeepSeek Harness 自带的自动压缩，不会改动或删除本地磁盘上的原始对话历史文件。

dsh plugin --profile web add billion-context

要看哪些内容占用了最多的 Token，可以搭配 DeepSeek Harness 官方推荐的诊断插件 `dsh-context`。网页版运行 `dsh plugin --profile web add dsh-context`，就能在侧边栏查看 Token 用量分布和缓存命中率。

*[图片]*

七、给 DeepSeek Harness 加上长期记忆

`billion-context` 能让你在同一个会话里接着聊。可第二天新开会话，之前定下的项目规矩还得再讲一遍。`dsh-mnemon` 可以把这些约定保存下来。编码偏好和常用约定放在常驻的运行时记忆（`USER.md` / `MEMORY.md`）。设计文档归入按需检索的项目档案，线上故障和架构决策则存进带实体图谱的记忆空间。

开源仓库：`omdsh-dev/dsh-mnemon`（1,259 星，MIT 协议）

*[图片]*

想知道 Agent 这次用到了哪条记忆，看回复下方的「回合记忆栏」就行。点进去能查看、修改记忆，遇到值得留存的结论，点大脑图标就能去重保存。实验性的「技能管理」模块还可以复盘历史对话，自动改写 `SKILL.md` 并跑完回测交给你审核。

*[图片]*

安装与避坑：在插件页输入 `dsh-mnemon` 安装并启用（或 `dsh plugin --profile web add dsh-mnemon`）。需要在本地使用记忆图谱，再用下方命令安装配套 CLI。注意别把包里的 `insert` 块重复粘进 Profile 配置，否则设置无法保存。

npm install --global @mnemon-dev/mnemon

八、归藏开源的 AI 设计工作台

同一篇文章，发公众号需要封面，拿去做分享还得排成 PPT。归藏开源的 `dsh-guizang-design` 把这些工具放进了 DeepSeek Harness 的侧栏，做出来的作品可以沿用同一套版式和配色。

开源仓库：`op7418/dsh-guizang-design`（1,261 星，AGPL-3.0 协议）

*[图片]*

点开「歸藏设计」，首页就能找到四个创作入口。除了横向翻页的网页 PPT（`/guizang-ppt-skill`），还可以做小红书 3:4 组图和公众号 21:9 头图（`/guizang-social-card-skill`）。

想把文章排成网页，再导出 PDF 或长图，可以用 `/guizang-page-skill`。另外，`/humanizer-zh` 可以帮你删掉稿子里的套话，侧栏里的「语气档案」（`/guizang-voice`）能从你过去的消息里提炼表达习惯。

*[图片]*

比如，用「一篇文章，三种出口」工作流处理同一篇稿子，就能生成风格一致的网页、小红书组图和公众号封面。作品会自动存进「我的作品」，下次点「做同款」就能沿用这套版式。

三个视觉工具共用一套配色和字号，内置 6 套杂志风与 4 套瑞士风主题。输入品牌色后，插件会结合 OKLCH 和 WCAG 对比度要求调整配色。想在对话里画草图、改图或连接本地 ComfyUI，还可以搭配社区插件 `dsh-image-gen`（2,125 星）。

安装归藏的设计插件，要求 DeepSeek Harness 版本在 `0.2.1-rc.2` 及以上、`0.3.0` 以下。桌面版用户请勿使用命令行安装，直接在侧栏「插件 → 添加插件」填入 `dsh-guizang-design` 启用。自建 `dsh web` 可用下方命令安装。首次导出 PNG 卡片若提示缺浏览器，补跑 `npx playwright install chromium` 即可。

dsh plugin --profile web add dsh-guizang-design

写在最后

8 款工具安装速查表

选好要装的工具，先看一下自己用的是桌面版还是网页版。DeepSeek Harness 正从 `0.2.x` 向 `0.3.0-rc` 过渡，用旧版本的同学尤其要留意侧边栏的版本要求。

*[图片]*

动手做一个自己的插件

比如，你常常要把写得好的提示词复制到同一个文件里，想把这一步也省掉。要是在插件市场里没找到合用的工具，可以新建一个会话，切到 DeepSeek Harness 的创造模式（Creator Mode），试试这段提示词。

帮我写一个轻量的本地 DSH 插件并挂载到当前 web profile：

注册一个 /save-prompt 斜杠命令，每次我在命令后面跟一段话，就自动附上当前日期和工作区名称，追加保存到 ~/.dsh/my-prompts.md 文件里，方便我随时攒好用的提示词。

等 Agent 把插件写好并装上，就可以在对话框里试试了。

大家平时用 DeepSeek Harness，还装了哪些好用的插件？欢迎在评论区分享一下

*[图片：图片]*

**一起“点****赞”****三连**↓

[跳转微信打开](https://wechat2rss.xlab.app/link-proxy/?k=16f2f5af&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIyNjM2MzQyNg%3D%3D%26mid%3D2247731772%26idx%3D1%26sn%3D1fe7f223fffd4dad1561467d49e4aabe)
