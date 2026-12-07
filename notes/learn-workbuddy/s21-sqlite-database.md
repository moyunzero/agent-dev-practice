# SQLite Database：会话要持久，用量要追踪

> *「会话要持久，用量要追踪」——SQLite WAL 模式，7 张表，一切状态皆可恢复。*
>
> **Harness 层**：持久化 — agent 的记忆不只在上下文窗口里，还在磁盘上。

到 s20，agent 能把成果交到用户眼前了。但关掉终端再打开，上下文窗口里的消息全没了；这个月花了多少钱、昨天的会话在哪，都无从查起。本章把**会话元数据和用量**落到磁盘：一个 `.db` 文件，开 WAL 模式，7 张表，各管一摊。

> 配图：`images/s21-sqlite-database.svg`（英文版 `images/s21-sqlite-database-en.svg`）

![SQLite 数据库架构](images/s21-sqlite-database.svg)

## 你将会得到什么

1. 为什么桌面 agent 需要数据库，为什么选 SQLite 而不是 PostgreSQL / MongoDB  
2. WAL 模式：`-wal` / `-shm` 两个文件、读写不互斥、三条 PRAGMA 各管什么  
3. 7 张表的分工，以及 **JSONL = 事件流，SQLite = 索引 / 状态 / 统计**  
4. 会话 CRUD、软删除（永不 `DELETE FROM` 自动化）  
5. 用量追踪（`usage_tracking`）+ 工具统计（`tool_usage`）+ 月成本查询  
6. 三条常见误区（大文本塞库 / 无 `migration_meta` / 只靠文件夹）与生产对照（`better-sqlite3`）  
7. 三道练习：`tags` 列、`export_session`、`daily_usage_report`；串到 s22 定时任务  

---

## 零基础名词表

### SQLite

| 层 | 说明 |
|----|------|
| **是什么** | 一个「嵌在程序里的数据库」：数据全在**一个文件**里（`workbuddy.db`），不用另装、另启动数据库服务 |
| **在本文干什么** | 存会话标题、状态、用量、自动化定义等**结构化**数据 |
| **怎么区分** | ≠ PostgreSQL / MongoDB（要单独的服务进程，桌面应用不该依赖） |

### WAL（Write-Ahead Log，预写日志）

| 层 | 说明 |
|----|------|
| **是什么** | SQLite 的一种写入方式：新写入先**追加**到 `-wal` 文件，而不是直接改主库 |
| **在本文干什么** | 让「agent 在写消息」和「界面在读会话列表」可以同时进行 |
| **怎么区分** | ≠ 默认的回滚日志（写时锁主库，读者要等）；WAL 仍然**同一时刻只有一个写入者** |

### PRAGMA

| 层 | 说明 |
|----|------|
| **是什么** | SQLite 的「设置开关」命令，用来改数据库的行为 |
| **在本文干什么** | 三条：`journal_mode=WAL`、`synchronous=NORMAL`、`foreign_keys=ON` |
| **怎么区分** | ≠ 普通 SQL 查询；它改的是数据库本身的工作方式 |

### JSONL transcript

| 层 | 说明 |
|----|------|
| **是什么** | 一行一个 JSON 事件的文本文件，记录完整对话过程（用户说了什么、模型回了什么、工具输出） |
| **在本文干什么** | 存**完整原文**，只追加、好回放 |
| **怎么区分** | ≠ SQLite：JSONL 管「原文」，SQLite 管「索引、状态、统计」 |

### 软删除（soft delete）

| 层 | 说明 |
|----|------|
| **是什么** | 不真正删除一行，只把 `status` 改成 `archived` / `deleted` |
| **在本文干什么** | 列表查询过滤掉这些行，但数据仍在磁盘上，可恢复 |
| **怎么区分** | ≠ `DELETE FROM`（真删，找不回） |

### migration_meta

| 层 | 说明 |
|----|------|
| **是什么** | 一张「记录当前表结构版本、已执行过哪些迁移」的小表 |
| **在本文干什么** | 教学版**没有实现**，只作概念：表结构要升级时，靠它知道从哪一版升到哪一版 |
| **怎么区分** | ≠ 业务表；它不存会话/用量，只存「结构演进到哪了」 |

### 外键（FOREIGN KEY）

| 层 | 说明 |
|----|------|
| **是什么** | 一列的值必须指向另一张表里**真实存在**的行 |
| **在本文干什么** | `messages.session_id` 必须指向 `sessions.id`，不能出现「孤儿消息」 |
| **怎么区分** | SQLite 默认**不检查**，必须 `PRAGMA foreign_keys=ON` 才生效 |

---

## 心智总图

```text
Agent loop 每一轮
    → 写 messages（教学版）/ 事件进 JSONL（生产）
    → 每次 API 调用后 track_usage → usage_tracking 一行
    → 每次工具调用 record_tool_call → tool_usage 计数 +1
    → 会话列表、设置页读 sessions / usage_tracking / tool_usage
关掉应用 → 数据在 workbuddy.db（+ -wal / -shm）→ 再打开可恢复
```

```mermaid
flowchart LR
    A["Runtime Event"] --> B["SQLite Repository"]
    B --> C["Session/Usage Tables"]
    C --> D["Query Layer"]
    D --> E["Dashboard/API"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

口诀：**SQLite 存索引状态统计，JSONL 存完整原文；WAL 让读写不互相挡；删除只改 status，永不真删。**

---

## 环境准备与真跑

```bash
cd learn-workbuddy-main
source .venv/bin/activate
python s21_sqlite_database/code.py --demo
python s21_sqlite_database/code.py
# 交互：/tables · /demo-db · /sessions · /stats · /tools · /archive · q
```

| 命令 | 期望 |
|------|------|
| `--demo` | 章序含 SQLite WAL database / session metadata / usage tracking |
| `/tables` | `journal_mode=wal` + 业务表名 |
| `/demo-db` | `Seeded: 2 messages, 1 usage row, 1 tool_usage(bash)` |
| `/sessions` | 看到标题 `Offline demo session` |
| `/stats` | 模型行：Input / Output / Cost / Calls |
| `/tools` | `bash` 调用次数 |
| `/archive` | 会话软删除（`status=archived`），退出 REPL |

自然语言调模型可选；离线硬观察面是上面这些斜杠命令。

### 新手坑：`PermissionError` 写不进 `~/.learn_workbuddy`

| | |
|--|--|
| **现象** | 启动就报 `Operation not permitted`，进不去 `s21 >>` |
| **原因** | 沙盒环境不允许写用户主目录 |
| **改法** | 教学脚本默认把库放在 `learn-workbuddy-main/.learn_workbuddy/`；也可用环境变量 `WORKBUDDY_HOME` 指定目录 |

### 新手坑：自然语言一打就退出 / 提示要 MODEL_ID

| | |
|--|--|
| **现象** | 输入一句话，提示 `[offline] 自然语言需配置 MODEL_ID` |
| **原因** | 调模型需要 Key，离线模式只支持斜杠命令 |
| **改法** | 先用 `/demo-db` `/sessions` `/stats` `/tools` `/tables` 观察；要真聊再配 `.env` |

### 新手坑：把教学库当成真实 `~/.workbuddy`

| | |
|--|--|
| **现象** | 以为改了教学库就改了真实应用数据 |
| **原因** | 教学库在沙盒 `.learn_workbuddy/`，生产路径是 `~/.workbuddy/workbuddy.db` |
| **改法** | 记住：同一套表结构、同样的 PRAGMA，但**不是同一个文件** |

---

## 为什么要数据库：问题与选型

Agent loop 跑完一轮，上下文窗口里的消息就是全部状态。关掉终端，一切消失。CLI 工具可以接受——用完即走。但桌面 AI 助手是**常驻**的，用户期望：

- 昨天的会话能继续聊  
- 上周创建的定时任务还在跑  
- 这个月花了多少 token、多少钱，一目了然  
- 自动化的运行历史可查  

这些都指向同一个答案：需要数据库。

WorkBuddy 选 **SQLite**，不是 PostgreSQL，不是 MongoDB。原因：桌面应用不该依赖外部数据库服务。一个 `.db` 文件，零配置，随应用启动而可用。

| 设计决策 | 选择 | 原因 |
|---------|------|------|
| 数据库引擎 | SQLite | 嵌入式，零配置，单文件 |
| 并发模式 | WAL | 读写不互斥 |
| 表数量 | 7 张 | 各司其职，不冗余 |
| 删除策略 | 软删除 | 数据不可丢失，可恢复 |
| 文件位置 | `~/.workbuddy/` | 用户级目录，跨应用版本持久 |

---

## WAL 模式与三条 PRAGMA

### 目录里多出的三个文件

```text
~/.workbuddy/
  workbuddy.db          ← 主数据库文件
  workbuddy.db-wal      ← Write-Ahead Log（新写入先追加到这里）
  workbuddy.db-shm      ← 共享内存索引（帮读者快速定位 WAL 内容）
```

**默认模式（回滚日志）**：写之前先备份旧数据，写时锁住主库，读者只能等。

**WAL 模式**：写入追加到 `-wal`，主库文件不动；读者读「主库 + WAL 里已提交的内容」。读和写可以同时进行。

```text
默认（回滚日志）：写 → 锁主库 → 读者等待
WAL：           写 → 追加到 -wal → 读者照常读
```

WorkBuddy 的 agent loop 在写会话消息的同时，UI 还要读会话列表——这种并发需求就是选 WAL 的原因。

> **边界**：WAL 只让「读不被写挡住」，**同一时刻仍然只有一个写入者**。代价是目录里多了 `-wal` 和 `-shm`。

### 三条 PRAGMA（真实代码）

```python
def _init_pragmas(self):
    """Enable WAL mode for concurrent read/write."""
    self.db.execute("PRAGMA journal_mode=WAL")
    self.db.execute("PRAGMA synchronous=NORMAL")
    self.db.execute("PRAGMA foreign_keys=ON")
    # WAL creates -wal and -shm files alongside the main .db file
```

| PRAGMA | 管什么 | 一句话 | 对照本项目 |
|--------|--------|--------|-----------|
| `journal_mode=WAL` | **怎么写入** | 追加到 `-wal`，读写不互斥 | `/tables` 会打印 `journal_mode=wal` |
| `synchronous=NORMAL` | **多久真正刷到磁盘** | WAL 下只在 checkpoint 时刷盘；极端断电可能丢最近几次已提交操作，但库不会坏 | 比 `FULL` 快，桌面应用够用 |
| `foreign_keys=ON` | **关联关系检查** | 往不存在的会话里插消息会被拒绝 | `messages.session_id` → `sessions.id` |

`synchronous` 两档对比：

| 值 | 行为 | 取舍 |
|----|------|------|
| `FULL` | 每次提交都刷盘 | 最稳，慢 |
| `NORMAL`（WAL 下） | 只在 checkpoint 时刷盘 | 更快，极端断电可能丢最后几笔 |

---

## 七张表的分工

```text
┌─────────────────────────────────────────────────────┐
│                  workbuddy.db                        │
├──────────────┬──────────────────────────────────────┤
│ sessions     │ 会话元数据: cwd, title, model, mode   │
├──────────────┼──────────────────────────────────────┤
│ messages     │ 会话消息: role, content, tool_calls   │
├──────────────┼──────────────────────────────────────┤
│ automations  │ 自动化定义: prompt, rrule, status     │
├──────────────┼──────────────────────────────────────┤
│ auto_runtime │ 运行时状态: last_run, next_run        │
├──────────────┼──────────────────────────────────────┤
│ auto_runs    │ 执行历史: started, completed, output  │
├──────────────┼──────────────────────────────────────┤
│ tool_usage   │ 工具用量: tool_name, call_count       │
├──────────────┼──────────────────────────────────────┤
│ usage_track  │ Token 追踪: input, output, cost       │
└──────────────┴──────────────────────────────────────┘
```

> `/tables` 里还会看到 `sqlite_sequence`——那是 SQLite 为 `AUTOINCREMENT` 自动建的内部表，**不是**业务表。

### 完整建表代码

**sessions** — 每个会话一行（本章的锚点表）：

```python
self.db.execute("""
    CREATE TABLE IF NOT EXISTS sessions (
        id          TEXT PRIMARY KEY,
        cwd         TEXT NOT NULL,
        title       TEXT DEFAULT 'New Session',
        status      TEXT DEFAULT 'active',
        mode        TEXT DEFAULT 'code',
        model       TEXT,
        expert_id   TEXT,
        created_at  TEXT NOT NULL,
        updated_at  TEXT NOT NULL
    )
""")
```

**messages** — 全部会话的消息：

```python
self.db.execute("""
    CREATE TABLE IF NOT EXISTS messages (
        id          INTEGER PRIMARY KEY AUTOINCREMENT,
        session_id  TEXT NOT NULL,
        role        TEXT NOT NULL,
        content     TEXT,
        tool_calls  TEXT,
        created_at  TEXT NOT NULL,
        FOREIGN KEY (session_id) REFERENCES sessions(id)
    )
""")
```

**automations / automation_runtime_state / automation_runs** — 定时任务三件套（s22 详述）：

```python
self.db.execute("""
    CREATE TABLE IF NOT EXISTS automations (
        id              TEXT PRIMARY KEY,
        name            TEXT NOT NULL,
        prompt          TEXT NOT NULL,
        schedule_type   TEXT NOT NULL,
        rrule           TEXT,
        scheduled_at    TEXT,
        status          TEXT DEFAULT 'ACTIVE',
        valid_from      TEXT,
        valid_until     TEXT,
        cwds            TEXT,
        expert_id       TEXT,
        model_id        TEXT,
        connector_ids   TEXT,
        created_at      TEXT NOT NULL,
        updated_at      TEXT NOT NULL
    )
""")

self.db.execute("""
    CREATE TABLE IF NOT EXISTS automation_runtime_state (
        automation_id  TEXT PRIMARY KEY,
        last_run       TEXT,
        next_run       TEXT,
        last_status    TEXT,
        FOREIGN KEY (automation_id) REFERENCES automations(id)
    )
""")

self.db.execute("""
    CREATE TABLE IF NOT EXISTS automation_runs (
        id              INTEGER PRIMARY KEY AUTOINCREMENT,
        automation_id   TEXT NOT NULL,
        started_at      TEXT NOT NULL,
        completed_at    TEXT,
        status          TEXT,
        output          TEXT,
        FOREIGN KEY (automation_id) REFERENCES automations(id)
    )
""")
```

**tool_usage / usage_tracking** — 工具计数与 token 成本：

```python
self.db.execute("""
    CREATE TABLE IF NOT EXISTS tool_usage (
        id          INTEGER PRIMARY KEY AUTOINCREMENT,
        session_id  TEXT NOT NULL,
        tool_name   TEXT NOT NULL,
        call_count  INTEGER DEFAULT 0,
        token_usage INTEGER DEFAULT 0,
        updated_at  TEXT NOT NULL,
        FOREIGN KEY (session_id) REFERENCES sessions(id)
    )
""")

self.db.execute("""
    CREATE TABLE IF NOT EXISTS usage_tracking (
        id                      INTEGER PRIMARY KEY AUTOINCREMENT,
        session_id              TEXT NOT NULL,
        model                   TEXT NOT NULL,
        input_tokens            INTEGER DEFAULT 0,
        output_tokens           INTEGER DEFAULT 0,
        cache_creation_tokens   INTEGER DEFAULT 0,
        cache_read_tokens       INTEGER DEFAULT 0,
        cost                    REAL DEFAULT 0.0,
        created_at              TEXT NOT NULL,
        FOREIGN KEY (session_id) REFERENCES sessions(id)
    )
""")
```

> 属性速读：`id TEXT PRIMARY KEY` 是会话唯一编号；`status` 决定软删除；`created_at` / `updated_at` 是 ISO 时间字符串，后面按日分组靠它；`cost REAL` 是这一次 API 调用折算的金额。

---

## JSONL 与 SQLite 怎么分工

```text
JSONL 文件：一行一个事件，完整原文（用户说了什么、模型回了什么、工具输出）
SQLite：    sessions 记标题、时间、状态；usage_tracking 记 token 和费用
```

| 场景 | 去哪里查 |
|------|----------|
| 「这个会话花了多少钱？」 | `usage_tracking`（按 `session_id` 汇总 `cost`） |
| 「会话列表里显示什么标题？」 | `sessions` |
| 「当时聊天的完整原文？」 | JSONL transcript |
| 「JSONL 被误删了，还剩什么？」 | 标题（`sessions`）和花费（`usage_tracking`）还在；**完整原文恢复不了** |

为什么原文不全塞 SQLite：

- **文件会越积越大**：每次对话都加长，`.db` 膨胀，备份、迁移变慢  
- **JSONL 是追加写**：写新消息就是往末尾加一行，不用改老数据  
- **好查好恢复**：出问题时直接打开文件就能看到整段过程  

> **诚实说明**：这份教学代码为了离线好跑，`messages` 表也存了 `content`（`/demo-db` 就写它）。真实设计里完整事件流走 JSONL，`messages` 表更偏索引角色。笔记里把「教学简化」和「生产分工」分开记。

---

## 会话 CRUD 与软删除

```python
def create_session(self, cwd: str, model: str) -> str:
    sid = f"sess_{int(time.time() * 1000)}"
    now = datetime.now().isoformat()
    self.db.execute(
        "INSERT INTO sessions (id, cwd, title, status, mode, model, created_at, updated_at) "
        "VALUES (?, ?, 'New Session', 'active', 'code', ?, ?, ?)",
        (sid, cwd, model, now, now)
    )
    self.db.commit()
    return sid

def update_session_title(self, sid: str, title: str):
    now = datetime.now().isoformat()
    self.db.execute(
        "UPDATE sessions SET title=?, updated_at=? WHERE id=?",
        (title, now, sid)
    )
    self.db.commit()

def list_sessions(self, status: str = "active"):
    rows = self.db.execute(
        "SELECT id, title, cwd, model, updated_at FROM sessions "
        "WHERE status=? ORDER BY updated_at DESC",
        (status,)
    ).fetchall()
    return [dict(r) for r in rows]

def archive_session(self, sid: str):
    """Soft delete: mark as archived, never DELETE FROM."""
    now = datetime.now().isoformat()
    self.db.execute(
        "UPDATE sessions SET status='archived', updated_at=? WHERE id=?",
        (now, sid)
    )
    self.db.commit()
```

逐个函数说白话：

| 函数 | 干什么 | 关键点 |
|------|--------|--------|
| `create_session` | 新建一行会话，初始标题 `New Session` | `status` 初始为 `active` |
| `update_session_title` | 改标题并刷新 `updated_at` | 第一句用户输入会被自动设为标题 |
| `list_sessions` | 按状态过滤，最近更新的排前面 | `WHERE status=?`，已归档的不会出现 |
| `archive_session` | 把 `status` 改成 `archived` | **只 `UPDATE`，从不 `DELETE FROM`** |

软删除的核心：**数据仍在磁盘上，只是列表查询过滤掉**。

### 保存与读取消息

```python
def save_message(self, sid: str, role: str, content: str, tool_calls: str = None):
    now = datetime.now().isoformat()
    self.db.execute(
        "INSERT INTO messages (session_id, role, content, tool_calls, created_at) "
        "VALUES (?, ?, ?, ?, ?)",
        (sid, role, content, tool_calls, now)
    )
    self.db.commit()

def get_messages(self, sid: str):
    rows = self.db.execute(
        "SELECT role, content FROM messages WHERE session_id=? ORDER BY id",
        (sid,)
    ).fetchall()
    return [dict(r) for r in rows]
```

### 自动化的软删除（生产对照）

WorkBuddy 的 `automation_update`（`mode="delete"`）同样是标记状态，不真删：

```javascript
// 实际模式：标记 status 而非 DELETE
db.prepare(
  "UPDATE automations SET status = 'deleted', updated_at = ? WHERE id = ?"
).run(new Date().toISOString(), automationId);
```

删除后 `list` / `view` 查询过滤掉：

```javascript
const automations = db.prepare(
  "SELECT * FROM automations WHERE status != 'deleted' ORDER BY updated_at DESC"
).all();
```

核心安全原则：**永远不用 `DELETE FROM` 或 `rm` 删除自动化，只标记为已删除。**

---

## 用量追踪与工具统计

每次 API 调用后，把 token 用量写进 `usage_tracking`：

```python
def track_usage(self, sid: str, model: str, usage_obj):
    """Record token usage and cost after each API call."""
    cost = self._calc_cost(model, usage_obj)
    now = datetime.now().isoformat()
    self.db.execute(
        "INSERT INTO usage_tracking "
        "(session_id, model, input_tokens, output_tokens, "
        " cache_creation_tokens, cache_read_tokens, cost, created_at) "
        "VALUES (?,?,?,?,?,?,?,?)",
        (sid, model,
         getattr(usage_obj, 'input_tokens', 0),
         getattr(usage_obj, 'output_tokens', 0),
         getattr(usage_obj, 'cache_creation_input_tokens', 0),
         getattr(usage_obj, 'cache_read_input_tokens', 0),
         cost, now)
    )
    self.db.commit()

def _calc_cost(self, model: str, usage) -> float:
    """Simplified cost calculation (per 1M tokens)."""
    rates = {
        "claude-sonnet-4-20250514": {"input": 3.0, "output": 15.0},
        "claude-opus-4-20250514": {"input": 15.0, "output": 75.0},
    }
    rate = rates.get(model, {"input": 3.0, "output": 15.0})
    inp = getattr(usage, 'input_tokens', 0)
    out = getattr(usage, 'output_tokens', 0)
    return (inp / 1_000_000 * rate["input"]) + (out / 1_000_000 * rate["output"])
```

白话：**每调一次模型，就记一行**：用了多少 token，按单价折算成多少钱。`/demo-db` 用 `_FakeUsage(1200, 350)` 模拟一次调用，`/stats` 会看到约 `$0.0089`（跑两遍 `/demo-db` 则 Calls=2、累计约 `$0.0177`）。

汇总统计：

```python
def get_usage_stats(self, sid: str = None):
    if sid:
        rows = self.db.execute(
            "SELECT model, SUM(input_tokens) as inp, SUM(output_tokens) as out, "
            "SUM(cost) as cost, COUNT(*) as calls "
            "FROM usage_tracking WHERE session_id=? GROUP BY model",
            (sid,)
        ).fetchall()
    else:
        rows = self.db.execute(
            "SELECT model, SUM(input_tokens) as inp, SUM(output_tokens) as out, "
            "SUM(cost) as cost, COUNT(*) as calls "
            "FROM usage_tracking GROUP BY model"
        ).fetchall()
    return [dict(r) for r in rows]
```

查询某月总开销的思路（README 示例）：

```python
def monthly_cost(year_month="2026-07"):
    row = db.execute(
        "SELECT SUM(cost), SUM(input_tokens), SUM(output_tokens) "
        "FROM usage_tracking WHERE created_at LIKE ?",
        (f"{year_month}%",)
    ).fetchone()
    return {"cost": row[0] or 0, "input": row[1] or 0, "output": row[2] or 0}
```

> `created_at` 是 `2026-07-15T…` 这样的 ISO 字符串，所以 `LIKE '2026-07%'` 就能圈出整个月。

### 工具用量

```python
def record_tool_call(self, sid: str, tool_name: str):
    now = datetime.now().isoformat()
    existing = self.db.execute(
        "SELECT id, call_count FROM tool_usage WHERE session_id=? AND tool_name=?",
        (sid, tool_name)
    ).fetchone()
    if existing:
        self.db.execute(
            "UPDATE tool_usage SET call_count=?, updated_at=? WHERE id=?",
            (existing["call_count"] + 1, now, existing["id"])
        )
    else:
        self.db.execute(
            "INSERT INTO tool_usage (session_id, tool_name, call_count, token_usage, updated_at) "
            "VALUES (?, ?, 1, 0, ?)",
            (sid, tool_name, now)
        )
    self.db.commit()
```

`usage_tracking` 是「一次调用一行」；`tool_usage` 是「会话 + 工具名 → 累计次数」，已有就 `+1`，没有就新建。

### 与 agent loop 的集成点

```python
# Track usage after each API call
db.track_usage(session_id, MODEL, response.usage)
cost = db._calc_cost(MODEL, response.usage)
total_cost += cost

# Save assistant message to DB
text_parts = []
for block in response.content:
    if getattr(block, 'type', None) == 'text':
        text_parts.append(block.text)
db.save_message(session_id, "assistant", "\n".join(text_parts))
```

```python
for block in response.content:
    if block.type == "tool_use":
        # Record tool call in DB
        db.record_tool_call(session_id, block.name)
```

---

## 生产对照：`better-sqlite3` 与设置页

> 基于桌面 agent harness 可观察行为抽象出的 clean-room 对照。

生产 Sidecar 启动时初始化数据库连接：

```javascript
// 简化的初始化模式
const db = new Database(path.join(homeDir, '.workbuddy', 'workbuddy.db'));
db.pragma('journal_mode = WAL');
db.pragma('synchronous = NORMAL');
```

WorkBuddy 使用 `better-sqlite3`（同步接口，比 `node-sqlite3` 快 4–5 倍），在主线程同步操作；因为 WAL 下操作极快，不阻塞 UI。

设置页读取 `usage_tracking` 表，展示按月 / 按会话的 token 消耗和成本；每条 API 响应的 `usage` 实时写入。

---

## 代码 walkthrough（六步）

| # | 步骤 | 对应代码 |
|---|------|----------|
| 1 | 初始化 WAL 模式 | `WorkBuddyDB.__init__` → `_init_pragmas` |
| 2 | 创建 7 张表 | `_init_tables` |
| 3 | 会话 CRUD（创建 / 列表 / 归档） | `create_session` `list_sessions` `archive_session` |
| 4 | 用量追踪 | `track_usage` `_calc_cost` `get_usage_stats` |
| 5 | 工具用量统计 | `record_tool_call` `get_tool_stats` |
| 6 | Agent loop 集成 | `agent_loop` 里每轮写库 |

教学版库路径默认放沙盒，可用 `WORKBUDDY_HOME` 覆盖：

```python
if not os.environ.get("WORKBUDDY_HOME"):
    os.environ["WORKBUDDY_HOME"] = str(_WB_ROOT / ".learn_workbuddy")

DB_DIR = tutorial_workbuddy_home()
DB_DIR.mkdir(parents=True, exist_ok=True)
DB_PATH = DB_DIR / "workbuddy.db"
```

离线种子命令（`/demo-db`），用来在没有 Key 时观察 sessions / usage / tools：

```python
if query == "/demo-db":
    db.save_message(session_id, "user", "demo: list project files")
    db.save_message(session_id, "assistant", "demo reply: here is a short answer")
    db.track_usage(session_id, offline_model, _FakeUsage(1200, 350))
    db.record_tool_call(session_id, "bash")
    db.update_session_title(session_id, "Offline demo session")
    print("  Seeded: 2 messages, 1 usage row, 1 tool_usage(bash)")
```

---

## 常见误区

| 误区 | 后果 | 正确做法 |
|------|------|----------|
| 把所有大文本塞 SQLite | 数据库膨胀、难迁移 | 原文放 JSONL，SQLite 只存索引 / 状态 / 统计 |
| 没有 `migration_meta` | schema 演进很痛苦（不知道老库到哪一版） | 记录当前版本和已执行迁移 |
| 只靠文件夹存状态 | 很难做列表、搜索、统计 | 用表存结构化状态 |

---

## 练习（README 三题，设计参考写法）

下面三段代码已在内存库上验证过可运行。**R1 / R2 / R3 是练习设计，不在 `code.py` 里**，需要自己动手并入。

### R1：`sessions` 加 `tags` 列并按 tag 过滤

思路：`tags` 存 JSON 数组字符串，默认 `'[]'`；过滤时用 Python 解析（坏 JSON 兜底成空列表），或用 SQLite 的 `json_each`。

```python
db.execute("ALTER TABLE sessions ADD COLUMN tags TEXT DEFAULT '[]'")

def list_sessions_by_tag(tag, status="active"):
    rows = db.execute(
        "SELECT id, title, tags FROM sessions WHERE status=? ORDER BY updated_at DESC",
        (status,)
    ).fetchall()
    out = []
    for r in rows:
        try:
            tags = json.loads(r["tags"] or "[]")
        except json.JSONDecodeError:
            tags = []          # 坏数据不崩，当作没有标签
        if tag in tags:
            out.append(dict(r))
    return out
```

SQL 版（需要 SQLite 带 JSON1，常见构建默认有）：

```sql
SELECT s.id FROM sessions s, json_each(s.tags) t WHERE t.value = ?;
```

### R2：`export_session(sid)` 导出消息 JSON

思路：读 `sessions` 拿标题，读 `messages` 拿消息，拼成一个 dict 再 `json.dump`。

```python
def export_session(sid):
    s = db.execute("SELECT id, title FROM sessions WHERE id=?", (sid,)).fetchone()
    if not s:
        raise ValueError(sid)
    msgs = db.execute(
        "SELECT role, content, created_at FROM messages WHERE session_id=? ORDER BY id",
        (sid,)
    ).fetchall()
    return {
        "session_id": s["id"],
        "title": s["title"],
        "exported_at": datetime.now().isoformat(),
        "messages": [dict(m) for m in msgs],
    }
```

### R3：`daily_usage_report()` 近 7 天聚合

思路：读 `usage_tracking`，用 `substr(created_at,1,10)` 截出日期做 `GROUP BY`，求和 token 和成本；没数据的日子在 Python 里补零。

```python
def daily_usage_report(days=7):
    start = (datetime.now() - timedelta(days=days - 1)).date().isoformat()
    rows = db.execute(
        "SELECT substr(created_at,1,10) AS day, "
        "SUM(input_tokens) AS inp, SUM(output_tokens) AS out, "
        "SUM(cost) AS cost, COUNT(*) AS calls "
        "FROM usage_tracking WHERE substr(created_at,1,10) >= ? "
        "GROUP BY day ORDER BY day DESC",
        (start,)
    ).fetchall()
    by = {r["day"]: dict(r) for r in rows}
    report = []
    for i in range(days):
        d = (datetime.now() - timedelta(days=i)).date().isoformat()
        report.append(by.get(d, {"day": d, "inp": 0, "out": 0, "cost": 0.0, "calls": 0}))
    return report
```

> SQL 的 `GROUP BY` 只会返回「有数据的日子」，所以**补零要在 Python 里做**，否则报表会缺天。

---

## 面试自问自答

### 1. 为什么桌面 Harness 选 SQLite + WAL？

桌面应用不该依赖外部数据库服务；SQLite 是单文件、零配置。默认回滚日志写时会挡住读，而 agent 写消息时 UI 还要读列表，所以开 WAL，让读不被写挡住。WAL 下同一时刻仍只有一个写入者，且多出 `-wal` / `-shm` 两个文件。

### 2. 三条 PRAGMA 各干什么？

`journal_mode=WAL` 管怎么写；`synchronous=NORMAL` 管多久刷盘（WAL 下 checkpoint 时刷，快，极端断电可能丢最后几笔但库不坏）；`foreign_keys=ON` 管外键检查（SQLite 默认不查）。

### 3. `sessions` 和 `usage_tracking` 各存什么？

`sessions` 一行一个会话的元数据（标题、状态、cwd、模型、时间）；`usage_tracking` 一次 API 调用一行（token、cost、时间）。

### 4. JSONL 和 SQLite 怎么分工？

JSONL 存完整事件流原文；SQLite 存索引、状态、统计。JSONL 丢了，标题和花费还在，原文恢复不了。

### 5. 软删除原则是什么？

只把 `status` 改成 `archived` / `deleted`，列表查询过滤；永不 `DELETE FROM` 自动化。

### 6. 每次 API 调用后写哪张表？

`usage_tracking`（`track_usage`）；若有工具调用，再写 `tool_usage`（`record_tool_call`）。

### 7. 没有 `migration_meta` 会怎样？

表结构一升级，就分不清老库在哪一版、哪些迁移已跑过，演进很痛苦。

---

## 边界与下一课

- 不展开：完整 migration 框架实现、真实 RRULE 调度（留给 s22）、生产 sidecar 全量 schema 迁移工具  
- 离线以 `/tables` `/demo-db` `/sessions` `/stats` `/tools` 为硬观察面  
- 教学库在沙盒 `.learn_workbuddy/`，≠ 真实 `~/.workbuddy`  

数据库有了，自动化定义存在 `automations` 表里。但谁来检查「到时间了没有」？谁来执行到期的任务？

**下一课 s22 Automation Scheduler** → 解析 RRULE，计算下次运行时间，到点自动触发。

---

## 相对教案覆盖自检

| README 小节 | 笔记落点 |
|-------------|----------|
| 问题：关终端状态消失 | 为什么要数据库 |
| 为何 SQLite 非 PG / Mongo | 为什么要数据库：问题与选型 |
| WAL 文件 `-wal` / `-shm` + 读写不互斥 | WAL 模式与三条 PRAGMA |
| 设计决策表 | 为什么要数据库：问题与选型 |
| 7 张表概览 ASCII | 七张表的分工 |
| 三条 PRAGMA 初始化 | WAL 与 PRAGMA |
| sessions / automations / usage_tracking DDL | 七张表的分工（完整建表代码） |
| JSONL vs SQLite 分工 | JSONL 与 SQLite 怎么分工 |
| 会话 CRUD | 会话 CRUD 与软删除 |
| 用量追踪 + 月成本查询 | 用量追踪与工具统计 |
| 软删除永不丢失 | 会话 CRUD 与软删除 |
| 生产 better-sqlite3 / 设置页用量 | 生产对照 |
| 自动化软删除 + list 过滤 | 会话 CRUD 与软删除（生产对照） |
| walkthrough 6 点 | 代码 walkthrough（六步） |
| 常见误区三条（含 migration_meta） | 常见误区 + 名词表 |
| 练习 #1–#3 | 练习 |
| 串 s22 Scheduler | 边界与下一课 |
| `WorkBuddyDB` / 教学库路径 / `/demo-db` | 真跑 + walkthrough |

---

## 你应该能回答

1. 为什么选 SQLite + WAL？WAL 的代价和边界是什么？  
2. 三条 PRAGMA 各管什么？  
3. 七张表里 `sessions` 和 `usage_tracking` 各存什么？  
4. JSONL 与 SQLite 怎么分工？JSONL 被删了还剩什么？  
5. 软删除是什么？为什么不用 `DELETE FROM`？  
6. 每次 API 调用后写哪张表？工具调用写哪张？  
7. `daily_usage_report` 为什么要在 Python 里补零？  
8. 下一章 s22 解决什么？  
