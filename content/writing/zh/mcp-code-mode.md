---
title: "理解 Code Mode：让模型写代码，而不是逐个调用工具"
description: "从工具发现与执行开销出发，理解 Code Mode 的设计及 MCPHub 的受控工具编排。"
date: '2026-12-25'
updated: '2026-12-25'
category: AI Engineering
tags:
  - MCP
  - AI Agent
  - AI Engineering
draft: false
---

假设要让一个 Agent 检查 GitHub 仓库中所有打开的 Pull Request，找出 CI 失败的 PR，并给出一个简短的列表。

这个任务不难。获取 PR 列表，遍历每个 PR，查询状态，再筛选出失败的结果。对工程师而言，这大概是十几行代码能解决的问题。

但如果 Agent 通过传统的 Tool Calling 完成这件事，情况就不太一样了。模型先调用一个工具获取 PR 列表，从响应中提取每个 PR 的标识，再查询状态，然后根据返回结果进行筛选。即使客户端支持并行 Tool Calling，原始响应通常仍要回到模型上下文。

问题在于，我们真的需要模型逐条处理这些数据吗？

在关注 MCP 工具规模时，很容易把注意力集中在工具数量和 token 消耗上。但 Code Mode 更有意思的地方，在于它让我们重新思考模型与执行环境之间的职责划分。

## 两种不同的上下文开销

MCP Server 可以暴露大量工具。一个接入 GitHub、数据库、文档系统和内部 API 的 Agent，面对几百甚至上千个工具并不罕见。工具规模增长带来的开销大致分为两类。

一类是**工具定义**。Agent 不一定需要知道所有工具的名称、描述和参数 Schema，却可能在任务开始时就收到整份工具目录。Tool Search 和 Progressive Disclosure 可以缓解这个问题：先发现相关工具，再按需获取完整定义。

另一类是**执行过程中的数据**。即使 Agent 已经找到正确的工具，多步任务中每一个中间结果仍可能回流到模型。上一个工具返回的大量数据，有时只是为了向下一个工具传递几个 ID，或做一次确定性的筛选。

MCPHub 早已有 Smart Routing：通过 `search_tools` 和 `call_tool` 按需发现和调用工具，并在 Progressive Disclosure 等配置下暴露 `describe_tool` 供客户端补充查询 Schema。它有效减少了模型需要看到的工具定义，却无法单独解决第二类开销。

如果模型已经知道后续步骤该如何执行，继续让它参与每一次数据传递和计算，其实并没有增加多少价值。

## Code Mode：把执行计划交给代码

2025 年 9 月，Cloudflare 在 [Code Mode: The better way to use MCP](https://blog.cloudflare.com/code-mode/) 中提出，将 MCP 工具转换成模型可以调用的 TypeScript API，让模型生成一段代码，在隔离环境里完成组合调用。同年 11 月，Anthropic 在 [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) 中也讨论了类似思路，其中包括用文件树组织工具定义、按需加载，以及在执行环境内处理数据。

后来 Cloudflare 将这种思路用于自己的 MCP Server，借助 `search` 和 `execute` 两个工具暴露整个 Cloudflare API。在其 [2026 年 2 月的文章](https://blog.cloudflare.com/code-mode-mcp/) 中，作者报告这两个工具的定义约消耗 1,000 tokens，而直接展开该 API 的工具定义约需要 117 万 tokens。这是特定 API 工具目录的测量结果，不是所有 Code Mode 任务都会获得的端到端降幅。

这些设计共享一个思路：与其让模型不断发出单次调用，不如让模型表达一个可执行的计划。

下面以开头的 PR 检查为例。假设模型通过工具发现与描述，已经知道了两个上游工具的参数和返回结构。它可以交给执行环境这样一段 JavaScript：

```javascript
const repo = { owner: 'samanhappy', repo: 'mcphub' };
const prs = await tools.call('github-list_pull_requests', {
  ...repo, state: 'open',
});

const failed = [];
const unchecked = [];
let processed = 0;
for (const pr of prs) {
  const status = await tools.call('github-get_commit_status', {
    ...repo, ref: pr.head.sha,
  }, { timeoutMs: 3000, throwOnError: false });

  if (!status.ok) {
    unchecked.push(pr.number);
  } else if (status.value.state === 'failure') {
    failed.push({ number: pr.number, title: pr.title });
  }
  processed++;
  tools.checkpoint({ failed, unchecked, processed, total: prs.length });
}

return { failed, unchecked, processed, total: prs.length };
```

这是简化示例，假设列表工具返回 PR 数组、状态工具返回包含 `state` 的对象；实际部署需按上游 Schema、认证和分页方式调整。代码的控制流通过模拟工具响应进行了验证，未连接真实 GitHub Server 执行。示例只检查合并状态为 `failure` 的 PR，并不试图覆盖所有 CI Check 类型。

注意它与传统方式的区别：模型仍然要理解用户目标、选择正确的工具、决定逻辑和解释最后的结果。循环、分支、字段提取和中间数据传递则交给程序。

对于 N 个 PR，获取列表和查询状态依然需要 N+1 次上游调用。减少的是模型参与的交互次数，以及必须进入模型上下文的数据，并不是凭空消除了网络请求。

| 方式 | 工具定义 | 中间结果 | 控制流 |
| --- | --- | --- | --- |
| 直接 Tool Calling | 通常预先提供可用工具 | 通常回到模型 | 模型逐轮决定，独立调用可并行 |
| Tool Search / Smart Routing | 按需发现、描述 | 通常仍回到模型 | 模型逐轮决定 |
| Code Mode + 发现机制 | 按需发现、描述 | 可留在执行环境，仅返回必要数据 | 模型生成代码，程序执行已表达的逻辑 |

所以 Code Mode 并不等同于 Tool Search。二者是互补关系。它也不是 MCP 新增的一种标准方法，而是一种可以通过现有 MCP 工具接口实现的执行模式。

## 执行环境放在哪里？

Code Mode 并不一定需要 MCP Gateway。一个拥有代码沙箱的 Agent Runtime 完全可以实现类似能力。Anthropic 的 [Programmatic Tool Calling](https://www.anthropic.com/research/advanced-tool-use) 就允许模型编写 Python，在代码执行环境中编排开发者显式开放的工具。Cloudflare 也提供了[客户端和服务端的多种集成方式](https://developers.cloudflare.com/agents/tools/codemode/)。

这两种部署位置有不同的工程取舍。

客户端执行更接近 Agent Runtime，可以复用本地工作区、已有的审批界面与执行上下文，也更便于在工具调用之间穿插模型推理。代价是每个客户端或应用都需要具备相应的执行与授权集成能力。

服务端执行则可以在一个统一的 MCP 接口后提供能力。客户端以普通工具调用发送代码，Gateway 在自己的执行环境中编排上游工具。只要客户端能发现、调用这些普通 MCP 工具，就不需要额外接入专用的客户端代码沙箱；实际效果仍取决于模型能否生成合适的代码、客户端是否能等待执行完成。

对于已经承担工具聚合、授权和审计职责的 MCP Gateway，这个位置尤其自然：编排可以下沉到离工具更近的地方，但不能因此绕开原有的控制边界。

## MCPHub 是如何实现的？

MCPHub 的 Code Mode 是 Smart Routing 的可选能力，默认关闭。管理员可在 Settings → Smart Routing → Code Mode 中开启，也可配置环境变量 `SMART_ROUTING_CODE_MODE_ENABLED=true`（需要 Smart Routing 可用）。随后，`$smart` 和 `$smart/<group>` 路由在保留原有发现和调用工具的同时，暴露：

- `execute_code({ code })`：运行模型生成的异步 JavaScript 函数体。
- `execute_code_read({ code })`：在相同沙箱运行代码，但只允许调用明确标注为只读、且未显式标注为破坏性的工具。开启 Code Mode 时默认也开启该入口，可独立关闭它。

在仍使用 `initialize` 握手的连接流程中，[Smart Routing instructions](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/smartRoutingInstructions.ts) 还会向客户端提示适合使用 Code Mode 的场景；具体 API 和限额放在工具描述中。

以下实现以 [2026 年 12 月 25 日查阅的 MCPHub main 源码快照](https://github.com/samanhappy/mcphub/tree/e1ca44e7d0023deb3592b84ba8cfb6136f823494) 为准。更早版本的接口与默认值可能不同。

### 模型如何发现能够调用的工具？

不需要为每个上游 MCP Server 生成一套完整的 SDK。MCPHub 在沙箱中提供了一组通用 API：

| API | 作用 |
| --- | --- |
| `await tools.search(query, options)` | 在调用者可见范围内搜索工具，可按标签或服务器筛选 |
| `await tools.describe(name)` | 按需获取工具 Schema 和生成的 TypeScript 调用签名 |
| `await tools.call(name, args, options)` | 调用已授权的上游工具 |
| `await tools.budget()` | 查看执行、搜索和剩余时间预算 |
| `tools.checkpoint(value)` | 保存最新的可 JSON 序列化的部分结果 |

其中 `tools.describe` 让 Code Mode 与 Progressive Disclosure 协同工作：搜索结果可以只有名称和简介；需要参数时再获取具体定义。生成的 TypeScript 签名用于帮助模型理解调用形式，实际沙箱执行的是 JavaScript，并不执行 TypeScript 的静态类型检查。

### 代码在什么地方运行？

MCPHub 使用编译为 WebAssembly 的 QuickJS-NG，运行在独立的 Node.js Worker Thread 内。每次运行创建相应的 JavaScript 环境。模型代码可以使用普通 JavaScript 控制流、Promise 和受限的宿主 API，但没有直接使用网络、文件系统、Node.js `process`、环境变量或模块加载器的能力。

```text
MCP Client / LLM
        | execute_code({ code })
        v
MCPHub request context (host)
        |
        | starts
        v
Worker Thread
  QuickJS-NG / WebAssembly
  guest JavaScript
        |
        | tools.search / describe / call
        | MessagePort RPC
        v
MCPHub host (same caller context)
  visibility -> authorization -> dispatch -> audit
        |
        v
Upstream MCP Servers / API tools
```

*示意：代码在 Worker 的 QuickJS 沙箱内运行，真正的工具访问则回到宿主线程完成。结果通过同一桥接路径返回沙箱，脚本最终返回选定的数据。*

执行 JavaScript 和执行上游操作是两件事。Worker Thread 的作用包括让同步计算不堵塞主事件循环，并使宿主能够在超时后终止 Worker；QuickJS 的独立运行时则限制了 guest code 能直接触达的能力。Worker Thread 本身并不是操作系统级安全隔离，WebAssembly 运行时和宿主桥接代码仍属于需要审计、更新和防御的可信计算基。

具体实现见 [quickjsWorkerRunner.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/codeMode/quickjsWorkerRunner.ts)。

### 权限没有随着代码一起下放

这可能是 Gateway 实现 Code Mode 时最重要的一点。

`tools.call` 并不是直接连接上游 Server 或带着用户 token 发起 HTTP 请求。它通过沙箱桥接回 MCPHub 原有的 `call_tool` 调度路径，并在调用者的请求及用户上下文中执行。工具可见性、分组、Key 作用域、Tool Policy、隐藏参数以及工具活动日志等原有机制仍然适用；搜索、描述和调用也会重新进入相应的授权路径。

递归调用 Code Mode 或直接调用保留的 Hub 内置工具会被拒绝。上游认证由宿主负责，凭据不会作为沙箱的环境变量或通用能力注入。

只读入口还有额外检查：工具必须显式声明 `readOnlyHint: true`，且 `destructiveHint` 不能为 `true`；无法解析工具元数据时，拒绝调用，而不是默认放行。这项检查在调度层也有防护。

不过，MCP 的 annotations 由上游自申报，是风险提示而非安全保证。一个不可信的上游完全可能错误地把写操作标记为只读。真正的只读边界仍需要可信工具、MCPHub Tool Policy 和上游最小权限凭据共同保障。相关背景见 [MCP 官方关于工具 annotations 的分析](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/)。

同样，沙箱没有直接网络能力，并不意味着它不能通过已授权的工具转移数据。跨系统的数据流、敏感输出和参数策略仍需治理。隔离解决的是代码本身的执行能力；授权解决的是代码代表谁、能够操作什么；两者缺一不可。

相关实现见 [mcpTools.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/mcpTools.ts) 和 [codeModeService.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/codeMode/codeModeService.ts)。

## 从「能执行」到「能处理失败」

Code Mode 的初版设计看起来并不复杂。真正让它从一个技术 Demo 变成可用的执行能力的，是那些只有在真实工作负载中才容易出现的问题。

MCPHub 的 [Issue #1567](https://github.com/samanhappy/mcphub/issues/1567) 最初就是一个来自社区的 Code Mode 提案；[PR #1572](https://github.com/samanhappy/mcphub/pull/1572) 在 2026 年 11 月引入了第一阶段实现。

随后的[社区实测报告](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7244377538) 很有参考价值。贡献者 @raman325 在 v1.3.2 的生产 Hub 上测试，接入了 27 个上游 Server、1,512 个工具。他报告在两个 Server 间串联 10 次调用用时约 1.17 秒，并把约 78 KB 的上游实体状态筛减至约 120 tokens 的返回值。该环境中四种元工具定义约为 1,309 tokens，完整工具目录则约为 68.3 万 tokens。

这些是贡献者在特定环境下报告的观测值，并非本文独立复现的基准测试；工具定义的差距也已经包含 Smart Routing 的收益，不能全部归功于 Code Mode。真正有意思的是报告揭露的失败场景。

例如，一个工具迟迟不返回，会耗光整段脚本的时间预算。即使此前四次调用已经成功，Worker 被终止后，模型能看到调用记录，却拿不到这些结果。如果一个批量任务中有某次调用报错，默认抛出异常又可能让剩下的所有操作都无法执行。

再比如，早期实现让搜索与真实执行共享一个调用预算，开启 Progressive Disclosure 后，脚本还缺少按需获取 Schema 的入口。这些单独看起来合理的设计，组合使用时却出现了问题。

后续的改进可以直接从 PR 和当前源码核对：

| 真实问题 | 后续改进 |
| --- | --- |
| 单个调用拖住整段脚本 | 单次调用 deadline；可捕获 `tool_timeout`（[#1613](https://github.com/samanhappy/mcphub/pull/1613)） |
| 搜索消耗执行预算，脚本无法感知剩余额度 | 独立的 search / call 预算，新增 `tools.budget()`（[#1864](https://github.com/samanhappy/mcphub/pull/1864)） |
| 超时后已取得的结果丢失 | `tools.checkpoint()` 将最新部分结果保存到宿主（[#1863](https://github.com/samanhappy/mcphub/pull/1863)） |
| 单次失败终止整个循环 | `throwOnError: false` 返回可处理的成功或失败结果（[#1865](https://github.com/samanhappy/mcphub/pull/1865)） |
| 搜索只返回简略定义，代码无法获取参数 | `tools.describe()` 复用原有发现策略（[#1867](https://github.com/samanhappy/mcphub/pull/1867)） |

与最初的关注点相比，这些改变更接近普通后端工程：超时、资源配额、失败隔离、授权、部分结果和可诊断性。

截至该源码快照，默认整段运行时间为 55 秒，JavaScript CPU 预算为 5 秒、QuickJS 堆内存为 32 MB，单次运行最多允许 50 次工具调用和 10 次搜索；每个中间结果上限为 512 KiB，最终返回值上限为 64 KiB，每实例最多同时运行 8 个沙箱。默认值可配置，旧部署已保存的配置也不会自动随新版本默认值变化。

这些限制各自解决不同的问题：例如，CPU 超时约束脚本计算，上游等待主要消耗 wall-clock 预算；中间结果上限保护沙箱输入，最终返回限制则防止数据再次淹没模型。启用工具结果压缩时，中间调用保留未压缩的结构化数据供代码处理，最终结果才进入压缩路径。

即便中间数据不返回模型，执行行为仍需可观察。成功结果包含 `value`、捕获的 `logs` 和 `toolCalls`（工具名称、成功与否、耗时等摘要）；失败结果包含错误类别、调用摘要及可选的 `partial`。摘要记录已结束的调用，不保证包含超时时仍在运行的调用，也不能代替宿主的审计日志。

还要区分两种不同的失败语义。单次调用超时后，已经发出的上游操作可能仍然在运行；它并不会因为脚本不再等待就自动撤销。`checkpoint` 保存的是当前执行的部分结果，不是持久化任务或可恢复事务。对有副作用的操作，重试仍需依赖幂等控制、业务确认或补偿机制。

Code Mode 目前也不支持脚本执行期间的上游 elicitation 转发，没有运行中的进度通知。55 秒默认值是为了尽量在常见 MCP TypeScript SDK 的默认请求超时（60 秒）以内结束，并不代表所有客户端都允许等待这么久。持续数分钟的任务、需要人中途作决定的工作流，不应该仅靠增大这个超时来解决。

详细配置和错误类型见 [Code Mode 文档](https://docs.mcphub.app/features/code-mode)，相关回归用例可见 [codeModeIntegration.test.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/tests/services/codeModeIntegration.test.ts)。

## 什么时候仍然应该直接调用工具？

只查一个天气、读取一条记录、执行一次明确的 API 调用，直接 Tool Calling 一般更简单。为了这种任务先生成脚本，再启动沙箱，可能得不偿失。

Code Mode 在批量处理、跨系统查询、依次传递 ID、聚合和筛选大量数据时特别有用。但如果任务的下一步取决于对一段长文本的语义理解，或者必须在每个重要操作前重新评估风险，那么让模型在关键节点重新介入，反而更合理。代码可以承载已知的控制流，却不能消除不确定性；生成的代码也一样可能写错。

这也解释了为什么 Code Mode 与 Skills、CLI 并不冲突。Skill 可以沉淀如何完成某个工作流程的知识；CLI 或 MCP 提供可调用能力；代码执行环境则可以把其中确定性的部分编排起来。如果 CLI 本来就能通过一个简单脚本完成同样工作，没有必要为了使用 Code Mode 再增加一层。Gateway 的额外价值在于让不同客户端共享工具发现、授权和观测能力。

对于长期、大规模或高风险的流程，还需要更明确的任务生命周期、人工审批、持久化状态与操作审计。一个短时的 JavaScript 沙箱不是工作流引擎，也不是业务事务。

回到最初的问题。Code Mode 的价值并不只是让 Agent 消耗更少的 token。更值得关注的是，我们开始有意识地划分三种职责：让模型形成判断，让代码表达和执行已经明确的步骤，让可信执行层约束权限、资源和外部副作用。

并非每个任务都需要这套设计。但当 Agent 开始频繁跨系统执行复杂工作时，模型不必再是一切数据与控制流的中转站。
