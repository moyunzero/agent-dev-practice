# s16 — Skills System

> **状态**：`available`  
> **长文**：[Skills System：技能先列目录，用到时再展开](../../../notes/learn-workbuddy/s16-skills-system.md)  
> **上游教案**：[learn-workbuddy s16](https://github.com/adongwanai/learn-workbuddy/tree/main/s16_skills_system)

![Skills 按需加载](./images/skills-system.svg)

## 今日目标

技能先列目录，用到时再展开：SKILL.md frontmatter 索引；按需加载正文；permissions 是请求不是授权（Harness ∩ Skill）；创建经 P0/P1/P2 审计与待审批；工具 deferLoading 同思路；教学版内存 SEED，生产三级目录。

## 代码架构图

```mermaid
flowchart LR
    A["Skill Directory"] --> B["Skill Search"]
    B --> C["Skill Loader"]
    C --> P["Permission Manifest"]
    C --> D["Prompt Merge"]
    P --> G{"Policy Gate"}
    H["Harness Permission Ceiling"] --> G
    D --> E["Agent Tool Call"] --> G
    G -->|Allow| X["Tool Dispatch"]
    G -->|Deny| Y["Permission Error"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

## 文件说明

| 文件 | 作用 |
|------|------|
| `code.py` | 本章可跑脚本（`--demo` 章序；离线 `skills` / 触发匹配 / `/skill-gate-demo`） |
| `images/skills-system.svg` | 按需加载示意 |

## 推荐顺序

| 步骤 | 命令 | 你会看到什么 |
|:----:|------|-------------|
| 0 | `source .venv/bin/activate`（在 `tracks/harness`） | 依赖就绪 |
| 1 | `python s16_skills_system/code.py --demo` | 章序：discovery / frontmatter / on-demand / permissions |
| 2 | `python s16_skills_system/code.py` → `skills` | 三技能「仅索引」 |
| 3 | 输入 `帮我提交代码` → 再 `skills` | match → load；`git-commit` 已加载 |
| 4 | `/skill-gate-demo` | P1 先 match None → approve 后命中；P2 直入；P0 不进 pending |

## 验收命令

```bash
cd tracks/harness
source .venv/bin/activate
python s16_skills_system/code.py --demo
python s16_skills_system/code.py
# 交互：skills · 帮我提交代码 · skills · /skill-gate-demo · q
```

## 验收标准

- `--demo` 退出码 0（Mock，无需 Key）
- 能说出：索引≠全文；请求权限≠授权（Harness ∩ Skill）
- 能说明：P0/P1/P2；approve 前 match 为 None；deferLoading 与 Skills 同思路
