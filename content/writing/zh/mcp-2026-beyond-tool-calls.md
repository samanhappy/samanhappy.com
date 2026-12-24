---
title: 不止于工具调用：重新认识 2026 年的 MCP
description: 从无状态核心到 Tasks、Elicitation、Events、Skills 与 Apps，以研发 Agent 为例，深入浅出地理解 MCP 新版协议和官方扩展如何协作，以及现实中的能力边界。
date: '2026-12-24'
updated: '2026-12-24'
category: AI Engineering
tags:
  - MCP
  - AI Agent
  - AI Engineering
draft: true
---

如果你对 MCP（Model Context Protocol，模型上下文协议）的印象，还停留在“让 AI 调用 GitHub、数据库或其他外部 API”，那么现在值得重新认识一下它。

2026 年，关于 CLI、Skills 和 MCP 的讨论一直没有停过。CLI 足够简单，Skills 可以传递工作流知识，而早期 MCP 在大规模工具加载、会话管理等方面也确实存在一些工程上的摩擦。

但随着 Agent 从短暂的问答助手，逐步变成能够长时间工作、处理复杂业务的执行者，问题也发生了变化：一个 Agent 如何等待耗时任务完成？如何在遇到风险时请求人的决策？如何在没有用户发消息时响应外部变化？如何获得某个领域的专业工作方法？

最近读到 @yan5xu 的文章[《从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具》](https://x.com/yan5xu/status/2134976432480944478)，其中关于 Agent 工具设计的讨论给了我不少启发。我想从协议本身出发，看看 MCP 正在为这些问题提供怎样的答案。

2026 年 7 月 28 日，MCP [正式发布了重要的新版本](https://blog.modelcontextprotocol.io/posts/2026-07-28/)。与此同时，官方扩展机制也在逐渐成熟。无状态核心、Tasks、Events、Skills、Apps 等能力正在改变我们设计 Agent 应用的方式。

这里需要先区分两件事：**核心协议的升级，和在核心协议之上独立演进的官方扩展。** 本文讨论的是截至 2026 年 12 月 24 日的整体能力，而不是说所有功能都在 7 月 28 日当天发布。

![图 1：MCP 的核心协议与扩展](/images/mcp-2026-beyond-tool-calls-01-overview.zh.webp)

*图 1：MCP 的能力全景（概念示意，非协议分层的规范定义）。*

## 一、从有状态到无状态：让 MCP 更容易走向生产

先从一个对应用开发者不那么显眼、但对基础设施非常重要的变化说起。

在旧版 Streamable HTTP 的有状态部署中，服务端可以通过协议级 Session ID 关联后续请求。如果某个实例保存了会话状态，那么当请求经过负载均衡时，就需要保持会话亲和性，或者在多个实例之间同步状态。

在新版协议中，MCP 移除了协议级会话及初始化握手。每次请求都携带自己的协议版本与客户端能力；客户端还可以调用新的 `server/discover` 接口了解服务端支持的协议版本和能力。

![图 2：有状态与无状态部署](/images/mcp-2026-beyond-tool-calls-02-stateless.zh.webp)

*图 2：无状态化减少了对协议会话亲和性的依赖。*

这使 MCP 更容易融入成熟的 HTTP 基础设施：水平扩容、负载均衡、容器弹性伸缩和 Serverless 部署都可以更自然地实现。

但协议无状态，并不意味着业务无状态。

例如，Agent 创建了一个云端开发环境，服务端仍然可以返回一个 `workspace_id`，后续工具调用显式携带它。状态没有消失，只是不再隐含在 MCP 传输会话里。对于真正的生产系统，身份校验、业务状态持久化和幂等控制仍不可缺少。

这次升级还引入了响应缓存提示、标准 HTTP 路由头以及新的通知订阅机制。详细的兼容性变化见[官方新版变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog)。（部分旧协议能力已被移除或弃用，升级时需要评估兼容性。）

## 二、从一次调用到一个任务：Tasks

假设你让一个编程 Agent 执行完整的集成测试。这个操作可能持续十分钟，甚至更久。

如果把它当作普通工具调用，Agent 要么一直等待，要么就得先调用一个启动工具，再反复查询任务状态。每个 MCP Server 可能还会设计一套不同的任务接口。

[MCP Tasks（SEP-2663）](https://modelcontextprotocol.io/seps/2663-tasks-extension)尝试为这种场景建立统一的协议模型。在双方启用 Tasks 扩展后，Server 可以根据实际耗时，决定直接返回结果，还是返回一个后台任务句柄（Task Handle）。

![图 3：同步调用与后台任务](/images/mcp-2026-beyond-tool-calls-03-tasks.zh.webp)

*图 3：同一个工具可以同步完成，也可以异步执行。*

客户端可以通过 `tasks/get` 获取状态和结果，通过 `tasks/update` 提供进行中任务需要的输入，或通过 `tasks/cancel` 请求取消；服务端也可以选择推送状态更新。

于是，Agent 不需要理解每个系统自己设计的异步任务 API，就能以更统一的方式管理耗时操作。它可以在等待集成测试时，继续分析代码、检查文档或处理其他工作。

Tasks 并不等于通用工作流引擎，它不会替你完成任务编排、可靠执行和业务补偿；这些仍需要执行端负责。它提供的是跨系统的一套通用任务交互契约。

## 三、从自动执行到人机协作：Elicitation 与 MRTR

Agent 不应该什么都擅自决定。

例如，在测试完成后进行生产环境部署，可能需要负责人确认。过去，为了实现这种交互，Host 往往需要自行识别风险操作，并设计专门的审批流程。

Elicitation 是 MCP 中用于请求用户额外输入的机制。新版核心协议引入了 MRTR（Multi Round-Trip Requests，多轮往返请求），使这种交互能够在无状态协议下进行。

当 Server 需要进一步输入时，可以返回 `input_required`，携带所需的表单或确认请求。Host 向用户展示它，收集回答后携带 `inputResponses` 重试原始请求。服务端也可以提供 `requestState`，以关联此次续跑。

![图 4：MRTR 多轮往返](/images/mcp-2026-beyond-tool-calls-04-mrtr.zh.webp)

*图 4：用户在执行边界作出决定，客户端随后带着输入重试。*

对于普通参数和确认，可以使用 Form Mode；对于登录授权、敏感凭据等需要脱离模型上下文的交互，则可以通过 URL Mode 引导用户前往外部安全页面。

这给 Human-in-the-loop（人在回路中）提供了更通用的协议基础。但它并不意味着协议自动拥有企业审批规则或能够保证操作安全。真正的权限检查和高风险操作确认，必须由可信的 Host 和执行层强制实施，而不能只是写进提示词。相关规范：[MRTR](https://modelcontextprotocol.io/seps/2322-MRTR) 与 [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)。

## 四、从等待用户指令到响应外部世界：Events

对我来说，Events 是新版 MCP 中尤其有想象空间的一项能力。

现在很多 Agent 的基本运行模式是：用户发出指令，Agent 执行任务，返回结果，然后等待下一条消息。但很多真实业务并不是由聊天窗口中的请求驱动的。新的 GitHub Issue、CI 流水线失败、客户发来邮件、生产系统告警，都会在用户没有说话的时候发生。

传统解决方案是为每一种系统编写 Webhook 集成，或者定期轮询外部接口。在规模扩大后，事件接入、过滤、权限与消费方式的差异都需要额外的适配。

[MCP Events（SEP-3415）](https://modelcontextprotocol.io/extensions/events/overview)提供了一套可发现、可订阅、可传递上游事件的标准化扩展。Server 可以声明事件类型、订阅参数的 Schema，以及事件数据的 Schema。Host 按需要订阅相应事件，并将它们交给 Agent Runtime 处理。

![图 5：Agent 的事件驱动方式](/images/mcp-2026-beyond-tool-calls-05-events.zh.webp)

*图 5：从外部变化到 Agent 唤醒；是否唤醒及其后续操作仍由 Host 决定。*

Events 支持三类投递方式：Poll（主动获取）、Push（长连接推送）和 Webhook（HTTP 回调）。具体事件类型可以只支持其中一种或几种。它还定义了事件 ID 和游标等机制，以支持去重及在具备历史记录的情况下恢复消费。

此时，一个研发 Agent 可以在新的 Pull Request 到达后自动开始评审，或在 CI 失败后启动排查，而不必等人来发出下一条指令。

有两个细节值得强调：收到事件并不意味着获得了执行后续操作的授权；事件重放也不是所有服务的必选能力。因此，事件内容需要被视为不可信数据，消费端仍要处理去重、断线、数据缺口和权限检查。至于 Agent 自己发起的长任务，通常应优先使用 Tasks 管理，而不是把所有任务状态都交给 Events。

## 五、从提供能力到传递方法：Skills over MCP

工具告诉 Agent “你能做什么”，Skill 则告诉它“这件事应该怎么做”。

以代码评审为例，一个 MCP Server 可以提供读取差异、查询 Issue 和提交评论的工具。但拥有这些工具，并不意味着 Agent 知道团队的评审标准、何时需要检查安全风险、如何组织最终的评审结果。

这些工作方法可以被沉淀成 Skill，通过一份 `SKILL.md` 和相关参考资料，让 Agent 在合适的时候加载。

[Skills over MCP（SEP-2640）](https://modelcontextprotocol.io/extensions/skills/overview)为从 MCP Server 发现和读取 Agent Skills 提供了标准机制：客户端通过 `skills/list` 或 `skills/get` 获得技能描述与文件清单，再按需使用 `resources/read` 读取内容。实际如何校验、激活和加载 Skill，由 Host 决定。

![图 6：Tools 和 Skills 的协作关系](/images/mcp-2026-beyond-tool-calls-06-skills.zh.webp)

*图 6：工具提供实时数据和动作，Skill 提供可复用的领域工作方法。*

这使服务提供者有机会在发布 API 能力的同时，发布与服务配套的最佳实践。例如，企业的内部研发平台可以提供统一的发布 Skill，而不必要求每位开发者分别配置自己的 Agent 指令文件。

当然，这并不替代客户端的本地 Skills，也不代表 MCP Server 可以任意控制 Agent。来自远程服务的指令必须经过 Host 的信任与权限检查。

## 六、从文本结果到交互式应用：MCP Apps

如果让 Agent 展示一个系统的运行指标，返回一段文字或者一份 JSON 就足够了吗？

有时足够，有时却远远不够。我们可能想筛选不同时间段、点击某条异常曲线查看详情，或者调整部署配置后再提交。此时，一块可操作的界面比来回进行多轮对话更直观。

[MCP Apps（SEP-1865）](https://modelcontextprotocol.io/extensions/apps/overview)允许工具声明一个 UI Resource，支持该扩展的 Host 可以把界面嵌入对话，并通过受控消息通道与它交互。

![图 7：MCP App 界面概念示意](/images/mcp-2026-beyond-tool-calls-07-apps.zh.webp)

*图 7：假想的部署检查界面。仅为解释交互方式，并非真实产品截图。*

这不是让 MCP Server 直接控制宿主的整个界面。UI 应在隔离环境中运行，能够访问什么能力，仍由 Host 决定。对用户而言，它有机会将 AI 对话与熟悉的图形交互结合；对服务提供商而言，则不必为每一种支持 MCP Apps 的宿主重新实现一整套原生 UI。

## 七、让 Agent 更容易连接服务，也更容易被治理

除了直接影响 Agent 交互方式的能力，MCP 还在完善发现和身份相关的基础设施。

[Server Cards（SEP-2127）](https://modelcontextprotocol.io/seps/2127-mcp-server-cards)提供远程 Server 的连接前发现信息；新版核心的 `server/discover` 则用于获取已知端点的实际协议能力。这与 MCP Registry 的目录及分发职责相互补充。

在授权方面，MCP 还定义了两个重要扩展：[OAuth Client Credentials](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials) 面向无需交互登录的机器间调用；[Enterprise-Managed Authorization](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization) 借助企业身份提供方（IdP）集中管理用户对 MCP Server 的访问。

这意味着，我们可以用应用身份运行无人值守的 Agent，也可以基于员工的企业身份和组织策略授权工具访问。不过，认证与授权只是治理的一部分，细粒度业务权限、审计、凭据隔离等还需要相应的实现支持。

## 八、把这些能力连起来，会是什么样？

回到前面的研发场景。我们可以设想一个常驻代码评审 Agent：

![图 8：从 Pull Request 事件到代码评审](/images/mcp-2026-beyond-tool-calls-08-workflow.zh.webp)

*图 8：假想的端到端研发 Agent 流程，各环节要求相应客户端和服务端具备扩展能力。*

GitHub 上出现新的 Pull Request，通过 Events 唤醒 Agent。Agent 加载团队的 Code Review Skill，通过 Tools 获取代码差异，然后触发一项耗时测试，由 Tasks 管理。之后，Agent 可以使用 MCP Apps 展示测试报告；如果需要执行高风险动作，再通过 Elicitation 请求人工确认。企业授权决定它是否有权执行最终操作。

这里的重点并不是所有业务都应该由 MCP 实现，而是原本需要分别为不同系统开发的交互机制，有了共同的协议基础。Agent 框架仍然决定何时推理、如何编排工作；服务端则维护业务规则、状态和执行逻辑。

## 九、我们离这个愿景还有多远？

下面是截至 2026 年 12 月 24 日的官方扩展生命周期状态：

| 官方扩展 | 当前阶段 |
| --- | --- |
| MCP Apps | Stable |
| OAuth Client Credentials | Stable |
| Enterprise-Managed Authorization | Stable |
| Tasks | Beta |
| Events | Beta |
| Skills over MCP | Beta |
| Server Cards | Beta |

来源：[官方扩展目录](https://modelcontextprotocol.io/extensions/overview)。扩展对应的 SEP 即使已经 Final，也不代表该扩展已 Stable，更不意味着所有客户端都支持它。扩展是可选能力，需要双方显式支持，并根据版本和能力声明决定能否使用。当前实现情况可参考[客户端扩展支持矩阵](https://modelcontextprotocol.io/extensions/client-matrix)。

即便协议变得更加丰富，依旧有一些问题没有自然消失：大量工具的精准发现和召回、跨系统业务状态的一致性、事件驱动下的可靠执行，以及远程内容的安全边界。这些仍需要 Agent Runtime、MCP Gateway 和业务服务各自承担责任。

## 写在最后

有人认为，CLI 已经足够满足 Agent 的工具需求；也有人认为 Skills 能够替代越来越多的提示词与工具定义。在我看来，它们并不一定是竞争关系。

CLI 擅长复用终端生态，Skills 擅长传递知识和工作方法，而 MCP 的核心价值在于为不同的 Agent 和外部系统建立可互操作的能力接口。我们完全可以在同一个系统中使用三者，而不必选边站队。

从这个角度看，2026 年 MCP 最有意义的变化，不是新增了多少个接口，而是在尝试把发现、执行、等待、协作、事件和交互逐步纳入一套开放的协议体系。

**MCP 不只是在帮助 Agent 使用工具，也正在帮助 Agent 与它所工作的世界建立更持久、更丰富的连接。**

未来，当我们设计一个面向 Agent 的系统时，或许不应该只问“需要暴露哪些 API”，而应该问：“Agent 如何在这个系统里发现能力、完成任务、获得反馈，并在必要时与人协作？”

这可能比 CLI 和 MCP 谁会取代谁，更值得讨论。
