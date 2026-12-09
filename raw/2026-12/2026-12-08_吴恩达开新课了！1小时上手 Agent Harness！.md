---
title: 吴恩达开新课了！1小时上手 Agent Harness！
date: 2026-12-08
source: https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&amp;mid=2247731266&amp;idx=1&amp;sn=462262d99f812a4899628c8b2e7c8d77
account: Datawhale
fetched_at: 2026-12-09 18:00:04 CST
article_id: 462262d99f812a4899628c8b2e7c8d77
---

原创 Datawhale 2026-12-08 23:53 浙江

  
  
*[图片]*

  
  
Datawhale干货

**授课：吴恩达教授**

吴恩达教授又出重磅新课了！还是亲自授课，甚至连实操课都配了个「AI 吴恩达」当导师！

刚刚，人工智能著名学者、斯坦福大学教授吴恩达在社交平台 X 上重磅宣布：联合前 Amazon AGI 团队负责人 Rohit Prasad，在 DeepLearning.AI 正式上线官方入门短课——《Agent Harness Engineering》，由两人亲自共同授课。

这门课直接基于两人此前开源、一周狂揽 1.1 万 Star 的爆火项目 OpenWorker背后的核心底座（OpenWorker Harness SDK）。只要 1 小时（63 分钟），围绕一个「本地文件整理器」，就能亲手搭出真正能干活、有安全边界、还记得住你习惯的 AI 智能体！

*[图片]*

课程链接：[https://www.deeplearning.ai/courses/agent-harness-engineering](https://www.deeplearning.ai/courses/agent-harness-engineering)

大模型本身只会生成文本，想让它主动读文件、调工具、并在关键步骤停下来问人，就得在外面包一层控制代码——这就是 Agent Harness。

《Agent Harness Engineering》课程将带你通过一个本地 `Downloads` 文件整理器，逐一实现搭建智能体最核心的三个环节：

- 主循环与工具调用（Agent Loop & Tools）：走通「请求 → 模型响应 → 工具调用」的完整执行循环，并用官方 Skill（`openworker-harness-builder`）直接驱动编程智能体，基于 OpenWorker SDK 搭出第一版可运行应用。
- 代码级安全拦截（Guardrails）：不靠提示词口头叮嘱，而是在工具调用与返回两道关口加上代码检查——拒绝读取敏感文件、送入大模型前自动遮蔽 API Key、移动机密文件前暂停等待人工审批。
- 偏好记忆与上下文（Memory & Context）：让智能体记住你的个人文件分类习惯，首次询问并保存后，下次运行直接复用；课程大纲同时梳理了常见记忆架构与上下文压缩思路。

*[图片：Image]*

除了 5 节视频课（共 42 分钟），这次最让人眼前一亮的，是课尾全新上线的 Practice Build 实操环境——吴恩达直接把一个「AI 吴恩达」放进了练习室里！

和以前自己手敲代码、对着报错发呆完全不同，练习界面直接拆成了上下两个协作区：下方交给 Coding Agent 去改前后端代码、装依赖、跑测试；上方则是独立盯着进度的 AI 导师 Guide（AI Andrew）——你顺畅推进时它绝不打扰，只在判断你可能卡壳时，才轻轻问一句要不要提示；想找灵感可以随时点 `Hint`，写完了还能直接点 `Check my work`，让「AI 吴恩达」亲自帮你验收作业。

*[图片：Image]*

课程官方定级为入门级（Beginner），全课 63 分钟（5 节视频 + 1 节代码实操 + 1 节评分测验 + 1 篇可选术语表）。因为底层代码可以直接交给 Coding Agent 来写，不用从零手敲框架，只要看得懂基础代码、了解工具调用就能顺畅跟练；配套的 OpenWorker Harness SDK 也已按 MIT 协议完全开源（`github.com/andrewyng/openworker`），云端模型和 Ollama、vLLM 本地模型全都能接。

1 小时出头，又能学 OpenWorker 底层骨架，又能体验一把「AI 吴恩达」一对一陪练，快来学起来吧！

参考链接：[https://www.deeplearning.ai/courses/agent-harness-engineering](https://www.deeplearning.ai/courses/agent-harness-engineering)

*[图片：图片]*

**一起“点****赞”****三连**↓

[跳转微信打开](https://wechat2rss.xlab.app/link-proxy/?k=47561416&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIyNjM2MzQyNg%3D%3D%26mid%3D2247731266%26idx%3D1%26sn%3D462262d99f812a4899628c8b2e7c8d77)
