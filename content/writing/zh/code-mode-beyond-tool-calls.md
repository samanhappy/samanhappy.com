---
title: Code Mode：把确定性的工作交还给代码
description: 从程序辅助推理到 MCP 的 Code Mode，结合 MCPHub 的真实演进，理解模型与执行环境之间的职责边界。
date: '2026-12-25'
updated: '2026-12-25'
category: AI Engineering
tags:
  - MCP
  - AI Agent
  - AI Engineering
draft: true
---

![从逐次工具调用到有边界的程序化编排](/images/code-mode-beyond-tool-calls-cover.webp)

假设你给一个研发 Agent 下达这样一项任务：检查 MCPHub 仓库里所有打开的 Pull Request，找出 CI 失败的那些，按失败原因整理成一份报告。

这不算复杂的业务。写成程序，基本就是获取列表、遍历、查询状态、过滤、汇总。然而，把这些操作交给一个只会逐次调用工具的 Agent，事情就变得有些微妙：模型先调用 GitHub 工具拿到 PR 列表，读出每个 PR 的 commit SHA，然后查询 CI 状态。每次查询的结果再回到模型，由它判断是否还有下一个 PR。

如果有 30 个 PR，模型真的需要参与 30 次类似的判断吗？

这个问题并非凭空想象。2026 年 11 月，MCPHub 社区的一位用户在 [Issue #1567](https://github.com/samanhappy/mcphub/issues/1567) 中就用这个场景提出了 Code Mode 的需求。当时 MCPHub 已经能通过 Smart Routing 按需发现工具，但工具被找到之后，如何高效地完成多步骤工作，还是另一个问题。

谈 Code Mode 时，人们很容易先关注能减少多少工具定义、节省多少 Token。顺着这个案例往下看，更值得讨论的其实是：**在 Agent 的工作过程中，哪些事需要模型进行推理，哪些事应该交给代码执行？**

## 一、两种成本，不是同一个问题

MCP 的普及让 Agent 能用到越来越多的外部能力，同时带来了两类不同的上下文开销。

一类来自工具定义。假如 Host 把所有工具的名称、描述和 JSON Schema 都交给模型，一个拥有成百上千个工具的服务集群，可能在任务真正开始之前，就占据了大量上下文。工具搜索、按需加载 Schema 等 Progressive Disclosure 机制，主要解决的是这个问题。

另一类成本发生在工具执行期间。即便模型只知道两个相关工具，传统的逐次调用方式仍可能要求它接收全部中间结果，再生成下一次工具调用的参数。这里可能包含大量日志、重复字段，甚至只是作为下一个请求参数的 ID。这些数据需要被处理，却不一定需要被模型理解。

![图 1：逐次工具调用与 Code Mode 的执行路径对比](/images/code-mode-beyond-tool-calls-01-execution.zh.webp)

*图 1：概念示意。上方由模型在调用之间搬运中间结果；下方由运行环境执行已知的数据依赖和循环，只把需要的结果交给模型。*

Code Mode 针对第二类成本引入了一种不同的交互方式：模型编写一段可执行程序，由运行环境调用工具、维护变量、处理循环和分支，最后把必要的结果返回给模型。它也可以和按需发现工具配合，进一步缓解第一类成本。

传统 Function Calling 并非不能批量或并行调用工具。对于相互独立、事先已知的操作，Host 可以一次发起多个调用。这里真正的区别在于：如果后续调用的参数来自前一次结果，或者循环次数要到运行时才知道，程序本身就可以表达这些依赖关系，而不必为每个机械步骤再次请求模型推理。

这也不是说模型应该完全脱离执行过程。遇到未知的数据结构、异常结果或语义不明确的情况，模型仍可能需要重新理解问题、修改程序，再发起下一轮执行。

## 二、Code Mode 并不是凭空出现的

它的思想比 MCP 要早。

2022 年 11 月发表的 [PAL: Program-aided Language Models](https://arxiv.org/abs/2211.10435) 已经展示过类似的分工：语言模型负责将自然语言问题转化为程序，程序解释器负责实际计算。它研究的是数学、符号与算法推理，而非 MCP 工具调用，不能直接说它发明了 Code Mode，但两者体现了相通的工程思想。

后来，代码执行环境与 Agent 工具生态逐渐成熟，这种分工有了更直接的应用场景。

![图 2：从程序辅助推理到 Code Mode 的几个演进节点](/images/code-mode-beyond-tool-calls-02-history.zh.webp)

*图 2：选取若干代表性公开节点，非穷尽技术谱系，也不表示不同团队之间存在直接的技术继承关系。*

2025 年 9 月 26 日，Cloudflare 在 [Code Mode: The better way to use MCP](https://blog.cloudflare.com/code-mode/) 中给出了这个名字，并将 MCP 工具转换为 TypeScript API，让模型编写调用 API 的程序，再在受限环境中执行。除了减少推理往返，他们还提出了一个有意思的假设：模型在训练中已经见过大量真实代码，因此可能更容易通过代码组合复杂接口。不过，这并不意味着任何模型、任何任务都能通过 Code Mode 获得更高准确率。

同年 11 月 4 日，Anthropic 在 [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) 中从另一个角度阐述了相近的思路：把外部工具表示为可以按需读取的代码接口，让中间数据留在执行环境中。11 月 24 日，Anthropic 又正式介绍了 [Programmatic Tool Calling 和 Tool Search Tool](https://www.anthropic.com/research/advanced-tool-use)，分别面向程序化执行与工具发现。

2026 年 2 月 20 日，Cloudflare 进一步推出了面向自身完整 API 的 [服务端 Code Mode MCP Server](https://blog.cloudflare.com/code-mode-mcp/)。对外只有 `search` 和 `execute` 两个入口，在隔离环境中分别运行针对 OpenAPI 描述的查询代码和真正调用 API 的代码。按 Cloudflare 披露的 tiktoken 统计，其完整 API 的工具定义原本约需 117 万输入 Token，采用该接口后，暴露的工具定义约为 1,000 Token。这是特定平台的工具定义开销对比，并不是所有 Agent 任务的端到端成本都能减少 99.9%。

Cloudflare 随后把这一思路推广到 [企业 MCP Server Portals](https://blog.cloudflare.com/enterprise-mcp/)，将工具发现、程序化执行和集中审计结合起来。2026 年 11 月，它也进入了 MCPHub 的 Smart Routing。

这条演进脉络有两个容易混淆之处：Code Mode 首先是一种 Agent 工程模式，而不是 MCP 核心协议里一个名为 Code Mode 的标准方法；其次，执行环境不一定在客户端，也不一定在 MCP Server 上。执行位置是一项架构选择。

## 三、代码是执行计划，模型负责决定计划

以上面的 PR 检查为例，如果工具名称、参数及返回结构已经通过工具描述确认，模型可以生成类似下面的程序（示意代码，真实参数与字段随 GitHub MCP Server 实现而变化）：

```javascript
const prs = await tools.call("github-list_pull_requests", {
  owner: "samanhappy",
  repo: "mcphub",
  state: "open",
});

const failed = [];

for (const pr of prs) {
  const status = await tools.call("github-get_commit_status", {
    owner: "samanhappy",
    repo: "mcphub",
    ref: pr.head.sha,
  });
  if (status.state === "failure") {
    failed.push({ number: pr.number, title: pr.title });
  }
}

return failed;
```

模型要决定查询哪个仓库、选择哪些工具、哪些状态代表失败，以及怎样呈现最终报告。至于从第 1 个 PR 遍历到第 30 个、从对象里取出 `head.sha`、按条件保留记录，执行一段程序更自然。

假设列表返回 30 个 PR，而且每个 PR 都需要再查一次状态。忽略分页、发现和重试，两种方式都要完成 31 次上游调用。区别是，由模型控制的逐次流程可能需要多轮推理，而程序化执行可以将这些调用交由一次脚本完成。Code Mode 不会神奇地消除 GitHub API 请求，也不保证上游延迟降低；它主要压缩的是**模型与执行环境之间的交互次数和数据流量**。

把程序写成确定性的逻辑，也并不意味着它的业务结果就一定正确。程序可能用错字段，工具可能返回变化的数据，模型也可能对失败状态做出错误假设。Code Mode 的价值是让确定的控制逻辑由代码表达，而不是把所有问题都宣称为确定性问题。

接下来更有意思的是：如果这段代码不是在 Agent 自己的运行环境里执行，而是在 MCP Gateway 内部运行，架构应该是什么样？

## 四、MCPHub 为什么要在网关中实现 Code Mode

2025 年 4 月，我在[介绍 MCPHub Smart Routing 的文章](/writing/smart-routing)里讨论过如何用向量语义搜索解决工具规模的问题。Smart Routing 原本就通过语义搜索来收敛工具集合。模型可以连接 `/mcp/$smart` 或指定分组的 `/mcp/$smart/<group>`，使用 `search_tools` 发现能力，并通过 `call_tool` 调用实际工具。在启用了 Progressive Disclosure 或限制完整 Schema 返回数量时，还可以用 `describe_tool` 补齐参数定义。

Code Mode 没有推翻这套机制。2026 年 11 月 26 日，[PR #1572](https://github.com/samanhappy/mcphub/pull/1572) 将它作为 Smart Routing 的可选能力实现，默认关闭。在 Dashboard 的 **Settings → Smart Routing → Code Mode** 中启用后，会增加两个普通 MCP 工具入口：

| 工具 | 用途 |
| --- | --- |
| `execute_code({ code })` | 执行异步 JavaScript 函数体，可编排当前调用者允许访问的工具 |
| `execute_code_read({ code })` | 同一个沙箱，进一步限制能够调用的工具；Code Mode 开启时默认启用，也可单独关闭 |

原有工具仍然保留，具体列表取决于路由的配置。模型不需要为此使用一种新协议：支持普通 MCP 调用的 Host 就可以尝试使用这两个工具，实际效果仍取决于模型是否会发现、理解并正确使用它们。MCPHub 还会在初始化指令中提示适合使用 Code Mode 的场景。

![图 3：MCPHub Code Mode 的运行与授权边界](/images/code-mode-beyond-tool-calls-03-architecture.zh.webp)

*图 3：根据 MCPHub 源码绘制的简化架构。蓝色表示 Host 与网关控制流，绿色表示沙箱内编排及其受控桥接；沙箱不能绕过网关直接访问上游服务。*

这套实现没有为每个 MCP 工具动态生成一个可直接 import 的 TypeScript SDK，而是给沙箱提供一个小型通用 API：

| 沙箱 API | 职责 |
| --- | --- |
| `tools.search(query, options?)` | 在调用者的范围内发现工具，支持 limit、tags、servers |
| `tools.describe(name)` | 获取 Schema、注解（按配置）与生成的 TypeScript 调用签名 |
| `tools.call(name, args, options?)` | 走原有 Smart Routing 调用链路执行工具 |
| `tools.budget()` | 读取搜索、调用及剩余时间预算 |
| `tools.checkpoint(value)` | 保存最近一次 JSON 可序列化的部分结果 |
| `console.log(...)` | 捕获受限大小的运行日志 |

内部执行引擎是 QuickJS-NG，经 WebAssembly 编译，由 Node.js 的 `worker_threads` 启动独立工作线程。代码在 QuickJS 的 guest runtime 中运行，不能直接使用 Node.js 的 `process`、文件系统或网络，也不能直接 import 任意模块。宿主线程通过消息桥接接收调用请求，再使用原有上下文进行工具调用。

结果处理也有一个容易被忽略的细节：如果上游返回结构化内容，沙箱直接拿到该对象；单一文本块会尝试作为 JSON 解析，解析失败则保留文本，混合或二进制内容保留 MCP 的原始结果结构。开启工具结果压缩时，中间结果不逐次压缩，以免破坏脚本依赖的结构；最终脚本输出才进入压缩流程，同时入口和出口各有字节限制。

这实际上把网关里的两项能力连接在一起：Smart Routing 负责找到工具，Code Mode 负责把工具组织成短小的程序。网关不负责替模型理解业务，却可以执行模型已经表达清楚的控制流。

截至 2026 年 12 月 25 日，相关实现可以从三个源码入口追踪：

- [`codeModeService.ts`](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/codeMode/codeModeService.ts)：桥接 API、预算、结果处理、错误与授权相关检查。
- [`quickjsWorkerRunner.ts`](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/codeMode/quickjsWorkerRunner.ts)：QuickJS runtime、工作线程、执行限制与 checkpoint 消息。
- [`mcpTools.ts`](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/mcpTools.ts)：将沙箱中的子调用重新送入 `call_tool` / `describe_tool` 的既有处理链路。

## 五、沙箱只是隔离，授权仍然发生在宿主

如果模型写出来的程序能够任意访问网络、读取环境变量或调用网关内的所有工具，那么 Code Mode 反而会成为一个绕过原有治理的入口。

MCPHub 这里的一个重要设计是：**代码可以组合多次工具调用，但不能凭借代码获得额外权限。**

每一次 `tools.call()` 都会回到宿主的 Smart Routing 调用链路；网关使用原有的 caller context，沿用分组可见性、Bearer Key / 用户范围、Tool Policies、隐藏参数及活动日志等机制。开启可选的 Tool Call Guard 时，实际的子调用参数仍会进入检查。沙箱中的 `tools.describe()` 也走同样的发现授权链路，而不是直接读取全量工具目录。网关内置文件暂存工具和递归元工具调用被拒绝。

模型不必在脚本里获取网关的上游凭据。凭据由宿主的上游连接管理，但这不意味着外部工具绝不会返回敏感数据；工具输出、日志和可见性仍然需要治理。

这里还有一个需要单独说明的边界：`execute_code_read` 要求工具声明 `readOnlyHint: true`，并且没有声明 `destructiveHint: true`，无法解析元数据时直接拒绝。这个检查能为只读任务减少误操作，但 MCP 的工具注解由上游自行声明，不能当作可靠的权限证明。真正的只读权限边界应由 Tool Policies、上游授权和必要的独立凭据共同保证。

QuickJS / WebAssembly 以及工作线程提供了隔离和资源控制，但工作线程仍处于网关进程中；它不是独立虚拟机，也不构成绝对安全保证。对于不可信插件、强租户隔离等要求更高的部署场景，仍需评估进程级或更强隔离，以及宿主桥接和上游服务的信任边界。

## 六、从一次真实生产测试看 Code Mode 的难点

Code Mode 的第一版落地后，[社区用户 raman325 对 v1.3.2 的生产测试反馈](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7244377538) 提供了相当具体的材料：一个 Docker 环境，27 个上游服务器，1,512 个工具，共用一个 `$smart` 路由。

在这位用户的测试中，跨两个服务连续调用 10 次工具耗时 1.17 秒，约 78 KB 的上游数据被过滤为约 120 Token 的返回值；其测得的四工具入口约占 1,309 Token，相比完整工具目录约 68.3 万 Token 要小得多。

这些是社区用户报告的特定环境结果，不是独立复测的基准，也不是 MCPHub 对每种模型或部署的性能承诺。更让我关注的是报告里尚未解决的问题：一个上游不响应就耗尽整个脚本的时间，查找工具会侵占真正执行的次数，失败前已完成的数据无法返回，开启渐进披露后脚本又缺少获取 Schema 的入口。

这类问题很熟悉。一段能在 Demo 里跑通的循环，一旦接上真实分布式系统，就会面临超时、部分失败、可观测性和资源治理。

![图 4：从生产反馈到 Code Mode 的可靠性改进](/images/code-mode-beyond-tool-calls-04-reliability.zh.webp)

*图 4：根据 Issue #1567 与后续 PR 整理，展示单次脚本中部分任务失败后仍可保留进度的能力；不表示上游操作具有事务性。*

后续几个 PR 很能说明问题：

| 早期问题 | 后续改进 |
| --- | --- |
| 单个慢调用占用整段脚本预算；只读检查未解析到元数据时放行 | [#1613](https://github.com/samanhappy/mcphub/pull/1613)：单次调用 deadline、只读校验 fail-closed |
| 工具发现与业务执行竞争同一预算，脚本不知道还剩多少调用 | [#1864](https://github.com/samanhappy/mcphub/pull/1864)：分别统计搜索与调用，提供 `tools.budget()` |
| worker 被终止后，执行轨迹还在，已取得的结果却丢失 | [#1863](https://github.com/samanhappy/mcphub/pull/1863)：提供 `tools.checkpoint()`，失败时携带最近部分结果 |
| 某次上游失败导致整个循环中断 | [#1865](https://github.com/samanhappy/mcphub/pull/1865)：`throwOnError: false` 返回结构化失败结果 |
| 只知道工具名称，无法在脚本内按需取得 Schema | [#1867](https://github.com/samanhappy/mcphub/pull/1867)：增加 `tools.describe()` |
| 运行时间、调用次数和并发默认值偏小 | [#1868](https://github.com/samanhappy/mcphub/pull/1868)：调整默认预算与上限 |

同一位用户后来在 [v1.3.15 的复测](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7826828267) 中确认，强制设置极短的单次调用 deadline 后，程序可以捕获超时并继续下一次调用；同时明确指出，这验证的是超时机制，没有复现最初那个真正挂起的上游。

现在再看最初的 PR 检查场景，即使只是一个简单的循环，也可以在每次调用之前读取预算，用 `throwOnError: false` 记录失败，并通过 checkpoint 保留已经得到的部分报告。不必因为第 29 次查询异常而丢掉前 28 次的工作。

不过，超时与取消并不是一回事：MCPHub 可以停止等待超时的调用，不能据此保证已经发给上游的请求停止执行。如果脚本中包含写操作，checkpoint 也不会回滚那些已经完成的副作用。是否可以重试、如何去重、怎样处理部分提交，依旧要由业务接口和 Agent 工作流决定。

## 七、把执行放在哪里，又该限制到什么程度？

Cloudflare、Anthropic 和 MCPHub 的做法有相同的核心思想，差异主要是代码在哪里执行、谁负责发现工具、哪里实施访问策略。

| 方式 | 主要机制 | 适用场景与取舍 |
| --- | --- | --- |
| Agent / Host 侧程序化调用 | 使用已有代码执行环境和 MCP 工具代理，例如 Anthropic 的方案 | 方便和本地文件、数据分析、已有 Harness 结合；Host 需要管理工具代理及沙箱权限 |
| 服务提供方侧 Code Mode | 例如 Cloudflare 直接为自身 OpenAPI 暴露搜索与执行入口 | 对大规模单一平台可做精细的 API 查询与执行控制；运行环境和安全边界由服务方承担 |
| Gateway 侧 Code Mode | MCPHub 将 JavaScript 沙箱接入聚合工具的 Smart Routing | 适合不同 Host 复用跨服务器发现、调用与治理；网关承担额外运行资源和多租户风险 |
| 常规工具调用 | 直接调用工具，或按需发现后逐个/并行调用 | 简单任务、需要随时人工确认或在中间结果上推理的任务，往往更直接 |

这些不是互斥的选择。一个 Host 有自己的 Python 沙箱，也完全可以连接一个支持 Code Mode 的 MCP Gateway；固定且成熟的多步骤流程同样可以提前封装成普通的业务工具，不一定要每次让模型生成代码。

网关侧的实现还必须面对一个具体的限制问题。MCPHub 当前源码中的部分默认值如下（针对每次脚本运行，除并发数外）：

| 资源 | 默认值 |
| --- | --- |
| 总运行时间 / JS CPU 时间 | 55 秒 / 5 秒 |
| QuickJS 堆内存 | 32 MB |
| 业务工具调用 / 搜索次数 | 50 / 10 |
| 源码 / 日志 | 32 KiB / 16 KiB |
| 单次中间结果 / 最终输出 | 512 KiB / 64 KiB |
| 每个 MCPHub 实例的并发运行数 | 8 |

来源：[配置定义](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/codeMode/types.ts)及 [Code Mode 文档](https://docs.mcphub.app/features/code-mode)。实际部署的值可能不同；已有实例如果过去保存过配置，默认值升级也不会自动覆盖它们。

55 秒这个数值很有意思：MCP TypeScript SDK 常见的默认请求超时为 60 秒，而 MCPHub 当前 Code Mode 没有在运行期间持续发送进度通知。把脚本预算简单地放大到 90 秒，客户端可能在脚本正常返回之前就已经放弃等待。

此外，当前 Code Mode 不支持在脚本执行期间处理上游 Elicitation（会返回 `elicitation_unsupported`）。对于需要用户填写信息、授权确认或长时间等待的操作，应考虑使用常规工具调用或拆开流程，而不是把它们塞进一段脚本。它是一次受限运行，不是持久化任务调度器。

## 写在最后

在前一篇[关于 2026 年 MCP 演进的文章](/writing/mcp-2026-beyond-tool-calls)里，我讨论了协议如何支持 Agent 与外部世界更丰富的协作，包括 Tasks、Events、Skills 和 MCP Apps。Code Mode 所关注的问题与之相邻，却位于另一层：当外部能力已经能够被发现和调用时，怎样组织它们才更合理？

一条有用的划分是：模型负责理解目标、做判断、遇到未知时调整策略；代码负责已知的数据依赖、循环、计算和结果整形；Gateway 与业务服务分别负责执行边界的授权、限制和业务规则。

确定性并不来自 Code Mode 这几个字，而来自我们能否把确定的部分从不确定的推理中识别出来，并用精确的程序表达它。程序也可能有错误，网络也可能失败，所以执行环境需要允许失败、保留证据，并清楚地拒绝越权。

下次给 Agent 设计一个新的工具时，除了考虑工具描述是否清晰、上下文是否足够紧凑，还可以多问一个问题：**这个任务的下一步，真的需要模型再想一次吗？**
