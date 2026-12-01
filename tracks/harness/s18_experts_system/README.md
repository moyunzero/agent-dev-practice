# s18 — Experts System

> **状态**：`available`  
> **长文**：[Experts System：领域专家整包加载，叠加专长不盖身份证](../../../notes/learn-workbuddy/s18-experts-system.md)  
> **上游教案**：[learn-workbuddy s18](https://github.com/adongwanai/learn-workbuddy/tree/main/s18_experts_system)

![专家系统](./images/experts-system.svg)

## 今日目标

领域专家整包加载：Skill 加点、Expert 换面；专家包含 system_prompt / guidelines / preferred_tools / skills；会话级激活；`<expert_specialization>` 叠在 BASE 之后；切换重建提示；不绕过 Harness 权限。

## 代码架构图

```mermaid
flowchart LR
    A["Task Domain"] --> B["Expert Selector"]
    B --> C["Expert Bundle"]
    C --> D["Prompt Assembly"]
    D --> E["Specialized Answer"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 `/list` `/use` `/status` `/prompt` `/off`） |
| `images/experts-system.svg` | 专家包示意 |

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s18_experts_system/code.py --demo` | 章序：packages / injection / session state |
| 2 | `python s18_experts_system/code.py` → `/list` | 三专家，无 Active |
| 3 | `/use SoftwareCompany` → `/status` → `/prompt` | 激活；BASE + `<expert_specialization>` |
| 4 | `/use TrendResearcher` → `/off` | 切换后专长变；关闭回 base |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s18_experts_system/code.py --demo
python s18_experts_system/code.py
# 交互：/list · /use SoftwareCompany · /status · /prompt · /use TrendResearcher · /off · q
```

## 验收标准

- `--demo` 退出码 0（Mock，无需 Key）
- 能说出：Skill 加点 vs Expert 换面；专长叠在 BASE 后
- 能说明：通常一次一个专家；专家不绕过 Harness 权限
