# s23 — Audit & Sandbox

> **状态**：`available`  
> **长文**：[Audit & Sandbox：每步留痕，不可篡改，还要先拦住不该做的命令](../../../notes/learn-workbuddy/s23-audit-sandbox.md)  
> **上游教案**：[learn-workbuddy s23](https://github.com/adongwanai/learn-workbuddy/tree/main/s23_audit_sandbox)

![macOS 沙盒安全分层](./images/sandbox-layers.svg)

## 今日目标

事前沙盒与事后审计分工；SHA256 哈希链构造（`sort_keys=True` + `prev_hash`）与 JSONL 按天追加；删尾漏洞与 `head.json` / 远端 WORM 锚点；命令安全六级分类、路径边界正则与字符串匹配的误拦/漏拦；个人文件保护规则与三段审计；macOS 三层安全架构与 `SandboxHelper`（`realpath` + 斜杠边界）。

## 代码架构图

```mermaid
flowchart LR
    A["Tool Command"] --> B["Sandbox Policy"]
    B --> C["Audit Entry"]
    C --> D["Execution Gate"]
    D --> E["Verifiable Log"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 REPL：`/sh <命令>` `/audit` `/chain` `/verify`） |
| `images/sandbox-layers.svg` | macOS 三层沙盒架构示意（`sandbox-layers-en.svg` 为英文版） |

教学审计目录默认写在 `~/.learn_workbuddy/audit-log/`，可用环境变量 `WORKBUDDY_HOME` 指定目录；它不是真实的 `~/.workbuddy`。

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s23_audit_sandbox/code.py --demo` | 章序：hash-chain audit log / command safety classifier / sandbox policy |
| 2 | `python s23_audit_sandbox/code.py` → `/sh echo hi` → `/sh echo bye` | 命令正常执行，各写 `command_execute` 与 `command_result` 共 2 条 |
| 3 | `/sh rm -rf /tmp/test` → `/audit` | 命令被沙盒拦截，写入 1 条 `sandbox_block (blocked)` |
| 4 | `/chain` → `/verify` | 每条 `prev` 等于上一条 `hash`；`/verify` 显示 `✓ 审计链完整` |
| 5 | 退出后修改当日 `.jsonl` 中某条 `result` 或删掉最后一行，再运行 `/verify` | 改动或删尾均被检出，显示 `✗ 审计链断裂` |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s23_audit_sandbox/code.py --demo
python s23_audit_sandbox/code.py
# 交互：/sh <命令> · /audit · /chain · /verify · q
```

## 验收标准

- `--demo` 退出码 0（离线，无需 Key）
- 能说出：为什么审计与沙盒缺一不可；单条哈希为何防不住篡改而哈希链可以
- 能说明：为什么哈希链自身防不了「删尾」，`head.json` 记了哪两个字段，生产锚点为何要放本机之外
- 能指出：字符串匹配为何会误拦/漏拦；`SandboxHelper` 里 `realpath` 与斜杠边界各防什么绕过
