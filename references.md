# Agentic adaptive task execution: references and validation

This index supports the [execution analysis](execution-analysis.md) and [diagrams](execution-diagrams.md). Evidence was inspected on **7 December 2026** against local source snapshots. Commit-pinned links make the claims reproducible; they do not assert these are the latest remote commits.

## Contents

- [Repository snapshots](#repository-snapshots)
- [Evidence index](#evidence-index)
- [Validation](#validation)
- [Limits and follow-up evaluation](#limits-and-follow-up-evaluation)

## Repository snapshots

| Local repository | Branch | Inspected commit | Worktree at inspection |
|---|---|---|---|
| `agent-framework` | `main` | [567e4d458b59](https://github.com/microsoft/agent-framework/commit/567e4d458b59b83ac9b19088a43a2853094c6df1) | Clean |
| `adk-python` | `main` | [2fbd38dfb5bb](https://github.com/google/adk-python/commit/2fbd38dfb5bba53e8433bfbbe8724c317a086842) | Clean |
| `codex` | `main` | [0e02d02001f3](https://github.com/openai/codex/commit/0e02d02001f336d53cc018d1cf10644e579b641b) | Clean |
| `pi` | `main` | [105d49e20c24](https://github.com/earendil-works/pi/commit/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb) | Clean |
| `deepseek-harness` | `master` | [da0d9842537f](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8) | Clean |
| `deepagents` | `main` | [21e3f581fa0e](https://github.com/langchain-ai/deepagents/commit/21e3f581fa0e09cf2dca0b6ca037bca7548293d7) | Clean |
| `pydantic-ai` | `main` | [50da6c414b50](https://github.com/pydantic/pydantic-ai/commit/50da6c414b50ee49506772aa7bdb9bbfe19cdab4) | Clean |
| `claude-agent-sdk-python` | `main` | [6a1d71ee3c28](https://github.com/anthropics/claude-agent-sdk-python/commit/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981) | Clean |

The earlier pack was refreshed on 6 December. This rework inspects the current checkouts without another pull. ADK is now at `2fbd38dfb5bba53e8433bfbbe8724c317a086842`, rather than the earlier `b454d287d4695307b3584bbc8361eb686f157241`; the other seven recorded heads are unchanged. Expanded discovery coverage should not be described as newly introduced functionality merely because the previous review omitted it.

## Evidence index

Each entry identifies the behavior for which its source was used. Tests listed here are source evidence unless the validation section explicitly records execution. Links to the same module may point at different contracts.

### agent-framework

- [Skill context, load/read/run tools and approval defaults](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_skills.py#L2684) — `python/packages/core/agent_framework/_skills.py:2684`.
- [Skill loading and script dispatch](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_skills.py#L2942) — `python/packages/core/agent_framework/_skills.py:2942`.
- [Optional MCP listing, tool loading and unloading](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_mcp.py#L1866) — `python/packages/core/agent_framework/_mcp.py:1866`.
- [Function-call loop, feedback and budgets](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_tools.py#L6078) — `python/packages/core/agent_framework/_tools.py:6078`.
- [Agent instructions, tools and context-provider assembly](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_agents.py#L1) — `python/packages/core/agent_framework/_agents.py:1`.
- [Optional Magentic manager orchestration](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py#L1) — `python/packages/orchestrations/agent_framework_orchestrations/_magentic.py:1`.
- [Optional continuation policy](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_loop.py#L229) — `python/packages/core/agent_framework/_harness/_loop.py:229`.
- [Application workflow routing](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_runner.py#L1) — `python/packages/core/agent_framework/_workflows/_runner.py:1`.
- [Skill provider regression tests](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/tests/core/test_skills.py#L1) — `python/packages/core/tests/core/test_skills.py:1`.

### adk-python

- [Lazy and eager skill discovery](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/skill_toolset.py#L234) — `src/google/adk/tools/skill_toolset.py:234`.
- [Skill load result and activation](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/skill_toolset.py#L874) — `src/google/adk/tools/skill_toolset.py:874`.
- [Active skills expose supplied additional tools](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/skill_toolset.py#L2371) — `src/google/adk/tools/skill_toolset.py:2371`.
- [Optional skill lifetimes](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/skill_toolset.py#L128) — `src/google/adk/tools/skill_toolset.py:128`.
- [Context-dependent toolset resolution](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/agents/llm_agent.py#L898) — `src/google/adk/agents/llm_agent.py:898`.
- [MCP discovery, caching and contextual tool filtering](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/tools/mcp_tool/mcp_toolset.py#L503) — `src/google/adk/tools/mcp_tool/mcp_toolset.py:503`.
- [Model-event execution loop and final-response boundary](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/flows/llm_flows/base_llm_flow.py#L284) — `src/google/adk/flows/llm_flows/base_llm_flow.py:284`.
- [Tool preparation, parallel execution and response merging](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/flows/llm_flows/tools/_batch_executor.py#L225) — `src/google/adk/flows/llm_flows/tools/_batch_executor.py:225`.
- [Unknown-tool feedback and error callbacks](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/flows/llm_flows/tools/_error_handler.py#L82) — `src/google/adk/flows/llm_flows/tools/_error_handler.py:82`.
- [Application-authored workflow runtime](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/src/google/adk/workflow/_workflow.py#L168) — `src/google/adk/workflow/_workflow.py:168`.
- [Lazy/eager discovery regression tests](https://github.com/google/adk-python/blob/2fbd38dfb5bba53e8433bfbbe8724c317a086842/tests/unittests/tools/test_skill_toolset.py#L4682) — `tests/unittests/tools/test_skill_toolset.py:4682`.

### codex

- [Catalog rendering and explicit skill selection](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/ext/skills/src/extension.rs#L352) — `codex-rs/ext/skills/src/extension.rs:352`.
- [Skill metadata budgets and render policies](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/ext/skills/src/render.rs#L24) — `codex-rs/ext/skills/src/render.rs:24`.
- [Filesystem skill discovery](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/ext/skills/src/loader/discovery.rs#L1) — `codex-rs/ext/skills/src/loader/discovery.rs:1`.
- [Deferred-tool search and code-mode search output](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/tool_search.rs#L77) — `codex-rs/core/src/tools/handlers/tool_search.rs:77`.
- [Tool-call routing](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/router.rs#L1) — `codex-rs/core/src/tools/router.rs:1`.
- [Approval, sandbox selection and denial retry](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/orchestrator.rs#L1) — `codex-rs/core/src/tools/orchestrator.rs:1`.
- [Turn loop, pending input and follow-up decisions](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/turn.rs#L214) — `codex-rs/core/src/session/turn.rs:214`.
- [Tool dispatch requests and follow-up signaling](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/stream_events_utils.rs#L365) — `codex-rs/core/src/stream_events_utils.rs:365`.
- [Skill discovery regression tests](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/ext/skills/src/loader/discovery_tests.rs#L1) — `codex-rs/ext/skills/src/loader/discovery_tests.rs:1`.

### pi

- [Skill catalog and body-read instructions](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/core/skills.ts#L357) — `packages/coding-agent/src/core/skills.ts:357`.
- [Tools, project context and skill-reader availability](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/core/system-prompt.ts#L158) — `packages/coding-agent/src/core/system-prompt.ts:158`.
- [BM25 search and deferred-tool activation](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/extensions/tool-search/tool.ts#L1) — `packages/coding-agent/src/extensions/tool-search/tool.ts:1`.
- [MCP direct, deferred, codemode and hidden exposure](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/docs/mcp.md#L218) — `packages/coding-agent/docs/mcp.md:218`.
- [Code-mode discovery and executable tool composition](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/extensions/codemode/tool.ts#L123) — `packages/coding-agent/src/extensions/codemode/tool.ts:123`.
- [Model/tool loop, steering and continuation](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L172) — `packages/agent/src/agent-loop.ts:172`.
- [Argument validation, tool hooks and error outcomes](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L708) — `packages/agent/src/agent-loop.ts:708`.
- [Separate durable tool replay policy](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/harness/tool.ts#L1) — `packages/durable/src/harness/tool.ts:1`.
- [Search ranking and lexical-match limits](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/test/tool-search.test.ts#L1) — `packages/coding-agent/test/tool-search.test.ts:1`.

### deepseek-harness

- [Visible skill catalog, exact-name loading and invocation filters](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/src/index.ts#L89) — `packages/skill/tool-skill/src/index.ts:89`.
- [Layered skill providers and discovery/load validation](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/skill/src/index.ts#L1) — `packages/skill/skill/src/index.ts:1`.
- [Filesystem skill source](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/skill-filesystem/src/index.ts#L1) — `packages/skill/skill-filesystem/src/index.ts:1`.
- [Native root tool exposure](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-native/src/index.ts#L1) — `packages/core/tool-registry-native/src/index.ts:1`.
- [Program-only tool bindings and step-pinned declarations](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/index.ts#L1) — `packages/core/tool-registry-ptc/src/index.ts:1`.
- [Program execution and result projection](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/ptc.ts#L1) — `packages/core/tool-registry-ptc/src/ptc.ts:1`.
- [Tool argument admission, approvals and dispatch outcomes](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tools/src/pipeline.ts#L194) — `packages/core/tools/src/pipeline.ts:194`.
- [Turn, pre-step, retry and tool-result continuation](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/agent-loop/src/agent.ts#L317) — `packages/core/agent-loop/src/agent.ts:317`.
- [Tool scheduling and settled results](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tools/src/batch.ts#L54) — `packages/core/tools/src/batch.ts:54`.
- [Separate script-workflow service contract](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow/src/index.ts#L1) — `packages/workflow/workflow/src/index.ts:1`.

### deepagents

- [Skill reads and optional skill-tool disclosure](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/skills.py#L948) — `libs/deepagents/deepagents/middleware/skills.py:948`.
- [Model disclosure and gated-tool dispatch](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/skills.py#L1294) — `libs/deepagents/deepagents/middleware/skills.py:1294`.
- [Configured middleware stack and create_agent boundary](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/graph.py#L965) — `libs/deepagents/deepagents/graph.py:965`.
- [Inline delegated-agent tools](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/subagents.py#L1) — `libs/deepagents/deepagents/middleware/subagents.py:1`.
- [Remote asynchronous delegation](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/async_subagents.py#L1) — `libs/deepagents/deepagents/middleware/async_subagents.py:1`.
- [QuickJS task dispatch, programmatic calls and approval limits](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/partners/quickjs/langchain_quickjs/middleware.py#L125) — `libs/partners/quickjs/langchain_quickjs/middleware.py:125`.
- [QuickJS adapter to configured subagent task tool](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/partners/quickjs/langchain_quickjs/_subagent.py#L227) — `libs/partners/quickjs/langchain_quickjs/_subagent.py:227`.
- [Skill read, same-turn rejection and compaction withdrawal tests](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/tests/unit_tests/middleware/test_skill_tools.py#L66) — `libs/deepagents/tests/unit_tests/middleware/test_skill_tools.py:66`.

### pydantic-ai

- [Configured skill libraries and authority-aware loading](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/skills/_capability.py#L100) — `src/pydantic_ai_harness/pydantic_ai_harness/skills/_capability.py:100`.
- [Per-run trusted versus lower-authority skill offering](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/skills/_capability.py#L447) — `src/pydantic_ai_harness/pydantic_ai_harness/skills/_capability.py:447`.
- [Deferred capability catalog and loading](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/capabilities/_deferred_capability_loader.py#L67) — `pydantic_ai_slim/pydantic_ai/capabilities/_deferred_capability_loader.py:67`.
- [Provider-adaptive native or local tool search](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/capabilities/_tool_search.py#L35) — `pydantic_ai_slim/pydantic_ai/capabilities/_tool_search.py:35`.
- [Unavailable-tool feedback, validation and retry handling](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/tool_manager.py#L355) — `pydantic_ai_slim/pydantic_ai/tool_manager.py:355`.
- [CallToolsNode and final-output processing](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/_agent_graph.py#L5882) — `pydantic_ai_slim/pydantic_ai/_agent_graph.py:5882`.
- [Model-authored workflow execution and child results](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_toolset.py#L720) — `src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_toolset.py:720`.
- [Application graph runtime](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_graph/pydantic_graph/graph_builder.py#L160) — `pydantic_graph/pydantic_graph/graph_builder.py:160`.
- [Deferred-tool search and repeated-discovery regression tests](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/test_tool_search.py#L624) — `tests/test_tool_search.py:624`.

### claude-agent-sdk-python

- [Tools, permissions, MCP and execution options](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L2430) — `src/claude_agent_sdk/types.py:2430`.
- [Settings sources and exact skills option contract](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L2760) — `src/claude_agent_sdk/types.py:2760`.
- [Skill defaults and CLI argument serialization](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L525) — `src/claude_agent_sdk/_internal/transport/subprocess_cli.py:525`.
- [Permission, hook and SDK MCP control requests](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/query.py#L631) — `src/claude_agent_sdk/_internal/query.py:631`.
- [Observable assistant, tool and result messages](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/message_parser.py#L1) — `src/claude_agent_sdk/_internal/message_parser.py:1`.
- [Bundled CLI version](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_cli_version.py#L3) — `src/claude_agent_sdk/_cli_version.py:3`.
- [Skill configuration and argument regression tests](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/tests/test_transport.py#L648) — `tests/test_transport.py:648`.

## Validation

| Check | Result and scope |
|---|---|
| Eight-repository source review | Inspected catalog/load/exposure mechanisms, loop or integration boundary, dispatch and feedback paths for each repository. Optional mechanisms are identified as optional. |
| Existing regression evidence | Inspected relevant cases for skill discovery, tool search, activation/withdrawal and SDK configuration. This is not reported as executing those full suites. |
| Executed tests | Claude Python SDK `tests/test_transport.py -k 'skills or setting_sources or tools'`: **103 passed, 260 deselected**. Isolated pytest/AnyIO/MCP dependencies; no model/CLI session. |
| Pinned source paths and anchors | **243 source-link occurrences across 64 unique files** verified with `git show` at the recorded commits; every line anchor is in bounds and every cited file is indexed here. |
| Internal links and navigation | All relative file links and heading anchors resolve; Markdown fences and whitespace checks pass. |
| Mermaid diagrams | **9 diagrams** rendered successfully with Mermaid CLI 12.2.0 and headless Chrome, then visually inspected. The final diagrams distinguish nested program values from model-visible results and deferred suspension from immediate feedback. |
| Upstream worktrees | All eight remain clean at their recorded commits after the final check. No upstream implementation changes. |
| Live model or service runs | None. No claims about skill-choice accuracy, complete task success, latency or cost. |

The executed tests check option serialization and validation, including exact skill names, configuration combinations, settings sources and tool flags. They do not prove that the bundled CLI discovers a particular skill or that a model chooses it correctly.

Reproducible focused test command from the workspace parent, with the SDK import path configured:

```sh
PYTHONPATH=claude-agent-sdk-python/src uv run --no-project \
  --with pytest --with 'anyio[trio]' --with sniffio \
  --with 'mcp>=1.23.0,<3.0.0' --with jsonschema \
  python -m pytest -q -o addopts='' -p no:cacheprovider \
  claude-agent-sdk-python/tests/test_transport.py \
  -k 'skills or setting_sources or tools'
```

## Limits and follow-up evaluation

- **Observable behavior:** prompts/catalogs, schemas, source control flow, state and tool results are inspectable. Private model reasoning and optimality are not.
- **Runtime boundary:** Claude's internal loop is in its bundled CLI; DeepAgents delegates ordinary graph assembly/execution to LangChain/LangGraph. This review marks those boundaries rather than inferring every internal transition.
- **Configuration:** skill sources, registry modes, middleware, deferred tools, permissions and child agents are often optional. Repository support is not proof of default installation.
- **Errors versus recovery:** exposing an error enables correction; it does not prove a model successfully corrected it. Runtime retries and model-driven changes are separate.
- **Persistence:** transcript/checkpoint storage does not make an external side effect atomic or safe to replay.
- **Population:** these eight repositories are a chosen sample. The recurring architecture is not a market-share estimate.

A behavioral evaluation would give equivalent tasks and tools/skills to each configuration, record the initial exposed context and every discovery/action/result transition, inject comparable failures, and judge explicit success criteria. It would separately measure discovery precision, unnecessary calls, recovery, completion and cost.
