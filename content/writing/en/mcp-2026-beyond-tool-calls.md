---
title: "Beyond Tool Calls: Rethinking MCP in 2026"
description: From a stateless core to Tasks, MRTR, Events, Skills, and Apps, explore how MCP in 2026 is reshaping the boundaries of agent collaboration.
date: '2026-12-24'
updated: '2026-12-24'
category: AI Engineering
tags:
  - MCP
  - AI Agent
  - AI Engineering
draft: false
---

![From individual tool calls to a connected network of agent capabilities](/images/mcp-2026-beyond-tool-calls-cover.webp)

If you still think of MCP (Model Context Protocol) primarily as a way for AI to call GitHub, query a database, or invoke an external API, now is a good time to take another look.

The debate around CLIs, skills, and MCP has been ongoing throughout 2026. CLIs are simple and tap directly into a mature terminal ecosystem. Skills are well suited to capturing and reusing a team's workflows and best practices. And early MCP did introduce real engineering friction, particularly when loading large tool catalogs and managing stateful sessions.

But as agents evolve from short-lived chat assistants into systems that can work for extended periods and handle complex tasks across services, the questions themselves change. How does an agent wait for a job that takes more than ten minutes? How can it request human approval for a high-risk action? How can it keep sensitive credentials out of the model context? How can it react to changes in the outside world when nobody is sending it a message? And how can organizations standardize identity, authorization, discovery, and user interaction?

These questions go well beyond individual tool calls.

I recently read @yan5xu's article [“From CLI Back to MCP: How Should We Design Tools for Agents Today?”](https://x.com/yan5xu/status/2134976432480944478) (in Chinese), which gave me a lot to think about regarding agent tool design. I'd like to approach the subject from the protocol itself: what answers is MCP in 2026 beginning to offer, and which of the old problems remain unsolved?

On July 28, 2026, MCP [released a major new specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/). Its official extension ecosystem has also been maturing. Taken together, these changes address four areas: **building a foundation for production deployment (the stateless core), extending it to long-running work and human collaboration (Tasks, MRTR, Events), delivering workflows and interactive interfaces (Skills, Apps), and filling in enterprise discovery and governance.**

An important distinction before we begin: **changes to the core protocol and official extensions that evolve independently on top of it are not the same thing.** This article looks at MCP's overall capabilities as of December 24, 2026, not just features released on July 28.

![Figure 1: MCP core protocol and extensions](/images/mcp-2026-beyond-tool-calls-01-overview.en.webp)

*Figure 1: An overview of MCP's capabilities (a conceptual illustration, not a normative definition of protocol layers).*

## 1. From Stateful to Stateless: Making MCP Easier to Run in Production

Let's start with an infrastructure change that may not be obvious to application developers but matters enormously for production deployments.

In stateful deployments using the earlier Streamable HTTP transport, a server could use a protocol-level session ID to associate subsequent requests. If a particular instance kept session state in memory, requests passing through a load balancer needed either session affinity or state synchronization across instances. This was a common source of operational friction in early MCP deployments.

The new revision removes protocol-level sessions and the initialization handshake. Requests are self-describing, carrying their protocol version and client capabilities. Clients can also call the new `server/discover` method when needed to learn a server's supported protocol versions, identity, and capabilities.

![Figure 2: Stateful versus stateless deployment](/images/mcp-2026-beyond-tool-calls-02-stateless.en.webp)

*Figure 2: Statelessness reduces the need for protocol-level session affinity.*

This makes MCP a more natural fit for established HTTP infrastructure: horizontal scaling, straightforward round-robin load balancing, elastic container deployments, and serverless environments.

The revision also introduces standard HTTP routing headers such as `Mcp-Method` and `Mcp-Name`, response caching hints, and a subscription mechanism for changes within the protocol, such as tool list updates. Routing headers allow API gateways and web application firewalls (WAFs) to route requests, rate-limit them, and match authorization policies without inspecting the JSON-RPC body for those fields. Servers must still validate that the headers agree with the body and enforce the required authorization checks. Caching hints reduce unnecessary fetching of metadata such as `tools/list`. Finding and retrieving the right tool from a large catalog, however, remains a problem for the agent runtime or MCP gateway; the protocol does not solve it for you.

One important caveat: **a stateless protocol does not imply a stateless application.** If an agent creates a cloud development environment, for example, the server can still return a `workspace_id` that subsequent calls pass explicitly. State has simply moved out of an implicit transport session. Identity verification, persistence, and idempotency are still essential in production systems. See the [official changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) for compatibility details; some features of earlier revisions have been removed or deprecated, so migrations still require careful planning.

## 2. From a Tool Call to a Task: Tasks

Once the infrastructure can scale, the next question is closer to an agent's actual workflow: **how should it handle long-running operations?**

Imagine asking a coding agent to run the full integration test suite. The job may take ten minutes or longer. With a normal synchronous tool call, the agent either waits, potentially until the connection times out, or it calls an endpoint to start the job and then uses custom polling logic to check its status. Individual MCP servers may each design their own task APIs.

Tasks already existed as an experimental feature in the November 25, 2025 revision. The July 2026 release redesigns the mechanism and moves it out of the core into the official [MCP Tasks extension (SEP-2663)](https://modelcontextprotocol.io/seps/2663-tasks-extension). When the server supports Tasks and the client declares support in the current request, the server can decide whether to return a result immediately or return a handle for a background task.

![Figure 3: Synchronous calls and background tasks](/images/mcp-2026-beyond-tool-calls-03-tasks.en.webp)

*Figure 3: The same tool can complete synchronously or execute asynchronously.*

The client can use `tasks/get` to retrieve the task's status and result, `tasks/update` to provide input needed by an ongoing task, or `tasks/cancel` to request cancellation. Servers can also choose to push status updates.

**When a call returns a task handle, the agent is no longer managing just a tool call. It is managing a task with its own lifecycle.** For services that implement Tasks, an agent has a consistent way to manage long-running operations without learning a different asynchronous API for each system. While integration tests are running, it can continue analyzing code, reviewing documentation, or working on something else.

This distinction matters: Tasks standardizes the interaction contract for tasks across systems. The underlying orchestration, reliable execution, and compensating actions are still the responsibility of the executing system. Tasks is not a general-purpose workflow engine.

## 3. From Autonomous Execution to Human Collaboration: Elicitation and MRTR

Agents encounter more than long-running tasks. They also encounter boundaries where **they should not make the decision themselves**.

Deploying to production after tests pass, for instance, may require approval from the person responsible. In addition to predefined approval workflows, a server may need to dynamically ask for information or confirmation while processing a request.

Elicitation is not new. MCP already had a mechanism for requesting additional input from users. What changes with the stateless core is that servers can no longer initiate reverse JSON-RPC requests. The new core therefore introduces **MRTR (Multi Round-Trip Requests)**, restructuring this two-way collaboration as a series of client-driven requests and responses, without requiring an open bidirectional communication channel.

When a server needs more input, it returns an interim response with `resultType: "input_required"` and the required form or confirmation request. The host presents it to the user, collects the response, and retries the original request with `inputResponses`. The server may also provide `requestState` to correlate the continuation. This model works with Tasks as well: for ordinary requests, the client continues through MRTR; if an existing background task reaches the `input_required` state, the client submits the input through `tasks/update`.

![Figure 4: Multi-round-trip requests](/images/mcp-2026-beyond-tool-calls-04-mrtr.en.webp)

*Figure 4: The user makes a decision at the execution boundary, and the client retries with the input.*

For normal parameters and confirmations, form mode is appropriate. Sensitive interactions such as entering an API key or password, or authorizing a third-party service through OAuth, should use URL mode instead. The user completes the interaction on a separate secure page, so sensitive data does not need to travel through the MCP client or model context, reducing the risk of exposure. Third-party OAuth authorization in this scenario grants the MCP server access to an upstream service; it is distinct from MCP authorization between the client and the MCP server itself.

Elicitation and MRTR provide common protocol primitives for human-in-the-loop workflows. Actual permission checks, enterprise approval rules, and enforcement at high-risk execution boundaries must still be implemented by trusted hosts and execution layers, not left to prompt instructions alone. See the [MRTR](https://modelcontextprotocol.io/seps/2322-MRTR) and [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) specifications.

## 4. From Waiting for Instructions to Reacting to the World: Events

To me, Events is one of the most promising capabilities in the evolving MCP ecosystem.

Many agents still operate on a simple request-response cycle: a user gives instructions, the agent works, returns a result, and waits for the next message. But the real world does not run on chat messages. A new GitHub issue, a failed CI pipeline, an incoming customer email, or a production alert can arrive while nobody is talking to the agent.

The traditional approach is to build a separate webhook integration for each system or schedule jobs to poll external APIs. As the number of integrations grows, differences in event discovery, filtering, authorization, and reconnect behavior become a maintenance burden.

[MCP Events (SEP-3415)](https://modelcontextprotocol.io/extensions/events/overview) defines an extension for discovering, subscribing to, and delivering upstream events. Each upstream MCP server can declare its event types, a schema for subscription arguments, and a schema for event payloads. The host subscribes as needed and passes events to the agent runtime, which decides how to handle them.

![Figure 5: Event-driven agent execution](/images/mcp-2026-beyond-tool-calls-05-events.en.webp)

*Figure 5: From external changes to waking an agent. MCP Events here refers to the extension implemented by upstream MCP servers, not a standalone message bus. The host still determines whether to wake the agent and what actions may follow.*

Events supports three delivery modes: poll (clients fetch events), push (events arrive on an open stream), and webhook (HTTP callbacks). An event type can support any one or more of these. Event IDs and cursors help consumers deduplicate events and resume consumption when event history is available.

At that point, a coding agent could start a review automatically when a pull request arrives, or investigate a failed CI pipeline, without waiting for someone to issue another instruction.

Two boundaries matter when implementing this in practice. Receiving an event is a trigger, not authorization to perform the next operation. And event replay is not mandatory for every service. Treat event payloads as untrusted input, and make consumers responsible for deduplication, recovery after disconnects, and permission checks. Also, long-running tasks started by the agent itself should generally be managed through Tasks, rather than funneling every task status into Events.

## 5. From Providing Capabilities to Sharing Workflows: Skills over MCP

Having covered execution, confirmation, and events, let's return to another thread from the opening question: how do skills and MCP relate?

Tools tell an agent *what it can do*. Skills tell it *how it should do the work*. Consider code review. An MCP server might offer tools for reading diffs, looking up issues, and submitting reviews. Having those tools does not mean the agent knows the team's review standards, when to investigate security risks, or how to present its conclusions.

Readers familiar with earlier MCP revisions might ask: doesn't the core protocol already have `Prompts`? Why do we need skills? Traditional MCP prompts are generally templates that users explicitly select, whereas skills are structured workflow packages centered on a `SKILL.md` file. They can include reference material, templates, and executable scripts, and can be discovered and loaded as the task requires.

Traditionally, those workflows lived in local files alongside a code repository or on a developer's machine. [Skills over MCP (SEP-2640)](https://modelcontextprotocol.io/extensions/skills/overview) provides a standard way to discover and retrieve skills from remote MCP servers. A client can use `skills/list` or `skills/get` to discover skill descriptions and file manifests, then read relevant files through `resources/read` as needed, rather than pushing every available instruction into the context window at once.

![Figure 6: How tools and skills work together](/images/mcp-2026-beyond-tool-calls-06-skills.en.webp)

*Figure 6: Tools provide live data and actions; skills provide reusable domain workflows.*

This gives service providers a way to ship best practices alongside their APIs. An internal software development platform, for example, can maintain and update a release skill centrally instead of requiring every developer to synchronize local instruction files.

Remote skills complement local skills. The host still decides whether a remote skill may be activated and whether any of its scripts may run, based on content verification, trust, and permission policies.

## 6. From Text Results to Interactive Applications: MCP Apps

Beyond sharing workflows, the way agents present information to people is changing too.

Suppose a coding agent has finished running tests and is ready for a pre-release check. You need to confirm the target environment, version, and status of unit and integration tests, perhaps adjust the environment configuration, and then request change approval. Going back and forth in a chat window with plain text or JSON is inefficient and makes important details easy to miss. An interactive interface can be much clearer than another round of conversation. The same is true for exploring monitoring metrics or filtering anomalous time series.

[MCP Apps (SEP-1865)](https://modelcontextprotocol.io/extensions/apps/overview) allows a tool to declare a UI resource. A host that supports the extension can embed the interactive interface directly in the conversation and communicate with it through a controlled messaging channel.

![Figure 7: Conceptual MCP App interface](/images/mcp-2026-beyond-tool-calls-07-apps.en.webp)

*Figure 7: An illustrative deployment checklist, not a screenshot of an actual product.*

Under the security model, MCP Apps run in an isolated environment such as a sandboxed iframe. The host tightly controls which capabilities the app can invoke; the server cannot use it to take over the host interface. For users, this brings familiar graphical interactions into natural-language conversations. For service providers, it means not having to rebuild a native front end for every client that supports MCP Apps.

## 7. Discovery Before Connecting, Governance When Connected

The capabilities covered so far address how an agent does its work. Rolling them out within an enterprise raises two more practical questions: **how do you discover services, and how do you control access?** A common protocol contract is especially valuable across organizations and teams.

For **discovery before connecting**, [Server Cards (SEP-2127)](https://modelcontextprotocol.io/seps/2127-mcp-server-cards) describes metadata about remote servers before a connection is made. The new core method `server/discover` retrieves the actual protocol capabilities of a known endpoint. Both complement the directory and distribution role of the MCP Registry.

For **identity and authorization when connecting**, MCP has two key extensions that have reached Stable: [OAuth Client Credentials](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials), for machine-to-machine access without an interactive login, and [Enterprise-Managed Authorization](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization), which integrates with an enterprise identity provider (IdP) to centrally manage employee access to MCP servers.

With discovery and authorization standardized at the protocol level, teams can run background agents under application identities or grant access based on corporate identities and organizational policies. Fine-grained business permissions, audit trails, and credential isolation remain the responsibility of the corresponding platform layers.

## 8. What Happens When We Put All These Pieces Together?

Returning to the software development example, let's imagine an always-on code review agent that uses these capabilities together.

![Figure 8: From a pull request event to code review](/images/mcp-2026-beyond-tool-calls-08-workflow.en.webp)

*Figure 8: A hypothetical end-to-end coding agent workflow. Blue denotes core protocol capabilities; green denotes official extensions. Each step requires the relevant client and server to support the corresponding capability.*

A new GitHub pull request arrives and Events wakes the agent. The agent loads the team's code review skill on demand, uses tools to fetch the code diff, and launches a long-running test managed in the background through Tasks. After testing finishes, it can present a report using MCP Apps. If the next step involves a high-risk action, such as merging the pull request or triggering a staging deployment, it can request human confirmation through Elicitation. Enterprise authorization and host policies apply throughout the workflow, determining which actions the agent may actually perform.

Taking a step back, early MCP adoption focused mainly on tool discovery and calls while capabilities such as notifications and human interaction were still evolving. MCP in 2026 is gradually bringing five familiar forms of collaboration from the SaaS world—**asynchronous tasks, human confirmation and sensitive interactions, event subscriptions, operational playbooks, and interactive interfaces**—into open protocol contracts for agents. The agent framework still decides when to reason and how to orchestrate the work. Business services still own their rules and state. But their interactions no longer need to be reinvented separately for each system.

## 9. How Far Are We from This Vision?

Here are the official extension lifecycle stages as of December 24, 2026, together with my short take on where they fit today:

| Official extension | Current stage | Role and recommendation |
| --- | --- | --- |
| MCP Apps | Stable | Embedded interactive interfaces; a stable contract for frequent interactions in hosts that support the extension |
| OAuth Client Credentials | Stable | Non-interactive machine-to-machine authorization; suited to unattended background agents and production use once the implementation and security policies have been validated |
| Enterprise-Managed Authorization | Stable | Centralized access management through an enterprise IdP; a governance priority for internal MCP adoption |
| Tasks | Beta | A common contract for long-running operations; well suited to pilots where you control both client and server, while keeping an eye on future revisions |
| Events | Beta | Upstream event subscriptions and agent wakeups; suitable for exploring event-driven agents, with consumer-side deduplication and fallback strategies required in production |
| Skills over MCP | Beta | Remote distribution of workflows; suitable for platform teams piloting centralized standards, alongside local skills |
| Server Cards | Beta | Pre-connection discovery of service metadata; worth tracking for teams building catalogs and gateways |

Source: the [official extensions directory](https://modelcontextprotocol.io/extensions/overview). A Final SEP does not mean its extension has reached Stable, much less that every client supports it. Beta extensions can still introduce breaking changes. Extensions are optional and require the relevant support on both ends, subject to each extension's capability declaration and version compatibility rules. See the [client support matrix](https://modelcontextprotocol.io/extensions/client-matrix) for current implementation coverage.

Even with a richer protocol, several engineering challenges remain: accurately discovering and retrieving the right tools from large catalogs, keeping business state consistent across systems, executing reliably in event-driven workflows, and establishing security boundaries for remote skill and event content. Agent runtimes, MCP gateways, and business services still have their own responsibilities.

## Final Thoughts

Some argue that CLIs are already enough for agent tool use. Others believe skills can replace more and more prompts and tool definitions. I don't see them as necessarily competing with each other. Each has different strengths:

| Mechanism | Core strengths | Typical limitations |
| --- | --- | --- |
| CLI | Reusing the terminal ecosystem, lightweight script composition, easy debugging | Unified authorization, asynchronous tasks, event subscriptions, and interaction contracts across systems usually require additional integration |
| Skills | Capturing domain knowledge, workflow standards, and output templates; bundling scripts and loading on demand | Depend on the agent's execution environment and tools; do not themselves define a common protocol for invoking remote capabilities |
| MCP | Providing interoperable, governable protocol interfaces between agents and external systems | Requires ecosystem support on both ends; tool retrieval and business orchestration remain the responsibility of higher layers |

We can combine all three within the same system. We don't need to pick a side.

From this perspective, the most meaningful change in MCP in 2026 isn't the number of new interfaces. It's the effort to gradually bring discovery, execution, waiting, collaboration, events, and interaction into a single open protocol ecosystem.

**MCP is not just helping agents use tools. It is helping them establish richer, more enduring connections with the world in which they work.**

When designing systems for agents, perhaps we should stop asking only, “Which APIs should we expose?” and start asking, “How will an agent discover capabilities, complete tasks, receive feedback, and collaborate with people when necessary?”

That may be a far more interesting question than whether CLI will replace MCP, or vice versa.
