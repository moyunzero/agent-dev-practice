# s19 — Visualizer

> **状态**：`available`  
> **长文**：[Visualizer：对话里注入可渲染的 SVG/HTML，不是生一张位图](../../../notes/learn-workbuddy/s19-visualizer.md)  
> **上游教案**：[learn-workbuddy s19](https://github.com/adongwanai/learn-workbuddy/tree/main/s19_visualizer)

![可视化引擎](./images/visualizer.svg)

## 今日目标

Visualizer ≠ ImageGen：产出可编辑 SVG/HTML widget；两步协议 `read_me` → `show_widget`；`viewBox` 以 `0 0 680` 开头；HTML 只许片段；五模块 + light/dark；多 widget 叙事；教学落盘预览 ≠ 生产内联。

## 代码架构图

```mermaid
flowchart LR
    A["Raw Result"] --> B["Artifact Classifier"]
    B --> C["Chart/HTML Builder"]
    C --> D["Preview Event"]
    D --> E["Visual Output"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 `/modules` `/theme` `/demo-svg` `/widgets`） |
| `images/visualizer.svg` | 可视化引擎示意 |

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s19_visualizer/code.py --demo` | 章序：visualizer / SVG·HTML / theme |
| 2 | `python s19_visualizer/code.py` → `/modules` | 五模块列表 |
| 3 | `/theme dark` → `/demo-svg` | 换色；loading → Widget rendered；Saved `.widgets/...` |
| 4 | `/widgets` | 已渲染列表 |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s19_visualizer/code.py --demo
python s19_visualizer/code.py
# 交互：/modules · /theme dark · /demo-svg · /widgets · q
```

## 验收标准

- `--demo` 退出码 0（Mock，无需 Key）
- 能说出：Visualizer ≠ ImageGen；必须先 `read_me`
- 能说明：`viewBox` 以 `0 0 680` 开头；HTML 禁整页标签；多 widget 叙事；无数据勿硬画
