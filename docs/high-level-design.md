# Kimi CLI – High-Level Design

## Purpose

Kimi CLI is an asynchronous command-line agent that helps developers automate and reason
about software projects. The application orchestrates a configurable large-language-model
(LLM), a modular toolset, and multiple user interfaces to provide an interactive
"AI-in-your-terminal" experience. The design balances interactivity, extensibility, and
safety so that teams can tailor Kimi CLI to their workflows while keeping tool execution
observable and auditable.

## System Context

- **Primary user** – a developer running `kimi` inside a project workspace.
- **External services** – LLM providers (Kimi, OpenAI legacy, chaos simulator), optional MCP
  tool servers, Moonshot Search, and any HTTPS endpoints the tools interact with.
- **Local resources** – the file system of the active working directory, the user configuration
  directory `~/.kimi`, and the local shell environment for executing commands.
- **Execution surfaces** – interactive shell, print/automation mode, and the Agent Client
  Protocol (ACP) server for editors.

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
`kimi_cli/cli.py` exposes the Click-based command with flags for agent specification,
LLM selection, working directory, session control, MCP configuration, UI mode, and approval
behavior. It loads configuration, prepares session metadata, and launches the async runtime.

### Configuration & metadata store
`~/.kimi` persists configuration (`config.json`), metadata about work directories and their
sessions (`kimi.json`), and streamed history files per session. These files are managed by
`kimi_cli.config` and `kimi_cli.metadata`.

### Agent runtime (KimiSoul)
`kimi_cli.soul.kimisoul` drives the main agent loop. It maintains conversational context,
coordinates LLM calls, dispatches tool invocations, enforces approvals, handles retries,
and emits progress events over the internal wire bus.

### Toolset
`kimi_cli.tools` packages callable tools for shell execution, file I/O, web access,
subagent delegation, time-travel messaging (D-Mail), todo management, and more. Tools are
loaded from the agent spec, support dependency injection, and can be extended via MCP.

### User interfaces
`kimi_cli.ui` provides three front ends:
- **Shell** – a prompt-toolkit interface with live visualization, meta commands, shell mode,
  and approval dialogs.
- **Print** – non-interactive streaming suitable for scripting or JSON pipelines.
- **ACP** – an Agent Client Protocol server for editor integrations.

### Persistence & observability
Conversation history is checkpointed to JSONL files so runs can be resumed or rolled back.
The runtime streams rich events (step lifecycle, compaction, tool calls, approvals) to the UI,
and Loguru-based logging writes rotating files under `~/.kimi/logs`.

## Runtime at a Glance

1. **Startup** – The CLI parses flags, resolves paths, loads configuration, and either
   resumes or creates a session tied to the working directory.
2. **Environment preparation** – Provider credentials are augmented with environment
   variables, and a compatible LLM client is instantiated (streaming for interactive UIs).
3. **Agent construction** – The selected agent spec is parsed, system prompts are templated
   with builtin context, and a `CustomToolset` is built with injected dependencies and
   optional MCP tools.
4. **UI launch** – `KimiSoul` is wrapped in the requested UI surface (`ShellApp`, `PrintApp`,
   or `ACPServer`).
5. **Interactive loop** – User input is appended to the context, the soul orchestrates LLM
   steps, tools act on the workspace, approvals are requested if needed, and results stream
   back to the UI.
6. **Persistence** – Each run updates the JSONL history, token usage markers, checkpoints,
   and metadata so later invocations can continue where the user left off.

## Extension and Customization

- **Agent specs** – YAML files declare system prompts, builtin arguments, tools, exclusions,
  and optional subagents. Specs can extend other specs for reuse.
- **Tools** – New tools can be added as `CallableTool` implementations and referenced from
  agent specs. MCP allows bridging external tool hosts using the shared protocol.
- **UI modes** – Developers can script Kimi CLI in print mode or embed it through the ACP
  server. The shell UI exposes meta commands to reload config, inspect context, or approve
  actions interactively.
- **Configuration** – Teams can manage multiple models/providers, tweak loop controls, and
  configure external services through `config.json`.

## Quality Attributes

- **Responsiveness** – Async I/O (aiofiles, asyncio subprocesses, streaming LLM APIs)
  keeps the UI responsive while tools run.
- **Safety** – Approval gating, per-tool descriptions, and session history provide audit
  trails and an opportunity to block unintended actions.
- **Resilience** – Token compaction, step-level retries with exponential backoff, and
  optional chaos testing providers help the agent recover from transient errors.
- **Extensibility** – Agent specs, MCP tool ingestion, and modular UIs allow teams to adapt
  Kimi CLI without modifying the core runtime.
