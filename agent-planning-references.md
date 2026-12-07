# Agent planning references

Research scope: [planning means turning a request into actions using available tools and skills](agent-planning-contracts.md#what-planning-means-in-this-research). This index supports the existing component inventory. Its validation record does not establish complete coverage of the newly clarified research question.


## Table of contents

- [Repository snapshots](#repository-snapshots)
  - [Refresh delta versus prior omissions](#refresh-delta-versus-prior-omissions)
- [agent-framework — Magentic planning, replanning, ledgers and review](#agent-framework--magentic-planning-replanning-ledgers-and-review)
- [agent-framework — harness plan mode and todo execution](#agent-framework--harness-plan-mode-and-todo-execution)
- [agent-framework — planning examples and declarative workflows](#agent-framework--planning-examples-and-declarative-workflows)
- [codex — planning tool, prompts and collaboration modes](#codex--planning-tool-prompts-and-collaboration-modes)
- [codex — plan streaming, protocol and user interface](#codex--plan-streaming-protocol-and-user-interface)
- [pi — plan-mode extension, progress tracking and persistence](#pi--plan-mode-extension-progress-tracking-and-persistence)
- [pi — planner subagent and chained execution](#pi--planner-subagent-and-chained-execution)
- [deepseek-harness — plan mode, review and durable state](#deepseek-harness--plan-mode-review-and-durable-state)
- [deepseek-harness — todo tracking](#deepseek-harness--todo-tracking)
- [deepseek-harness — plan UI, SDK and integration tests](#deepseek-harness--plan-ui-sdk-and-integration-tests)
- [adk-python — planner strategies and agent integration](#adk-python--planner-strategies-and-agent-integration)
- [adk-python — planner guides and example](#adk-python--planner-guides-and-example)
- [adk-python — planning validation](#adk-python--planning-validation)
- [adk-python — official online documentation](#adk-python--official-online-documentation)
- [agent-framework — additional execution and recovery evidence](#agent-framework--additional-execution-and-recovery-evidence)
  - [agent-framework: Delegation, lifecycle and result delivery](#agent-framework-delegation-lifecycle-and-result-delivery)
  - [agent-framework: Planning, continuation and configuration](#agent-framework-planning-continuation-and-configuration)
  - [agent-framework: Protocol, storage and runtime boundaries](#agent-framework-protocol-storage-and-runtime-boundaries)
  - [agent-framework: Executable control, value passing and recovery](#agent-framework-executable-control-value-passing-and-recovery)
  - [agent-framework: Regression coverage](#agent-framework-regression-coverage)
- [adk-python — additional execution and recovery evidence](#adk-python--additional-execution-and-recovery-evidence)
  - [adk-python: Protocol, storage and runtime boundaries](#adk-python-protocol-storage-and-runtime-boundaries)
  - [adk-python: Executable control, value passing and recovery](#adk-python-executable-control-value-passing-and-recovery)
  - [adk-python: Regression coverage](#adk-python-regression-coverage)
- [codex — additional execution and recovery evidence](#codex--additional-execution-and-recovery-evidence)
  - [codex: Protocol, storage and runtime boundaries](#codex-protocol-storage-and-runtime-boundaries)
  - [codex: Delegation, lifecycle and result delivery](#codex-delegation-lifecycle-and-result-delivery)
  - [codex: Executable control, value passing and recovery](#codex-executable-control-value-passing-and-recovery)
- [pi — additional execution and recovery evidence](#pi--additional-execution-and-recovery-evidence)
  - [pi: Protocol, storage and runtime boundaries](#pi-protocol-storage-and-runtime-boundaries)
  - [pi: Regression coverage](#pi-regression-coverage)
  - [pi: Executable control, value passing and recovery](#pi-executable-control-value-passing-and-recovery)
- [deepseek-harness — additional execution and recovery evidence](#deepseek-harness--additional-execution-and-recovery-evidence)
  - [deepseek-harness: Protocol, storage and runtime boundaries](#deepseek-harness-protocol-storage-and-runtime-boundaries)
  - [deepseek-harness: Executable control, value passing and recovery](#deepseek-harness-executable-control-value-passing-and-recovery)
  - [deepseek-harness: Regression coverage](#deepseek-harness-regression-coverage)
  - [deepseek-harness: Delegation, lifecycle and result delivery](#deepseek-harness-delegation-lifecycle-and-result-delivery)
- [deepagents — additional execution and recovery evidence](#deepagents--additional-execution-and-recovery-evidence)
  - [deepagents: Executable control, value passing and recovery](#deepagents-executable-control-value-passing-and-recovery)
  - [deepagents: Delegation, lifecycle and result delivery](#deepagents-delegation-lifecycle-and-result-delivery)
  - [deepagents: Planning, continuation and configuration](#deepagents-planning-continuation-and-configuration)
  - [deepagents: Regression coverage](#deepagents-regression-coverage)
- [pydantic-ai — additional execution and recovery evidence](#pydantic-ai--additional-execution-and-recovery-evidence)
  - [pydantic-ai: Protocol, storage and runtime boundaries](#pydantic-ai-protocol-storage-and-runtime-boundaries)
  - [pydantic-ai: Executable control, value passing and recovery](#pydantic-ai-executable-control-value-passing-and-recovery)
  - [pydantic-ai: Planning, continuation and configuration](#pydantic-ai-planning-continuation-and-configuration)
  - [pydantic-ai: Delegation, lifecycle and result delivery](#pydantic-ai-delegation-lifecycle-and-result-delivery)
  - [pydantic-ai: Regression coverage](#pydantic-ai-regression-coverage)
- [claude-agent-sdk-python — additional execution and recovery evidence](#claude-agent-sdk-python--additional-execution-and-recovery-evidence)
  - [claude-agent-sdk-python: Protocol, storage and runtime boundaries](#claude-agent-sdk-python-protocol-storage-and-runtime-boundaries)
  - [claude-agent-sdk-python: Regression coverage](#claude-agent-sdk-python-regression-coverage)
- [Validation record](#validation-record)

## Repository snapshots

Inspection date: **2026-12-06 (Europe/Warsaw)**. Each independent checkout was clean before refresh; `git pull --ff-only` succeeded against its configured upstream. No reset, rebase or stash was used. Full commit IDs below identify the source snapshot, not release compatibility. “Not previously covered” means this research pack had no documented baseline for that repository.

| Repository / configured remote | Branch / upstream | Previous documentation revision | Pre-update HEAD | Final inspected HEAD | Inspection date |
|---|---|---|---|---|---|
| **agent-framework**<br>`https://github.com/microsoft/agent-framework.git` | `main` / `origin/main` | `ca65085e1025ecb12c03535a9aaa53bb4b422648` | `567e4d458b59b83ac9b19088a43a2853094c6df1` | `567e4d458b59b83ac9b19088a43a2853094c6df1` | 2026-12-06 |
| **adk-python**<br>`https://github.com/google/adk-python.git` | `main` / `origin/main` | `abd8f0f69bab8d5ee9b3e0e5a88d42b57e69b3d6` | `b454d287d4695307b3584bbc8361eb686f157241` | `b454d287d4695307b3584bbc8361eb686f157241` | 2026-12-06 |
| **codex**<br>`https://github.com/openai/codex.git` | `main` / `origin/main` | `a09812981de703f18f38015cd5d500ab373f616c` | `57a86aa4a619b4df16421777106c529f88d16776` | `0e02d02001f336d53cc018d1cf10644e579b641b` | 2026-12-06 |
| **pi**<br>`https://github.com/earendil-works/pi.git` | `main` / `origin/main` | `c9f4c7b9fcd0f3e6b5bbc35c7c9b6cda35580eb8` | `38884a82562f5dade0a86ba838e3c6c32c440462` | `105d49e20c246d5d04ffd3ab823a35e3fe00a9eb` | 2026-12-06 |
| **deepseek-harness**<br>`https://github.com/deepseek-ai/deepseek-harness.git` | `master` / `origin/master` | `ce7073d51254c26cd63b22a60835b8f948deb447` | `da0d9842537f4ce472691d53ad9467eaa5a0b0a8` | `da0d9842537f4ce472691d53ad9467eaa5a0b0a8` | 2026-12-06 |
| **deepagents**<br>`git@github.com:langchain-ai/deepagents.git` | `main` / `origin/main` | Not previously covered | `1a78691df5d639707fc94a9b0a51a9e425c69dc1` | `21e3f581fa0e09cf2dca0b6ca037bca7548293d7` | 2026-12-06 |
| **pydantic-ai**<br>`git@github.com:pydantic/pydantic-ai.git` | `main` / `origin/main` | Not previously covered | `d0b3744f22c91c47f545caf4dde8e96e3851365f` | `50da6c414b50ee49506772aa7bdb9bbfe19cdab4` | 2026-12-06 |
| **claude-agent-sdk-python**<br>`git@github.com:anthropics/claude-agent-sdk-python.git` | `main` / `origin/main` | Not previously covered | `6c1b03f920981a5e93efae884a31fadbfabb9418` | `6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981` | 2026-12-06 |

### Refresh delta versus prior omissions

| Repository | Introduced by this pull | Already present before this pull, but absent or inaccurate in the old pack |
|---|---|---|
| Agent Framework | No new commits | Python continuation/background agents and typed workflows; existing Magentic ledger/review semantics remain valid |
| Google ADK | No new commits | Executable workflow input/validation/retry/resume paths and unresolved AgentTool child rejection; planner hooks remain materially unchanged |
| Codex | 3 commits: on-demand agent-model lookup plus TUI rendering work | V3 reporting, configuration selection and suspension/recovery; proposal/checklist separation remains valid |
| Pi | 24 commits in Chord/P4/P2 plugin layout and documentation; inspected planning/subagent/Durable source scope unchanged by this pull | Full step text, broader completion recognition, subagent extraction/cancellation/truncation, and Pi Durable |
| DeepSeek Harness | No new commits | PTC registry path/output/state changes, named activation receipts, inbox wait, todo reminders and workflow programs |
| DeepAgents | 3 commits: dependency updates and unversioned-plugin update detection | Inline/async delegation, filtered state, checkpoint boundaries and profile-specific todos |
| Pydantic AI | 2 commits: packaging-label cleanup and Temporal registration of event/capability classes not imported in the sandbox | Planning, PlanMode, SubAgents, authored graphs and DynamicWorkflow |
| Claude Agent SDK Python | 9 commits: SDK/CLI releases, CLI argument binding, empty-store continuation fix, and test/example updates | Task lifecycle including terminal task-updated events and session-store API |

Pull deltas were checked separately from old-documentation-to-current changes. In particular, adding a previously omitted repository is not evidence that all its described features arrived in this pull.

## agent-framework — Magentic planning, replanning, ledgers and review

- [agent-framework/dotnet/samples/03-workflows/Orchestration/Magentic/Program.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/03-workflows/Orchestration/Magentic/Program.cs)
- [agent-framework/dotnet/samples/03-workflows/Orchestration/Magentic/README.md](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/03-workflows/Orchestration/Magentic/README.md)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticDefaultPrompts.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticDefaultPrompts.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticPlanReviewRequest.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticPlanReviewRequest.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticPlanReviewResponse.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticPlanReviewResponse.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticProgressLedger.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticProgressLedger.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticPromptOverrides.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticPromptOverrides.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticWorkflowBuilder.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/MagenticWorkflowBuilder.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/ChatMessageExtensions.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/ChatMessageExtensions.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/ExecutorAgentHarness.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/ExecutorAgentHarness.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticConstants.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticConstants.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticManager.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticManager.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticOrchestrator.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticOrchestrator.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticTaskContext.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/MagenticTaskContext.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/PromptTemplates.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/PromptTemplates.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/StreamingToolCallResultPairMatcher.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/Magentic/StreamingToolCallResultPairMatcher.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticManagerTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticManagerTests.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticOrchestrationTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticOrchestrationTests.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticOrchestratorTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticOrchestratorTests.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticProgressLedgerTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticProgressLedgerTests.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticWorkflowBuilderTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.Workflows.UnitTests/MagenticWorkflowBuilderTests.cs)
- [agent-framework/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_magentic.py)
- [agent-framework/python/packages/orchestrations/tests/test_magentic.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/tests/test_magentic.py)
- [agent-framework/python/samples/03-workflows/agents/magentic_workflow_as_agent.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/03-workflows/agents/magentic_workflow_as_agent.py)
- [agent-framework/python/samples/03-workflows/orchestrations/magentic.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/03-workflows/orchestrations/magentic.py)
- [agent-framework/python/samples/03-workflows/orchestrations/magentic_checkpoint.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/03-workflows/orchestrations/magentic_checkpoint.py)
- [agent-framework/python/samples/03-workflows/orchestrations/magentic_custom_prompts.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/03-workflows/orchestrations/magentic_custom_prompts.py)
- [agent-framework/python/samples/03-workflows/orchestrations/magentic_human_plan_review.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/03-workflows/orchestrations/magentic_human_plan_review.py)

## agent-framework — harness plan mode and todo execution

- [agent-framework/dotnet/samples/02-agents/Agents/Agent_Step23_TodoList/Program.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/02-agents/Agents/Agent_Step23_TodoList/Program.cs)
- [agent-framework/dotnet/samples/02-agents/Harness/Harness_Shared_Console/Observers/PlanningOutputObserver.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/02-agents/Harness/Harness_Shared_Console/Observers/PlanningOutputObserver.cs)
- [agent-framework/dotnet/samples/02-agents/Harness/Harness_Shared_Console/Observers/PlanningResponse.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/02-agents/Harness/Harness_Shared_Console/Observers/PlanningResponse.cs)
- [agent-framework/dotnet/samples/02-agents/Harness/Harness_Shared_Console/Observers/PlanningResponseType.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/02-agents/Harness/Harness_Shared_Console/Observers/PlanningResponseType.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/AgentMode/AgentModeProvider.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/AgentMode/AgentModeProvider.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/AgentMode/AgentModeProviderOptions.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/AgentMode/AgentModeProviderOptions.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/AgentMode/AgentModeState.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/AgentMode/AgentModeState.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Loop/TodoCompletionLoopEvaluator.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Loop/TodoCompletionLoopEvaluator.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Loop/TodoCompletionLoopEvaluatorOptions.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Loop/TodoCompletionLoopEvaluatorOptions.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoCompleteInput.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoCompleteInput.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoItem.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoItem.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoItemInput.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoItemInput.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoProvider.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoProvider.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoProviderOptions.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoProviderOptions.cs)
- [agent-framework/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoState.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/src/Microsoft.Agents.AI/Harness/Todo/TodoState.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.UnitTests/Harness/AgentMode/AgentModeProviderTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.UnitTests/Harness/AgentMode/AgentModeProviderTests.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.UnitTests/Harness/Loop/TodoCompletionLoopEvaluatorTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.UnitTests/Harness/Loop/TodoCompletionLoopEvaluatorTests.cs)
- [agent-framework/dotnet/tests/Microsoft.Agents.AI.UnitTests/Harness/Todo/TodoProviderTests.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/tests/Microsoft.Agents.AI.UnitTests/Harness/Todo/TodoProviderTests.cs)
- [agent-framework/python/packages/core/agent_framework/_harness/_mode.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_mode.py)
- [agent-framework/python/packages/core/agent_framework/_harness/_todo.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_todo.py)
- [agent-framework/python/packages/core/tests/core/test_harness_mode.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/tests/core/test_harness_mode.py)
- [agent-framework/python/packages/core/tests/core/test_harness_todo.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/tests/core/test_harness_todo.py)
- [agent-framework/python/samples/02-agents/context_providers/todo_provider.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/02-agents/context_providers/todo_provider.py)
- [agent-framework/python/samples/02-agents/harness/console/observers/planning_models.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/02-agents/harness/console/observers/planning_models.py)
- [agent-framework/python/samples/02-agents/harness/console/observers/planning_output.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/02-agents/harness/console/observers/planning_output.py)
- [agent-framework/python/samples/02-agents/middleware/agent_loop_middleware_todos.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/02-agents/middleware/agent_loop_middleware_todos.py)

## agent-framework — planning examples and declarative workflows

- [agent-framework/declarative-agents/workflow-samples/DeepResearch.yaml](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/declarative-agents/workflow-samples/DeepResearch.yaml)
- [agent-framework/dotnet/samples/02-agents/Agents/Agent_Step15_DeepResearch/Program.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/02-agents/Agents/Agent_Step15_DeepResearch/Program.cs)
- [agent-framework/dotnet/samples/03-workflows/Declarative/DeepResearch/Program.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/03-workflows/Declarative/DeepResearch/Program.cs)
- [agent-framework/dotnet/samples/05-end-to-end/AGUIClientServer/AGUIDojoServer/AgenticUI/AgenticPlanningTools.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/05-end-to-end/AGUIClientServer/AGUIDojoServer/AgenticUI/AgenticPlanningTools.cs)
- [agent-framework/dotnet/samples/05-end-to-end/AGUIClientServer/AGUIDojoServer/AgenticUI/Plan.cs](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/dotnet/samples/05-end-to-end/AGUIClientServer/AGUIDojoServer/AgenticUI/Plan.cs)
- [agent-framework/python/packages/ag-ui/agent_framework_ag_ui_examples/agents/task_planner_agent.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/ag-ui/agent_framework_ag_ui_examples/agents/task_planner_agent.py)
- [agent-framework/python/samples/03-workflows/declarative/deep_research/main.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/samples/03-workflows/declarative/deep_research/main.py)

## codex — planning tool, prompts and collaboration modes

- [codex/codex-rs/collaboration-mode-templates/src/lib.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/collaboration-mode-templates/src/lib.rs)
- [codex/codex-rs/collaboration-mode-templates/templates/default.md](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/collaboration-mode-templates/templates/default.md)
- [codex/codex-rs/collaboration-mode-templates/templates/plan.md](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/collaboration-mode-templates/templates/plan.md)
- [codex/codex-rs/core/src/context/world_state/collaboration_mode.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/context/world_state/collaboration_mode.rs)
- [codex/codex-rs/core/src/context/world_state/collaboration_mode_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/context/world_state/collaboration_mode_tests.rs)
- [codex/codex-rs/core/src/session/turn_input.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/turn_input.rs)
- [codex/codex-rs/core/src/tools/handlers/plan.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/plan.rs)
- [codex/codex-rs/core/src/tools/handlers/plan_spec.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/plan_spec.rs)
- [codex/codex-rs/core/src/tools/handlers/request_user_input.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/request_user_input.rs)
- [codex/codex-rs/core/src/tools/handlers/request_user_input_async.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/request_user_input_async.rs)
- [codex/codex-rs/core/src/tools/handlers/request_user_input_spec.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/request_user_input_spec.rs)
- [codex/codex-rs/core/src/tools/handlers/request_user_input_spec_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/request_user_input_spec_tests.rs)
- [codex/codex-rs/core/src/tools/handlers/request_user_input_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/request_user_input_tests.rs)
- [codex/codex-rs/core/src/tools/spec_plan.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/spec_plan.rs)
- [codex/codex-rs/core/src/tools/spec_plan_strict_third_party_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/spec_plan_strict_third_party_tests.rs)
- [codex/codex-rs/core/src/tools/spec_plan_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/spec_plan_tests.rs)
- [codex/codex-rs/core/tests/suite/collaboration_instructions.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/tests/suite/collaboration_instructions.rs)
- [codex/codex-rs/prompts/src/update_plan_instructions.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/prompts/src/update_plan_instructions.rs)
- [codex/codex-rs/prompts/src/update_plan_instructions_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/prompts/src/update_plan_instructions_tests.rs)
- [codex/codex-rs/protocol/src/plan_tool.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/protocol/src/plan_tool.rs)

## codex — plan streaming, protocol and user interface

- [codex/codex-rs/app-server/src/bespoke_event_handling.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/app-server/src/bespoke_event_handling.rs)
- [codex/codex-rs/app-server/tests/suite/v2/plan_item.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/app-server/tests/suite/v2/plan_item.rs)
- [codex/codex-rs/app-server-protocol/schema/typescript/v2/PlanDeltaNotification.ts](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/app-server-protocol/schema/typescript/v2/PlanDeltaNotification.ts)
- [codex/codex-rs/app-server-protocol/schema/typescript/v2/TurnPlanStep.ts](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/app-server-protocol/schema/typescript/v2/TurnPlanStep.ts)
- [codex/codex-rs/app-server-protocol/schema/typescript/v2/TurnPlanStepStatus.ts](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/app-server-protocol/schema/typescript/v2/TurnPlanStepStatus.ts)
- [codex/codex-rs/app-server-protocol/schema/typescript/v2/TurnPlanUpdatedNotification.ts](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/app-server-protocol/schema/typescript/v2/TurnPlanUpdatedNotification.ts)
- [codex/codex-rs/tui/src/chatwidget/notifications.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/chatwidget/notifications.rs)
- [codex/codex-rs/tui/src/chatwidget/plan_implementation.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/chatwidget/plan_implementation.rs)
- [codex/codex-rs/tui/src/chatwidget/slash_dispatch.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/chatwidget/slash_dispatch.rs)
- [codex/codex-rs/tui/src/chatwidget/tests/plan_mode.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/chatwidget/tests/plan_mode.rs)
- [codex/codex-rs/tui/src/history_cell/plans.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/history_cell/plans.rs)
- [codex/codex-rs/tui/src/history_cell/plans_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/tui/src/history_cell/plans_tests.rs)
- [codex/codex-rs/utils/stream-parser/src/assistant_text.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/utils/stream-parser/src/assistant_text.rs)
- [codex/codex-rs/utils/stream-parser/src/proposed_plan.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/utils/stream-parser/src/proposed_plan.rs)

## pi — plan-mode extension, progress tracking and persistence

- [pi/packages/coding-agent/docs/extensions.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/docs/extensions.md)
- [pi/packages/coding-agent/examples/extensions/plan-mode/README.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/plan-mode/README.md)
- [pi/packages/coding-agent/examples/extensions/plan-mode/index.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/plan-mode/index.ts)
- [pi/packages/coding-agent/examples/extensions/plan-mode/utils.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/plan-mode/utils.ts)
- [pi/packages/coding-agent/examples/extensions/todo.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/todo.ts)
- [pi/packages/coding-agent/test/plan-mode-extension.test.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/test/plan-mode-extension.test.ts)
- [pi/packages/coding-agent/test/plan-mode-utils.test.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/test/plan-mode-utils.test.ts)
- [pi/packages/durable/test/examples/26-plan-mode.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/test/examples/26-plan-mode.ts)

## pi — planner subagent and chained execution

- [pi/packages/coding-agent/examples/extensions/subagent/README.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/README.md)
- [pi/packages/coding-agent/examples/extensions/subagent/agents/planner.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/agents/planner.md)
- [pi/packages/coding-agent/examples/extensions/subagent/agents.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/agents.ts)
- [pi/packages/coding-agent/examples/extensions/subagent/index.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/index.ts)
- [pi/packages/coding-agent/examples/extensions/subagent/prompts/implement-and-review.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/prompts/implement-and-review.md)
- [pi/packages/coding-agent/examples/extensions/subagent/prompts/implement.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/prompts/implement.md)
- [pi/packages/coding-agent/examples/extensions/subagent/prompts/scout-and-plan.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/examples/extensions/subagent/prompts/scout-and-plan.md)

## deepseek-harness — plan mode, review and durable state

- [deepseek-harness/docs/persistence-catalog.md](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/persistence-catalog.md)
- [deepseek-harness/docs/subsystems/plan.md](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/subsystems/plan.md)
- [deepseek-harness/packages/bundle/base/cordis.patch.yml](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/bundle/base/cordis.patch.yml)
- [deepseek-harness/packages/bundle/web-app/presets/cordis.patch.yml](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/bundle/web-app/presets/cordis.patch.yml)
- [deepseek-harness/packages/bundle/web-app/presets/minimal.patch.yml](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/bundle/web-app/presets/minimal.patch.yml)
- [deepseek-harness/packages/bundle/web-app/presets/ptc.patch.yml](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/bundle/web-app/presets/ptc.patch.yml)
- [deepseek-harness/packages/bundle/web-app/presets/standard.patch.yml](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/bundle/web-app/presets/standard.patch.yml)
- [deepseek-harness/packages/core/session/src/known-event-types.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session/src/known-event-types.ts)
- [deepseek-harness/packages/plan/plan-mode/README.md](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/README.md)
- [deepseek-harness/packages/plan/plan-mode/src/client.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/src/client.ts)
- [deepseek-harness/packages/plan/plan-mode/src/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/src/index.ts)
- [deepseek-harness/packages/plan/plan-mode/src/types.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/src/types.ts)
- [deepseek-harness/packages/plan/plan-mode/tests/initialization.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/tests/initialization.spec.ts)
- [deepseek-harness/packages/plan/plan-mode/tests/integration.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/tests/integration.spec.ts)
- [deepseek-harness/packages/plan/plan-mode/tests/plan-mode.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/tests/plan-mode.spec.ts)
- [deepseek-harness/packages/plan/plan-mode/tests/projection.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/plan/plan-mode/tests/projection.spec.ts)

## deepseek-harness — todo tracking

- [deepseek-harness/packages/todo/tool-todo/README.md](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/README.md)
- [deepseek-harness/packages/todo/tool-todo/src/client.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/client.ts)
- [deepseek-harness/packages/todo/tool-todo/src/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/index.ts)
- [deepseek-harness/packages/todo/tool-todo/src/types.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/types.ts)
- [deepseek-harness/packages/todo/tool-todo/tests/integration.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/tests/integration.spec.ts)
- [deepseek-harness/packages/todo/tool-todo/tests/loader-composition.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/tests/loader-composition.spec.ts)
- [deepseek-harness/packages/todo/tool-todo/tests/projection.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/tests/projection.spec.ts)
- [deepseek-harness/packages/todo/tool-todo/tests/tool-todo.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/tests/tool-todo.spec.ts)

## deepseek-harness — plan UI, SDK and integration tests

- [deepseek-harness/apps/web/tests/plan-control-row.e2e.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/apps/web/tests/plan-control-row.e2e.ts)
- [deepseek-harness/apps/web/tests/plan-review.e2e.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/apps/web/tests/plan-review.e2e.ts)
- [deepseek-harness/packages/client/ui-plan/README.md](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/README.md)
- [deepseek-harness/packages/client/ui-plan/src/client/PlanCard.tsx](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/PlanCard.tsx)
- [deepseek-harness/packages/client/ui-plan/src/client/PlanModeControl.tsx](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/PlanModeControl.tsx)
- [deepseek-harness/packages/client/ui-plan/src/client/PlanPreview.tsx](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/PlanPreview.tsx)
- [deepseek-harness/packages/client/ui-plan/src/client/failure-line.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/failure-line.ts)
- [deepseek-harness/packages/client/ui-plan/src/client/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/index.ts)
- [deepseek-harness/packages/client/ui-plan/src/client/locales.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/locales.ts)
- [deepseek-harness/packages/client/ui-plan/src/client/plan-definition.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/plan-definition.ts)
- [deepseek-harness/packages/client/ui-plan/src/client/plan-resource.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/plan-resource.ts)
- [deepseek-harness/packages/client/ui-plan/src/client/plan.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/plan.ts)
- [deepseek-harness/packages/client/ui-plan/src/client/review-preview.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/review-preview.ts)
- [deepseek-harness/packages/client/ui-plan/src/client/review-store.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/src/client/review-store.ts)
- [deepseek-harness/packages/client/ui-plan/tests/browser-plugin.client.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/tests/browser-plugin.client.spec.ts)
- [deepseek-harness/packages/client/ui-plan/tests/plan-mode-control.client.spec.tsx](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/tests/plan-mode-control.client.spec.tsx)
- [deepseek-harness/packages/client/ui-plan/tests/plan-preview.client.spec.tsx](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/tests/plan-preview.client.spec.tsx)
- [deepseek-harness/packages/client/ui-plan/tests/plan-resource.client.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-plan/tests/plan-resource.client.spec.ts)
- [deepseek-harness/packages/client/ui-tool/src/client/tool/toolviews/plan-summary.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-tool/src/client/tool/toolviews/plan-summary.ts)
- [deepseek-harness/packages/client/ui-user-questions/src/client/PlanReviewPanel.tsx](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-user-questions/src/client/PlanReviewPanel.tsx)
- [deepseek-harness/packages/client/ui-user-questions/tests/plan-review-panel.client.spec.tsx](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/client/ui-user-questions/tests/plan-review-panel.client.spec.tsx)
- [deepseek-harness/packages/sdk/server/tests/plan-parity.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/sdk/server/tests/plan-parity.spec.ts)
- [deepseek-harness/python/sdk/examples/plan.py](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/python/sdk/examples/plan.py)
- [deepseek-harness/python/sdk/tests/test_plan_example.py](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/python/sdk/tests/test_plan_example.py)
- [deepseek-harness/python/sdk/tests/test_plan_input.py](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/python/sdk/tests/test_plan_input.py)
- [deepseek-harness/python/sdk/tests/test_plan_input_posix.py](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/python/sdk/tests/test_plan_input_posix.py)
- [deepseek-harness/python/sdk/tests/test_plan_runtime.py](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/python/sdk/tests/test_plan_runtime.py)

## adk-python — planner strategies and agent integration

- [adk-python/src/google/adk/planners/base_planner.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/base_planner.py)
- [adk-python/src/google/adk/planners/built_in_planner.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/built_in_planner.py)
- [adk-python/src/google/adk/planners/plan_re_act_planner.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/planners/plan_re_act_planner.py)
- [adk-python/src/google/adk/agents/llm_agent.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/agents/llm_agent.py)
- [adk-python/src/google/adk/flows/llm_flows/extensions/_planning.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/extensions/_planning.py)
- [adk-python/src/google/adk/flows/llm_flows/single_flow.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/single_flow.py)
- [adk-python/src/google/adk/flows/llm_flows/base_llm_flow.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/base_llm_flow.py)
- [adk-python/src/google/adk/flows/llm_flows/core/_function_call_postprocessor.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/core/_function_call_postprocessor.py)
- [adk-python/src/google/adk/flows/llm_flows/_nl_planning.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/_nl_planning.py)

## adk-python — planner guides and example

- [adk-python/docs/guides/planners/planner/index.md](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/docs/guides/planners/planner/index.md)
- [adk-python/docs/guides/agents/llm_agent/index.md](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/docs/guides/agents/llm_agent/index.md)
- [adk-python/docs/guides/README.md](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/docs/guides/README.md)
- [adk-python/contributing/samples/patterns/fields_planner/agent.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/contributing/samples/patterns/fields_planner/agent.py)
- [adk-python/contributing/samples/patterns/fields_planner/main.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/contributing/samples/patterns/fields_planner/main.py)

## adk-python — planning validation

- [adk-python/tests/unittests/planners/test_plan_re_act_planner.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/planners/test_plan_re_act_planner.py)
- [adk-python/tests/unittests/flows/llm_flows/extensions/test_planning.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/flows/llm_flows/extensions/test_planning.py)
- [adk-python/tests/unittests/flows/llm_flows/test_base_llm_flow.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/flows/llm_flows/test_base_llm_flow.py)
- [adk-python/tests/unittests/agents/test_llm_agent_fields.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/agents/test_llm_agent_fields.py)

## adk-python — official online documentation

- [Google ADK Python repository](https://github.com/google/adk-python)
- [Official planner developer guide](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/docs/guides/planners/planner/index.md)
- [Official ADK documentation: configure a planner](https://adk.dev/agents/llm-agents/#configure-a-planner)

## agent-framework — additional execution and recovery evidence

### agent-framework: Delegation, lifecycle and result delivery

- [agent-framework/python/packages/core/agent_framework/_harness/_background_agents.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_background_agents.py)

### agent-framework: Planning, continuation and configuration

- [agent-framework/python/packages/core/agent_framework/_harness/_loop.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_harness/_loop.py#L229)

### agent-framework: Protocol, storage and runtime boundaries

- [agent-framework/python/packages/core/agent_framework/_sessions.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_sessions.py#L1117)
- [agent-framework/python/packages/core/agent_framework/_tools.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_tools.py#L2361)
- [agent-framework/python/packages/orchestrations/agent_framework_orchestrations/_base_group_chat_orchestrator.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/orchestrations/agent_framework_orchestrations/_base_group_chat_orchestrator.py#L313)

### agent-framework: Executable control, value passing and recovery

- [agent-framework/python/packages/core/agent_framework/_workflows/_executor.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_executor.py#L131)
- [agent-framework/python/packages/core/agent_framework/_workflows/_runner.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_runner.py)
- [agent-framework/python/packages/core/agent_framework/_workflows/_validation.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_validation.py)
- [agent-framework/python/packages/core/agent_framework/_workflows/_workflow_context.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/agent_framework/_workflows/_workflow_context.py)

### agent-framework: Regression coverage

- [agent-framework/python/packages/core/tests/core/test_harness_background_agents.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/tests/core/test_harness_background_agents.py)
- [agent-framework/python/packages/core/tests/core/test_harness_loop.py](https://github.com/microsoft/agent-framework/blob/567e4d458b59b83ac9b19088a43a2853094c6df1/python/packages/core/tests/core/test_harness_loop.py)


## adk-python — additional execution and recovery evidence

### adk-python: Protocol, storage and runtime boundaries

- [adk-python/src/google/adk/flows/llm_flows/context/_contents.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/context/_contents.py#L144)
- [adk-python/src/google/adk/flows/llm_flows/tools/_caller.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/flows/llm_flows/tools/_caller.py#L334)
- [adk-python/src/google/adk/runners.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/runners.py#L1537)
- [adk-python/src/google/adk/sessions/in_memory_session_service.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/sessions/in_memory_session_service.py#L346)
- [adk-python/src/google/adk/tools/agent_tool.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/agent_tool.py#L500)
- [adk-python/src/google/adk/tools/function_tool.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/tools/function_tool.py#L404)

### adk-python: Executable control, value passing and recovery

- [adk-python/src/google/adk/workflow/_function_node.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_function_node.py#L670)
- [adk-python/src/google/adk/workflow/_node_runner.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_node_runner.py)
- [adk-python/src/google/adk/workflow/_workflow.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/_workflow.py#L168)
- [adk-python/src/google/adk/workflow/utils/_graph_validation.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/utils/_graph_validation.py)
- [adk-python/src/google/adk/workflow/utils/_replay_manager.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/src/google/adk/workflow/utils/_replay_manager.py)

### adk-python: Regression coverage

- [adk-python/tests/unittests/tools/test_agent_tool.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/tools/test_agent_tool.py)
- [adk-python/tests/unittests/workflow/test_function_node.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/workflow/test_function_node.py)
- [adk-python/tests/unittests/workflow/test_workflow.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/workflow/test_workflow.py)
- [adk-python/tests/unittests/workflow/utils/test_graph_validation.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/workflow/utils/test_graph_validation.py)
- [adk-python/tests/unittests/workflow/utils/test_replay_manager.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/workflow/utils/test_replay_manager.py)
- [adk-python/tests/unittests/workflow/utils/test_retry_utils.py](https://github.com/google/adk-python/blob/b454d287d4695307b3584bbc8361eb686f157241/tests/unittests/workflow/utils/test_retry_utils.py)


## codex — additional execution and recovery evidence

### codex: Protocol, storage and runtime boundaries

- [codex/codex-rs/code-mode-protocol/src/description.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/code-mode-protocol/src/description.rs#L31)
- [codex/codex-rs/core/src/config/mod.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/config/mod.rs#L1865)
- [codex/codex-rs/core/src/session/mod.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/mod.rs#L4357)
- [codex/codex-rs/core/src/session/turn.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session/turn.rs#L2209)
- [codex/codex-rs/core/src/session_prefix.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/session_prefix.rs#L20)
- [codex/codex-rs/core/src/stream_events_utils.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/stream_events_utils.rs#L365)
- [codex/codex-rs/core/src/tools/handlers/list_agent_models.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/list_agent_models.rs)
- [codex/codex-rs/protocol/src/models.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/protocol/src/models.rs#L925)

### codex: Delegation, lifecycle and result delivery

- [codex/codex-rs/core/src/agent/control/completion.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/completion.rs)
- [codex/codex-rs/core/src/agent/control/resume.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/resume.rs)
- [codex/codex-rs/core/src/agent/control/spawn.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control/spawn.rs#L116)
- [codex/codex-rs/core/src/agent/control_tests.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/agent/control_tests.rs)
- [codex/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L90)
- [codex/codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs#L143)

### codex: Executable control, value passing and recovery

- [codex/codex-rs/core/src/tools/code_mode/mod.rs](https://github.com/openai/codex/blob/0e02d02001f336d53cc018d1cf10644e579b641b/codex-rs/core/src/tools/code_mode/mod.rs#L449)


## pi — additional execution and recovery evidence

### pi: Protocol, storage and runtime boundaries

- [pi/packages/agent/src/agent-loop.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/agent/src/agent-loop.ts#L453)
- [pi/packages/coding-agent/src/core/agent-session.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/core/agent-session.ts#L1238)
- [pi/packages/coding-agent/src/core/session-manager.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/src/core/session-manager.ts#L1200)

### pi: Regression coverage

- [pi/packages/coding-agent/test/subagent-extension.test.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/coding-agent/test/subagent-extension.test.ts)
- [pi/packages/durable/test/examples/23-child-tasks.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/test/examples/23-child-tasks.ts)

### pi: Executable control, value passing and recovery

- [pi/packages/durable/README.md](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/README.md#L339)
- [pi/packages/durable/src/harness/task-graph.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/harness/task-graph.ts)
- [pi/packages/durable/src/harness/tool.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/harness/tool.ts)
- [pi/packages/durable/src/tasks.ts](https://github.com/earendil-works/pi/blob/105d49e20c246d5d04ffd3ab823a35e3fe00a9eb/packages/durable/src/tasks.ts)


## deepseek-harness — additional execution and recovery evidence

### deepseek-harness: Protocol, storage and runtime boundaries

- [deepseek-harness/packages/core/agent-loop/src/agent.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/agent-loop/src/agent.ts#L710)
- [deepseek-harness/packages/core/session-store/src/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session-store/src/index.ts#L208)
- [deepseek-harness/packages/core/session/src/session.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session/src/session.ts#L134)
- [deepseek-harness/packages/core/session/src/store.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session/src/store.ts#L75)
- [deepseek-harness/packages/core/session/src/types.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/session/src/types.ts#L349)
- [deepseek-harness/packages/core/tools/src/batch.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tools/src/batch.ts#L236)
- [deepseek-harness/packages/todo/tool-todo/src/reminder.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/todo/tool-todo/src/reminder.ts)

### deepseek-harness: Executable control, value passing and recovery

- [deepseek-harness/packages/core/tool-registry-ptc/README.md](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/README.md#L171)
- [deepseek-harness/packages/core/tool-registry-ptc/src/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/index.ts)
- [deepseek-harness/packages/workflow/tool-workflow/src/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/tool-workflow/src/index.ts)
- [deepseek-harness/packages/workflow/workflow-ptc/README.md](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/README.md#L51)
- [deepseek-harness/packages/workflow/workflow-ptc/src/host.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/src/host.ts)
- [deepseek-harness/packages/workflow/workflow-ptc/src/runtime.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/src/runtime.ts#L161)

### deepseek-harness: Regression coverage

- [deepseek-harness/packages/core/tool-registry-ptc/tests/ptc.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/tests/ptc.spec.ts)
- [deepseek-harness/packages/subagent/tool-subagent-control/tests/wait-agent.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent-control/tests/wait-agent.spec.ts)
- [deepseek-harness/packages/workflow/workflow-ptc/tests/host.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/tests/host.spec.ts)
- [deepseek-harness/packages/workflow/workflow-ptc/tests/workflow-ptc.spec.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/workflow/workflow-ptc/tests/workflow-ptc.spec.ts)

### deepseek-harness: Delegation, lifecycle and result delivery

- [deepseek-harness/packages/subagent/subagent/src/continuation-messages.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/continuation-messages.ts#L131)
- [deepseek-harness/packages/subagent/subagent/src/manager.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/manager.ts#L1323)
- [deepseek-harness/packages/subagent/tool-subagent-control/src/wait-agent.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent-control/src/wait-agent.ts)
- [deepseek-harness/packages/subagent/tool-subagent/src/index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent/src/index.ts#L358)


## deepagents — additional execution and recovery evidence

### deepagents: Executable control, value passing and recovery

- [deepagents/libs/deepagents/deepagents/graph.py](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/graph.py#L296)

### deepagents: Delegation, lifecycle and result delivery

- [deepagents/libs/deepagents/deepagents/middleware/async_subagents.py](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/async_subagents.py#L1598)
- [deepagents/libs/deepagents/deepagents/middleware/subagents.py](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/middleware/subagents.py#L841)

### deepagents: Planning, continuation and configuration

- [deepagents/libs/deepagents/deepagents/profiles/harness/_openai_codex.py](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/deepagents/profiles/harness/_openai_codex.py#L19)

### deepagents: Regression coverage

- [deepagents/libs/deepagents/tests/unit_tests/test_async_subagents.py](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/tests/unit_tests/test_async_subagents.py)
- [deepagents/libs/deepagents/tests/unit_tests/test_subagents.py](https://github.com/langchain-ai/deepagents/blob/21e3f581fa0e09cf2dca0b6ca037bca7548293d7/libs/deepagents/tests/unit_tests/test_subagents.py)


## pydantic-ai — additional execution and recovery evidence

### pydantic-ai: Protocol, storage and runtime boundaries

- [pydantic-ai/pydantic_ai_slim/pydantic_ai/_event_registry.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_ai_slim/pydantic_ai/_event_registry.py)

### pydantic-ai: Executable control, value passing and recovery

- [pydantic-ai/pydantic_graph/pydantic_graph/graph_builder.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/pydantic_graph/pydantic_graph/graph_builder.py#L160)
- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_capability.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_capability.py#L29)
- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_toolset.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_workflow/_toolset.py)

### pydantic-ai: Planning, continuation and configuration

- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/plan_mode/_capability.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/plan_mode/_capability.py#L119)
- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/planning/_capability.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/planning/_capability.py#L83)
- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/planning/_toolset.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/planning/_toolset.py#L207)
- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/planning/_types.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/planning/_types.py#L26)

### pydantic-ai: Delegation, lifecycle and result delivery

- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/README.md](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/README.md#L90)
- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/_capability.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/_capability.py#L135)
- [pydantic-ai/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/_toolset.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/src/pydantic_ai_harness/pydantic_ai_harness/sub_agents/_toolset.py)

### pydantic-ai: Regression coverage

- [pydantic-ai/tests/durable_exec/temporal/test_sandbox_unimported_classes.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/durable_exec/temporal/test_sandbox_unimported_classes.py)
- [pydantic-ai/tests/harness/dynamic_workflow/test_dynamic_workflow.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/dynamic_workflow/test_dynamic_workflow.py)
- [pydantic-ai/tests/harness/dynamic_workflow/test_temporal.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/dynamic_workflow/test_temporal.py)
- [pydantic-ai/tests/harness/plan_mode/test_plan_mode.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/plan_mode/test_plan_mode.py)
- [pydantic-ai/tests/harness/planning/test_planning.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/planning/test_planning.py)
- [pydantic-ai/tests/harness/sub_agents/test_subagents.py](https://github.com/pydantic/pydantic-ai/blob/50da6c414b50ee49506772aa7bdb9bbfe19cdab4/tests/harness/sub_agents/test_subagents.py)


## claude-agent-sdk-python — additional execution and recovery evidence

### claude-agent-sdk-python: Protocol, storage and runtime boundaries

- [claude-agent-sdk-python/src/claude_agent_sdk/_cli_version.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_cli_version.py#L3)
- [claude-agent-sdk-python/src/claude_agent_sdk/_internal/message_parser.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/message_parser.py#L268)
- [claude-agent-sdk-python/src/claude_agent_sdk/_internal/transport/subprocess_cli.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_internal/transport/subprocess_cli.py#L668)
- [claude-agent-sdk-python/src/claude_agent_sdk/_version.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/_version.py#L3)
- [claude-agent-sdk-python/src/claude_agent_sdk/types.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/src/claude_agent_sdk/types.py#L1680)

### claude-agent-sdk-python: Regression coverage

- [claude-agent-sdk-python/tests/test_message_parser.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/tests/test_message_parser.py)
- [claude-agent-sdk-python/tests/test_session_resume.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/tests/test_session_resume.py)
- [claude-agent-sdk-python/tests/test_transport.py](https://github.com/anthropics/claude-agent-sdk-python/blob/6a1d71ee3c28fb5d01bd4a8fe5e6fdcf41ba4981/tests/test_transport.py)

## Validation record

Final validation: **2026-12-07 (Europe/Warsaw)**; repository refresh and source snapshot capture began on 2026-12-06.

Source inspection covered completion parsing, acknowledgements versus results, direct workflow value passing, unresolved children, retry/resume, approval transitions and restart boundaries. Existing tests are indexed as evidence; their inclusion does not mean they were executed. Illustrative business examples were checked against API shapes and are not live-model transcripts.

**Executed checks:**

- Source/link audit: 487 commit-pinned source-link occurrences, 283 unique files; all files exist at their recorded commits, all cited line anchors are in bounds, and every implementation source cited in contracts/diagrams is in this index. Existing line anchors were relocated by matching source content; changed/moved locations were resolved separately, including the session interface/store split.
- Internal Markdown links, heading anchors, code fences and repository coverage pass. The pack contains no excluded project references, machine-specific source links or obsolete PTC executor paths.
- Mermaid CLI 12.2.0 parsed and rendered all 24 diagrams to SVG using headless Chrome. Control/data/state transitions were reviewed against the prose and cited source; local contact sheets were used for visual review.
- Pi's existing `packages/coding-agent/test/plan-mode-utils.test.ts`: **39 passed**, using Vitest 4.1.12 with a temporary copy of that test and its unchanged utility source. Covers parsing, full step text, completion variants, negative completion cases and command filtering.
- Claude SDK's existing `tests/test_message_parser.py`, `tests/test_transport.py`, and `tests/test_session_resume.py`: **553 passed**, using pytest with isolated dependencies and checkout source on `PYTHONPATH`. The repository fixture covers asyncio and Trio where applicable; transport/CLI behavior is mocked.

**Inspection only:** Other indexed tests were inspected, not executed. No live-model calls, live CLI sessions, production deployment checks, or full monorepo suites were run. Passing deterministic tests establishes the tested contracts, not model quality or external side-effect safety.

| Critical scenario | Evidence inspected | Execution scope |
|---|---|---|
| Completion recognition | Pi utility and extension tests; parsed step text and final-message fallback | Utility tests executed; extension integration inspected |
| Receipts versus results | Agent Framework background provider; Codex terminal controller; DeepSeek activation/inbox; DeepAgents async middleware; Claude task parser | Claude parser tests executed; other paths inspected |
| Workflow value passing | Agent Framework typed routing; ADK FunctionNode/Workflow; DeepSeek workflow runtime; Pydantic graph and DynamicWorkflow | Source and indexed regression tests inspected |
| Unresolved children | ADK AgentTool rejection; Pydantic deferred forwarding versus workflow restrictions; DeepAgents waiting status | Source and regression tests inspected |
| Retry/resume and restart | ADK workflow replay tests; Pi Durable tool replay; Codex child restoration; Pydantic Temporal tests; Claude session materialization | Claude resume/transport tests executed; others inspected |
| Approval transitions | Magentic review, DeepSeek pre-step mode commit, Pydantic PlanMode guard/deferred approval | Source and regression tests inspected |

Reproduction: run the named Pi utility suite with Vitest, and run `python -m pytest -q -o addopts='' -p no:cacheprovider` with the three named Claude test paths and its `src` directory on `PYTHONPATH`. Mermaid rendering uses `mmdc -i agent-planning-diagrams.md -o /tmp/rendered/diagrams.md -p /tmp/puppeteer.json` with an available local Chrome executable. Temporary test/render dependencies and outputs are outside the research pack and upstream checkouts.
