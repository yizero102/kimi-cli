# Kimi CLI – Detailed Design

## Overview
This document deep dives into the runtime composition of Kimi CLI, tracing classes, functions, and control flow back to their concrete implementations. It complements the high-level design by describing the logic paths, concurrency primitives, and extension hooks that underpin the agent experience.

## CLI and Process Bootstrap
- **Click Command** – `kimi` gathers command-line options, configures logging, and manages session lifecycle (`src/kimi_cli/cli.py:L26-L238`). It validates mutually exclusive flags (e.g., `--print` / `--ui`) and resolves MCP JSON documents (`src/kimi_cli/cli.py:L197-L205`).
- **Reload Loop** – The CLI wraps agent execution in a `while True` block so `/reload` commands can restart the configuration (`src/kimi_cli/cli.py:L206-L233`).
- **Entry Point** – `main()` is a thin wrapper for Click’s autoinvocation (`src/kimi_cli/cli.py:L236-L241`).

## Configuration, Metadata, and Persistence
- **Typed Config Models** – `LLMProvider`, `LLMModel`, `LoopControl`, and `Services` ensure structured configuration with validation (`src/kimi_cli/config.py:L11-L76`).
- **Loader/Saver** – `load_config()` and `save_config()` manage JSON persistence under `~/.kimi`, creating defaults when missing (`src/kimi_cli/config.py:L102-L138`). Invalid files raise `ConfigError` (`src/kimi_cli/config.py:L126-L131`).
- **Metadata Store** – Workspaces and sessions are tracked via `Metadata` and `WorkDirMeta` (`src/kimi_cli/metadata.py:L17-L39`). `new_session()` creates per-session JSONL history files (`src/kimi_cli/metadata.py:L67-L98`), while `continue_session()` rehydrates the latest session (`src/kimi_cli/metadata.py:L100-L119`).
- **History Context** – `Context` loads, appends, checkpoints, and rolls back conversation transcripts asynchronously (`src/kimi_cli/soul/context.py:L14-L147`). Checkpoints emit optional system markers (`src/kimi_cli/soul/context.py:L67-L78`), and `revert_to()` rotates files via `next_available_rotation()` (`src/kimi_cli/utils/path.py:L7-L23`).

## Agent Assembly and Tool Loading
- **LLM Resolution** – `kimi_run()` resolves the target model/provider pair, applies environment overrides, and instantiates the chat provider (`src/kimi_cli/__init__.py:L41-L93`, `src/kimi_cli/llm.py:L19-L77`).
- **Agent Globals** – `AgentGlobals.create()` snapshots builtin prompt arguments, DenwaRenji, and Approval state (`src/kimi_cli/soul/globals.py:L61-L92`).
- **Prompt Templating** – `_load_system_prompt()` reads and templates the agent prompt using builtin and spec arguments (`src/kimi_cli/soul/agent.py:L85-L96`).
- **Tool Dependency Injection** – `_load_tools()` inspects constructor signatures, injects dependencies, and collects invalid tool paths (`src/kimi_cli/soul/agent.py:L102-L139`). MCP tools are integrated asynchronously via `_load_mcp_tools()` (`src/kimi_cli/soul/agent.py:L142-L157`).
- **Custom Tools** – Example `Bash` tool enforces approval, streams subprocess output, and uses `ToolResultBuilder` for truncation (`src/kimi_cli/tools/bash/__init__.py:L14-L100`, `src/kimi_cli/tools/utils.py:L37-L125`).

## Soul Runtime
- **KimiSoul Construction** – Stores references to agent, globals, context, and loop control, while checking D-Mail requirements (`src/kimi_cli/soul/kimisoul.py:L40-L77`).
- **Run Entry** – `run()` ensures an LLM exists, checkpoints the baseline, and appends the user message (`src/kimi_cli/soul/kimisoul.py:L96-L107`).
- **Main Loop** – `_agent_loop()` controls steps, context compaction, approval streaming, and max-step enforcement (`src/kimi_cli/soul/kimisoul.py:L112-L158`). It listens for `BackToTheFuture` exceptions triggered by D-Mail rewinds (`src/kimi_cli/soul/kimisoul.py:L204-L227`).
- **LLM Step** – `_step()` wraps `kosong.step()` with Tenacity retries and handles tool results (`src/kimi_cli/soul/kimisoul.py:L159-L229`).
- **Context Growth** – `_grow_context()` appends model output and tool responses, updating token counts (`src/kimi_cli/soul/kimisoul.py:L230-L240`).
- **Compaction** – `compact_context()` reruns compaction under retry semantics and rewrites history (`src/kimi_cli/soul/kimisoul.py:L241-L266`).
- **Retry Policy Helpers** – `_is_retryable_error()` and `_retry_log()` categorize empty/backoff conditions (`src/kimi_cli/soul/kimisoul.py:L268-L287`).
- **BackToTheFuture** – Encapsulates checkpoint rewinds with injected messages (`src/kimi_cli/soul/kimisoul.py:L290-L299`).

## Approvals, D-Mail, and Wire Transport
- **Approval Queue** – `Approval.request()` enqueues approval requests bound to the current tool call, supports YOLO auto-approve, and caches per-session approvals (`src/kimi_cli/soul/approval.py:L8-L63`). Requests are consumed by `_pipe_approval_to_wire()` in the soul loop (`src/kimi_cli/soul/kimisoul.py:L118-L151`).
- **DenwaRenji (D-Mail)** – Maintains pending time-travel messages and validates checkpoints (`src/kimi_cli/soul/denwarenji.py:L14-L37`).
- **Wire** – `run_soul()` binds a `Wire` to soul/UI tasks, handles cancellation, and ensures graceful teardown (`src/kimi_cli/soul/__init__.py:L74-L156`, `src/kimi_cli/wire/__init__.py:L9-L70`). Wire message types include control flow, approvals, and tool streaming (`src/kimi_cli/wire/message.py:L13-L92`).

## User Interface Implementations
- **ShellApp** – Provides interactive REPL, meta-commands, shell passthrough, and asynchronous visualization (`src/kimi_cli/ui/shell/__init__.py:L22-L222`). It leverages `run_soul()` with the live visualization pipeline (`src/kimi_cli/ui/shell/__init__.py:L147-L189`).
- **PrintApp** – Supports batch commands, SIGINT cancellation, and stream-json visualization by tailing the context file (`src/kimi_cli/ui/print/__init__.py:L23-L162`).
- **ACPServer / ACPAgent** – Implements the Agent Client Protocol, streaming tool states and approvals to IDE clients (`src/kimi_cli/ui/acp/__init__.py:L66-L441`). `_ToolCallState` maintains incremental arguments (`src/kimi_cli/ui/acp/__init__.py:L28-L57`), while `_stream_events()` bridges wire messages to ACP notifications (`src/kimi_cli/ui/acp/__init__.py:L174-L203`).

## Error Handling, Logging, and Resilience
- **Logging** – Loguru logger is centralized with custom sink streams (`src/kimi_cli/utils/logging.py:L3-L18`). CLI installs a rotating file sink before sessions start (`src/kimi_cli/cli.py:L164-L169`).
- **Resilience** – Tenacity retry policies guard LLM steps and compaction (`src/kimi_cli/soul/kimisoul.py:L165-L287`). Tool approvals handle rejection gracefully using `ToolRejectedError` (`src/kimi_cli/tools/utils.py:L142-L150`).
- **Cancellation** – All UIs propagate SIGINT into `asyncio.Event` cancellation, raising `RunCancelled` as needed (`src/kimi_cli/ui/print/__init__.py:L47-L102`, `src/kimi_cli/ui/shell/__init__.py:L147-L191`).

## Extension Points
- **Agent Specs** – YAML specs can extend base agents; `_load_agent_spec()` merges overrides (`src/kimi_cli/agentspec.py:L69-L104`).
- **Tools** – Any module exposing `CallableTool` can be registered by name in the agent spec; dependencies must be type-hinted for injection (`src/kimi_cli/soul/agent.py:L120-L139`).
- **UI Modes** – Additional UIs can reuse `run_soul()` and wire semantics to visualize events differently (`src/kimi_cli/soul/__init__.py:L74-L156`).

## Detailed Traceability Matrix
| Design Element | Logic Description | Code Reference |
| --- | --- | --- |
| CLI bootstrap | Click command configuration, logging, reload loop | `src/kimi_cli/cli.py:L26-L238` |
| Session lifecycle | Create/restore sessions & history files | `src/kimi_cli/metadata.py:L67-L119` |
| Context management | Restore, checkpoint, revert, append, update tokens | `src/kimi_cli/soul/context.py:L27-L147` |
| Config validation | Model/provider schemas and file IO | `src/kimi_cli/config.py:L11-L139` |
| LLM creation | Env overrides and provider factory | `src/kimi_cli/llm.py:L19-L77` |
| Agent globals | Builtin args, approval, denwa renji setup | `src/kimi_cli/soul/globals.py:L61-L92` |
| Prompt templating | System prompt substitution | `src/kimi_cli/soul/agent.py:L85-L96` |
| Tool injection | Dependency inspection, loading, MCP support | `src/kimi_cli/soul/agent.py:L102-L157` |
| Soul run loop | Step orchestration, approvals, retries | `src/kimi_cli/soul/kimisoul.py:L112-L229` |
| Context compaction | Retryable compaction and checkpoint rewrite | `src/kimi_cli/soul/kimisoul.py:L241-L266` |
| Wire orchestration | Soul/UI task coordination and shutdown | `src/kimi_cli/soul/__init__.py:L74-L156` |
| Approval workflow | Async queue, per-session approvals | `src/kimi_cli/soul/approval.py:L8-L68` |
| D-Mail rewind | Validation and checkpoint rewind triggers | `src/kimi_cli/soul/kimisoul.py:L200-L227`, `src/kimi_cli/soul/denwarenji.py:L14-L37` |
| Shell UI | Prompt loop, meta commands, visualization | `src/kimi_cli/ui/shell/__init__.py:L22-L191` |
| Print UI | Batch execution and stream-json tailing | `src/kimi_cli/ui/print/__init__.py:L47-L162` |
| ACP integration | Streaming agent events over ACP | `src/kimi_cli/ui/acp/__init__.py:L66-L441` |
| Bash tool | Approval-gated subprocess streaming | `src/kimi_cli/tools/bash/__init__.py:L14-L100` |
| Tool result builder | Safe truncation of tool outputs | `src/kimi_cli/tools/utils.py:L37-L125` |
| Share directory | `~/.kimi` bootstrap | `src/kimi_cli/share.py:L4-L8` |
