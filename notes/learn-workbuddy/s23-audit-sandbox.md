# Audit & Sandbox：每步留痕，不可篡改，还要先拦住不该做的命令

> *「每步留痕, 不可篡改」——SHA256 哈希链审计日志 + 命令沙盒，安全可追溯。*
>
> **Harness 层**：安全 — agent 的每一步行动都有记录，无法悄然篡改；危险动作在执行前先过边界检查。

当 agent 能读写文件、执行 shell、甚至在凌晨无人值守时自动运行任务，能力越大，风险越大。两件事必须同时落地：**出了事怎么追溯**，以及**怎么防止 agent 做不该做的事**。本文把这两层拆开讲透：事前用沙盒限制路径、命令与高风险目录；事后用 SHA256 哈希链 + 链外锚点把每一步写进 JSONL 审计日志，并对照桌面端 macOS 内核沙盒的完整三层架构。

> 配图：`images/s23-audit-sandbox.svg`（英文版 `images/s23-audit-sandbox-en.svg`）

![macOS 沙盒安全分层](images/s23-audit-sandbox.svg)

## 你将会得到什么

1. 为什么「审计」和「沙盒」回答的是两个不同的问题，缺哪一层会留下什么洞
2. SHA256 指纹与哈希链的构造：`entry.hash = SHA256(规范化数据 + prev_hash)`，以及为什么要 `sort_keys=True`
3. JSONL 按天分文件追加写入、`read_today_entries`（显示）与 `verify_chain`（校验）对坏行的不同处理
4. 为什么哈希链只能防「改」、防不了「删尾」，以及链外锚点 `head.json` 与远端 WORM 存储的作用
5. 命令安全六级分类与 `check_sandbox` 顺序，字符串匹配的「误拦」与「漏拦」，以及路径边界正则
6. 个人文件保护规则（提示规则 vs 代码规则）、`dangerouslyDisableSandbox` 与执行前后三段审计
7. macOS 三层安全架构（App Sandbox / FileProvider / NetworkExtension / App Group / Crashpad）与 `SandboxHelper` 的 `realpath` 防符号链接绕过

---

## 零基础名词表

### 审计日志（Audit Log）与普通日志

| 层 | 说明 |
|----|------|
| **是什么** | 按时间顺序记录「谁、在何时、带什么参数、执行了什么动作、结果如何」，并且附带可校验指纹的账本 |
| **在本文干什么** | 事后追溯：凌晨自动任务改坏了文件，靠审计日志还原命令顺序与输出摘要 |
| **怎么区分** | ≠ 普通业务日志或数据库状态表。普通表一行 `UPDATE status='success'` 就能抹掉失败痕迹且不留修改记录；审计日志只追加不覆盖，改一个字符就会让校验失败 |

### SHA256 指纹（Hash）

| 层 | 说明 |
|----|------|
| **是什么** | 把任意长度的字节输入算成固定 64 位十六进制字符串的摘要函数 |
| **在本文干什么** | 给每条审计记录生成指纹；校验时用同样输入重算一遍，比对是否一致 |
| **怎么区分** | 三个性质：① 同样的输入永远得到同样的输出；② 改一个字母，64 位几乎全变；③ 单向不可逆，不能从指纹反推出原文（≠ 加密，加密可以解密还原） |

### 哈希链（Hash Chain）与创世哈希（`GENESIS_HASH`）

| 层 | 说明 |
|----|------|
| **是什么** | 计算第 $n$ 条记录的指纹时，把第 $n-1$ 条记录的指纹拼进输入里，首尾相扣成一条链；第 1 条没有前驱，固定使用 64 个 `0`（`GENESIS_HASH`） |
| **在本文干什么** | 防止「改完内容顺手重算单条指纹」：一旦改了第 1 条并重算 H1，第 2 条当初用旧 H1 算出的 H2 立刻对不上 |
| **怎么区分** | 链能发现**中间任意位置的篡改**，但发现不了**尾部整段删除**（因为剩下的前缀本身仍然是一条合法的链），删尾需要链外锚点配合 |

### 规范化序列化（Canonical JSON / `sort_keys=True`）

| 层 | 说明 |
|----|------|
| **是什么** | 把字典转成字符串前，先把键名按固定字母顺序排好，保证「内容相同 → 字符串完全相同」 |
| **在本文干什么** | `compute_hash` 用 `json.dumps(data, sort_keys=True)` 生成待哈希文本 |
| **怎么区分** | 如果不排序，`{"action":"rm","result":"blocked"}` 与 `{"result":"blocked","action":"rm"}` 语义完全一样，算出的 SHA256 却完全不同，会导致没被篡改也报「链断裂」（**误报**） |

### 链外锚点（`audit.head` / WORM 存储）

| 层 | 说明 |
|----|------|
| **是什么** | 独立于日志正文之外保存的「总条数 `count` + 最新链尾指纹 `head`」 |
| **在本文干什么** | `verify_chain` 跑完逐行哈希后，再核对实际行数和最后一条哈希是否等于锚点，抓出「删掉末尾几行」或「改最后一行并重算」 |
| **怎么区分** | 本机文件锚点能防误删和脚本截断；若攻击者拿到整台机器权限，能同时改日志和本机锚点，生产环境需把锚点发往远端日志服务或 WORM（Write Once Read Many，一次写入不可再改）存储 |

### JSONL（JSON Lines）

| 层 | 说明 |
|----|------|
| **是什么** | 纯文本格式，**一行就是一个独立的 JSON 对象**，行与行之间用换行符分隔 |
| **在本文干什么** | 每天生成一份 `YYYY-MM-DD.jsonl` 审计文件，新记录直接 `"a"` 模式追加到文件末尾 |
| **怎么区分** | ≠ 一个大 JSON 数组 `[ {...}, {...} ]`。大数组每次追加都要读出全文、去掉右括号再写回，且某一行损坏会导致整个文件解析失败；JSONL 追加只需写一行，单行损坏不影响读取其余行 |

### 命令沙盒（Sandbox）与权限审批（Approval）

| 层 | 说明 |
|----|------|
| **是什么** | 沙盒是限制程序「能碰哪些路径、命令、网络、环境变量」的边界；审批是在敏感动作前询问用户允许或拒绝的关口 |
| **在本文干什么** | 工具执行前先过 `check_sandbox`；高风险或越界命令直接拦截并写入 `sandbox_block` 审计记录 |
| **怎么区分** | **只有审批没有沙盒**：用户点了一次「允许清理临时文件」，agent 转头去删个人文档也没人拦；**只有沙盒没有审计**：沙盒放行了一条工作区内的修改命令把文件改坏，事后查不到是哪条命令干的 |

### App Sandbox / Entitlements / `realpath`

| 层 | 说明 |
|----|------|
| **是什么** | App Sandbox 是 macOS 内核强制执行的隔离机制，遵循「默认拒绝」，只放行 `Entitlements`（权限声明清单）里写明的能力；`os.path.realpath` 是把路径里的符号链接（替身/快捷方式）一路追到真实物理路径的函数 |
| **在本文干什么** | 应用级 Python/JS 检查可能因字符串变形漏拦，内核层按真实系统调用兜底；`SandboxHelper` 用 `realpath` 防止攻击者在允许目录里放一个指向 `/etc` 的符号链接绕过前缀检查 |
| **怎么区分** | `realpath` 解决的是**符号链接指向别处**；路径比较时末尾加 `/`（如 `/project/`）解决的是**同名前缀目录误放行**（`/project2` 以 `/project` 开头），两件事各管一摊 |

---

## 问题与心智总图：事前拦边界，事后留铁证

看两个真实会发生的故障场景：

1. **凌晨自动任务改坏文件（追溯问题）**：agent 执行定时清理，顺手改了 10 个文件，第二天发现配置坏了。没有不可篡改的日志，你既不知道是哪条命令改的，也无法确认日志本身有没有被清理脚本抹掉。
2. **模糊指令引发误删（边界问题）**：用户说「清理一下临时文件」，agent 拼出一条范围过大的 `rm -rf`。它没有恶意，只是缺少边界。

因此安全层必须串在工具执行路径的正中间：

```
Tool Command ──▶ Sandbox Policy（事前检查：路径 / 命令 / 高风险区）
                     │
         ┌───────────┴───────────┐
         ▼ 拒绝                   ▼ 放行
  写 sandbox_block         写 command_execute (started)
  直接返回 Error                   │
                                  ▼
                           subprocess 执行命令
                                  │
                                  ▼
                           写 command_result / timeout / error
                                  │
                                  ▼
                     JSONL 哈希链 + head.json 锚点（事后可验证）
```

四层防线各自承担不同职责，不能互相替代：

| 层次 | 发生时机 | 核心职责 | 缺失时的后果 |
|------|----------|----------|--------------|
| **预防（Prompt 规则）** | 模型生成命令时 | 告诉模型高风险区、只读扫描、用回收站、批量上限 | 模型容易直接生成粗暴命令 |
| **审批（User Consent）** | 执行敏感操作前 | 让人类确认「要不要做这件事」 | 高风险操作静默发生 |
| **沙盒隔离（Sandbox）** | 命令真正执行前 | 限制路径、命令、环境变量、网络范围 | 一旦放行就毫无边界 |
| **事后审计（Audit Chain）** | 拦截或执行每一阶段 | 追加写入带哈希链的 JSONL 日志 | 出事无法复盘，日志被改也看不出 |

---

## 工作原理一：SHA256 哈希链与 JSONL 审计日志

### 1. 为什么单条哈希不够，必须串成链？

如果只给每条记录单独算一个 `SHA256(data)` 存在旁边，修改者把 `"result": "failed"` 改成 `"result": "success"` 后，顺手再用新内容算一遍 SHA256 覆盖原字段，校验程序重算时就会认为「完全一致」。

哈希链的解法是：**把上一条的指纹放进下一条的哈希输入里**。

```
Entry 1                      Entry 2                      Entry 3
┌──────────────────┐         ┌──────────────────┐         ┌──────────────────┐
│ data: {...}      │         │ data: {...}      │         │ data: {...}      │
│ prev: "000...0"  │         │ prev: H1         │         │ prev: H2         │
│ hash: H1         │────────▶│ hash: H2         │────────▶│ hash: H3         │
└──────────────────┘         └──────────────────┘         └──────────────────┘
  H1 = SHA256(data1 + 0*64)    H2 = SHA256(data2 + H1)      H3 = SHA256(data3 + H2)
```

- 如果有人只改 Entry 1 的内容、不重算 H1：校验到 **Entry 1** 时立即发现 `expected != H1`。
- 如果有人改了 Entry 1 的内容，并聪明地重算了新 H1' 写回 Entry 1，但没动后面：Entry 1 自己能过，但校验到 **Entry 2** 时，程序用 `SHA256(data2 + H1')` 算出的结果与 Entry 2 里存的旧 `H2`（当初用旧 H1 算的）对不上，在 **Entry 2** 处报警断链。

### 2. 完整可运行的哈希链与锚点实现

下面这段代码完整包含了创世哈希、规范化计算、追加写入、链外锚点更新以及完整性校验：

```python
import hashlib
import json
from datetime import datetime
from pathlib import Path

GENESIS_HASH = "0" * 64  # 第 1 条记录没有前驱，固定使用 64 个 0
AUDIT_DIR = Path.home() / ".learn_workbuddy" / "audit-log"
AUDIT_DIR.mkdir(parents=True, exist_ok=True)


def audit_log_path() -> Path:
    """每天一个 JSONL 文件，例如 ~/.learn_workbuddy/audit-log/today.jsonl"""
    return AUDIT_DIR / f"{datetime.now().strftime('%Y-%m-%d')}.jsonl"


def audit_head_path() -> Path:
    """链外锚点文件：记录当天应有的总条数与链尾 hash，用于检测删尾"""
    return AUDIT_DIR / f"{datetime.now().strftime('%Y-%m-%d')}.head.json"


def compute_hash(entry_data: dict, prev_hash: str) -> str:
    """entry.hash = SHA256(规范化 JSON(不含 hash 字段) + prev_hash)"""
    data = {k: v for k, v in entry_data.items() if k != "hash"}
    payload = json.dumps(data, sort_keys=True, ensure_ascii=False) + prev_hash
    return hashlib.sha256(payload.encode("utf-8")).hexdigest()


def append_audit_entry(action: str, params: dict, result: str) -> str:
    """向今日审计日志追加一条记录，并同步更新链外锚点。"""
    entry = {
        "timestamp": datetime.now().isoformat(),
        "action": action,
        "params": params,
        "result": result,
    }

    # 1. 只读文件最后一行，取出上一条记录的 hash（空文件则用 GENESIS_HASH）
    path = audit_log_path()
    prev_hash = GENESIS_HASH
    if path.exists():
        content = path.read_text(encoding="utf-8").strip()
        if content:
            lines = content.split("\n")
            try:
                prev_hash = json.loads(lines[-1])["hash"]
            except (json.JSONDecodeError, KeyError):
                prev_hash = GENESIS_HASH

    # 2. 计算当前记录的 hash
    entry["hash"] = compute_hash(entry, prev_hash)

    # 3. 追加写入文件末尾（绝不覆盖已有行）
    with open(path, "a", encoding="utf-8") as f:
        f.write(json.dumps(entry, ensure_ascii=False) + "\n")

    # 4. 更新链外锚点：总行数 + 最新链尾 hash
    entries_count = sum(
        1 for line in path.read_text(encoding="utf-8").split("\n") if line.strip()
    )
    audit_head_path().write_text(
        json.dumps({"count": entries_count, "head": entry["hash"]}, sort_keys=True),
        encoding="utf-8",
    )
    return entry["hash"]
```

对应的桌面端 Node.js 哈希构造函数逻辑完全一致：

```javascript
const crypto = require('crypto');
const GENESIS_HASH = '0'.repeat(64);

function computeHash(entryData, prevHash) {
    const payload = JSON.stringify(entryData) + prevHash;
    return crypto.createHash('sha256').update(payload).digest('hex');
}
```

> 注意细节：JavaScript 的 `JSON.stringify` 按属性插入顺序序列化；跨语言或经过其他工具读写时，像 Python 版那样显式 `sort_keys=True` 做规范化（canonicalization）更稳妥，不会因为键顺序变动产生误报。

### 3. 读取（展示）与校验（取证）为什么要分开写？

代码里有两个读日志的函数，面对损坏行时态度截然不同：

```python
def read_today_entries() -> list:
    """供 /audit 展示用：遇到损坏行标为 <unreadable line>，继续读后续行。"""
    path = audit_log_path()
    if not path.exists():
        return []
    entries = []
    for line in path.read_bytes().split(b"\n"):
        if not line.strip():
            continue
        try:
            entry = json.loads(line.decode("utf-8"))
        except (UnicodeDecodeError, json.JSONDecodeError):
            entry = {"action": "<unreadable line>", "result": "run /verify"}
        entries.append(entry)
    return entries


def verify_chain() -> tuple[bool, int]:
    """供 /verify 校验用：逐行重算哈希 + 核对 head.json 锚点。"""
    path = audit_log_path()
    if not path.exists():
        return True, 0

    entries = [line for line in path.read_bytes().strip().split(b"\n") if line.strip()]
    if not entries:
        head = audit_head_path()
        if head.exists():
            try:
                anchor = json.loads(head.read_text(encoding="utf-8"))
            except json.JSONDecodeError:
                return False, 0
            return anchor.get("count", 0) == 0, 0
        return True, 0

    prev_hash = GENESIS_HASH
    for i, line in enumerate(entries):
        try:
            entry = json.loads(line.decode("utf-8"))
        except (UnicodeDecodeError, json.JSONDecodeError):
            return False, i  # 不可读行本身就是篡改/损坏证据，立即在索引 i 处报错
        expected = compute_hash(entry, prev_hash)
        if entry.get("hash") != expected:
            return False, i  # 第 i 条（从 0 计）哈希不匹配，链在此处断裂
        prev_hash = entry["hash"]

    # 链本身全部通过后，再与链外锚点交叉比对，抓「删尾」或「改尾重算」
    head = audit_head_path()
    if head.exists():
        try:
            anchor = json.loads(head.read_text(encoding="utf-8"))
        except json.JSONDecodeError:
            return False, len(entries)
        if anchor.get("count") != len(entries) or anchor.get("head") != prev_hash:
            return False, len(entries)

    return True, len(entries)
```

两者的职责对照：

| 函数 | 用途 | 遇到非法 JSON 行 | 能发现什么 |
|------|------|------------------|------------|
| `read_today_entries()` | `/audit` 给人看列表 | 不崩溃，替换为 `<unreadable line>` 并提示跑 `/verify` | 只负责展示，**不算哈希、不报警** |
| `verify_chain()` | `/verify` 做完整性判定 | 立即返回 `(False, i)` | 坏行、改内容、改前驱后断链、以及相对 `head.json` 的删尾 |

---

## 工作原理二：哈希链防不了「删尾」与链外锚点

这是审计系统最常踩的认知误区：**误以为有了哈希链就天然防一切删除**。

假设日志里本来有 4 条合法记录 `E1 → E2 → E3 → E4`。攻击者直接把最后一行 `E4` 删掉，文件里只剩 `E1 → E2 → E3`：

- 第 1 条：`SHA256(E1 + 0*64) == H1`（通过）
- 第 2 条：`SHA256(E2 + H1) == H2`（通过）
- 第 3 条：`SHA256(E3 + H2) == H3`（通过）

**任何一条合法哈希链的前缀，本身依然是一条合法的哈希链**；同理，如果攻击者只修改最后一条 `E4` 的内容并重算 `H4'`，因为 `E4` 后面还没有 `E5` 来锁住它，光看 `.jsonl` 文件也查不出来。

这就是 `head.json` 存在的理由：

```json
{"count": 4, "head": "a54029cf923d5def67dd673d5ed7d061..."}
```

当 `E4` 被删掉后，前 3 行虽然通过了循环校验，但在最后一步核对锚点时，`anchor["count"]` 是 `4`，实际 `len(entries)` 只有 `3`，`verify_chain()` 返回 `(False, 3)`，界面打印 `✗ 审计链断裂 — 第 4 条记录被篡改!`（表示应有的第 4 条缺失或尾部对不上）。

**更进一步的生产边界**：教学版把 `head.json` 放在同一个目录下，如果攻击者拿到了本机读写权限，把 `.jsonl` 最后一行和 `head.json` **一起删掉**，`if head.exists():` 分支被跳过，`verify_chain()` 又会返回通过。因此真实生产环境必须把链尾锚点同步写入**本机之外**（独立凭证的远端审计服务或云端 WORM 只追加存储）——攻击者即使控制了运行机器、找得到远端地址，手里没有远端修改凭证也改不动锚点。

---

## 工作原理三：命令沙盒、安全分级与执行三段审计

### 1. 沙盒配置与六级分类

生产环境的 `sandbox-config.json` 通常按路径、命令、环境变量、网络四个维度声明策略：

```json
{
    "allowed_paths": ["/Users/me/project", "/tmp/workbuddy"],
    "blocked_paths": ["/etc", "/var", "/System"],
    "blocked_commands": ["rm -rf /", "sudo", "shutdown", "mkfs"],
    "allowed_env": ["HOME", "PATH"],
    "blocked_env": ["AWS_SECRET_ACCESS_KEY", "DATABASE_PASSWORD"],
    "network": "workspace_only"
}
```

教学版在 Python 中用 `SANDBOX_CONFIG`、`classify_safety` 和 `check_sandbox` 实现命令分级与准入判断：

```python
import os
import re
import subprocess

SANDBOX_CONFIG = {
    "allowed_paths": [os.getcwd(), "/tmp"],
    "blocked_paths": ["/etc", "/var", "/System", "/usr"],
    "blocked_commands": ["rm -rf /", "sudo ", "shutdown", "reboot", "mkfs", "dd if="],
    "high_risk_zones": ["Desktop", "Downloads", "Documents"],
    "destructive_commands": ["rm ", "rmdir", "mv ", "rename", "truncate", "> "],
    "safe_commands": [
        "ls", "cat", "head", "tail", "grep", "find", "echo", "pwd",
        "wc", "sort", "uniq", "diff", "which", "file", "stat",
    ],
    "max_batch_files": 10,
}


def classify_safety(command: str) -> str:
    """按从严到宽的顺序给命令定级，第一个命中的分支决定结果。"""
    cmd = command.strip()

    # 1. 系统级高危命令：一律禁止
    for blocked in SANDBOX_CONFIG["blocked_commands"]:
        if blocked in cmd:
            return "BLOCKED"

    # 2. 个人文件高风险区 + 删除/移动动作
    for zone in SANDBOX_CONFIG["high_risk_zones"]:
        if zone in cmd and ("rm" in cmd or "mv" in cmd or "delete" in cmd):
            return "HIGH_RISK"

    # 3. 一般破坏性命令（修改/删除/重定向覆盖）
    for destructive in SANDBOX_CONFIG["destructive_commands"]:
        if destructive in cmd:
            return "DESTRUCTIVE"

    # 4. 只读安全命令（看第一个词）
    first_word = cmd.split()[0] if cmd.split() else ""
    if first_word in SANDBOX_CONFIG["safe_commands"]:
        return "SAFE"

    # 5. 未归类命令（如 python / git / npm）
    return "UNKNOWN"


def check_sandbox(command: str) -> tuple[bool, str]:
    """返回 (是否允许执行, 原因说明)。"""
    level = classify_safety(command)

    if level == "BLOCKED":
        return False, "BLOCKED: Command matches blocked pattern"

    # 禁止路径使用边界正则匹配，避免把 /tmp/usrdata.txt 误判成 /usr
    for path in SANDBOX_CONFIG["blocked_paths"]:
        pattern = (
            r"(?:^|[\s'\"<>|;&()`])"
            + re.escape(path)
            + r"(?=[/\s'\"<>|;&()`]|$)"
        )
        if re.search(pattern, command):
            return False, f"BLOCKED: Touches blocked path {path}"

    if level == "HIGH_RISK":
        return False, "HIGH_RISK: Touches personal file zone — requires explicit consent"

    if level == "DESTRUCTIVE":
        return True, "CAUTION: Destructive command — proceed with care"

    if level == "UNKNOWN":
        return True, "UNKNOWN: Command not classified — executing with audit"

    return True, "SAFE: Read-only command"
```

注意这里两个非常值得细看的实现细节：

1. **禁止路径为什么要写边界正则？**  
   如果直接写 `"/usr" in command`，那么合法命令 `cat /tmp/usrdata.txt` 因为包含子串 `/usr` 就会被冤枉。正则要求 `/usr` 左边必须是行首、空白或 shell 分隔符，右边必须是 `/`、空白、分隔符或行尾：
   - `cat /tmp/usrdata.txt`：`/usr` 左边是 `p`、右边是 `d`，都不是边界 → **放行**。
   - `cat /usr/bin/ls`：`/usr` 左边是空格、右边是 `/` → **拦截**。
2. **字符串子串匹配的固有局限（误拦与漏拦）**：  
   - **误拦**：`rm -rf /tmp/test` 删的是允许目录 `/tmp`，但字符串里恰好包含 `"rm -rf /"` 这 8 个字符，命中第 1 条直接 `BLOCKED`。
   - **漏拦**：把参数顺序换一下写成等价的危险命令（例如把 `-rf` 换成 `-fr`），字面上不再包含 `"rm -rf /"`，就会滑落到第 3 条判为 `DESTRUCTIVE` 放行。
   这说明**字符串检查只能当第一道筛子，绝不能代替操作系统内核沙盒**。

### 2. 个人文件安全规则：提示规则 vs 代码规则

针对用户的个人目录（桌面、下载、文稿），WorkBuddy 定义了六条安全准则，写进系统提示词并在部分环节由代码拦截：

| 规则 | 含义 | 在教学版里靠谁执行 |
|------|------|--------------------|
| 扫描 = 只读 | 盘点目录时只生成报告，不改文件 | 系统提示词约束模型 |
| 模糊请求 = 先问 | 范围不清楚时先向用户确认 | 系统提示词约束模型 |
| 破坏性操作 = 确认 | 列出影响范围，等待明确同意 | `Desktop/Downloads/Documents` + `rm/mv` 由代码拦截；其余靠提示词与生产 UI |
| 备份优先 | 移动、重命名、删除前先留备份 | 规范要求（支持撤销的基础） |
| 用 `trash`，不用 `rm` | 删除走废纸篓，不直接抹除 | 系统提示词约束模型 |
| 每次批量最多 10 个文件 | 控制单次误操作爆炸半径 | 教学版仅写进 `SYSTEM` 提示词，**代码未统计文件数** |

区分「提示规则」和「代码规则」非常重要：写进 System Prompt 的规则只是对模型的请求，如果模型一次性拼出删除 50 个普通文件的命令，只要不触发禁止模式和高风险目录，`check_sandbox` 依然会放行。真正硬性的边界必须下沉到代码或 OS 层。

### 3. `run_with_sandbox`：为什么执行前要先写一条 `started`？

```python
def run_with_sandbox(command: str, disable_sandbox: bool = False) -> str:
    """经过沙盒检查并全链路写入审计日志后执行命令。"""
    # 1. 沙盒检查（除非显式绕过；生产环境中绕过必须弹 UI 获用户同意）
    if not disable_sandbox:
        allowed, reason = check_sandbox(command)
        if not allowed:
            append_audit_entry(
                "sandbox_block",
                {"command": command, "reason": reason},
                "blocked",
            )
            return f"Error: {reason}"

    # 2. 执行前先写一条 started 记录
    append_audit_entry(
        "command_execute",
        {
            "command": command,
            "safety": classify_safety(command),
            "sandbox_disabled": disable_sandbox,
        },
        "started",
    )

    # 3. 真正执行子进程
    try:
        r = subprocess.run(
            command, shell=True, cwd=os.getcwd(),
            capture_output=True, text=True, timeout=60,
        )
        output = (r.stdout + r.stderr).strip()
        result = output[:50000] if output else "(no output)"

        # 4. 执行完成后写结果摘要（截断前 500 字符）
        append_audit_entry(
            "command_result",
            {"command": command, "exit_code": r.returncode},
            result[:500],
        )
        return result
    except subprocess.TimeoutExpired:
        append_audit_entry("command_timeout", {"command": command}, "60s timeout")
        return "Error: Timeout (60s)"
    except Exception as e:
        append_audit_entry("command_error", {"command": command}, str(e))
        return f"Error: {e}"
```

- **被拦截的命令**：只写 **1 条** `sandbox_block`，子进程根本不会启动。
- **被放行的命令**：先写 **1 条** `command_execute`（`started`），跑完再写 **1 条** `command_result`（或 `command_timeout` / `command_error`），共 **2 条**。
- **为什么要先写 `started`？** 如果子进程跑到一半引发整机断电或进程崩溃，事后翻审计日志会看到一条没有配对 `command_result` 的 `command_execute`——「开始了但没结束」本身就是定位故障现场的关键线索。
- **`dangerouslyDisableSandbox` 参数**：Bash 工具 Schema 中声明了这个布尔开关。生产环境里模型一旦设为 `true`，UI 必须弹窗让用户明确点「允许」；即使放行，`command_execute` 的 `params` 里也会忠实记下 `"sandbox_disabled": true` 和原本的 `"safety"` 等级，做到绕过必留痕。

---

## 工作原理四：macOS 操作系统级三层安全架构

前面看到应用级字符串检查可能被变形命令绕过。桌面端 WorkBuddy 之所以敢让 agent 跑本地任务，是因为底下还垫着 macOS 内核强制执行的安全机制：

```
┌──────────────────────────────────────────┐
│ 第 1 层：macOS App Sandbox（内核级）       │ ← 内核 AMFI + sandboxd 强制，应用代码绕不过
│  ├─ Entitlements 权限清单（默认拒绝）       │
│  ├─ FileProvider 文件访问代理              │
│  ├─ NetworkExtension 网络出口过滤          │
│  └─ App Group 跨进程共享容器               │
├──────────────────────────────────────────┤
│ 第 2 层：WorkBuddy 沙盒（应用级）          │ ← sandbox-config.json、路径白名单、命令黑名单
├──────────────────────────────────────────┤
│ 第 3 层：权限审批（用户级）                │ ← ask / allow / deny、MCP Trust 模型
└──────────────────────────────────────────┘
```

内核层看的是**真实的系统调用（要打开哪个路径、连哪个 IP）**，而不是命令字符串长什么样。即使应用级 `check_sandbox()` 有 bug 放行了危险写法，只要进程没有对应目录的内核授权，系统调用依然会被直接拒绝。

### 五个核心系统组件与一个路径工具类

| 组件 | 解决什么问题 | 存什么 / 管什么 | 缺了它会怎样 |
|------|--------------|-----------------|--------------|
| **App Sandbox + Entitlements** | 应用越权访问系统文件 | `Info.plist` 声明最小权限（网络客户端、用户选中文件读写、App Group） | 应用一旦被诱导执行任意读写，全盘裸奔 |
| **FileProvider** | 沙盒容器外如何读写用户项目目录 | 用户在界面选中项目目录后由 OS 授权，读写经代理转发并在 OS 层留痕 | 要么完全读不了项目文件，要么只能彻底关掉沙盒 |
| **NetworkExtension** | 防止恶意 Skill 把源码发往外部服务器 | 执行 `"network": "workspace_only"`，内核层只放行工作区内部与白名单域名 | 应用层代理设置可被子进程绕过，造成数据外泄 |
| **App Group** | 多进程（Electron 主进程、Node Sidecar、CLI 会话进程）怎么实时共享日志 | 共享容器 `~/Library/Group Containers/group.com.workbuddy.workbuddy/` 下的 `audit-log/`、`sessions/` 等 | 若日志写在 CLI 进程的**私有目录**，主进程无权进入读取，UI 无法实时展示审计记录 |
| **Crashpad** | 进程段错误崩溃时，审计只记了 `started`，不知道死在哪行底层代码 | 捕获崩溃转储（栈追踪、寄存器、线程信息）上报分析服务 | 只有「做了什么」（审计），没有「在哪中断」（崩溃栈），事故拼图缺一半 |

### `SandboxHelper`：为什么 `realpath` 和斜杠边界缺一不可？

在应用内校验文件路径时，最容易被两种手法欺骗：**符号链接（替身）穿越**与**同名前缀目录碰撞**。看完整版路径校验写法：

```python
import os


class SandboxHelper:
    """路径解析与白名单校验。"""

    def resolve_path(self, path: str, cwd: str) -> str:
        """展开 ~、拼接相对路径，并用 realpath 跟随符号链接到底。"""
        expanded = os.path.expanduser(path)
        if not os.path.isabs(expanded):
            expanded = os.path.join(cwd, expanded)
        return os.path.realpath(expanded)

    def is_path_allowed(self, path: str, allowed_dirs: list[str]) -> bool:
        """判断真实路径是否位于允许目录之内（含目录本身）。"""
        resolved = self.resolve_path(path, os.getcwd())
        for allowed_dir in allowed_dirs:
            base = self.resolve_path(allowed_dir, os.getcwd()).rstrip("/")
            if resolved == base or resolved.startswith(base + "/"):
                return True
        return False
```

两处防护各自挡住一种绕过：

1. **`os.path.realpath()` 防符号链接**：假设允许目录是 `/tmp/sbx/project`，攻击者在里面建一个软链接 `ln -s /etc /tmp/sbx/project/link`，然后请求读取 `/tmp/sbx/project/link/hosts`。如果只看字面字符串，它确实以 `/tmp/sbx/project` 开头；调用 `realpath` 后会暴露出真实路径 `/private/etc/hosts`（macOS 下 `/etc` 指向 `/private/etc`），立刻被拒绝。
2. **`resolved == base or resolved.startswith(base + "/")` 防同名前缀目录**：如果偷懒只写 `resolved.startswith(base)`，那么隔壁目录 `/tmp/sbx/project2/secret.txt` 因为前几个字母也是 `/tmp/sbx/project`，就会被误判放行。补上 `+ "/"` 后，`/project2` 不匹配 `/project/`，边界才严密。

---

## 动手跑通：从零验证审计链、拦截与篡改检测

下面在本地新建一个独立脚本，**不需要配置任何大模型 API Key**，就能完整体验命令执行审计、沙盒拦截、链式哈希查看以及三种篡改检测实验。

### 1. 环境准备

只需 Python 3.10+ 标准库即可运行离线实验（若要接入大模型自动循环，再额外 `pip install anthropic python-dotenv`）：

```bash
mkdir -p ~/audit-sandbox-lab && cd ~/audit-sandbox-lab
python3 -V
```

### 2. 创建最小完整可运行脚本 `lab_s23.py`

将前文讲过的哈希链、沙盒分级与离线交互终端合成为单个文件 `lab_s23.py`：

```python
#!/usr/bin/env python3
import hashlib
import json
import os
import re
import subprocess
from datetime import datetime
from pathlib import Path

GENESIS_HASH = "0" * 64
AUDIT_DIR = Path(os.environ.get("WORKBUDDY_HOME", "./.audit_home")) / "audit-log"
AUDIT_DIR.mkdir(parents=True, exist_ok=True)

SANDBOX_CONFIG = {
    "allowed_paths": [os.getcwd(), "/tmp"],
    "blocked_paths": ["/etc", "/var", "/System", "/usr"],
    "blocked_commands": ["rm -rf /", "sudo ", "shutdown", "reboot", "mkfs", "dd if="],
    "high_risk_zones": ["Desktop", "Downloads", "Documents"],
    "destructive_commands": ["rm ", "rmdir", "mv ", "rename", "truncate", "> "],
    "safe_commands": ["ls", "cat", "head", "tail", "grep", "find", "echo", "pwd"],
}


def audit_log_path() -> Path:
    return AUDIT_DIR / f"{datetime.now().strftime('%Y-%m-%d')}.jsonl"


def audit_head_path() -> Path:
    return AUDIT_DIR / f"{datetime.now().strftime('%Y-%m-%d')}.head.json"


def compute_hash(entry_data: dict, prev_hash: str) -> str:
    data = {k: v for k, v in entry_data.items() if k != "hash"}
    payload = json.dumps(data, sort_keys=True, ensure_ascii=False) + prev_hash
    return hashlib.sha256(payload.encode("utf-8")).hexdigest()


def append_audit_entry(action: str, params: dict, result: str) -> str:
    entry = {
        "timestamp": datetime.now().isoformat(),
        "action": action,
        "params": params,
        "result": result,
    }
    path = audit_log_path()
    prev_hash = GENESIS_HASH
    if path.exists():
        content = path.read_text(encoding="utf-8").strip()
        if content:
            try:
                prev_hash = json.loads(content.split("\n")[-1])["hash"]
            except (json.JSONDecodeError, KeyError):
                prev_hash = GENESIS_HASH

    entry["hash"] = compute_hash(entry, prev_hash)
    with open(path, "a", encoding="utf-8") as f:
        f.write(json.dumps(entry, ensure_ascii=False) + "\n")

    count = sum(1 for ln in path.read_text(encoding="utf-8").split("\n") if ln.strip())
    audit_head_path().write_text(
        json.dumps({"count": count, "head": entry["hash"]}, sort_keys=True),
        encoding="utf-8",
    )
    return entry["hash"]


def read_today_entries() -> list:
    path = audit_log_path()
    if not path.exists():
        return []
    out = []
    for line in path.read_bytes().split(b"\n"):
        if not line.strip():
            continue
        try:
            out.append(json.loads(line.decode("utf-8")))
        except (UnicodeDecodeError, json.JSONDecodeError):
            out.append({"action": "<unreadable line>", "result": "run /verify"})
    return out


def verify_chain() -> tuple[bool, int]:
    path = audit_log_path()
    if not path.exists():
        return True, 0
    entries = [ln for ln in path.read_bytes().strip().split(b"\n") if ln.strip()]
    if not entries:
        head = audit_head_path()
        if head.exists():
            anchor = json.loads(head.read_text(encoding="utf-8"))
            return anchor.get("count", 0) == 0, 0
        return True, 0

    prev_hash = GENESIS_HASH
    for i, line in enumerate(entries):
        try:
            entry = json.loads(line.decode("utf-8"))
        except (UnicodeDecodeError, json.JSONDecodeError):
            return False, i
        if entry.get("hash") != compute_hash(entry, prev_hash):
            return False, i
        prev_hash = entry["hash"]

    head = audit_head_path()
    if head.exists():
        anchor = json.loads(head.read_text(encoding="utf-8"))
        if anchor.get("count") != len(entries) or anchor.get("head") != prev_hash:
            return False, len(entries)
    return True, len(entries)


def classify_safety(command: str) -> str:
    cmd = command.strip()
    if any(b in cmd for b in SANDBOX_CONFIG["blocked_commands"]):
        return "BLOCKED"
    for zone in SANDBOX_CONFIG["high_risk_zones"]:
        if zone in cmd and any(op in cmd for op in ("rm", "mv", "delete")):
            return "HIGH_RISK"
    if any(d in cmd for d in SANDBOX_CONFIG["destructive_commands"]):
        return "DESTRUCTIVE"
    first = cmd.split()[0] if cmd.split() else ""
    return "SAFE" if first in SANDBOX_CONFIG["safe_commands"] else "UNKNOWN"


def check_sandbox(command: str) -> tuple[bool, str]:
    level = classify_safety(command)
    if level == "BLOCKED":
        return False, "BLOCKED: Command matches blocked pattern"
    for path in SANDBOX_CONFIG["blocked_paths"]:
        pat = r"(?:^|[\s'\"<>|;&()`])" + re.escape(path) + r"(?=[/\s'\"<>|;&()`]|$)"
        if re.search(pat, command):
            return False, f"BLOCKED: Touches blocked path {path}"
    if level == "HIGH_RISK":
        return False, "HIGH_RISK: Touches personal file zone — requires explicit consent"
    return True, f"{level}: allowed"


def run_with_sandbox(command: str) -> str:
    allowed, reason = check_sandbox(command)
    if not allowed:
        append_audit_entry("sandbox_block", {"command": command, "reason": reason}, "blocked")
        return f"Error: {reason}"
    append_audit_entry("command_execute", {"command": command, "safety": classify_safety(command)}, "started")
    r = subprocess.run(command, shell=True, capture_output=True, text=True, timeout=60)
    result = ((r.stdout + r.stderr).strip() or "(no output)")[:50000]
    append_audit_entry("command_result", {"command": command, "exit_code": r.returncode}, result[:500])
    return result


if __name__ == "__main__":
    print(f"日志位置: {audit_log_path()}")
    print("输入: /sh <命令> | /audit | /chain | /verify | q")
    while True:
        q = input("s23 >> ").strip()
        if q in ("q", "quit", "exit"):
            break
        if q.startswith("/sh "):
            print(run_with_sandbox(q[4:].strip()))
        elif q == "/audit":
            for i, e in enumerate(read_today_entries(), 1):
                print(f"  {i:>2}  {e.get('action', ''):<18}  {str(e.get('result', ''))[:30]}")
        elif q == "/chain":
            prev = GENESIS_HASH
            for i, e in enumerate(read_today_entries(), 1):
                print(f"  Entry {i}: action={e.get('action')} prev={prev[:16]}... hash={e.get('hash','')[:16]}...")
                prev = e.get("hash", GENESIS_HASH)
        elif q == "/verify":
            ok, n = verify_chain()
            print(f"  ✓ 审计链完整 — {n} 条记录" if ok else f"  ✗ 审计链断裂 — 第 {n+1} 条记录异常!")
```

### 3. 启动并验证正常链与拦截

启动交互终端：

```bash
python3 lab_s23.py
```

依次输入以下命令：

```text
s23 >> /sh echo hi
hi
s23 >> /sh echo bye
bye
s23 >> /sh rm -rf /tmp/test
Error: BLOCKED: Command matches blocked pattern
s23 >> /audit
   1  command_execute     started
   2  command_result      hi
   3  command_execute     started
   4  command_result      bye
   5  sandbox_block       blocked
s23 >> /chain
  Entry 1: action=command_execute prev=0000000000000000... hash=2a1e1edb0a3f9da4...
  Entry 2: action=command_result  prev=2a1e1edb0a3f9da4... hash=754593069e485c92...
  Entry 3: action=command_execute prev=754593069e485c92... hash=8ee749e3b4ea2d07...
  Entry 4: action=command_result  prev=8ee749e3b4ea2d07... hash=a54029cf923d5def...
  Entry 5: action=sandbox_block   prev=a54029cf923d5def... hash=7f5d73eb75ff8f8e...
s23 >> /verify
  ✓ 审计链完整 — 5 条记录
s23 >> q
```

可以看到：每条新记录的 `prev` 都精确等于上一条的 `hash`，两条放行命令各写 2 条记录，拦截命令只写 1 条 `sandbox_block`。

### 4. 亲手验证三种篡改场景

先备份完好的日志，再逐个破坏并观察 `/verify`：

```bash
LOG=$(ls ./.audit_home/audit-log/*.jsonl)
cp "$LOG" /tmp/audit.bak

# 实验 A：篡改中间第 2 条的 result（hi -> HI）
sed -i.tmp 's/"result": "hi"/"result": "HI"/' "$LOG" && rm -f "$LOG.tmp"
printf '/verify\nq\n' | python3 lab_s23.py
# 预期输出：✗ 审计链断裂 — 第 2 条记录异常!

# 还原后做实验 B：直接删掉最后一行（测试删尾检测）
cp /tmp/audit.bak "$LOG"
sed -i.tmp '$d' "$LOG" && rm -f "$LOG.tmp"
printf '/verify\nq\n' | python3 lab_s23.py
# 预期输出：✗ 审计链断裂 — 第 5 条记录异常!（前 4 条链自身合法，但与 head.json 的 count=5 冲突）

# 恢复干净状态并清理实验目录
cp /tmp/audit.bak "$LOG"
rm -f /tmp/audit.bak
```

---

## 新手常见坑（现象 → 原因 → 处理）

### 坑 1：macOS 终端运行 `python xxx.py` 报错 `zsh: command not found: python`

- **现象**：照着命令敲 `python` 直接提示找不到命令。
- **原因**：macOS 与 Homebrew 默认只安装 `python3` 可执行文件，未激活虚拟环境时没有 `python` 别名。
- **处理**：直接改用 `python3 xxx.py`，或先 `source .venv/bin/activate`（也可直接写 `.venv/bin/python xxx.py`）。

### 坑 2：用 `startswith` 校验允许目录，导致兄弟目录越权访问

- **现象**：白名单配了 `/Users/me/project`，结果 `/Users/me/project2/secret.env` 也被判定为允许。
- **原因**：字符串 `"/Users/me/project2/..."` 的前 17 个字符确实是 `"/Users/me/project"`，`startswith` 只比字符前缀，不懂目录层级。
- **处理**：先 `os.path.realpath()` 去符号链接，再判断 `resolved == base or resolved.startswith(base + "/")`。

### 坑 3：子进程原样继承环境变量，泄露 `ANTHROPIC_API_KEY`

- **现象**：`subprocess.run(cmd, shell=True)` 未传 `env` 参数时，子进程拿到父进程全部环境变量；一旦 agent 执行 `env` 或打印环境，模型密钥就会进入工具输出与审计日志。
- **处理**：按白名单构造最小环境字典传给 `subprocess.run`（注意：即使在 macOS 上不传 `PATH`，`/bin/sh` 也会用内置默认路径找到 `ls` 等基础命令，但过滤掉密钥变量后，子进程里就彻底读不到 API Key 了）。

---

## 扩展练习（含完整设计思路）

### 练习 1：给审计日志设计 `undo`（撤销）机制

光靠 `{"action": "command_execute", "params": {"command": "rm -rf ./cache"}}` 这条记录本身**无法撤销**——因为审计只记了「执行了什么命令」，没有保存被删文件的原始内容。要让破坏性动作可逆，必须在执行前配合「备份优先 / 移入回收站」策略：

- **不可逆动作**（外部网络请求、无备份直接抹除）：标记 `reversible: false`。
- **可逆动作**（文件写入、重命名、移入废纸篓）：执行前把旧文件拷入快照目录，在审计记录 `params` 中额外写入 `"backup_path"` 与 `"target_path"`；`undo` 时按 `backup_path` 拷回并追加一条 `"action": "audit_undo"` 记录（绝不删除原审计行）。

### 练习 2：`allowed_paths` 支持单层通配符（如 `/Users/me/project/*`）

如果希望 `/Users/me/project/*` 只允许访问 `project` 下直接子文件、不允许钻进更深层子目录：

```python
def match_single_level_wildcard(path: str, pattern: str) -> bool:
    """匹配形如 /Users/me/project/* 的单层目录白名单。"""
    resolved = os.path.realpath(os.path.expanduser(path))
    if pattern.endswith("/*"):
        prefix = os.path.realpath(os.path.expanduser(pattern[:-2])).rstrip("/") + "/"
        # 1. 必须以 prefix 开头（防 project2 碰撞）
        # 2. 去掉 prefix 后剩余部分非空且不含 '/'（防 logs/app.txt 多层子目录）
        rest = resolved[len(prefix):]
        return resolved.startswith(prefix) and bool(rest) and ("/" not in rest)
    base = os.path.realpath(os.path.expanduser(pattern)).rstrip("/")
    return resolved == base or resolved.startswith(base + "/")
```

### 练习 3：子进程环境变量白名单过滤

执行命令时只暴露 `allowed_env` 中的安全变量，隐藏云密钥与数据库密码：

```python
ALLOWED_ENV = {"HOME", "PATH", "LANG", "TERM"}

def build_safe_env() -> dict[str, str]:
    """只保留白名单中的环境变量传给子进程，隔离 ANTHROPIC_API_KEY 等敏感凭据。"""
    return {k: v for k, v in os.environ.items() if k in ALLOWED_ENV}

# 调用方式：subprocess.run(command, shell=True, env=build_safe_env(), ...)
```

---

## 本章边界：做了什么，没做什么

- **已实现**：SHA256 哈希链构造与按天 JSONL 追加写入、`head.json` 链外锚点防删尾、命令安全六级分类与路径边界正则、执行前后三段审计记录。
- **故意简化的教学边界**：
  1. 教学版沙盒检查基于命令字符串与正则，未启用 OS 内核隔离；遇到参数换序（如 `rm -fr`）或复杂 shell 脚本时无法靠字符串兜底，生产环境必须依赖 macOS App Sandbox / Linux namespace / 容器隔离。
  2. 教学版 `verify_chain` 只校验**当天**单个日志文件，且 `head.json` 存在本机同目录；生产环境应跨天连续锚定并将锚点推送到远端 WORM 存储。
  3. 教学版 `dangerouslyDisableSandbox` 未接图形界面审批弹窗，「最多 10 个文件」也仅写在系统提示词中而未在代码层解析参数个数。

---

## 下一章预告

到这里，从最基础的 `while True` 工具循环，到记忆、上下文压缩、技能、MCP、子智能体、SQLite 持久化、定时调度，再到今天的哈希链审计与沙盒，23 个独立机制已经全部拆解完毕。但它们在真实桌面智能体里并不是 23 个孤岛——下一章（s24 Comprehensive）将把所有机制收拢回同一个主循环，看清完整系统的全貌。

---

## 你应该能回答（自检清单）

1. 只有沙盒没有审计、只有审计没有沙盒、只有审批没有沙盒，各自会漏掉什么问题？
2. 第 3 条审计记录的 `hash` 是由哪两部分输入算出来的？为什么要排除 `hash` 字段本身并开启 `sort_keys=True`？
3. 攻击者修改了第 1 条记录的内容并重算了第 1 条自己的 `hash`，没改第 2、3 条，`verify_chain` 会在第几条报错？为什么？
4. 为什么纯哈希链发现不了「删掉末尾几行」？`head.json` 记了哪两个字段来补这个洞？如果攻击者拿到整机权限，锚点应该放去哪里？
5. 为什么 `run_with_sandbox` 要在子进程启动**之前**先写一条 `command_execute (started)`？
6. `SandboxHelper` 里的 `os.path.realpath()` 和 `startswith(base + "/")` 各自防范的是哪一种路径绕过？
