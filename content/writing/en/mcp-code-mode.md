---
title: "Understanding Code Mode: Let Models Write Code, Not Call Tools One by One"
description: "Two kinds of MCP context overhead, the design of Code Mode, and how MCPHub implements controlled server-side tool orchestration."
date: '2026-12-25'
updated: '2026-12-25'
category: AI Engineering
tags:
  - MCP
  - AI Agent
  - AI Engineering
draft: false
---

Suppose you ask an agent to inspect every open pull request in a GitHub repository, identify the ones with failing CI, and give you a short list.

The task is straightforward. List the PRs, iterate over them, look up their statuses, and filter the results. An engineer could express that in a dozen or so lines of code.

With conventional tool calling, however, an agent approaches the problem differently. The model calls a tool to obtain a list of PRs, extracts identifiers from the response, queries their statuses, and filters what comes back. Even if the client supports parallel tool calls, the raw responses typically still enter the model's context.

Does the model really need to handle all that data itself?

When discussing MCP at scale, it is easy to focus on the number of tools and the tokens they consume. What makes Code Mode more interesting is how it changes the division of responsibility between the model and its execution environment.

## Two distinct kinds of context overhead

MCP servers can expose a great many tools. It is not unusual for an agent connected to GitHub, databases, document systems, and internal APIs to face hundreds or even thousands of tools. This creates two distinct sources of overhead.

The first is **tool definitions**. An agent may receive the names, descriptions, and parameter schemas of an entire catalog before starting a task, even though only a few tools are relevant. Tool search and progressive disclosure can help by discovering relevant tools and retrieving their full definitions on demand.

The second is **data produced during execution**. Even after an agent has identified the right tools, intermediate results from every step may still flow back through the model. Sometimes a large response is needed only to pass a few IDs into the next operation or apply a deterministic filter.

MCPHub already had Smart Routing: discover and invoke tools on demand through `search_tools` and `call_tool`, with `describe_tool` advertised under configurations such as progressive disclosure when clients need additional schema details. It reduces the number of tool definitions the model needs to see, but does not by itself address the second kind of overhead.

If the model already knows how the next steps should be executed, having it participate in every data transfer and computation adds little value.

## Code Mode: express the execution plan in code

In September 2025, Cloudflare introduced an approach in [Code Mode: The better way to use MCP](https://blog.cloudflare.com/code-mode/): turn MCP tools into a TypeScript API that a model can use, then have the model write code that composes calls in an isolated environment. In November, Anthropic explored a similar idea in [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp), including organizing tool definitions into a file tree, loading them on demand, and processing data inside the execution environment.

Cloudflare subsequently applied the pattern to its own MCP server, exposing the entire Cloudflare API through two tools: `search` and `execute`. In its [February 2026 article](https://blog.cloudflare.com/code-mode-mcp/), it reported that these tool definitions occupied approximately 1,000 tokens, compared with about 1.17 million tokens for a fully expanded catalog. Those figures measure a particular API's tool catalog, not a universal end-to-end reduction for Code Mode tasks.

The common idea is to have the model express an executable plan rather than issue a continuing series of individual invocations.

Consider the PR example. Suppose the model has already discovered two upstream tools and learned their parameter and response shapes. It could hand the execution environment a JavaScript function body like this:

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

This is a simplified example: it assumes that the listing tool returns an array of PRs and the status tool returns an object with a `state` field. Adapt it to the actual upstream schemas, authentication, and pagination behavior. The control flow was checked against mock tool responses, not executed against a live GitHub server. It only identifies PRs whose combined status is `failure`; it does not attempt to cover every kind of CI check.

Notice what has changed. The model still needs to understand the user's goal, choose the right tools, decide on the logic, and interpret the final result. The program takes care of loops, branches, field extraction, and passing intermediate data around.

For N PRs, listing them and querying their statuses still takes N+1 upstream calls. Code Mode can reduce model interactions and the data that enters the model's context; it does not magically eliminate network requests.

| Approach | Tool definitions | Intermediate results | Control flow |
| --- | --- | --- | --- |
| Direct tool calling | Typically provided upfront | Typically returned to the model | Model decides each round; independent calls can run in parallel |
| Tool search / Smart Routing | Discovered and described on demand | Typically still returned to the model | Model decides each round |
| Code Mode with discovery | Discovered and described on demand | Can stay in the execution environment; only relevant data is returned | Model writes code; runtime executes the expressed logic |

Code Mode and tool search are therefore complementary. Code Mode is also not a new standardized MCP method; it is an execution pattern that can be implemented using the existing MCP tool interface.

## Where should the execution environment live?

Code Mode does not necessarily require an MCP gateway. An agent runtime with a code sandbox can implement a similar capability. For example, Anthropic's [Programmatic Tool Calling](https://www.anthropic.com/research/advanced-tool-use) allows the model to write Python that orchestrates tools explicitly made available by the developer. Cloudflare also provides [several client- and server-side integration options](https://developers.cloudflare.com/agents/tools/codemode/).

The two locations have different engineering trade-offs.

Client-side execution is closer to the agent runtime. It can make use of a local workspace, existing approval interfaces, and execution context, and can more readily alternate between tool execution and model reasoning. The cost is that each client or application needs the relevant execution and authorization integrations.

Server-side execution makes this capability available behind a shared MCP interface. The client submits code through an ordinary tool invocation, and the gateway orchestrates upstream tools in its own execution environment. A client that can discover and invoke these ordinary MCP tools does not need a dedicated client-side code sandbox. How well this works still depends on whether the model can generate suitable code and whether the client can wait for execution to finish.

For an MCP gateway already responsible for tool aggregation, authorization, and auditing, this is a natural place to put orchestration. It can run closer to the tools without bypassing existing control boundaries.

## How MCPHub implements Code Mode

In MCPHub, Code Mode is an opt-in Smart Routing capability, disabled by default. An administrator can enable it under Settings → Smart Routing → Code Mode, or set `SMART_ROUTING_CODE_MODE_ENABLED=true` when Smart Routing is available. The `$smart` and `$smart/<group>` routes then expose the following tools in addition to their existing discovery and invocation tools:

- `execute_code({ code })`: executes a model-written asynchronous JavaScript function body.
- `execute_code_read({ code })`: executes code in the same sandbox, but permits only tools explicitly marked read-only and not explicitly marked destructive. This entry point is enabled by default when Code Mode is on and can be disabled independently.

For connections that still use the `initialize` handshake, [Smart Routing instructions](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/smartRoutingInstructions.ts) also tell the client when Code Mode is useful. The API and limits belong in the tool description.

The following description is based on the [MCPHub main source snapshot inspected on December 25, 2026](https://github.com/samanhappy/mcphub/tree/e1ca44e7d0023deb3592b84ba8cfb6136f823494). Earlier versions may have different interfaces and defaults.

### How does the model discover available tools?

There is no need to generate an entire SDK for every upstream MCP server. MCPHub provides a small general-purpose API inside the sandbox:

| API | Purpose |
| --- | --- |
| `await tools.search(query, options)` | Search tools visible to the caller; optionally filter by tags or servers |
| `await tools.describe(name)` | Retrieve a tool's schema and generated TypeScript call signature on demand |
| `await tools.call(name, args, options)` | Invoke an authorized upstream tool |
| `await tools.budget()` | Inspect remaining call, search, and time budgets |
| `tools.checkpoint(value)` | Save the latest JSON-serializable partial result |

The `tools.describe` method makes Code Mode compatible with progressive disclosure. A search can return only names and brief descriptions; a script can request the detailed definitions when it needs to understand parameters. The generated TypeScript signature helps the model write a correct invocation, but the runtime executes JavaScript, not statically type-checked TypeScript.

### Where does the code run?

MCPHub uses QuickJS-NG compiled to WebAssembly inside a separate Node.js Worker Thread. Each run creates its JavaScript environment. Model-generated code can use normal JavaScript control flow, promises, and a limited host API, but has no direct access to the network, filesystem, Node.js `process`, environment variables, or module loader.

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

*Conceptual diagram: code runs in the Worker's QuickJS sandbox, while actual tool access returns to the host thread. Results travel back through the same bridge, and the script returns the data it has selected.*

Running JavaScript and executing upstream operations are distinct responsibilities. The Worker Thread keeps synchronous computation off the main event loop and allows the host to terminate the worker on timeout. The separate QuickJS runtime limits the capabilities directly accessible to guest code. A Worker Thread is not, by itself, an operating-system security boundary; the WebAssembly runtime and host bridge remain part of the trusted computing base and require auditing, updates, and hardening.

See [quickjsWorkerRunner.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/codeMode/quickjsWorkerRunner.ts) for the implementation.

### Authorization does not move into the sandbox

This may be the most important part of implementing Code Mode in a gateway.

`tools.call` does not connect directly to an upstream server or send HTTP requests using the user's token. It goes through the sandbox bridge to the existing MCPHub `call_tool` dispatch path, operating within the caller's request and user context. Existing controls, including tool visibility, groups, key scopes, Tool Policies, hidden parameters, and tool activity logging, remain in effect. Search, describe, and invocation enter their respective authorization paths again.

Recursive Code Mode calls and direct invocations of reserved hub-built-in tools are rejected. Upstream authentication is handled by the host; credentials are not injected as environment variables or general-purpose sandbox capabilities.

The read-only entry point adds a further check. A tool must explicitly declare `readOnlyHint: true` and must not set `destructiveHint: true`. If the metadata cannot be resolved, the call is rejected rather than permitted by default. There is also a check at the dispatch layer.

MCP annotations, however, are self-declared by the upstream server. They are risk hints, not security guarantees. An untrusted upstream could incorrectly label a write operation as read-only. A real read-only boundary still depends on trusted tools, MCPHub Tool Policies, and least-privilege upstream credentials. See the [official MCP discussion of tool annotations](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/) for context.

Similarly, a sandbox with no direct network access can still transfer data through its authorized tools. Cross-system data flows, sensitive outputs, and parameter policies require governance. Isolation governs what the code itself can do; authorization governs whose authority it acts under and what it can access. Both matter.

The relevant implementation is in [mcpTools.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/mcpTools.ts) and [codeModeService.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/src/services/codeMode/codeModeService.ts).

## From executing code to handling failure

The initial design looks relatively straightforward. What turns Code Mode from a technical demo into a usable execution capability is addressing the problems that emerge under realistic workloads.

MCPHub's [issue #1567](https://github.com/samanhappy/mcphub/issues/1567) originated as a community proposal for Code Mode. [PR #1572](https://github.com/samanhappy/mcphub/pull/1572) introduced the first phase of implementation in November 2026.

The subsequent [community production report](https://github.com/samanhappy/mcphub/issues/1567#issuecomment-7244377538) is particularly instructive. Contributor @raman325 tested v1.3.2 on a production hub with 27 upstream servers and 1,512 tools. They reported chaining ten calls across two servers in about 1.17 seconds and reducing approximately 78 KB of upstream entity state to a return value of roughly 120 tokens. In that environment, the four meta-tool definitions occupied about 1,309 tokens, compared with approximately 683,000 for the full tool catalog.

These figures are the contributor's observations in a specific environment, not independently reproduced benchmarks for this article. The tool-definition difference also includes savings from Smart Routing and should not be attributed entirely to Code Mode. More interesting are the failure scenarios the report uncovered.

An unresponsive tool, for example, could consume the entire script's time budget. Even if four earlier calls had succeeded, terminating the worker left the model with the call trace but not the values. In a batch operation, an exception from one call could also abort all subsequent work.

Early implementations shared one budget between discovery and invocation. With progressive disclosure enabled, scripts also lacked a way to retrieve a tool's full schema on demand. Reasonable choices in isolation could become problematic when combined.

The follow-up changes can be traced directly to the PRs and current source:

| Observed problem | Follow-up improvement |
| --- | --- |
| One call stalls the entire script | Per-call deadlines with catchable `tool_timeout` errors ([#1613](https://github.com/samanhappy/mcphub/pull/1613)) |
| Searches consume execution budget; remaining capacity is invisible | Separate search and call budgets, with `tools.budget()` ([#1864](https://github.com/samanhappy/mcphub/pull/1864)) |
| Values already obtained are lost on timeout | `tools.checkpoint()` saves the latest partial result to the host ([#1863](https://github.com/samanhappy/mcphub/pull/1863)) |
| A single failure terminates the loop | `throwOnError: false` returns an explicit success or error outcome ([#1865](https://github.com/samanhappy/mcphub/pull/1865)) |
| Search returns abbreviated definitions and code cannot learn parameters | `tools.describe()` reuses existing discovery policies ([#1867](https://github.com/samanhappy/mcphub/pull/1867)) |

Compared with the original focus on token consumption, these improvements look much more like conventional backend engineering: deadlines, resource budgets, failure isolation, authorization, partial results, and diagnosability.

As of the inspected source snapshot, the default run timeout is 55 seconds. The JavaScript CPU budget is five seconds, with a 32 MB QuickJS heap cap. A run permits up to 50 tool calls and ten searches by default. Each intermediate result is capped at 512 KiB, the final return value at 64 KiB, and each instance permits up to eight concurrent sandbox runs. These limits are configurable; settings already saved in older installations do not automatically change to new release defaults.

These limits address distinct problems. The CPU budget constrains script computation, whereas waiting for upstream services primarily consumes the wall-clock budget. The intermediate-result limit protects the sandbox's inputs; the final-return limit prevents excessive data from flooding the model again. When tool result compression is enabled, intermediate calls preserve uncompressed structured data for the script to process, and only the final result goes through the compression path.

Even when intermediate data does not return to the model, execution needs to remain observable. A successful result includes its `value`, captured `logs`, and `toolCalls` (summaries with tool names, outcomes, and durations); a failure includes an error category, call summaries, and an optional `partial`. The summaries cover completed calls and may omit calls still in flight at timeout. They do not replace host-side audit logs.

Two failure semantics are worth distinguishing. After a per-call timeout, an upstream operation that has already been dispatched may still be running. It is not automatically cancelled just because the script stops waiting. A checkpoint saves partial results from the current execution; it is not a durable task or a recoverable transaction. Retrying side-effecting operations still requires idempotency, business-level confirmation, or compensation mechanisms.

Code Mode currently does not forward upstream elicitation during script execution, nor does it send progress notifications while a run is in flight. The 55-second default is intended to finish within the common MCP TypeScript SDK default request timeout of 60 seconds, but does not imply that every client will wait that long. Multi-minute tasks and workflows that require human decisions partway through should not be addressed merely by increasing this timeout.

See the [Code Mode documentation](https://docs.mcphub.app/features/code-mode) for detailed configuration and error types, and [codeModeIntegration.test.ts](https://github.com/samanhappy/mcphub/blob/e1ca44e7d0023deb3592b84ba8cfb6136f823494/tests/services/codeModeIntegration.test.ts) for regression test cases.

## When should we stick with direct tool calling?

Looking up the weather, fetching one record, or making a single well-defined API call is generally simpler with direct tool calling. Generating a script and starting a sandbox for such a task may cost more than it saves.

Code Mode is especially useful for batch processing, cross-system queries, passing IDs between dependent calls, and aggregating or filtering large results. If the next step depends on understanding a long passage of text, or if risk must be reassessed before every important operation, it is more appropriate to have the model intervene at key points. Code can express known control flow, but it does not eliminate uncertainty. Generated code can also contain mistakes.

This is why Code Mode does not conflict with skills or CLI tools. A skill can capture reusable knowledge about how to perform a workflow. A CLI or MCP provides callable capabilities. A code execution environment can compose the deterministic parts of those capabilities. If a CLI can already get the job done with a simple script, there is no reason to introduce another layer just for Code Mode. The additional value of a gateway is shared discovery, authorization, and observability across different clients.

Long-running, large-scale, or high-risk processes need more explicit task lifecycles, human approvals, durable state, and operation audits. A short-lived JavaScript sandbox is neither a workflow engine nor a business transaction.

Returning to the original question, the value of Code Mode goes beyond reducing token consumption. More interesting is the deliberate separation of three responsibilities: the model makes judgments, code expresses and carries out known steps, and the trusted execution layer constrains permissions, resources, and external side effects.

Not every task needs this architecture. But as agents tackle increasingly complex, cross-system work, the model need not remain the intermediary for every piece of data and every step of control flow.
