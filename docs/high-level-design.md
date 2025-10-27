# Kimi CLI – High-Level Design

## Purpose

Kimi CLI is an asynchronous command-line agent that orchestrates a configurable
large-language-model (LLM), a modular toolset, and multiple user interfaces to help developers
reason about and automate work within a project directory. The CLI surfaces the runtime defined
in `src/kimi_cli/cli.py` (lines 26-241) and `src/kimi_cli/__init__.py` (lines 26-125), while the
main agent loop lives in `src/kimi_cli/soul/kimisoul.py` (lines 40-278), providing traceable hooks
from design intent to implementation.

## System Context

- **Primary user** – a developer running `kimi` inside a project workspace. *Traceability:*
  `src/kimi_cli/cli.py` (lines 26-119) parses options that scope the workspace and session.
- **External services** – LLM providers, MCP tool servers, and Moonshot Search. *Traceability:*
  provider selection and augmentation are in `src/kimi_cli/__init__.py` (lines 41-71) and
  `src/kimi_cli/llm.py` (lines 19-77).
- **Local resources** – configuration and history persisted under `~/.kimi`. *Traceability:*
  `src/kimi_cli/config.py` (lines 87-139) and `src/kimi_cli/metadata.py` (lines 13-119).
- **Execution surfaces** – shell, print, and ACP user interfaces. *Traceability:* shell logic in
  `src/kimi_cli/ui/shell/__init__.py` (lines 22-194), print mode in `src/kimi_cli/ui/print/__init__.py`
  (lines 23-162), and ACP server in `src/kimi_cli/ui/acp/__init__.py` (lines 66-200).

```mermaid
flowchart LR
    User((Developer)) -->|commands| CLI
    CLI -->|options & config| Runtime[Agent Runtime]
    Runtime -->|prompts & history| LLM[(LLM Provider)]
    Runtime --> Toolset
    Toolset -->|actions| LocalFS[(Workspace FS)]
    Toolset -->|delegation| MCP[(MCP Servers)]
    Runtime -->|events| UI[Shell / Print / ACP]
    UI -->|streamed responses| User
```

## Primary Components

### CLI entrypoint
`kimi_cli/cli.py` exposes the Click command, loads configuration, prepares sessions, and invokes
`kimi_run`. *Traceability:* option declarations and validation live in `src/kimi_cli/cli.py`
(lines 26-230); the asynchronous hand-off to the runtime is in `src/kimi_cli/__init__.py`
(lines 26-125).

### Configuration & metadata store
`~/.kimi/config.json` and `~/.kimi/kimi.json` hold persisted configuration and session metadata.
*Traceability:* configuration models and `load_config` are implemented in `src/kimi_cli/config.py`
(lines 11-139); session lifecycle helpers `new_session`/`continue_session` are in
`src/kimi_cli/metadata.py` (lines 67-119).

### Agent runtime (KimiSoul)
`KimiSoul` owns the agent loop, approvals, retries, and context compaction. *Traceability:*
`soul/kimisoul.py` (lines 40-278) defines the runtime; utility orchestration helpers live in
`src/kimi_cli/soul/__init__.py` (lines 74-155).

### Toolset
Tools execute workspace actions, web calls, and subagent delegation. *Traceability:* agent tool
loading is handled in `src/kimi_cli/soul/agent.py` (lines 70-157); the tool invocation context is
set up in `src/kimi_cli/soul/toolset.py` (lines 18-25); representative tool logic (e.g., Task
delegation) resides in `src/kimi_cli/tools/task/__init__.py` (lines 48-157).

### User interfaces
Shell, print, and ACP front ends visualize the wire bus from the soul. *Traceability:* shell loop
and meta-commands are in `src/kimi_cli/ui/shell/__init__.py` (lines 22-194); print mode streaming
is in `src/kimi_cli/ui/print/__init__.py` (lines 46-162); ACP streaming is in
`src/kimi_cli/ui/acp/__init__.py` (lines 128-200).

### Persistence & observability
Conversation history is checkpointed to JSONL and logs are written with Loguru. *Traceability:*
context persistence logic appears in `src/kimi_cli/soul/context.py` (lines 14-148); logging setup
relies on `src/kimi_cli/utils/logging.py` (lines 5-18) and the CLI logger sink configuration in
`src/kimi_cli/cli.py` (lines 164-169).

## Runtime at a Glance

1. **Startup** – Parse CLI flags, resolve paths, and create or resume sessions.
   *Traceability:* `src/kimi_cli/cli.py` (lines 171-229) and `src/kimi_cli/metadata.py` (lines 67-119).
2. **Environment preparation** – Merge provider credentials with environment variables and build
   an LLM client.
   *Traceability:* `src/kimi_cli/__init__.py` (lines 43-84) and `src/kimi_cli/llm.py` (lines 19-77).
3. **Agent construction** – Resolve agent specs, template system prompts, and compose the toolset.
   *Traceability:* `src/kimi_cli/agentspec.py` (lines 49-104) and `src/kimi_cli/soul/agent.py`
   (lines 70-158).
4. **UI launch** – Wrap `KimiSoul` in Shell, Print, or ACP apps.
   *Traceability:* UI selection occurs in `src/kimi_cli/__init__.py` (lines 86-123) with concrete
   UI implementations referenced above.
5. **Interactive loop** – Append user input, step the LLM, invoke tools, request approvals, and
   stream updates over the wire.
   *Traceability:* `src/kimi_cli/soul/kimisoul.py` (lines 96-228) and `src/kimi_cli/soul/approval.py`
   (lines 8-63).
6. **Persistence** – Checkpoint history, track usage, and update metadata for continuation.
   *Traceability:* `src/kimi_cli/soul/context.py` (lines 67-148) and `src/kimi_cli/metadata.py`
   (lines 67-119).

## Extension and Customization

- **Agent specs** – YAML files extend and override prompts, tools, and subagents.
  *Traceability:* `src/kimi_cli/agentspec.py` (lines 68-104).
- **Tools** – New tools are registered via the CustomToolset.
  *Traceability:* `src/kimi_cli/soul/toolset.py` (lines 18-25) and `src/kimi_cli/tools/__init__.py`
  (lines 5-96).
- **UI modes** – Shell meta-commands, print piping, and ACP integration reuse the same wire bus.
  *Traceability:* `src/kimi_cli/ui/shell/__init__.py` (lines 101-194),
  `src/kimi_cli/ui/print/__init__.py` (lines 46-162), and `src/kimi_cli/ui/acp/__init__.py`
  (lines 128-200).
- **Configuration** – Providers, models, and services are edited in `config.json` and validated on
  load.
  *Traceability:* `src/kimi_cli/config.py` (lines 66-139).

## Quality Attributes

- **Responsiveness** – Async I/O keeps the UI responsive.
  *Traceability:* `src/kimi_cli/soul/kimisoul.py` (lines 118-228) and
  `src/kimi_cli/ui/shell/__init__.py` (lines 76-193).
- **Safety** – Approval gating and history logging create auditability.
  *Traceability:* `src/kimi_cli/soul/approval.py` (lines 18-63) and `src/kimi_cli/soul/context.py`
  (lines 67-148).
- **Resilience** – Retries and compaction protect long-running sessions.
  *Traceability:* `src/kimi_cli/soul/kimisoul.py` (lines 165-276) and
  `src/kimi_cli/soul/compaction.py` (lines 12-156).
- **Extensibility** – Modular specs, tools, and UIs compose without core changes.
  *Traceability:* `src/kimi_cli/agentspec.py` (lines 68-104),
  `src/kimi_cli/soul/agent.py` (lines 70-158), and `src/kimi_cli/ui/acp/__init__.py`
  (lines 128-200).

## Traceability Snapshot

| Design area | Primary implementation | Key line ranges |
|-------------|------------------------|-----------------|
| CLI orchestration | `src/kimi_cli/cli.py` | 26-241 |
| Runtime orchestration (`kimi_run`) | `src/kimi_cli/__init__.py` | 26-125 |
| Agent loop | `src/kimi_cli/soul/kimisoul.py` | 40-278 |
| Context persistence | `src/kimi_cli/soul/context.py` | 14-148 |
| Configuration & metadata | `src/kimi_cli/config.py`, `src/kimi_cli/metadata.py` | 11-139, 67-119 |
| Tool loading | `src/kimi_cli/soul/agent.py`, `src/kimi_cli/soul/toolset.py` | 70-158, 18-25 |
| UI surfaces | `src/kimi_cli/ui/shell/__init__.py`, `src/kimi_cli/ui/print/__init__.py`, `src/kimi_cli/ui/acp/__init__.py` | 22-194, 23-162, 66-200 |
| Approval & safety | `src/kimi_cli/soul/approval.py`, `src/kimi_cli/tools/task/__init__.py` | 8-63, 48-157 |
