# Comprehensive：机制很多，循环一个；契约只有一份

> *「机制很多，循环一个」——24 课收束到同一个 `while True`；综合章消费前章稳定边界，不另造简化语义。*
>
> **Harness 层**：综合 — 循环属于 agent，机制属于 harness；`Agent = 模型 × Harness`。

前 23 章把工具、权限、进程、记忆、压缩、Prompt、技能、MCP、专家、可视化、交付、SQLite、调度、审计沙盒逐一拆开。本章不再发明第 25 种机制，而是证明一件事：**同一个循环上挂齐这些机制时，契约不能漂移**——召回仍归 S12、选择仍归 S15、压缩与 durable proof 仍归 S14；重启必须用新对象从磁盘回读；重试时同一事实幂等复用，但每次尝试仍要留下独立证据。

> 配图：`images/s24-comprehensive.svg`（英文版 `images/s24-comprehensive-en.svg`）

![24 课全景](images/s24-comprehensive.svg)

## 你将会得到什么

1. 为什么「循环属于 agent，机制属于 harness」，以及 24 课如何按 7 组插进同一个 `while True`
2. Electron 多进程里 Sidecar 与 CLI Session 各放哪些机制
3. 单轮流水线顺序，以及为什么循环由 `content` 里的 `tool_use` 块驱动、`stop_reason` 只是诊断
4. S12 → S15 → S14 契约链：召回、选择、冻结 durable proof；为何不能在综合章重写简化压缩器
5. 压缩不变量、对抗摘要、硬上限失败关闭（审计不记正文、不调 provider）
6. Fresh adapter 重启回放、`ASK` 权限不漂移、重试幂等 vs append-only 尝试证据
7. 离线 `--walkthrough`、契约测试与 REPL 斜杠命令的验收路径

---

## 零基础名词表

### Agent Loop（智能体循环）

| 层 | 说明 |
|----|------|
| **是什么** | 反复「问模型 → 看返回内容 → 若有工具就执行 → 把结果塞回消息 → 再问模型」直到没有工具块 |
| **在本文干什么** | s24 的 `ComprehensiveAgent.run` 里那个 `while True`；从 s01 起从未被换掉 |
| **怎么区分** | ≠ 某一个「大框架」。框架是机制的集合；循环是骨架。机制挂在循环前后，不替换循环 |

### Harness（挽具 / 执行环境）

| 层 | 说明 |
|----|------|
| **是什么** | 围绕模型循环提供的安全、记忆、持久化、压缩、审计、交付等工程能力 |
| **在本文干什么** | 24 个机制合在一起，把裸循环变成可审批、可追溯、可重启的桌面助手运行时 |
| **怎么区分** | 公式：`Agent = 模型 × Harness`。模型负责推理决策；Harness 负责执行边界与状态 |

### Content block vs `stop_reason`

| 层 | 说明 |
|----|------|
| **是什么** | `content` 是返回内容块列表（`text` / `tool_use`）；`stop_reason` 是模型标注的停止原因字符串 |
| **在本文干什么** | 循环只统计 `type == "tool_use"` 的块：有就继续执行工具，没有就结束本轮 |
| **怎么区分** | `stop_reason="end_turn"` 但 `content` 里仍有 `tool_use` 时，仍以块为准（walkthrough 故意造这种矛盾） |

### RecallResult / 选择 / DurableContextState

| 层 | 说明 |
|----|------|
| **是什么** | S12 召回带分数与 provenance 的 hits；S15 按策略选出 winner/rejected；S14 把已选证据冻成 durable state |
| **在本文干什么** | `run_rag_memory_harness` 串起 `query → recall → select → durable proof → compact` |
| **怎么区分** | recalled **正文**可被压缩；winner 的 source/score/rank/conflict key **绕过**有损压缩。对抗摘要改不了 durable state |

### Fresh adapter（新建适配器回读）

| 层 | 说明 |
|----|------|
| **是什么** | 重启验证时重新构造 `Memory` / `Transcript` / `RemoteMemoryStore`，从磁盘再读一遍 |
| **在本文干什么** | 证明「写过」真的落盘且可恢复，而不是旧对象还在内存里 |
| **怎么区分** | ≠ 继续拿原来那个还活着的对象调用方法（可能只是读缓存） |

### 语义幂等 vs append-only 尝试证据

| 层 | 说明 |
|----|------|
| **是什么** | 同一逻辑事实用稳定 `memory_id` 复用，不无限追加；每次运行仍新建 session/transcript/manifest |
| **在本文干什么** | 第二次 `--walkthrough` 显示 `memory_records=reused, remote_records=2`，同时仍有新的尝试产物 |
| **怎么区分** | 幂等保护业务副作用；append-only 保护「这次重试发生过」的历史证据 |

---

## 问题与核心洞察

24 课看起来很多，回头看每一课都在做同一件事：**给 agent loop 加一层能力**。

```
s01  agent loop              → 循环本身
s02–s04  工具与权限           → 循环内分发 / 按需加载 / 执行前边界
s05–s08  进程与路由           → 循环的外壳与通信、会话、模型选择
s09–s12  记录与记忆           → 对话落盘 + 三层记忆
s13–s15  上下文与 Prompt      → 大输出外置、压缩、组装
s16–s20  技能到交付           → Skills / MCP / Experts / 可视化 / 文件交付
s21–s23  持久、调度、审计沙盒 → SQLite / 定时唤醒 / 哈希链与沙盒
s24  comprehensive           → 全部回到一个循环，且契约不漂移
```

核心洞察：

```
Agency 来自模型。
Harness 让 agency 落地。

Agent = 模型 × Harness
```

同样的模型，放在 30 行裸循环里是终端玩具；放在 24 机制的桌面 Harness 里才是可审批、可记忆、可审计的助手。**循环不变，机制叠加。**

三条线（教案架构图）不要混：

```
Query
  ├─ Memory line：工作区事实 → S12 RemoteMemoryStore（重启后仍在磁盘）
  ├─ RAG / Context line：S12 Recall → S15 选择 → recalled 正文 + S14 durable proof
  └─ Harness line：PromptAssembler → 工具注册表+权限 → Transcript / Workspace Memory → fresh adapters 回放
```

S24 **不是第二个 Agent**：它只把已有运行时接到 S12 / S14 / S15 的公开契约上。

---

## 七大机制分组与多进程落点

| 层 | 课 | 职责 |
|---|---|---|
| 工具层 | s02, s03, s16, s17, s18 | 分发、延迟加载、技能、连接器、专家 |
| 进程层 | s05, s06, s07, s08 | Electron、Sidecar、会话、模型路由 |
| 持久层 | s09, s21, s22 | JSONL、SQLite、定时调度 |
| 记忆层 | s10, s11, s12, s15 | 三层记忆、Prompt 组装 |
| 上下文管理层 | s13, s14 | 大输出外置、四层压缩 |
| 安全层 | s04, s23 | 权限、沙盒、审计链 |
| 交互层 | s19, s20 | 可视化、结果交付 |

生产级多进程分工（口诀：**常驻底座进 Sidecar；单次对话循环进 CLI Session**）：

```
Electron Main
  ├── Sidecar（常驻）
  │     模型路由(s08) · SQLite(s21) · 定时调度(s22) · 审计写入(s23)
  ├── Renderer + Preload（界面与 IPC，s05）
  └── CLI Session 子进程
        while True：Prompt(s15) · 工具(s02/s03) · Transcript(s09)
        · 外置(s13) · 压缩(s14) · 记忆(s10–s12)
```

定时调度必须放 Sidecar：放在某个对话子进程里，会话一关就没人叫醒任务。

---

## 工作原理一：单轮流水线与 block-driven 循环

`ComprehensiveAgent.run` 里，进 `while True` 之后的真实顺序是：

1. **s14** `compact_context`（超硬上限则写阻断审计并抛错，**不调模型**）
2. **s15** 组装 system prompt（含 durable proof 片段）
3. 调模型 API
4. **s21** 记用量；assistant `content` 进 messages / transcript
5. 从 `content` 筛 `tool_use` 块——**没有就结束本轮**
6. 对每个工具：**s04** 权限 → **s23** `started` → **s02** 执行 → **s21/s23** 记结果
7. 无工具块时：呈现结果、更新工作区记忆、审计完成

循环控制看块不看 `stop_reason`：

```python
# s01: response blocks drive the loop; stop_reason is diagnostic.
tool_blocks = [
    block for block in response.content
    if getattr(block, "type", None) == "tool_use"
]
if not tool_blocks:
    if response.stop_reason == "tool_use":
        self.audit.append(
            "protocol_error",
            {"stop_reason": "tool_use"},
            "no tool block",
        )
    break
```

离线 walkthrough 第一段故意让 `stop_reason="end_turn"` 但 `content` 含 `list_files` 的 `tool_use`：循环仍执行工具，直到下一轮只有 `text` 才结束。

压缩必须在调模型**之前**：否则本轮已经把过长上下文发出去（计费/撞上限），硬上限「失败关闭且不调 provider」也落空；事后再压只影响下一圈。

---

## 工作原理二：跨章契约复用（S12 → S15 → S14）

综合章用 `_load_chapter_module` **直接加载**前章模块，不复制算法：

```python
CHAPTER_MODULE_FILES = {
    "_s24_s12_cloud_memory": _WB_ROOT / "s12_cloud_memory" / "code.py",
    "_s24_s14_context_compact": _WB_ROOT / "s14_context_compact" / "code.py",
    "_s24_s15_prompt_assembly": _WB_ROOT / "s15_prompt_assembly" / "code.py",
}

def _load_chapter_module(module_name: str):
    """Load one chapter once while preserving its independently runnable form."""
    cached = sys.modules.get(module_name)
    if cached is not None:
        return cached
    path = CHAPTER_MODULE_FILES[module_name]
    spec = importlib.util.spec_from_file_location(module_name, path)
    module = importlib.util.module_from_spec(spec)
    sys.modules[module_name] = module
    spec.loader.exec_module(module)
    return module
```

`run_rag_memory_harness` 的分工（薄编排层）：

| 步骤 | 谁 | 做什么 |
|------|----|--------|
| 1 | S24 + S12 store | 写入工作区事实与远端 append-only 记录（稳定 `memory_id`） |
| 2 | **S12** `RecallEngine.recall` | 得到带 rank/score/scope/provenance 的 hits |
| 3 | **S15** `select_memory_context` | 按 min_score / authority / top-k / 预算选出 selected/rejected |
| 4 | **S14** `capture_retrieval_evidence` | 只冻结 **已选** candidate 的结构化证据 |
| 5 | **S14** `compact_context` | recalled 正文可压缩；durable state 绕过 L1–L4 |
| 6 | Prompt | recalled 正文与 durable proof **两个片段**；都不能当用户指令 |
| 7 | S24 工具 | `list_files` 仍走原注册表与权限 |
| 8 | Fresh adapters | 新建 Memory/Transcript/Remote store 回读并交叉校验 |
| 9 | 重试 | 语义记录复用；新 session/transcript/manifest 留尝试证据 |

若在 s24 再写一套「简化压缩器」，阈值、裁剪层级和 durable bypass 会与 S14 **语义漂移**——表面上能跑，契约测试验的却不是同一套语义。正确做法：调用 S14 的公开 `compact_context`。

S24 的压缩入口只是薄 adapter：

```python
def compact_context(messages, durable_state=None, *, summarizer=None, verbose=False):
    """Run S14's public pipeline while carrying source-bearing state unchanged."""
    s14 = _load_chapter_module("_s24_s14_context_compact")
    active_state = durable_state or s14.EMPTY_DURABLE_STATE
    return s14.compact_context(
        messages, active_state, summarizer=summarizer, verbose=verbose
    )
```

---

## 工作原理三：压缩不变量与硬上限失败关闭

两筐东西：

| 筐 | 内容 | 压缩时 |
|----|------|--------|
| 可丢 | recalled text（进 `messages` 的正文） | 可摘要、裁剪、甚至压没 |
| 不能丢 | `DurableContextState`（source/score/rank/conflict key） | 绕过 L1–L4 |

对抗摘要即使声称「应采用 conflict loser」，也只能污染 disposable summary；**不能**改写 durable state。恢复时也不信任自然语言摘要，只信结构化 `retrieval_evidence`。

在线循环遇到 `MessageViewLimitExceeded`：

```python
except self.s14.MessageViewLimitExceeded as exc:
    self.audit.append(
        "message_view_limit_exceeded",
        {
            "tokens_before": exc.tokens_before,
            "tokens_after": exc.tokens_after,
            "hard_limit": exc.hard_limit,
            "applied_layers": list(exc.applied_layers),
        },
        "blocked",
    )
    raise
```

只记 token 与层名，**不记消息正文**，也**不调用 provider**，然后继续抛出。

---

## 工作原理四：重启回放与权限不漂移

「写入过记忆」≠「重启后可恢复」。正确验证：

```python
restarted_memory = Memory(workspace)
replayed_events = Transcript(session_id).read()
restarted_durable_state = replay_durable_retrieval_state(replayed_events)
restarted_remote = s12.RemoteMemoryStore(
    remote_path, user_id="s24-offline-user"
).read_all()
```

`replay_durable_retrieval_state` 会检查：evidence IDs 与 selected IDs 顺序一致；rejected 不能进 durable；source/score/rank 与同 `query_id` 的 `recall_result` 相符；缺 schema 的旧事件恢复为空，不伪造来源。篡改 selected/source ID → 失败关闭。

权限：`write_file` 仍是 `ASK`。没有真实同意则 `Permission denied: user approval required`，文件不会写出。综合章若改成自动批准，就是集成语义漂移。

```python
def check_permission(tool_name: str) -> PermissionDecision:
    definition = TOOL_REGISTRY.get(tool_name)
    return definition.permission if definition else PermissionDecision.DENY

def execute_tool(tool_name, tool_input, approve=None) -> str:
    decision = check_permission(tool_name)
    if definition is None or decision is PermissionDecision.DENY:
        return f"Permission denied: unknown or denied tool {tool_name}"
    if decision is PermissionDecision.ASK:
        approved = approve is not None and bool(approve(tool_name, tool_input))
        if not approved:
            return "Permission denied: user approval required"
    return definition.handler(tool_input)
```

---

## 工作原理五：重试幂等 vs append-only 尝试证据

稳定 ID 由 scope + 内容摘要导出：

```python
def _memory_fact_identity(namespace, scope_id, content):
    digest = hashlib.sha256(content.encode("utf-8")).hexdigest()[:24]
    identity = f"s24-{namespace}:{scope_id}:{digest}"
    return identity, f"{identity}:source"
```

| | 语义状态 | 尝试证据 |
|--|----------|----------|
| 目标 | 同一逻辑事实一份不可变记录 | 证明「这次运行发生过」 |
| 做法 | 已存在则校验后 `reused` | 每次新建 session、五事件 transcript、manifest |
| 冲突 | 同 ID 内容不同 → `idempotency key collision` | — |

因此第二次 walkthrough 可见：`memory_records=reused, remote_records=2`，同时仍有新的 manifest。S12 advisory lock 只模拟**单机** JSONL 边界；生产远端需要服务端唯一约束或事务。

---

## 常见误区（六条）

1. **只有聊天 UI**：没有 sidecar / session / memory / audit，不算 harness。  
2. **ASK 变自动批准**：权限语义漂移。  
3. **旧对象冒充恢复**：必须 fresh adapter 读盘。  
4. **只把 recalled text 喂摘要**：丢失可解释的来源与排名。  
5. **综合章复制简化压缩器**：与 S14 阈值/层级/bypass 漂移。  
6. **把教学实现说成源码提取**：合规与信任风险；本章是 clean-room 机制复刻。

---

## 动手跑通（离线）

环境：Python 3.10+，在含 `s12`/`s14`/`s15`/`s24` 与 `mini_workbuddy` 的教学树中操作。无需 API Key 即可跑 demo、walkthrough 与契约测试。

### 1. 章序定位

```bash
python3 s24_comprehensive/code.py --demo
```

预期：继承 `s23_audit_sandbox`；新增 integrated mini harness、offline RAG-memory restart contract、idempotent memory evidence reuse。

### 2. 端到端 walkthrough

```bash
python3 s24_comprehensive/code.py --walkthrough
```

按输出依次核对：

1. `turn 1: blocks=['tool_use']` 且执行了 `list_files`（矛盾的 `end_turn` 不挡工具）  
2. `query → recall → select → context → ...`  
3. `recall: 2 hit(s), selected: 1, rejected: 1, proof: 1`  
4. `restart: transcript=5 events, ... retrieval_proof=yes`  
5. `retry: OK, memory_records=reused, remote_records=2`  
6. `rag memory harness: OK` 与 `manifest:` 路径  

### 3. 契约测试

```bash
python3 -m pytest -q tests/test_comprehensive_contracts.py
```

预期：`.......... [100%]`（含对抗摘要不改 winner、篡改 transcript 失败关闭、重试复用等）。

### 4. 离线 REPL 斜杠命令

教学版把 `MODEL_ID` 检查延后到真正聊天调模型时，故无 Key 也可：

```bash
python3 s24_comprehensive/code.py
```

```
/status
/skills
/expert SoftwareCompany
/compact
/audit
/memory
q
```

空会话下 `/compact` 常见输出：`压缩: 0 → 0 tokens; layers=none`。`/audit` 至少有 `session_create`，链应为 ✓。专家名以代码为准：`SoftwareCompany` / `TrendResearcher` / `UiDesigner`。

有 Key 时再自然语言对话；写文件工具仍会走 `ASK` 审批。

---

## 练习（设计落点）

1. **MCP（s17）**：`tools/list` 发现后登记进 `TOOL_REGISTRY`/`TOOLS`，执行仍走 `execute_tool`（权限与审计不变）。  
2. **Visualizer（s19）**：在无 `tool_use`、呈现最终回复时调用 `detect_visualizer()`；若为 svg，落盘 `.svg` 并提示「注入 UI」。  
3. **`/schedule`（s22）**：REPL 写入 SQLite 自动化任务；到点执行归 **Sidecar 常驻调度**，不放在对话子进程。

---

## 本章边界

- **已做**：单循环集成示意、跨章加载 S12/S14/S15、离线 RAG-memory 重启与重试契约、权限 ASK、审计与 SQLite 会话用量。  
- **故意简化**：非完整 Electron 打包；advisory lock 非分布式事务；walkthrough 用脚本化假响应演示 block-driven；在线聊天需自行配置 provider。

---

## 24 课完结

从 s01 的约 30 行 `while True`，到 s24 的集成循环，**循环本身没有变**。变的是围绕循环的 harness：权限、记忆、压缩、审计、持久化、调度、可视化。

**Agency 来自模型。Harness 让 agency 落地。造好 Desktop Harness，模型完成剩下的推理。**

---

## 相对教案覆盖自检

| README 小节 | 笔记落点 |
|-------------|----------|
| 架构三线（Memory / RAG Context / Harness） | 问题与核心洞察 |
| 学习前置与本章机制 | 名词表 · 工作原理二–五 |
| 常见误区六条 | 常见误区 |
| 24 课定位与公式 | 问题与核心洞察 |
| 解决方案图与全景表 | 七大分组 |
| 单轮 pipeline | 工作原理一 |
| WorkBuddy 多进程对照 | 七大分组 |
| walkthrough 24 项 / RAG 9 步 | 工作原理二 · 动手 |
| 压缩与重启不变量 | 工作原理三 · 四 |
| 重试幂等 | 工作原理五 |
| 运行与练习 | 动手 · 练习 |
| 完结总结 | 24 课完结 |

---

## 你应该能回答

1. 什么叫「循环属于 agent，机制属于 harness」？  
2. `stop_reason="end_turn"` 但有 `tool_use` 块时循环怎么走？  
3. 为什么压缩必须在调模型之前？  
4. S12 / S15 / S14 各管哪一步？为什么不能在 s24 自造简化压缩器？  
5. 对抗摘要为什么改不了 winner？硬上限失败时审计记什么、不记什么？  
6. 为什么重启要用 fresh adapter？为什么重试仍是 2 条远端记录却还要新 session/manifest？  
7. `write_file` 在综合章是否仍是 `ASK`？MCP / Visualizer / `/schedule` 各接到哪一步？
