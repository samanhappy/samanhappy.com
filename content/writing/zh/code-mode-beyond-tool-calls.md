---
title: Code Mode：把确定性的工作交还给代码
description: 从 MCPHub 社区的一次 PR 排查需求说起，聊聊哪些工作值得交给代码，以及在网关里运行代码的代价。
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

2026 年 11 月，MCPHub 社区的一位用户在 [Issue #1567](https://github.com/samanhappy/mcphub/issues/1567) 里提了个需求。用户举的例子，我自己维护开源项目时也很熟悉：

> 列出我所有还开着的 PR，逐个查一下 CI，把失败的汇总给我。

当时 MCPHub 已经有了 Smart Routing。哪怕网关后面接了上千个工具，模型也可以按需搜索，找到查 PR 和查 CI 的那几个工具就够了。

麻烦出在找到工具之后。

拿 MCPHub 仓库来说，假设现在有 30 个打开的 PR。模型拿到列表，得把 30 个 commit SHA 从结果里抄出来，填进下一批调用的参数里。等 30 份检查状态回来，再挑出失败的那几个，接着查明细。

如果我自己写脚本，传递 SHA 这件事连一行单独的代码都用不上。换成 Agent，为什么要让模型亲自抄一遍？

## 一、36 次调用，模型要参与几次？

先把两笔容易混在一起的账分开。

把上千个工具的名称、描述和 Schema 一股脑塞进上下文，模型还没开始干活，Token 就花掉了一大截。工具搜索、按需读取 Schema 这类渐进式披露（Progressive Disclosure）机制，省的是这笔开销。

现在假设模型一开始就知道该用哪几个工具。PR 列表里的分支名、作者、标签，检查结果里的日志、链接、各种 ID，还是可能一批批进入模型的上下文。用户想看的是一份失败清单，光是为了拿到这份清单，模型就得读完不少最后用不上的数据。

![图 1：逐次工具调用与 Code Mode 的执行路径对比](/images/code-mode-beyond-tool-calls-01-execution.zh.webp)

*图 1：蓝色路径由模型在各轮调用之间处理结果；绿色路径由受限执行环境完成遍历、分支和数据整形。两条路径都要调用上游工具。*

常规 Function Calling 也能并行。拿到 PR 列表后，Host 完全可以一口气发出 30 个状态查询。可要查哪几个 PR 的失败明细，得等状态回来才知道。这时，通常又轮到模型出场了。

用 Code Mode，模型可以事先把「等结果回来以后怎么做」也写进去：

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

这里用的是假想的工具接口，省略了分页、异常处理和重试。如果对接 GitHub GraphQL，可以用 [statusCheckRollup](https://docs.github.com/en/graphql/reference/commits#statuscheckrollup) 同时查看 Commit Status 和 Check Runs。

假设有 5 个 PR 失败，按上面的工具粒度，两边都是 1 + 30 + 5，共 36 次上游工具调用。这段脚本还老老实实地在循环里逐个 `await`，论耗时，很可能跑不过并行调用的 Host。

省下来的两趟，是模型读完列表再发起状态查询、读完状态再发起明细查询。现在执行环境自己就能顺着 SHA 查下去，模型拿到的是失败摘要和一份尚不能下结论的名单。

如果能直接写 GraphQL 查询，我会把 PR 列表和检查状态一起取回来，先省掉那 30 次逐个查询。做网关经常碰到的情况是，上游只给了几个现成的工具，接口粒度由不得你选。这时，能把它们串起来就很有用。

至于少读中间结果能省多少 Token，[Anthropic 公布的 Programmatic Tool Calling（PTC）评测](https://www.anthropic.com/research/advanced-tool-use)给了一个参考：在复杂研究任务中，平均用量从 43,588 降到 27,297，约省了 37%。这个数字来自他们的评测，和上面这 30 个 PR 无关。

## 二、既然能写成脚本，为什么不提前写好？

如果每天早上都要看同一份 CI 报告，我会把脚本写好，测过，定时跑。每天让模型重新写一遍，光是确认它今天有没有漏掉哪种失败状态，就够费事了。

但翻 PR 的时候，我可能临时想换个问法：

> 这几个失败的 PR 里，哪些挂在了同一个测试上？再看看主分支最近几次构建里，这个测试有没有失败过。

这次得按测试名称分组，还要去查主分支。要是每多追问一句，MCPHub 就得多提供一个专用工具，光 GitHub 这一个上游就有做不完的组合。

**我觉得 Code Mode 最好用的地方，就在于这一次要怎么查已经很清楚，下次还会不会这么查却很难说。**

回头看前面那段代码，我特意留了一个 `unconfirmed`。假如 30 个 PR 里有 5 个失败、8 个还在跑，只返回那 5 个，读报告的人很容易以为另外 25 个都过了。程序会一丝不差地执行模型写下的规则，哪怕规则里漏了一种情况。

同样，脚本可以把同名测试的失败记录摆在一起。至于它们是不是同一个原因引起的，可能还得读日志、看代码。到这一步，我才希望模型再仔细想想。

## 三、从算一道题到调用一组工具

让模型写程序，把计算交给解释器，这个思路比 MCP 早得多。2022 年的 [PAL: Program-aided Language Models](https://arxiv.org/abs/2211.10435) 就用它来解数学、符号和算法推理问题。

![图 2：从程序辅助推理到 Code Mode 的几个演进节点](/images/code-mode-beyond-tool-calls-02-history.zh.webp)

*图 2：几个有代表性的公开节点，时间先后不表示团队之间存在直接的技术继承关系。*

2025 年 9 月，Cloudflare 在 [Code Mode: The better way to use MCP](https://blog.cloudflare.com/code-mode/) 里把 MCP 工具转成 TypeScript API，让模型写代码来调用。两个月后，Anthropic 发表了 [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp)，随后把 [PTC 和 Tool Search Tool](https://www.anthropic.com/research/advanced-tool-use) 作为两项能力推出。

还记得开头那两笔账吗？2026 年 2 月，Cloudflare 给[自家 API 做的 MCP Server](https://blog.cloudflare.com/code-mode-mcp/) 只暴露搜索和执行两个入口。按官方用 tiktoken 做的统计，工具定义从约 117 万输入 Token 缩到约 1,000 Token。这个很惊人的数字，算的是第一笔账。前面 Anthropic 的 37% 衡量的才是执行任务时的用量变化。

Cloudflare 后来又把它用到了[企业 MCP Server Portals](https://blog.cloudflare.com/enterprise-mcp/)。Code Mode 也就有了好几种落地方式。MCP 核心协议里没有一个叫 Code Mode 的标准方法，程序放在哪里跑，得由实现者自己选。

到了 MCPHub，这个选择牵涉一个很具体的问题：用户把访问上游服务的凭据交给了网关。现在网关还要运行一段模型刚写出来的 JavaScript。两者之间，怎么隔开？

## 四、在 MCPHub 里跑一段 JavaScript

我在 [PR #1572](https://github.com/samanhappy/mcphub/pull/1572) 里把 Code Mode 加到了 Smart Routing，默认关闭。合并后，我回到那个 Issue，请提需求的用户打开开关，先用只读入口 `execute_code_read` 试试查 PR 和 CI。

之所以接在 Smart Routing 上，是因为这里已经有一条现成的工具调用路径。一个用户原来能看到哪些工具、能用什么身份调用，换成脚本以后，应该还能按同一套规则检查。要是给脚本另开一条直通上游的路，以后每改一次权限策略，就得记着两边都改。

![图 3：MCPHub Code Mode 的运行与授权边界](/images/code-mode-beyond-tool-calls-03-architecture.zh.webp)

*图 3：绿色区域运行模型生成的程序；蓝色宿主链路负责检查权限、派发工具调用。*

我们用 QuickJS 的 WebAssembly 版本跑脚本，再把它放进 Node.js Worker Thread。对需要自己部署 MCPHub 的用户，这个方案有个很实在的好处：不用额外起一个执行服务，构建多架构 Docker 镜像时也不用为它编译原生扩展。

脚本拿不到上游凭据，没有 `fetch`，也不能读本地文件。它调用 `tools.call()` 时，请求会回到宿主线程，由 Smart Routing 按当前调用者的身份和权限派发。哪怕在一个循环里调了 30 次，这一步也得走 30 次。

我请用户试的那个「只读」入口，有个容易误解的地方。它靠上游工具的注解来判断一次调用是否只读。网关能在查不到注解时拒绝调用，却没法凭一个 `readOnlyHint: true` 保证工具真的不会写数据。要限制某个用户能做什么，还得在网关和上游服务里配好权限。

### 一次卡住的调用，会丢掉多少结果？

后来，社区用户 raman325 在一个接了 27 个上游服务、1,512 个工具的生产实例上试了 v1.3.2，写了份很详细的[反馈](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7244377538)。

顺利的时候，跨两个服务串起 10 次调用，花了 1.17 秒。上游返回约 78 KB 数据，脚本筛完，返回值只剩约 120 Token。

同一份反馈里，还有另一个数字：**连续三次，每次等满 30 秒，什么结果也没拿到。**

有个上游在 MCPHub 里显示已连接，也没报错，但请求发出去就一直不回来。第一版里，我给整段脚本设了超时，却没给脚本里的单次工具调用单独设限。时间一到，Worker 被终止，脚本也就没机会执行最后那句 `return` 了。

换回开头的例子，假如前 29 个 PR 都查完了，偏偏最后一个卡住，前面那 29 个也白查了。逐次调用时，至少前几轮的结果已经回到了 Host。把中间数据留在执行环境里，这时候就要付出代价。

raman325 在 [PR #1613](https://github.com/samanhappy/mcphub/pull/1613) 里给单次调用加了超时。我请这位用户在同一个实例上再试一次，想确认一个细节：**第一次调用超时以后，第二次还能不能跑？**

[v1.3.15 的复测](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7826828267)里，用户故意把第一次调用的超时设成 1 毫秒。脚本捕获了 `tool_timeout`，第二次调用成功，整段程序正常返回。用户还特意注明，这次验证了脚本能从超时中恢复，没复现原来那个真正卡死的上游。

现在脚本还可以用 `tools.checkpoint()` 主动保存阶段性结果。比如每查完 10 个 PR 就把累计结果存一次。即使查第 30 个时整段脚本超时，前 20 个的结果也还在。搜索和调用也分开计数，找工具时多搜几次，不会挤掉后面查 PR 的调用额度。具体用法见 [MCPHub Code Mode 文档](https://docs.mcphub.app/features/code-mode)。

查 CI 时，超时的那一项可以留到下次再查。换成发版就麻烦了：网关不等了，上游可能还在执行。此时再发一次请求，会不会发两遍？光靠保存进度回答不了这个问题。

## 五、什么时候我会绕过 Code Mode？

如果只是我在本机查 MCPHub 的 PR，终端里已经有 `gh`，Agent 也能跑 Bash，我多半会让它直接写脚本。为了这件事再部署一个网关，实在有点绕。

换成几个不同的 Agent 都要访问同一批企业服务，我就更愿意把编排放到网关。上游凭据、权限策略和调用记录已经在这里，不用给每个 Agent 的运行环境再配一遍。

当然，网关也因此多了一份运行不受信任代码的责任。MCPHub 用的 Worker Thread 和主线程还在同一个 OS 进程里。如果部署环境要求进程隔离，可以看看 [Labby](https://github.com/dinglebear-ai/labby/blob/main/docs/dev/CODE_MODE.md) 的做法：它把 QuickJS 放在独立的 Runner 进程中，还提供可选的 microVM 隔离。代价是多了一套需要部署和维护的运行环境。

还有一种分工是把程序放到模型平台运行，工具仍由调用方执行，Anthropic PTC 就是这样做的。选方案时，我会先看现有系统里谁已经在管凭据，谁有条件管好代码执行。

| 遇到的任务 | 我会优先考虑 |
| --- | --- |
| 查一个 PR，看完结果再决定下一步 | 直接调用工具 |
| 本机已有 `gh`，还要顺手看代码、处理文件 | 本地脚本 + CLI / SDK |
| 应用已经接管工具调用，希望把脚本运行交给模型平台 | Anthropic PTC 等平台侧方案 |
| 多个 Agent 共用一批服务，经常需要临时跨服务查数据 | Gateway 侧 Code Mode |
| 每天生成同一份报告，或执行需要审批、重试和恢复的部署 | 固化成经过测试的工具或工作流 |

对我来说，一个脚本如果被反复生成，连每次踩的坑都差不多，就该考虑把它从模型手里接过来了。尤其是发版、结算、审批，哪些步骤可以重试、哪些必须等人确认，值得在写业务代码时就定下来。

## 写在最后

在前一篇[关于 2026 年 MCP 演进的文章](/writing/mcp-2026-beyond-tool-calls)里，我讨论了协议如何支持 Agent 与外部世界更丰富的协作。这次给 MCPHub 加 Code Mode，倒让我花了不少心思去想，哪些环节可以少让模型参与一点。

回到那 30 个 PR。把 SHA 从一个工具传给另一个工具，我愿意一次都不麻烦模型。几个 PR 恰好挂在同一个测试上，究竟是各自改坏了代码，还是主分支上的测试早就不稳定了？这才是我想拿着那份报告继续追问的事。

下次给 Agent 设计一个新的工具或工作流时，除了考虑工具描述是否清晰、上下文是否足够紧凑，还可以多问一个问题：**这个任务的下一步，真的需要模型再想一次吗？**
