# Agent planning capability by repository

Research scope: [planning means turning a request into actions using available tools and skills](agent-planning-contracts.md#what-planning-means-in-this-research). These diagrams document selected components; they do not yet trace capability discovery and approach selection end to end for each harness.


## Table of contents

- [agent-framework](#agent-framework)
  - [Magentic orchestration](#magentic-orchestration)
  - [Separate single-agent harness capability](#separate-single-agent-harness-capability)
  - [Background delegation](#background-delegation)
  - [Explicit workflows](#explicit-workflows)
- [codex](#codex)
  - [V2 and V3 delegation](#v2-and-v3-delegation)
  - [Code-mode value passing](#code-mode-value-passing)
- [pi](#pi)
  - [Plan-mode extension](#plan-mode-extension)
  - [Subagent workflow](#subagent-workflow)
  - [Pi Durable](#pi-durable)
- [deepseek-harness](#deepseek-harness)
  - [Plan mode and review](#plan-mode-and-review)
  - [Todo tracking](#todo-tracking)
  - [Asynchronous delegation and inbox waiting](#asynchronous-delegation-and-inbox-waiting)
  - [PTC value flow and retained memory](#ptc-value-flow-and-retained-memory)
  - [Separate workflow program](#separate-workflow-program)
- [adk-python — Google Agent Development Kit (Python)](#adk-python--google-agent-development-kit-python)
  - [AgentTool versus inline delegation](#agenttool-versus-inline-delegation)
  - [Executable workflows](#executable-workflows)
- [deepagents](#deepagents)
  - [Inline and asynchronous delegation](#inline-and-asynchronous-delegation)
  - [Profile-specific todos](#profile-specific-todos)
- [pydantic-ai](#pydantic-ai)
  - [Planning and PlanMode](#planning-and-planmode)
  - [SubAgents delegation](#subagents-delegation)
  - [Application graph versus DynamicWorkflow](#application-graph-versus-dynamicworkflow)
- [claude-agent-sdk-python](#claude-agent-sdk-python)
  - [Python contracts and CLI-owned execution](#python-contracts-and-cli-owned-execution)

## agent-framework

### Magentic orchestration

```mermaid
flowchart TD
    U[Task and participant descriptions] --> M[Manager LLM: gather facts and create plan]
    M --> T[Task ledger: facts and plan]
    T --> H{Optional human plan review}
    H -->|Approve or review disabled| P[Manager LLM: structured progress ledger]
    H -->|Feedback| M
    P --> D{Orchestrator decision}
    D -->|Task satisfied| F[Synthesize final answer]
    D -->|Continue| W[Select participant and send instruction]
    W --> R[Participant result and updated conversation]
    R --> P
    D -->|Stall or loop triggers reset| N[Update facts and replan; reset participant state]
    N --> T
    D -->|Configured limits reached| X[Stop coordination and finalize]
    T -.-> C[Optional workflow checkpoints]
    P -.-> C
    C -.->|Restore| P
```

- The manager builds a **task ledger** containing facts and a plan; each coordination round produces a **progress ledger** with completion, looping, progress, next-speaker, and instruction fields.
- The orchestrator interprets that ledger and delegates to a selected participant. It can reset participant state and request a revised plan when work stalls.
- Human review and workflow checkpointing are optional. Review details differ between Python and .NET; this diagram summarizes their shared architecture.
- Limits are configurable. In the inspected Python implementation, the default stall threshold is 3, while round and reset limits default to unlimited (`None`).

### Separate single-agent harness capability

```mermaid
flowchart LR
    A[Application or mode tools] --> S[Session mode: plan or execute]
    S --> P[AgentModeProvider injects mode instructions]
    P --> L[Agent model and tools]
    L --> T[TodoProvider: add, complete, remove, query]
    T --> D[Todo store and session context]
    D --> L
    D -.-> E[Optional Python loop or .NET evaluator]
    E -.->|Unfinished work| L
```

- The harness offers mode instructions and todo tools independently of Magentic. Its mode provider does not itself build a multi-agent plan or enforce a read-only sandbox.
- Todo items have identities and explicit completion operations. The .NET completion evaluator and Python `AgentLoopMiddleware` with `todos_remaining` can request further work while tasks remain unfinished; limits can stop continuation without task success.

**Design patterns**

- **Supervisor–worker:** a manager chooses the next participant and its task.
- **Plan–execute–monitor–replan:** progress feedback changes the plan and subsequent delegation.
- **Shared working memory:** task and progress ledgers make coordination state explicit.
- **Human-in-the-loop and checkpoint recovery:** optional review and resumable workflow state.
- **Composable context providers:** single-agent mode and todo capabilities are independently supplied.

**Sources**

- [Python Magentic manager, orchestrator, builder and checkpoints](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py)
- [.NET Magentic orchestration and review](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticOrchestrator.cs)
- [Python mode provider](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_mode.py)
- [Python todo provider](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_todo.py)
- [.NET todo completion evaluator](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Loop/TodoCompletionLoopEvaluator.cs)

### Background delegation

```mermaid
flowchart LR
    P[Parent model] --> S[Runtime starts asyncio child task]
    S --> A[Receipt and task metadata]
    A --> P
    S --> C[Child model and tools in separate session]
    C --> R[Runtime records result text or failure]
    P --> W[Wait and get-results tools]
    R --> W
    W --> P
    A -.-> D[Persisted session metadata if configured]
    D -.->|No matching live execution after restore| L[Lost status]
```

Metadata persistence does not restore process-local child tasks or sessions. The parent chooses the next delegation.

### Explicit workflows

```mermaid
flowchart LR
    APP[Application defines typed handlers and edges] --> V[Runtime validates graph]
    V --> A[Lookup executor]
    A -->|Typed message carrying product ID| B[Sales executor]
    B --> O[Workflow output event]
    A -.-> CP[Optional persisted workflow checkpoint]
    B -.-> CP
    CP -.->|Restore workflow state| V
    A -.-> H[Optional request-response approval]
    H -.-> A
```

Edges and handler types control dispatch; Magentic plan prose is not compiled into this graph. Checkpoint restore resumes workflow state through the runtime, without proving external effect replay is safe.

Evidence: [Background provider](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_background_agents.py); [Workflow validation](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_validation.py); [Workflow runtime](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_runner.py).

## codex

```mermaid
flowchart TD
    U[User selects Plan mode] --> C[Collaboration mode and planning instructions]
    C --> E[Explore repository and clarify requirements]
    E --> Q[request_user_input when decisions are needed]
    Q --> E
    E --> B[Model emits proposed_plan block]
    B --> V[Stream parser and client plan presentation]
    V --> H{TUI implementation choice}
    H -->|Stay or refine| E
    H -->|Implement| D[Default mode: execute the work]
    H -->|Clear context and implement| N[Fresh thread with plan as handoff]
    N --> D
    D --> K[Model calls update_plan with step statuses]
    K --> G[Handler parses payload and emits PlanUpdate]
    G --> UI[Protocol notifications and progress UI]
    C -.-> Z[update_plan calls rejected in Plan mode]
```

- **Plan mode and `update_plan` are separate capabilities.** Plan mode produces a reviewed implementation proposal; `update_plan` reports a checklist during execution and is explicitly rejected in Plan mode.
- The planning prompt directs exploration, clarification, and a decision-complete `<proposed_plan>` block. The stream parser and clients treat that block as a distinct presentation artifact.
- The TUI can continue planning, switch to Default mode and implement, or hand the plan to a fresh thread for implementation.
- Checklist entries use `pending`, `in_progress`, and `completed`. The handler emits an event; it does not schedule or execute those steps. The single-active-step rule appears in the tool description, not an explicit check in this handler.
- Non-mutation behavior in Plan mode is expressed in the planning instructions. The inspected plan handler supplies the specific checklist rejection, not a general tool sandbox.

**Design patterns**

- **Explicit collaboration state:** mode selects instructions and permitted control-tool behavior.
- **Plan-as-artifact handoff:** the proposed plan can become the input to a fresh execution context.
- **Human-in-the-loop transition:** the TUI exposes planning-to-implementation choices.
- **Event-driven presentation:** checklist updates flow through protocol events to clients.
- **Separation of proposal and progress:** planning dialogue and execution tracking have different representations.

**Sources**

- [Plan-mode instructions](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/collaboration-mode-templates/templates/plan.md)
- [Checklist handler](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/plan.rs)
- [Checklist schema and description](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/plan_spec.rs)
- [Proposed-plan parser](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/utils/stream-parser/src/proposed_plan.rs)
- [TUI implementation and fresh-context choices](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/chatwidget/plan_implementation.rs)

### V2 and V3 delegation

```mermaid
flowchart TD
    P[Parent model] --> S[Runtime spawn and immediate receipt]
    S --> C[Child model and tools]
    C --> T{Terminal outcome and selected version}
    T -->|V2 success or error| Q[Runtime queues result or error to parent]
    T -->|V3 success| A[Runtime completed activity only]
    C -->|V3 explicit send_message or post| Q
    T -->|V3 error| Q
    Q --> P
    P --> W[Wait for mailbox readiness]
    W --> P
    S -.-> R[Persisted child identity and rollout]
    R -.->|Lazy restore on message| C
```

V3 success requires explicit reporting. Configuration/model metadata select the version; a wait wakeup is not an answer payload. Graceful suspension and cold restoration do not promise exactly-once delivery.

### Code-mode value passing

```mermaid
flowchart LR
    M[Model authors program] --> JS[Runtime executes JavaScript]
    JS --> A[Bound lookup tool]
    A -->|Canonical result object| V[Program variable]
    V -->|Direct product_id field| B[Bound sales tool]
    B --> T[Explicit text output]
    T --> M
```

Tool policies still apply. Neither a proposal nor `update_plan` performs this argument binding.

Evidence: [Version-specific completion](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/completion.rs); [Version selection](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/config/mod.rs#L1865); [Program return bindings](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/code_mode/mod.rs#L449).

## pi

### Plan-mode extension

```mermaid
flowchart TD
    U[User toggles plan mode] --> P[Inject planning context; disable edit and write]
    P --> B[Bash calls checked against command patterns]
    B --> L[Agent explores and writes numbered Plan section]
    L --> T[Extract steps into todo items]
    T --> H{Interactive user choice}
    H -->|Refine or stay| L
    H -->|Execute| E[Restore prior tools; send execution follow-up]
    E --> D[Model reports step or whole-plan completion]
    D --> W[Mark steps complete and update widget]
    W --> F{All steps complete?}
    F -->|No| E2[Continue agent execution]
    E2 --> D
    F -->|Yes| X[Clear execution state]
    T -.-> S[Append custom session state]
    W -.-> S
    S -.->|Resume and rescan completion markers| W
```

### Subagent workflow

```mermaid
flowchart LR
    SC[Scout child process] --> X[Runtime extracts assistant text]
    X -->|Code substitutes previous| PL[Planner child process]
    PL --> Y[Runtime extracts plan text]
    Y -->|Optional chain element| WK[Worker child process]
    Y --> O[Bounded tool result to parent model]
    WK --> O
    SC -.->|Failure or abort| F[Runtime stops chain]
    PL -.->|Failure or abort| F
    WK -.->|Failure or abort| F
```

- Planning is provided here through **example extensions and workflows**, rather than a mandatory planning stage in the core agent loop.
- The plan-mode extension hooks tool calls, context creation, turn completion, agent completion, and session startup. It parses the last numbered `Plan:` section into a lightweight task list, retaining full cleaned step text; display truncation is separate.
- Choosing execution restores the previous tool set. Completion is inferred from model-authored bracket markers, `Done: n`, adjacent step-completion phrases, or whole-plan phrases on `agent_end`, not independently verified tool outcomes; the diagram's continuation is ordinary agent execution, not a per-step scheduler.
- Custom session entries persist mode and tasks. Resume also scans assistant messages after the latest execution marker to recover completed steps.
- Built-in `edit` and `write` are disabled and Bash is filtered by regex patterns. Other active tools remain available, so this is not a complete isolation boundary.
- The separate subagent example passes scout output to a planner using `{previous}`; an implementation chain additionally passes the plan to a worker. It is not automatically connected to the plan-mode extension.

**Design patterns**

- **Plugin and lifecycle hooks:** planning behavior is layered onto the agent through extension events.
- **Finite-state workflow:** planning, execution, and completion change tools, context, and UI.
- **Text-to-state adapter:** plan sections and completion markers become structured progress.
- **Session snapshots and replay:** saved state plus transcript scanning restore progress.
- **Role-specialized pipeline:** scout, planner, and worker exchange explicit output artifacts.

**Sources**

- [Plan-mode extension](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/plan-mode/index.ts)
- [Plan parsing, completion markers and command filtering](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/plan-mode/utils.ts)
- [Planner role and tools](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/agents/planner.md)
- [Scout-to-planner workflow](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/prompts/scout-and-plan.md)
- [Scout-to-planner-to-worker workflow](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/prompts/implement.md)

### Pi Durable

```mermaid
flowchart TD
    I[Input submission] --> C[Runtime atomic commit]
    C --> S[(Persisted task checkpoints and transcript)]
    S --> G[Harness schedules generation or application task]
    G --> T[Owned tool or child tasks]
    T --> D{Task outcome}
    D -->|Wait or sleep| S
    D -->|Completed result| C2[Commit result and next task state]
    C2 --> S
    S -.->|Restart and replay policy| G
    S --> V[watchTaskGraph observes committed live tasks]
    T -.->|Uncommitted effect on crash| E[Application idempotency required]
```

The graph view has no scheduling edge back to the runtime. Unsafe interrupted tools return an interrupted result; only replay-safe tools may rerun.

Evidence: [Task state machine](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/tasks.ts); [Graph observer](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/harness/task-graph.ts); [Tool replay](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/harness/tool.ts).

## deepseek-harness

### Plan mode and review

```mermaid
flowchart TD
    U[User command or planMode service] --> S{Open turn?}
    S -->|No| L[Append plan/mode event]
    S -->|Yes| P[Hold pending mode selection]
    P --> A[Next accepted pre-step]
    A --> L
    L --> V[Fold session log into plan projection]
    V --> G[Inject deployment-defined plan:policy guidance]
    V --> UI[Client active and pending state]
    G --> M[Agent explores and prepares Markdown plan]
    M --> X[exit_plan_mode tool]
    X --> R{User review}
    R -->|Keep planning with feedback| M
    R -->|Approve| OFF[Queue inactive state for next accepted pre-step]
    OFF --> A
    R -->|Dismiss| END[End turn; remain in plan mode]
    V -.-> REC[Recover committed state on resume or fork]
```

### Todo tracking

```mermaid
flowchart LR
    TW[Agent calls todo_write with entire list] --> VAL[Validate items and configured parallelism]
    VAL --> LOG[Append todo/write snapshot]
    LOG --> PROJ[Todos projection for context and UI]
    PROJ -.->|Optional stale reminder| M[Model decides whether to update]
    M --> TW
    PROJ -->|Next turn start| N[Runtime clears active projection]
```

- Plan mode is an optional plugin owning a service, prompt section, command, and exit tool. The agent loop does not require this plugin.
- A committed `plan/mode` event is the durable state. Idle changes append immediately; changes during an open turn wait for an accepted pre-step. An in-memory selection that has not been committed is not equivalent to durable state.
- `exit_plan_mode` presents the submitted Markdown for review. Approval queues exit for the next step; feedback continues planning; dismissing ends the turn without leaving Plan mode. `/plan off` also permits a direct user-controlled exit.
- Plan mode supplies **soft guidance**: tools remain callable. Sandbox and approval policies enforce restrictions separately.
- The independent `todo_write` tool replaces the entire session-owned task list. It validates entries and optionally allows multiple `in_progress` items; it neither dispatches tasks nor creates a shared cross-agent plan.

**Design patterns**

- **Event sourcing with projections:** committed log events reconstruct mode and todo views.
- **Step-boundary state transitions:** accepted pre-steps apply pending changes consistently with request construction.
- **Human-in-the-loop review:** an explicit tool mediates approval, revision, and dismissal.
- **Composable plugins and policy separation:** planning guidance, todo state, sandboxing, and approvals have separate owners.
- **Single-writer aggregate:** each agent session owns a whole-list todo snapshot.

**Sources**

- [Plan-mode implementation](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/src/index.ts)
- [Plan projection types](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/src/types.ts)
- [Plan-mode design and limitations](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/README.md)
- [Todo implementation](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/index.ts)
- [Todo ownership, validation and persistence](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/README.md)

### Asynchronous delegation and inbox waiting

```mermaid
flowchart TD
    P[Parent model] --> S[Runtime starts activation]
    S --> A[Immediate kind activation and name receipt]
    A --> P
    S --> C[Child model and tools]
    C --> R[Runtime settlement or child message]
    R --> I[Parent next-step inbox]
    P --> W[wait_agent observes unread inbox or timeout]
    I --> W
    W --> B[Readiness boolean, not answer]
    B --> P
    I -->|Next model step| P
```

### PTC value flow and retained memory

```mermaid
flowchart LR
    M[Model submits run_code] --> R[PTC runtime]
    R --> A[Canonical bound tool result]
    A --> V[Program variable]
    V -->|Direct value| B[Next bound tool]
    B --> I[Explicit inspect output]
    I --> M
    V -.->|Configured persistent live runtime| K[Retained in-memory state]
    R --> L[Session program and result records]
    K -.->|Restart or reset| X[Variables lost; effects remain]
```

### Separate workflow program

```mermaid
flowchart TD
    M[Model supplies script, metadata and args] --> V[Runtime validates and starts workflow]
    V --> A[Script awaits agent prompt]
    A --> C[Managed child model and tools]
    C -->|Success| R[Text or structured value]
    C -->|Ordinary failure| N[Null value]
    R --> S[Script branches or passes value to another child]
    N --> S
    S --> F[Final JSON value to caller or background job]
    S -->|Another child| A
    V -.-> L[Persisted run and member observations]
    V -.->|Cancel or infrastructure error| E[Abort script and clean up children]
    L -.-> X[No workflow-script resumption]
```

Workflow return values and PTC `inspect` output have different contracts. Observational session records do not preserve a live workflow program counter.

Evidence: [Activation receipt](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent/src/index.ts#L358); [Inbox wait](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent-control/src/wait-agent.ts); [PTC state limits](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/README.md#L171); [Workflow value and failure handling](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/src/runtime.ts#L161).

## adk-python — Google Agent Development Kit (Python)

Inspected official `google/adk-python`, branch `main`; see the [snapshot table](agent-planning-references.md#repository-snapshots) for the full commit. This section covers the Python SDK's planner capability, not the separate ADK language implementations.

```mermaid
flowchart TD
    A[LlmAgent configured with optional planner] --> R[Planning request processor]
    R --> S{Planner strategy}
    S -->|BuiltInPlanner| B[Apply model-native ThinkingConfig]
    S -->|PlanReActPlanner| P[Append planning and replanning instructions]
    S -->|Custom BasePlanner| C[Build custom planning instruction]
    P --> H[Clear thought flags in replayed request parts]
    C --> H
    B --> M[Model request]
    H --> M
    M --> O{Response processing}
    O -->|BuiltInPlanner default| U[Keep native response parts]
    O -->|PlanReActPlanner| T[Parse tags; label thoughts; retain first function-call group]
    O -->|Custom planner| V[Custom response transformation]
    U --> D{Function calls?}
    T --> D
    V --> D
    V -.-> E[Emit state-delta event if custom planner changes state]
    D -->|Yes| F[ADK flow dispatches tools]
    F --> G[Tool results enter conversation]
    G --> R
    D -->|No| Z[Final answer or normal flow completion]
```

- `LlmAgent.planner` selects an optional strategy. The request and response processors integrate it into the existing model/tool loop.
- **BuiltInPlanner** sets `ThinkingConfig` on the model request, overriding the same setting in the agent's generation configuration. Its default response hook does nothing; the model must support the supplied thinking configuration.
- **PlanReActPlanner** prompts for a numbered plan, actions, observations, and revision after unsuccessful execution. Replanning is model-directed through `/*REPLANNING*/`; there is no dedicated stall counter or deterministic replanning controller in this planner.
- Its response processor strips planning tags, marks planning/reasoning text with `thought=True`, separates the final answer, and retains the first function-call group, including adjacent parallel calls. ADK's normal tool flow executes those calls.
- The non-native request path clears thought flags in historical request parts rather than deleting their text. This makes earlier planning text available to the next model call; clients decide how to display thought-labeled response content.
- A custom `BasePlanner` implements instruction construction and response processing. Its writable callback context can record session-state changes, which the flow emits as an event.
- These planners do not supply a standalone task ledger, approval screen, read-only mode, or task scheduler. Those behaviors require additional application or workflow components.

**Design patterns**

- **Strategy:** `BasePlanner` provides interchangeable native, prompt-based, and custom implementations.
- **Request/response middleware:** planning processors surround model calls within the standard flow.
- **Plan–ReAct:** the model interleaves a plan, tool actions, observations, and optional revision.
- **Adapter:** `BuiltInPlanner` maps the planner configuration to model-native thinking settings.
- **Tagged-output parsing:** the response processor separates planning metadata, function calls, and user-facing answers.

**Sources**

- [Planner interface](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/base_planner.py)
- [Model-native thinking adapter](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/built_in_planner.py)
- [Plan-ReAct instructions and response parsing](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/plan_re_act_planner.py)
- [Request/response integration and state events](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/extensions/_planning.py)
- [Processor registration and ordering](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/single_flow.py)
- [Planner integration tests](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/flows/llm_flows/extensions/test_planning.py)
- [Response-parsing tests](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/planners/test_plan_re_act_planner.py)

**Official documentation**

- [Google's planner developer guide](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/docs/guides/planners/planner/index.md) — planner hooks, built-in strategies, configuration, and customization.
- [ADK documentation: configure a planner](https://adk.dev/agents/llm-agents/#configure-a-planner) — how to attach a planner to an LLM agent.

### AgentTool versus inline delegation

```mermaid
flowchart TD
    P[Parent model] --> D{Configured delegation}
    D -->|AgentTool| N[Runtime creates disposable nested session]
    N --> C[Child model and tools]
    C -->|Resolved| R[Output and state delta to parent]
    R --> P
    C -->|Unresolved long-running calls| E[Runtime returns non-resumable child error]
    D -->|Inline single_turn child| I[Child runs in parent session]
    I --> H[Pause for approval or input when needed]
    H --> S[(Configured parent session persistence)]
    S -->|Supported resume| I
    I --> R
```

### Executable workflows

```mermaid
flowchart TD
    A[Application graph, schemas and retry policy] --> V[Runtime validates graph]
    V --> N[Eligible function, tool or agent node]
    N --> O[Output and node state]
    O --> P[Runtime maps downstream input and routes]
    P --> N
    O --> F[Terminal workflow output]
    N -->|Retryable failure within budget| N
    N -.-> H[Human input or approval pause]
    O -.-> S[(Configured persisted session events)]
    H -.-> S
    S -.->|Rehydrate and resume| N
```

Structural checks and supported annotation coercion do not prove termination or retry-safe external effects.

Evidence: [Unresolved AgentTool calls](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/agent_tool.py#L500); [Workflow lifecycle](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_workflow.py#L168); [Input validation](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_function_node.py#L670).

## deepagents

### Inline and asynchronous delegation

```mermaid
flowchart TD
    P[Parent model] --> D{Configured delegation tool}
    D -->|Inline task| I[Child graph with filtered shared state]
    I --> R[Runtime extracts structured JSON or non-empty AI text]
    R --> U[Command updates allowed state and ToolMessage]
    U --> P
    I -.-> CP[(Parent graph checkpointer if configured)]
    D -->|start_async_task| A[Server starts child thread and run]
    A --> ACK[Receipt to parent]
    ACK --> P
    A --> RS[(Remote server owns child checkpoints)]
    A --> E{Remote status}
    E -->|Success or error| N[Notification or check_async_task result]
    E -->|Waiting| H[Human approval or input required]
    H --> A
    N --> P
```

The remote contract can preserve content blocks; inline structured output is JSON in a ToolMessage. Their checkpoint owners differ.

### Profile-specific todos

```mermaid
flowchart LR
    C[Application and selected harness profile] --> D{Todo middleware selected?}
    D -->|Yes| T[Model writes todo state]
    T --> S[Agent graph progress state]
    S -.-> P[(Optional configured checkpointer)]
    D -->|No| A[Agent graph without todo tool]
```

Todos report progress; neither branch schedules task dependencies.

Evidence: [Inline result](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/subagents.py#L841); [Remote lifecycle](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/async_subagents.py#L1598); [Optional todo profile](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/profiles/harness/_openai_codex.py#L19).

## pydantic-ai

### Planning and PlanMode

```mermaid
flowchart TD
    M[Model] --> T[Planning tools validate updates]
    T --> S[PlanStore: IDs, status and dependencies]
    S --> R[Reminder and capability events]
    R --> M
    S --> D[Completed or cancelled prerequisite unblocks dependent]
    D --> M
    M --> G{Optional PlanMode guard}
    G -->|Recognized write or writable delegate| X[Deny while active]
    G -->|exit_plan_mode| H[Deferred human approval]
    H -->|Decline with feedback| M
    H -->|Approve| A[Runtime records approval or calls state callback]
    A --> E[Continue under normal permission policy]
    S -.-> DB[(Configured persistent store)]
```

Unblocked means status eligibility, not dependency output success. Custom tool effects are not automatically classified by the guard.

### SubAgents delegation

```mermaid
flowchart TD
    P[Parent model] --> T[delegate_task runtime]
    T --> C[Child model and tools]
    C -->|Resolved output| R[Tool result to parent]
    R --> P
    T -.->|Optional TaskControl background| B[Receipt now; task report later]
    B --> P
    C -->|Unresolved child interaction| D{Configured supported handling?}
    D -->|Forward deferred calls| S[Server-owned single-use deferred state]
    S --> H[Caller supplies all requested answers]
    H --> C
    D -->|Unsupported mode| E[Error instead of success]
```

Forwarded deferred calls cannot be combined with task control or durable execution; durable task control has separate engine restrictions.

### Application graph versus DynamicWorkflow

```mermaid
flowchart TD
    APP[Application authors pydantic_graph] --> G[Runtime follows typed steps, routes and joins]
    G --> V[Direct node values and terminal output]
    M[Model authors run_workflow Python] --> CK[Static catalog signature validation]
    CK --> S[Monty script executes awaits and branches]
    S --> C[Registered child agents]
    C -->|Resolved JSON-like values| S
    C -->|Unresolved approval or pending response| ER[RuntimeError in script]
    ER -->|Caught| S
    ER -->|Uncaught| RE[Model repair within retry budget]
    RE --> M
    S --> O[Last expression and optional print envelope]
    O --> M
    S -.-> CP[(Optional durable-engine progress and results)]
    CP -.->|Engine-specific recovery| S
```

Call/token/script limits constrain different resources. Graphs, todo stores and durable-engine checkpoints have separate owners; recovered execution still needs safe external effects.

Evidence: [Dependency status](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/planning/_toolset.py#L207); [Approval guard](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/plan_mode/_capability.py#L119); [Delegation](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/_toolset.py); [Authored graph](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_graph/pydantic_graph/graph_builder.py#L160); [Model-authored workflow](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_toolset.py).

## claude-agent-sdk-python

### Python contracts and CLI-owned execution

```mermaid
flowchart TD
    H[Host supplies options, agents and prompt] --> P[Python serializes CLI arguments and protocol]
    P --> C[Bundled or selected CLI owns agent runtime]
    C --> M[Assistant, tool and final result messages]
    M --> PAR[Python message parser]
    C --> T[Task lifecycle events]
    T --> PAR
    PAR --> OBS[Host tracks tasks and results]
    T --> D{Terminal form}
    D --> N[TaskNotificationMessage]
    D --> U[TaskUpdatedMessage with terminal patch status]
    N --> END[Host clears active task]
    U --> END
    C --> L[(CLI local transcript)]
    L -.-> B[Python session-store mirror]
    B -.-> S[(Host external store)]
    S -.-> R[Materialize history for resume]
    R -.-> C
    B -.->|Append failure| E[MirrorError; session may continue]
```

SDK 0.2.190 records bundled CLI 2.1.337; an overridden CLI may differ. Plan permission options do not expose internal planner implementation. Empty store-backed continuation starts fresh. A terminal task update need not include a result payload or a separate notification.

Evidence: [Terminal task contract](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L1680); [Parser](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/message_parser.py#L268); [Continuation boundary](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L668).
