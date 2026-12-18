---
title: AgentCore + HappyWan：搭建 AI 视频创作团队
date: 2026-12-17
source: https://mp.weixin.qq.com/s?__biz=MzcwOTMzMTQyMA==&amp;mid=2247517814&amp;idx=1&amp;sn=3390dba72136d3443e27e0dab5105d27
account: 阿里巴巴中间件
fetched_at: 2026-12-18 18:00:04 CST
article_id: 3390dba72136d3443e27e0dab5105d27
---

翼严、姜曦 2026-12-17 19:24 浙江

  
  
*[图片]*

  
一句话生成视频，不够满意？试试 AgentCore 提供的 AI 视频创作团队，分镜、拍摄、剪辑等，专业分工，快速提升视频效果。

  
一句话生成视频，不够满意？试试 AgentCore 提供的 AI 视频创作团队，分镜、拍摄、剪辑等，专业分工，快速提升视频效果。

**一条视频任务，是怎么通过 AI 团队交付的**

在 AgentCore 里，你可以直接把拍摄要求发给团队负责人（Leader）。Leader 创建任务，交给视频助手（Worker）执行。Worker 通过 HappyWan Skill 调用百炼，查询生成进度，再把 MP4 交回任务房间，供 Leader 和团队成员验收。

对于产品预告、活动开场或分镜预演，可以先让 Worker 按描述生成一版。团队成员在任务结果里看成片，再在原任务房间提出修改意见。

**跟着做，生成第一段短片**

开始前，准备一个已开通 Team 协作的 AgentCore 工作区，以及有 HappyWan 调用权限的百炼 API Key。创建 Agent、导入 Skill 和配置凭证都在同一个 AgentCore 工作区完成。

1. 创建 Worker

- 登录 AgentCore 控制台，进入目标工作区，打开 **Agent 构建 → Agent → 创建 Agent**，选择 **托管 Harness**。选择工作区可用的 Harness，例如 QwenPaw。
- 将 Agent 命名为 `video-worker`，选择模型连接和模型。这里的模型用于 Worker 理解并执行任务。生成视频时，HappyWan 使用 Skill 配置的 `HAPPYWAN_MODEL_ID`。
- 在系统提示词中填写「你负责生成视频。收到视频生成任务时，除非用户指定不用 HappyWan，否则直接使用 `happywan-video-generate`。缺少 `HAPPYWAN_API_KEY` 时，请用户在 AgentCore 配置凭证。」检查资源和网络配置，确保运行环境支持 Python 3 且可以访问百炼 HTTPS 接口，然后点击 **立即创建**。创建完成后打开 Agent 的 **概览与配置**。

2. 创建 Leader

Leader 负责理解拍摄需求、分派任务和验收成片。已有可用的 Leader 时，可以直接进入第 3 步。若需补充视频分工，可把下方提示词追加到原有提示词中。

- 打开 **Agent 构建 → Agent → 创建 Agent**，选择 **托管 Harness**，例如 QwenPaw。
- 将 Agent 命名为 `video-leader`，选择工作区可用的模型连接和对话模型。HappyWan 技能和百炼凭证只需绑定给 Worker。
- 在 **系统提示词** 中填入下方内容，将 `video-worker` 替换为实际的 Worker 名称，然后点击 **立即创建**。

> 收到视频制作需求后，使用团队的任务工具创建任务，交给 video-worker 执行。把用户要求的画面、时长、画幅和交付格式写进任务，创建后把任务卡发给发起人。请 Worker 在任务房间同步进度，完成后提交可播放的 MP4。收到结果后，核对成片与拍摄要求，符合要求再验收并把结果发给发起人。如果任务受阻，告诉发起人卡在哪一步、需要如何处理。

3. 组建团队

打开 **Agent 协作 → Team 协作 → 团队管理**。如果已有团队，点击 **编辑**，在「团队 Agent 配置」中加入 `video-worker` 并保存。

首次组队时，点击 **创建 Agent 团队**，依次完成以下配置。

- **基本信息**　团队名称可填 `video-team`，团队 Admin 选择自己的工作区用户账号。
- **Team Leader 配置**　将「Leader 来源」设为「选择已有 Agent」，选择上一步创建的 `video-leader`。
- **团队 Agent 配置**　把 `video-worker` 加入团队，点击 **立即创建**。无需重复添加 Leader。
- 打开团队详情，确认「Leader Agent」显示的是所选的 Leader，团队 Agent 列表里有 `video-worker`。后续私聊时，选择这里显示的 Leader。

4. 从 Skill 广场导入 HappyWan

- 在 AgentCore 控制台进入目标工作区，打开 **Skill 管理 → Skill 广场**，搜索 `happywan-video-generate`。在结果卡片上点击 **导入**，再点击 **确认导入**。导入后切换到 **我的 Skill**，确认列表里能看到该 Skill。
- 打开刚创建的 `video-worker`，进入 **概览与配置 → Agent 资产 → 管理 Agent 资产 → Skill**。从可用 Skill 中选择 `happywan-video-generate`，点击 **添加**，选择要关联的 Skill 版本，然后保存。
- 导入的 Skill 有正式版本时，可选 `latest`。调试工作区内容时可选 `HEAD`，需要固定版本时可选择具体版本。保存后，等 Worker 加载配置再创建测试任务。

5. 绑定百炼 API Key

- 在同一工作区打开 **凭证管理 → 创建凭证**。**Key** 填 `HAPPYWAN_API_KEY`，**Value** 填百炼 API Key，然后保存。密钥值只填在凭证管理页面。
- 回到 `video-worker` 的 **概览与配置 → Agent 资产 → 管理 Agent 资产 → 凭证**，从可用凭证中添加 `HAPPYWAN_API_KEY` 并保存。Skill 在 Worker 中通过同名环境变量读取密钥。
- 在 **Agent 资产** 中确认已列出 `happywan-video-generate` 和 `HAPPYWAN_API_KEY`。如果测试使用的运行实例提示待更新，先更新到包含这两项配置的 Agent 版本，再创建视频任务。

首次试用只需配置一个必填变量。百炼 API Key 需与百炼接入地址属于同一地域，使用默认地址时请选择华北 2（北京）的 Key。

环境变量

配置方式

`HAPPYWAN_API_KEY`

必填，作为 Worker 凭证绑定

`HAPPYWAN_BASE_URL`

可选，默认为 `[https://trial.cn-beijing.maas.aliyuncs.com/api/v1](https://trial.cn-beijing.maas.aliyuncs.com/api/v1)`

`HAPPYWAN_MODEL_ID`

可选，默认为 `happywan`，也可设置为 `happywan-prime`

6. 私聊 Leader，让它创建并分派任务

打开 **Agent 协作 → Team 协作 → 连接点**，进入协作客户端。在「聊天」中找到团队的 Leader（本例为 `video-leader`），打开私聊，发送下面这条消息。示例中的时长可按镜头需要调整。

> 请帮我创建一个视频任务，交给 video-worker 用 HappyWan 生成一段 5 秒、16:9 的视频。一只白色纸飞机掠过夕阳下的草地，低机位平稳跟拍，暖色逆光。请在任务房间同步进度，完成后把可播放的 MP4 作为正式结果提交，并注明实际使用的访问地址和模型 ID。

**怎么确认派单成功？** 在私聊中打开任务卡，进入任务房间。查看右侧详情，确认执行人是 `video-worker`，再核对任务描述里的时长和画幅。如果 Leader 只回复了拍摄建议，先到「任务管理」看看是否已有对应任务。若没有，检查团队详情里的 Leader 和 Worker 是否选对，并确认 Leader 的系统提示词已生效。

**也可以手动派单。** 如果只想测试 Worker，打开 **任务管理 → 新任务 → 手动创建**，选择「指定 Agent 执行」，选好团队和 `video-worker`，填写拍摄要求后提交。私聊已生成任务时，无需重复提交。

7. 在任务房间验收成片

- Worker 成功提交生成请求后，进度消息会显示百炼任务 ID。生成结束后，房间里应出现可播放的 MP4。
- 打开正式任务结果，检查视频能否播放、时长是否符合要求，并核对实际的 `base_url` 和 `model_id`。有评审人时，可在结果卡片上完成验收。
- 如果房间一直显示执行中，打开 Worker 消息下的 **查看执行过程**，确认实际调用的是 `happywan-video-generate`，并查看是否已生成百炼任务 ID。

**Tips：遇到缺 Key 或试用限流**

**缺少 API Key。** 在 AgentCore 为 `video-worker` 绑定 `HAPPYWAN_API_KEY`。凭证生效后，在原任务房间回复「已配置」，让 Worker 继续处理。

**试用地址返回 HTTP 429。** 按提示等待重试。如果持续限流，在百炼控制台的 **业务空间管理** 复制专属业务空间的 API Host，将 Worker 的 `HAPPYWAN_BASE_URL` 改为 `https:///api/v1`，并使用有该空间调用权限的同地域 Key。新任务使用新地址，已提交的任务沿用原地址查询。

彩蛋视频

[阅读原文](https://agentcore.console.aliyun.com/)

[跳转微信打开](https://wechat2rss.xlab.app/link-proxy/?k=2edfa90d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzcwOTMzMTQyMA%3D%3D%26mid%3D2247517814%26idx%3D1%26sn%3D3390dba72136d3443e27e0dab5105d27)
