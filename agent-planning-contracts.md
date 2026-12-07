# Planning data and execution contracts

## What planning means in this research

**Working definition:** Planning is the process by which an agent system turns a user's request into a course of action: it identifies what needs to be accomplished, discovers and selects relevant tools and skills, decides how to use and combine them, and adapts its next actions as results arrive, until it can answer the request or explain what prevents completion.

The central research question is: **When a user asks a complex question, how do the model, harness and application together figure out what to execute, given the capabilities available to them?** Here, “agent system” includes those three owners; the investigation must establish which one makes each decision. A capability named `plan`, a Plan mode, or a todo tool is only one possible supporting mechanism.

Planning may happen incrementally within an ordinary model/tool loop, through a coordinating agent, or by constructing an executable graph or program. This definition does not require the system to write a complete plan before acting. An explicit plan is an artifact that may help the process; producing that artifact is not the whole process being studied.

### Questions the comparison must answer

| Aspect | What to establish from each implementation |
|---|---|
| Request interpretation | How are the user's objective, constraints, missing information and completion criteria represented? When can the system ask for clarification? |
| Capability discovery and context | Which tool schemas, skill descriptions, instructions and other context reach the model initially? How are additional definitions discovered, selected and loaded? |
| Task decomposition and approach | Does the model decide the approach within its normal loop, call a separate planner, select an existing workflow, or generate a graph/program? Is decomposition explicit or only observable through successive actions? |
| Action selection and composition | Who chooses the next tool, skill or agent, supplies arguments, resolves prerequisites, and decides between sequential work, parallel work and delegation? |
| Execution and data flow | What dispatches the chosen action, enforces permissions, and makes its result available to later work? Are values passed by code, shared state, or model-authored arguments? |
| Adaptation | How do results, errors, unavailable capabilities and new user input change the approach? Who decides to retry, choose another capability, revise the work or ask for help? |
| Completion | Who decides that enough evidence exists to answer, that the work is finished, or that execution must stop? How is a success judgment distinguished from a budget limit, failure or interruption? |

These are investigation dimensions, not a mandatory sequence of separate runtime stages. In this document, a **tool** is a callable operation exposed through an execution interface. A **skill** is a reusable package of task guidance and possibly resources or scripts; the research must establish how it is loaded and followed, rather than assume that it is invoked like a tool. Registration, model visibility and permission to execute are separate questions.

### Example of the behavior being studied

For an illustrative request such as “Why did sales fall in GR, and what should we do about it?”, the subject is how the system identifies the needed evidence, discovers relevant analysis guidance and data tools, chooses queries and arguments, combines results, follows up on competing explanations, and decides whether its answer is sufficiently supported. It may discover partway through that it needs a different tool or a clarification. Whether it also writes “retrieve data, analyze, summarize” into a checklist is a secondary question.

The evidence should describe observable prompts, capability-loading mechanisms, model requests, tool calls, results and runtime transitions. Source inspection can establish what information and controls the harness provides; it cannot reveal the model's private reasoning or establish how reliably it chooses a good approach without behavioral evaluation.

**Coverage status:** The existing sections below are a component inventory weighted toward explicit plan artifacts, progress tracking and execution contracts. They contain useful evidence, but do not yet provide a complete request-to-execution account for each repository—particularly for tool/skill discovery, initial model context and approach selection. Earlier framework groupings and “mainstream planning” conclusions need to be reassessed against this definition before being treated as conclusions about the user's question.

## Scope and terminology

Scope: `agent-framework`, Google `adk-python`, `codex`, `pi`, `deepseek-harness`, `deepagents`, `pydantic-ai`, and `claude-agent-sdk-python`. Inspected on 2026-12-06; exact revisions and refresh deltas are in the [reference index](agent-planning-references.md#repository-snapshots). This describes the inspected planning implementations, not every API offered by each library.

The comparison separates **planning proposals, progress tracking, agent delegation, executable orchestration, and durable execution**. In model-mediated delegation, a coordinator receives a worker result and authors the next instruction. Scripts can pass values directly; application graphs control routing. The lower-level tool histories explain how execution is recorded, without implying that a planning mode creates any of these topologies.

A **data contract** defines the information exchanged, its representation, validation, and owner. An **execution contract** defines who acts on that information, when state changes take effect, how execution continues or stops, and what a successful response guarantees.

A **plan** describes intended work; a **progress tracker** records reported status; **execution history** contains actual messages, calls, and results. The model reads the context assembled for its next request, which may be filtered, truncated, or compacted—not necessarily the complete persisted log. A call ID pairs a result with its invocation; it does not bind that result to a later step's input.

The examples below are illustrative, not captured executions. `find_product`, `get_sales`, and their values are hypothetical application tools/data; examples assume those tools are registered with the shown argument and result shapes. Message traces omit unrelated fields. Program examples require the indicated execution mode and tool bindings.


## Table of contents

- [What planning means in this research](#what-planning-means-in-this-research)
  - [Questions the comparison must answer](#questions-the-comparison-must-answer)
  - [Example of the behavior being studied](#example-of-the-behavior-being-studied)
- [Scope and terminology](#scope-and-terminology)
- [Comparison](#comparison)
  - [Planning and progress representations](#planning-and-progress-representations)
  - [Execution and data flow](#execution-and-data-flow)
- [1. Agent Framework](#1-agent-framework)
  - [Data contract: Magentic ledgers](#data-contract-magentic-ledgers)
  - [Execution contract: manager and participants](#execution-contract-manager-and-participants)
  - [Data and execution contract: separate harness providers](#data-and-execution-contract-separate-harness-providers)
  - [Python continuation and background delegation](#python-continuation-and-background-delegation)
  - [Explicit typed workflows](#explicit-typed-workflows)
- [2. Google ADK Python](#2-google-adk-python)
  - [Data contract: planner hooks](#data-contract-planner-hooks)
  - [Execution contract: two strategies](#execution-contract-two-strategies)
  - [Executable workflows and resumable children](#executable-workflows-and-resumable-children)
- [3. Codex](#3-codex)
  - [V2 and V3 delegation and recovery](#v2-and-v3-delegation-and-recovery)
  - [Data contract: proposal versus checklist](#data-contract-proposal-versus-checklist)
  - [Execution, events, and failure contract](#execution-events-and-failure-contract)
- [4. Pi](#4-pi)
  - [Data contract: plan-mode example extension](#data-contract-plan-mode-example-extension)
  - [Execution contract: extension lifecycle](#execution-contract-extension-lifecycle)
  - [Data and execution contract: separate subagent chain](#data-and-execution-contract-separate-subagent-chain)
  - [Pi Durable: a separate task execution system](#pi-durable-a-separate-task-execution-system)
- [5. DeepSeek Harness](#5-deepseek-harness)
  - [Data contract: mode state and pending changes](#data-contract-mode-state-and-pending-changes)
  - [Execution contract: transitions and review](#execution-contract-transitions-and-review)
  - [Data contract: independent todo snapshots](#data-contract-independent-todo-snapshots)
  - [Inbox waiting, reminders and workflow programs](#inbox-waiting-reminders-and-workflow-programs)
- [6. DeepAgents](#6-deepagents)
  - [Inline delegation, result extraction and shared state](#inline-delegation-result-extraction-and-shared-state)
  - [Asynchronous delegation and todo configuration](#asynchronous-delegation-and-todo-configuration)
- [7. Pydantic AI](#7-pydantic-ai)
  - [Planning: dependency status without scheduling](#planning-dependency-status-without-scheduling)
  - [PlanMode: recognized-tool guards and approval](#planmode-recognized-tool-guards-and-approval)
  - [SubAgents: delegation and unresolved interactions](#subagents-delegation-and-unresolved-interactions)
  - [Application graphs and model-authored DynamicWorkflow](#application-graphs-and-model-authored-dynamicworkflow)
- [8. Claude Agent SDK Python](#8-claude-agent-sdk-python)
  - [Observable contracts and the CLI runtime boundary](#observable-contracts-and-the-cli-runtime-boundary)
  - [Task lifecycle, terminal updates and session stores](#task-lifecycle-terminal-updates-and-session-stores)
- [Interoperability implications](#interoperability-implications)

## Comparison

### Planning and progress representations

| Repository / component | Owner and representation | Inputs and reported result | Control, persistence and enforcement |
|---|---|---|---|
| Agent Framework Magentic | Manager task messages and progress ledger | Task, participant messages → routing/completion judgments | Orchestrator interprets ledger; optional review and checkpoints; plan text is not compiled |
| Agent Framework harness | Session/provider mode and ID-based todos | Mode changes, add/complete/remove → stored progress | Instructions plus optional Python loop or .NET evaluator; persistence depends on store |
| Google ADK planners | Request/response hooks; thinking config or tagged text | Model request/parts → config or transformed parts | Ordinary model loop; no standalone plan ledger, scheduler or approval gate |
| Codex proposal and checklist | Collaboration mode; Markdown proposal; `step/status` array | Proposal for review; `update_plan` → event | TUI handoff and rollout records; checklist never dispatches work |
| Pi plan-mode example | Extension state and parsed numbered steps | Last `Plan:` section; reported completion → todo state | Session entries and transcript scanning; command filters and UI choice, no business verification |
| DeepSeek plan mode and todos | Session events; pending in-memory intent; whole-list todos | Markdown review; todo replacement → acknowledgement | Approval queues mode exit; accepted pre-step commits it; optional reminders are advisory |
| DeepAgents todo middleware | Agent graph state, when selected by profile/configuration | Todo tool calls → checklist | Not universal in SDK base stack; checkpointer/configuration owns persistence |
| Pydantic `Planning` | `PlanStore`, stable IDs and optional dependencies | Plan tools → checklist, events and reminders | Dependency status bookkeeping; no task scheduler; in-memory or configured persistent store |
| Pydantic `PlanMode` | Guard plus bundled `Planning` | `exit_plan_mode` → deferred approval | Recognized-tool guards; trusted approval metadata or application state; custom effects need explicit policy |
| Claude Python SDK | Options and parsed messages at CLI boundary | Configuration; task started/progress/updated/notification events | Observable task lifecycle, not evidence of an internal planner or dependency scheduler |

### Execution and data flow

| Repository / component | Input and result reaching caller | Who controls the next step? | Persistence, approval and failure boundary |
|---|---|---|---|
| Agent Framework Magentic | Instruction → participant messages | Manager model selects participant; orchestrator dispatches | Optional workflow checkpoint/review; stall/reset/round limits do not prove success |
| Agent Framework background agents | Start receipt → later `result_text` or error/lost state | Parent model uses wait/get/continue tools | Live tasks and child sessions are process-local; persisted metadata cannot restart them |
| Agent Framework explicit workflows | Typed executor messages → routed values/output events | Application edges and runtime handlers | Graph validation and optional checkpoints/HITL; application owns effect safety |
| Google ADK `AgentTool` / inline child | Tool args → last output or schema result; state deltas | Parent model; inline child runs in parent session | Disposable `AgentTool` cannot resume unresolved child interactions; inline alternative can use parent resume |
| Google ADK workflows | Node output → downstream input/state/terminal output | Authored graph, routes, joins and scheduler | Validation, retries, event-based replay/resume; external effects need retry discipline |
| Codex V2 | Spawn receipt → terminal result/error message | Parent model after mailbox delivery | Separate child rollouts; graceful suspension and lazy restoration, not exactly-once delivery |
| Codex V3 | Spawn receipt → explicit worker report | Parent model; worker must report success | Completed activity alone has no successful answer payload; runtime still routes errors |
| Codex code mode | Bound tool values → explicit `text(...)` output | Model-authored JavaScript | Tool policy still applies; no durable workflow implied by checklist or program |
| Pi subagent / chain | Extracted assistant text → tool result or `{previous}` substitution | Model between single calls; dispatcher within chain | Process errors/cancellation stop chain; model output truncated separately from full details |
| Pi Durable | Submissions, task checkpoints, tool values and outcomes | Durable task state machines | Atomic commits; replay policy, waits, cancellation and ownership; external idempotency remains separate |
| DeepSeek delegation | `{kind:"activation", name}` → later settlement/message | Parent model | Inbox wait is readiness, not result; provider/persistence govern continuation |
| DeepSeek PTC | Canonical tool values → `inspect(...)` output | Model-authored TypeScript | Optional live retained memory; not serialized in session; policy/limits remain active |
| DeepSeek workflows | Script/args → JSON result; ordinary failed child → `null` | Script branches, awaits and direct values | Observational run records; no workflow-script resumption; cancellation cleans up children |
| DeepAgents inline / async | Task → text or structured JSON; async receipt → status/result | Parent model, graph runtime or remote server | Filtered state sharing; parent vs remote checkpoint ownership; interrupts are not success |
| Pydantic `SubAgents` | Delegation task → child output; optional background receipt/messages | Parent model and optional task control | Deferred-state and durability support depend on mode/engine; unresolved children need supported handling |
| Pydantic `pydantic_graph` | Typed nodes/steps, state and results | Application-authored transitions/edges | Graph run/state are separate from durable-engine integration; not generated by `Planning` |
| Pydantic `DynamicWorkflow` | Python script → last-expression value/printed-output envelope | Model authors program; Monty executes calls and value flow | Static/runtime validation and budgets; optional durable engine; unresolved child output rejected |
| Claude Python SDK / CLI | Options/input → streamed messages and final `ResultMessage` | Bundled or selected CLI runtime | Python transport, hooks/permissions and session-store bridge; SDK types do not prove CLI planner enforcement |

Model-mediated handoffs require the coordinator to read a result and author the next instruction. Programmatic handoffs pass actual values in code. Graph execution follows application-defined routing. None of these alone makes external operations exactly once.

## 1. Agent Framework

**Coordinator flow: Magentic manager → participant → manager.**

1. The manager model produces a progress ledger naming `next_speaker` and `instruction_or_question`. Orchestrator code turns that decision into a request to the selected participant.
2. The participant performs its own work, which may include tools, and returns an `AgentExecutorResponse` or `GroupChatResponseMessage`.
3. `_process_participant_response` extracts `agent_response.messages` or the single wrapped message. `_handle_response` appends those messages to the manager's `chat_history` and broadcasts them to the other participants without requesting a response yet.
4. The manager reads the updated history and produces the next ledger. Code dispatches its next instruction. The coordinator history therefore grows from returned participant messages and manager instructions; it is not necessarily just a final-answer summary, nor an automatic copy of all private worker state.

```text
manager → researcher: "Find the ID for Cola 500ml."
researcher → manager: "product_id=SKU-123"
runtime: append returned messages to manager history; broadcast to participants
manager → analyst: "Retrieve GR sales for product_id=SKU-123."
analyst → manager: "sales=1200"
```

In this example the researcher and analyst own the business-tool calls. The manager selects the next participant and carries the product ID in its instruction. Optional workflow checkpoints persist coordination state; the textual plan is separate.

Evidence: [append participant responses](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py#L1005); [select and instruct next participant](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py#L1164); [response extraction](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_base_group_chat_orchestrator.py#L313); [request dispatch](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_base_group_chat_orchestrator.py#L442).

### Data contract: Magentic ledgers

The Python standard manager keeps a task ledger with `facts: Message` and `plan: Message`. The plan is natural-language content, not a typed list of executable tool calls. A coordination round asks the model for this progress-ledger structure:

```json
{
  "is_request_satisfied": {"reason": "More evidence is needed", "answer": false},
  "is_in_loop": {"reason": "The last result was new", "answer": false},
  "is_progress_being_made": {"reason": "Evidence was retrieved", "answer": true},
  "next_speaker": {"reason": "Analysis is next", "answer": "analyst"},
  "instruction_or_question": {"reason": "Resolve the remaining question", "answer": "Analyze the retrieved evidence"}
}
```

- The first three answers are intended to be booleans; the last two are intended to be strings. `next_speaker` refers to a registered participant name, not a tool identifier.
- The inspected Python `MagenticProgressLedgerItem` accepts `str | bool` for every answer. Its deserializer substitutes an empty string for other types. This is weaker than per-field semantic validation; consumers must not infer strict boolean validation from the prompt alone.
- The .NET ledger uses typed boolean/string slots and only updates its state when required slots can be read successfully. Do not treat Python and .NET as an identical validation contract.
- Human review exchanges a plan, optional current progress, and a stalled flag. An **empty review-message list means approval**; non-empty messages mean requested revisions. This is not an `approved: boolean` payload.

**Agent Framework Magentic — natural-language plan plus JSON coordination.** The task ledger's `plan` message might contain:

```text
1. Ask the researcher to retrieve sales evidence.
2. Ask the analyst to compare sales across markets.
3. Summarize the findings.
```

The separate [progress-ledger JSON](#data-contract-magentic-ledgers) selects the next participant, for example `next_speaker.answer = "analyst"`. The manager retains the plan as a message and uses it in subsequent model context; it does not compile the numbered text into tool calls.

### Execution contract: manager and participants

1. The manager gathers facts and produces the initial plan. Optional plan review suspends delegation until a review response arrives.
2. Each coordination round obtains a progress ledger. Satisfaction leads to final-answer synthesis; otherwise the orchestrator chooses a participant and supplies an instruction.
3. Participant results return to conversation history and trigger further coordination. The plan does not bind participants to a predetermined sequence of tool calls.
4. In the inspected Python implementation, a non-progressing or looping round increments the stall counter; a progressing round decrements it toward zero. Replanning occurs when the counter **exceeds** `max_stall_count`, whose default is 3.
5. A reset clears coordination history and participant state, preserves the task and round count, increments the reset count, and asks the manager to replan. Optional review applies again.

The standard Python manager retries progress-ledger generation up to 3 attempts by default. Exhausted parse failures trigger reset/replanning in the orchestrator. An unknown string participant name is retried by the manager and, if still invalid, causes final-answer synthesis; a non-string next-speaker answer falls back to the first participant. Round/reset limits can terminate coordination, but default to unlimited in Python. Termination at a limit does not imply task success.

Checkpointing is optional. The manager serializes its ledger and the orchestrator saves its context and coordination state through workflow checkpoint hooks. Recovery restores that state; it does not itself make participant side effects idempotent.

**Parameter passing: participant messages.** `_handle_response` adds participant messages to the manager's history and broadcasts them to the other participants. The manager then selects the next participant and supplies an instruction. For example:

```text
researcher response: "The matching product_id is SKU-123."
manager next_speaker.answer: "analyst"
manager instruction_or_question.answer: "Retrieve sales for SKU-123 in GR."
analyst tool call: get_sales({"product_id": "SKU-123", "market": "GR"})
```

The message broadcast is implemented in code; selecting/copying `SKU-123` into the instruction and tool arguments is model behavior in this example. The plan contains no typed `researcher.output.product_id → analyst.input.product_id` binding. This is shared conversation context, not a dedicated parameter store.

Evidence: [participant response handling](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py#L1005); [participant selection and instruction](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py#L1164).

### Data and execution contract: separate harness providers

The harness has independent `AgentModeProvider` and `TodoProvider` capabilities. A conceptual Python todo item is:

```text
TodoItem {
  id: int,
  title: str,
  description: str | None,
  is_complete: bool
}
```

- Python exposes `todos_add`, `todos_complete`, `todos_remove`, `todos_get_remaining`, and `todos_get_all`. Completion requests identify items by ID and include a reason.
- Ownership is scoped by agent session and provider `source_id`. The default session store keeps items and the next ID in session state; a file-store implementation is also available.
- Mode state selects instructions, with built-in `plan` and `execute` modes. Exposed mode tools or the application can change it; the provider itself does not enforce a read-only sandbox.
- The .NET todo representation uses JSON `isComplete`, while Python uses `is_complete`. Its optional `TodoCompletionLoopEvaluator` can reinvoke the agent while todos remain unfinished, optionally restricted to selected modes.

**Agent Framework harness — structured todo state.** A Python todo item serialized to JSON can look like this:

```json
{"id": 1, "title": "Compare sales", "description": null, "is_complete": false}
```

This is provider-managed progress state, separate from Magentic's plan message.

**Lower-level tool history (Python harness).** For an ordinary successful tool call:

1. The model response contains a function-call content item: tool name, arguments, and `call_id`.
2. The function-invocation layer resolves the registered tool and calls it with the supplied arguments, subject to validation, middleware, and approval handling.
3. The runtime wraps the returned value with `Content.from_function_result(call_id=..., result=...)` and appends a `Message(role="tool", contents=...)` to the response messages. The runtime creates this result record; the model does not write it.
4. `_prepare_messages_for_next_iteration` adds these messages to the next request's working context (or retains the newest messages for a service-managed conversation). The model can now read the product ID and generate the next call.

**Storage:** This inner loop first constructs messages in memory. Configured `HistoryProvider` hooks store selected inputs/outputs and load history for later runs. `InMemoryHistoryProvider` keeps messages in provider-scoped session state; `FileHistoryProvider` provides file-backed storage. A tool-loop message is not, by itself, a durable disk write. Magentic adds a second level: participant responses are appended to the manager's `chat_history` and broadcast, as described above; workflow checkpointing is separate.

Creation/storage evidence: [function-result wrapper](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_tools.py#L2361); [history-provider storage hook](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_sessions.py#L1117); [in-memory and file history providers](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_sessions.py#L2492).

**Parameter passing: harness tool loop.** The Python tool loop appends function results in a `Message(role="tool", ...)` and prepares them for the next model iteration. For service-managed conversations, it can send only the newest response messages while the service retains earlier context.

```text
LLM calls find_product({"name": "Cola 500ml"})
tool result contains {"product_id": "SKU-123"}
next LLM call: get_sales({"product_id": "SKU-123", "market": "GR"})
```

The model supplies the second call's arguments. `TodoProvider` can separately record that lookup is complete; its todo ID identifies a checklist item, not the returned product. Completing that item neither transfers the product ID nor invokes `get_sales`.

Evidence: [tool-result message creation](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_tools.py#L5297); [next-iteration context](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_tools.py#L5141).

**Sources:** [Python Magentic implementation](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py), [.NET progress ledger](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticProgressLedger.cs), [.NET review response](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticPlanReviewResponse.cs), [Python todo provider and stores](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_todo.py), [Python mode provider](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_mode.py), [.NET todo type](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoItem.cs), [.NET completion evaluator](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Loop/TodoCompletionLoopEvaluator.cs).


### Python continuation and background delegation

`AgentLoopMiddleware(should_continue=todos_remaining(), next_message=todos_remaining_message)` can re-run an agent while its `TodoProvider` has unfinished work. The default iteration cap is 10 (`None` explicitly permits an unbounded loop); hitting a cap is not evidence that the task is done. A separate predicate can keep the parent active while background tasks run. The middleware controls re-invocation, not a dependency schedule derived from todo text.

`BackgroundAgentsProvider` exposes start, list, wait, get-results, continue and clear operations. Start creates an `asyncio.Task` with a separate child `AgentSession`; its receipt is not the answer. Completed output is stored as `result_text`, and the parent chooses how to use it. Serializable metadata has task and execution IDs, status and result/error text; live tasks and child sessions are kept outside serialized session state. Restoring a snapshot can reconcile the matching live execution in the same process, but missing execution handles become `lost`; a restart does not reconstruct the work. Continuing a child requires its retained live session. Delegation tools do not turn the mode provider into an approval sandbox.

Evidence: [Python loop policy](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_loop.py#L229); [Background lifecycle](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_background_agents.py#L359); [Background recovery tests](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/tests/core/test_harness_background_agents.py); [Continuation tests](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/tests/core/test_harness_loop.py).

### Explicit typed workflows

Application-authored executors declare handlers and message types. `WorkflowBuilder` edges route messages sent with `ctx.send_message(...)`; terminal handlers can `yield_output(...)`. Routing/type/connectivity validation catches structural mistakes, but does not validate the business truth of a message. The runtime, rather than a Magentic plan string, determines eligible downstream handlers. Workflow state/checkpoint storage and request/response HITL are separate configurable facilities; failed execution and external effects still require application recovery rules.

```python
# Illustrative handler bodies; Product and SalesRequest are application types.
# Builder edges connect lookup -> sales; each handler declares its input type.
product = await find_product("Cola 500ml")
await ctx.send_message(SalesRequest(product_id=product.product_id, market="GR"))
# The sales executor receives SalesRequest directly, without LLM copying.
```

Evidence: [Typed handlers](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_executor.py#L131); [Graph validation](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_validation.py#L101); [Message scheduling](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_runner.py); [Message and output context](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_workflow_context.py).

## 2. Google ADK Python

**Coordinator flow: agent-as-tool round trip.** `BasePlanner` is not itself a multi-agent coordinator. One explicit delegation API is `AgentTool`, which exposes a wrapped agent under that agent's name. With its default `skip_summarization=False`:

1. The coordinator model calls the wrapped worker, supplying a request or schema-defined arguments.
2. `AgentTool.run_async` runs the worker through a nested runner. The worker owns its internal tool loop.
3. The wrapper returns text from the worker's last content, or a validated output when an output schema is configured. The ordinary tool machinery records this as a function-response event in the coordinator's session. State deltas are also propagated by this wrapper; the entire child transcript is not returned as the tool result.
4. The coordinator's next model request includes the function response. It can select another worker and write a new request using the returned value.

```text
coordinator calls researcher({"request": "Find the ID for Cola 500ml."})
researcher runs its tools; AgentTool returns "product_id=SKU-123"
coordinator receives function_response(name=researcher, response={"result": "product_id=SKU-123"})
coordinator calls analyst({"request": "Retrieve GR sales for product_id=SKU-123."})
```

This example assumes workers without input/output schemas. It demonstrates the explicit `AgentTool` API, not a requirement to use it: the inspected source recommends `mode="single_turn"` sub-agents for inline agent-as-tool execution. The separate agent-transfer mechanism is not assumed to have this same return-to-coordinator contract. The planner hooks below govern model planning, not these delegation envelopes.

Evidence: [agent-as-tool contract and single-turn alternative](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/agent_tool.py#L148); [worker invocation](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/agent_tool.py#L259); [worker result extraction and return](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/agent_tool.py#L459).

### Data contract: planner hooks

The public extension point is `BasePlanner`, attached through optional `LlmAgent.planner`:

```python
build_planning_instruction(
    readonly_context: ReadonlyContext,
    llm_request: LlmRequest,
) -> Optional[str]

process_planning_response(
    callback_context: CallbackContext,
    response_parts: List[types.Part],
) -> Optional[List[types.Part]]
```

- The request hook returns an instruction to append; the response hook can return replacement content parts. Returning `None` requests no replacement. The current flow only applies a truthy returned list, so returning `[]` does not clear the response.
- Response parts can contain text, native function calls, and thought metadata. There is no required task ID, step-status list, dependency graph, or plan-version field.
- `ReadonlyContext` is the request-side context; the response hook receives writable `CallbackContext`. State changes made through that context cause an event with state deltas to be emitted.

### Execution contract: two strategies

**BuiltInPlanner** requires a `ThinkingConfig`. The request processor calls `apply_thinking_config`, overriding the agent's existing thinking configuration. It bypasses `build_planning_instruction` for this strategy. The default response hook performs no transformation; model support determines whether the configuration is accepted. Native thinking configuration does not create an application-readable task ledger.

**PlanReActPlanner** appends instructions using five textual delimiters: `/*PLANNING*/`, `/*REPLANNING*/`, `/*REASONING*/`, `/*ACTION*/`, and `/*FINAL_ANSWER*/`.

- The model is instructed to plan, call tools, consider their results, and replan when necessary. These are prompt-level requirements; no typed plan is compiled into a schedule.
- Response processing strips planning tags, marks appropriate text parts as thoughts, and separates the final answer. It retains the first valid function call and the adjacent function-call group, discarding later parts beyond that group.
- The non-native request path clears historical thought flags while preserving the text, so previous planning text remains available to subsequent model calls.
- ADK's ordinary flow dispatches function calls and feeds results back. The loop stops for a final response, absence of further events, an unexpected partial final event, or invocation abort. The planner itself supplies neither a stall threshold nor an approval gate.
- Default thought labeling affects presentation metadata; it is not a guarantee that all consumers hide that text or a security boundary.

**Google ADK — tagged text, or model-native thinking.** With `PlanReActPlanner`, the model's planning text can look like:

```text
/*PLANNING*/
1. Retrieve sales for both markets.
2. Compare totals and summarize the difference.
/*ACTION*/
```

Tool invocation is carried by a separate native function-call part, not by executing the numbered text. `BuiltInPlanner` instead configures model-native thinking; it defines no application-level JSON plan schema or step list.

**Lower-level tool history.** In the ordinary non-live runner flow:

1. The model response becomes an `Event` containing a function-call part with the tool name and arguments.
2. The runner processes the event through callbacks and appends the non-partial event through `SessionService.append_event`.
3. Tool dispatch executes the function. `_build_response_event` wraps its result in a function-response part linked to the call and emits another `Event`; the runner appends that event too.
4. The contents processor selects relevant events from the session and builds `llm_request.contents`. The next model call receives the function result and can generate `get_sales` with the returned ID.

**Storage:** The record is a session event history. Its persistence depends on the configured session service; `InMemorySessionService` keeps it in memory. Partial streaming events are not appended by this runner path. The planner does not maintain a separate execution log.

Creation/storage evidence: [runner event appends](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/runners.py#L1537); [tool-response event creation](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/tools/_caller.py#L334); [in-memory event storage](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/sessions/in_memory_session_service.py#L346).

**Parameter passing: function-response parts.** A dictionary returned by a tool becomes the `response` of a `function_response` part; a non-dictionary result is wrapped as `{"result": ...}`. ADK pairs it with the originating call and builds later request contents from applicable session events. A simplified sequence is:

```text
function_call:     name=find_product, args={"name": "Cola 500ml"}
function_response: name=find_product, response={"product_id": "SKU-123"}
next function_call: name=get_sales, args={"product_id": "SKU-123", "market": "GR"}
```

The model generates the last call. Neither `BuiltInPlanner` nor `PlanReActPlanner` supplies an output-to-input binding. Which events enter the request depends on content/agent scoping and conversation configuration; the request is not a dump of every session event. Application tool code can also use an injected `tool_context`, so conversation-based copying is not the only possible design.

Evidence: [function-response construction](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/tools/_caller.py#L285); [request context selection](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/context/_contents.py#L144); [tool-context injection](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/function_tool.py#L404).

Session/event persistence belongs to ADK's runtime and configured services. A custom planner can store explicit plan state, but the shipped planners do not establish a separate durable plan ledger or exactly-once task executor.

**Sources:** [Planner interface](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/base_planner.py), [native thinking adapter](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/built_in_planner.py), [Plan-ReAct parsing](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/plan_re_act_planner.py), [request/response integration](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/extensions/_planning.py), [model/tool loop](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/base_llm_flow.py), [Planner guide](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/docs/guides/planners/planner/index.md).

### Executable workflows and resumable children

`Workflow` is a separate executable graph facility: nodes wrap functions, tools or agents; edges/routes/joins control downstream activation. A function node resolves parameters from upstream data and workflow context and uses Pydantic adapters where supported. Explicit input/output schemas and state schemas provide validation, but unsupported annotations may skip coercion. Graph checks cover duplicate names/edges, START reachability and unconditional cycles; allowing conditional cycles does not prove termination or business correctness.

```text
START -> find_product node -> get_sales node -> terminal output
find_product returns {"product_id": "SKU-123"}
get_sales input is mapped by node code to product_id and market="GR"
```

Here application node code supplies the mapping; it is not inferred by a planner hook. `SequentialAgent`, `ParallelAgent` and `LoopAgent` are also explicit application orchestration, not compiled PlanReAct output; shared session state/output keys can hand off data, subject to each agent's configured inputs.

The workflow runtime keeps node status/output and replays or rehydrates event-backed state when configured for resume. Retry policies include attempt/backoff settings and workflow-to-child inheritance; retrying a node can repeat external work. The inspected regression tests cover retry-state replay, interruption and nested resume. These fixes are present in the pre-update checkout; this refresh pulled no new ADK commits.

`AgentTool` creates a disposable in-memory nested session per call, propagates state deltas, and normally extracts the last output. It now detects unresolved long-running tool IDs, including approval/auth interactions, and returns an error rather than presenting the partial child response as completion. That nested session is discarded, so it cannot resume those children. An inline child attached via `sub_agents` with `mode="single_turn"` participates in the parent's session and supported resume flow instead. Neither mode guarantees external idempotency.

Evidence: [Workflow lifecycle](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_workflow.py#L168); [Node execution and retry](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_node_runner.py); [Downstream parameter validation](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_function_node.py#L670); [Graph validation limits](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/utils/_graph_validation.py); [Replay state](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/utils/_replay_manager.py); [Unresolved child rejection](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/agent_tool.py#L500); [Child interaction regression tests](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/tools/test_agent_tool.py); [Retry regression tests](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/workflow/utils/test_retry_utils.py).

## 3. Codex

**Coordinator flow: multi-agent v2 parent → child → parent.** This capability is separate from Plan mode and `update_plan`.

1. The coordinator calls `spawn_agent` with a task name and message. The spawn tool creates a child agent and returns its task path (and optionally nickname), not its completed work.
2. The child runs its own model/tool loop in its own thread.
3. On a terminal outcome, the controller formats an inter-agent completion message containing the child's final message or error and queues it to the parent. The delivered message supplies context for the coordinator; the child transcript is not automatically merged into the parent.
4. After reading the message, the coordinator can spawn another worker or send follow-up work carrying the result. In v2, `wait_agent` wakes for mailbox activity, user input, or timeout; its result is a wait status, not the child's answer payload.

```text
coordinator: spawn_agent(task_name="lookup", message="Find the ID for Cola 500ml.")
spawn acknowledgement: task path for lookup
later child completion message → coordinator: "product_id=SKU-123"
coordinator: spawn_agent(task_name="sales", message="Retrieve GR sales for product_id=SKU-123.")
```

The coordinator's record contains delegation calls/acknowledgements and received inter-agent messages; workers have their own histories. Delivery is best-effort in the inspected controller, so successful spawning does not guarantee receipt of a final answer. These round-trip details refer to V2; V3 is described separately below. The repository also contains a distinct V1 wait/status API.

Evidence: [spawn and acknowledgement](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L90); [terminal result delivery](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/completion.rs#L29); [completion-message payload](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session_prefix.rs#L20); [v2 wait result](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs#L143).

### V2 and V3 delegation and recovery

V2 forwards successful terminal results and errors through the controller. V3 shares much of that runtime but deliberately skips automatic successful-result forwarding: a worker must use `send_message` (or `post` when direct messages are disabled) to report its result. A completed activity event is still possible without an answer delivered to the parent. Do not equate V3 terminal status, or a wait wakeup, with result receipt.

Version selection is configuration/model-dependent. The `MultiAgentV2` feature enables the shared runtime and respects a selected V2/V3 version; otherwise agent enablement, model metadata and the older collaboration feature affect selection. Native tool policy can further hide delegation. The latest pull adds on-demand `list_agent_models` support when configured; it does not change this success-reporting distinction.

Graceful suspension retains pending outcomes and recorded ownership; persisted identities and rollouts support cold restoration, and children can load lazily when messaged. In-flight execution is not a serialized arbitrary program continuation, and routing can still fail. These mechanisms do not promise exactly-once result delivery or safe replay of external effects.

Evidence: [V3 success delivery rule](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/completion.rs#L96); [Version selection](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/config/mod.rs#L1865); [Reporting tool selection](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/spec_plan.rs#L838); [Suspended child restoration](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/resume.rs); [Persisted child identities](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/spawn.rs#L116); [New model lookup](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/list_agent_models.rs).

### Data contract: proposal versus checklist

Plan mode produces a Markdown artifact delimited by `<proposed_plan>` and `</proposed_plan>`. The parser exposes plan-start, delta, and end segments separately from ordinary text. The proposal has no enforced schema for step IDs, dependencies, tool arguments, or acceptance criteria.

The independent `update_plan` tool takes structured JSON:

```json
{
  "explanation": "Discovery is complete",
  "plan": [
    {"step": "Inspect the implementation", "status": "completed"},
    {"step": "Apply the change", "status": "in_progress"},
    {"step": "Verify behavior", "status": "pending"}
  ]
}
```

- `plan` is required; `explanation` is optional. Each item requires string `step` and an enum status: `pending`, `in_progress`, or `completed`.
- Rust deserialization rejects unknown fields and invalid status values. The handler does not explicitly reject empty lists, empty step text, duplicate steps, or multiple `in_progress` entries.
- “At most one step in progress” is a tool-description instruction, not an invariant enforced by this handler.
- Items have no stable IDs or dependency fields. Each call supplies a complete list, not an item-level patch operation.

**Codex — Markdown proposal and a separate JSON checklist.** A proposal can look like:

```text
<proposed_plan>
# Compare market sales
1. Load sales for both markets.
2. Calculate the difference.
3. Verify totals and report the result.
</proposed_plan>
```

The [separate `update_plan` JSON](#data-contract-proposal-versus-checklist) tracks `step` and `status`. Neither the proposal nor that checklist directly dispatches tools.

### Execution, events, and failure contract

- `update_plan` is rejected in Plan mode, before argument parsing. Unsupported tool payload types and malformed JSON produce model-visible errors.
- On success, the handler emits `EventMsg::PlanUpdate` and returns `Plan updated` as its ordinary tool output. Its code-mode result is an empty object.
- The app server converts the event into `TurnPlanUpdatedNotification`, adding `thread_id` and `turn_id` alongside the explanation and step list. This scopes a progress report; it does not launch the listed work.
- Plan-mode instructions govern exploration and proposal creation. The TUI can stay in planning, switch to Default mode and submit an implementation request, or start a fresh context carrying the proposal.
- Proposal content, checklist updates, and actual tool execution are separate. A checklist completion means the model reported completion, not that this handler verified files, tests, or external effects.

**Lower-level tool history.** For an ordinary function-tool call:

1. The model emits a completed tool-call response item. The tool router extracts the tool name, argument payload, and call ID.
2. The stream handler records that call item in the conversation before dispatching the tool.
3. The tool handler executes and produces an output item paired with the call ID. `drain_in_flight` collects completed tool outputs and records them as annotated conversation items.
4. The next request uses the conversation history's `for_prompt(...)` view. The model reads the result and generates the next tool call; `update_plan` is not involved in constructing this history.

**Storage:** Session recording updates in-memory history and submits response items to rollout persistence. Prompt history can apply truncation and compaction, so the next request and the persisted rollout are distinct representations. Recording a tool output is also separate from guaranteeing an external side effect completed exactly once.

Creation/storage evidence: [record call before dispatch](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/stream_events_utils.rs#L365); [collect and record tool outputs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/turn.rs#L3131).

**Parameter passing: ordinary tool calls.** A function-tool result carries its originating `call_id` and output. The next model request is built from conversation history. For example, the relevant result fields can be:

```json
{"call_id": "lookup-1", "output": "{\"product_id\":\"SKU-123\"}"}
```

The model can then call `get_sales` with `{"product_id": "SKU-123", "market": "GR"}`. `lookup-1` correlates the result with the lookup; it is not a reference automatically resolved by `get_sales`. The `update_plan` checklist does not carry this value. Codex also records conversation items in rollouts; model-facing history can be truncated/compacted independently.

**Code-mode alternative.** When code mode and suitable bindings are enabled, the model can write a single JavaScript program:

```javascript
const product = await tools.find_product({name: "Cola 500ml"});
const sales = await tools.get_sales({product_id: product.product_id, market: "GR"});
text(sales);
```

Here `product.product_id` is passed by JavaScript, without another model generation between the two calls. This assumes `find_product`'s code-mode result is an object with that field; actual tool return shapes must be checked. The binding receives the handler's `code_mode_result()`. The program is separate from the Markdown proposal and checklist.

Evidence: [function-tool output type](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/protocol/src/models.rs#L925); [history-to-prompt construction](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/turn.rs#L2209); [history and rollout recording](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/mod.rs#L4357); [JavaScript tool bindings](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/code-mode-protocol/src/description.rs#L31); [nested-call return value](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/code_mode/mod.rs#L449).

**Sources:** [Checklist types](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/protocol/src/plan_tool.rs), [handler](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/plan.rs), [tool schema](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/plan_spec.rs), [proposal parser](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/utils/stream-parser/src/proposed_plan.rs), [protocol event conversion](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/app-server/src/bespoke_event_handling.rs), [TUI transition](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/chatwidget/plan_implementation.rs).

## 4. Pi

**Coordinator flow: parent agent calls the example `subagent` tool repeatedly.** This is distinct from both plan-mode todos and a predeclared chain.

1. The coordinator calls `subagent` with an agent name and task.
2. The extension runs the named worker in a separate Pi process and collects its messages and outcome.
3. On success, the single-agent branch returns extracted assistant text as bounded tool-result `content`, with execution details separately attached. The parent's ordinary tool loop records this `toolResult` and includes its content in subsequent model context.
4. The coordinator model reads it and chooses the next `subagent` call. The worker owns its internal business-tool execution.

```text
coordinator: subagent({"agent": "researcher", "task": "Find the ID for Cola 500ml."})
parent toolResult.content: "product_id=SKU-123"
coordinator: subagent({"agent": "analyst", "task": "Retrieve GR sales for product_id=SKU-123."})
```

This assumes configured researcher/analyst agents and the example extension loaded. In the separate `chain` mode below, code selects the next predefined agent and substitutes `{previous}`; there is no required coordinator-model decision between chain elements. Use the repeated single-agent flow above when the coordinator must reconsider each result before delegating again.

Evidence: [single-worker execution and returned content](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/index.ts#L857); [final-text extraction](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/index.ts#L176).

### Data contract: plan-mode example extension

The model writes a numbered list after a `Plan:` heading. The extension parses it into:

```typescript
interface TodoItem {
  step: number;
  text: string;
  completed: boolean;
}
interface PlanModeState {
  enabled: boolean;
  todos?: TodoItem[];
  executing?: boolean;
  toolsBeforePlanMode?: string[];
}
```

- Parsed steps receive sequential numbers; the extension does not retain arbitrary original numbering as stable task identity.
- The parser uses the last `Plan:` section, cleans Markdown and selected leading verbs, and retains full step text. Only the widget truncates for display. This remains a progress representation, not an executable specification.
- Completion recognition includes case-insensitive bracket variants (`[DONE:1]`, `[DONE 1]`), `Done: 1`, and adjacent phrases such as `Step 1 is complete`. At `agent_end`, whole-plan phrases such as “all steps are done” are a fallback. These are model-authored signals, without independent evidence checks.
- Custom `plan-mode` session entries store snapshots. Startup loads the latest snapshot; execution resume also scans assistant messages after the latest `plan-mode-execute` marker.

**Pi plan-mode example — text parsed into todo objects.** The model writes:

```text
Plan:
1. Retrieve sales evidence
2. Compare market totals
```

The extension parses that into objects such as `{"step": 1, "text": "Retrieve sales evidence", "completed": false}`. A later model message containing `[DONE:1]` marks the first item complete.

### Execution contract: extension lifecycle

Entering plan mode stores the current tools, disables built-in edit/write, injects planning instructions, and intercepts Bash calls with regex checks. Other active tools remain available. These checks do not constitute a general read-only security boundary.

At agent completion, the interactive UI offers execute, stay, or refine. Execute restores the prior tool set and sends a follow-up message containing the remaining steps. Ordinary agent execution continues; the extension tracks progress but does not dispatch each step. Once all items are marked complete, it clears execution state. The plan extraction/review branch requires `ctx.hasUI`; the interactive workflow should not be assumed to run unchanged headlessly.

**Lower-level tool history.** In the coding agent's ordinary loop:

1. The streamed model response is finalized as an assistant message containing `toolCall` blocks. The loop keeps it in `context.messages` and emits `message_end`.
2. The loop executes the requested tools and creates a `toolResult` message for each outcome, including `toolCallId`, `toolName`, result `content`, and `isError`.
3. Each result emits message events and is added to the loop's context. Before the next model call, the loop applies `transformContext` if configured, then `convertToLlm`.
4. The model receives the converted result content and can produce the next tool call with the product ID. The plan-mode extension independently reads completion markers.

**Storage:** The coding-agent `AgentSession` listens for `message_end` and calls `SessionManager.appendMessage` for assistant and tool-result messages. This creates a session entry with an ID and parent ID. With file persistence enabled, `_persist` writes JSONL entries; in-memory sessions skip the file write. The low-level agent loop and the session-file writer are separate layers.

Creation/storage evidence: [finalized assistant messages](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L453); [tool-result message creation](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L933); [message-end persistence handler](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/core/agent-session.ts#L1238); [JSONL persistence and message entries](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/core/session-manager.ts#L1200).

**Parameter passing: ordinary agent context.** The agent loop adds `toolResult` messages to its context, then applies any context transform and converts messages for the next model request. For example:

```text
find_product toolResult.content: [{"type": "text", "text": "product_id=SKU-123"}]
next model toolCall: get_sales({"product_id": "SKU-123", "market": "GR"})
separate progress report: [DONE:1]
```

The model supplies the next arguments. `[DONE:1]` updates the plan-mode checklist; it does not carry the product value or invoke the next tool. This describes the ordinary loop, subject to configured context transforms.

Evidence: [result insertion into context](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L283); [conversion to model input](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L387).

### Data and execution contract: separate subagent chain

A chain takes an ordered list of `{agent: string, task: string, cwd?: string}`. The dispatcher replaces `{previous}` in each task with the previous agent's extracted textual output.

- The planner's Markdown output is a textual handoff to a worker, with no typed plan schema between them.
- Extraction searches backward for the latest assistant message containing text, returning its first text block; this is not a concatenation of every final-message block. Each child runs in a separate Pi process. Results include agent/task identity, exit code, messages, stderr, usage, and optional stop/error information.
- The dispatcher derives explicit completed/failed/aborted status from process and assistant outcomes. The chain stops on failure or cancellation. Abort signals terminate the child with SIGTERM and then SIGKILL if needed. Parent-visible single/chain output is truncated with an omission notice; parallel output has a per-task cap. Full messages remain in tool details, and `{previous}` uses extracted text before the parent-result truncation. Successful process execution does not validate the business correctness of the plan or implementation.
- This chain is a separate example capability; it does not automatically consume the plan-mode extension's todo state.

**Parameter passing: explicit text substitution in a chain.** Assuming configured `researcher` and `analyst` agents, a chain argument can be:

```json
{
  "chain": [
    {"agent": "researcher", "task": "Find the product ID for Cola 500ml."},
    {"agent": "analyst", "task": "Retrieve GR sales for the product identified here: {previous}"}
  ]
}
```

If the researcher finishes with `product_id=SKU-123`, code substitutes that text into the analyst's task. The analyst's model still decides how to turn that text into a tool call. Even if the previous answer contains JSON, this dispatcher performs string replacement, not JSON parsing or field binding.

Evidence: [chain substitution and prior-output assignment](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/index.ts#L707).

**Sources:** [Plan-mode state and lifecycle](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/plan-mode/index.ts), [parsing and completion](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/plan-mode/utils.ts), [subagent schema and dispatch](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/index.ts), [planner output instructions](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/agents/planner.md).

### Pi Durable: a separate task execution system

`packages/durable` provides a `Harness`, conversations, immutable transcript entries, JSON documents and owned durable task state machines. Atomic commits persist task checkpoints and publish changes only after storage succeeds. Built-in generation tasks own tool tasks; application tasks can wait on children with `allSettled`, `failFast` or `any`, sleep, resume and propagate cancellation through ownership. This system is separate from the coding-agent plan-mode and subagent examples.

Tool intent is committed before execution. If interrupted before result commit, a tool reruns only under its declared `replay: "safe"` policy; otherwise it returns an interrupted outcome. Nested calls can reuse committed outcomes by stable key/order. The uncommitted external-effect window still needs application idempotency. Restart limits contain repeated crashes; missing task definitions can block work rather than magically reconstruct code.

`watchTaskGraph()` observes committed live task ownership/status. It neither creates dependency edges nor schedules tasks: scheduling belongs to task implementations and the harness runtime. Terminal tasks leave this live view. A persisted task checkpoint is stronger than a checklist marker, but is still not an external transaction receipt.

Evidence: [Durable task contracts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/tasks.ts); [Tool execution and replay](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/harness/tool.ts); [Committed graph projection](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/harness/task-graph.ts); [Replay and effect limits](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/README.md#L339); [Owned child-task example](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/test/examples/23-child-tasks.ts).

## 5. DeepSeek Harness

**Coordinator flow: asynchronous subagent activation and result notice.** With a subagent provider and delegation tool configured:

1. The coordinator calls the delegation tool (default name `subagent`) with a description and prompt.
2. The tool calls `startActivation(..., delivery="parent")` and returns `{kind: "activation", name: ...}`. This acknowledges child creation; it does not contain the result.
3. The child performs its work. The subagent runtime constructs a settlement notice containing closing text, any structured result, and relevant status/diagnostics, then queues or steers it to the parent. Closing text can be omitted if the child already sent it to the parent.
4. The coordinator reads the delivered notice/message in its conversation and chooses another delegation, putting the required values in that worker's prompt. The parent's conversation does not automatically receive every intermediate child tool call.

```text
coordinator: subagent({"description": "Find product ID", "prompt": "Find the ID for Cola 500ml."})
immediate acknowledgement: {"kind": "activation", "name": "child-1"}
later runtime notice → coordinator: child-1 finished; "product_id=SKU-123"
coordinator: subagent({"description": "Retrieve market sales", "prompt": "Retrieve GR sales for product_id=SKU-123."})
```

The default tool name can be configured, and child context inheritance depends on the provider. Local children can also exchange messages; the creation acknowledgement and eventual result remain different records. The coordinator's result notice enters the derived conversation described below; its plan-mode and todo state remain separate.

Evidence: [activation request and acknowledgement](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent/src/index.ts#L341); [parent settlement delivery](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/manager.ts#L1323); [settlement notice contents](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/continuation-messages.ts#L131).

### Data contract: mode state and pending changes

| Surface | Representation | Meaning |
|---|---|---|
| Durable event | `plan/mode: {active: boolean}` | Committed mode |
| Service `get(agent)` | `{active: boolean, pending?: boolean}` | `pending`, when present, is the requested **target mode**, including `false` |
| Client projection | `{active: boolean, pending: boolean}` | `pending` tracks an outstanding logged `/plan` command selection; it is **not** the target mode |
| Service `set(agent, active)` | `committed`, `queued`, `cancelled`, or `noop` | Whether and how the requested transition took effect |

The distinction between the two `pending` fields matters to adapters. A service result with `pending: false` can mean “exit has been requested,” not “nothing is pending.” An exit queued in memory by an approved `exit_plan_mode` call is not reflected in the client `pending` flag before commit. A missing plan-projection key indicates the capability is absent.

### Execution contract: transitions and review

- With no open turn, a mode change appends immediately. During an open turn, it remains pending until the next accepted pre-step, before request construction.
- When a transition needs a new event, its pending intent is removed only after successful append; an intent that already matches committed state can be cleared without an append. Committed events are replayable; an uncommitted in-memory intent is not a durable guarantee.
- `exit_plan_mode` requires an owning agent in committed Plan mode and `{plan: string}` containing Markdown beginning with a non-empty level-one heading.
- Review approval returns `{approved: true}` and queues an inactive transition. The current tool batch remains under planning guidance; the next accepted pre-step commits exit.
- Choosing to keep planning produces a tool error carrying feedback. Dismissing the review returns `{approved: false}` and concludes the turn. Missing review capability, service reload during review, and aborts follow failure paths rather than silently approving.
- Plan mode changes guidance without imposing a general tool restriction. Entering it also admits `exit_plan_mode`, which remains admitted for the rest of the session but rejects execution outside committed Plan mode. `/plan off` is an explicit user-controlled exit path.

**DeepSeek Harness — Markdown inside a JSON tool argument.** A call to `exit_plan_mode` can submit:

```json
{"plan": "# Compare market sales\n1. Retrieve sales evidence.\n2. Compare totals and report findings."}
```

The outer tool argument is JSON; its `plan` value is a Markdown string reviewed by the user. The [independent todo JSON](#data-contract-independent-todo-snapshots) records progress separately.

### Data contract: independent todo snapshots

```json
{
  "todos": [
    {"content": "Retrieve evidence", "status": "completed"},
    {"content": "Analyze evidence", "status": "in_progress"}
  ]
}
```

- `todo_write` requires an owning agent session and replaces its whole list. There are no item IDs, dependencies, or shared cross-agent ownership.
- The registry validates statuses and rejects unknown item fields. Runtime validation trims content, rejects empty or duplicate content, and rejects more than one active item when `allowParallelInProgress` is false.
- The prompt asks for exactly one active item in single-active mode; runtime enforcement is only **at most one**. An empty list is allowed by this implementation.
- A successful call appends `todo/write` and returns the canonical todos plus `counts: {pending, inProgress, completed}`.
- **Current source behavior:** the projection applies the latest `todo/write`, keeps the list at turn end, and resets it to `null` on the next `turn/start`. Historical events remain logged. The README's broad cross-turn persistence wording should not be interpreted as an indefinitely retained active checklist.

Neither a todo update nor plan approval launches a deterministic task schedule. The agent remains responsible for choosing and executing tools.

**Lower-level tool history (native executor).** For a logged agent tool batch:

1. The model supplies a tool-call block containing the name, argument JSON, and call ID.
2. `BatchSettlement.start` appends a `tool/call` event before execution, recording `turn`, `step`, `callId`, `name`, and raw `arguments`.
3. After tool execution, `BatchSettlement.commit` appends `tool/result` with the rendered result message, call ID, and error status. It links the result to the earlier call event using `sourceEventSeqs` and adds it to the model-visible conversation with `surfaceOp: "append"`.
4. The next request is assembled from `session.deriveMessages()`. The model reads the result content and can generate the subsequent call using the product ID. Progress events such as `todo/write` are separate.

**Storage:** `Session.append` validates and snapshots the event, assigns a sequence number/time, and appends it to the in-memory log. Persistence is handled separately by lifecycle-attached writers/plugins, which can buffer asynchronously; a standalone session does not automatically persist to disk. The event log and the derived model conversation are not identical.

Creation/storage evidence: [native call/result event creation](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tools/src/batch.ts#L236); [session append semantics](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session/src/session.ts#L134); [persistence ownership](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session/src/store.ts#L75).

**Parameter passing: native tool mode.** The session records `tool/call` events with raw argument JSON and `tool/result` events containing model-facing result messages. The agent builds a request from `session.deriveMessages()`, so the model sees a derived conversation view, not every raw event. For example:

```text
tool/call: find_product, arguments={"name": "Cola 500ml"}
tool/result message content: product_id=SKU-123
next model tool/call: get_sales, arguments={"product_id": "SKU-123", "market": "GR"}
```

The model selects the second call's arguments. `todo/write` records progress independently and does not perform this mapping.

**Programmatic tool calling (PTC) alternative.** With `tool-registry-ptc` and a compatible TypeScript PTC runtime configured, the model can submit this program through `run_code`:

```javascript
const product = await tools.find_product({name: "Cola 500ml"});
const sales = await tools.get_sales({product_id: product.product_id, market: "GR"});
inspect(sales);
```

Each binding returns the tool's canonical value. Code passes the product ID directly; the LLM does not copy it between calls. `inspect(...)` explicitly selects model-visible output; function returns and final expression values are omitted. Inspecting an unchanged tool-result object may reuse its rendered text; inspect a copy or field to show raw structure. Default Node `persistent-in-memory` mode and Script mode with `scriptPersistence: true` retain state per live agent; per-call mode starts fresh. Restart, disposal, reset or execution failure can clear that memory. Session logs do not serialize live variables, and reset does not undo completed effects.

Evidence: [call/result event contracts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session/src/types.ts#L349); [derived request messages](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/agent-loop/src/agent.ts#L710); [canonical binding values](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/index.ts); [PTC model experience and state limits](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/README.md).

**Sources:** [Plan service, transition boundaries, review](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/src/index.ts), [client projection types](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/src/types.ts), [todo validation, output, and projection reset](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/index.ts), [todo event types](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/types.ts).

### Inbox waiting, reminders and workflow programs

`wait_agent` waits for unread next-step inbox input or a timeout and returns `{timedOut: boolean}`; it does not return the child answer. Repeated waits within the same root call track already-reported message IDs. Disposal, plugin unload or cancellation abort the wait. The parent reads messages on its next step and chooses further work.

Todo stale-list reminders are optional (`reminder.enabled=false` by default), based on completed model steps and bounded message length. They encourage updating the list; they do not execute items or make completion authoritative.

The separate `workflow` tool accepts a script, metadata and optional object args. Its PTC engine supplies `agent(...)`, progress helpers and direct JavaScript value flow. `agent()` waits for text/structured results; ordinary child failure resolves to `null`, so script code must handle partial failure. Infrastructure failure, invalid helpers or exceeded cooperative caps can fail the run; cancellation stops the process and children. Foreground calls return the final JSON value; background calls acknowledge a job and deliver the result later. Child intermediate outputs remain inside the workflow unless the script includes them in its final result.

```javascript
// Illustrative workflow body with registered child provider and valid metadata.
const product = await agent("Return the product ID for Cola 500ml.");
if (product === null) return { error: "Product lookup failed" };
const sales = await agent("Retrieve GR sales for: " + JSON.stringify(product));
return { product, sales }; // Workflow return, unlike PTC run_code's inspect output.
```

The script passes the previous result directly into the next prompt; the child model still interprets that prompt. Run/member events are observational records. Workflow-local variables do not join the parent REPL, and there is no workflow-script resumption after restart. A persisted child may separately support cold continuation; that does not resume the parent script.

Evidence: [Inbox readiness](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent-control/src/wait-agent.ts#L84); [Optional todo reminders](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/reminder.ts); [Current PTC registry](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/index.ts); [Retained memory limits](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/README.md#L171); [Workflow child lifecycle](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/src/host.ts); [Partial failure and cleanup](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/README.md#L51); [Foreground/background tool contract](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/tool-workflow/src/index.ts).

Evidence: [Session append implementation](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session-store/src/index.ts#L208); [Workflow agent arguments and null failures](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/src/runtime.ts#L161).

## 6. DeepAgents

### Inline delegation, result extraction and shared state

`create_deep_agent` assembles an agent graph and middleware; `SubAgentMiddleware` exposes `task(description, subagent_type, ...)` for inline delegation. The child runs its own graph/model/tools. The wrapper returns a `Command` that updates permitted shared state and adds a parent `ToolMessage` paired with the task call. A configured `response_format`, or compiled child's `structured_response`, becomes JSON tool-result text. Otherwise extraction walks backward to the last non-empty AI message (with separate refusal handling). The parent model interprets that result and chooses further work; JSON content alone does not bind it to the next tool's input.

```text
parent task(description="Find the ID for Cola 500ml.", subagent_type="researcher")
child structured_response = {"product_id": "SKU-123"}
parent ToolMessage.content = '{"product_id": "SKU-123"}'
parent model authors the next analyst task using SKU-123
```

Ordinary delegation filters messages, todos, structured response, skill bookkeeping and private state fields on the way in/out. It returns changed allowed fields, avoiding replay of unchanged values through reducers. Full-state inheritance in fork paths has its own exclusions; it should not be generalized to all task calls. Child transcript/checkpoint namespace is available through the tool artifact when checkpointed; the model sees the tool content, not that artifact.

The parent graph's configured checkpointer owns inline graph persistence and interrupt/resume. A compiled custom child may bring its own graph constraints; a task tool does not automatically make arbitrary runnable state durable. Tool errors, refusals and interrupts are distinct from a successful structured result. Human-in-the-loop tool interruption is configured separately and requires persistence for resume.

Evidence: [Result and state filtering](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/subagents.py#L841); [Excluded state](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/subagents.py#L54); [Graph assembly and checkpointer](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/graph.py#L296); [Inline delegation tests](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/tests/unit_tests/test_subagents.py).

### Asynchronous delegation and todo configuration

`AsyncSubAgentMiddleware` connects to remote LangGraph agent deployments. `start_async_task` starts a remote thread/run and returns a receipt; `check_async_task`, listing/cancel/update operations and completion notifications let the parent obtain status and output later. Result messages can preserve content blocks, including images, and long notification text is bounded. This is a distinct contract from inline `structured_response` JSON extraction.

Parent state records task references, while the remote server owns child run execution, checkpoints and waiting interrupts. A `waiting` status is a human approval/input boundary, not a result the coordinator may invent. Notifications and polling reconcile task/run IDs; cancellation and errors are reported separately. Restoring the parent graph alone does not reconstruct a remote service or make notifications exactly once.

The SDK base middleware list does **not** universally include `TodoListMiddleware`. The selected harness profile or caller configuration can add it (the OpenAI Codex profile does). Therefore a DeepAgents app may expose `write_todos`, but that is a configuration fact, not a mandatory default SDK planning phase. Todo state is a progress report and does not schedule inline or remote tasks.

Evidence: [Remote lifecycle](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/async_subagents.py#L1598); [Profile-specific todos](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/profiles/harness/_openai_codex.py#L19); [Async delegation tests](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/tests/unit_tests/test_async_subagents.py).

## 7. Pydantic AI

### Planning: dependency status without scheduling

The harness `Planning` capability maintains `PlanItem` values: stable `id`, `content`, `status`, `active_form`, optional `parent_id` and `depends_on`. Tools replace/read the plan or modify individual tasks; updates return a checklist reminder and emit capability events. A fresh in-memory store is the default per run; configured SQLite/Postgres/Redis or custom stores can share a plan across runs. Before model requests, missing/outdated visible plan context is restored from the store. Store read failure can fail the run rather than silently dropping the plan.

With `enable_subtasks=True`, dependency tools and `blocked` status are enabled. Self-dependencies, cycles, duplicate/unknown references and invalid parent relationships are validated by the toolset. A prerequisite is resolved when **completed or cancelled**. Its dependent can move from blocked to pending; this is not success-only scheduling. Explicit terminal status reports remain reports, not proof of executed work. Exactly one in-progress item is guidance, not a universal scheduler invariant. Direct store edits bypass run tool events/validation, so callers own their consistency.

```text
lookup: cancelled
sales: depends_on=[lookup] -> no longer dependency-blocked
```

This means “the prerequisite is resolved,” not “the product ID exists.” The application must enforce business preconditions before executing sales lookup. `Planning` does not dispatch that work.

Evidence: [Plan representation](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/planning/_types.py#L26); [Dependency status semantics](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/planning/_toolset.py#L207); [Ownership and reminders](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/planning/_capability.py#L83); [Dependency and validation tests](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/planning/test_planning.py).

### PlanMode: recognized-tool guards and approval

`PlanMode` combines `Planning` with `PlanModeGuard`. While active it denies recognized filesystem writes, shell-declared tools, IPython cells and delegation/message/answer operations to non-read-only subagents; CodeMode writable mounts are downgraded. These are tool-kind/metadata guards. Custom tools, MCP tools and custom external handlers are not automatically classified, so this is not blanket side-effect isolation.

`exit_plan_mode(summary=...)` raises `ApprovalRequired`. A configured deferred-call handler can ask the human and continue the same run; without one, the caller must support and resume `DeferredToolRequests`. Denial retains plan mode and can deliver revision feedback. Static approval is tracked in trusted history metadata/in-process conversation state; dynamic `active`/`on_approve` callbacks can make application session state authoritative and permit later re-entry. Approval persistence, ordinary permissions and durable replay must be composed deliberately.

Evidence: [Guard and approval implementation](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/plan_mode/_capability.py#L119); [Guard and approval tests](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/plan_mode/test_plan_mode.py).

### SubAgents: delegation and unresolved interactions

`SubAgents` exposes `delegate_task(agent_name, task, ...)`: the child owns its model/tool loop and returns its output to the parent tool call. The parent chooses the next delegation. Optional `TaskControl` adds receipts for background work, task status, reports/questions, steering, cancellation and managed resumption. A background receipt is not a result, and authority to control tasks is scoped to the owning run/tree.

Unresolved `DeferredToolRequests` or `PendingModelResponse` are not ordinary successful answers. The explicit `forward_deferred_calls=True` mode can forward approval requests using server-owned deferred state. Its default store is in-process; cross-process recovery needs a custom persistent store. Consuming saved answers is single-use, and resumed calls use the currently registered implementation. Forwarding is incompatible with task control and durable execution. Durable task control has engine-specific restrictions (including questions/steering/resume); no universal resume promise follows from `SubAgents` alone.

Evidence: [Delegation capability](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/_capability.py#L135); [Delegation execution](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/_toolset.py); [Deferred child contract](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/README.md#L90); [Delegation regression tests](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/sub_agents/test_subagents.py).

### Application graphs and model-authored DynamicWorkflow

`pydantic_graph` is application-authored executable structure: typed state/dependencies/inputs/outputs, nodes, steps, decisions, joins and edges. The graph runtime chooses eligible work from that structure. The inspected `Graph`/`GraphRun` API is not the `Planning` store and is not generated from its todos. Type declarations guide validation/static checking, but do not establish business correctness or external exactly-once behavior. Durable recovery requires a separate integration; ordinary graph run iteration is not proof of persisted checkpoints.

`DynamicWorkflow` instead exposes `run_workflow` for a **model-authored Python script** in Monty. Registered agents become keyword-only async functions such as `researcher(task=...)`. Structured child outputs are JSON-like dictionaries, so code can pass fields directly; the script's last expression is returned (printed output can add an envelope). The script is statically checked against catalog signatures, with runtime validation for values such as `Any`. Invalid scripts consume retry budget but need not consume a child call. Child results are not all copied to the parent context.

```python
# Illustrative run_workflow script; researcher has a structured output schema.
product = await researcher(task='Find the ID for Cola 500ml.')
await analyst(task='Retrieve GR sales for ' + product['product_id'])
```

The string concatenation is programmatic value passing; the analyst still interprets its task. An application graph can instead pass a typed product value to an application function node, removing that interpretation step.

`max_agent_calls` defaults to 50 across the parent run, including multiple workflow calls. Usage budgets and forwarded/shared accounting are separate; concurrent children can overshoot token limits. The default script memory cap is 256 MB; no default duration cap means a CPU loop needs an explicit `max_duration_seconds`. Tool retries, catalog membership and no nested workflows are additional controls.

An ordinary child failure raises `RuntimeError` in the script and can be caught; an uncaught error aborts it and allows model repair with bounded previews of completed results. Children returning unresolved deferred tools/pending model responses are rejected, with best-effort pending-request cancellation. Configured durable engines can recover workflow progress/results with engine-specific semantics; checkpoint/replay does not make an uncommitted external effect safe to repeat. The newly pulled Temporal event-class registration fix concerns recovery infrastructure, not a new planning scheduler.

Evidence: [Authored graph runtime](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_graph/pydantic_graph/graph_builder.py#L160); [Script execution and child output checks](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_toolset.py); [Budgets and configuration](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_capability.py#L29); [Validation, budgets and unresolved children](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/dynamic_workflow/test_dynamic_workflow.py); [Temporal recovery tests](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/dynamic_workflow/test_temporal.py); [New event-class registration fix](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/_event_registry.py).

## 8. Claude Agent SDK Python

### Observable contracts and the CLI runtime boundary

The inspected checkout declares **Python SDK 0.2.190** and **bundled CLI 2.1.337** separately. `ClaudeAgentOptions` describes agents, tool access, permission mode, hooks, budgets, resume/session options and transport settings. `AgentDefinition` configures a named delegate (prompt, description, tools/model and related options). Python serializes these inputs and parses streamed messages; the bundled or explicitly selected Claude Code CLI runs the model/tool/delegation loop. An explicit `cli_path` or discovered system CLI can differ from the bundled version. No live CLI was executed for this research.

Consequently, a `permission_mode="plan"` option or an agent configuration type proves that Python can express that request; it does not prove a particular internal plan representation, scheduler, read-only enforcement algorithm or dependency-resolution rule. Approval callbacks/hooks are observable control boundaries, but their interaction with CLI permission modes must be checked (some modes can bypass callbacks).

The Python-facing result includes assistant content blocks, tool-use/tool-result messages, `ResultMessage` usage/error/structured-output fields, and task lifecycle system messages. These are SDK-to-host messages; they are not proof that every child transcript is merged into a coordinator model's history or that arbitrary structured outputs become downstream arguments automatically.

Evidence: [SDK version](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_version.py#L3); [Bundled CLI version](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_cli_version.py#L3); [Options and permission contracts](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L2430); [Delegate configuration](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L108); [Runtime selection](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L320).

### Task lifecycle, terminal updates and session stores

`TaskStartedMessage` identifies a task; `TaskProgressMessage` carries progress/usage; `TaskNotificationMessage` carries terminal status, summary and output-file reference. A terminal task may instead emit **only `TaskUpdatedMessage`** with a terminal `patch.status` (for example `killed`). Consumers tracking active tasks must clear them on terminal status from either form, using `TERMINAL_TASK_STATUSES`; waiting solely for a notification can leave phantom active work. A start event/receipt is not completion, and task status alone is not result content.

`SessionStore` is a host-provided transcript persistence interface. The Python bridge mirrors CLI transcript entries and can materialize stored history to temporary JSONL for resume, including subagent data when the store supports it. The CLI's local transcript and the external mirror have different failure boundaries: `MirrorErrorMessage` can report a dropped mirror batch without failing the running session, and a timed-out append might still land. This is not a transaction around external tool effects.

The fresh pull fixes store-backed `continue_conversation`: if the store has nothing usable to continue, the SDK starts fresh instead of accidentally continuing an unrelated local CLI session. It also binds CLI option values with `--flag=value` (apart from documented parser exceptions), and advances the bundled CLI. These are actual pull-introduced changes; task update parsing and session-store contracts already existed in the pre-update checkout.

Evidence: [Terminal updates](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L1680); [Session-store contract](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L1994); [Task parsing](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/message_parser.py#L268); [Fresh continuation rule](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L668); [Terminal regression coverage](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/tests/test_message_parser.py#L677); [Store resume coverage](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/tests/test_session_resume.py); [CLI argument/continuation coverage](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/tests/test_transport.py).

## Interoperability implications

- **Preserve representation differences.** A Markdown proposal, a todo snapshot, and a routing ledger carry different information; converting one to another requires application decisions.
- **Keep reporting separate from control.** A progress event or completed marker is not sufficient evidence to invoke the next external operation.
- **Map ownership explicitly.** Thread/turn, agent session, provider state, and workflow checkpoint are distinct scopes.
- **Normalize approval semantics deliberately.** An empty review list, a boolean review result, and a UI mode switch are not interchangeable wire contracts.
- **Define operation identity outside these planning formats.** If retry-safe side effects are required, the application needs operation IDs, deduplication, authoritative results, and explicit recovery rules.


The important boundary is the component, not the brand: proposal text and progress lists guide a model; delegation transports work and reports; explicit graphs and scripts control value flow; durable task engines recover recorded execution state. An approval means only what its specific transition authorizes. Persistence of a message, checklist, checkpoint or transcript does not independently prove completion of an external effect.
