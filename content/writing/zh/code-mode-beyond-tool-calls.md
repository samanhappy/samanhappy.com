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
draft: false
---

![从逐次工具调用到有边界的程序化编排](/images/code-mode-beyond-tool-calls-cover.webp)

假设你给一个研发 Agent 下达这样一项任务：检查 MCPHub 仓库里所有打开的 Pull Request，找出 CI 失败的那些，再拉取异常检查的明细，整理成一份简明报告。

这不算复杂的业务。写成程序，基本就是获取列表、遍历查询状态、筛选出失败项、再拉取检查明细并截取摘要。然而，把这些操作交给一个只会常规调用工具的 Agent，事情就变得微妙起来：模型先调用 GitHub 工具拿到 PR 列表，读出每个 PR 的 commit SHA，再查询 CI 状态；拿到几十份状态结果后，挑出失败的 PR，再分别拉取具体的检查明细。即便 Host 支持并行调用，整个流程依然要经历多轮推理，几十 KB 甚至上百 KB 的原始 JSON 与检查输出也可能反复涌入模型上下文。

如果只是按固定条件做列表遍历、状态过滤和摘要裁剪，模型真的需要亲自搬运每一份中间数据吗？

这个问题并非凭空想象。2026 年 11 月，MCPHub 社区的一位用户在 [Issue #1567](https://github.com/samanhappy/mcphub/issues/1567) 中就用这个场景提出了 Code Mode 的需求。当时 MCPHub 已经能通过 Smart Routing 按需发现工具，但工具被找到之后，如何高效地完成多步骤工作，还是另一个问题。

谈 Code Mode 时，人们很容易先关注能减少多少工具定义、节省多少 Token。顺着这个案例往下看，更值得讨论的其实是：**在 Agent 的工作过程中，哪些事需要模型进行推理，哪些事应该交给代码执行？**

## 一、两种成本，不是同一个问题

MCP 的普及让 Agent 能用到越来越多的外部能力，同时带来了两类不同的上下文开销。

一类来自工具定义。假如 Host 把所有工具的名称、描述和 JSON Schema 都交给模型，一个拥有成百上千个工具的服务集群，可能在任务真正开始之前，就占据了大量上下文。工具搜索、按需加载 Schema 等 Progressive Disclosure 机制，主要解决的是这个问题。

另一类成本发生在工具执行期间。即便模型只知道两三个相关工具，常规逐跳调用在没有额外结果处理机制时，仍可能要求模型接收全部中间结果，再生成下一次工具调用的参数。这里可能包含大量日志、冗余字段，甚至只是作为下一个请求参数的 ID 或分页游标。这些数据需要被处理，却不一定需要被模型理解。

![图 1：逐次工具调用与 Code Mode 的执行路径对比](/images/code-mode-beyond-tool-calls-01-execution.zh.webp)

*图 1：概念示意。上方由模型在各轮调用之间处理结果；下方由运行环境遍历、按状态分支，只对失败项获取检查明细，再汇总必要结果。*

Code Mode 针对第二类成本引入了一种不同的交互方式：模型编写一段可执行程序，由运行环境调用工具、维护变量、处理循环和分支，最后把必要的结果返回给模型。它也可以和按需发现工具配合，进一步缓解第一类成本。

传统 Function Calling 并非不能并行调用工具。对于相互独立、事先已知的操作，Host 完全可以一次发起多个调用——例如拿到 30 个 PR 后，模型可以在下一轮并行发出 30 次状态查询，而不必真的逐个往返 30 轮。真正的分水岭在于**多跳数据依赖、动态分页与条件过滤**：先查列表，再查状态，只对失败项继续获取检查明细并截取摘要，程序本身就能一次性表达整条控制流，而不必在每一跳之间把成堆中间数据送回模型再做机械路由。

这也不是说模型应该完全脱离执行过程。遇到未知的数据结构、异常结果或语义不明确的情况，模型仍可能需要重新理解问题、修改程序，再发起下一轮执行。

## 二、代码是执行计划，模型负责决定计划

以上面的 PR 排查场景为例。GitHub 的 Commit Status 与 Check Runs 是两套机制，仅查询 Commit Status 可能漏掉 GitHub Actions 的失败。这里假设上游提供三个工具：列出 PR、通过 GitHub GraphQL 的 [`statusCheckRollup`](https://docs.github.com/en/graphql/reference/commits#statuscheckrollup) 获取聚合状态，以及读取其中的 `contexts` 并统一呈现 Check Run 与 Status Context 的名称、状态、摘要和链接。模型可以生成类似下面的程序（工具名与返回结构为示意约定，省略分页与重试，实际调用须依据上游 Schema）：

```javascript
const repo = { owner: "samanhappy", repo: "mcphub" };
const prs = await tools.call("github-list_pull_requests", {
  ...repo,
  state: "open",
});

const failed = [];
const unconfirmed = [];

for (const pr of prs) {
  const args = { ...repo, ref: pr.head.sha };
  const rollup = await tools.call("github-get_status_check_rollup", args);
  const state = rollup?.state ?? "UNKNOWN";

  if (!["FAILURE", "ERROR"].includes(state)) {
    if (state !== "SUCCESS") {
      unconfirmed.push({ number: pr.number, state });
    }
    continue;
  }

  const contexts = await tools.call("github-list_check_contexts", args);
  const reasons = contexts
    .filter((check) =>
      ["FAILURE", "ERROR", "TIMED_OUT", "STARTUP_FAILURE",
       "CANCELLED", "ACTION_REQUIRED", "STALE"].includes(check.state)
    )
    .map((check) => ({
      name: check.name,
      state: check.state,
      summary: (check.summary || "").slice(0, 200),
      url: check.url,
    }));

  failed.push({ number: pr.number, title: pr.title, reasons });
}

return { failed, unconfirmed };
```

模型要决定查询哪个仓库、选择哪些工具、哪些结论代表失败，以及最终如何向人呈现报告。至于从第 1 个 PR 遍历到第 30 个、跳过通过项、保留尚未确认的状态、只对失败项继续获取异常检查明细并截取摘要，交给代码执行远比让模型反复搬运上下文更自然。这里返回的是检查摘要和链接，而不是完整执行日志；如果要进一步定位根因，还可以按需查询失败 Job 的日志。

注意，Code Mode 不会神奇地消除 GitHub API 请求，也不保证上游延迟自动降低。如果 30 个 PR 里有 5 个失败，按示例的工具粒度，忽略分页、发现和重试，两种方式同样要执行 1 + 30 + 5 次工具调用（底层 HTTP 请求数取决于上游实现）；如果模型写成串行循环，单看网络耗时甚至可能慢于并行调用。它真正压缩的是**模型与执行环境之间的推理往返次数和中间数据流量**——无需把通过项的详细记录、完整检查上下文与冗余字段逐一送入模型上下文。

把程序写成确定性的逻辑，也并不意味着它没有新的失败模式。现实中不少上游 MCP 工具并没有声明完整的 `outputSchema`，模型写第一段脚本时往往不知道返回体究竟是 `pr.head.sha` 还是 `pr.head_sha`，有时不得不先跑一轮探针脚本查看样本结构，从而部分抵消单轮执行的收益。此外，写代码还会引入漏写 `return`、打爆日志或对简单查询过度编排等常见摩擦，对弱模型的异步编码与边界处理能力也是更高的考验。Code Mode 的价值是让确定的控制逻辑由代码表达，而不是把所有问题都宣称为确定性问题。

## 三、Code Mode 并不是凭空出现的

这种把“推理”与“执行”拆开的思路，其实比 MCP 要早。

2022 年 11 月公开的预印本 [PAL: Program-aided Language Models](https://arxiv.org/abs/2211.10435) 已经展示过类似的分工：语言模型负责将自然语言问题转化为程序，程序解释器负责实际计算。它研究的是数学、符号与算法推理，而非 MCP 工具调用，不能直接说它发明了 Code Mode，但两者体现了相通的工程思想。

后来，代码执行环境与 Agent 工具生态逐渐成熟，这种分工有了更直接的应用场景。

![图 2：从程序辅助推理到 Code Mode 的几个演进节点](/images/code-mode-beyond-tool-calls-02-history.zh.webp)

*图 2：选取若干代表性公开节点，非穷尽技术谱系，也不表示不同团队之间存在直接的技术继承关系。*

2025 年 9 月 26 日，Cloudflare 在 [Code Mode: The better way to use MCP](https://blog.cloudflare.com/code-mode/) 中给出了这个名字，并将 MCP 工具转换为 TypeScript API，让模型编写调用 API 的程序，再在受限环境中执行。除了减少推理往返，他们还提出了一个有意思的假设：模型在训练中已经见过大量真实代码，因此可能更容易通过代码组合复杂接口。不过，这并不意味着任何模型、任何任务都能通过 Code Mode 获得更高准确率。

同年 11 月 4 日，Anthropic 在 [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) 中从另一个角度阐述了相近的思路：把外部工具表示为可以按需读取的代码接口，让中间数据留在执行环境中。11 月 24 日，Anthropic 又正式介绍了 [Programmatic Tool Calling（PTC）和 Tool Search Tool](https://www.anthropic.com/research/advanced-tool-use)，分别面向程序化执行与工具发现。

2026 年 2 月 20 日，Cloudflare 进一步推出了面向自身完整 API 的 [服务端 Code Mode MCP Server](https://blog.cloudflare.com/code-mode-mcp/)。对外只有 `search` 和 `execute` 两个入口，在隔离环境中分别运行针对 OpenAPI 描述的查询代码和真正调用 API 的代码。按 Cloudflare 披露的 tiktoken 统计，其完整 API 的工具定义原本约需 117 万输入 Token，采用该接口后，暴露的工具定义约为 1,000 Token。这是特定平台的工具定义开销对比，并不是所有 Agent 任务的端到端成本都能减少 99.9%。

Cloudflare 随后把这一思路推广到 [企业 MCP Server Portals](https://blog.cloudflare.com/enterprise-mcp/)，将工具发现、程序化执行和集中审计结合起来。2026 年 11 月，Code Mode 也进入了 MCPHub 的 Smart Routing。

这条演进脉络有两个容易混淆之处：Code Mode 首先是一种 Agent 工程模式，而不是 MCP 核心协议里一个名为 Code Mode 的标准方法；其次，执行环境不一定在客户端，也不一定在 MCP Server 上——执行位置是一项架构选择。如果这段代码不在 Agent 自己的运行环境里执行，而是放进 MCP Gateway 内部，架构应该是什么样？

## 四、在网关里实现 Code Mode：MCPHub 的架构取舍

我在[介绍 MCPHub Smart Routing 的文章](/writing/smart-routing)里讨论过如何用向量语义搜索收敛大规模工具集合（通过 `search_tools`、`describe_tool` 与 `call_tool` 按需发现和调用）。Code Mode 没有推翻这套机制：2026 年 11 月 26 日，[PR #1572](https://github.com/samanhappy/mcphub/pull/1572) 将它作为 Smart Routing 的可选能力接入（默认关闭）。在 `$smart` 与 `$smart/<group>` 路由启用后，新增 `execute_code({ code })`，以及默认开启、可单独关闭的 `execute_code_read({ code })`。它们都是普通 MCP 工具，Host 无需适配新协议即可调用，实际效果仍取决于模型对工具的理解和使用能力。MCPHub 也会在初始化指令中提示适用场景。

![图 3：MCPHub Code Mode 的运行与授权边界](/images/code-mode-beyond-tool-calls-03-architecture.zh.webp)

*图 3：根据 MCPHub 源码绘制的简化架构，展示 Host、网关控制流、沙箱编排与上游服务之间的边界；沙箱不能绕过网关直接访问上游服务。*

在沙箱接口设计上，Cloudflare 早期的 Agents SDK 将 MCP 工具描述转换为 TypeScript API，让模型看到具名函数与类型定义；MCPHub 则提供一组轻量的通用动态桥接 API：

| 沙箱 API | 职责 |
| --- | --- |
| `tools.search(query, options?)` | 在调用者范围内发现工具，可按标签和服务器过滤 |
| `tools.describe(name)` | 按需获取 Schema、TypeScript 调用签名及可用注解 |
| `tools.call(name, args, options?)` | 走原有 Smart Routing 调用链路执行工具 |
| `tools.budget()` / `tools.checkpoint(value)` | 读取剩余预算，保存最近一次可序列化的部分结果 |
| `console.log(...)` | 捕获受限大小的运行日志 |

这两种接口有不同的取舍。具名函数与类型定义让模型更容易理解调用形式；通用桥接则便于在跨服务器、动态变化且受调用者权限约束的工具目录中按需发现与调用，不必预先暴露完整接口。代价是调用名称和参数由脚本在运行时传入，更依赖准确的工具描述，因此 MCPHub 又通过 `tools.describe()` 按需返回 Schema 与 TypeScript 签名。类型描述有助于生成正确的程序，并不自动等于编译期类型校验。

执行引擎采用编译为 WebAssembly 的 QuickJS-NG，运行在 Node.js 的独立 `worker_threads` 中：脚本无法直接接触 `process`、文件系统或网络，所有工具调用都经由消息桥接回到宿主上下文执行。Smart Routing 负责找到工具，Code Mode 负责把工具编排成短小的程序。截至 2026 年 12 月 25 日，核心实现位于 [`codeModeService.ts`](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/codeMode/codeModeService.ts)、[`quickjsWorkerRunner.ts`](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/codeMode/quickjsWorkerRunner.ts) 与 [`mcpTools.ts`](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/mcpTools.ts)。

## 五、沙箱只是隔离，授权仍然发生在宿主

如果模型写出来的程序能够任意访问网络、读取环境变量或绕过网关策略，Code Mode 反而会成为新的安全缺口。MCPHub 守住的一条底线是：**代码可以组合多次工具调用，但不能凭借代码获得额外权限。**

每一次 `tools.call()` 与 `tools.describe()` 都会回到宿主的 Smart Routing 链路，沿用原有的 caller context、分组可见性、Tool Policies、隐藏参数及活动日志等机制。启用可选的 Tool Call Guard 时，实际子调用参数仍会接受检查；内置文件暂存工具与递归元工具调用则会被拒绝。上游连接凭据由宿主管理，无需注入脚本，但工具输出与日志仍可能携带敏感数据，需要单独治理。

从攻防的另一面看，Code Mode 也会改变**间接提示词注入（Prompt Injection）**的暴露面：把几十 KB 不可信的外部文本留在沙箱里做结构化过滤、只把有限摘要交回模型，有机会减少不可信文本直接进入模型上下文的暴露面，但摘要本身仍可能包含恶意指令；但若允许写操作的脚本把不可信输出直接拼进下游写接口参数，也可能在单次执行里批量放大误操作。

另外有两处边界必须保持清醒：一是 `execute_code_read` 依赖上游声明的 `readOnlyHint: true` 且无 `destructiveHint: true`（解析失败时默认拒绝），但工具注解由上游自行声明，不能替代真正的 Tool Policies 与上游权限隔离；二是 QuickJS / WebAssembly 与工作线程仍位于网关进程内，并非独立虚拟机，强多租户或不可信插件场景仍需评估进程级乃至更强隔离。

## 六、从生产反馈到受限执行边界

Code Mode 落地后，[社区用户 raman325 对 v1.3.2 的生产测试反馈](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7244377538) 很有代表性：一个 Docker 实例挂载 27 个上游服务器、1,512 个工具，共用一个 `$smart` 路由。在他的测试中，跨两个服务连续调用 10 次耗时 1.17 秒，约 78 KB 上游数据被过滤为约 120 Token；四个入口工具约占 1,309 Token，远小于完整目录的约 68.3 万 Token。

这些数据仅反映特定环境，并非通用性能承诺。更有价值的是他暴露出的真实工程痛点：一段能在 Demo 里跑通的循环，一旦接上真实分布式系统，立刻会撞上三类难题——**预算隔离与防饥饿**、**部分失败的容错与进度留存**，以及**运行时自省**。

![图 4：从生产反馈到 Code Mode 的可靠性改进](/images/code-mode-beyond-tool-calls-04-reliability.zh.webp)

*图 4：根据 Issue #1567 与后续 PR 整理，展示单次脚本中部分任务失败后仍可保留进度的能力；不表示上游操作具有事务性。*

MCPHub 后续的一组 PR 正是围绕这三类问题落地的：

| 工程命题 | 早期痛点与后续改进 |
| --- | --- |
| 预算隔离与防饥饿 | 单个慢调用拖死整段脚本、搜索与调用争抢同一配额 → 引入单次调用 deadline 与只读校验 fail-closed（[#1613](https://github.com/samanhappy/mcphub/pull/1613)），拆分搜索与调用配额并提供 `tools.budget()`（[#1864](https://github.com/samanhappy/mcphub/pull/1864)），调优默认上限（[#1868](https://github.com/samanhappy/mcphub/pull/1868)） |
| 容错与进度留存 | 单次失败中断循环、worker 终止后已得结果丢失 → 支持 `throwOnError: false` 返回结构化错误（[#1865](https://github.com/samanhappy/mcphub/pull/1865)），提供 `tools.checkpoint()` 携带最近部分结果（[#1863](https://github.com/samanhappy/mcphub/pull/1863)） |
| 运行时自省 | 开启渐进披露后脚本内缺少查 Schema 的入口 → 新增 `tools.describe()`（[#1867](https://github.com/samanhappy/mcphub/pull/1867)） |

后续用户在 [v1.3.15 的复测](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7826828267) 中通过强制设置 1 ms 的单次调用 deadline，验证了捕获超时后继续执行的机制，但并未复现最初真正挂起的上游。回到最初的 PR 排查循环，脚本现在可以在迭代前查预算、用 `throwOnError: false` 记下调用失败项并通过 `checkpoint` 保留最近的部分结果，不必因第 29 次异常丢掉前 28 次的工作。但仍要分清边界：**超时不等于取消上游请求，checkpoint 也不会回滚已发生的写操作副作用**，重试与去重依旧取决于业务接口。

在网关里运行代码还必须面对协议与资源约束（具体内存、调用次数、字节上限等默认值见[配置定义](https://github.com/samanhappy/mcphub/blob/85ff3d3a7956f9da32d76baab3d8fec7eb58add6/src/services/codeMode/types.ts)与 [Code Mode 文档](https://docs.mcphub.app/features/code-mode)）。两个限制尤为关键：一是默认总运行时间卡在 55 秒，以避开 MCP TypeScript SDK 常见的 60 秒默认请求超时（当前运行期间不发送进度通知）；二是脚本内不支持上游 Elicitation（交互式追问，会返回 `elicitation_unsupported`）。它本质上是一次受限短运行，而不是持久化任务调度器。

## 七、把执行放在哪里？

跳出 MCPHub，回到整个 Agent 工程生态，一个绕不开的问题是：**如果 Agent 已经有本地或容器里的 Bash / Python 沙箱，直接写脚本调 `gh` CLI 或 `curl` 不行吗？为什么还要 MCP Code Mode？**

答案取决于运行环境与治理边界。个人研发环境或单机 Coding Agent 里，如果已有成熟 CLI、文件系统和丰富语言生态，直接用终端往往更简单、更灵活。服务端或网关侧 Code Mode 的优势在另一类场景更明显：Agent 需要跨多个企业内部或 SaaS 服务协作，部分服务缺少合适的 CLI，团队又希望将上游凭据与脚本隔离，并统一实施权限策略与集中审计。CLI 也可以实现类似治理，但通常需要额外的代理和基础设施。对于浏览器端等没有本地代码环境的轻量 Host，服务端与网关侧 Code Mode 还能降低接入程序化编排的门槛。

把常见的五种执行形态放在一起，各自的取舍就很清晰：

| 方式 | 主要机制 | 适用场景与取舍 |
| --- | --- | --- |
| 本地 / 容器 Bash + CLI | 终端沙箱运行脚本调用 CLI / SDK | 适合本地研发与数据处理；需管理环境、凭据与访问策略 |
| Agent 侧程序化调用 | Agent 自有或模型平台托管的执行环境，通过工具代理调用能力（如 Anthropic PTC） | 便于与已有 Harness 集成；沙箱与工具调用治理由 Host 或平台承担 |
| 服务方侧 Code Mode | 平台为自身 OpenAPI 暴露搜索与执行入口（如 Cloudflare） | 适合单一超大平台精细控制；运行边界由服务方承担 |
| Gateway 侧 Code Mode | 网关将沙箱接入聚合工具路由（如 MCPHub） | 适合多 Host 复用跨服务发现与治理；网关承担资源与隔离成本 |
| 常规工具调用 | 直接或按需逐个 / 并行调用工具 | 简单任务、需人工介入或中途推理时最直接 |

这些并非互斥选择。拥有本地终端的 Agent 可以同时连接企业 MCP Gateway；反过来，高频、固定且成熟的多步骤流程，最稳妥的做法往往不是每次让模型临场写代码，而是直接固化成一个普通业务工具。

## 写在最后

在前一篇[关于 2026 年 MCP 演进的文章](/writing/mcp-2026-beyond-tool-calls)里，我讨论了协议如何支持 Agent 与外部世界更丰富的协作，包括 Tasks、Events、Skills 和 MCP Apps。Code Mode 所关注的问题与之相邻，却位于另一层：当外部能力已经能够被发现和调用时，怎样组织它们才更合理？

一条有用的划分是：模型负责理解目标、做判断、遇到未知时调整策略；代码负责已知的数据依赖、循环、计算和结果整形；Gateway 与业务服务分别负责执行边界的授权、限制和业务规则。

确定性并不来自 Code Mode 这几个字，而来自我们能否把确定的部分从不确定的推理中识别出来，并用精确的程序表达它。程序也可能有错误，网络也可能失败，所以执行环境需要允许失败、保留证据，并清楚地拒绝越权。

下次给 Agent 设计一个新的工具或工作流时，除了考虑工具描述是否清晰、上下文是否足够紧凑，还可以多问一个问题：**这个任务的下一步，真的需要模型再想一次吗？**
