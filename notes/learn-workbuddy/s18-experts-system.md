# Experts System：领域专家整包加载，叠加专长不盖身份证

> *Skills 加的是能力（点），Experts 改的是人格（面）。选中一个专家，整段会话的默认想法、准则和打包技能一起挂上——但仍叠在核心身份之上，且过不了 Harness 权限天花板。*
>
> **Harness 层**：扩展生态第三层 — Skills → MCP → **Experts**。

s16/s17 都是「增量」：多一份操作指南，或多接一个外接工具。本章解决另一类需求：让 agent **整段会话**按架构师 / 设计师 / 研究员等方式工作——不是再塞一个工具，而是换一整包领域认知。

> 配图：`images/s18-experts-system.svg`

## 你将会得到什么

1. Skill（点）vs Expert（面）：何时该用专家包  
2. 专家包字段：system_prompt / guidelines / preferred_tools / skills  
3. Skills vs Experts 七维对照  
4. 加载与会话激活：`/list` `/use` `/status`；教学内存 vs 生产缓存  
5. `<expert_specialization>` 叠在 BASE 之后，不覆盖核心身份  
6. 切换重建提示；工具边界；不绕过权限  
7. 生产对照（专家中心 / expert-manager / 市场）；误区与练习；串 s19  

---

## 零基础名词表

### Expert（专家包）

| 层 | 说明 |
|----|------|
| **是什么** | 一整包领域工作方式：人格提示 + 行为准则 + 工具偏好 + 打包技能 |
| **在本文干什么** | 会话级激活后，改变 agent 默认怎么想、怎么答 |
| **怎么区分** | ≠ Skill。Skill 加点能力；Expert 换整片面 |

### Skill（对照）

| 层 | 说明 |
|----|------|
| **是什么** | 单个操作指南（怎么做某件事） |
| **在本文干什么** | 可被专家包 `skills` 字段打包引用 |
| **怎么区分** | 可同时多个；通常不改整段会话人格 |

### ExpertPackage

| 层 | 说明 |
|----|------|
| **是什么** | 专家包的数据结构（id、name、category、system_prompt…） |
| **在本文干什么** | 教学用三个内置包；生产从缓存/市场加载 |
| **怎么区分** | 只有改称呼、没有 guidelines/tools/skills → 假专家 |

### guidelines（行为准则）

| 层 | 说明 |
|----|------|
| **是什么** | 短规则列表：这行当做事的习惯与红线 |
| **在本文干什么** | 注入到 `<behavior_guidelines>`，约束回答风格 |
| **怎么区分** | ≠ system_prompt 长文人格；准则更短、可逐条检查 |

### preferred_tools / bundled skills

| 层 | 说明 |
|----|------|
| **是什么** | 工具偏好名列表；打包的技能名列表 |
| **在本文干什么** | 声明这行当爱用什么、自带哪些指南 |
| **怎么区分** | 教学版工具池仍简化；生产应真正影响工具/风险边界 |

### `<expert_specialization>`

| 层 | 说明 |
|----|------|
| **是什么** | 系统提示里包裹专家专长的 XML 风格标签块 |
| **在本文干什么** | `/prompt` 可见；叠在 BASE 之后 |
| **怎么区分** | 叠加 ≠ 替换身份证（BASE 仍在） |

### session_expert_id

| 层 | 说明 |
|----|------|
| **是什么** | 当前会话激活了哪个专家的记录 |
| **在本文干什么** | `/use` 写入；`/off` 清空；生产可落在 sessions 表 |
| **怎么区分** | 教学只在内存；进程退出即无 |

### expert-manager / 专家市场

| 层 | 说明 |
|----|------|
| **是什么** | 生产里管理专家包生命周期的技能；浏览安装专家的来源 |
| **在本文干什么** | 对照教学：创建/编辑/合规/质检；内置/第三方/本地导入 |
| **怎么区分** | 本章 REPL 只有 `/use`，不做完整市场 UI |

---

## 心智总图

```text
缓存/市场中的专家包
    → /use <ID> 激活（会话记下 expert_id）
    → build_system_prompt：
         BASE_SYSTEM
         + <expert_specialization>
             system_prompt
             guidelines
             bundled_skills
    → 整段会话按该专家工作（Harness 权限仍在）
    → /use 另一 ID：切换并重建提示
    → /off：卸掉专长，只留 BASE
```

```mermaid
flowchart LR
    A["Task Domain"] --> B["Expert Selector"]
    B --> C["Expert Bundle"]
    C --> D["Prompt Assembly"]
    D --> E["Specialized Answer"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

| 维度 | Skills (s16) | Experts (s18) |
|------|-------------|---------------|
| 粒度 | 单个能力 | 整个领域 |
| 加载方式 | 按需触发 | 会话级激活 |
| 影响范围 | 单次调用说明 | 整段会话人格 |
| 系统提示 | 追加技能说明 | 增强/特化核心提示 |
| 工具配置 | 一般不改池 | 可声明偏好/禁用（生产更明显） |
| 持久化 | 临时加载 | session 元数据记录 |
| 数量 | 可同时多个 | **通常一次一个** |

口诀：**Skill 加点；Expert 换面。叠加专长，不盖身份证。**

---

## 环境准备与真跑

```bash
cd learn-workbuddy-main
source .venv/bin/activate
python s18_experts_system/code.py --demo
python s18_experts_system/code.py
```

交互：`/list` · `/use SoftwareCompany` · `/status` · `/prompt` · `/use TrendResearcher` · `/off` · `q`  
无 Key 也可观察激活与提示注入；自然语言调模型为可选加深。

**期望现象**

| 命令 | 期望 |
|------|------|
| `--demo` | 章序含 expert packages / prompt injection / session-level state |
| `/list` | 三个专家，初始无 Active |
| `/use SoftwareCompany` → `/status` | Active=软件公司专家；guidelines/skills 有数 |
| `/prompt` | BASE 仍在 + `<expert_specialization>` |
| `/use TrendResearcher` → `/off` | 专长切换；关闭后 base persona |

### 新手坑：一启动就要 MODEL_ID

| | |
|--|--|
| **现象** | 还没看到 `s18 >>` 就退出 |
| **原因** | 旧逻辑在 import 时强制要 Key |
| **改法** | Key 延后到真正 `agent.run`；斜杠命令离线可跑 |

### 新手坑：以为换专家就等于放开所有工具

| | |
|--|--|
| **现象** | 以为挂上专家就能随便调敏感能力 |
| **原因** | 把「人格」当成「授权」 |
| **改法** | Expert 只叠专长；Harness 权限天花板仍最高 |

---

## 专家包结构

```python
@dataclass
class ExpertPackage:
    """领域专家包：不是加一个能力，而是重塑整段会话的人格。"""
    expert_id: str
    name: str
    category: str
    description: str
    system_prompt: str           # 专门人格
    guidelines: list[str]        # 行为准则
    preferred_tools: list[str]   # 工具偏好
    skills: list[str]            # 打包技能名
    icon: str = "📋"
```

真专家至少要有：**人格提示 + 行为准则 + 工具/技能**。只改称呼不够。

教学内置三包：`SoftwareCompany`（架构）、`UiDesigner`（设计）、`TrendResearcher`（研究）。

---

## 加载、激活与会话

```python
class ExpertManager:
    def __init__(self):
        self.cache: dict[str, dict] = {}       # 模拟 metadata.json
        self.active_expert: ExpertPackage | None = None
        self.session_expert_id: str | None = None
        for eid, pkg in EXPERT_PACKAGES.items():
            self.cache[eid] = pkg.to_dict()

    def activate(self, expert_id: str) -> bool:
        expert = self.get_expert(expert_id)
        if not expert:
            return False
        self.active_expert = expert
        self.session_expert_id = expert_id
        return True

    def deactivate(self):
        self.active_expert = None
        self.session_expert_id = None
```

| | 教学 | 生产 |
|--|------|------|
| 缓存 | 内存 dict | `~/.workbuddy/app/cache/experts/metadata.json` |
| 会话 | 进程内字段 | sessions 表 `expert_id`，重开可恢复 |

---

## 系统提示注入

```python
def build_system_prompt(self) -> str:
    if not self.active_expert:
        return BASE_SYSTEM

    expert = self.active_expert
    guidelines_text = "\n".join(f"  - {g}" for g in expert.guidelines)

    return f"""{BASE_SYSTEM}

<expert_specialization>
You are now operating as: {expert.name} ({expert.expert_id})

{expert.system_prompt}

<behavior_guidelines>
{guidelines_text}
</behavior_guidelines>

<bundled_skills>
{', '.join(expert.skills)}
</bundled_skills>
</expert_specialization>"""
```

生产在 s15 Prompt Assembly **末段**注入：在 SOUL / IDENTITY / USER 之后叠加专长，**不覆盖**核心身份。

---

## 切换与边界

`/use` 另一 ID → 换包并重建提示（你在 REPL 里从架构师切到研究员时，`/prompt` 内容整段变了）。  
`/off` → 卸掉 specialization，回到 base persona。

生产期望：工具偏好与风险边界随专家变。  
教学边界：`preferred_tools` 多为声明，工具池仍是简化的 bash/read/write。

硬规则：**专家包不能绕过 Harness 权限。**

---

## 生产对照

### 专家中心（示意）

| 分类 | 专家示例 | 功能 |
|------|---------|------|
| 软件开发 | SoftwareCompany | 架构、审查、技术文档 |
| 设计 | UiDesigner | 界面审查、设计系统 |
| 研究 | TrendResearcher | 趋势方法、报告 |
| 金融 | FinancialAnalyst | 财报、估值 |
| 写作 / 产品 | ContentWriter / ProductManager | 文案 / PRD |

### expert-manager

创建、编辑、合规检查、批量更新、质量审查——管专家包生命周期。

### 专家市场三来源

1. 内置市场  
2. 第三方/社区  
3. 本地导入  

---

## 代码 walkthrough（六步）

1. **专家包定义** — 三个模拟包  
2. **加载与缓存** — 内存模拟 `metadata.json`  
3. **系统提示注入** — `<expert_specialization>`  
4. **会话级持久化** — `session_expert_id`  
5. **专家切换** — `/use` 重建提示  
6. **行为准则** — guidelines 进入提示  

---

## 常见误区

1. 只改称呼、不改工具和准则 → 假专家  
2. 专家过多又无路由标准 → 用户迷路  
3. 专家包绕过权限 → 安全漏洞  

---

## 面试自问自答

### 1. 何时用 Expert 而不是再加 Skill？

**答：** 需要整段会话按某领域默认工作方式思考时用 Expert；只需临时多一个操作指南时用 Skill。

### 2. 专家包至少含什么？

**答：** system_prompt（人格）、guidelines（准则）、preferred_tools / skills（工具与打包技能），外加 id/name/category。

### 3. 注入会不会盖掉 BASE？

**答：** 不会。专长包在 `<expert_specialization>` 里，叠在 BASE 之后。

### 4. 为什么通常一次只激活一个？

**答：** 多专家合并易准则冲突、工具偏好打架，模型不知听谁的。

### 5. 切换后影响什么？

**答：** 重建系统提示与行为准则；生产还应影响工具/风险边界。权限仍过 Harness。

### 6. 教学与生产缓存差在哪？

**答：** 教学内存；生产 `metadata.json` + sessions 表可恢复。

### 7. 自动推荐和强制激活差在哪？

**答：** 推荐按问题信号建议专家，仍宜用户确认再 `/use`，避免静默换人格。

---

## 练习方向（设计级）

1. **新建 FinancialAnalyst**：财报人格 + 准则 + 工具/技能字段  
2. **双专家合并**：准则冲突 → 通常只激活一个  
3. **自动推荐**：关键词/分类/语义；「竞品市场分析」→ `TrendResearcher`  

---

## 边界与下一课

- 不展开：完整专家市场 UI、expert-manager 全流程、SQLite sessions 实现  
- 自然语言调模型可选；离线以斜杠命令为硬观察面  
- 教学 `preferred_tools` 未真正改工具池  

**下一课 s19 Visualizer**：对话里流式注入 SVG/HTML widget——不是生成位图，而是可渲染的可视部件。

---

## 相对教案覆盖自检

| README 小节 | 笔记落点 |
|-------------|----------|
| 问题：增量不够要换人格 | 开篇 + KP1 |
| 专家包 ASCII + 字段 | 结构节 |
| Skills vs Experts 表 | 心智总图 |
| 加载缓存 / 会话持久化 | 加载节 |
| 提示注入 + 不覆盖身份 | 注入节 |
| 切换 | 切换节 |
| 专家中心 / manager / 市场 | 生产对照 |
| walkthrough 6 点 | 专节 |
| 误区三条 | 误区 |
| 练习 #1–#3 | 练习方向 |
| 串 s19 | 边界 |
| 教学边界 | 切换节 + 边界 |

---

## 你应该能回答

1. Skill 与 Expert 差在哪？包里至少有什么？  
2. `/prompt` 标签名？BASE 还在吗？  
3. 切换影响什么？为何不能绕过权限？  
4. 为何通常只激活一个专家？  
5. 教学缓存与生产差在哪？  
6. 「竞品市场分析」会推荐谁？  
