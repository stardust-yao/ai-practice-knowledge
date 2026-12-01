---
title: AgentTeams 更新：一键部署自动化 AI 研发团队
date: 2026-11-30
source: https://mp.weixin.qq.com/s?__biz=MzcwOTMzMTQyMA==&amp;mid=2247517603&amp;idx=1&amp;sn=03aeab191871dee15f0ada2688240a5d
account: 阿里巴巴中间件
fetched_at: 2026-12-01 18:00:04 CST
article_id: 03aeab191871dee15f0ada2688240a5d
---

凝华、翼严 2026-11-30 17:35 浙江

  
  
*[图片]*

  
团队可从 GitHub Issue 开始，分工完成分析、开发和独立测试，交付测试报告与待审核 PR。

  
Vibe Coding 缩短了从想法到代码的时间。要让编码提效延伸到整个研发周期，还要做好需求确认、开发与测试之间的交接，以及最终验收。以一个 PR 为例，测试人员需要拿到明确的验收标准和待测提交，审核时也需要确认测试结果对应最终送审的版本。任务、产物和验证结果能否及时交接，直接影响需求的交付周期。

**AgentTeams v1.2.9 现已发布，新增一键部署 AI 研发团队，配套 Dashboard v1.4.4。** 团队可从 GitHub Issue 开始，分工完成分析、开发和独立测试，交付测试报告与待审核 PR。任务系统按依赖推进派发和交接，用户负责确认需求、审批工具调用并决定是否合并 PR。

**一键部署 AI 研发团队**

研发小队是本版提供的协作示例，帮助用户体验从 GitHub Issue 到待审核 PR 的流程。在 Dashboard 的「团队」页面选择「部署开发小队」，填写小队标识和 GitHub 仓库。Manager 核实仓库访问权限后，创建四个 Codex Agent 并分发各自的角色技能。「统一模型」可选填，留空时使用集群默认配置。

*[图片]*

*在团队页配置仓库并部署研发小队。*

Leader 默认每 30 分钟对仓库执行一次只读巡检。发现新 Issue 后，经团队管理员确认再创建任务。推送代码和创建 PR 需要相应授权。

小队按四个角色分工。**研发 Leader** 拆解任务、定义节点依赖并汇总交付结果。**Issue 分析员** 梳理需求和影响范围，明确验收标准。**开发工程师** 实现需求并提交草稿 PR。**测试工程师** 设计用例，对草稿 PR 的指定提交独立验收并出具报告。

*[图片]*

*[图片]*

*任务依赖图显示并行节点及独立测试的推进顺序。*

*[图片]*

*Leader 在发起会话回告验收结果，附上测试报告和待审核 PR。*

本版在 QwenPaw、Hermes、DeepSeek Harness 和 Claude Code 上验证了这条交付流程。

**备注**

实际项目可以沿用这套协作架构，按需调整角色提示词与技能，例如补充架构设计规约、细化研发规范、提供项目专用的测试报告模板。

**任务状态机与交付机制优化**

**Leader 定义任务节点。** 在 v1.2.9 中，Leader 先在任务房间明确目标和验收标准，再定义执行节点、负责人和依赖关系。

**任务系统推进流程。** 计划确定后，系统根据节点状态、依赖和验收结果派发就绪节点，并交接已确认的输入与产物。执行 Agent 负责接单、执行和反馈，向系统提交结果、产物或异常信息。

**Leader 处理异常并负责总体验收。** 节点失败、阻塞、验收未通过或需求变更时，Leader 介入调整后续安排，必要时组织返工。需求调整沿用原任务，返工保留产物版本和审核原因。执行中断后，系统依据已完成的阶段和已保存的工具回执恢复，外部操作结果待核实时保留相应状态。整体验收完成后，Leader 将结论和选定版本的文件回传到发起会话。

*[图片]*

**执行控制、主动提醒与人工审批**

**原生 Steer。** 在私聊中，支持原生 Steer 的 Harness 可将补充文本送入正在运行的会话，已启动的工具可继续运行。QwenPaw 和部分媒体输入采用中断后续接的方式。「停止」操作用于取消当前执行。

**上下文驱动的主动提醒。** Manager 或 Leader 可以结合团队进展、对话上下文和用户关注事项，将相关更新推送到助手会话。通用助手默认每三小时检查一次，仅在发现相关更新时发送提醒。用户可调整检查频率或关闭提醒。

**统一人工确认与工具审批。** Dashboard 使用统一卡片呈现「等待回答」和「等待审批」状态。Agent 需要补充信息时发起提问，工具调用需要授权时发起独立审批。用户答复与审批决定分别记录，Agent 根据对应回执继续执行。

**运行时支持与内存优化**

Claude Code 加入默认发布镜像，支持 Manager、Leader 和 Worker 角色。DeepSeek Harness 纳入本版正式发布，Dashboard v1.4.4 已将其列为常规 Worker 运行时选项。Dashboard 新建和切换 Manager 时提供 QwenPaw、Hermes、DeepSeek Harness、Codex 和 Claude Code。Controller 的 Manager 配置还接受 OpenHuman 和 OpenClaw，OpenClaw 沿用 v1.2.8 兼容镜像。

在同一台 Docker 虚拟机的四组本地对照中，Embedded 一体化部署的工作集加交换空间减少 **363.5–557.5 MiB**。单 Worker 的启动占用降幅为 **QwenPaw 34.2%、Hermes 29.6%、DeepSeek Harness 54.2%**。整套部署数字对应空闲和存储负载采样，Worker 百分比对应单实例启动窗口。 测量记录

**按任务和 Agent 查看执行过程**

**任务 Trace** 汇总同一任务的时间跨度、模型与工具调用及 Token 用量，可按参与的 Agent 切换时间线，从任务整体定位到具体执行环节。

*[图片]*

*按 Task ID 查询可查看任务的总时间跨度、Token 用量、各 Agent 的用量占比和执行时间线。*

**通用 Trace** 可按团队、Agent、运行时和时间范围筛选，分页查看模型与工具的调用次数、失败次数和 Token 用量。打开单条 Trace 后加载瀑布图，步骤详情按需显示已采集的输入和输出。

*[图片]*

*通用 Trace 列表支持按团队、Agent、运行时和时间筛选。*

*[图片]*

*打开单条 Trace 的瀑布图，可查看模型和工具调用在时间线上的位置和耗时。*

部分 Hermes 任务阶段的 Trace 缺少团队标识，按任务查询时可能漏掉这些阶段。 v1.2.9 发布说明

**MCP 工具与模型健康探测**

- **MCP 大文件处理。** QwenPaw、Hermes、DeepSeek Harness、Codex 和 Claude Code 支持将工具返回的大文件暂存在 Worker 本地，并向模型传递文件引用。需要交付给下游 Worker 或用户的文件通过任务产物提交。
- **模型健康探测。** 支持健康探测的 Harness 使用实际配置的模型及其原生协议执行探测。Dashboard 分别展示进程状态与模型探测结果，旧镜像缺少探测能力时显示「未知」。

**Dashboard 交互优化**

**PDF 与 PowerPoint 分页预览。** 聊天附件、个人文件、工作区文件和任务产物中的 PDF、PPT、PPTX 均可在 Dashboard 内打开预览。查看验收报告或演示文稿时，可通过上下页按钮、滚轮或侧边页面导航翻页。

*[图片]*

*在示例对话中打开 John Yang 等人的《SWE-agent》论文，右侧显示 PDF 分页预览。*论文原文 · CC BY 4.0

*[图片]*

*在示例对话中打开 PowerPoint 附件，右侧显示分页预览。*

**从首页发起对话。** 已有助手会话权限的用户，可在工作区首页直接向 Manager 发送消息，发送成功后进入对应会话。

**统一 Agent 设置。** Manager 与 Worker 使用一致的设置界面，可查看和选择模型连接。对于支持 MCP 审批的运行时，可在管理 MCP 服务时直接设置工具审批策略。

**安装与升级**

AgentTeams v1.2.9 与 Dashboard v1.4.4 的发布镜像支持 Linux amd64 和 arm64。Dashboard 提供独立入口和 Higress 统一入口两种镜像。全新部署默认使用 Higress 统一入口，Manager 默认使用 QwenPaw，Worker 默认使用 Codex。

准备好容器运行环境后，使用以下命令全新安装。两条命令均显式指定本次发布的 Core 与 Dashboard 版本。

**macOS / Linux**

```
curl -fsSL [https://agentteams.cloud/install.sh](https://agentteams.cloud/install.sh) | \
  AGENTTEAMS_VERSION=v1.2.9 AGENTTEAMS_DASHBOARD_VERSION=v1.4.4 bash
```

**Windows PowerShell**

```
$env:AGENTTEAMS_VERSION = 'v1.2.9'
$env:AGENTTEAMS_DASHBOARD_VERSION = 'v1.4.4'
& ([scriptblock]::Create((iwr -UseBasicParsing [https://agentteams.cloud/install.ps1).Content))](https://agentteams.cloud/install.ps1).Content)))
```

已有部署可按保留数据升级流程升级至本版，沿用现有入口、模型连接、运行时、凭据和工作区数据。使用固定版本或自定义镜像的部署，可在升级前核对目标镜像与版本配置。 安装与升级说明

安装完成后，访问向导提供的 Dashboard 地址并配置模型。在「团队」页面部署研发小队，选取一个验收标准明确的 Issue，并在任务房间跟踪开发、测试和验收进展。

**加入 AgentTeams 开源社区**

欢迎在社区分享 AI Agent 研发协作实践，讨论 Harness 与工具接入，也可以通过 GitHub 提交问题反馈或参与开源贡献。

*[图片：微信社区群与钉钉社区沟通群二维码]*

[阅读原文](https://agentteams.cloud/community/)

[跳转微信打开](https://wechat2rss.xlab.app/link-proxy/?k=4bb79fe0&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzcwOTMzMTQyMA%3D%3D%26mid%3D2247517603%26idx%3D1%26sn%3D03aeab191871dee15f0ada2688240a5d)
