# Agentic adaptive task execution

**Agentic adaptive task execution** is how an agent system turns a user request into actions: it discovers available skills and tools, selects what to do, executes those actions, observes the results, and adjusts its approach until it produces an answer, needs input, or stops.

The central question is: **When given a complex request, how does the system figure out and carry out the work using the capabilities available to it?** An explicit written plan is optional. Plan mode, proposals and todo lists are supporting features, not the definition of this capability.

This pack reviews eight repository snapshots inspected on **7 December 2026**. It follows observable prompts, catalogs, schemas, dispatch, results and state transitions. It does not claim access to private model reasoning or measure task-success quality.

## Read the research

- [Execution analysis](execution-analysis.md): definition, comparison tables, the complete loop in each repository, and conclusions.
- [Execution diagrams](execution-diagrams.md): one common ownership diagram and eight repository-specific flows.
- [References and validation](references.md): exact commits, source index, test evidence and limits.
- [Research plan and completion record](plan.local.md): scope and acceptance checks.

## What the review establishes

The recurring architecture in the source-visible loops is **model-selected actions inside a runtime-controlled loop**. The model chooses calls and interprets results; the runtime determines the context and tool surface, dispatches admitted calls, returns feedback, and applies its configured execution controls. Claude's Python SDK exposes configuration and a control protocol, while its internal loop remains in the bundled CLI.

Progressive disclosure is a recurring design: a short skill or tool catalog leads to loading only the instructions or schemas needed next. The implementations differ materially: ordinary file reads, dedicated loaders, searchable deferred tools, and skill-triggered tool exposure all appear. Discovery, permission to execute, and successful completion are separate contracts.

Graphs and executable programs add explicit sequencing, branching and value passing. They are additional control mechanisms within these systems. It would be inaccurate to say that only graphs and code control execution: ordinary tool loops already enforce runtime rules. See the [ownership analysis](execution-analysis.md#who-controls-what) and [repository comparison](execution-analysis.md#comparison).

## Repositories reviewed

| Repository | Main surface reviewed |
|---|---|
| `agent-framework` | Python agent loop, SkillsProvider, optional manager and workflow orchestration |
| `adk-python` | LlmAgent flow, SkillToolset, toolsets and workflow runtime |
| `codex` | Rust skill extension, deferred tool search, dispatch and turn loop |
| `pi` | Coding-agent skills/tool exposure, agent-core loop, codemode and separate Durable runtime |
| `deepseek-harness` | Composable skill providers, native/PTC registries and agent loop |
| `deepagents` | SDK middleware, skill-tool disclosure, subagents and QuickJS partner package |
| `pydantic-ai` | Core agent loop/tool search, Harness skills and DynamicWorkflow |
| `claude-agent-sdk-python` | Python options, transport, permission/hooks/MCP protocol and runtime boundary |

The conclusions describe this sample and these configurations. They are not a market-share survey, a claim that every optional feature is enabled by default, or a ranking of which model executes tasks best.
