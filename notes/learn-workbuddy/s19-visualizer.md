# Visualizer：对话里注入可渲染的 SVG/HTML，不是生一张位图

> *「不只是文字，还能画图」——产出是流式注入的 SVG / HTML widget，可审阅、可改代码；不是 DALL-E 那种 PNG。*
>
> **Harness 层**：交互 — agent 的可视化引擎。

到 s18 为止，agent 交付多半是纯文本。架构说明写成五百行、方案对比塞成文字表、数据流用歪扭的 ASCII——人读图只要几秒，读长文要几分钟。Visualizer 让 agent **直接写出可渲染的代码**，在对话里原地变成图。

> 配图：`images/s19-visualizer.svg`

## 你将会得到什么

1. Visualizer ≠ ImageGen：矢量/HTML 代码 vs 位图  
2. 两步协议：`read_me` → `show_widget`（未读指引则拒渲染）  
3. SVG / HTML 硬规则：`viewBox` 以 `0 0 680` 开头；HTML 只许片段  
4. 五模块 + 主题 light/dark  
5. 多 widget 叙事与渲染管线六步  
6. 触发条件、误区、教学落盘预览边界；串 s20  

---

## 零基础名词表

### Visualizer（可视化引擎）

| 层 | 说明 |
|----|------|
| **是什么** | 让 agent 产出 SVG/HTML，并在对话界面里原地渲染的一套工具协议 |
| **在本文干什么** | 把「画架构图 / 做图表 / 出 UI 原型」从纯文字改成可看的 widget |
| **怎么区分** | ≠ 让模型「想象一张图」再吐 PNG；这里吐的是**代码** |

### ImageGen（对照）

| 层 | 说明 |
|----|------|
| **是什么** | 多模态生图：模型生成像素图（PNG/JPG） |
| **在本文干什么** | 对照表：插画、照片、艺术才走 ImageGen |
| **怎么区分** | 位图难改、有分辨率；Visualizer 可编辑、矢量可缩放 |

### Widget（可视部件）

| 层 | 说明 |
|----|------|
| **是什么** | 一段可渲染的 SVG 或 HTML 片段，带标题，嵌在对话流里 |
| **在本文干什么** | `show_widget` 的交付物；教学版会存进 `.widgets/` |
| **怎么区分** | ≠ 整页 HTML 文档；也 ≠ 单独下载的「附件」心智（生产是内联） |

### `read_me`（设计指引加载）

| 层 | 说明 |
|----|------|
| **是什么** | 可视化工具之一：按模块加载颜色、排版、布局规则 |
| **在本文干什么** | **首次** `show_widget` 之前必须调用；内部步骤，不向用户旁白 |
| **怎么区分** | 名字像「读文件」，实际是「加载设计规范」，不是随便读磁盘 |

### `show_widget`（渲染）

| 层 | 说明 |
|----|------|
| **是什么** | 把 `title` + `widget_code` + 可选 `loading_messages` 交给渲染器 |
| **在本文干什么** | 生产：注入对话 DOM；教学：落盘并浏览器打开预览 |
| **怎么区分** | 只管渲染契约；不负责替你发明设计规范（那是 `read_me`） |

### `viewBox`（SVG 坐标系）

| 层 | 说明 |
|----|------|
| **是什么** | SVG 的「画布窗口」声明，形如 `0 0 宽 高` |
| **在本文干什么** | 硬规则：必须以 `0 0 680` 开头（高度可变，如 `0 0 680 400`） |
| **怎么区分** | 不是 CSS 宽高 alone；错了教学版会直接 Error |

### 设计模块（diagram / mockup / …）

| 层 | 说明 |
|----|------|
| **是什么** | 五类可视化用途，各有一套 rules / typography / layout |
| **在本文干什么** | `read_me(modules=[...])` 的入参 |
| **怎么区分** | 模块管「画什么风格」；主题 light/dark 管「整套配色」 |

### 主题（THEMES）

| 层 | 说明 |
|----|------|
| **是什么** | light / dark 两套颜色字典（bg、fg、primary、border…） |
| **在本文干什么** | `/theme dark` 后重渲，背景与框图等一起变 |
| **怎么区分** | 不是再写一句超长提示词「请用深色」；是结构化色板 |

### 多 widget 叙事

| 层 | 说明 |
|----|------|
| **是什么** | 复杂主题拆成多个小图，中间用文字串起来 |
| **在本文干什么** | 避免一张巨图塞满一切；读者可按模块精读 |
| **怎么区分** | ≠ 一次回答只许一个图；鼓励「文 → 图 → 文 → 图」 |

---

## 心智总图

```text
用户要「画出来」
    → agent 调 read_me(modules) 拿设计指引（颜色/规则）
    → 按指引写出 SVG 或 HTML 片段
    → show_widget(title, widget_code, loading_messages)
    → 生产：对话内联渲染
      教学：写入 .widgets/ + 浏览器打开（≠ 真·对话 DOM）
    → 复杂主题：多段文字夹多个 widget
    → /theme dark：换色板后重渲
```

```mermaid
flowchart LR
    A["Raw Result"] --> B["Artifact Classifier"]
    B --> C["Chart/HTML Builder"]
    C --> D["Preview Event"]
    D --> E["Visual Output"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

| 维度 | Visualizer | ImageGen |
|------|------------|----------|
| 产出 | SVG/HTML 代码 | PNG/JPG |
| 渲染 | 浏览器/引擎原生 | AI 生成像素 |
| 精度 | 矢量，可缩放 | 位图，有分辨率 |
| 可编辑 | 改代码即可 | 难精修 |
| 速度 | 近即时 | 常需生成等待 |
| 用途 | 架构图、图表、UI 原型 | 插画、照片、艺术 |

口诀：**先读规范，再秀部件；680 起笔，片段勿整页；大题拆图，无数据勿硬画。**

---

## 环境准备与真跑

```bash
cd learn-workbuddy-main
source .venv/bin/activate   # 或 .venv/bin/python
python s19_visualizer/code.py --demo
python s19_visualizer/code.py
```

交互（无 Key 也可观察协议）：

| 命令 | 期望 |
|------|------|
| `--demo` | 章序含 visualizer / SVG·HTML / theme |
| `/modules` | 列出 diagram、mockup、interactive、chart、art |
| `/theme dark` | Theme switched to: dark |
| `/demo-svg` | 先加载指引 → loading → Widget rendered；`Saved .widgets/...svg` |
| `/widgets` | 已渲染列表 |

自然语言调模型可选；离线硬观察面是斜杠命令 + `/demo-svg`。

### 新手坑：没 Key 却一启动就崩

| | |
|--|--|
| **现象** | 还没进 `s19 >>` 就要求 `MODEL_ID` |
| **原因** | 旧逻辑在 import 时强制建客户端 |
| **改法** | Key 延后到真正 `agent.run`；`/modules` `/theme` `/demo-svg` 离线可跑 |

### 新手坑：把「浏览器打开了文件」当成生产内联

| | |
|--|--|
| **现象** | 以为教学版已经等于 WorkBuddy 对话里的 DOM 注入 |
| **原因** | 终端渲染不了 SVG，教学只能落盘预览 |
| **改法** | 记住边界：`.widgets/` + `webbrowser.open` ≠ 生产 Chromium 内联 |

### 新手坑：跳过 read_me 直接 show_widget

| | |
|--|--|
| **现象** | `Error: Must call read_me before show_widget` |
| **原因** | 两步协议硬门禁 |
| **改法** | 先 `read_me`，再渲染；且不要向用户旁白「我先读一下规范」 |

---

## 两步协议与工具形状

```text
Step 1: read_me(modules=["diagram"])
           → CSS 色板、排版、布局规则
           → MUST before first show_widget
Step 2: show_widget(title, widget_code, loading_messages)
           → 内联（生产）/ 落盘预览（教学）
```

生产工具描述要点（节选人话版）：

- **`read_me`**：返回 `show_widget` 所需上下文；首次前必调；换模块可再调；**不要对用户旁白**。  
- **`show_widget`**：展示 SVG/图表/交互 HTML；`widget_code` 必须是原始片段；SVG 的 `viewBox` 以 `0 0 680` 开头。

教学里未读指引就渲染：

```python
elif name == "show_widget":
    if not self._read_me_called:
        return "Error: Must call read_me before show_widget. Load design guidance first."
    # ...
```

---

## `read_me`：设计指引

`read_me` 不是随便读文件，而是按模块装规范。主题色与模块规则一起返回：

```python
THEMES = {
    "light": {
        "bg": "#ffffff", "fg": "#1a1a2e", "primary": "#3b82f6",
        "accent": "#f59e0b", "border": "#e2e8f0", "muted": "#64748b",
        # ...
    },
    "dark": {
        "bg": "#1a1a2e", "fg": "#e2e8f0", "primary": "#60a5fa",
        "accent": "#fbbf24", "border": "#334155", "muted": "#94a3b8",
        # ...
    },
}

class DesignGuide:
    def read_me(self, modules: list[str]) -> str:
        result = {"theme": self.theme, "colors": THEMES[self.theme], "modules": {}}
        for mod in modules:
            if mod in DESIGN_MODULES:
                result["modules"][mod] = DESIGN_MODULES[mod]
                self.loaded_modules.add(mod)
        return json.dumps(result, ensure_ascii=False, indent=2)
```

五个模块：

| 模块 | 用途 | 典型场景 |
|------|------|----------|
| `diagram` | 架构图、流程图 | 系统设计、数据流 |
| `mockup` | UI 原型 | 登录页、布局预览 |
| `interactive` | 可交互 HTML | 数据探索小控件 |
| `chart` | 数据图表 | 趋势、对比、分布 |
| `art` | 装饰/概念图形 | 创意可视化 |

`diagram` 规则示例（进指引，不是装饰文案）：

```python
"diagram": {
    "description": "Architecture diagrams, flowcharts, system design",
    "rules": [
        "SVG viewBox must start with '0 0 680'",
        "Use rounded rectangles (rx=8) for nodes",
        "Arrows with <marker> for connections",
        "Maximum 7-8 nodes per diagram for clarity",
        # ...
    ],
    "typography": {"title": "20px bold", "body": "14px", "label": "12px", "caption": "11px"},
    "layout": "Top-to-bottom or left-to-right flow",
}
```

---

## `show_widget`：参数与校验

```python
def show_widget(self, title: str, widget_code: str, loading_messages: list[str] = None) -> str:
    """
    title:            标识 + 下载/文件名
    widget_code:      原始 SVG 或 HTML 片段
    loading_messages: 渲染中 1–4 条短提示
    """
```

**SVG 规则**

- 必须以 `<svg` 开头  
- `viewBox` 必须以 `0 0 680` 开头（高度自定）  
- 颜色跟设计指引走  

**HTML 规则**

- 只许片段  
- 禁止 `<!DOCTYPE>` / `<html>` / `<head>` / `<body>`  
- 可以带 `<style>` / `<script>`，且应自包含  

教学校验核心分支：

```python
is_svg = widget_code.strip().startswith("<svg")
if is_svg:
    if not re.search(
        r"""(?<=[ \t\r\n])viewBox[ \t\r\n]*=[ \t\r\n]*["'][ \t\r\n]*0(?:[ \t\r\n]+,?[ \t\r\n]*|,[ \t\r\n]*)0(?:[ \t\r\n]+,?[ \t\r\n]*|,[ \t\r\n]*)680(?![\w.])""",
        widget_code,
    ):
        return "Error: SVG viewBox must start with '0 0 680'. Got different viewBox."

if not is_svg:
    for forbidden in ["<!DOCTYPE", "<html", "<head", "<body"]:
        if re.search(re.escape(forbidden) + ("" if forbidden == "<!DOCTYPE" else r"(?![^\s/>])"), widget_code, re.I):
            return f"Error: HTML must be a raw fragment. Found '{forbidden}'."
```

节点与 `viewBox` 包装（生成侧）：

```python
def svg_wrapper(content: str, height: int = 400) -> str:
    return f'<svg viewBox="0 0 680 {height}" xmlns="http://www.w3.org/2000/svg">{content}</svg>'


def svg_node(x: int, y: int, label: str, colors: dict, w: int = 120, h: int = 60) -> str:
    return f"""<rect x="{x}" y="{y}" width="{w}" height="{h}" fill="{colors['primary']}" fill-opacity="0.12" rx="8"/>
<rect x="{x}" y="{y}" width="{w}" height="{h}" fill="none" stroke="{colors['primary']}" stroke-width="2" rx="8"/>
<text x="{x+w//2}" y="{y+h//2+5}" text-anchor="middle" fill="{colors['fg']}" font-family="sans-serif" font-size="14" font-weight="600">{label}</text>"""
```

---

## 多 widget 叙事

复杂主题不要塞进一张巨图。推荐节奏：

```text
文字：先拆成三块…
show_widget("Component Overview", svg_1, [...])
文字：再看数据流…
show_widget("Data Flow", svg_2, [...])
文字：最后是部署拓扑…
show_widget("Deployment Topology", svg_3, [...])
```

读者可按兴趣精读某一块；总比一张「什么都有又什么都挤」的大图好扫。

---

## 主题感知

切换主题 = 换色板，再重渲上一张（或新生成时带新色）：

```python
def get_theme_colors(theme: str = "light") -> dict:
    if theme == "dark":
        return {
            "bg": "#1a1a2e", "fg": "#e2e8f0", "primary": "#60a5fa",
            "border": "#334155", "muted": "#94a3b8",
        }
    return {
        "bg": "#ffffff", "fg": "#1a1a2e", "primary": "#3b82f6",
        "border": "#e2e8f0", "muted": "#64748b",
    }
```

深色重渲时通常会变：**背景色、框图/描边、文字色、主色**等整套，而不是只改一句提示词。

---

## 渲染管线（六步）

1. `read_me(modules=[...])` → 设计指引  
2. 按指引生成 SVG/HTML  
3. `show_widget(title, widget_code, loading_messages)`  
4. 生产：注入对话流；教学：写入 `.widgets/`  
5. 渲染器渲染（Chromium 内联 / 浏览器打开文件）  
6. 用户看到可视化内容  

### 触发条件

- 用户明确说 show / visualize / diagram / chart  
- 架构设计  
- 需要图解的教学解释  
- 数据比较（表不如图）  
- UI 设计讨论  

### 生产 vs 教学

| | 生产 | 教学 |
|--|------|------|
| SVG | Electron/Chromium 对话内联 | 存 `.widgets/*.svg` 并打开 |
| HTML | 沙箱 iframe | 包一层完整 HTML 再打开预览 |
| 主题 | 系统/用户偏好 | `/theme light\|dark` |
| loading | 旋转提示 | 终端打印短消息 |

---

## 代码 walkthrough（六步）

1. **设计指引系统** — `DesignGuide.read_me` + `DESIGN_MODULES` / `THEMES`  
2. **SVG 生成** — `svg_wrapper` / `svg_node` / `svg_arrow` / `svg_bar_chart`  
3. **HTML 片段** — 无整页标签的 mockup / interactive  
4. **`show_widget` 渲染** — 校验 → 落盘 →（教学）浏览器  
5. **多 widget 叙事** — 文图交替  
6. **主题感知** — `/theme` 换色后重渲  

---

## 常见误区

1. **直接让模型吐超复杂 SVG** → 易错位、难维护；先 `read_me`，节点宜少（约 7–8 内）。  
2. **没有预览/校验** → 图坏了也不知道；要看渲染结果，不只看字符串「像不像」。  
3. **可视化没有数据来源** → 变成装饰；chart 类必须有真实或可信数据。  

---

## 面试自问自答

### 1. Visualizer 和 ImageGen 差在哪？

**答：** 前者产出可编辑的 SVG/HTML 代码并原地渲染；后者生成位图。图表/架构走 Visualizer，插画走 ImageGen。

### 2. 为何必须先 `read_me`？

**答：** 先加载模块设计规范（色板、排版、布局）；未加载则拒 `show_widget`。这是内部步骤，不对用户旁白。

### 3. SVG `viewBox` 硬规则？

**答：** 必须以 `0 0 680` 开头，例如 `0 0 680 400`。

### 4. HTML 为何禁整页标签？

**答：** 注入的是对话里的片段；带 `<html>`/`<body>` 会和宿主文档冲突。

### 5. 复杂主题为何拆多 widget？

**答：** 分章叙事、降低单图密度，读者可挑重点看。

### 6. 无数据硬画 chart 有什么问题？

**答：** 只是装饰，不支撑决策；可视化要有结构化数据。

### 7. 教学落盘预览和生产内联差在哪？

**答：** 教学写 `.widgets/` 并用浏览器打开；生产把代码注入对话 DOM / iframe。

---

## 练习方向（设计级）

1. **mockup 指引 + 登录页 HTML 片段**：真实文案，不要 lorem；无整页标签。  
2. **多 widget 叙事**：一次回答 2–3 个 SVG，中间用文字串。  
3. **深色主题**：`/theme dark`（教案里的 `/dark`）后重渲，观察背景与框图等颜色变化。  

---

## 边界与下一课

- 不展开：Chromium 对话 DOM 注入实现细节、完整 ImageGen 管线  
- 自然语言调模型可选；离线以 `/modules` `/theme` `/demo-svg` `/widgets` 为硬观察面  
- 教学预览 ≠ 生产内联  

画完图之后：报告、PPT、视频等成果怎么**交付**给用户？

**下一课 s20 Result Presentation** → `present_files`、artifact cards。

---

## 相对教案覆盖自检

| README 小节 | 笔记落点 |
|-------------|----------|
| 问题：纯文本效率；要画图 | 开篇 |
| 非图片生成 / Visualizer≠ImageGen 表 | 心智总图 |
| 两步协议 ASCII | 两步协议节 |
| read_me 设计指引 / DESIGN_MODULES | read_me 节 |
| show_widget 三参数 | show_widget 节 |
| SVG viewBox 0 0 680 | 校验 + 生成 |
| HTML 禁 DOCTYPE/html/head/body | 校验分支 |
| 五模块表 | 模块表 |
| 主题感知 THEMES | 主题节 |
| 多 widget 叙事 | 专节 |
| 渲染管线 6 步 | 专节 |
| 触发条件 | 专节 |
| 生产工具描述要点 | 两步协议节 |
| walkthrough 6 点 | 专节 |
| 常见误区三条 | 误区 |
| 练习 #1–#3 | 练习方向 |
| 串 s20 | 边界 |
| 教学落盘 ≠ 内联 DOM | 新手坑 + 生产对照 |

---

## 你应该能回答

1. Visualizer 与 ImageGen 产出差在哪？  
2. 为何必须先 `read_me`？`viewBox` 硬规则是什么？  
3. HTML 片段禁哪些标签？为什么？  
4. 五模块各干什么？主题切换变什么？  
5. 复杂主题为何拆多 widget？无数据硬画有何问题？  
6. 教学 `.widgets/` 预览与生产内联差在哪？  
7. 下一课 s20 解决什么交付问题？  
