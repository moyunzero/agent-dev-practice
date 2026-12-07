# s22 — Automation Scheduler

> **状态**：`available`  
> **长文**：[Automation Scheduler：到点自动跑，不需要人推](../../../notes/learn-workbuddy/s22-automation-scheduler.md)  
> **上游教案**：[learn-workbuddy s22](https://github.com/adongwanai/learn-workbuddy/tree/main/s22_automation_scheduler)

![自动化调度器](./images/automation-scheduler.svg)

## 今日目标

调度状态落盘；once / recurring 与三张表分工；RRULE 规则与 `next_run` 结果；到期三条件；执行留痕（`running` → `success` / `failed`）；软删除、暂停与恢复各改哪个字段；误区与边界（重入、失败不重试、恢复后时刻变化、`valid_*` 窗口）。

## 代码架构图

```mermaid
flowchart LR
    A["Schedule Rule"] --> B["Job Store"]
    B --> C["Tick Runner"]
    C --> D["Agent Invocation"]
    D --> E["Run History"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 REPL：`/create` `/list` `/run` `/history` `/pause` `/resume` `/delete` `/view`） |
| `images/automation-scheduler.svg` | 调度器示意（`automation-scheduler-en.svg` 为英文版） |

教学库默认写在 `~/.learn_workbuddy/`，可用环境变量 `WORKBUDDY_HOME` 指定目录；它不是真实的 `~/.workbuddy`。

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s22_automation_scheduler/code.py --demo` | 章序：RRULE scheduling / run history / runtime state |
| 2 | `python s22_automation_scheduler/code.py` → `/create` 建一个 once 与一个 recurring | `/list` 两行，类型与下次运行正确 |
| 3 | `/run` | 到期任务被执行；无 Key 时显示 `失败`，一次性任务变为 `PAUSED` |
| 4 | `/history <id>` | 每次执行一行 `Run #N \| 时间 \| status` |
| 5 | `/pause <id>` → `/list` → `/resume <id>` → `/list` | 暂停后下次运行为 `-`；恢复后从恢复时刻重新计算 |
| 6 | `/delete <id>` → `/list` → `/view <id>` | 列表与查看都看不到，数据库里仍有这一行 |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s22_automation_scheduler/code.py --demo
python s22_automation_scheduler/code.py
# 交互：/create · /list · /run · /history · /pause · /resume · /delete · /view · q
```

## 验收标准

- `--demo` 退出码 0（离线，无需 Key）
- 能说出：调度状态为什么落盘；RRULE 与 `next_run` 的区别；到期三条件
- 能说明：执行后 recurring 与 once 的 `next_run` 怎么变；软删除为什么不用 `DELETE FROM`
- 能指出：恢复后时刻会变；`ACTIVE` 不等于会跑；`valid_*` 窗口的 `IS NULL OR` 不能省
