# Result Presentation：做完要交付，唯一入口是 present_files

> *「做完要交付，不只是说」——完成标志是用户看见交付物，不是 agent 口头说做完了。`present_files` 是唯一交付入口。*
>
> **Harness 层**：交互 — agent 的成果交付系统。

到 s19，agent 能画图了。但报告写好后只回「在工作目录里找 report.html」，用户还得自己翻文件夹——桌面应用里这不算做完。本章把「完成」定义成：**把成果交到眼前**。

> 配图：`images/s20-result-presentation.svg`

## 你将会得到什么

1. 完成＝用户看见交付物；`present_files` 唯一入口  
2. 文件队列：首项自动打开；顺序=查看优先级；类型→展示方式  
3. ArtifactCard / 文件类型配置；HTML 预览特殊路径  
4. 只 present 新生成交付物；补充文字；系统提示强制收尾  
5. 与 Visualizer 对照；localhost 可达性与 `cwd`  
6. 误区、练习方向；串 s21 SQLite  

---

## 零基础名词表

### present_files（交付工具）

| 层 | 说明 |
|----|------|
| **是什么** | agent 任务收尾时调用的**唯一**交付入口：传入文件路径/URL 列表，展示给用户 |
| **在本文干什么** | 首项自动打开，其余出 artifact card |
| **怎么区分** | ≠ 在聊天里口述路径；≠ Visualizer 过程画图 |

### Artifact Card（交付物卡片）

| 层 | 说明 |
|----|------|
| **是什么** | 一张文件名片：图标、文件名、大小、类别等 |
| **在本文干什么** | 非首项（以及多数类型）用卡片展示，供用户点开 |
| **怎么区分** | ≠ 把整份文件内容粘进聊天 |

### 首项 / 优先级

| 层 | 说明 |
|----|------|
| **是什么** | `files` 数组里下标 0 的那一项 |
| **在本文干什么** | 自动打开/聚焦；顺序越靠前越优先看 |
| **怎么区分** | 不是「随便挑一个打开」 |

### 新生成交付物

| 层 | 说明 |
|----|------|
| **是什么** | 本次任务新写出的报告、图表、页面、脚本等成果 |
| **在本文干什么** | 只有这类才该 `present_files` |
| **怎么区分** | ≠ 只读过的配置；≠ 顺手改两行的源码 |

### 补充性原则

| 层 | 说明 |
|----|------|
| **是什么** | 短文字说明 + `present_files`，二者一起交给用户 |
| **在本文干什么** | 禁止只扔文件不说话；也禁止用长文复述文件内容 |
| **怎么区分** | 交付补充文字，不替代文字 |

### localhost 可达性

| 层 | 说明 |
|----|------|
| **是什么** | present 本地开发地址前，先探测服务是否在跑 |
| **在本文干什么** | 不可达则明示失败并提示先启动服务器 |
| **怎么区分** | ≠ 假装打开成功 |

### cwd

| 层 | 说明 |
|----|------|
| **是什么** | 可选工作目录参数 |
| **在本文干什么** | 帮桌面端把预览路由到正确会话；localhost 失败时可回退找本地文件 |
| **怎么区分** | 不是第二个「文件列表」 |

### Visualizer（对照 · s19）

| 层 | 说明 |
|----|------|
| **是什么** | 过程中注入 SVG/HTML widget 做讲解 |
| **在本文干什么** | 对照：过程可视化 vs 终局交付 |
| **怎么区分** | Visualizer 可多次；`present_files` 每任务通常最后一次 |

---

## 心智总图

```text
任务产生可查看结果
    → 短文字说明做了什么
    → present_files(files=[最重要, …其余], explanation=…)
    → 第 1 个：自动打开（HTML 预览 / URL 浏览器）
    → 其余：artifact cards
    → （可选）记录 delivery_history，便于 /history 回溯
```

```mermaid
flowchart LR
    A["Completed Work"] --> B["Artifact Manifest"]
    B --> C["Presentation Formatter"]
    C --> D["Delivery Message"]
    D --> E["User Hand-off"]
    C -. "state" .-> S["runtime state"]
    S -. "recover" .-> C
```

| | Visualizer (s19) | present_files (s20) |
|--|------------------|---------------------|
| 时机 | 过程中 | 任务完成 |
| 产出 | 内联 SVG/HTML | 文件/URL + 卡片 |
| 目的 | 辅助理解 | 交付最终成果 |
| 次数 | 可多次 | 每任务通常一次（最后） |

口诀：**说完不算完；present_files 交到眼前。第一项先亮，其余亮卡片。只交新成果，不交路过文件。**

---

## 环境准备与真跑

```bash
cd learn-workbuddy-main
source .venv/bin/activate
python s20_result_presentation/code.py --demo
python s20_result_presentation/code.py
```

| 命令 | 期望 |
|------|------|
| `--demo` | 章序含 present_files / artifact cards / prioritization |
| `/demo-present` | DELIVERY；首项 HTML 带 ★ 并 Auto-opening |
| `/history` | 交付次数、文件名与 category |
| `/dir` | 打开或打印 `.deliverables/` |

自然语言调模型可选；离线硬观察面是斜杠命令 + `/demo-present`。

### 新手坑：一启动就要 MODEL_ID

| | |
|--|--|
| **现象** | 还没进 `s20 >>` 就退出 |
| **原因** | 旧逻辑 import 时强制要 Key |
| **改法** | Key 延后到 `agent.run`；先用 `/demo-present` `/history` `/dir` |

### 新手坑：localhost 没开服就 present

| | |
|--|--|
| **现象** | `⚠ localhost not reachable` + Hint |
| **原因** | 可达性检查失败 |
| **改法** | 先 `python -m http.server`，再 present |

### 新手坑：把教学浏览器打开当成生产内嵌预览

| | |
|--|--|
| **现象** | 以为系统浏览器 = Electron 预览面板 |
| **原因** | 教学只能落盘/外开浏览器 |
| **改法** | 记住：`.deliverables/` + webbrowser ≠ 生产 webview |

---

## 唯一入口与队列优先级

```python
def present_files(files: list[str], explanation: str = "", cwd: str = ""):
    """
    files:        有序路径/URL；第一项自动打开；顺序=查看优先级
    explanation:  一两句说明产出了什么
    cwd:          可选；会话路由 / localhost 回退
    """
    if not files:
        return "Error: No files to present."

    cards = []
    for i, f in enumerate(files):
        cards.append(create_artifact_card(f, is_primary=(i == 0)))

    primary = cards[0]
    # primary → auto-open；其余 → artifact cards
```

类型→展示（摘要）：

| 类型 | 展示 |
|------|------|
| HTML | 预览面板 + 卡片 |
| localhost / http(s) URL | 浏览器预览 |
| 图片 / 文档 / 视频 / 代码 / 数据 | 多为 artifact card |

---

## ArtifactCard 与类型配置

```python
@dataclass
class ArtifactCard:
    path: str
    name: str
    extension: str
    icon: str
    category: str
    size: str
    exists: bool
    is_primary: bool = False
    is_url: bool = False

    def render(self) -> str:
        marker = "★" if self.is_primary else " "
        if self.is_url:
            return f"  {marker} {self.icon} {self.name}  [URL → browser preview]"
        elif not self.exists:
            return f"  {marker} {self.icon} {self.name}  [NOT FOUND]"
        else:
            return f"  {marker} {self.icon} {self.name}  ({self.size})"
```

```python
def create_artifact_card(file_path: str, is_primary: bool = False) -> ArtifactCard:
    if file_path.startswith(("http://", "https://")):
        is_localhost = "localhost" in file_path or "127.0.0.1" in file_path
        return ArtifactCard(
            path=file_path,
            name=file_path,
            extension="[URL]",
            icon="🔗" if not is_localhost else "🖥️",
            category="url",
            size="—",
            exists=True,
            is_primary=is_primary,
            is_url=True,
        )
    path = Path(file_path)
    ext = path.suffix.lower()
    config = FILE_TYPE_CONFIG.get(ext, {"icon": "📎", "category": "other", "opens_preview": False})
    # … size / exists …
    return ArtifactCard(..., is_primary=is_primary)
```

HTML 首项会走预览打开（教学里用浏览器打开本地 HTML）。

---

## 交什么、怎么交

```python
# 正确：新生成的报告 + 图
present_files(["/workspace/report.html", "/workspace/chart.svg"])

# 错误：只读过的配置
present_files(["/workspace/existing_config.json"])

# 错误：顺手改了两行的源码当「交付物」
present_files(["/workspace/src/main.py"])
```

正确节奏：

1. 短文字说明做了什么  
2. 调用 `present_files`  
3. 不要用长文复述文件内容——让用户直接看  

生产系统提示硬要求：有可查看结果的任务，**必须以** `present_files` 收尾。

生产工具描述要点：唯一入口；相关文件一次传齐；顺序=优先级；首项自动打开/聚焦。

---

## localhost 与 cwd

```python
def check_localhost_reachable(self, url: str, timeout: float = 1.5) -> bool:
    from urllib.parse import urlparse
    from urllib.request import urlopen
    parsed = urlparse(url)
    if parsed.hostname not in ("localhost", "127.0.0.1"):
        return True
    try:
        with urlopen(url, timeout=timeout) as resp:
            return 200 <= getattr(resp, "status", 200) < 500
    except Exception:
        return False
```

不可达时教学输出类似：

```text
⚠ localhost not reachable: http://127.0.0.1:8765/
Hint: start the server first (e.g. python -m http.server), then present again.
```

`cwd`：推荐传入绝对工作目录，便于桌面端路由预览；localhost 不可达时可作为本地文件回退依据。

---

## 交付历史

```python
delivery = {
    "timestamp": time.time(),
    "files": [{"path": c.path, "name": c.name, "category": c.category} for c in cards],
    "explanation": explanation,
    "count": len(files),
}
self.delivery_history.append(delivery)
```

`/history` 可回溯每次交了什么——为 s21 会话持久化埋钩子。

---

## 代码 walkthrough（六步）

1. **文件队列** — 有序 `files`，首项 auto-open  
2. **类型识别** — `FILE_TYPE_CONFIG`  
3. **HTML 预览** — 首项 HTML 打开预览  
4. **Artifact card** — `create_artifact_card` / `render`  
5. **优先级** — `is_primary=(i == 0)`  
6. **交付流程** — 生成 → `present_files` → history  

---

## 常见误区

1. 把全部日志甩给用户 → 淹没结论  
2. 只说「完成了」不列文件、不验证 → 无法信任  
3. 没有错误/风险摘要 → 失败被包装成成功  

---

## 面试自问自答

### 1. 为什么口述路径不算完成？

**答：** 用户还要自己找文件；完成定义为交付到眼前，走 `present_files`。

### 2. 谁自动打开？顺序含义？

**答：** 数组第一项；顺序=查看优先级。

### 3. 哪些不该 present？

**答：** 仅读取或轻微修改的文件；只交新生成交付物。

### 4. 和 Visualizer 差在哪？

**答：** 过程可视化 vs 终局文件/URL 交付。

### 5. localhost 不可达怎么办？

**答：** 明示失败并提示先启动服务，不要假装成功。

### 6. `cwd` 干什么？

**答：** 预览路由到正确会话；localhost 失败时可回退本地文件。

### 7. 为何要 delivery history？

**答：** 回溯每次交付；为持久化/迁移做准备。

---

## 练习方向

1. **localhost present**：先起 `http.server`，再 present URL；对照可达/不可达提示  
2. **groups**：增加分组参数（报告/数据/源码），UI 分组卡片  
3. **交付历史**：`/history` 回溯；可扩展为持久化  

---

## 边界与下一课

- 不展开：Electron webview 实装、完整 React 卡片 UI、真实会话路由  
- 离线以 `/demo-present` `/history` `/dir` 为硬观察面  

交付之后：关掉应用再打开，对话还在吗？用量怎么记？

**下一课 s21 SQLite Database** → 会话持久化、WAL、表结构。

---

## 相对教案覆盖自检

| README 小节 | 笔记落点 |
|-------------|----------|
| 问题：说完了用户自己找 | 开篇 |
| present_files 唯一入口 ASCII | 心智总图 |
| 类型→展示表 | 队列节 |
| 队列与优先级 | 专节 + 代码 |
| HTML 预览 | Artifact 节 |
| Artifact Card | 专节 |
| 只 present 新生成物 | 交什么 |
| 补充性原则 | 交什么 |
| 生产描述 / MUST | 交什么 |
| 支持类型扩展表 | 类型表 |
| localhost / cwd | 专节 |
| ≠ Visualizer | 心智总图 |
| walkthrough 6 | 专节 |
| 误区三条 | 误区 |
| 练习 #1–#3 | 练习方向 |
| 串 s21 | 边界 |
| ResultPresenter / history / .deliverables | 真跑 + 历史 |

---

## 你应该能回答

1. 完成怎么定义？唯一入口叫什么？  
2. 谁自动打开？顺序表达什么？  
3. 哪些不该 present？补充性怎么做？  
4. Visualizer 与 present_files 差在哪？  
5. localhost 不可达时看到什么？`cwd` 干什么？  
6. `/history` 记了什么？为何有用？  
7. 下一章 s21 解决什么？  
