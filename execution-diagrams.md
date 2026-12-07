# Agentic adaptive task execution: diagrams

These diagrams follow [the execution analysis](execution-analysis.md). “Model” labels decisions inferred from emitted requests; “runtime” labels implemented operations. Optional paths are identified explicitly. They describe contracts, not recorded live traces. All source links resolve to the [inspected commits](references.md#repository-snapshots).

## Contents

- [Common ownership](#common-ownership)
- [1. Agent Framework](#1-agent-framework)
- [2. Google ADK Python](#2-google-adk-python)
- [3. Codex](#3-codex)
- [4. Pi](#4-pi)
- [5. DeepSeek Harness](#5-deepseek-harness)
- [6. DeepAgents](#6-deepagents)
- [7. Pydantic AI](#7-pydantic-ai)
- [8. Claude Agent SDK Python](#8-claude-agent-sdk-python)

## Common ownership

```mermaid
flowchart TD
  U[User request and constraints] --> C[Runtime: assemble context and available capabilities]
  C --> M[Model: choose next action]
  M --> D[Discover or load capability]
  D --> C
  M --> T[Runtime: validate and admit tool or program call]
  T --> X[Runtime: execute admitted work]
  T --> F[Results, errors or denial feedback]
  X --> F
  F --> C
  M --> A[Candidate final answer or question]
  A --> G{Configured output and stop policy}
  G -->|continue or correction| C
  G -->|accept or suspend| E[Answer or wait for input]
  T --> L[Limit, cancellation or fatal error]
```

This synthesis distinguishes action selection from execution control. A textual plan is optional context; the runtime gates are implemented control. Exact policies differ by repository.

## 1. Agent Framework

```mermaid
flowchart TD
  P[Application: instructions, tools and optional SkillsProvider] --> C[Runtime: session context and skill metadata]
  C --> M[Model: function call or answer]
  M --> S[Optional load_skill, read_skill_resource or run_skill_script]
  S --> G[Runtime: configured approval and function dispatch]
  M --> D[Optional MCP listing and tool load or unload]
  D --> C
  M --> G
  G --> R[Tool result or supported error feedback]
  R --> C
  M --> F[Final response]
  F --> K{Optional continuation predicate}
  K -->|continue| C
  K -->|stop| E[Return to caller]
  G --> B[Budget or fatal failure handling]
  W[Optional application workflow] --> N[Runtime: route typed messages between executors]
```

Sources: [Skill context, load/read/run tools and approval defaults](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_skills.py#L2684); [Optional MCP listing, tool loading and unloading](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_mcp.py#L1866); [Function-call loop, feedback and budgets](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_tools.py#L6078); [Optional continuation policy](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_loop.py#L229); [Application workflow routing](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_runner.py#L1). The workflow path is separate from the ordinary call loop.

## 2. Google ADK Python

```mermaid
flowchart TD
  A[Application tools and optional SkillToolset] --> C[Runtime: build LLM request]
  C --> M[Model: choose action]
  M --> D[Lazy list_skills or registry search_skills]
  D --> C
  M --> S[load_skill]
  S --> I[Instructions plus active-skill state]
  I --> T[Runtime: resolve supplied additional tools]
  T --> C
  M --> X[Runtime: prepare and dispatch function calls]
  X --> R[Function-response events or handled errors]
  R --> C
  M --> F[Final-response event]
  F --> E[Return]
  Q[Optional eager catalog] --> C
  L[Optional skill lifecycle expiry or unload] --> T
```

Sources: [Lazy and eager skill discovery](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/skill_toolset.py#L234); [Active skills expose supplied additional tools](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/skill_toolset.py#L2371); [Optional skill lifetimes](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/skill_toolset.py#L128); [Model-event execution loop and final-response boundary](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/flows/llm_flows/base_llm_flow.py#L284); [Tool preparation, parallel execution and response merging](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/flows/llm_flows/tools/_batch_executor.py#L225). Registry search and script execution require their respective configuration.

## 3. Codex

```mermaid
flowchart TD
  A[Runtime: instructions, history and budgeted skill catalog] --> M[Model: select next action]
  U[Explicit skill mention] --> I[Runtime: select and inject skill]
  I --> A
  M --> S[Read skill or search deferred tools]
  S --> A
  M --> T[ToolRouter: route call]
  T --> G[Applicable approval and sandbox policy]
  G --> X[Execute handler or program]
  G --> R[Tool result, denial or retry outcome]
  X --> R
  R --> A
  P[Pending user or agent input] --> A
  M --> F[Candidate final response]
  F --> C{Runtime: follow-up or pending input?}
  C -->|yes| A
  C -->|no| E[End turn]
```

Sources: [Catalog rendering and explicit skill selection](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/ext/skills/src/extension.rs#L352); [Deferred-tool search and code-mode search output](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/tool_search.rs#L77); [Approval, sandbox selection and denial retry](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/orchestrator.rs#L1); [Turn loop, pending input and follow-up decisions](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/turn.rs#L214). Tool surfaces and continuation details depend on configuration.

## 4. Pi

```mermaid
flowchart TD
  C[Runtime: project context, active tools, skill metadata] --> M[Model: choose action]
  M --> S[Read skill file]
  S --> C
  M --> D[tool_search: rank and activate tools]
  D --> C
  M --> J[Optional codemode program]
  J --> Q[Search or describe tools; branch and call bindings]
  M --> T[Direct tool call]
  Q --> X[Runtime: validate, hooks and execution]
  T --> X
  X -->|direct call| R[Tool result or error]
  R --> C
  X -->|program call value| Q
  Q --> O[Program output or error]
  O --> C
  M --> F[No further tool calls]
  F --> K{Steering, follow-up or continuation?}
  K -->|yes| C
  K -->|no| E[End]
```

Sources: [Skill catalog and body-read instructions](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/core/skills.ts#L357); [BM25 search and deferred-tool activation](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/extensions/tool-search/tool.ts#L1); [Code-mode discovery and executable tool composition](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/extensions/codemode/tool.ts#L123); [Argument validation, tool hooks and error outcomes](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L708); [Model/tool loop, steering and continuation](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L172). Pi Durable is a separate runtime and is not depicted as a property of this loop.

## 5. DeepSeek Harness

```mermaid
flowchart TD
  P[Scoped skill providers and tool composition] --> C[Runtime: catalog and pre-step context]
  C --> M[Model: choose action]
  M --> S[skill: load exact eligible name]
  S --> C
  M --> N[Native root: direct calls]
  M --> J[PTC root: run_code]
  J --> B[Program branches and calls declared bindings]
  N --> X[Shared tool admission and execution pipeline]
  B --> X
  X -->|native call| R[Settled results and additional contexts]
  R --> C
  X -->|PTC call value| B
  B --> O[Explicit inspect output or program error]
  O --> C
  I[Inbox input or changed catalog] --> C
  M --> F[No call or concluded turn]
  F --> E[Return, wait or stop under runtime policy]
```

Sources: [Visible skill catalog, exact-name loading and invocation filters](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/src/index.ts#L89); [Native root tool exposure](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-native/src/index.ts#L1); [Program-only tool bindings and step-pinned declarations](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/index.ts#L1); [Program execution and result projection](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/ptc.ts#L1); [Turn, pre-step, retry and tool-result continuation](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/agent-loop/src/agent.ts#L317). Native and PTC paths depend on registry composition; bindings are not automatically direct tools.

## 6. DeepAgents

```mermaid
flowchart TD
  C[Runtime: create_agent middleware context] --> M[Model: choose action]
  M --> S[read_file of advertised skill]
  S --> D[SkillsMiddleware: disclose associated tools if configured]
  D --> C
  Z[Compaction drops qualifying read] --> V[Withdraw middleware-owned gated tools]
  V --> C
  M --> T[Ordinary tool or subagent task]
  T --> X[Graph and configured middleware dispatch]
  X --> R[Tool messages or interruption]
  R --> C
  M --> J[Optional QuickJS eval]
  J --> B[Program tool bridge or dynamic task dispatch]
  B --> O[Program result]
  O --> C
  M --> F[Final output under assembled agent policy]
```

Sources: [Configured middleware stack and create_agent boundary](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/graph.py#L965); [Model disclosure and gated-tool dispatch](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/skills.py#L1294); [Skill read, same-turn rejection and compaction withdrawal tests](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/tests/unit_tests/middleware/test_skill_tools.py#L66); [QuickJS task dispatch, programmatic calls and approval limits](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/partners/quickjs/langchain_quickjs/middleware.py#L125). The QuickJS bridge is a separate execution path: parent ToolNode/HITL controls do not apply per nested call. Ordinary loop scheduling is supplied by the LangChain/LangGraph dependency.

## 7. Pydantic AI

```mermaid
flowchart TD
  A[Configured skill libraries and prepared tools] --> C[Runtime: capability metadata and request]
  C --> M[Model: choose action]
  M --> S[Operator skill: load_capability]
  M --> L[Lower authority: list_skills and load_skill]
  S --> C
  L --> C
  M --> D[Native or local deferred-tool search]
  D --> C
  M --> T[ToolManager: availability, validation and execution]
  T --> R[Tool return or retry feedback]
  R --> C
  T --> H[Unresolved deferred request: suspend]
  H -->|external result on resume| C
  M --> W[Optional run_workflow Python program]
  W --> B[Validate and run registered child-agent calls]
  B --> C
  M --> F[Candidate final output]
  F --> V{Output accepted?}
  V -->|retry within budget| C
  V -->|yes| E[Return]
```

Sources: [Configured skill libraries and authority-aware loading](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/skills/_capability.py#L100); [Provider-adaptive native or local tool search](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/capabilities/_tool_search.py#L35); [Unavailable-tool feedback, validation and retry handling](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/tool_manager.py#L355); [CallToolsNode and final-output processing](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/_agent_graph.py#L5882); [Model-authored workflow execution and child results](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_toolset.py#L720). Deferred external work may suspend instead of immediately returning to the model; application graphs are a separate optional path.

## 8. Claude Agent SDK Python

```mermaid
flowchart TD
  A[Application: tools, skills, settings, MCP, permissions and limits] --> P[Python SDK: validate and serialize configuration]
  P --> C[Bundled CLI: owns discovery and adaptive model loop]
  C --> Q[Control request over protocol]
  Q --> G[Python: permission callback or hook]
  Q --> T[Python: SDK MCP handler]
  G --> C
  T --> C
  C --> R[Assistant, tool, task and result messages]
  R --> O[Python parser and application consumer]
  U[Further user input or control update] --> C
```

Sources: [Settings sources and exact skills option contract](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L2760); [Skill defaults and CLI argument serialization](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L525); [Permission, hook and SDK MCP control requests](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/query.py#L631); [Observable assistant, tool and result messages](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/message_parser.py#L1). The CLI box is deliberately opaque: Python source does not establish its internal skill ranking or next-action algorithm. Already-permitted calls need not invoke the permission callback.
