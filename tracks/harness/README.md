# Harness 轨（阶段②）— WorkBuddy 风格桌面 Agent 工程课

[中文](./README.md) · [English](./README.en.md)

> **状态**：`available`（s01–s24 全章可跑切片已发布）  
> **轨登记**：[docs/TRACKS.md](../../docs/TRACKS.md) · **蓝图**：[learn-workbuddy](https://github.com/adongwanai/learn-workbuddy)

模型是大脑，Harness 是操作系统。本目录是本仓**可跑切片**：每章一个 `code.py`，默认离线 `--demo`。

教学长文在 [`notes/learn-workbuddy/`](../../notes/learn-workbuddy/)；上游完整 24 章与测试仍以 [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) 为准。本切片含运行 `--demo` 所需的 `mini_workbuddy` 辅助包，见 [NOTICE.md](./NOTICE.md)。

## 60 秒跑通

```bash
cd tracks/harness
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # 纯 --demo 可不填 Key
python3 s01_agent_loop/code.py --demo
```

## 章节索引

| 章 | 主题 | 状态 | 代码 | 长文 |
|----|------|:----:|------|------|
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

## 目录说明

| 路径 | 作用 |
|------|------|
| `s0N_*/code.py` | 该章可跑教学脚本（支持 `--demo`） |
| `s0N_*/images/` | 章内架构图 |
| `mini_workbuddy/` | 共享 `--demo` / provider 入口（非产品源码） |
| `requirements.txt` | 教学依赖 |
| `.env.example` | Key / provider 模板 |

## 和阶段①的关系

先走完 [AgentGuide Day1–60](../agentguide/)（会用工具的 Agent / RAG），再来本轨看「桌面 Harness 怎么把工具调用变成可审批、可审计的执行」。
