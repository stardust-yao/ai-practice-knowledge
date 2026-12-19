---
title: 按下回车之后，Agent 到底做了什么？——从 DeepSeek Harness 源码看一次完整执行
date: 2026-12-18
source: https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&amp;mid=2649812211&amp;idx=1&amp;sn=f7a675689d737f06437d4624c8552cf3
account: 腾讯技术工程
fetched_at: 2026-12-19 18:00:06 CST
article_id: f7a675689d737f06437d4624c8552cf3
---

原创 腾讯程序员 2026-12-18 17:44 广东

  
  
*[图片]*

  
一切皆插件、日志即事实

  
*[图片]*

作者：zilongliu

> 你在输入框里敲下一句「帮我改掉 README 里的错别字」，几秒后，屏幕上出现了「改好了」。看起来是一问一答，但这几秒钟里发生了什么？模型是怎么「看到」这个文件的？如果这时进程突然崩溃，这句话还算不算数？如果你过了几天再来追问，模型还记不记得这个文件？这些问题的答案，都藏在模型外面那一层：Harness。本文以 DeepSeek Harness（dsh）的源码为例，先讲清它「一切皆插件、日志即事实」的架构，再跟着这一条消息，探究从按下回车到模型最终回复上屏，中间到底发生了什么。

### 一、什么是 Harness

过去两年，行业的共识正在从「**模型即一切**」转向「**Agent = Model + Harness**」。模型负责推理：读懂问题、决定下一步、写出回答；而 Harness 负责定义 Agent **能做什么、怎么做**：

- 它决定模型每一次请求**看到什么**：系统提示词、历史对话、工作目录、时间、项目约定（`AGENTS.md`）、技能说明；
- 它决定模型**能调用什么**：读写文件、执行命令、搜索网页、派生子 Agent，以及这些工具能并行到什么程度；
- 它决定**边界在哪**：沙箱、审批、超时、循环检测；
- 它决定**事情怎么被记住**：断线重连、进程崩溃、几天后再来追问，会话还能不能接着走。

**DeepSeek Harness（下文简称 dsh）** 是 DeepSeek 开源的 Agent Harness，和其他 Harness 框架相比，它最大的不同在元架构上：

- **一切皆插件（Everything is a Plugin）**。模型适配器是插件，工具注册表是插件，会话日志是插件，连 Agent 主循环本身也是插件（`dsh-agent-loop`），每一个都可以在配置里被替换。
- **会话日志是唯一事实源**。任何进入模型请求的内容，都必须能从会话日志里重建出来。重启、回放、fork、压缩，全部从日志中派生。
- **能力可以整体替换（capability seam）**。每种能力拆成服务定义 、服务提供者 、消费者三个角色，服务定义规定接口长什么样，服务提供者负责真正实现，消费者不关心背后是谁在提供。

这篇文章想从dsh的源码层面把这套架构拆开讲清楚。读完之后，你应该能回答一个问题：

> **在deepseek harness里，用户输入一个问题，到模型最终回复上屏，中间到底发生了什么？**

### 二、dsh 的结构

#### 2.1 仓库总览

要想了解agent内部发生了什么，得先认识参与这次执行的角色。dsh 的仓库是一个 pnpm monorepo，工作区声明在 `pnpm-workspace.yaml`：

```
packages:
  - vendor/*               # 源码内置的 Cordis 框架及其基础库
  - packages/*/*           # 所有能力包：packages//
，统一命名 @deepseek-ai/dsh-
  # The Landlock launcher is developed with its harness consumers but keeps
  # its native build and publication scripts under native/system.
  - native/system          # Linux Landlock 启动器等原生能力
  - native/system/packages/*
  # Product assemblies over the package tier; apps/cli owns the `dsh` bin.
  - apps/*                 # 产品装配：cli（dsh 命令）、web、desktop、desktop-host
  # Private package owning repository-level benchmark dependencies.
  - benchmarks             # 性能门禁
  - website                # 文档站（VitePress）
  # Deploy root of the single-exe build: a pure dependency manifest whose
  # closure is what the exe bundles and what the Python runtime distributes.
  - python/sdk-runtime     # Python SDK 运行时：打包好的 dsh CLI
```
对应到架构上，dsh 自下而上分五层，上层构建在下层之上（代码中：装配层、能力层、内核层都在 **`packages`** 包下）。

分层

位置

包含什么

产品层
`apps/*`
、`python/sdk`

用户直接用到的形态：命令行（apps/cli，即 dsh 命令）、Web 界面、桌面应用、Python SDK

装配层
`packages/bundle/*`
base · web-app · headless · sdk-app · acp-app；profile = 若干 bundle 叠加 + 用户自己的 `cordis.patch.yml`

能力层
`packages//*`
llm · shell · fs · lsp · web · skill · subagent · context · compaction · guard · sandbox · session · mcp · ……

内核层
`packages/core/*`
、`packages/llm/llm`

session · system-prompt · tools · agent · agent-loop · scope，加上 llm

框架层
`vendor/*`
cordis（插件框架）· loader · include · hmr · schemastery

- **框架层**：`vendor/*`下是 Cordis 插件框架及其配套的几个包。dsh 没有通过 npm 依赖它们，而是把源码整体复制进仓库（vendor），以便完全掌控、审计和打补丁。（`vendor/README.md`）
- **内核层**：`packages/core` 定义了 Agent 的骨架：会话日志、提示词装配、工具注册与执行管线、Agent loop 等。这里的内核指的是**其他插件都依赖的公共服务**，它们同样**都是插件**，同样可以在配置里被替换。包负责什么服务键`core/session`只追加的 `SessionEvent` 日志与内存存储`ctx.sessions``core/system-prompt`提示词段落与工具 schema 的装配`ctx.systemPrompt``core/tools`作用域化的工具注册表与带守卫的执行管线`ctx.tools``core/agent``Agent` 接口、存活 Agent 注册表、`agent/*` 事件`ctx.agents``core/agent-loop`上述能力的驱动器（ReactLoopAgent）`ctx.agentLoop`
- **能力层**：除了 `packages/core` 之外的其他能力插件，五十来个分组（`packages/README.md` 有完整表格）。具体的能力有：`llm/` 下是各家模型适配器，`shell/` 下是 Bash 命令的本地实现和面向模型的工具，`context/` 下是时间、tmux、`AGENTS.md` 等给模型补上下文的插件。
- **装配层**：`packages/bundle` 负责组装各项能力插件，这一层几乎不写业务代码，主体是一份 **Cordis 配置**。`dsh-base` 是最典型的例子：源码只有一个占位的 export {}，实际内容是一份清单，列着模型适配器、工具、持久化、沙箱与审批、设置、凭据等。
- **产品层**：`apps/*` 命令行、Web 界面、桌面应用这些产品形态，不需要各自实现一套 Agent，只需要选择不同的装配清单即可。比如 Web 界面需要 HTTP 服务，只要在它的装配清单里加上这个插件，不用为 Web 单独改造 Agent。当然，各形态仍然有一层自己的外壳代码，比如 apps/desktop/src 里的窗口管理、快捷键、文件拖拽、崩溃上报、自动更新，这些是桌面应用本身需要的代码，和 Agent 无关。

**装配清单**具体长什么样？看一眼 `packages/bundle/base/cordis.patch.yml`，连**主循环**都只是清单里的一行：

```
- insert:
    - id: llm
name: '@deepseek-ai/dsh-llm'
    - id: session
name: '@deepseek-ai/dsh-session'
    - id: tools
name: '@deepseek-ai/dsh-tools'
    - id: system-prompt
name: '@deepseek-ai/dsh-system-prompt'
config:
        personaPrefix: ''
    - id: agent-loop                # Agent 主循环，也只是一行配置
name: '@deepseek-ai/dsh-agent-loop'
config:
        agents: []
    - id: tool-todo                 # 一个面向模型的工具
name: '@deepseek-ai/dsh-tool-todo'
config:
        allowParallelInProgress: true
```

上层 bundle 按 `id` 覆盖下层的行。例如 `dsh-headless` 的 patch 直接改人设（sp）、关掉热重载：

```
- id: system-prompt
config:
    personaPrefix: >-
      You are a coding agent powered by the {{model}} model.
- id: hmr
disabled: true
```

一个运行中的 `dsh`，就是按profile 的 bundle 顺序依次叠出来的一棵插件树。`dsh --profile web --dump-config` 能把你机器上实际启动的那棵树打印出来，其中**任何一行**都可以被自己的 patch 替换。

一句话概括 dsh 的分层**：框架打底，能力全部以插件存在，产品只是插件的一份装配清单。**

#### 2.2 一切皆插件（Everything is a Plugin）

##### 2.2.1 传统做法：能力都塞进主循环

传统 Agent 框架的核心通常是一个写死的 ReAct 循环：

```
while (true) {
  messages = buildContext(history)        // ← 想加"当前时间"？在这里改
  reply    = await model.chat(messages)   // ← 想加重试、限流？在这里包
  if (!reply.toolCalls) break
  for (call of reply.toolCalls) {
    result = await runTool(call)          // ← 想加审批、超时？在这里插
    history.push(result)
  }
}
```

想增加一项能力，就得**在主循环里塞一个入口**：给 `buildContext` 加一个参数、在 `runTool` 外面套一层 `if`、或者继承 Agent 类重写某个方法。久之会出现以下问题：

- **主循环越来越臃肿**，每个新能力都要改它，改一次就要回归所有能力；
- **能力之间互相耦合**，审批逻辑要知道超时逻辑的存在，上下文注入要知道压缩逻辑的存在；
- **模型到底看到了什么说不清**，因为每个入口都可能在内存里偷偷改一下 messages，事后无从追溯。

##### 2.2.2 dsh 的做法：把插件挂在旁边

官方架构文档的原话是：

> 不存在需要打补丁的特权内核：扩展 dsh 的方式是把插件挂载到其他插件旁边，而各项注册都是effect，会在其插件卸载时撤销。

翻译成大白话就是：想给 dsh 加一项能力，不用去改主循环，写一个插件挂上去就行；插件卸载时，它加进来的东西会自动撤掉。 第一次读到这里时，我脑子里冒出几个问题：一个插件长什么样？插件之间是怎么协作？各个插件是怎么贡献上下文的？

##### 2.2.3 怎么写插件

Cordis 里，一个插件就是一个导出了 `name`、`inject`、`Config`、`apply` 的模块（或者一个 `Service` 子类）。以 `todo_write` 工具为例（`packages/todo/tool-todo/src/index.ts`）：

```
exportconst name = 'tool-todo'
exportconst inject = ['tools', 'sessionProjections']   // 声明依赖的服务
exportconst Config = z.object({                        // 配置在加载时校验，错了直接启动失败
allowParallelInProgress: z.boolean().required(),
})
exportasyncfunctionapply(ctx: Context, config: Config) {
  ctx.tools.register(defineTool({                       // 往工具注册表登记一个工具
name: 'todo_write',
parameters: { /* ... */ },
    execute(args, exec) {
      exec.agent.session.append('todo/write', { todos }) // 结果写进会话日志
return/* ... */
    },
  }))
}
```

挂载过程是：

- **Loader 配置**：分层合并后的 `cordis.yml` 每一行（`id`、`name`、`config`、`disabled`）对应一个插件实例；
- **按服务就绪激活**：`inject` 里声明的服务（`ctx.tools`、`ctx.sessionProjections`）全部存在后，插件才会被 `apply`否则会一直pending；
- 服务声明 `ctx.`：`dsh-tools` 是一个 `Service`，它占据 `ctx.tools`；其他插件只通过这个键找它，所以换掉某个服务的实现，消费者无需改动。

##### 2.2.4 插件之间怎么协作

插件之间通过两类扩展点协作：

- **调用方法**：声明依赖（`inject = ['tools', 'systemPrompt', …]`）后，调用依赖的服务声明：`ctx..method()`比如：`ctx.systemPrompt.context()`、`ctx.tools.register()`、`ctx.llm` 等；
- **监听事件**：主循环和各个服务在关键节点生产事件，插件用 `ctx.on()` 监听。事件有不同的派发模式——`waterfall`（监听器拿到 `next`，可改写、可短路）、`serial`（按序等待）、`emit`（只观察）等。比如：`agent/pre-step`、`agent/request`、`llm/stream`、`tools/pre-execute`、`tools/execute`、`tools/post-execute` 都是 waterfall；`agent/turn-stopping` 是 serial。

**注册即 effect（Registrations are effects）**：注册的内容会跟着插件的生命周期自动撤销，插件执行时经过 `ctx.effect()` / `ctx.on()`，插件卸载时（HMR 热重载、patch 把它 `disabled`、所在 preset 被移除），它注册的段落、工具、监听器会被自动撤销，不需要也不允许手动清理。

**监听事件的例子**：以`time-context`（给模型补当前时间）为例，它**一行主循环都没改**，只是挂了一个 `agent/pre-step` 监听器：

```
// packages/context/time-context/src/index.ts（简化）
ctx.on('agent/pre-step', async ({ agent, turn, step, signal }, next) => {
const decision = await next()                    // 先让下游给出决定
if (decision.kind === 'reject' || signal.aborted) return decision
if (/* 距上次注入不足 refreshIntervalMs */) return decision
return {
    ...decision,
messages: [
      ...decision.messages,                        // 在本步要进入模型的消息末尾
      createUserMessage({                          // 追加一条带来源标记的 user 消息
content: [{ type: 'text', text: `Time sampled while preparing turn ${turn}, step ${step}: ...` }],
source: { kind: 'time-context', form: 'snapshot', sections: [...] },
      }),
    ],
  }
}, { prepend: true })
```

**调用方法的例子：**`harness-dev-context` 则走服务方法，分别往「稳定的系统提示词」和「会变的运行时上下文」里各放一段：

```
// packages/context/harness-dev-context/src/index.ts（简化）
ctx.systemPrompt.section({                     // 进 system prompt：稳定、可被 KV cache 复用
name: 'harness:source',
order: ctx.systemPrompt.getSectionOrder('HARNESS_SOURCE'),
text: HARNESS_SOURCE_PROMPT,
})
ctx.systemPrompt.context({                     // 进运行时上下文：随进程变化的路径与 URL
name: 'harness:source',
order: ctx.systemPrompt.getContextOrder('HARNESS_SOURCE'),
text: `Current DeepSeek Harness implementation checkout: ${JSON.stringify(SOURCE_ROOT)}.`,
})
```

这里插一句：**会变的东西不进 system prompt**。路径、端口、沙箱策略这类进程相关的值放进运行时上下文，system prompt 保持稳定，前缀才能被缓存复用。

##### 2.2.5 插件能往模型请求里放什么

**插件之间不传递上下文**，之所以能把上下文“串”起来，靠的是两条约定：**插件只贡献素材，或者只做决定**（自己写日志的压缩、剪枝和自定义状态是少数例外）**，由主循环（react loop）在固定时机把它们落成会话事件**；上下文再由会话日志的 surface 子集投影出模型可见的消息历史，会话日志既是排序器也是过滤器，是各个插件的汇合点。

把所有扩展点按最终落成哪条会话事件，整理一下，插件能贡献的东西大致有这些：

贡献什么

怎么贡献

最终落成

例子

系统提示词段落
`ctx.systemPrompt.section()``system/message`
harness 身份、人设、各工具的使用指引、`harness-dev-context`

运行时上下文
`ctx.systemPrompt.context()``user/message`
（`source.kind: 'runtime-context'`）

工作目录、沙箱策略、审批策略、子 Agent 委派

提示词变量
`ctx.systemPrompt.variable()`
渲染进段落文本
`{{model}}`
（headless / web 的人设里就用了）

工具
`ctx.tools.register(defineTool(...))``request/header.tools`
；增删时追加 `developer/message`；调用时 `tool/call` / `tool/result`
`todo_write`
、Bash、文件读写、`web_search`

模型调用

在 `ctx.llm` 注册适配器；`llm/stream` waterfall
`assistant/message`
DeepSeek 官方适配器、pi-ai 多厂商适配器、`dsh-llm-retry`

轮次收尾
`agent/turn-stopping`
serial

可补发 `next-step` 让轮次继续
`workspace-changes`
、hooks 兼容插件

持久化状态

扩展 `SessionEventMap`，`session.append()`

自定义会话事件
`todo/write`
不管从哪个扩展点贡献，内容在到达模型之前都必须先成为会话日志里的一条事件（能进入 messages 的只有 surface 节点），也就是说任何一次模型请求的上下文，都能从会话日志里重建出来。

接下来换一个视角：跟着一条消息走，从用户在输入框按下回车开始，看 dsh 怎么把这句话变成模型能看见的上下文，怎么编排工具执行，最后怎么变成屏幕上的那段回复。

### 三、按下回车之后：一条消息的执行过程

#### 3.1 一个例子

我们用 `dsh web` 打开 Web 界面，在一个会话里输入：

> **帮我看看 README.md 里有没有错别字，有就直接改掉。**

然后按下回车。几秒钟后，屏幕上出现了回复：「发现 1 处错别字，『安状』已改为『安装』。」

在用户眼里这是一问一答，但在 dsh 内部，模型其实被请求了**三次**：

- 第一次，模型说：「我先读一下这个文件。」（调用 `read` 工具）
- 第二次，模型看了文件内容，发现第 12 行有错别字，决定修改。（调用 `edit` 工具）
- 第三次，模型看到修改成功，说：「发现 1 处错别字，『安状』已改为『安装』。」（不再调用工具，直接回答）

这个例子里有两个概念要先分清：

- **步骤（step）**：一次模型请求，加上这次请求触发的工具执行。上面的例子有三步。
- **轮次（turn）**：从用户一句话进来，到 Agent 不再有事可做为止。上面的例子是一轮。

一轮可以有很多步，也可以一步都没有（比如消息被插件拦下了）。**harness 的主循环就是开一轮 → 跑若干步 → 结束这一轮。**

#### 3.2 出场角色与全程地图

2.1 节仓库总览里的各层组件，在这次执行中会依次登场：

角色

职责

所在分层

对应的包

会话入口

接住用户输入，把它包装成一条消息

能力层
`api/session-controller`
收件箱（队列）

存放等待处理的消息的队列（下一轮，下一步）

内核层
`core/agent-loop`
主循环

组织轮次和步骤，决定什么时候做什么

内核层
`core/agent-loop`
提示词装配器

把各插件贡献的段落拼成 system prompt 和运行时上下文

内核层
`core/system-prompt`
工具注册表与执行器

每步决定能用哪些工具，执行模型发起的工具调用

内核层
`core/tools`
模型服务与适配器

把请求翻译成模型厂商的协议，流式收回结果

内核层 + 能力层
`llm/llm`
、`llm/*`

会话日志

追加的事实记录，模型看到的一切都从这里算出来

内核层
`core/session`
上下文插件

给模型补充时间、`AGENTS.md` 等背景信息

能力层
`context/*`
守卫插件

工具审批、超时、重复调用提醒、失败重试

能力层
`interaction/*`
、`guard/*`、`llm/llm-retry`

客户端

把结果渲染成对话界面

产品层
`client/*`
、`apps/web`

把这些角色串起来：

```
按下回车
   │
   ▼
   接收消息              消息记入日志、放进收件箱、唤醒主循环
   │
   ▼
┌──► 组装上下文          算出本步能用的工具、拼好提示词、插件补充上下文
│  │
│  ▼
│  调用模型              把本步要给模型看的内容写进日志，从日志算出请求，发出去
│  │
│  ▼
│  接收回复与执行工具    边收边展示；如果模型要调用工具，就执行工具
│  │
└──┤ 有工具调用？── 是：带着工具结果，回到"组装上下文"开始下一步
   │
   否
   ▼
   结束本轮              回复上屏，本轮结束
```

#### 3.3 接收消息：从按下回车到 Agent 开工

用户按下回车，Web 页面把输入发给服务端的**会话入口**。会话入口做三件事：

- **防重复**：每次提交都带一个请求 id，网络重发时，同一个 id 不会被处理两次；
- **检查附件**：如果带了图片，校验格式和大小，存成附件引用；
- **造消息**：把文字和附件包装成一条 `UserMessage`，打上来源标记（这是用户亲手输入的）。

接着消息被交给 Agent 的**收件箱**。收件箱有两条队列：

队列

谁往里放

什么时候处理

下一**轮**队列

用户正常发送的新消息

当前这一轮结束后，独占新的一轮

下一**步**队列

用户在 Agent 运行中插话、插件补充的上下文

当前这一轮的下一个步骤就带上

我们的例子是一条普通新消息，进入**下一轮队列**，然后**唤醒**主循环。此时并没有组装成模型上下文，消息只是登记在案、排队等待。

**为什么这么设计？**

为什么要用队列，而不是直接交给 Agent？因为主循环可能正在忙（正在处理上一轮或上一步）。如果它正闲着，被唤醒后立刻开工；如果它还在跑上一轮，就先记下「有新活」，忙完再从队列里取出来接着做。不管用户连发多少条，每个 Agent 都只有一个主循环按顺序处理，不会同时跑出好几个。

入队还有个细节：收件箱**先往会话日志里写一条队列变化记录，再修改内存里的队列**。这样即使进程在下一秒崩溃，重启后重放日志，排队中的消息也不会丢。

#### 3.4 组装上下文：决定模型这一步能用什么、看到什么

主循环开启新的一轮，在日志里记下第 1 轮开始，然后从收件箱**领走**消息。**领走**这个动作本身也会记进日志，所以重启后，这条消息不会回到队列里再被处理一次。领到消息后，主循环并不急着问模型，而是先**准备素材：**

**模型能用到的工具：**

工具注册表根据当前 Agent 的配置、所选模型的能力、权限模式，算出本步可用的工具清单。在 Web 的标准配置里，这份清单包括 `read`、`edit`、`write`、`grep`、`glob`、`bash` 等。

工具清单**每一步都重新算一次**，而不是会话开始时定死。因为会话中途用户可能切换权限模式、换了 preset，或者某个插件被热重载卸掉了。

**模型能看到的背景信息**

提示词装配器把各插件贡献的内容收集起来，拼成两部分：

部分

内容

特点

system prompt

harness 身份说明、人设（「You are a coding agent powered by the deepseek-flash model.」）、每个工具的使用说明
**稳定**
，很少变化，方便模型服务端缓存复用

运行时上下文

当前工作目录、沙箱策略、审批策略
**会变**
，单独作为一条消息发送，变了才重发

这里能看到**一切皆插件**的实际效果：`read` 工具的使用说明不是写在某个中心文件里，而是 `tool-fs` 插件在注册 `read` 工具的同时，顺手注册了一段名为 `tool:read` 的提示词段落。工具被卸载，它的说明也会跟着消失。

**最后一道关卡：插件「加料」与放行**

素材准备好后，主循环会广播一次 `agent/pre-step`事件：本步打算让这些消息进入模型视野，各插件还有什么要补充或反对的？

这是**唯一一次**插件可以决定本步模型看到哪些新消息的机会。在我们的例子里：

- `agent-instructions` 插件读取项目根目录的 `AGENTS.md`，把内容作为一条消息插在用户输入**之后**；
- 主循环自己把运行时上下文作为一条消息**追加**进去；
- `time-context` 插件发现距离上次报时已超过 10 分钟，在最末尾**追加**一条当前时间；

插件也可以**拒绝**：返回拦截，这一轮就直接结束，一次模型调用都不花。**模型此刻看到的**：依然什么都没有。上面这些都还只是候场的素材：

```
候场中：
  · system prompt（身份 + 人设 + 工具说明）
  · 用户输入："帮我看看 README.md 里有没有错别字，有就直接改掉。"
  · AGENTS.md 内容
  · 运行时上下文（工作目录、沙箱策略……）
  · 当前时间
  · 工具清单：read、edit、write、grep、glob、bash ……
```

**为什么这么设计**

传统框架里，「加时间」、「加项目约定」都要改主循环的 `buildContext`。在 dsh 里，主循环只负责在固定时刻广播一次 `agent/pre-step`，谁想加料谁就挂一个监听器。主循环不知道、也不需要知道有哪些插件在场。

#### 3.5 调用模型：先写日志，再发请求

`agent/pre-step`事件广播完成，插件放行后，主循环在日志里记下**第 1 步开始**，然后按固定顺序做四件事：

**① 先确定找哪个模型。** 根据用户选的模型，绑定对应的模型适配器，问清这条线路的能力（上下文窗口多大、支不支持中途更新 system prompt、失败了怎么重试）。这一步放在写日志之前：如果用户恰好在这时点了取消，日志里什么都不会留下。

**② 把候场素材写进日志。** system prompt 写成一条 `system/message`；用户输入、AGENTS.md、运行时上下文、当前时间，各写成一条 `user/message`，并打上**模型可见的标记（surface）**。**直到这一刻，用户那句话才算真正进入了模型的视野。**

**③ 记下请求配置。** 模型参数和工具清单写成一条 `request/header`。如果工具清单和上一步相比有增减，还会追加一条 `developer/message` 告诉模型新增某工具 / 移除某工具，免得模型调用一个已经不存在的工具。

**④ 从日志算出请求，发出去。** 主循环从日志里挑出所有带**模型可见标记**的事件，按顺序转换成消息列表，加上工具清单，组成一个**冻结**的请求。模型适配器把它翻译成厂商协议（比如OpenAI 的 `/chat/completions`）发出去。

**模型此刻看到的**（第 1 步）：

```
[system]  （harness 身份说明）
          You are a coding agent powered by the deepseek-flash model.
          （read / edit / grep …… 各工具的使用说明）
[user]    帮我看看 README.md 里有没有错别字，有就直接改掉。     ← 用户输入
[user]    （AGENTS.md）本项目文档使用简体中文……                ← agent-instructions
[user]    （运行时上下文）工作目录：/path/to/project ……         ← 提示词装配器
[user]    Time sampled while preparing turn 1, step 1: ……     ← time-context
tools:    read, edit, write, grep, glob, bash ……
```

注意顺序：**先写日志，再从日志算出请求**，而不是先拼好请求、顺手记一笔日志。这就是开篇说的**会话日志是唯一的事件源**在代码里的实现：主循环甚至会校验，发出去的消息列表必须和从日志重新算一遍的结果逐字节一致。

由此带来几个直接的好处：

- **可追溯**：模型在任何一次请求里看到了什么，事后都能从日志精确还原；
- **可恢复**：不管是进程重启，还是几天后重新打开会话，从日志重新算一遍，就能接着上次的状态继续；
- **可压缩**：上下文太长时，压缩插件不去改内存里的消息，而是往日志里追加一条**用摘要替换前面这些的记录**，下次计算请求时自然就变短了，原始记录依然保留。

插件的改写只能发生在写入**之前**（上一节的 `agent/pre-step`）；一旦写入，就是事实。

#### 3.6 接收回复与执行工具：边收边展示，按需调工具

模型的回复以流的形式一小段一小段地回来。每收到一小段，harness 同时做三件事：

- **转发给界面**：用户立刻看到文字一个个蹦出来（打字机效果）；
- **拼装成结构**：把零碎的片段拼成完整的思考内容、正文、工具调用；
- **原样记下来**：带时间戳保存完整的流，日后可以精确回放。

流结束后，完整的回复写成一条 `assistant/message` 进入日志。界面上看到的流式文字和日志里的最终内容来自同一份数据。接下来，主循环只看一件事：**这条回复里有没有工具调用**。

- **有**：交给工具执行器执行，执行完这一步就结束了。模型还需要看到工具结果才能继续，所以主循环会带着结果开始下一步，把 3.4～3.6 节再走一遍；
- **没有**：模型不需要再看新的结果，主循环不再开启新的一步，进入 3.7 节的收尾检查。

回到例子，看三步分别是怎么走的。

**第 1 步：读文件**

模型的回复是「我先读一下这个文件。」，同时带了一个工具调用 `read({ path: "README.md" })`。回复里有工具调用，主循环就把它交给**工具执行器**。每个工具调用都要依次过四道关卡：

关卡

做什么

例子

执行前检查

能不能执行？要不要问用户？参数要不要改？

权限插件按当前模式判定，必要时弹出审批卡片

执行

真正执行工具

超时插件在外面套一层计时，超时就中止

执行后检查

结果要不要拦截？要不要给模型附一句提醒？

重复调用提醒插件发现模型连续第 3 次用相同参数调用同一个工具，就附一条提醒

记录结果

调用开始时记下调用，执行完记下结果
`tool/call`
、`tool/result`

如果模型一次发起多个工具调用，像 `read`、`grep` 这样明确声明**可并行**的会并发执行（默认最多 10 个），其他的一律逐个执行，结果按模型发起的顺序记录。

`read` 执行完，README.md 的内容作为 `tool/result` 写进日志，**第 1 步结束**。

**第 2 步：改文件**

模型调用了工具，就需要看到工具结果才能继续。所以主循环不会结束这一轮，而是开启第 2 步，把 3.4～3.6 节的流程再走一遍：重新算工具清单、重新拼提示词、领走下一步队列里的消息（如果用户在这期间插了话，比如「顺便看看 CHANGELOG」，就在这时进来）、再跑一遍插件加料。这次 `time-context` 发现距上次报时不到 10 分钟，就不再追加。

**模型此刻看到的**（第 2 步）：在第 1 步的基础上，末尾多了两条：

```
[system]    ……（同上，未变）
[user]      帮我看看 README.md 里有没有错别字，有就直接改掉。
[user]      ……（AGENTS.md、运行时上下文、时间，同上）
[assistant] 我先读一下这个文件。→ 调用 read({ path: "README.md" })   ← 新增
[tool]      # 项目名 …… 第 12 行：请先安状依赖 ……                    ← 新增
```

模型读到文件内容，发现第 12 行有错别字，于是调用 `edit` 修改。`edit` 要写文件，执行前检查会按权限模式判定：默认的 `workspace-write` 模式下，修改工作区内的文件可以直接放行。修改完成，结果作为 `tool/result` 写进日志，**第 2 步结束**。

**第 3 步：回复用户**

主循环照例开启第 3 步，这次模型看到的末尾又多了 `edit` 的调用和结果。它确认修改成功，回复「发现 1 处错别字，『安状』已改为『安装』。」，这次**没有工具调用**。

没有工具调用，主循环就不再开启新的一步，转入 3.7 节的收尾检查。要注意，harness 并没有给这条回复打上「最终回复」的标记：它和前两步的回复一样，都只是一条 `assistant/message`，区别只在于它没带工具调用。

#### 3.7 结束本轮：收尾检查与回复上屏

第 3 步的回复里没有工具调用，主循环开始收尾：

- 在日志里记下**第 3 步结束**；
- 如果下一步队列是空的，广播一次 `agent/turn-stopping`：这一轮要结束了，还有插件要说什么吗？这是**最后一次拦截机会**。可以在这里运行用户配置的 Stop 钩子，钩子要求「别停，继续检查一遍」，插件就往下一步队列里放一条消息，本轮于是不结束，接着跑第 4 步（又回到 3.4 节）；
- 确认没有剩余工作，在日志里记下**第 1 轮结束**，原因是正常完成；
- 如果下一轮队列里还有用户排队的消息，主循环直接开始下一轮；否则回到空闲状态。

客户端收到本轮结束事件后，完成模型回答的上屏，用户看到这一轮完成了。harness 内部**没有最终回复这个概念**，只有这一轮结束了。用户看到的回复完成，是客户端根据本轮结束事件和已经收到的内容得出的结论。

### 四、异常恢复：取消、重试与崩溃

前面走的是一条最顺利的路径，实际运行中有几种常见的case，它们的处理方式都建立在同一个前提上：**日志里有完整的事实**。

**1、用户点了停止**

主循环向正在进行的所有工作发出中止信号：

- 模型正在输出：如果已经输出了一些文字，就把这部分保存为一条**被中断的回复**，模型下次能看到自己说到哪了；如果还什么都没输出，只留一份现场记录，不进入模型视野；
- 工具正在执行：不再启动新的工具调用，已经开始的等它跑完、保留结果；
- 本轮记为**已中止**。界面上的停止按钮默认会保留排队中的消息。

**2、模型请求失败了**（网络抖动、限流等）

失败的那次尝试会作为现场记录写进日志（不进入模型视野），然后广播一次 `agent/request-error`。`llm-retry` 插件判断这类错误能不能重试（**目前代码里主要是按错误码识别的，比如 quota 额度不足这类错误不会重试**），能的话记一条准备重试、等待一会儿，然后通知主循环重来。如果不能重试，本轮以**出错**结束，错误信息结构化地记进日志，界面据此展示。

**3、进程崩溃了**

分两层恢复：

- **数据层**：会话日志写入采用**先缓冲、定期落盘**的策略，并在关键位置（每步开始前、每次调用模型前、每个工具执行前）强制落盘一次。所以崩溃最多丢失最后一小段尚未落盘的记录。
- **语义层**：重新加载会话时，harness 会检查有没有**开了头没收尾**的轮次。如果有，就补上缺失的记录：工具调用了但没有结果的，补一条结果未知；步骤和轮次没结束的，补上**因中断而结束**。这样模型下次看到的历史永远是完整的：**有调用必有结果**。

### 五、总结

#### 5.1 四件事，分别发生在哪里

开篇说 harness 负责四件事。走完一遍，可以把它们对回到具体环节：

harness 负责的事

在本次执行中的体现

模型**看到什么**

提示词装配器拼 system prompt 与运行时上下文；插件在 `agent/pre-step` 加料；从会话日志算出模型上下文

模型**能调用什么**

每步重新算工具清单；工具变化时通知模型
**边界在哪**
工具执行的四道关卡：审批、超时、重复提醒；`agent/pre-step` 可以整轮拦截

事情**怎么被记住**

先记账再做事；取消、重试、崩溃都能从会话日志续上

#### 5.2 三条线

一次执行可以看成三条并行的线：

线

包含什么

特点

事实线

消息登记 → 轮次/步骤开始 → system/user 消息 → 模型回复 → 工具调用与结果 → 轮次结束

全部写进会话日志，只追加、按序编号，可回放、可恢复、可压缩

控制线

唤醒与状态通知 · 插件加料与放行 · 工具四道关卡 · 失败重试 · 收尾拦截

进程内的实时协调，不持久化；丢了不影响事实

展示线

实时帧（生成中，快）+ 日志事件（落盘后，准）

客户端拼成对话界面，「本轮结束」到达时收尾

三条线交汇在同一个地方：**会话日志。**

控制线负责做决定：插件可以补充、改写、拒绝、重试，但这些决定只影响写不写、写什么。一旦写进日志，就成了事实，不会被回头修改；即便是压缩，也只是追加一条「用摘要替换前面这些」的记录。事实线就是这本日志本身，主循环每一步都从它算出发给模型的请求。展示线里的实时帧只是为了快，落盘之后，界面以日志里的事件为准。

插件之所以能挂在旁边、不用改主循环，原因就在这里：**主循环只认日志，不关心是哪个插件做的决定**。谁贡献了什么、什么时候贡献的，日志里都有据可查。

#### 5.3 回到开篇的问题

用户输入一个问题，到模型最终回复上屏，中间到底发生了什么？

> 用户按下回车，harness 做的不是把这句话发给模型，而是：**先把它登记成一条可重放的事实**；**每一步都重新决定模型能用什么、看到什么**，插件往本步追加消息，只有 `agent/pre-step` 这一个时机；**把这一步的内容写进日志，再从日志算出请求**；**模型的回复边流回来边展示**，需要工具就执行，再进入下一步；**直到无事可做**，没有工具调用时用「本轮结束」告诉客户端：这一轮完成了。

*[图片]*

*[图片]*

[跳转微信打开](https://wechat2rss.xlab.app/link-proxy/?k=b2ed7249&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYwMjI2MA%3D%3D%26mid%3D2649812211%26idx%3D1%26sn%3Df7a675689d737f06437d4624c8552cf3)
