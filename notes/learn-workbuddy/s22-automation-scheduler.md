# Automation Scheduler：到点自动跑，不需要人推

> *「到点自动跑，不需要人推」——recurring / once，RFC 5545 RRULE，软删除可恢复。*
>
> **Harness 层**：调度 — agent 不只在用户提问时才工作，它可以自己到点醒来。

到 s21，会话和用量已经落盘，关掉应用也能查。但有一类事情用户不在场也要发生：每天早上的日报，三天后的回滚。这些事必须有人「到点叫醒 agent」，而且叫醒的记录要能查、不能丢。本章就做这件事：把任务、下次运行时间、每次执行结果分别存进 SQLite，用一个循环去检查「有没有到期的」。

> 配图：`images/s22-automation-scheduler.svg`（英文版 `images/s22-automation-scheduler-en.svg`）

![自动化调度器](images/s22-automation-scheduler.svg)

## 你将会得到什么

1. 为什么调度状态必须落盘：重启以后，内存里的任务和下次时间全没了
2. 两种调度类型 `once` / `recurring`，以及三张表的分工
3. RRULE 是规则，`next_run` 是结果；`calculate_next_run` 怎么算下次时间，起点是什么
4. 到期查询的三个条件；执行后 `next_run` 和任务状态怎么变；错过执行只跑一次
5. 每次执行留痕（`running` → `success` / `failed`），以及为什么 prompt 必须自包含
6. 软删除、暂停、恢复，各自改哪个字段
7. 误区与边界：重入、失败不重试、恢复后时刻会变、`valid_*` 窗口

---

## 零基础名词表

### 调度器（scheduler）

| 层 | 说明 |
|----|------|
| **是什么** | 一个循环：每隔一段时间检查「有没有到期的任务」，到期就执行 |
| **在本文干什么** | 生产里由 Sidecar 每 60 秒跑一次；教学版用 `/run` 手动触发一次 |
| **怎么区分** | ≠ 系统 cron。调度器运行在 agent 自己的进程里，能直接调用 agent |

### RRULE（重复规则）

| 层 | 说明 |
|----|------|
| **是什么** | 一句「多久一次」的规则字符串，格式来自 RFC 5545，例如 `FREQ=DAILY;INTERVAL=1` |
| **在本文干什么** | recurring 任务的规则。它只描述规则，不记录具体哪一天 |
| **怎么区分** | ≠ `next_run`。RRULE 是规则，`next_run` 是按规则算出来的一个具体时刻 |

### next_run（下次运行时间）

| 层 | 说明 |
|----|------|
| **是什么** | 一个具体的时间戳，表示「下一次该跑的时刻」 |
| **在本文干什么** | 到期查询就是比较它和「现在」。为空表示「没有下次了」 |
| **怎么区分** | ≠ 创建时间，也 ≠ 上次运行时间（上次运行记在 `last_run`） |

### once / recurring（调度类型）

| 层 | 说明 |
|----|------|
| **是什么** | `once` 只跑一次，时间由 `scheduled_at` 给出；`recurring` 按 `rrule` 反复跑 |
| **在本文干什么** | 创建时决定。两者的 `next_run` 来源不同 |
| **怎么区分** | once 的 `scheduled_at` 有值；recurring 的 `scheduled_at` 是空的，靠 `rrule` |

### 软删除（soft delete）

| 层 | 说明 |
|----|------|
| **是什么** | 不真正删除一行，只把 `status` 改成 `deleted` |
| **在本文干什么** | 列表和查看都过滤掉它，但数据还在，执行历史也还在 |
| **怎么区分** | ≠ `DELETE FROM`（真删，找不回） |

### running / success / failed（执行结果）

| 层 | 说明 |
|----|------|
| **是什么** | 每次执行在 `automation_runs` 里的状态：开始时写 `running`，完成后改成 `success` 或 `failed` |
| **在本文干什么** | 留痕。`running` 停留在数据库里，说明这次执行没有正常结束 |
| **怎么区分** | ≠ 任务的 `status`（那是 `ACTIVE` / `PAUSED` / `deleted`）。两者是两层状态 |

### 重入（re-entry）

| 层 | 说明 |
|----|------|
| **是什么** | 同一条任务上一次还没结束，又被触发了一次 |
| **在本文干什么** | 教学版不会发生（同步执行）；生产环境里，执行时间超过检查间隔就会发生 |
| **怎么区分** | ≠ 错过执行（错过是没有跑，重入是跑了两次） |

---

## 心智总图

```text
用户定义：做什么（prompt）+ 什么时候做（once 的时间 / recurring 的规则）
    ↓ 写入 automations（任务本身）+ automation_runtime_state（next_run）
调度循环（生产每 60 秒 / 教学版 /run）
    → 查到期：status = 'ACTIVE' AND next_run 不为空 AND next_run <= 现在
    → 对每条到期任务：
         INSERT automation_runs（status = 'running'）
         调用模型（自包含 prompt，不提问）
         UPDATE automation_runs（success 或 failed）
         更新 runtime_state：recurring → next_run = 现在 + 间隔；once → next_run 清空、任务改 PAUSED
重启：从数据库读回全部状态，继续工作
```

```mermaid
flowchart LR
    A["Schedule Rule"] --> B["Job Store"]
    B --> C["Tick Runner"]
    C --> D["Agent Invocation"]
    D --> E["Run History"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

口诀：**任务和状态落盘；RRULE 定规则，next_run 定时刻；到期三条件，执行后推进；删除只改状态，执行留痕。**

---

## 解决方案：为什么要调度器，为什么落盘

CLI agent 用完即走，没有常驻进程，没有人敲回车就什么都不做。桌面 AI 助手不一样：Sidecar 进程一直在跑，随时可以问一句「有没有任务到期了」。

两种需求：

- **每天早上的日报**：会反复执行，需要 recurring。
- **三天后的回滚脚本**：只执行一次，需要 once。

调度状态必须存进 SQLite，不能只放内存：

```text
内存里的记录：
  任务：日报，每天 09:00
  next_run：次日 09:00

应用昨晚关了，今早重启 → 内存清空
  系统不知道有这个任务，也不知道今天该不该补跑
```

```text
数据库里的记录：
  automations            → 任务本身（名称、prompt、规则、状态）
  automation_runtime_state → 下次几点跑、上次几点跑、上次结果
  automation_runs        → 每次执行的历史
重启 → 从库里读回，继续判断「到点没有」
```

「周末忘了跑，日报就断了」正是这个问题：没有持久化的 `next_run`，系统无法判断该不该补。

---

## 工作原理

### 1. 两种调度类型与三张表

`init_db` 建了三张表（字段精简示意，完整定义见 `code.py`）：

```sql
CREATE TABLE automations (
    id TEXT PRIMARY KEY, name TEXT NOT NULL, prompt TEXT NOT NULL,
    schedule_type TEXT NOT NULL,      -- once / recurring
    rrule TEXT, scheduled_at TEXT,    -- recurring 用 rrule；once 用 scheduled_at
    status TEXT DEFAULT 'ACTIVE',     -- ACTIVE / PAUSED / deleted
    valid_from TEXT, valid_until TEXT,
    cwds TEXT, model_id TEXT, ...
    created_at TEXT NOT NULL, updated_at TEXT NOT NULL
);
CREATE TABLE automation_runtime_state (
    automation_id TEXT PRIMARY KEY,
    last_run TEXT, next_run TEXT, last_status TEXT
);
CREATE TABLE automation_runs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    automation_id TEXT NOT NULL,
    started_at TEXT NOT NULL, completed_at TEXT,
    status TEXT, output TEXT
);
```

| 表 | 存什么 | 对应问题 |
|----|--------|----------|
| `automations` | 任务是什么，是否启用 | 任务存在吗？ |
| `automation_runtime_state` | 下次几点跑，上次几点跑 | 下次什么时候？跑过没有？ |
| `automation_runs` | 每次执行的开始、结束、结果、输出 | 历次跑得怎么样？ |

创建时两种类型分两支（`AutomationManager.create` 的核心）：

```python
if schedule_type == "once":
    next_run = scheduled_at          # 一次性：直接用固定时间
elif schedule_type == "recurring":
    next_run = calculate_next_run(rrule, datetime.now())   # 重复：从现在起算
else:
    next_run = None
```

只有 once 任务用 `scheduled_at`。recurring 任务创建时 `scheduled_at` 是空的（`NULL`），它的时间全靠 `rrule` 和 `next_run`。

### 2. RRULE：规则和结果

RRULE 是一句规则，`FREQ` 是频率，`INTERVAL` 是间隔（默认 1），`BYDAY` 是星期几：

```text
FREQ=WEEKLY;BYDAY=MO,WE,FR
 │          └─ 只在周一、周三、周五
 └─ 按周
```

`parse_rrule` 把它拆成字典：

```python
def parse_rrule(rrule: str) -> dict:
    """Parse RRULE string into components."""
    parts = {}
    for p in rrule.upper().split(";"):
        if "=" in p:
            k, v = p.split("=", 1)
            parts[k] = v
    return parts
```

`calculate_next_run` 把规则套到一个起点上，输出下一个时刻：

```python
def calculate_next_run(rrule: str, after: datetime) -> str | None:
    if not rrule:
        return None
    parts = parse_rrule(rrule)
    freq = parts.get("FREQ", "DAILY")
    interval = int(parts.get("INTERVAL", "1"))
    byday = parts.get("BYDAY", "")

    if freq == "HOURLY":
        return (after + timedelta(hours=interval)).isoformat()
    elif freq == "DAILY":
        return (after + timedelta(days=interval)).isoformat()
    elif freq == "WEEKLY":
        if byday:
            # 从明天开始，一天一天往后数，遇到第一个符合的星期就停
            day_map = {"MO": 0, "TU": 1, "WE": 2, "TH": 3, "FR": 4, "SA": 5, "SU": 6}
            target_days = [day_map[d] for d in byday.split(",") if d in day_map]
            candidate = after + timedelta(days=1)
            while candidate.weekday() not in target_days:
                candidate += timedelta(days=1)
            return candidate.isoformat()
        return (after + timedelta(weeks=interval)).isoformat()
    elif freq == "MONTHLY":
        return (after + timedelta(days=30 * interval)).isoformat()   # 简化：30 天
    elif freq == "YEARLY":
        return (after + timedelta(days=365 * interval)).isoformat()  # 简化：365 天
    return (after + timedelta(days=1)).isoformat()
```

几个要点：

- **时刻保持不变**：不管哪种规则，结果的时分秒都和起点相同。
- **起点是传进来的那一刻**：创建时传 `now`，执行后传执行结束的 `now`。代码里没有 DTSTART 这样的锚定字段。
- **MONTHLY / YEARLY 是近似**：按 30 天、365 天算，不是真的「每月 7 号」。README 里的 `MONTHLY;BYDAY=1MO` 代码不支持。
- **BYDAY 写错会死循环**：如果 `BYDAY=XX`，`target_days` 为空，`x not in []` 永远为真，`while` 永远停不下来。生产里要在循环前加判断。

**在 REPL 里验证**（已在教学代码上跑过）：起点为周一 16:58:18

| 规则 | 下次运行 |
|------|----------|
| `FREQ=DAILY;INTERVAL=2` | 周三 16:58:18（加 2 天） |
| `FREQ=HOURLY;INTERVAL=6` | 当天 22:58:18（加 6 小时） |
| `FREQ=WEEKLY;BYDAY=MO,WE,FR` | 周三 16:58:18（起点之后第一个符合的日子） |

### 3. 到期查询的三个条件

`check_and_run` 里的 SQL 只挑出同时满足三件事的任务：

```sql
SELECT a.id, a.name, a.prompt, a.schedule_type, a.rrule,
       a.scheduled_at, a.cwds, a.model_id, r.next_run
FROM automations a
LEFT JOIN automation_runtime_state r ON a.id = r.automation_id
WHERE a.status = 'ACTIVE'            -- 启用（没有暂停、没有删除）
  AND r.next_run IS NOT NULL         -- 有下次时间（一次性任务跑完后会被清空）
  AND r.next_run <= ?                -- 时间已经到了（参数是「现在」）
```

用闹钟比喻：闹钟开着、有设定时间、设定时间到了，三件都满足才响。

**注意 `ACTIVE` 的意思**：它是「启用」，不是「正在执行」。一个 `ACTIVE` 任务如果 `next_run` 还没到，它照样不跑。

### 4. 执行：先留痕，再调模型

`_execute` 的核心顺序：

```python
def _execute(self, auto):
    started = datetime.now().isoformat()
    run_id = self.db.execute(
        "INSERT INTO automation_runs (automation_id, started_at, status) VALUES (?, ?, 'running')",
        (auto["id"], started)
    ).lastrowid
    self.db.commit()

    # 自包含的系统提示：没有人在场，不要提问
    system = (
        "You are an automated agent executing a scheduled task. "
        "The user may not be available. Complete the task autonomously. "
        "Do not ask questions — make reasonable assumptions and proceed."
    )
    messages = [{"role": "user", "content": auto["prompt"]}]

    try:
        response = client.messages.create(
            model=auto["model_id"] or MODEL,
            system=system,
            messages=messages,
            max_tokens=4000,
        )
        output_text = ""
        for block in response.content:
            if getattr(block, 'type', None) == 'text':
                output_text += block.text
        completed = datetime.now().isoformat()
        self.db.execute(
            "UPDATE automation_runs SET completed_at=?, status='success', output=? WHERE id=?",
            (completed, output_text[:5000], run_id)
        )
        self.db.commit()
        return "success"
    except Exception as e:
        completed = datetime.now().isoformat()
        self.db.execute(
            "UPDATE automation_runs SET completed_at=?, status='failed', output=? WHERE id=?",
            (completed, str(e)[:5000], run_id)
        )
        self.db.commit()
        return "failed"
```

执行结果的状态流转：

```text
开始执行 → INSERT running
              ├─ 模型返回 → UPDATE success，output = 模型回答
              └─ 抛异常   → UPDATE failed，output = 错误信息
```

为什么先写 `running`？如果执行中途进程崩溃，`except` 分支不会运行，库里留下的是 **`running`**。它告诉你：这次开始了，但没有结束。否则崩溃后什么记录都没有，你无法判断它到底跑没跑。

**自包含 prompt**：没有人在场回答，所以 prompt 必须写清楚判断条件。一个会导致 agent 卡住或瞎猜的写法：

```text
❌ 帮我看看这个项目要不要部署？
```

自包含的写法要写清楚检查什么、满足什么条件才做、不满足时输出什么：

```text
检查项目 /path/to/project：
1. 测试是否全部通过
2. main 分支是否没有未提交改动
如果两项都满足，执行部署脚本 ./deploy.sh，并输出部署结果。
如果有任何一项不满足，不要部署，也不要提问，
输出一份说明，写明哪一项不满足以及当前状态，然后结束。
```

不满足时「提问用户」行不通，因为执行时没人能回答。正确做法是输出一份说明，留给之后的人看。

### 5. 执行后：推进调度状态

执行结束，`_update_state_after_run` 更新 `automation_runtime_state`：

```python
def _update_state_after_run(self, auto, status):
    now = datetime.now()
    if auto["schedule_type"] == "once":
        next_run = None                                         # 一次性：没有下次
        self.db.execute(
            "UPDATE automations SET status='PAUSED', updated_at=? WHERE id=?",
            (now.isoformat(), auto["id"])
        )
    else:
        next_run = calculate_next_run(auto["rrule"], now)       # 重复：起点是这一刻

    self.db.execute(
        "UPDATE automation_runtime_state SET last_run=?, next_run=?, last_status=? "
        "WHERE automation_id=?",
        (now.isoformat(), next_run, status, auto["id"])
    )
    self.db.commit()
```

两条规则要分清：

- **recurring**：`next_run` = 执行时刻 + 间隔。
- **once**：`next_run` 变空，任务 `status` 改成 `PAUSED`，不会再被选中。

**错过执行只跑一次**：假设应用关了三天，再 `/run` 时，这条 recurring 任务只执行一次，之后 `next_run` 从「现在」算起。错过的几次不会补跑。

**执行失败也照样推进**：这一次 `failed`，`next_run` 依然会被推到下一轮。失败不影响调度状态。

### 6. 软删除、暂停、恢复

这三个操作都改调度状态，但改的字段不同：

| 操作 | 改什么 | 结果 |
|------|--------|------|
| 软删除 | `automations.status` → `deleted` | 列表和查看都看不到，数据还在 |
| 暂停 | `automations.status` → `PAUSED`，`next_run` → 空 | 不再被选中 |
| 恢复 | `automations.status` → `ACTIVE`，`next_run` 重算 | recurring 从恢复那一刻算起 |

软删除的代码：

```python
def soft_delete(self, auto_id: str):
    # NEVER use: DELETE FROM automations WHERE id=?
    self.db.execute(
        "UPDATE automations SET status='deleted', updated_at=? WHERE id=?",
        (now, auto_id)
    )
```

列表和查看都要过滤掉它：

```sql
-- list_active
WHERE a.status != 'deleted'
-- view
WHERE id=? AND status != 'deleted'
```

暂停和恢复的代码（`update_status`）：

```python
if status == "PAUSED":
    UPDATE automation_runtime_state SET next_run=NULL WHERE automation_id=?
elif status == "ACTIVE":
    auto = self.view(auto_id)
    if auto and auto["schedule_type"] == "recurring":
        next_run = calculate_next_run(auto["rrule"], datetime.now())
        UPDATE automation_runtime_state SET next_run=? WHERE automation_id=?
    elif auto and auto["schedule_type"] == "once":
        -- 只有还没执行过（last_run 为空）才恢复原定时间
        UPDATE automation_runtime_state SET next_run=?
        WHERE automation_id=? AND last_run IS NULL
```

**为什么软删除不能用 `DELETE FROM`**：自动化会自己运行。误删之后要能找回，也要能查到它以前跑过什么。`automation_runs` 仍然指向它，历史可以查。

---

## 真跑：你应该看到什么

```bash
cd learn-workbuddy-main
source .venv/bin/activate
python s22_automation_scheduler/code.py --demo
python s22_automation_scheduler/code.py
```

| 命令 | 期望 |
|------|------|
| `--demo` | 章序含 RRULE scheduling / automation run history / runtime state table |
| `/create` | 选 once 或 recurring，显示「已创建」和下次运行时间 |
| `/list` | 两行，类型正确，一次性任务的下次运行为设定时间，每天任务为次日同一时刻 |
| `/run` | 到期任务被执行；无 Key 时显示 `失败`，并把任务改为 `PAUSED`（一次性） |
| `/history <id>` | 每次执行一行：`Run #N \| 时间 \| status` |
| `/pause <id>` | 下次运行变为 `-` |
| `/resume <id>` | 下次运行从恢复时刻重新算 |
| `/delete <id>` | `/list` 消失，`/view` 报未找到，数据库里仍有这一行，`status = deleted` |

**关于 Key**：`/run` 真正调模型需要 `.env` 里的 `ANTHROPIC_API_KEY` 和 `MODEL_ID`。没有 Key 时，你仍能完整看到「到期 → 执行 → 失败记录 → 推进」这条路径。

**教学库路径**：默认是 `~/.learn_workbuddy/workbuddy.db`，可以用环境变量 `WORKBUDDY_HOME` 改。它和真实的 `~/.workbuddy` 不是同一个文件。

**教学版的改动**：为了让无 Key 也能开 REPL，`MODEL_ID` 的检查延后到真正调用模型的时候，逻辑本身没改。

---

## 常见误区与三个边界

### 误区一：定时任务直接调用模型，但不记录输入输出

后果：过了几天，没人能解释它为什么做了那件事。

正确做法：`automation_runs` 记录开始、结束、结果和输出（截断到 5000 字），`/history` 能回看。

### 误区二：不处理重入

后果：一次执行很慢（比如 5 分钟），而检查每 60 秒一次，同一条任务会在上一次还没结束时被再次选中，导致重复执行或冲突。

教学版不会发生，因为 `/run` 是同步的：执行完才返回，执行完 `next_run` 也已推后。但生产环境需要防重入，常见做法是：

- 到期查询时排除「有 `running` 记录」的任务；
- 或者开始执行前先把任务标记为执行中，用锁保证只有一个进程能拿到它。

注意：教学代码里的 `running` 只是留痕，没有参与到期查询，所以它**不能**防重入。

### 误区三：自动化绕过权限

后果：没人盯着的时候，agent 调用工具可能做出超出预期的事。

正确做法：自动化调用工具时，必须照样经过权限和沙盒检查，不能因为「是后台任务」就放行。这是下一章 s23 Audit & Sandbox 的主题。

### 边界一：失败不自动重试

- 一次性任务失败：直接 `PAUSED`，不会再跑。
- 重复任务失败：`next_run` 照常推到下一轮。

所以「失败了，但下一次会再试」只对 recurring 成立。

### 边界二：恢复后，时刻会变

```text
原来：每天 17:14 跑，next_run = 次日 17:14
暂停后恢复于 17:28
恢复后：next_run = 次日 17:28
```

每次暂停再恢复，执行时刻就挪到恢复那一刻。对日报影响明显：一个每天 9 点的任务，在 10 点恢复后，会从此每天 10 点跑。

教学代码没有锚定时刻的字段（真实 RRULE 用 DTSTART），所以只能在恢复时指定一个新的时刻。

### 边界三：`ACTIVE` 不等于「会跑」

一次性任务执行后被暂停，你再 `/resume` 它：

```text
恢复后 status = ACTIVE
恢复后 next_run = 空（-）
→ 不会再执行
```

因为 `WHERE last_run IS NULL` 不成立，`next_run` 不会被恢复。界面上是「已启用」，实际上永远不会跑。风险在于用户以为它会在预期时间执行，而实际上它不会。

### 边界四：`valid_from` / `valid_until` 只建了列，没检查

`automations` 表有这两列，但到期查询没有用它们。练习 R3 要补的，就是在到期查询里加：

```sql
AND (a.valid_from  IS NULL OR a.valid_from  <= ?)
AND (a.valid_until IS NULL OR a.valid_until >= ?)
```

两列都允许为空，为空表示「不限制」。**没有 `IS NULL OR`**，`NULL >= ?` 的结果是「未知」，`WHERE` 会把它当成不满足，于是没写截止时间的任务永远不会执行。

---

## 练习

1. **R1：BYDAY 死循环**

   `target_days` 为空时，循环永远停不下来。在 `while` 之前加判断：

   ```python
   if not target_days:
       raise ValueError(f"BYDAY 里没有合法的星期: {byday}")
   ```

2. **R2：PAUSE / RESUME 的 once 分支**

   一次性任务执行过（`last_run` 有值）之后恢复，`next_run` 仍然是空。要不要让它恢复原定时间，取决于 `last_run IS NULL` 这个判断。

3. **R3：valid 窗口**

   在到期查询里加两个条件：

   ```sql
   AND (a.valid_from  IS NULL OR a.valid_from  <= ?)
   AND (a.valid_until IS NULL OR a.valid_until >= ?)
   ```

   两个条件都要带 `IS NULL OR`，否则没写有效期的任务永远不会被选中。

---

## 代码 walkthrough（五步）

| # | 步骤 | 对应代码 |
|---|------|----------|
| 1 | 建三张表，开 WAL | `init_db` |
| 2 | 解析 RRULE，算下次时间 | `parse_rrule` `calculate_next_run` |
| 3 | 任务 CRUD：创建、列表、查看、暂停、恢复、软删除 | `AutomationManager` |
| 4 | 到期查询，逐条执行，写留痕 | `Scheduler.check_and_run` `Scheduler._execute` |
| 5 | 执行后推进调度状态 | `Scheduler._update_state_after_run` |

---

## 生产对照

教学版用 `/run` 手动触发。生产环境里：

- **调度循环**：Sidecar 进程里 `setInterval` 每 60 秒检查一次，不需要人触发。
- **工具接口**：agent 不直接写 SQL，而是调用 `automation_update` 工具，用 `mode` 区分动作：

| mode | 作用 | 对应 REPL |
|------|------|-----------|
| `list` | 列出未删除的任务 | `/list` |
| `view` | 查看一条任务 | `/view` |
| `create` | 创建任务 | `/create` |
| `update` | 修改任务，包括暂停和恢复 | `/pause` `/resume` |
| `delete` | 软删除 | `/delete` |

> 基于桌面 agent harness 可观察行为抽象出的 clean-room 对照。

---

## 相对教案覆盖自检

| README 小节 | 笔记落点 |
|-------------|----------|
| 代码架构图（Schedule Rule → Job Store → Tick Runner → Agent Invocation → Run History） | 心智总图 |
| 学习前置知识（持久化、错过、并发、重试） | 解决方案 · 误区二 |
| 本章抓住的机制（once/recurring + SQLite；Sidecar 常驻；run history） | 工作原理 |
| 常见误区三条 | 常见误区 |
| 问题（日报、三天后回滚、CLI 做不到） | 解决方案 |
| 解决方案图与概念表 | 工作原理 1 |
| RRULE 五种频率与 `next_run_from_rrule` / `calculate_next_run` 两版 | 工作原理 2 |
| 调度器循环 `scheduler_tick` / `check_and_run` | 工作原理 3 |
| 自动化执行与 Prompt 隔离 `execute_automation` / `_execute` | 工作原理 4 |
| 自包含 prompt 与系统提示「不提问」 | 工作原理 4 |
| 软删除 `delete_automation` / `soft_delete` | 工作原理 6 |
| 两种调度类型 `calculate_next_run` | 工作原理 1 与 5 |
| `automation_update` 五模式 | 生产对照 |
| Sidecar `setInterval` 60 秒 | 生产对照 |
| 软删除实现与 list/view 过滤 | 工作原理 6 |
| Prompt 自足性 | 工作原理 4 |
| walkthrough 5 步 | 代码 walkthrough |
| 练习 #1–#3 | 练习 |
| 串 s23 | 下一课 |

---

## 下一课

会话持久化了，自动化能定时跑了。但 agent 的每一步操作，比如执行了什么命令、修改了什么文件，谁来记录？如果出了问题，怎么追溯？

**下一课 s23 Audit & Sandbox**：SHA256 哈希链审计日志 + 命令沙盒，每步留痕、不可篡改。

---

## 你应该能回答

1. 为什么调度状态要存进 SQLite，而不是只放在内存？
2. `once` 和 `recurring` 的 `scheduled_at` 和 `next_run` 分别怎么来？
3. RRULE 和 `next_run` 有什么区别？起点是什么？
4. 到期查询的三个条件是什么？`ACTIVE` 是什么意思？
5. 执行后，recurring 和 once 的 `next_run` 分别变成什么？
6. 为什么执行前要先写 `running`？崩溃后库里留下的是哪个状态？
7. 为什么 prompt 必须自包含？不满足条件时应该怎么办？
8. 软删除、暂停、恢复各改哪个字段？
9. 暂停再恢复后，每天 9 点的任务会变成几点？为什么？
10. 一次性任务执行过后再恢复，会被执行吗？为什么？
