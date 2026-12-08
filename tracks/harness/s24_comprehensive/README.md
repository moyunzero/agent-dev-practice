# s24 — Comprehensive

> **状态**：`available`  
> **长文**：[Comprehensive：机制很多，循环一个；契约只有一份](../../../notes/learn-workbuddy/s24-comprehensive.md)  
> **上游教案**：[learn-workbuddy s24](https://github.com/adongwanai/learn-workbuddy/tree/main/s24_comprehensive)

![24 课全景](./images/comprehensive-overview.svg)

## 今日目标

`Agent = 模型 × Harness`：24 课收束到同一个 `while True`；7 大机制分组与 Electron 多进程落点；block-driven 循环（看 `content` 的 `tool_use`，`stop_reason` 仅诊断）；跨章复用 S12 → S15 → S14（不另造简化压缩）；压缩不变量与硬上限失败关闭；fresh adapter 重启回放；`ASK` 不漂移；重试幂等 vs append-only 尝试证据。

## 代码架构图

```mermaid
flowchart LR
    Q["Query"]
    Q --> R1["S12 RecallEngine"]
    R1 --> R3["S15 select_memory_context"]
    R3 --> H1["PromptAssembler"]
    R3 --> R5["S14 durable proof"]
    R5 --> H1
    H1 --> H2["Tool registry + permission"]
    H2 --> H3["Transcript + memory"]
    H3 --> H4["Fresh adapters replay"]
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 收官集成脚本（`--demo` 章序；`--walkthrough` 离线 RAG-memory 重启契约；REPL：`/status` `/audit` `/memory` `/compact` `/expert` `/skills`） |
| `images/comprehensive-overview.svg` | 24 课全景（`comprehensive-overview-en.svg` 为英文版） |

依赖同目录下的 `s12_cloud_memory` / `s14_context_compact` / `s15_prompt_assembly` 与 `mini_workbuddy`（综合章加载前章公开契约，不复制算法）。教学状态默认写在 `~/.learn_workbuddy/`（`WORKBUDDY_HOME` 可覆盖）。

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s24_comprehensive/code.py --demo` | 继承 s23；新增 integrated mini harness / restart contract / idempotent reuse |
| 2 | `python s24_comprehensive/code.py --walkthrough` | `tool_use` 驱动循环；`recall: 2, selected: 1, rejected: 1, proof: 1`；`retry: memory_records=reused` |
| 3 | `python s24_comprehensive/code.py` → `/status` `/skills` `/expert SoftwareCompany` `/compact` `/audit` | 无 Key 可进 REPL；空会话 `/compact` 多为 `0 → 0 tokens; layers=none`；链 ✓ |
| 4 | （可选）有 Key 后自然语言对话 | 写文件工具仍为 `ASK`，须明确同意 |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s24_comprehensive/code.py --demo
python s24_comprehensive/code.py --walkthrough
python s24_comprehensive/code.py
# 交互：/status · /audit · /memory · /compact · /expert <name> · /skills · q
```

上游契约测试（若你在完整上游树）：`python -m pytest -q tests/test_comprehensive_contracts.py`

## 验收标准

- `--demo` 与 `--walkthrough` 退出码 0（离线，无需 Key）
- 能说出：循环属于 agent、机制属于 harness；为何看 `tool_use` 块不看口头 `stop_reason`
- 能说明：S12/S15/S14 分工；为何不能在综合章自造简化压缩器；对抗摘要改不了 durable winner
- 能指出：为何重启要用 fresh adapter；为何重试远端仍是 2 条却还要新 session/manifest；`write_file` 仍是 `ASK`
