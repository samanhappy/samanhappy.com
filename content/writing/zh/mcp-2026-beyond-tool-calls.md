---
title: 不止于工具调用：重新认识 2026 年的 MCP
description: 从无状态核心到 Tasks、MRTR、Events、Skills 与 Apps，看 2026 年的 MCP 如何重构 Agent 协作边界。
date: '2026-12-24'
updated: '2026-12-24'
category: AI Engineering
tags:
  - MCP
  - AI Agent
  - AI Engineering
draft: false
---

![从工具调用走向互联的 Agent 协作网络](/images/mcp-2026-beyond-tool-calls-cover.webp)

如果你对 MCP（Model Context Protocol，模型上下文协议）的印象，还停留在“让 AI 调用 GitHub、数据库或其他外部 API”，那么现在值得重新认识一下它。

2026 年，关于 CLI、Skills 和 MCP 的讨论一直没有停过。CLI 足够简单，能直接复用成熟的终端生态；Skills 适合沉淀和复用团队的工作流程与最佳实践；而早期 MCP 在大规模工具加载、有状态会话管理等方面，也确实存在不少工程摩擦。

但随着 Agent 从短暂的问答助手，逐步变成能够长时间工作、跨系统处理复杂业务的执行者，问题本身发生了变化：一个 Agent 如何等待十分钟以上的耗时任务？如何在遇到高风险操作时请求人工确认，又如何让敏感凭据不经过模型上下文？如何在用户没有发消息时响应外部变化？又如何在企业环境里做统一的身份授权、能力发现与界面交互？这些问题已经超出单次工具调用的范畴。

最近读到 @yan5xu 的文章[《从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具》](https://x.com/yan5xu/status/2134976432480944478)，其中关于 Agent 工具设计的讨论给了我不少启发。我想从协议本身出发，看看 2026 年的 MCP 正在为这些问题提供怎样的答案，以及哪些老问题仍未自然消失。

2026 年 7 月 28 日，MCP [正式发布了重要的新版本](https://blog.modelcontextprotocol.io/posts/2026-07-28/)。与此同时，官方扩展机制也在逐渐成熟。顺着演进脉络往下看，这些变化依次解决四件事：**先打牢生产化底座（无状态核心），再扩展长程工作与人机协作（Tasks、MRTR、Events），继而传递方法与交互界面（Skills、Apps），最后补齐企业级发现与治理。**

这里需要先区分两件事：**核心协议的升级，和在核心协议之上独立演进的官方扩展。** 本文讨论的是截至 2026 年 12 月 24 日的整体能力，而不是说所有功能都在 7 月 28 日当天发布。

![图 1：MCP 的核心协议与扩展](/images/mcp-2026-beyond-tool-calls-01-overview.zh.webp)

*图 1：MCP 的能力全景（概念示意，非协议分层的规范定义）。*

## 一、从有状态到无状态：让 MCP 更容易走向生产

先从一个对应用开发者不那么显眼、但对生产部署至关重要的基础设施变化说起。

在旧版 Streamable HTTP 的有状态部署中，服务端可以通过协议级 Session ID 关联后续请求。只要某个实例在内存里保存了会话状态，请求经过负载均衡时就需要保持会话亲和性，或者在多实例之间同步状态——这也是早期 MCP 在服务端运维上最常见的摩擦之一。

在新版协议中，MCP 移除了协议级会话及初始化握手。每次请求都自描述地携带协议版本与客户端能力；客户端还可以按需调用新的 `server/discover` 接口，一次性了解服务端支持的协议版本、身份和能力。

![图 2：有状态与无状态部署](/images/mcp-2026-beyond-tool-calls-02-stateless.zh.webp)

*图 2：无状态化减少了对协议会话亲和性的依赖。*

这使 MCP 更容易融入成熟的 HTTP 基础设施：水平扩容、普通轮询负载均衡、容器弹性伸缩和 Serverless 部署都可以更自然地实现。

这次升级还引入了标准 HTTP 路由头（如 `Mcp-Method`、`Mcp-Name`）、响应缓存提示，以及面向协议内变更（如工具列表更新）的通知订阅机制。路由头让 API Gateway 和 WAF 可以直接根据请求头进行路由、限流与权限策略匹配，无需为此解析 JSON-RPC 请求体；不过，服务端仍须校验请求头与请求体的一致性，并执行必要的授权检查。响应缓存提示则能缓解 `tools/list` 等元数据被反复拉取的开销（需要说明的是，开篇提到的“大规模工具下的精准发现与召回”，仍然需要由 Agent Runtime 或 MCP Gateway 解决，协议本身没有替你消除它）。

需要注意的是，**协议无状态不等于业务无状态**。比如 Agent 创建了一个云端开发环境，服务端仍然可以返回 `workspace_id`，由后续调用显式携带——状态只是从隐式的传输会话里剥离了出来，身份校验、持久化与幂等控制依然是生产系统的必修课。详细的兼容性变化见[官方新版变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog)（部分旧协议能力已被移除或弃用，升级前需评估兼容成本）。

## 二、从一次调用到一个任务：Tasks

解决了基础设施如何扩展后，下一个更贴近 Agent 真实工作流的问题是：**如何处理耗时操作？**

假设你让一个编程 Agent 执行完整的集成测试，这个操作可能持续十分钟甚至更久。如果把它当作普通同步工具调用，Agent 要么一直等待，甚至可能遇到连接超时；要么就得先调用一个启动接口，再靠自定义轮询脚本查询状态——每个 MCP Server 往往还会各设计一套任务接口。

Tasks 在 2025-11-25 版 MCP 中就已作为实验性能力存在。2026 年 7 月发布的新版将它重新设计，并从核心协议迁移至官方扩展 [MCP Tasks（SEP-2663）](https://modelcontextprotocol.io/seps/2663-tasks-extension)。当服务端支持 Tasks 且客户端在本次请求中声明支持时，服务端可以根据实际情况决定直接返回结果，还是返回一个后台任务句柄（Task Handle）。

![图 3：同步调用与后台任务](/images/mcp-2026-beyond-tool-calls-03-tasks.zh.webp)

*图 3：同一个工具可以同步完成，也可以异步执行。*

客户端可以通过 `tasks/get` 获取状态和结果，通过 `tasks/update` 提供进行中任务需要的输入，或通过 `tasks/cancel` 请求取消；服务端也可以选择推送状态更新。

**当调用返回任务句柄时，Agent 管理的不再只是一次工具调用，而是一个拥有独立生命周期的任务。** 对支持 Tasks 的服务，Agent 不需要理解每个系统自己设计的异步任务 API，就能以统一的方式管理耗时操作。它可以在等待集成测试时，继续分析代码、检查文档或处理其他工作。

从职责边界来看，Tasks 统一的是跨系统的任务交互契约；至于底层的任务编排、可靠执行与业务补偿，仍交由执行端自行负责，它本身不是一个通用工作流引擎。

## 三、从自动执行到人机协作：Elicitation 与 MRTR

Agent 不仅会遇到长任务，还会遇到**不应该擅自决定**的边界。

例如，在测试完成后执行生产环境部署，可能需要负责人确认。除了预先设置审批流程，服务端也可能需要在处理请求的过程中动态向用户收集信息或请求确认。

Elicitation 并非新版才出现，它原本就是 MCP 用于请求用户额外输入的机制。变化在于，无状态核心不再允许服务端主动发起 JSON-RPC 反向请求。新版核心协议因此引入了 **MRTR（Multi Round-Trip Requests，多轮往返请求）**，将这种双向协作改为由客户端驱动的多轮请求与响应，不再依赖持续开放的双向通信通道。

当 Server 需要进一步输入时，它会返回一个带有 `resultType: "input_required"` 的未完成响应，并附上所需的表单或确认请求。Host 向用户展示它，收集回答后携带 `inputResponses` 重试原始请求；服务端也可以提供 `requestState`，用于关联此次续跑。这套语义同样与前面的 Tasks 打通：对于普通请求，客户端通过 MRTR 续跑；对于已经创建的后台任务，任务进入 `input_required` 状态时，客户端则通过 `tasks/update` 递交输入。

![图 4：MRTR 多轮往返](/images/mcp-2026-beyond-tool-calls-04-mrtr.zh.webp)

*图 4：用户在执行边界作出决定，客户端随后带着输入重试。*

对于普通参数和确认，可以使用 Form Mode；对于 API Key、密码或第三方服务的 OAuth 授权等敏感交互，则应使用 URL Mode，引导用户在独立安全页面完成操作，使敏感数据不经由 MCP 客户端或模型上下文传递，从而减少暴露风险。这里的第三方 OAuth 授权是 MCP Server 访问上游服务的授权，与客户端连接 MCP Server 本身时的 MCP 授权是两回事。

Elicitation 与 MRTR 为 Human-in-the-loop（人在回路中）提供了通用的协议底座；真正的权限校验、企业审批规则和高风险拦截，则必须由可信的 Host 与执行层强制实施，绝不能只靠提示词约束。相关规范见 [MRTR](https://modelcontextprotocol.io/seps/2322-MRTR) 与 [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)。

## 四、从等待用户指令到响应外部世界：Events

对我来说，Events 是新版 MCP 中尤其有想象空间的一项能力。

现在很多 Agent 的基本运行模式依然是“请求—响应”：用户发出指令，Agent 执行任务，返回结果，然后等待下一条消息。但真实业务并不是由聊天窗口驱动的。新的 GitHub Issue、CI 流水线失败、客户发来邮件、生产系统告警，都会在用户没有说话的时候发生。

传统做法是为每一种系统分别编写 Webhook 集成，或者写定时任务轮询外部接口。接入系统一多，事件发现、过滤、权限与断线恢复的差异都会变成维护负担。

[MCP Events（SEP-3415）](https://modelcontextprotocol.io/extensions/events/overview)提供了一套可发现、可订阅、可传递上游事件的标准化扩展。各个上游系统的 MCP Server 可以声明自己提供的事件类型、订阅参数 Schema 以及事件数据 Schema；Host 按需订阅，并将事件交给 Agent Runtime 决定如何处理。

![图 5：Agent 的事件驱动方式](/images/mcp-2026-beyond-tool-calls-05-events.zh.webp)

*图 5：从外部变化到 Agent 唤醒（图中 MCP Events 指各上游 MCP Server 实现的 Events 扩展，而非独立消息总线；是否唤醒及后续动作仍由 Host 决定）。*

Events 支持三类投递方式：Poll（主动获取）、Push（长连接推送）和 Webhook（HTTP 回调），具体事件类型可以只支持其中一种或几种。它还定义了事件 ID 和游标机制，以支持去重及在具备历史记录的情况下恢复消费。

此时，一个研发 Agent 可以在新的 Pull Request 到达后自动开始评审，或在 CI 失败后启动排查，而不必等人来发出下一条指令。

在工程落地时有两个前提需要守住：收到事件只是触发信号，不等于获得后续操作的授权；事件重放也并非所有服务的必选能力。因此，事件载荷应一律按不可信数据处理，由消费端负责去重、断线补偿与权限检查。另外，Agent 自己发起的长任务通常应优先交给 Tasks 管理，而不是把所有任务状态都堆进 Events。

## 五、从提供能力到传递方法：Skills over MCP

聊完执行、确认与事件，再回到开头提到的另一条主线：Skills 和 MCP 是什么关系？

工具告诉 Agent“你能做什么”，Skill 则告诉它“这件事应该怎么做”。以代码评审为例，一个 MCP Server 可以提供读取差异、查询 Issue 和提交评论的工具，但拥有工具并不意味着 Agent 知道团队的评审标准、何时需要排查安全风险、以及如何组织最终结论。

熟悉旧版 MCP 的读者可能会问：核心协议里本来就有 `Prompts`，为什么还需要 Skills？区别在于，传统 `Prompts` 更偏向由用户显式选择的提示词模板，而 `Skills` 是以 `SKILL.md` 为核心、可包含参考资料、模板和可执行脚本的结构化方法包，面向 Agent 按任务上下文发现和按需加载。

过去，这类工作方法通常以本地文件跟着代码库或开发者本机走。[Skills over MCP（SEP-2640）](https://modelcontextprotocol.io/extensions/skills/overview)则提供了从远程 MCP Server 发现和读取 Skills 的标准机制：客户端先通过 `skills/list` 或 `skills/get` 获取技能描述与文件清单，再按需用 `resources/read` 读取具体内容，避免一次性把所有规范塞进上下文。

![图 6：Tools 和 Skills 的协作关系](/images/mcp-2026-beyond-tool-calls-06-skills.zh.webp)

*图 6：工具提供实时数据和动作，Skill 提供可复用的领域工作方法。*

这使服务提供者有机会在发布 API 能力的同时，把配套的最佳实践一起交付出去。例如，企业内部研发平台可以统一维护和更新发布 Skill，而不必让每位开发者分别同步本地指令文件。落地时，它与本地 Skills 属于互补关系——远端 Skill 能否激活、其中的脚本能否执行，始终由 Host 根据内容校验、信任与权限策略决定。

## 六、从文本结果到交互式应用：MCP Apps

除了传递方法，Agent 和人之间的信息呈现方式也在变化。

假设研发 Agent 已经跑完测试，准备进入发布前检查阶段：你需要确认目标环境、版本、单元测试与集成测试状态，必要时调整环境配置后再发起变更审批。如果全靠纯文本或 JSON 在聊天框里来回确认，不仅效率低，还容易漏看关键状态——一块可操作的界面往往比多轮对话更直观（查看监控指标、筛选异常曲线等场景也是如此）。

[MCP Apps（SEP-1865）](https://modelcontextprotocol.io/extensions/apps/overview)允许工具声明一个 UI Resource，支持该扩展的 Host 可以把交互界面直接嵌入对话，并通过受控消息通道与它双向通信。

![图 7：MCP App 界面概念示意](/images/mcp-2026-beyond-tool-calls-07-apps.zh.webp)

*图 7：假想的部署检查界面。仅为解释交互方式，并非真实产品截图。*

在安全模型上，MCP Apps 运行在沙箱 iframe 等隔离环境中，能够调用哪些能力由 Host 严格收敛，服务端无法借此接管宿主界面。对用户而言，它把自然语言对话与熟悉的图形交互接了起来；对服务提供方而言，则不必为每一种支持 MCP Apps 的客户端分别重写一套原生前端。

## 七、连接前的发现，与连接时的治理

如果说前几节解决的是“Agent 怎么干活”，那么企业真要把这套能力铺开，绕不开两个更现实的问题：**怎么发现服务**，以及**怎么管控权限**。在跨组织、多成员的场景下，统一的协议契约尤其有价值。

在**连接前的发现**上，[Server Cards（SEP-2127）](https://modelcontextprotocol.io/seps/2127-mcp-server-cards)为远程 Server 提供连接前的元数据描述；新版核心的 `server/discover` 负责获取已知端点的实际协议能力；两者与 MCP Registry 的目录及分发职责相互补充。

在**连接时的身份与授权**上，MCP 定义了两个已经 Stable 的关键扩展：[OAuth Client Credentials](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials) 面向无需人工登录的机器间调用，适合后台无人值守的 Agent；[Enterprise-Managed Authorization](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization) 则借助企业身份提供方（IdP）集中管理员工对 MCP Server 的访问策略。

把发现与授权收口到协议层后，团队既可以用应用身份运行后台 Agent，也可以基于企业身份和组织策略精细授权；在此之上，细粒度业务权限、操作审计与凭据隔离则继续由对应的平台层来完善。

## 八、把这些能力连起来，会是什么样？

回到前面的研发场景，我们可以把上面几块拼图连成一个常驻代码评审 Agent：

![图 8：从 Pull Request 事件到代码评审](/images/mcp-2026-beyond-tool-calls-08-workflow.zh.webp)

*图 8：假想的端到端研发 Agent 流程（蓝色为核心协议能力，绿色为官方扩展），各环节要求相应客户端和服务端具备对应支持。*

GitHub 上出现新的 Pull Request，通过 Events 唤醒 Agent。Agent 按需加载团队的 Code Review Skill，通过 Tools 获取代码差异，然后触发一项耗时测试，由 Tasks 在后台管理。测试完成后，Agent 可以通过 MCP Apps 展示检查报告；如果后续涉及合并 PR 或触发预发环境部署等高风险动作，再通过 Elicitation 请求人工确认。贯穿全程的企业授权与 Host 策略，决定了它每一步是否有权执行。

拉远一步看，早期 MCP 的主要落地场景仍集中在工具发现与调用，通知、人机交互等能力尚在持续演进；2026 年的 MCP 则正在把人类使用 SaaS 时习以为常的五种协作方式——**异步任务、人工确认与敏感交互、事件订阅、操作手册、交互界面**——逐步统一为面向 Agent 的开放协议契约。Agent 框架仍然决定何时推理、如何编排工作，业务服务端继续维护业务规则与状态，而它们之间的交互不再需要为每个系统各自造轮子。

## 九、我们离这个愿景还有多远？

下面是截至 2026 年 12 月 24 日的官方扩展生命周期状态，以及面向当前落地的简要判断：

| 官方扩展 | 当前阶段 | 定位与当前建议 |
| --- | --- | --- |
| MCP Apps | Stable | 嵌入式交互界面；已有稳定契约，适合在支持该扩展的 Host 中为高频交互场景落地 |
| OAuth Client Credentials | Stable | 机器间无交互授权；适合后台无人值守 Agent，在相关实现与安全策略验证后可纳入生产架构 |
| Enterprise-Managed Authorization | Stable | 接入企业 IdP 集中管控；企业内部落地 MCP 时的优先治理能力 |
| Tasks | Beta | 长耗时任务统一契约；适合在自有 Client/Server 之间试点，暂需留意后续版本演进 |
| Events | Beta | 上游事件订阅与唤醒；适合探索事件驱动 Agent，生产使用需自建去重与兜底策略 |
| Skills over MCP | Beta | 远端工作方法分发；适合平台团队试点统一规范，当前仍建议与本地 Skills 配合 |
| Server Cards | Beta | 连接前服务元数据发现；适合有目录/网关治理需求的团队提前跟进 |

来源：[官方扩展目录](https://modelcontextprotocol.io/extensions/overview)。扩展对应的 SEP 即使已经 Final，也不代表该扩展已 Stable，更不意味着所有客户端都支持它；处于 Beta 阶段的扩展仍可能发生破坏性变更。扩展是可选能力，需要客户端和服务端具备相应支持，并遵循具体扩展的能力声明与版本兼容规则。当前实现情况可参考[客户端扩展支持矩阵](https://modelcontextprotocol.io/extensions/client-matrix)。

即便协议变得更加丰富，依旧有一些工程难题没有自然消失：大规模工具的精准发现和召回、跨系统业务状态的一致性、事件驱动下的可靠执行，以及远程 Skill/事件内容的安全边界。这些仍需要 Agent Runtime、MCP Gateway 和业务服务各自承担责任。

## 写在最后

有人认为，CLI 已经足够满足 Agent 的工具需求；也有人认为，Skills 能够替代越来越多的提示词与工具定义。在我看来，它们并不一定是竞争关系，而是在不同层面各有所长：

| 机制 | 核心擅长 | 典型边界 |
| --- | --- | --- |
| CLI | 复用本地终端生态、轻量脚本组合、低门槛调试 | 跨系统的统一授权、异步任务、事件订阅和交互契约通常需要额外封装 |
| Skills | 沉淀领域知识、工作流规范与输出模板，可携带脚本并按需加载 | 依赖 Agent 的执行环境与已有工具，本身不定义统一的远端能力调用协议 |
| MCP | 为不同 Agent 与外部系统建立可互操作、可治理的协议接口 | 依赖生态两端支持，工具召回与业务编排仍需上层框架承担 |

我们完全可以在同一个系统里组合使用三者，而不必选边站队。

从这个角度看，2026 年 MCP 最有意义的变化，不是新增了多少个接口，而是在尝试把发现、执行、等待、协作、事件和交互逐步纳入一套开放的协议体系。

**MCP 不只是在帮助 Agent 使用工具，也正在帮助 Agent 与它所工作的世界建立更持久、更丰富的连接。**

未来，当我们设计一个面向 Agent 的系统时，或许不应该只问“需要暴露哪些 API”，而应该问：“Agent 如何在这个系统里发现能力、完成任务、获得反馈，并在必要时与人协作？”

这可能比 CLI 和 MCP 谁会取代谁，更值得讨论。
