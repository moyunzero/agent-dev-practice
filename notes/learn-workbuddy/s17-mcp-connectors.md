# MCP Connectors：外接工具走标准协议，两道门才进工具池

> *Skill 告诉模型「怎么做」；MCP 让模型「能接上外部服务」。配置进 mcp.json 还不够——要 Trust 启进程，还要 Skill Grant 白名单，才进延迟工具池。*
>
> **Harness 层**：扩展生态第二层 — Skills → **MCP** →（下一课）Experts。

s16 的技能是操作指南（Prompt），不提供新的远程 API 能力。本章解决：怎样用**标准协议**把 GitHub / 飞书 / 文档等外接进来，又怎样用 **Trust ∩ Grant** 防止「发现了就能乱调」。

> 配图：`images/s17-mcp-connectors.svg`

## 你将会得到什么

1. 为何要 MCP：Skill ≠ 新能力；硬编码外接 API 难扩展  
2. 协议核心：`tools/list` / `tools/call`；资源 `resources/list`·`read`  
3. 生命周期四态：configured → disconnected → trusted → connected  
4. 两道门：Trust（进程）≠ Grant（Skill 白名单）；有效 = Trust ∩ Grant ∩ network  
5. 命名空间 `mcp__connector__tool`；提示里只有名+短描述  
6. ToolSearch → DeferExecute，两步都 fail-closed（防 TOCTOU）  
7. 生产对照（mcp.json / Sidecar / 落盘信任）；误区与练习方向；串 s18  

---

## 零基础名词表

### MCP（Model Context Protocol）

| 层 | 说明 |
|----|------|
| **是什么** | 一套标准约定：外部工具服务器用统一方法暴露「有哪些工具 / 怎么调用」 |
| **在本文干什么** | 让 agent 不用为每个服务写死 SDK；换连接器只换配置与进程 |
| **怎么区分** | ≠ Skill。Skill 是指南；MCP 是外接**能力**通道 |

### Connector（连接器）

| 层 | 说明 |
|----|------|
| **是什么** | 一个 MCP 服务进程（教学里用字典模拟），例如 github / feishu |
| **在本文干什么** | 配置在 `mcp.json`；Trust 后才启动并发现工具 |
| **怎么区分** | 连接器 ≠ 单个工具；一个连接器可暴露多个工具 |

### Trust（信任）

| 层 | 说明 |
|----|------|
| **是什么** | 用户是否允许这台连接器**进程启动**（大门钥匙） |
| **在本文干什么** | `/trust github` → 状态进入 trusted/connected；未信任工具池不可见 |
| **怎么区分** | Trust ≠ 授权调全部工具；后面还有 Grant |

### Grant / MCPPermissionGrant（技能侧白名单）

| 层 | 说明 |
|----|------|
| **是什么** | 当前 Skill 审核过的「允许调哪些 `mcp__…` 工具 + 是否允许网络」 |
| **在本文干什么** | `allows(tool)` 决定能否进延迟池、能否 ToolSearch / 执行 |
| **怎么区分** | 房间门禁；Trust 过了、Grant 没有 → `/ctx` 仍看不到 |

### tools/list · tools/call

| 层 | 说明 |
|----|------|
| **是什么** | 协议方法：list = 发现工具定义；call = 执行某个工具 |
| **在本文干什么** | 连接成功后模拟 list；DeferExecute 最终走到 call |
| **怎么区分** | list 不改世界；call 才真正动作 |

### resources/list · resources/read

| 层 | 说明 |
|----|------|
| **是什么** | 另一类协议面：列出/读取**材料**（文档列表、某页正文），像书架 |
| **在本文干什么** | 与工具分开：工具偏「做事」，资源偏「读资料」 |
| **怎么区分** | 不必每个连接器都发明 `list_xxx` 工具来冒充浏览 |

### 命名空间 `mcp__…`

| 层 | 说明 |
|----|------|
| **是什么** | 工具全名：`mcp__连接器名__工具名` |
| **在本文干什么** | 避免 github 与 feishu 都叫 `send` 时撞名 |
| **怎么区分** | 内置 bash/read 不带此前缀；MCP 工具必须带 |

### ToolSearch / DeferExecute

| 层 | 说明 |
|----|------|
| **是什么** | 延迟加载两步：先搜 schema，再带参数执行 |
| **在本文干什么** | 系统提示只挂名+短描述；完整 `input_schema` 用到再取 |
| **怎么区分** | 与 s16 progressive disclosure 同思路；管的是**工具定义体积** |

### TOCTOU（Time-of-check to time-of-use）

| 层 | 说明 |
|----|------|
| **是什么** | 「检查时允许、使用时已撤销」的时间差漏洞 |
| **在本文干什么** | ToolSearch 检一次，DeferExecute **再检**一次；改 grant 会清空已缓存 schema |
| **怎么区分** | ≠ 「多检一次好玩」；是权限可能中途变化 |

### Sidecar（生产）

| 层 | 说明 |
|----|------|
| **是什么** | 桌面 agent 旁路进程，常负责启停连接器子进程、把状态暴露给设置页 |
| **在本文干什么** | 对照教学：本章无真子进程，信任也不落盘 |
| **怎么区分** | 教学 REPL 的 `/trust` 只改内存 |

---

## 心智总图

```text
mcp.json 配置
    → disconnected（进程未启，工具不可见）
    → 用户 Trust
    → 启进程 + tools/list 发现
    → 与 Skill Grant ∩ network 求交集
    → 进延迟池（提示：仅 name + description）
    → ToolSearch（再检权限）→ 缓存 schema
    → DeferExecute（再检权限）→ tools/call
```

```mermaid
flowchart LR
    A["MCP Config"] --> B["Client Handshake"]
    B --> C["Tool Schema Import"]
    T["Connector Trust"] --> G{"Trust ∩ Skill Grant"}
    P["Skill Permission Grant"] --> G
    C --> G
    G -->|Allow| D["Tool Dispatch"]
    G -->|Deny| X["Permission Error"]
    D --> E["Remote Tool Result"]
```

| 阶段 | 含义 | 工具可见性 |
|------|------|-----------|
| configured | 写入 `mcp.json` | 不可见 |
| disconnected | 进程未启动 | 不可见 |
| trusted | 已信任，进程待/正启动 | 仍不可见（发现前） |
| connected | `tools/list` 完成 | 仅 Trust∩Grant 的工具进延迟池 |

协议方法速查：

| 方法 | 方向 | 用途 |
|------|------|------|
| `tools/list` | client → server | 发现可用工具 |
| `tools/call` | client → server | 调用某个工具 |
| `resources/list` | client → server | 列出可用资源 |
| `resources/read` | client → server | 读取资源内容 |

---

## 环境准备与真跑

```bash
cd learn-workbuddy-main
source .venv/bin/activate   # 若已建 venv
python s17_mcp_connectors/code.py --demo
python s17_mcp_connectors/code.py
```

离线 REPL 常用命令：`/list`、`/trust github`、`/ctx`、`q`。  
无模型 Key 也可观察连接器状态与延迟工具列表；自然语言调模型为可选加深。

**期望现象**

| 命令 | 期望 |
|------|------|
| `/list`（信任前） | github/feishu/notion 均为 disconnected，trusted=✗，tools=0 |
| `/trust github` 再 `/list` | github=`connected` 且 tools>0；另两个仍未信任 |
| `/ctx` | `<available_deferred_tools>` 仅出现已信任且 grant 允许的 `mcp__…` 名+短描述 |

### 新手坑：一启动就要 MODEL_ID

| | |
|--|--|
| **现象** | 还没看到 REPL 提示就退出 |
| **原因** | 旧逻辑在 import / 启动早期强制要 Key |
| **改法** | Key 延后到真正进模型循环；`/list` `/trust` `/ctx` 离线可跑 |

### 新手坑：Trust 了却在 /ctx 看不见工具

| | |
|--|--|
| **现象** | `/list` 显示 connected，但 `/ctx` 仍空或缺少某工具 |
| **原因** | 有效集合是 Trust ∩ Grant ∩ network；默认可能是空 grant |
| **改法** | 教学 demo 使用带白名单的 `DEMO_MCP_PERMISSIONS`；生产则改 Skill 声明并过审 |

---

## 配置形态

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "ghp_xxx" }
    },
    "feishu": {
      "command": "npx",
      "args": ["-y", "@workbuddy/mcp-feishu"],
      "env": { "FEISHU_APP_ID": "...", "FEISHU_APP_SECRET": "..." }
    }
  }
}
```

生产常见两处：用户级 `~/.workbuddy/mcp.json`、项目级 `connectors/default/mcp.json`。教学脚本用内存配置字典，不读盘。

---

## Grant：Skill 白名单不是 Trust

```python
@dataclass(frozen=True)
class MCPPermissionGrant:
    """Trust 管进程能否启动；本对象管「当前 Skill 能发现/调用哪些远程工具」。"""
    tools: frozenset[str] = frozenset()
    network: bool = False

    def __post_init__(self):
        normalized = frozenset(self.tools)
        if any(
            not isinstance(tool, str) or not tool.startswith("mcp__")
            for tool in normalized
        ):
            raise ValueError("MCP permission tools must use namespaced mcp__ names")
        object.__setattr__(self, "tools", normalized)

    def allows(self, tool_name: str) -> bool:
        return self.network and tool_name in self.tools


NO_MCP_PERMISSIONS = MCPPermissionGrant()  # 默认 fail-closed：谁都不许
```

口诀：**有效工具 = Trust ∩ Grant ∩ network**。缺一 → 不进池、搜不到、执行被拒。

改 grant 时清空已加载 schema，避免「旧许可下缓存的定义」继续用：

```python
def set_permission_grant(self, grant: MCPPermissionGrant) -> None:
    self.permission_grant = grant
    self._deferred_schemas.clear()
```

---

## 生命周期与命名空间

```python
@dataclass
class MCPConnector:
    name: str
    config: dict
    status: str = "disconnected"  # disconnected → trusted → connected
    tools: list[dict] = field(default_factory=list)
    trusted: bool = False

    def trust(self):
        self.trusted = True
        self.status = "trusted"

    def connect(self):
        if not self.trusted:
            return False
        self.tools = self._tools_list()  # 模拟 tools/list
        self.status = "connected"
        return True

    def disconnect(self):
        """健康检查：进程崩溃时应回退到此态，并清空工具。"""
        self.status = "disconnected"
        self.tools = []

    def _tools_list(self) -> list[dict]:
        raw_tools = SIMULATED_TOOLS.get(self.name, [])
        namespaced = []
        for tool in raw_tools:
            namespaced.append({
                "name": f"mcp__{self.name}__{tool['name']}",
                "description": tool["description"],
                "input_schema": tool["inputSchema"],
                "_connector": self.name,
                "_original_name": tool["name"],
            })
        return namespaced
```

`/trust name` 在教学里通常：先 `trust()` 再立刻 `connect()`（发现工具）。

---

## 延迟池：提示只要轻量目录

```python
def get_deferred_tools_list(self) -> list[dict]:
    tools = []
    for conn in self.connectors.values():
        if conn.status == "connected":
            for tool in conn.tools:
                if self.permission_grant.allows(tool["name"]):
                    tools.append({
                        "name": tool["name"],
                        "description": tool["description"],
                        # 故意不含完整 input_schema
                    })
    return tools


def build_context(self) -> str:
    lines = ["<available_deferred_tools>"]
    for tool in self.get_deferred_tools_list():
        lines.append(f"- {tool['name']}: {tool['description']}")
    if len(lines) == 1:
        lines.append("(no connectors connected — use trust_connector to activate)")
    lines.append("</available_deferred_tools>")
    return "\n".join(lines)
```

模型侧真实可调用的入口通常只有 **ToolSearch** 与 **DeferExecuteTool**，不是直接调 `mcp__github__create_pull_request`。

---

## ToolSearch → DeferExecute（双重检查）

```python
def tool_search(self, tool_name: str) -> dict | None:
    if not self.permission_grant.allows(tool_name):
        return self._permission_denial(tool_name)

    for conn in self.connectors.values():
        if conn.status != "connected":
            continue
        for tool in conn.tools:
            if tool["name"] == tool_name:
                schema = {
                    "name": tool["name"],
                    "description": tool["description"],
                    "input_schema": tool["input_schema"],
                }
                self._deferred_schemas[tool_name] = schema
                return schema
    return None


def defer_execute_tool(self, tool_name: str, params: dict) -> str:
    # 执行时再检：中间 grant 可能已撤销（防 TOCTOU）
    if not self.permission_grant.allows(tool_name):
        return json.dumps(self._permission_denial(tool_name), ensure_ascii=False)

    if tool_name not in self._deferred_schemas:
        return f"Error: Tool '{tool_name}' schema not loaded. Call ToolSearch first."

    for conn in self.connectors.values():
        for tool in conn.tools:
            if tool["name"] == tool_name:
                return conn.call_tool(tool["_original_name"], params)

    return f"Error: Tool '{tool_name}' not found in any connected connector."
```

失败路径要点：

- 无 network 或不在白名单 → `permission_denied`  
- 未先 ToolSearch → 拒绝执行  
- 连接器已 disconnect → 搜不到 / 调不到  

---

## 资源 vs 工具

| | 工具 tools | 资源 resources |
|--|-----------|----------------|
| 像什么 | 按钮：去做一件事 | 书架：去读一份材料 |
| 典型方法 | `tools/list` / `tools/call` | `resources/list` / `resources/read` |
| 治理直觉 | 改世界、副作用 | 浏览/引用材料 |

设计练习：连接器暴露文档列表时，优先走 resources，而不是再发明一个 `list_docs` 工具挤进工具选择空间。

---

## 健康检查（设计）

连接器跑在独立子进程。进程崩溃后若仍标 `connected`、工具仍留在池里，模型会继续去调并卡死/失败。

应做：

1. 状态回退到 `disconnected`  
2. 从延迟工具池移除该连接器的全部 `mcp__该名__…`  
3. 再用时：重新启动 / 再走信任与发现  

教学可用 `disconnect()` 表达这一回退。

---

## 生产对照与教学边界

| 项 | 教学本章 | 生产常见形态 |
|----|----------|--------------|
| 进程 | 内存模拟字典 | Node 等子进程 + stdio JSON-RPC |
| 信任 | `/trust` 只改内存 | 设置页 Trust → 写入 `connector_trust.json` 等 |
| 配置 | 代码内 `MCP_CONFIG` | 用户级 / 项目级 `mcp.json` |
| 生命周期管理 | `ConnectorManager` | Sidecar 启停 + RPC 给渲染进程 |
| 生态 | github / feishu / notion 模拟 | 腾讯文档、钉钉、企微、Notion… |

生产 Trust 后典型顺序：持久化 → 启子进程 → `tools/list` → 与 Skill grant 求交 → 只注册到延迟池。

---

## 连接器生态（示意）

| 连接器 | 功能 |
|--------|------|
| `tencent-docs` | 腾讯文档读写 |
| `github` | GitHub PR/Issue |
| `feishu` | 飞书消息/文档 |
| `notion` | Notion 页面 |
| `dingtalk` | 钉钉消息/审批 |
| `wecom` | 企业微信消息 |

机制相同：配置 → Trust → 发现 → Grant 交集 → 延迟调用。连接器不是越多越好——工具膨胀会伤选择质量。

---

## 代码 walkthrough（八步）

1. **配置解析** — 从 `mcpServers` 建 `MCPConnector`  
2. **信任模型** — 用户 Trust / 拒绝  
3. **工具发现** — 模拟 `tools/list`  
4. **延迟加载** — ToolSearch + DeferExecute  
5. **命名空间** — `mcp__connector__tool`  
6. **权限交集** — Trust、网络、Skill 白名单缺一不可  
7. **双重检查** — 搜索与执行都 fail-closed  
8. **状态注入** — `/ctx` 只注入允许的名+短描述  

内置模拟：`github`（PR）、`feishu`（发消息）、`notion`（搜索页）。

---

## 常见误区

1. 连接器越多越好 — 错；工具膨胀降低选择质量  
2. 未信任就暴露给模型 — 风险极高  
3. MCP 工具不走统一审计 — 治理盲区  
4. Trust 了连接器 = 每个 Skill 都能调它的全部工具 — 错；还要 Grant  

---

## 面试自问自答

### 1. Skill 和 MCP 各解决什么？

**答：** Skill 解决「怎么做」（指南进 Prompt）。MCP 解决「外接能力如何被发现与调用」（标准协议）。`tools/list` 负责发现工具定义。

### 2. 四态里工具何时可见？

**答：** 只有 `connected` 且通过 Grant 的工具进入延迟池。configured / disconnected / 仅 trusted 未发现完成时，对模型仍不可见。

### 3. Trust 与 Grant 差在哪？

**答：** Trust = 连接器进程能不能启动。Grant = 当前 Skill 白名单允不允许调哪些 `mcp__…`（通常还要 network）。有效 = 交集。

### 4. 为什么 ToolSearch 和 DeferExecute 都要检权限？

**答：** 两步之间 grant 可能被改掉。只信「刚才搜到过」会漏过已撤销权限（TOCTOU）。改 grant 还应清空 `_deferred_schemas`。

### 5. 为何要 `mcp__` 前缀？

**答：** 不同连接器可能有同名原始工具；命名空间避免冲突，也方便一眼区分 MCP 与内置工具。

### 6. 资源协议解决什么？

**答：** 把「读材料」从「执行动作」分开，客户端可统一做浏览/引用，而不强迫每个服务都做一个 list 类工具。

### 7. 进程崩溃后该怎样？

**答：** 状态回 `disconnected`，从工具池移除该连接器工具；需要时再启再发现。

### 8. 教学与生产信任差在哪？

**答：** 教学内存、不落盘、无真子进程。生产 Trust 持久化，Sidecar 管真进程与设置 UI。

---

## 练习方向（设计级）

1. **新模拟连接器**（如 `dingtalk` + `send_work_message`）：观察 `mcp__dingtalk__…` 如何避免与其它连接器撞名  
2. **resources/list + resources/read**：暴露文档列表/正文，而不是只堆工具  
3. **健康检查**：崩溃 → `disconnected` + 清池；可再设计重连策略  

---

## 边界与下一课

- 不展开：真实 MCP server 子进程与完整 JSON-RPC 调试  
- 不展开：Electron 设置 UI / Sidecar RPC 实现细节  
- 自然语言调模型为可选；离线以 `/list` `/trust` `/ctx` 为硬观察面  
- pytest 权限用例知即可，本章重点在生命周期与两道门  

**下一课 s18 Experts System**：工具是「点操作」；专家包是「整包领域脑子」——让 agent 整体按架构师/研究员等方式思考。

---

## 相对教案覆盖自检

| README 小节 | 笔记落点 |
|-------------|----------|
| 问题 / Skill≠能力 / 硬编码难扩展 | 开篇 + 名词 MCP |
| 两道门 Trust + Skill | Grant 节 + 总图 |
| 生命周期四态 + 可见性表 | 心智总图表 |
| tools/list·call / resources | 协议表 + 资源节 |
| mcp.json 配置 | 配置形态 |
| walkthrough 8 点 | 专节 |
| 生产 Sidecar / 双路径 mcp.json / 落盘 Trust | 生产对照 |
| 延迟加载 + `/ctx` | 延迟池 + 真跑 |
| 生态表 | 生态示意 |
| 常见误区四条 | 误区节 |
| 练习 #1–#3 | 练习方向 |
| 串 s18 | 边界与下一课 |
| 教学无真进程/无落盘 | 生产对照表 |

---

## 你应该能回答

1. Skill 与 MCP 各解决什么？`tools/list` 干什么？  
2. 四态含义？只 Trust、无 grant 时 `/ctx` 有没有工具？  
3. Trust / Grant 公式？为何两步执行前都要再检？  
4. `mcp__` 命名解决什么？资源与工具差在哪？  
5. 进程崩溃后状态和工具池怎么处理？  
6. 教学与生产在信任落盘上有何不同？  
7. 连接器「越多越好」为什么错？  
