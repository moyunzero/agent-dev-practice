# s21 — SQLite Database

> **状态**：`available`  
> **长文**：[SQLite Database：会话要持久，用量要追踪](../../../notes/learn-workbuddy/s21-sqlite-database.md)  
> **上游教案**：[learn-workbuddy s21](https://github.com/adongwanai/learn-workbuddy/tree/main/s21_sqlite_database)

![SQLite 数据库架构](./images/sqlite-schema.svg)

## 今日目标

为何 SQLite + WAL（`-wal` / `-shm`、读写不互斥）；三条 PRAGMA；7 张表分工；JSONL 存事件流、SQLite 存索引/状态/统计；会话 CRUD 与软删除；`usage_tracking` / `tool_usage` 追踪；三条常见误区（含 `migration_meta`）；生产 `better-sqlite3` 对照；练习：`tags` 列、`export_session`、`daily_usage_report`。

## 代码架构图

```mermaid
flowchart LR
    A["Runtime Event"] --> B["SQLite Repository"]
    B --> C["Session/Usage Tables"]
    C --> D["Query Layer"]
    D --> E["Dashboard/API"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 `/tables` `/demo-db` `/sessions` `/stats` `/tools` `/archive`） |
| `images/sqlite-schema.svg` | 数据库架构示意（`sqlite-schema-en.svg` 为英文版） |

教学库默认写在 `tracks/harness/.learn_workbuddy/`，可用环境变量 `WORKBUDDY_HOME` 指定目录；它不是真实的 `~/.workbuddy`。

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s21_sqlite_database/code.py --demo` | 章序：SQLite WAL / session metadata / usage tracking |
| 2 | `python s21_sqlite_database/code.py` → `/tables` | `journal_mode=wal` + 表名 |
| 3 | `/demo-db` → `/sessions` | 种子数据；标题 `Offline demo session` |
| 4 | `/stats` · `/tools` | 用量行（Input/Output/Cost/Calls）；`bash` 调用次数 |
| 5 | `/archive`（可选） | 软删除：`status=archived` |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s21_sqlite_database/code.py --demo
python s21_sqlite_database/code.py
# 交互：/tables · /demo-db · /sessions · /stats · /tools · /archive · q
```

## 验收标准

- `--demo` 退出码 0（Mock，无需 Key）
- 能说出：为何 SQLite + WAL；三条 PRAGMA 各管什么；JSONL 与 SQLite 的分工
- 能说明：软删除只改 `status`；每次 API 调用后写 `usage_tracking`
