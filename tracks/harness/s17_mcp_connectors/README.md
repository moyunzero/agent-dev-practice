# s17 — MCP Connectors

> **状态**：`available`  
> **长文**：[MCP Connectors：外接工具走标准协议，两道门才进工具池](../../../notes/learn-workbuddy/s17-mcp-connectors.md)  
> **上游教案**：[learn-workbuddy s17](https://github.com/adongwanai/learn-workbuddy/tree/main/s17_mcp_connectors)

![MCP 连接器生态](./images/mcp-connectors.svg)

## 今日目标

外接工具走标准协议：`tools/list` / `tools/call`；连接器生命周期四态；Trust（进程）≠ Grant（Skill 白名单）；命名空间 `mcp__…`；ToolSearch → DeferExecute 双重检查；教学模拟 vs 生产 Sidecar / 落盘信任。

## 代码架构图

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
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 `/list` `/trust` `/ctx`） |
| `images/mcp-connectors.svg` | 连接器生态示意 |

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s17_mcp_connectors/code.py --demo` | 章序：config / trust / namespace / skill-scoped permissions |
| 2 | `python s17_mcp_connectors/code.py` → `/list` | 三连接器 disconnected，tools=0 |
| 3 | `/trust github` → `/list` | github=connected；另两个仍未信任 |
| 4 | `/ctx` | `<available_deferred_tools>` 仅 Trust∩Grant 的 `mcp__…` 名+短描述 |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s17_mcp_connectors/code.py --demo
python s17_mcp_connectors/code.py
# 交互：/list · /trust github · /list · /ctx · q
```

## 验收标准

- `--demo` 退出码 0（Mock，无需 Key）
- 能说出：Skill≠新能力；有效工具 = Trust ∩ Grant ∩ network
- 能说明：四态可见性；ToolSearch/DeferExecute 为何双重检查；资源 vs 工具
