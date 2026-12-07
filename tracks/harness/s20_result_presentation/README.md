# s20 — Result Presentation

> **状态**：`available`  
> **长文**：[Result Presentation：做完要交付，唯一入口是 present_files](../../../notes/learn-workbuddy/s20-result-presentation.md)  
> **上游教案**：[learn-workbuddy s20](https://github.com/adongwanai/learn-workbuddy/tree/main/s20_result_presentation)

![结果交付系统](./images/result-presentation.svg)

## 今日目标

完成＝用户看见交付物；`present_files` 唯一入口；首项自动打开；顺序=优先级；只 present 新生成交付物；补充文字；≠ Visualizer；localhost 可达性与 `cwd`。

## 代码架构图

```mermaid
flowchart LR
    A["Completed Work"] --> B["Artifact Manifest"]
    B --> C["Presentation Formatter"]
    C --> D["Delivery Message"]
    D --> E["User Hand-off"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 `/demo-present` `/history` `/dir`） |
| `images/result-presentation.svg` | 交付系统示意 |

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s20_result_presentation/code.py --demo` | 章序：present_files / cards / prioritization |
| 2 | `python s20_result_presentation/code.py` → `/demo-present` | 首项 HTML ★ + Auto-opening |
| 3 | `/history` | 交付历史 |
| 4 | `/dir` | `.deliverables/` |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s20_result_presentation/code.py --demo
python s20_result_presentation/code.py
# 交互：/demo-present · /history · /dir · q
```

## 验收标准

- `--demo` 退出码 0（Mock，无需 Key）
- 能说出：完成＝交付；`present_files` 唯一入口；首项自动打开
- 能说明：只交新成果；≠ Visualizer；localhost 不可达要明示
