---
title: 基于 OpenViking 搭建的 AI 同事都可以做什么？
date: 2026-12-22
source: https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&amp;mid=2247525864&amp;idx=2&amp;sn=6d4574eb49af997a5f8f1e8455def48d
account: 字节跳动技术团队
fetched_at: 2026-12-23 18:00:04 CST
article_id: 6d4574eb49af997a5f8f1e8455def48d
---

OpenViking 2026-12-22 11:00 北京

  
  
*[图片]*

  
基于 OpenViking 搭建的 AI 同事都可以做什么？

  
重度用 Coding Agent 的人大概都熟悉这画面：屏幕上挂着三四个终端，两个改不同分支，一个跑测试，一个查日志。同时私聊有人问上周定过的方案，oncall 群又来了一条追问。

人能同时盯住的活跃 Agent 会话，上限通常是 3 到 5 个。**今天一个人的生产力越来越取决于能同时驾驭多少个 Agent**，而真正卡住上限的，是在多个窗口间切换的心智带宽。

如果 Agent 能直接待在你平时沟通的群聊里，还记得住团队聊过的事呢？

这就是我们开源 **OpenViking SuperAgent（OVSA）** 的初衷：把本机已有的 Coding Agent 接进飞书、微信、Slack、钉钉等 IM，再挂上 OpenViking 当长期记忆底座。平时在群聊私聊里直接派活，后台多个 Agent 并行推进。

**01 | 为什么是 OpenViking + SuperAgent？**

**OpenViking** 是字节跳动火山引擎开源的 AI Agent 上下文数据库（GitHub 已超 4.3 万 Star）。它用虚拟文件系统统一管记忆、资料和技能，支持分层检索和自动记忆提炼，让跨会话、跨工具共享同一份长期上下文（此前介绍见[《换工具、换 Agent，不换上下文》](https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247522116&idx=1&sn=12549be2892dea3b03f75bb06b9d61c8&scene=21#wechat_redirect)）。

最早我们只打算把本机 Agent 接上 OpenViking 放进群（类似 botmux、cc-connect），但单会话很快遇到两个问题：

• **长任务卡死对话**：一跑测试、查日志，整个会话被占满，群里其他消息只能干等。

• **上下文互相稀释**：几件事挤在同一窗口里，上个任务的日志对眼前全是无关 token，稀释模型注意力，结果每件事都做得更差。

10 月底 DeepSeek 发布《[Super-agent 设计探索](https://mp.weixin.qq.com/s?__biz=MzY4NzM3MTkxOQ==&mid=2247483844&idx=1&sn=1e93a1f1dc5ae0996f9c45794b896495&scene=21#wechat_redirect)》并开源原型，用 **Router + Worker** 补上了并发这一半：轻量的 **Router** 在前台接话、查上下文和派活，读代码、跑测试这类重活交给后台彼此隔离的 **Worker** 并行跑。

但文章也指出，这类系统长周期运行最难卡在**记忆层**：历史全塞上下文会撑爆 token，简单摘要几轮又丢关键数字和出处。

把两者合起来刚好闭环：**OpenViking 负责跨群、跨端、跨模型记住一切，SuperAgent 负责常驻 IM、多 Worker 并发干活，并判断何时开口。**

****

**02 | 用起来是什么体验？七个日常场景**

**场景一：群里派活、多线并发，中途补条件不用重来**

任务跑到一半，群里有人补了句“只看 0.5.8 之后的改动”。Router 会按交付物、话题和引用关系判断归属，确认是对当前任务的补充就直接热注入运行中的 Worker；无关插话则退回 Router 另开任务。

*[图片：飞书文档 - 图片 (17).png]*

开启按任务指定模型后，还能用自然语言给不同任务选 Worker。比如同时让 Antigravity（Gemini 4 Neon）改公众号草稿、Codex 跑回归测试，后台互不阻塞。

*[图片：飞书文档 - 图片 (18).png]*

**场景二：跨群、跨平台、换模型，认知始终连续**

飞书、微信、钉钉、邮件和会议纪要汇入同一个全局会话，持续沉淀到实例独享的 OpenViking 空间。

哪怕 Claude Code 额度用完切到 Codex，新会话也会从 OpenViking 拉回原始对话，接着聊不断片。

*[图片：飞书文档 - 图片 (19).png]*

下午在飞书群里让它查 Python 3.13 报错并开了 PR，晚上微信私聊随口问“下午那个修复合了吗”，不用补背景直接答得上来。

*[图片：飞书文档 - 图片 (20).png]*

问起散落在周会纪要、群聊和客户邮件里的方案决定，也能按出处串出时间线和原话。

**场景三：说话时说重点，不像排障报告一样刷屏**

普通 Connector 把单会话 Agent 直接搬进群。跑完几十轮排查、上下文塞满日志后，就算隐藏了思考过程，它还是容易吐出一整屏带多级标题的排障报告，在群里根本没法读。

OVSA 把干活和说话拆成两个会话：后台 Worker 交完整报告，前台 Router 带着群聊语境提炼后发言，像多了一层编辑。

表达偏好也按人存在 OpenViking 里。主人定过“直接给结论”就收一两句重点，习惯英文的同事自动收英文版。

*[图片：飞书文档 - 图片 (21).png]*

**场景四：大群零 token 旁听，不用 @ 也能在有用时主动开口**

把 Agent 拉进群最怕两件事：爱刷屏、太烧钱。OVSA 把“要不要唤醒模型”和“醒了要不要说话”拆成两道门。

核心研发群开智能判官或全量监听，不用刻意 @。同事商量排期时它一句不插，直到有人问压测还用不用重跑，它查到 0.5.8 改了批量 embedding 还没压过，才带着上周数据主动提醒。

*[图片：飞书文档 - 图片 (22).png]*

千人公告大群则切到仅 @ 唤醒，刷屏完全不调主模型、**零 token 消耗**，但消息照样同步进 OpenViking。几天后私聊问本周有哪些相关通知，它直接结合记忆和本地仓库筛出来。

*[图片：飞书文档 - 图片 (23).png]*

**场景五：懂分寸，也敢放心拉进群**

三个细节决定它常驻群里会不会让人烦：

• **发前重检（Freshness Fence）**：发消息前再看一眼群聊。查资料时若已有同事答完，草稿直接拦下不再刷屏，只给同事点个 👍。

• **人设只听主人，偏好互不串味**：成员偏好独立存储；管全局语气的 `SOUL.md` 只有主人能改，群里其他人无法临时“调教”。

• **权限与隐私隔离**：建定时任务、改配置只认主人；私聊、邮件和纪要绝不带进群；外发邮件先发卡片到主人私聊确认再寄出。

*[图片：飞书文档 - 图片 (24).png]*

**场景六：飞书文档评论区协作，串联会议与群聊**

方案评审常落在飞书文档评论区。OVSA 接入后会连同划线选区、历史回复和正文一起读取：

• **评论短平快**：只给结论和出处，不刷屏；已参与的评论串追问不用反复 @。

• **复杂问题另开新文档**：需要拆架构或列排查步骤时，后台新建结构化飞书文档，自动给评论参与者开权限并把链接贴回原评论。

• **联动会议与群聊**：共享同一份 OpenViking 记忆，文档里问改动缘由，自动补上评审纪要和群里的压测数据。

*[图片：飞书文档 - 图片 (25).png]*

**场景七：300 人答疑群多人同时提问，轻重分流一个不漏**

活跃答疑群常出现几个人同时提问，传统单会话机器人容易只回最后一条，把前面的信息漏掉。

OVSA 的 Router 会把短时间涌入的消息统一打包对账：简单问答秒回，带日志的排查派给后台 Worker，每条回复落回对应提问者，一轮结束有遗漏会自动补齐。

*[图片：飞书文档 - 图片 (26).png]*

**03 | 内部用了一个多月，跑出了什么效果？**

对外开源前，我们在团队内部深度用了一个多月：

• **88% 的群消息主动沉默**：门控上线前，日常实例四天收到 1,670 条群消息，哪怕全量唤醒模型，仍有 88% 主动不发言，这才让它能常驻百人项目群。

• **已经在参与开发自己**：11 月中旬更名后一个月内，`superagent/` 合并了 181 次提交，大量 PR、Review 和排查由我们自己的实例（GitHub: openviking-superagent）完成。

• **多 Agent 协作与跨机接力**：同群多位同事的 Agent 曾把三千字文档从 54 版迭代到 140 版；本机缺内网工具时，把脚本和校验标准交给另一台机器的 Agent 跑完。

• **高强度群聊首响稳定**：12 月初这一周，两个开源群涌入 4,300+ 条消息，OVSA 发出 2,058 条回复，首次响应中位数稳定在 1 分钟内。

**04 | 三步跑起来**

OVSA 采用 **BYOM（Bring Your Own Machine）** 模式，运行在自己的电脑、开发机或容器里，代码与凭证不出本机，直接复用 Claude Code、Codex、TRAE CLI、Antigravity 等订阅。

**第一步，准备 OpenViking**：免部署可开通火山引擎 OpenViking 云服务，本地部署看快速开始文档。

**第二步，一行命令安装**：

macOS / Linux / WSL2：

bash

curl -fsSL [https://openviking.ai/superagent/install](https://openviking.ai/superagent/install) | sh

Windows PowerShell：

powershell

irm [https://openviking.ai/superagent/install.ps1](https://openviking.ai/superagent/install.ps1) | iex

**第三步，私聊定习惯再进群**：按 `ovsa setup` 向导连上 OpenViking 和聊天渠道就能用。打开 `[http://127.0.0.1:3737](http://127.0.0.1:3737)` 可随时回看决策依据、命中记忆和任务进度。

*[图片：飞书文档 - 图片 (27).png]*

**05 | 拓展阅读与开源地址**

背后的完整设计已上线 OpenViking 官网 SuperAgent 专题文档（[https://docs.openviking.ai/zh/superagent/01-overview），涵盖与](https://docs.openviking.ai/zh/superagent/01-overview），涵盖与) DeepSeek 原型对比、跨端记忆连续性、Freshness Fence、Router-Worker 调度、大群消息门控，以及 Prompt 前缀缓存命中率拉回 97%–99% 的排查过程。

项目已开源，点击「阅读原文」可体验，快装起来试试

• 🌟 **GitHub 仓库**：github.com/volcengine/OpenViking（`superagent/` 目录）

• 🚀 **产品页与文档**：openviking.ai/superagent

• 💬 **交流群**：扫码加入飞书 / 微信交流群

*[图片：飞书文档 - 图片 (28).png]*

*[图片]*

[阅读原文](https://openviking.ai/superagent?utm_medium=social%5cx26amp;utm_source=wechat_bytetech%5cx26amp;utm_campaign=ov_superagent_20261222%5cx26amp;ov_target=landing)

[跳转微信打开](https://wechat2rss.xlab.app/link-proxy/?k=ba8c14b2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI1MzYzMjE0MQ%3D%3D%26mid%3D2247525864%26idx%3D2%26sn%3D6d4574eb49af997a5f8f1e8455def48d)
