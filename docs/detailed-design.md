# Kimi CLI – Detailed Design

Every subsection below includes explicit traceability links that map design elements to the
responsible code segments (file path + line range) inside `src/`.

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

*Traceability:* Directory responsibilities are enforced by the module boundaries shown above and
implemented across the cited files—see subsequent sections for detailed line references.

## Boot sequence

1. **Command parsing (`cli.py`)**
   - Click options capture verbosity, agent spec, model overrides, working directory, session
     continuation, MCP configuration, UI mode, and auto-approval (`--yolo`).
   - Logging sinks and verbosity toggles are configured before runtime hand-off.
   - *Traceability:* Option definitions through runtime dispatch live in
     `src/kimi_cli/cli.py` (lines 26-241); the async hand-off enters `kimi_run` in
     `src/kimi_cli/__init__.py` (lines 26-38).

2. **Session preparation (`metadata.py`)**
   - Working directories are normalized, hashed, and associated with history files in `~/.kimi`.
   - `continue_session` fetches the latest session; `new_session` initializes a JSONL log.
   - *Traceability:* `src/kimi_cli/metadata.py` (lines 67-119) implements both lifecycle methods and
     metadata persistence helpers (lines 41-58).

3. **Configuration loading (`config.py`)**
   - Configuration is loaded from disk or bootstrapped, validated via Pydantic, and cached.
   - CLI overrides (`--model`) reconcile with `Config.default_model` and provider catalog.
   - *Traceability:* `src/kimi_cli/config.py` (lines 66-139) covers schema definitions,
     `load_config`, and validation logic.

4. **LLM client assembly (`llm.py`)**
   - Environment variables override provider secrets and model parameters.
   - Provider-specific clients (Kimi, OpenAI legacy, chaos simulator) are instantiated with
     streaming preferences.
   - *Traceability:* `src/kimi_cli/llm.py` (lines 19-77) implements environment augmentation and
     `create_llm` factory logic.

5. **Agent globals (`soul/globals.py`)**
   - Builtin prompt arguments collect timestamps, working directory metadata, and `AGENTS.md`
     excerpts.
   - Approval and D-Mail state are allocated.
   - *Traceability:* `src/kimi_cli/soul/globals.py` (lines 15-92) constructs `AgentGlobals`, loads
     directory listings, and wires dependencies.

6. **Agent loading (`soul/agent.py`)**
   - Agent specs are parsed, system prompts templated, tool dependencies injected, and exclusions
     applied.
   - Optional MCP configurations hydrate remote tools.
   - *Traceability:* `src/kimi_cli/soul/agent.py` (lines 21-157) and
     `src/kimi_cli/agentspec.py` (lines 49-104) implement spec resolution; `load_agent_with_mcp`
     (lines 29-38) streams MCP tool loading.

7. **UI surface selection (`__init__.py`)**
   - `KimiSoul` is wrapped in Shell, Print, or ACP front ends based on CLI options.
   - Working directory context is applied for shell workflows and restored afterward.
   - *Traceability:* UI dispatch occurs in `src/kimi_cli/__init__.py` (lines 86-123); concrete UI
     implementations are detailed under "Wire bus and UI integration" below.

## Configuration and persistence

### Config (`config.py`)
- Pydantic models (`LLMProvider`, `LLMModel`, `LoopControl`, `Services`) define configuration
  structure and validation semantics.
- `load_config` ensures defaults exist, raises `ConfigError` on invalid input, and serializes
  secrets safely.
- *Traceability:* `src/kimi_cli/config.py` (lines 11-139).

### Metadata (`metadata.py`)
- `Metadata` and `WorkDirMeta` describe persisted session information.
- History files live under `~/.kimi/sessions/<hash>/` and are rotated per session.
- *Traceability:* `src/kimi_cli/metadata.py` (lines 13-119).

### Context storage (`soul/context.py` & utils)
- `Context.restore`, `checkpoint`, `revert_to`, and `append_message` maintain JSONL histories.
- Token usage updates and rotation paths keep context size manageable.
- *Traceability:* `src/kimi_cli/soul/context.py` (lines 14-148) and
  `src/kimi_cli/utils/path.py` (lines 7-23) for history rotation helpers.

## Agent specification pipeline

### YAML schema resolution
- Specs support `extend`, prompting argument merges, tool exclusions, and subagent definitions.
- *Traceability:* `src/kimi_cli/agentspec.py` (lines 49-104).

### System prompt templating
- `string.Template` substitution injects builtin and spec-provided arguments into prompts.
- *Traceability:* `_load_system_prompt` in `src/kimi_cli/soul/agent.py` (lines 85-95).

### Tool dependency injection
- Tools are imported dynamically, constructor dependencies matched positionally, and added to the
  custom toolset.
- *Traceability:* `_load_tools` and `_load_tool` in `src/kimi_cli/soul/agent.py` (lines 102-139) and
  `CustomToolset.handle` in `src/kimi_cli/soul/toolset.py` (lines 18-25).

### Subagents and Task tool
- Task tooling spins up subagent-specific contexts, streams approvals to the parent wire, and
  captures summaries with continuation prompts when needed.
- *Traceability:* `src/kimi_cli/tools/task/__init__.py` (lines 48-157).

### MCP integration
- CLI-provided MCP configs initialize `fastmcp.Client` connections and register remote tools at
  runtime.
- *Traceability:* `_load_mcp_tools` in `src/kimi_cli/soul/agent.py` (lines 142-157).

## KimiSoul runtime (`soul/kimisoul.py`)

### Core responsibilities
- Maintain agent identity, model metadata, context usage, and checkpoint policy.
- *Traceability:* `src/kimi_cli/soul/kimisoul.py` (lines 40-112).

### Execution loop
1. **Checkpoint creation** – Establish initial state and optionally emit checkpoint markers.
   *Traceability:* `run` and `_checkpoint` in `src/kimi_cli/soul/kimisoul.py` (lines 96-105, 96-103).
2. **Step orchestration** – Send user input to the LLM, stream events, and collect tool results.
   *Traceability:* `_agent_loop` and `_step` in `src/kimi_cli/soul/kimisoul.py` (lines 108-229).
3. **Retry and compaction** – Wrap LLM calls with Tenacity retries and invoke compaction when
   context pressure grows.
   *Traceability:* `_step` retry wrapper (lines 165-183) and `compact_context` (lines 241-266);
   compaction strategy defined in `src/kimi_cli/soul/compaction.py` (lines 33-100).
4. **D-Mail handling** – Process future-directed messages and revert to checkpoints when needed.
   *Traceability:* `_step` (lines 197-226) and `BackToTheFuture` exception (lines 290-299).

### Approval pipeline
- Approvals tie tool calls to UI-mediated decisions with session-scoped auto-approval.
- *Traceability:* `src/kimi_cli/soul/approval.py` (lines 8-63) and wire integration in
  `src/kimi_cli/soul/kimisoul.py` (lines 121-151).

## Wire bus and UI integration

### Wire orchestration
- `run_soul` couples the soul coroutine with a UI loop, manages cancellation, and owns the
  lifecycle of an in-memory queue (wire).
- *Traceability:* `src/kimi_cli/soul/__init__.py` (lines 74-155) and
  `src/kimi_cli/wire/__init__.py` (lines 9-69); wire message schema lives in
  `src/kimi_cli/wire/message.py` (lines 13-91).

### Shell UI
- Prompt-toolkit session management, meta commands, live visualization, and shell command
  execution run in the Shell app.
- *Traceability:* `src/kimi_cli/ui/shell/__init__.py` (lines 22-194) and supporting modules such as
  `console.py`, `prompt.py`, and `update.py` (multiple references within `src/kimi_cli/ui/shell/`).

### Print UI
- Non-interactive automation mode reads stdin/stdout, supports text and JSON streaming, and
  integrates with the wire bus.
- *Traceability:* `src/kimi_cli/ui/print/__init__.py` (lines 23-162).

### ACP server
- Agent Client Protocol integration streams prompts, tool calls, approvals, and status updates to
  editor clients.
- *Traceability:* `src/kimi_cli/ui/acp/__init__.py` (lines 66-200, 128-200 for streaming logic).

## Tooling system (`tools/`)

### Built-in categories
- Bash, File, Web, Task, D-Mail, Think, Todo, and Test tools expose functionality to the agent
  while respecting approvals and workspace scoping.
- *Traceability:* Category implementations reside under `src/kimi_cli/tools/`—for example,
  Bash tooling in `bash/__init__.py`, file utilities in `file/__init__.py`, and D-Mail logic in
  `dmail/__init__.py` (lines 1-127).

### Approval-aware tooling
- Tools request approval via `Approval.request`, guaranteed to execute within tool call scope.
- *Traceability:* `src/kimi_cli/soul/toolset.py` (lines 18-25) enforces tool-call context; tools call
  `Approval.request` implemented in `src/kimi_cli/soul/approval.py` (lines 18-63).

### Utility helpers
- Shared helpers wrap tool results, parse descriptions, and surface rejection semantics.
- *Traceability:* `src/kimi_cli/tools/utils.py` (lines 1-156) underpin error/OK responses and
  description loading.

## Error handling and resilience

- **Retries** – Tenacity-based retry loops guard both LLM steps and context compaction.
  *Traceability:* `src/kimi_cli/soul/kimisoul.py` (lines 165-183, 250-265).
- **Cancellation** – UI-triggered cancellation sets events that raise `RunCancelled`.
  *Traceability:* `src/kimi_cli/soul/__init__.py` (lines 96-133) and shell/print handlers noted above.
- **Chaos testing** – A `_chaos` provider injects simulated API failures for hardening.
  *Traceability:* `src/kimi_cli/llm.py` (lines 66-76).
- **Logging** – Loguru sinks and redirection capture runtime diagnostics.
  *Traceability:* `src/kimi_cli/cli.py` (lines 164-169) and `src/kimi_cli/utils/logging.py`
  (lines 5-18).

## Extensibility

- **Agent customization** – Agent specs extend defaults, merge prompt arguments, and register
  subagents without touching core runtime code.
  *Traceability:* `src/kimi_cli/agentspec.py` (lines 68-104) and `src/kimi_cli/tools/task/__init__.py`
  (lines 48-157).
- **Tool development** – New `CallableTool` implementations plug into dependency injection and
  approval pipelines.
  *Traceability:* `src/kimi_cli/soul/agent.py` (lines 102-139) and `src/kimi_cli/tools/__init__.py`
  (lines 5-96).
- **Service integration** – MCP connections and configurable services extend reach without runtime
  modification.
  *Traceability:* `src/kimi_cli/soul/agent.py` (lines 142-157) and service definitions in
  `src/kimi_cli/config.py` (lines 46-75).
- **UI augmentation** – Any alternate UI can reuse the wire bus contract.
  *Traceability:* `src/kimi_cli/wire/message.py` (lines 13-91) defines the contract consumed by
  all UIs.

## Build, testing, and distribution

- **Package management** – `uv` commands synchronize dependencies.
  *Traceability:* `Makefile` (lines 11-34) wraps `uv sync` / `uv run` targets.
- **Quality gates** – Ruff, Pyright, and pytest are orchestrated through project tooling.
  *Traceability:* `Makefile` (lines 16-25) and `pyproject.toml` (tool configuration in lines 1-150).
- **Distribution** – PyInstaller spec packages the CLI into a binary.
  *Traceability:* `kimi.spec` (lines 1-80) references entrypoints and build options.

## Traceability matrix

| Design element | Primary implementation | Line range |
|----------------|------------------------|------------|
| CLI bootstrap & hand-off | `src/kimi_cli/cli.py` | 26-241 |
| Runtime entry (`kimi_run`) | `src/kimi_cli/__init__.py` | 26-123 |
| Session & metadata | `src/kimi_cli/metadata.py` | 13-119 |
| Config models & loader | `src/kimi_cli/config.py` | 11-139 |
| Agent spec resolution | `src/kimi_cli/agentspec.py`, `src/kimi_cli/soul/agent.py` | 49-104, 70-157 |
| Tool execution context | `src/kimi_cli/soul/toolset.py`, `src/kimi_cli/tools/*` | 18-25, module-specific |
| Agent loop & approvals | `src/kimi_cli/soul/kimisoul.py`, `src/kimi_cli/soul/approval.py` | 40-278, 8-63 |
| Context persistence | `src/kimi_cli/soul/context.py`, `src/kimi_cli/utils/path.py` | 14-148, 7-23 |
| Wire & UI glue | `src/kimi_cli/soul/__init__.py`, `src/kimi_cli/wire/*`, `src/kimi_cli/ui/*` | 74-155, 9-200 |
| Error resilience | `src/kimi_cli/soul/kimisoul.py`, `src/kimi_cli/llm.py` | 165-276, 66-76 |

## Future considerations

- Configurable compaction strategies beyond `SimpleCompaction` (touchpoints: `src/kimi_cli/soul/kimisoul.py`
  lines 241-266, `src/kimi_cli/soul/compaction.py` lines 33-100).
- Persistent approval policies across sessions (`src/kimi_cli/soul/approval.py` lines 8-63).
- Filesystem state snapshots coupled with checkpoints (`src/kimi_cli/soul/context.py` lines 67-133).
- Alternate visualization surfaces leveraging the wire bus (`src/kimi_cli/wire/message.py` lines 13-91).
