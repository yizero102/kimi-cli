# Kimi CLI – Detailed Design

## Repository layout

```
src/kimi_cli/
├── agents/            # Built-in agent specifications and prompts
├── agentspec.py       # YAML spec loader, extension resolver, dependency injector
├── cli.py             # Click entrypoint and process bootstrap
├── config.py          # Persistent configuration models and helpers
├── llm.py             # Provider augmentation and client construction
├── metadata.py        # Session registry and history file management
├── soul/              # Core runtime (KimiSoul, context, approvals, toolset)
├── tools/             # Built-in CallableTool implementations + MCP bridge
├── ui/                # Shell, print, and ACP user interfaces
├── utils/             # Logging, message helpers, filesystem utilities
└── wire/              # Internal event bus shared between soul and UI
```

The documentation below follows the boot-to-teardown lifecycle of a typical run and
highlights extension points that tailor the agent to specific workflows.

## Boot sequence

1. **Command parsing (`cli.py`)**
   - Click-based options capture verbosity, debug logging, agent spec, model override,
     working directory, session continuation, command/query, MCP configs, UI mode, and
     auto-approval (`--yolo`).
   - Verbosity controls console echoing; debug mode sets a lower logging threshold.
   - A rotating log sink is registered under `~/.kimi/logs/kimi.log`.

2. **Session preparation (`metadata.py`)**
   - Working directory is normalized to an absolute path.
   - `continue_session` resumes the last session from metadata; otherwise `new_session`
     creates a UUID-based history file in `~/.kimi/sessions/<hash>/` and records the latest
     session ID.
   - The session history is stored as JSONL to allow streaming appends and incremental
     restore.

3. **Configuration loading (`config.py`)**
   - `load_config` reads `~/.kimi/config.json` or materializes a default file when absent.
   - `Config` aggregates models, providers, loop controls, and service endpoints with
     Pydantic validation.
   - CLI-selected models override defaults; otherwise the configured default model is used.

4. **LLM client assembly (`llm.py`)**
   - Provider secrets may be overridden by environment variables (e.g. `KIMI_API_KEY`).
   - Supported providers include Kimi, OpenAI legacy, and a chaos simulator. They all conform
     to `kosong`'s `ChatProvider` interface.
   - The constructed `LLM` pairs the provider with its `max_context_size`. For print mode the
     client is created without streaming to produce deterministic JSON output.

5. **Agent globals (`soul/globals.py`)**
   - `AgentGlobals.create` snapshots builtin system prompt arguments: current timestamp,
     working directory path, directory listing, and optional `AGENTS.md` contents.
   - A fresh `DenwaRenji` (time-travel mailbox) and `Approval` controller are created and
     threaded through dependency injection.

6. **Agent loading (`soul/agent.py`)**
   - The selected agent YAML is parsed and recursively resolved if it `extend`s another spec.
   - System prompt files are templated with builtin variables plus spec-provided arguments.
   - Tool definitions (`module:Class` strings) are instantiated through `_load_tools`, which
     injects dependencies (config, globals, approval, session). Tools may be excluded via the
     spec.
   - `load_agent_with_mcp` optionally fetches MCP tool manifests through `fastmcp` and wraps
     them in `MCPTool` adapters.

7. **UI surface selection (`__init__.py`)**
   - `KimiSoul` is created with the loaded agent, globals, session context, and loop control.
   - Based on `ui` the runtime chooses:
     - `ShellApp` – prompt-toolkit console with approvals, meta commands, live visualization.
     - `PrintApp` – line- or JSON-streaming renderer for automation.
     - `ACPServer` – Agent Client Protocol bridge for editor integrations.
   - For shell mode, the OS working directory is switched to the requested workspace and
     restored on exit.

## Configuration and persistence

### Config (`config.py`)
- `Config` holds provider definitions (`LLMProvider`), models (`LLMModel`), loop control
  thresholds (`LoopControl`), and downstream services (`Services`).
- Secrets are stored as `SecretStr` and only serialized into JSON when explicitly saved.
- Users edit `~/.kimi/config.json`; helper commands can reload it without restarting `kimi`.

### Metadata (`metadata.py`)
- `Metadata` tracks work directories and their last session IDs. The path is hashed to
  produce deterministic subdirectories under `~/.kimi/sessions/`.
- Session history files are JSONL containers that interleave messages, checkpoint markers,
  and token usage records.

### Context storage (`soul/context.py`)
- The `Context` class restores history on startup, enforces append-only semantics, and offers
  checkpoint management:
  - `checkpoint` writes `_checkpoint` records and (optionally) synthetic system messages.
  - `revert_to` rotates the backing file (using `utils.path.next_available_rotation`) and
    truncates history to a previous checkpoint.
  - `update_token_count` records `_usage` entries to track input token consumption.
- `Context.history` prioritizes in-memory access for rapid iteration while maintaining a file
  record for resilience.

## Agent specification pipeline

### YAML schema (`agentspec.py`)
- `AgentSpec` declares `name`, `system_prompt_path`, `system_prompt_args`, `tools`, and
  optional `exclude_tools` & `subagents`.
- `extend` allows reuse of base agents (including the built-in `default`). Overrides merge
  system prompt args and replace tool lists.

### System prompt templating
- `_load_system_prompt` substitutes builtin args (timestamp, working directory) and
  spec-provided arguments using `string.Template`. Prompts live alongside the agent spec.

### Tool dependency injection
- `_load_tools` imports classes dynamically, examines their `__init__` signature, and
  injects dependencies in positional order until keyword-only parameters appear.
- `CustomToolset` extends `kosong.tooling.SimpleToolset` and tracks the current tool call via a
  `ContextVar` so tools can request approvals or wire access.

### Subagents and Task tool
- When the `Task` tool is listed, it loads subagent specs from `agent_spec.subagents` and runs
  them in isolated contexts. Subagent history files are rotated derivatives of the parent
  history to avoid collisions.
- `Task` streams approval requests and other control messages back to the parent wire so the
  primary UI stays authoritative.

### MCP integration
- `load_agent_with_mcp` accepts JSON configs via CLI flags (`--mcp-config`,
  `--mcp-config-file`).
- Each config is handed to `fastmcp.Client`, which lists remote tools and wraps them as
  `MCPTool` instances that conform to the `CallableTool` protocol.

## KimiSoul runtime (`soul/kimisoul.py`)

### Core responsibilities
- Maintain conversational state, token accounting, and checkpoints.
- Execute the agent loop: send user input to the LLM, interpret tool calls, stream events, and
  determine when a run finishes.
- Protect the system against runaway loops through `LoopControl` thresholds and `MaxStepsReached`.

### Execution loop
1. **Checkpointing** – Each run begins with `Context.checkpoint`. If the toolset contains the
   D-Mail tool, checkpoints inject system messages so the agent can reference them.
2. **Event streaming** – `wire_send` emits `StepBegin`, tool call parts, `StatusUpdate`, and
   other events to whichever UI is active.
3. **LLM step** – LLM calls are wrapped in a tenacity retry policy that handles network errors
   (`APIConnectionError`, `APITimeoutError`, selected status codes) with exponential backoff.
4. **Tool processing** – Tool results append messages to context. Rejected tool calls (e.g.
   approval denied) terminate the step early and propagate DenwaRenji state as needed.
5. **Context compaction** – When token usage nears the model limit minus `RESERVED_TOKENS`, the
   `SimpleCompaction` strategy summarizes history and resets the context.
6. **D-Mail handling** – Pending D-Mail messages raise `BackToTheFuture`, causing the loop to
   revert to historical checkpoints and append future instructions.

### Approval pipeline
- `Approval.request` enqueues `ApprovalRequest` messages when tools require confirmation. The
  shell UI renders these requests interactively; in print mode approvals auto-pass because of
  implicit `--yolo`.
- Auto-approval per action can be granted for the session, and `Approval` tracks granted
  actions in-memory.

## Wire bus and UI integration

### Wire (`soul/__init__.py`, `wire/__init__.py`)
- `run_soul` mediates between the soul and UI: it spawns both coroutines, relays cancellation
  events, and ensures graceful shutdown by closing the queue.
- `Wire` separates the soul side (write-only) from the UI side (read-only, async iterator).
- `WireMessage` is a tagged union of control flow events, LLM streaming parts, tool results,
  and approval requests.

### Shell UI (`ui/shell`)
- Built on prompt-toolkit with a rich terminal visualization. Components include:
  - **Prompt session** with dual modes (agent and shell) toggled via keyboard.
  - **Meta commands** (`/setup`, `/reload`, `/history`, etc.) for runtime introspection and
    configuration.
  - **Live view** that renders streamed content, tool calls, and approvals in real time.
  - **Auto-update background task** that checks for package updates.
- Shell commands are executed through `asyncio.create_subprocess_shell`, inheriting the
  workspace environment.

### Print UI (`ui/print`)
- `PrintApp` consumes the wire and writes plain text or streaming JSON envelopes, making it
  suitable for scripting or CI automation.
- Print mode implicitly enables YOLO approvals (auto-approve).

### ACP server (`ui/acp`)
- Implements the Agent Client Protocol to serve IDE/editor clients. It reuses the same wire
  mechanism and soul runtime but exposes them over an IPC-friendly protocol.

## Tooling system (`tools/`)

### Built-in categories
- **Bash** – Run shell commands, capture stdout/stderr, optionally sandboxed by approvals.
- **File** – Read, write, glob, and search within the working directory with line limits to
  avoid large outputs.
- **Web** – Perform HTTP fetches and Moonshot Search queries when configured.
- **Task** – Delegate work to subagents and summarize results.
- **D-Mail** – Schedule a time-travel message by referencing checkpoints (`DenwaRenji`).
- **Think/Todo/Test** – Store internal notes, task lists, or run focused checks.

### Approval-aware tooling
- Tools request approvals by calling `Approval.request`, which is only valid during an active
  tool call. The `CustomToolset` context variable enforces this guarantee.

### Utility helpers
- `tools/utils.py` provides common helpers: error/result wrappers, description loaders, and
  exception types (`ToolRejectedError`) used by the soul to recognize rejection states.

## Error handling and resilience

- **Retries** – Tenacity wraps both step execution and context compaction; retry attempts obey
  `LoopControl.max_retries_per_step` with jittered backoff.
- **Cancellation** – UI surfaces raise `RunCancelled` when the user interrupts execution
  (Ctrl-C in shell). The cancel event cascades to the soul via `run_soul`.
- **Chaos testing** – The `_chaos` provider intentionally injects failures to exercise retry
  paths during development.
- **Logging** – Loguru captures debug information with per-run context, aiding post-mortem
  analysis alongside persisted history files.

## Extensibility

- **Agent customization** – Teams craft new YAML specs with curated toolsets and prompts.
  Subagents enable specialized behaviors while reusing the main runtime.
- **Tool development** – New `CallableTool` implementations can leverage dependency injection
  to access config, approvals, or sessions without singleton globals.
- **Service integration** – MCP support makes it straightforward to consume external tool
  hosts. Additional services can be configured in `config.services` and accessed inside tools.
- **UI augmentation** – The wire contract is intentionally narrow; alternate visualizations or
  new front ends can reuse `run_soul` and the existing wire protocol.

## Build, testing, and distribution

- **Package management** – `uv` manages dependencies (`uv sync`, `uv run`).
- **Quality gates** – `ruff` enforces formatting and linting, `pyright` provides static type
  analysis, and `pytest` supplies extensive async-aware tests.
- **Distribution** – PyInstaller (`pyinstaller kimi.spec`) builds standalone binaries. The
  same entrypoint powers the PyPI package.
- **Continuous validation** – Pre-commit hooks run formatting, linting, typing, and tests; new
  features should keep these checks passing without altering workflow files.

## Future considerations

- Configurable context compaction strategies.
- Persistent approval policies across sessions.
- Snapshotting filesystem state alongside history checkpoints for more robust D-Mail flows.
- Additional UI plugins leveraging the wire bus (e.g., web dashboard or VS Code extension).
