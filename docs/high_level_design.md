# Kimi CLI – High-Level Design

## Purpose and Scope
Kimi CLI is an async-first command-line agent that wraps the kosong LLM framework to deliver multi-modal developer assistance. The CLI bundles configuration bootstrap, agent orchestration, tool execution, and multiple user interfaces (interactive shell, print mode, ACP server) into one cohesive runtime. This document outlines the high-level architecture and how core subsystems collaborate during a typical run.

## System Context
Kimi CLI operates locally, reading user configuration from `~/.kimi`, spawning LLM-backed conversations, and optionally integrating external Model Context Protocol (MCP) services. It coordinates:
- **User Interfaces** (shell, print, ACP) driven by Click and Rich (`src/kimi_cli/cli.py:L26-L238`, `src/kimi_cli/ui/*`).
- **Agent Runtime** that wraps kosong orchestration (`src/kimi_cli/__init__.py:L26-L125`, `src/kimi_cli/soul/kimisoul.py:L40-L288`).
- **Persistent Metadata** for sessions and history (`src/kimi_cli/metadata.py:L13-L119`, `src/kimi_cli/soul/context.py:L14-L148`).
- **Tool Ecosystem** for file, shell, network, and planning capabilities (`src/kimi_cli/soul/agent.py:L29-L157`, `src/kimi_cli/tools/**`).

## Architecture Overview
### CLI Entry Point
The Click command defined in `src/kimi_cli/cli.py:L26-L238` parses runtime options (agent file, work dir, UI mode, MCP configs) and initializes logging, sessions, and configuration. It delegates to `kimi_run` for the actual agent lifecycle.

### Configuration and Session Layer
`src/kimi_cli/config.py:L11-L139` defines typed models for providers, models, services, and loop control. Configuration is persisted under `~/.kimi` via `load_config()` and `save_config()`. Session metadata (`src/kimi_cli/metadata.py:L13-L119`) hashes workspaces and manages JSONL conversation histories. The session history is streamed through the async `Context` actor (`src/kimi_cli/soul/context.py:L14-L148`).

### Agent Assembly
`kimi_run` (`src/kimi_cli/__init__.py:L26-L125`) resolves the model/provider pairing, patches environment overrides (`src/kimi_cli/llm.py:L19-L77`), and builds `AgentGlobals` (`src/kimi_cli/soul/globals.py:L61-L92`). `load_agent_with_mcp()` (`src/kimi_cli/soul/agent.py:L29-L157`) composes the system prompt, injects dependencies, and loads both builtin and MCP tools into a `CustomToolset`.

### Soul Runtime
`KimiSoul` (`src/kimi_cli/soul/kimisoul.py:L40-L288`) is the execution core. It manages the conversation loop, token budgeting, approvals, D-Mail checkpoints, retries, and context compaction. The soul communicates with UIs over a wire abstraction (`src/kimi_cli/soul/__init__.py:L74-L156`, `src/kimi_cli/wire/__init__.py:L9-L70`).

### User Interfaces
- **ShellApp** (`src/kimi_cli/ui/shell/__init__.py:L22-L222`) provides an interactive REPL with meta-commands, background tasks, and visualization.
- **PrintApp** (`src/kimi_cli/ui/print/__init__.py:L23-L162`) supports automation-friendly text or JSON streaming.
- **ACPServer** (`src/kimi_cli/ui/acp/__init__.py:L66-L441`) exposes an Agent Client Protocol endpoint for editor integration.
All UIs call `run_soul()` to attach to the wire stream and handle cancellation.

### Tool Ecosystem
Tools live under `src/kimi_cli/tools`. They conform to kosong’s `CallableTool` interfaces and rely on shared utilities (`src/kimi_cli/tools/utils.py:L8-L151`). For example, the `Bash` tool streams subprocess output with approval gating (`src/kimi_cli/tools/bash/__init__.py:L14-L100`). The loader injects dependencies such as `Approval`, `DenwaRenji`, and configuration (`src/kimi_cli/soul/agent.py:L63-L139`).

### Persistence & Shared State
The `Context` object writes JSONL history to per-session files and supports checkpointing/rollback using filesystem rotations (`src/kimi_cli/soul/context.py:L67-L133`, `src/kimi_cli/utils/path.py:L7-L23`). Shared directories are created through `get_share_dir()` (`src/kimi_cli/share.py:L4-L8`).

## Runtime Flow
1. **CLI Bootstraps** – Parse options, locate session, and load configuration (`src/kimi_cli/cli.py:L142-L228`).
2. **Agent Globals Resolved** – Determine LLM provider/model, augment with env vars, and assemble globals (`src/kimi_cli/__init__.py:L41-L93`).
3. **Agent Loaded** – System prompt templated and toolset hydrated (`src/kimi_cli/soul/agent.py:L41-L120`).
4. **UI Selected** – Appropriate app returned based on `--ui` switch (`src/kimi_cli/__init__.py:L96-L123`).
5. **Soul Run** – `run_soul()` wires UI to soul, and `KimiSoul.run()` executes the step loop with retries and compaction (`src/kimi_cli/soul/__init__.py:L74-L156`, `src/kimi_cli/soul/kimisoul.py:L96-L288`).
6. **Context Persisted** – Messages and token counts appended to history, checkpoints created per loop (`src/kimi_cli/soul/context.py:L67-L147`).
7. **Completion** – UI surfaces results, approvals, and status; CLI exits with success/failure codes (`src/kimi_cli/cli.py:L214-L231`).

## Observability and Resilience
- Logging uses Loguru with file output at `~/.kimi/logs/kimi.log` (`src/kimi_cli/cli.py:L164-L169`, `src/kimi_cli/utils/logging.py:L3-L18`).
- Retry logic for LLM calls and compaction uses Tenacity backoff policies (`src/kimi_cli/soul/kimisoul.py:L165-L287`).
- Approval workflow streams requests through the wire to whichever UI is active (`src/kimi_cli/soul/approval.py:L8-L68`, `src/kimi_cli/wire/message.py:L48-L92`).

## High-Level Traceability
| Design Element | Description | Code Reference |
| --- | --- | --- |
| CLI command | Parses options, controls session lifecycle | `src/kimi_cli/cli.py:L26-L238` |
| Agent runtime entry | Builds globals, selects UI, starts soul | `src/kimi_cli/__init__.py:L26-L125` |
| Configuration models | Provider/model definitions and loader | `src/kimi_cli/config.py:L11-L139` |
| Session metadata | Tracks work dirs and histories | `src/kimi_cli/metadata.py:L13-L119` |
| Context persistence | Async JSONL history & checkpoints | `src/kimi_cli/soul/context.py:L14-L148` |
| Agent loader | Prompt templating & toolset injection | `src/kimi_cli/soul/agent.py:L29-L157` |
| Soul loop | Step execution, retries, approvals | `src/kimi_cli/soul/kimisoul.py:L40-L288` |
| Wire bus | Connects soul events to UI | `src/kimi_cli/soul/__init__.py:L74-L156`, `src/kimi_cli/wire/__init__.py:L9-L70` |
| Shell UI | Interactive REPL over the wire | `src/kimi_cli/ui/shell/__init__.py:L22-L222` |
| Print UI | Batch and automation flow | `src/kimi_cli/ui/print/__init__.py:L23-L162` |
| ACP UI | Agent Client Protocol server | `src/kimi_cli/ui/acp/__init__.py:L66-L441` |
| Tool system | Shared helpers and sample tool | `src/kimi_cli/tools/utils.py:L8-L151`, `src/kimi_cli/tools/bash/__init__.py:L14-L100` |
