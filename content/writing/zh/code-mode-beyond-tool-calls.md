---
title: Code Mode：把确定性的工作交还给代码
description: 从程序辅助推理到 MCP 的 Code Mode，理解模型与执行环境的职责分工，以及把执行交给代码的代价。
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

这不算复杂的业务。写成程序，无非就是获取列表、遍历查询状态、筛选失败项，再获取检查明细。然而，把这件事交给一个只会常规调用工具的 Agent，模型得先拿到 PR 列表，读出每个 PR 的 commit SHA，再查询状态；拿到一堆结果后，挑出失败项，继续查询检查明细。即便 Host 支持并行调用，这些步骤也可能产生多轮推理以及大量中间数据。

如果只是沿着明确的数据依赖做机械处理，模型真的需要亲自读过每一份数据吗？

2026 年 11 月，MCPHub 社区的一位用户就在 [Issue #1567](https://github.com/samanhappy/mcphub/issues/1567) 中用类似的场景提出了 Code Mode 的需求。彼时 MCPHub 已经有了 Smart Routing，可以按需发现工具。这个需求指向的却是一个不同的问题：找到工具之后，如何组织它们完成任务？

人们谈论 Code Mode 时，往往先关注工具数量和 Token 消耗。但顺着这个问题追下去，我更关心的是：**在 Agent 的工作过程中，哪些事值得模型再推理一次，哪些事应该交给代码执行？**

## 一、Code Mode 到底改变了什么？

MCP 生态不断扩大，Agent 面对的上下文开销也随之增长。这里其实有两类成本。

一类发生在任务开始之前。如果把数百甚至数千个工具的名称、描述和 Schema 全部交给模型，很多上下文会消耗在最终根本用不到的工具定义上。工具搜索、按需读取 Schema 等 Progressive Disclosure 机制解决的是这一类问题。

另一类发生在任务执行期间。即便模型只知道少数几个相关工具，常规的逐跳调用仍可能让它在每一跳接收完整结果，再生成下一次调用的参数。这里有大量冗余字段、日志、ID 和分页游标。这些数据需要被处理，却未必需要被模型理解。

![图 1：逐次工具调用与 Code Mode 的执行路径对比](/images/code-mode-beyond-tool-calls-01-execution.zh.webp)

*图 1：蓝色路径表示模型在各轮调用间处理结果；绿色路径由受限执行环境完成遍历、分支和数据整形，只将必要结果返回给模型。两者都需要真实执行上游工具。*

传统 Function Calling 并非不能并行。拿到 30 个 PR 后，Host 完全可以在下一轮并行查询 30 个状态，而不必机械地来回 30 次。真正的区别在于多跳数据依赖：先拿到列表，依据上一步返回的状态决定下一步，再动态过滤、分页或聚合。即使每一层都充分并行，层与层之间仍可能需要模型参与。

Code Mode 让模型把这段控制流一次性表达为程序，再由执行环境完成。工具搜索让模型少看无关的工具；程序化编排让模型少看无关的中间数据。两者可以结合，但不应混为一谈。

以上面的 PR 排查为例，模型可以把查询过程写成下面这样的逻辑：

```javascript
// 示意接口：查询聚合检查状态，只获取失败项的检查摘要
const prs = await listOpenPRs("samanhappy/mcphub");
const failed = [];
const unconfirmed = [];

for (const pr of prs) {
  const state = await getCheckRollupState(pr.head.sha);
  if (["FAILURE", "ERROR"].includes(state)) {
    failed.push({
      number: pr.number,
      checks: await getFailedCheckSummaries(pr.head.sha),
    });
  } else if (state !== "SUCCESS") {
    unconfirmed.push({ number: pr.number, state });
  }
}

return { failed, unconfirmed };
```

这里的函数是抽象的工具接口，并非现成 GitHub MCP 工具名；具体调用需根据上游 Schema 实现。例如可以用 GitHub GraphQL 的 [statusCheckRollup](https://docs.github.com/en/graphql/reference/commits#statuscheckrollup) 同时覆盖 Commit Status 和 Check Runs，而不是只查其中一种。示例省略分页、异常处理和重试。

如果 30 个 PR 中有 5 个失败，忽略分页与重试，两种方式在上述工具粒度下仍然需要 1 + 30 + 5 次调用。Code Mode 没有消除任何必要的 GitHub 请求，串行执行甚至可能比并行调用更慢。它减少的是模型的推理往返，以及在运行环境和模型上下文之间搬运的数据。

这不是只有理论推导。[Anthropic 公布的 Programmatic Tool Calling（PTC）评测](https://www.anthropic.com/research/advanced-tool-use)中，复杂研究任务的平均 Token 用量从 43,588 降至 27,297，下降约 37%。这是特定模型与评测条件下的结果，不是 MCPHub 的实测数据，也不能外推为所有任务的收益。

**Code Mode 的价值不在于让模型能做更多，而在于让模型不必亲自做完每一步。**

## 二、代码接管的是已经明确的控制流

程序化工具调用并没有消除推理，而是改变了推理发生的位置。

在 PR 排查场景里，哪些状态代表失败、哪些需要人工确认、是否需要进一步查找根因，这些取决于任务目标，仍由模型判断。目标和规则明确之后，遍历 PR、判断状态、截取摘要就更适合由程序完成。

这里有一条容易被忽略的边界：**代码的确定性不代表模型生成的代码一定正确。** 假如模型把未知状态当成了成功，程序反而会非常稳定地漏掉那些 PR；如果一个工具没有完整的输出 Schema，模型也可能需要先查询样本，再根据实际结构修改脚本。把错误的假设放进程序，并不会让假设变得正确。

所以，更合理的分工不是让模型编写一段程序之后就退出，而是让它在需要理解和判断时介入，在问题已经明确时将控制权交给执行环境。发现未知情况，再把问题交回模型。

这也解释了为何不是每个工具调用都需要 Code Mode。查一次天气、读取一个小对象，模型直接调用工具通常就足够了；真正有价值的是一个自然语言目标之下出现了成批、重复、有依赖但不需要持续语义判断的操作。

## 三、Code Mode 并不是凭空出现的

这种把推理和执行拆开的思路，其实比 MCP 要早。

2022 年 11 月公开的预印本 [PAL: Program-aided Language Models](https://arxiv.org/abs/2211.10435) 展示了相似的分工：语言模型将自然语言问题转化为程序，解释器负责执行计算。它研究的是数学、符号与算法推理，不是 MCP 工具调用，却体现了同一种工程直觉——让更可靠的执行机制承担规则已经明确的工作。

![图 2：从程序辅助推理到 Code Mode 的几个演进节点](/images/code-mode-beyond-tool-calls-02-history.zh.webp)

*图 2：若干代表性公开节点，非穷尽技术谱系，也不表示团队之间存在直接的技术继承关系。*

2025 年 9 月，Cloudflare 在 [Code Mode: The better way to use MCP](https://blog.cloudflare.com/code-mode/) 中给出了这个名字，把 MCP 工具转换为 TypeScript API，让模型编写调用这些接口的代码，在受限环境中完成编排。它提出了另一个有意思的假设：模型在训练中见过大量真实代码，可能更擅长通过程序表达复杂的接口组合。

同年 11 月，Anthropic 在 [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) 中讨论如何让工具定义按需读取、中间数据留在代码执行环境，随后将 [Programmatic Tool Calling 和 Tool Search Tool](https://www.anthropic.com/research/advanced-tool-use) 作为两项能力推出。

2026 年 2 月，Cloudflare 进一步推出面向自身完整 API 的 [服务端 Code Mode MCP Server](https://blog.cloudflare.com/code-mode-mcp/)，对外以搜索和执行两个入口暴露庞大的 API 目录。按照官方披露的 tiktoken 统计，暴露工具定义的开销从约 117 万输入 Token 收敛到约 1,000 Token。它体现的是工具发现层的收益，并非所有任务的端到端消耗都会降到原来的千分之一。

Cloudflare 随后将这一模式推广到[企业 MCP Server Portals](https://blog.cloudflare.com/enterprise-mcp/)。同年 11 月，Code Mode 进入 MCPHub 的 Smart Routing。

Code Mode 是一种 Agent 工程模式，而不是 MCP 核心协议里的标准方法；执行位置则是另一项架构选择。

从程序辅助推理到程序化工具调用，共同的方向是让模型不再独自完成全部计算和机械编排。但现在又多了一个问题：这些程序不再只是做算术，而是在访问企业服务、查询真实数据，甚至触发写操作。它们应该在哪里执行，又由谁约束？

## 四、当 Code Mode 进入 MCP Gateway

MCPHub 的实践提供了一个观察窗口。[PR #1572](https://github.com/samanhappy/mcphub/pull/1572) 将 Code Mode 作为 Smart Routing 的可选能力接入。原有的工具发现和调用机制没有被推翻，只是在网关内增加了运行短脚本的入口，允许模型在执行期间发现工具、获取定义，并编排多次调用。

![图 3：MCPHub Code Mode 的运行与授权边界](/images/code-mode-beyond-tool-calls-03-architecture.zh.webp)

*图 3：绿色区域执行模型生成的程序；蓝色宿主链路保留工具调用的授权与治理责任。*

MCPHub 选用了 QuickJS/WASM 和 Node.js Worker Thread，这是适合轻量自托管的一种取舍。更重要的不是选了哪个 JavaScript 引擎，而是脚本没有直接访问网络、文件系统和上游凭据的能力，其子调用仍须经过原有 Smart Routing 路径，在实际派发时沿用调用者身份和权限策略。

这并不等于沙箱本身就是授权边界。只读入口仍依赖上游工具注解，真正的权限约束来自网关策略与上游服务；Worker Thread 也没有提供独立 OS 进程级隔离。对于更高安全要求的场景，还需评估更强的隔离方式，以及宿主处理桥接请求的资源限制。脚本不应拥有额外工具权限，不代表引入代码执行后没有新的攻击面。

[社区用户对 v1.3.2 的反馈](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7244377538)给出了一个真实样本：一个实例接入 27 个上游服务器、1,512 个工具；一次跨两个服务的 10 次调用耗时 1.17 秒，约 78 KB 上游数据被过滤为约 120 Token。这个数据是用户报告的单次场景结果，没有与传统调用进行受控对比，不能当作普适性能基准。

反馈中更有意思的部分是，慢调用、预算耗尽以及部分失败会影响整段程序。于是后续实现将搜索和调用分开计量，并引入单次超时、结构化错误和部分结果留存等机制。它们不是编排本身的新算法，而是让程序面对真实外部系统时必不可少的约束。具体接口与限制见 [MCPHub Code Mode 文档](https://docs.mcphub.app/features/code-mode)。

这些机制也有明确的边界：超时不保证上游操作被取消，保留部分结果也不能回滚已经发生的写操作。这仍是受限短脚本的执行环境，而非持久化工作流引擎。

这个案例真正值得提炼的经验是：**更换编排方式，不应该改变工具的授权规则；缩短模型的推理路径，也不意味着可以缩短系统的安全边界。**

## 五、Code Mode 并不是银弹

如果 Agent 已经拥有 Bash 或 Python 沙箱，直接用 `gh` CLI、SDK 或 `curl` 写脚本不行吗？事实上，很多 Coding Agent 在没有 Code Mode 这个名字时，就已经能够这么做了。

真正的区别在于执行环境在哪里，以及凭据、权限、资源和副作用由谁管理。

Anthropic PTC 将程序运行在模型平台的执行环境中，工具仍由调用方执行；Cloudflare 既在 Agent SDK 层提供 Code Mode，也为自身 API 提供服务端入口。Gateway 侧则是另一种选择：将程序化编排接入聚合工具的同一治理链路，使不同的 Host 可以共享发现和调用能力。

这些位置之间没有绝对优劣。对于本地开发者，成熟的 CLI、文件系统和语言生态通常能带来更高的自由度；对于多个企业 SaaS 与内部服务之间的协作，把执行放到网关一侧可能更便于统一管理凭据、权限和审计，但网关也因此承担了更多资源治理和运行时安全责任。CLI 同样可以通过代理、受限凭据和沙箱实现治理，只是需要相应基础设施。

即便都选择网关侧，实现仍有不同取舍。例如 [Labby](https://github.com/dinglebear-ai/labby/blob/main/docs/dev/CODE_MODE.md) 将 QuickJS 放在独立 Runner 进程中，并提供可选的 microVM 隔离。更强隔离可能带来额外的运行与部署成本，而轻量沙箱的便利也不等于适合所有信任模型。

把常见的选择放在一起：

| 执行方式 | 更适合的任务 | 需要承担的责任 |
| --- | --- | --- |
| 常规工具调用 | 简单查询、需要中途理解结果或人工确认 | Host 的调用与交互治理 |
| 本地脚本 + CLI / SDK | 本地研发、文件处理、已有终端生态 | 本地环境、凭据与访问控制 |
| Agent 侧 Code Mode（如 Anthropic PTC） | 已有 Agent 或模型平台的工具调用链路 | Host 或平台的沙箱与工具代理 |
| 服务方 / Gateway 侧 Code Mode | 大规模工具发现和跨服务编排 | 服务方或网关的隔离、预算与授权 |
| 固化的业务工具或工作流 | 高频重复、规则稳定、需要可靠恢复的业务操作 | 业务层的契约、测试、状态及幂等设计 |

最后一种尤其值得重视。一个规则已经稳定的流程，如果每次都让模型临场编写程序，相当于不断重新实现一遍业务逻辑。对于结算、部署、审批之类需要明确责任的操作，固化成经过测试的工具或工作流，通常比自由编排更加可靠。Code Mode 擅长的是连接尚未固化的任务目标与已有的原子能力，而非替代所有业务抽象。

## 写在最后

在前一篇[关于 2026 年 MCP 演进的文章](/writing/mcp-2026-beyond-tool-calls)里，我讨论了协议如何支持 Agent 与外部世界更丰富的协作。Code Mode 所关注的问题与之相邻，却位于另一层：当外部能力已经可以被发现和调用时，怎样组织它们才更合理？

模型负责理解目标、做判断、遇到未知时调整策略；代码负责已知的数据依赖、循环、计算和结果整形；承载执行的系统负责约束资源、检查权限和提供可理解的失败结果。

确定性并不来自 Code Mode 这几个字，而来自我们能否把确定的部分从尚未解决的推理问题中识别出来，并用精确的程序表达它。

下次给 Agent 设计一个新的工具或工作流时，除了考虑工具描述是否清晰、上下文是否足够紧凑，还可以多问一个问题：**这个任务的下一步，真的需要模型再想一次吗？**
