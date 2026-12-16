# Harness track (stage ②) — WorkBuddy-style desktop Agent course

[中文](./README.md) · [English](./README.en.md)

> **Status**: `available` (s01–s24 runnable slices published)  
> **Registry**: [docs/TRACKS.md](../../docs/TRACKS.md) · **Blueprint**: [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy)

The model is the brain; the Harness is the OS. This directory holds **runnable teaching slices**: one `code.py` per chapter, default offline `--demo`.

Write-ups: [`notes/learn-workbuddy/`](../../notes/learn-workbuddy/README.en.md) (Chinese articles). Full 24-chapter upstream + tests: [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy). Shared `mini_workbuddy` helpers for `--demo` — see [NOTICE.md](./NOTICE.md).

## 60-second start

```bash
cd tracks/harness
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # pure --demo: Key optional
python3 s01_agent_loop/code.py --demo
```

## Chapter index

| Ch | Topic | Status | Code | Write-up |
|----|-------|:------:|------|----------|
| s01 | Agent Loop | `available` | [s01_agent_loop](./s01_agent_loop/) | [notes](../../notes/learn-workbuddy/s01-agent-loop.md) |
| s02 | Tool Dispatch | `available` | [s02_tool_dispatch](./s02_tool_dispatch/) | [notes](../../notes/learn-workbuddy/s02-tool-dispatch.md) |
| s03 | Deferred Loading | `available` | [s03_deferred_loading](./s03_deferred_loading/) | [notes](../../notes/learn-workbuddy/s03-deferred-loading.md) |
| s04 | Permission & Hooks | `available` | [s04_permission_hooks](./s04_permission_hooks/) | [notes](../../notes/learn-workbuddy/s04-permission-hooks.md) |
| s05 | Electron Shell | `available` | [s05_electron_shell](./s05_electron_shell/) | [notes](../../notes/learn-workbuddy/s05-electron-shell.md) |
| s06 | Sidecar Server | `available` | [s06_sidecar_server](./s06_sidecar_server/) | [notes](../../notes/learn-workbuddy/s06-sidecar-server.md) |
| s07 | Session Management | `available` | [s07_session_management](./s07_session_management/) | [notes](../../notes/learn-workbuddy/s07-session-management.md) |
| s08 | Model Routing | `available` | [s08_model_routing](./s08_model_routing/) | [notes](../../notes/learn-workbuddy/s08-model-routing.md) |
| s09 | JSONL Transcript | `available` | [s09_jsonl_transcript](./s09_jsonl_transcript/) | [notes](../../notes/learn-workbuddy/s09-jsonl-transcript.md) |
| s10 | Workspace Memory | `available` | [s10_workspace_memory](./s10_workspace_memory/) | [notes](../../notes/learn-workbuddy/s10-workspace-memory.md) |
| s11 | User Memory | `available` | [s11_user_memory](./s11_user_memory/) | [notes](../../notes/learn-workbuddy/s11-user-memory.md) |
| s12 | Remote Memory | `available` | [s12_cloud_memory](./s12_cloud_memory/) | [notes](../../notes/learn-workbuddy/s12-remote-memory.md) |
| s13 | Output Externalization | `available` | [s13_output_externalization](./s13_output_externalization/) | [notes](../../notes/learn-workbuddy/s13-output-externalization.md) |
| s14 | Context Compact | `available` | [s14_context_compact](./s14_context_compact/) | [notes](../../notes/learn-workbuddy/s14-context-compact.md) |
| s15 | Prompt Assembly | `available` | [s15_prompt_assembly](./s15_prompt_assembly/) | [notes](../../notes/learn-workbuddy/s15-prompt-assembly.md) |
| s16 | Skills System | `available` | [s16_skills_system](./s16_skills_system/) | [notes](../../notes/learn-workbuddy/s16-skills-system.md) |
| s17 | MCP Connectors | `available` | [s17_mcp_connectors](./s17_mcp_connectors/) | [notes](../../notes/learn-workbuddy/s17-mcp-connectors.md) |
| s18 | Experts System | `available` | [s18_experts_system](./s18_experts_system/) | [notes](../../notes/learn-workbuddy/s18-experts-system.md) |
| s19 | Visualizer | `available` | [s19_visualizer](./s19_visualizer/) | [notes](../../notes/learn-workbuddy/s19-visualizer.md) |
| s20 | Result Presentation | `available` | [s20_result_presentation](./s20_result_presentation/) | [notes](../../notes/learn-workbuddy/s20-result-presentation.md) |
| s21 | SQLite Database | `available` | [s21_sqlite_database](./s21_sqlite_database/) | [notes](../../notes/learn-workbuddy/s21-sqlite-database.md) |
| s22 | Automation Scheduler | `available` | [s22_automation_scheduler](./s22_automation_scheduler/) | [notes](../../notes/learn-workbuddy/s22-automation-scheduler.md) |
| s23 | Audit & Sandbox | `available` | [s23_audit_sandbox](./s23_audit_sandbox/) | [notes](../../notes/learn-workbuddy/s23-audit-sandbox.md) |
| s24 | Comprehensive | `available` | [s24_comprehensive](./s24_comprehensive/) | [notes](../../notes/learn-workbuddy/s24-comprehensive.md) |

## Layout

| Path | Role |
|------|------|
| `s0N_*/code.py` | Runnable teaching script (`--demo`) |
| `s0N_*/images/` | Chapter diagrams |
| `mini_workbuddy/` | Shared `--demo` / provider helpers (not product source) |
| `requirements.txt` | Teaching deps |
| `.env.example` | Key / provider template |

## Relation to stage ①

Finish [AgentGuide Day1–60](../agentguide/README.en.md) first (tool-using Agent / RAG), then use this track to see how a desktop Harness turns tool calls into approvable, auditable execution.
