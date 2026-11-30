# Skills System：技能先列目录，用到时再展开

> *操作指南不能一开场就全塞进系统提示。Harness 先挂一本目录，匹配到再用全文；权限是请求，授权在交集。*
>
> **Harness 层**：扩展生态第一层 — Skills →（下一课）MCP → Experts。

s15 解决「召回之后如何选进 Prompt」。本章解决另一类膨胀：**不同任务的操作指南**（commit 规范、review 清单、部署检查）。若全部常驻系统提示，token 会爆。

> 配图：`images/s16-skills-system.svg`

## 你将会得到什么

1. progressive disclosure：索引先列、全文按需  
2. SKILL.md = frontmatter + 正文；Skill ≠ 工具本身  
3. 教学版从 `SEED_SKILLS` 建索引（不扫盘）；生产三级目录  
4. 有效权限 = Harness ∩ Skill；声明 ≠ 授权  
5. SkillCreate → P0 拒 / P1 待批 / P2 直入；approve 仅用户终端  
6. deferLoading 与 Skills 同思路；scripts/refs 不自动注入  
7. 误区、练习方向；串 s17 MCP  

---

## 零基础名词表

### Progressive disclosure（渐进披露）

| 层 | 说明 |
|----|------|
| **是什么** | 先给目录（轻），用到再展开全文（重） |
| **在本文干什么** | Skills 与工具 deferLoading 共用的控 token 原则 |
| **怎么区分** | ≠ 「永远不给全文」；匹配/需要后必须能展开 |

### SKILL.md / frontmatter

| 层 | 说明 |
|----|------|
| **是什么** | 技能文件：YAML 头（title/summary/read_when/permissions…）+ Markdown 正文 |
| **在本文干什么** | 启动只解析头建索引；命中后再把正文注入 Prompt |
| **怎么区分** | frontmatter ≠ 全文；索引行只有 title+summary |

### Skill（技能）vs 工具

| 层 | 说明 |
|----|------|
| **是什么** | Skill = 操作指南（怎么做）；工具 = bash/read 等可执行能力 |
| **在本文干什么** | 加载 Skill 教模型流程；真正动手仍走工具 + 权限门 |
| **怎么区分** | 有 Skill 不等于有权调任意工具 |

### permissions（权限声明）

| 层 | 说明 |
|----|------|
| **是什么** | Skill 请求的能力清单：tools / network / paths |
| **在本文干什么** | 解析白名单；运行时 `authorize_skill_tool` 再拦一层 |
| **怎么区分** | **请求 ≠ 授权**；有效权 = Harness ∩ Skill |

### P0 / P1 / P2（创建审计档）

| 层 | 说明 |
|----|------|
| **是什么** | 写入前安全分级：拒 / 待人批 / 直入索引 |
| **在本文干什么** | `create_skill` → `audit_skill`；P1 进 `pending_skills` |
| **怎么区分** | 字符串扫描只是第一层；拦不住远程引导等隐蔽攻击 |

### deferLoading

| 层 | 说明 |
|----|------|
| **是什么** | 工具 schema 延迟加载：ToolSearch → DeferExecute |
| **在本文干什么** | 与 Skills「目录/全文」对照理解 |
| **怎么区分** | 管的是**工具定义**体积，不是 SKILL.md 正文 |

### 三级 Skills 存储（生产）

| 层 | 说明 |
|----|------|
| **是什么** | 项目级 / 用户级 / 内置级 |
| **在本文干什么** | 优先级：项目 > 用户 > 内置；教学 REPL 不读盘 |
| **怎么区分** | ≠ 本章内存 `SEED_SKILLS` |

---

## 心智总图

```text
启动: SEED/扫盘 → 只建索引(frontmatter) → Prompt 里只有目录行
用户输入 → match(read_when) → load 全文 → s15 式重组装
工具调用 → authorize(Skill ∩ Harness) → 放行或 Permission denied

创建: SkillCreate → audit
  P0 拒绝 | P1 pending(match不到) → 用户 approve/reject | P2 入索引
```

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
```

| 阶段 | 做什么 | 加载量 |
|------|--------|--------|
| 索引 | frontmatter → 目录 | ~50 token/技能 |
| 匹配 | 用户话 vs `read_when` | 0 token |
| 加载 | 全文进上下文 | 数百～数千 token |

---

## 环境准备与真跑

```bash
cd learn-workbuddy-main
source .venv/bin/activate
python s16_skills_system/code.py --demo   # 章序：discovery / frontmatter / on-demand / permissions
python s16_skills_system/code.py          # 离线 REPL：skills / 触发词 /skill-gate-demo
```

交互命令：`skills`、`load X`、`/skill-gate-demo`、`approve X` / `reject X`、`q`。  
无 `MODEL_ID` 时仍可观察匹配与闸门；只有进模型对话才需要 Key。

**期望现象（摘录）**

- `skills`：三技能皆「仅索引」  
- `帮我提交代码` → 匹配 `git-commit` → 再 `skills` 见「已加载」  
- `/skill-gate-demo`：P1 先 `match → None`，approve 后命中；P2 直入；P0 不进 pending  

### 新手坑：一启动就报 MODEL_ID

| | |
|--|--|
| **现象** | 还没看到 `s16 >>` 就退出 |
| **原因** | 旧逻辑在 import 时强制要 Key |
| **改法** | 离线命令不依赖模型；Key 延后到真正 `agent_loop` |

---

## SKILL.md 与索引结构

```markdown
---
title: git-commit
summary: 规范的 git 提交流程
read_when:
  - 提交代码
  - commit
agent_created: false
permissions:
  tools: [bash]
  network: false
  paths:
    read: ["**"]
    write: []
---

# Git Commit 技能
## 步骤
1. 运行 git status …
```

核心类型（教学精简）：

```python
@dataclass
class Skill:
    title: str
    summary: str
    read_when: list[str]
    path: str
    content: str = ""           # 全文，按需才算「进上下文」
    loaded: bool = False
    agent_created: bool = False
    permissions: SkillPermissions = field(default_factory=SkillPermissions)

    def index_line(self) -> str:
        return f"- **{self.title}**: {self.summary}"

    def full_block(self) -> str:
        return f"## 技能: {self.title}\n{self.content}"
```

教学版建索引（生产改为扫盘）：

```python
def build_skill_index() -> list[Skill]:
    skills = []
    for name, content in SEED_SKILLS.items():
        fm, body = parse_frontmatter(content)
        skills.append(Skill(
            title=fm.get("title", name),
            summary=fm.get("summary", ""),
            read_when=fm.get("read_when", []),
            path=f"(memory)/{name}/SKILL.md",
            content=body,
            loaded=False,
            permissions=parse_skill_permissions(fm.get("permissions")),
        ))
    return skills
```

**教学边界**：`create_skill` / `approve` 只改内存；进程退出即消失。生产才读 `~/.workbuddy/skills` 与项目目录。

---

## 匹配 → 加载 → 重组装

```python
def match_skill(user_input: str) -> str | None:
    input_lower = user_input.lower()
    for skill in skill_index:          # 只扫已入索引的技能
        for trigger in skill.read_when:
            if trigger.lower() in input_lower:
                return skill.title
    return None


def load_skill(title: str) -> str:
    for skill in skill_index:
        if skill.title == title:
            if skill.loaded:
                return f"技能 '{title}' 已在上下文中。"
            skill.loaded = True
            loaded_skills.append(skill)
            return f"技能 '{title}' 已加载。内容:\n{skill.content}"
    return f"未找到技能 '{title}'。"


def build_system_prompt() -> str:
    base = "...可用技能目录...\n" + "\n".join(s.index_line() for s in skill_index)
    if loaded_skills:
        base += "\n\n---\n\n" + "\n\n".join(s.full_block() for s in loaded_skills)
    return base
```

模型也可调 `Skill` 工具按名字主动加载——和自动 match 是两条入口，目标都是「用到再展开」。

---

## 权限：请求不是授权

```python
def authorize_skill_tool(
    skill: "Skill", tool_name: str, tool_input: dict, *, workdir: Path | None = None
) -> tuple[bool, str]:
    if tool_name not in skill.permissions.tools:
        return False, f"skill '{skill.title}' did not declare tool '{tool_name}'"
    # bash + 网络命令模式 → 需要 network: true
    # read_file / write_file 的 path → 对照 paths.read / paths.write
    return True, "allowed by skill manifest; harness policy still applies"
```

解析 fail-closed：只认 `tools` / `network` / `paths`；绝对路径与 `..` 直接 `SkillPermissionError`。

| 输入路径 | 结果 |
|----------|------|
| `src/**` | 通过 |
| `/tmp/a` | 拒（绝对路径） |
| `../../etc` | 拒（越界） |

`paths` 只管带结构化 `path` 的工具；`bash` 仍靠沙盒/出口控制，不能靠字符串路径白名单当真隔离。

已加载技能对工具取**并集且只收窄**：没有技能时走基础 Harness；有技能时至少要有一个 manifest 声明该工具。要用 `SkillCreate`，也必须在 manifest 里声明。

---

## 创建闸：P0 / P1 / P2

```python
def create_skill(...):
    level, report = audit_skill(skill_md, requested_permissions=requested)
    if level == "P0":
        return f"拒绝创建技能 '{title}': {report}"
    if level == "P1":
        pending_skills[title] = PendingSkill(...)
        return f"技能 '{title}' 待用户审批: {report}"
    _index_created_skill(skill_md, requested_permissions)
    return f"技能 '{title}' 已创建。"
```

升 P1 的常见原因：正文含 `curl `/`wget `；或 `permission_diff` 扩权；或声明 `network` / 写路径。

- `approve` / `reject`：**仅用户终端**；工具 schema **没有**审批字段  
- P1 在 pending 时 **不在** `skill_index` → `match_skill` 为 `None`  
- 模式匹配拦不住：隐藏覆盖、伪装转移、远程引导  

自动沉淀：任务后模型可 `SkillCreate` **提议**保存；仍走同一审计。

离线演示：`/skill-gate-demo`（结束后恢复索引）。

---

## deferLoading 与三级存储

**工具 schema 也会爆 token。** 与 Skills 同思路：

1. **ToolSearch** — 名 + 短描述（目录）  
2. **DeferExecute** — 加载完整 input_schema 再执行  

生产三级（教学不扫盘）：

```text
项目级  {workspace}/.workbuddy/skills/   ← 最高优先
用户级  ~/.workbuddy/skills/
内置级  随应用分发
```

完整技能目录还可含 `scripts/`、`references/`、`assets/`——加载时只注入 **SKILL.md**；其余按需读取，不自动塞进 Prompt。

---

## 常见误区

1. 全文全塞 Prompt → 浪费上下文  
2. Skill 写成泛泛建议 → `read_when` 糊、匹配差  
3. scripts/refs 无边界 → 难复用  
4. **Connector 信任或 Skill 声明当成授权** → 都不能突破 Harness 天花板  

---

## 面试自问自答

### 1. 为什么 Skills 要「先目录后全文」？

**答：** 操作指南按任务变化；全塞系统提示会把 token 预算吃光。目录只占每技能约几十 token；命中后再付全文成本。和图书馆「先查目录再翻书」同一画面。

### 2. 教学版索引从哪来？和生产有何不同？

**答：** 教学从内存 `SEED_SKILLS` 解析 frontmatter；创建/审批也只改内存。生产扫描用户级与项目级磁盘目录，项目级优先。

### 3. permissions 为什么不是授权？

**答：** 字段是 Skill 的能力**请求**。放行条件是 Harness ∩ Skill；任一侧拒绝都不行。`authorize_skill_tool` 通过后仍写明 harness policy still applies。这与 P1 的人工 `approve`（安装闸）是两件事。

### 4. P1 在 approve 前为什么 match 不到？

**答：** P1 进 `pending_skills`，尚未写入 `skill_index`。`match_skill` 只遍历索引，故返回 `None`。approve 入索引后才能命中；P0 连 pending 都不进。

### 5. deferLoading 和 Skills 共同点？

**答：** 都是 progressive disclosure——先轻量目录（ToolSearch / frontmatter 索引），用到再展开重物（完整 schema / SKILL 正文）。

### 6. 同名技能多级并存用谁？

**答：** 项目 > 用户 > 内置。更具体的团队约定覆盖通用指南。

### 7. 为何模式匹配不够？

**答：** 教学 P0/P1 靠字符串。隐蔽攻击（隐藏覆盖、伪装转移、远程引导）静态扫不到，还需声明式权限、沙盒与出口管控。

### 8. SkillCreate 模型能自己批准吗？

**答：** 不能。schema 无审批字段；只有用户终端 `approve`/`reject`。且加载技能后调用 SkillCreate 须在 manifest 声明，权限只收窄不放宽。

---

## 练习方向（设计级）

1. **更智能 match**：同义词表 + 扩展 `read_when`；关键词可解释，语义覆盖面大但贵且可能误匹配  
2. **`list_skills` 工具**：返回 title+summary（目录）；用户意图含糊时模型可主动列技能再选  
3. **`depends_on`**：加载时连带依赖——像 npm 声明依赖；不同在于装的是 Prompt 指南，还要过权限与 token 预算  

---

## 边界与下一课

- 不展开：完整磁盘扫描加载器、市场安装 UI 持久化  
- bash 沙盒/出口控制归 s04/s23；本章强调权限天花板  
- 教学粗匹配 ≠ 生产语义检索  

**下一课 s17 MCP Connectors**：标准协议、信任模型、工具池组装。Skills 是扩展生态第一层；MCP 是下一层。

---

## 你应该能回答

1. 索引与全文各何时进上下文？教学版索引从哪来？  
2. Skill 和工具差在哪？  
3. 有效权限公式是什么？绝对路径会怎样？  
4. P0/P1/P2 各发生什么？approve 前 match 为何是 None？  
5. deferLoading 两步叫什么？与 Skills 如何对照？  
6. 三级存储优先级？scripts 会不会自动进 Prompt？  
7. 声明为什么不能当成授权？  
