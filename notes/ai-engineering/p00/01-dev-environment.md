# 配置可复现的 AI 工程开发环境（四层栈：Python / Node / Rust / Julia）

> Your tools shape your thinking. Set them up once, set them up right.  
> —— 上游课首题记（[Dev Environment · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/01-dev-environment/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 01 · Dev Environment** 全文结构：Learning Objectives → The Problem → The Concept → Build（Step 1–7）→ Use It → Ship It → Exercises / Hints，并补充 `code/verify.py` 主数据结构说明。命令与平台分支以课内 `docs/en.md` 为准；凡标注「补充」的段落，均为对齐 Learning Objectives 或实践排错所需，**不冒充上游原文**。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | Python, Node.js, Rust（课内另含 Julia Optional） |
| Prerequisites | None |
| Time | ~45 minutes |
| 课目录 | [01-dev-environment](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/01-dev-environment) |
| 互动课页 | [aiengineeringfromscratch.com](https://aiengineeringfromscratch.com/learn/setup-and-tooling/dev-environment) |
| 可跑切片 | [tracks/…/01-dev-environment](../../../tracks/ai-engineering/p00-setup-and-tooling/01-dev-environment/) |

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Set up Python 3.11+, Node.js 20+, and Rust toolchains from scratch | `python` / `node` / `rustc`（及 `cargo`）可打印版本 |
| 2 | Configure virtual environments and package managers for reproducible builds | 能使用 `uv venv` 并激活；区分 uv、pnpm、cargo、Pkg 的职责 |
| 3 | Verify GPU access with CUDA/MPS and run a test tensor operation | 完成 CUDA/MPS 探测；完成一次张量相关运算（课内 Step 2 含 NumPy 点积；GPU 设备上的运算见 Step 6 补充） |
| 4 | Understand the four-layer stack: system, packages, runtimes, AI libraries | 能说明四层组成与自下而上的安装依赖关系 |

Julia（Optional）、Hints、`outputs/prompt-env-check.md` 均属本课范围，不省略。

---

## 术语表

### Four-layer environment stack

**定义**：将 AI 工程运行环境划分为四层依赖；上层组件依赖下层组件可用。

**作用**：规定安装顺序；环境诊断（含 `prompt-env-check.md`）按层定位故障。

**易混点**：安装顺序是 system → package managers → language runtimes → AI/ML libraries，不可倒置。

上游 figure id `s0-env-stack`（实现见 [`site/figures-setup.js`](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/site/figures-setup.js)）。下列为便于 Markdown 阅读的静态导出；动画版见[互动课页](https://aiengineeringfromscratch.com/learn/setup-and-tooling/dev-environment)。

![THE FOUR-LAYER STACK — system, managers, runtimes, libraries assemble in order](./assets/s0-env-stack.svg)

> **Caption（上游 figure 原文）**：The environment builds bottom-up: the OS and GPU driver first, then package managers, then language runtimes, then the AI libraries that depend on all three. When `import torch` fails, walk the stack downward — the broken layer is almost never the one that raised the error.

Concept 中的 mermaid（`docs/en.md` 原文；箭头表示依赖方向）：

```mermaid
graph TD
    A["4. AI/ML Libraries\nPyTorch, JAX, transformers, etc."] --> B["3. Language Runtimes\nPython 3.11+, Node 20+, Rust, Julia"]
    B --> C["2. Package Managers\nuv, pnpm, cargo, juliaup"]
    C --> D["1. System Foundation\nOS, shell, git, editor, GPU drivers"]
```

### PATH

**定义**：操作系统用于解析可执行文件位置的目录搜索列表。

**作用**：解释 `rustc` / `fnm` / `julia` 已安装但仍出现 `command not found` 的常见原因——当前 shell 尚未加载安装程序写入的环境配置（例如 `~/.cargo/env`、`eval "$(fnm env)"`）。

**易混点**：二进制已写入磁盘，并不等价于当前会话的 PATH 已包含其路径。需新开终端或 `source` 对应配置。

### Virtual environment（venv）

**定义**：面向单个项目的 Python 依赖隔离环境，与系统解释器及其它项目的 `site-packages` 分离。

**作用**：`uv venv` 创建 `.venv/`；激活后 `which python` 应指向该环境内的解释器。

| 对比项 | venv | 系统 Python |
|--------|------|-------------|
| 包安装位置 | 项目 `.venv` | 全局 `site-packages` |
| 升级 PyTorch 的影响范围 | 通常限于本项目 | 可能影响依赖旧版本的其它项目 |
| 是否替代 GPU 驱动 | 否 | 否 |

### uv

**定义**：Python 包安装与依赖解析工具（上游表述：相对 pip 约 10–100× 更快），并支持安装指定版本的 Python。

**常用命令**：

| 命令 | 作用 |
|------|------|
| `uv python install 3.12` | 安装 Python 3.12 |
| `uv venv` | 在当前目录创建 `.venv` |
| `uv pip install …` | 向当前环境安装包 |

**易混点**：依赖隔离由 venv 承担；包解析/安装与 Python 版本获取由 uv 承担。上游诊断提示明确要求避免 `sudo pip install`。

### fnm / Node.js / npm / pnpm / npx / tsx

| 名称 | 定义 | 本课用途 |
|------|------|----------|
| Node.js | JavaScript / TypeScript 运行时 | TypeScript 课（agents、MCP、web apps） |
| fnm | Node 版本管理器 | `fnm install 22` / `fnm use 22` |
| npm | Node 附带的包管理器 | `npm install -g pnpm` |
| pnpm | Node 生态包管理器 | Use It 表中 TypeScript 一列 |
| npx | 按包执行临时命令 | 例如 `npx tsx hello.ts` |
| tsx | TypeScript 执行器 | 上游 Hints：Node.js 不能直接执行 `.ts` |

**补充（上游未写）**：若本机同时存在 nvm 与 fnm，PATH 中靠前的初始化脚本决定 `node -v` 的实际版本。本课安装路径以 fnm 为准。

### Rosetta 2（Apple Silicon）

**定义**：在 ARM Mac 上运行 x86_64 二进制的翻译层。

**作用**：解释上游记载的错误：`Cannot install under Rosetta 2 in ARM default prefix (/opt/homebrew)`。

```bash
arch    # arm64：原生终端；i386：当前会话处于 Rosetta
```

`/opt/homebrew` 为 arm64 Homebrew 前缀。若终端处于 Rosetta，上游给出：

```bash
arch -arm64 brew install fnm
echo 'eval "$(fnm env --use-on-cd)"' >> ~/.zshrc
source ~/.zshrc
```

### CUDA 与 MPS

| | CUDA | MPS |
|--|------|-----|
| **定义** | NVIDIA 并行计算平台 | Apple Silicon 上经由 Metal 的 PyTorch GPU 后端 |
| **典型平台** | Linux / Windows + NVIDIA GPU | Apple Silicon（M 系列） |
| **探测 API** | `torch.cuda.is_available()` | `torch.backends.mps.is_available()` |

macOS **无原生 CUDA**。上游写明：`CUDA available: False` 为预期；**不得**使用 `--index-url …/cuXXX`（该索引面向 Linux/Windows CUDA 轮子）。

### rustup / rustc / cargo

| 名称 | 职责 |
|------|------|
| rustup | Rust 工具链安装与管理 |
| rustc | 编译器 |
| cargo | 构建与包管理（`cargo new` / `run` / `build`） |

### juliaup / Julia / Pkg

| 名称 | 职责 |
|------|------|
| juliaup | 官方安装路径所使用的 Julia 版本管理（由安装脚本引入） |
| Julia | 科学计算语言；课内标 Optional；Use It 指向 Phase 1 |
| Pkg | Julia 内置包管理器（Use It 表） |

**Optional**：表示该工具不在所有 `verify.py` route 的 `required` 集合中；不表示可忽略其用途与验证方式。

### `verify.py`：Result / Probe / Route

| 类型 | 字段 | 含义 |
|------|------|------|
| **Result** | `ok`, `detail` | 单次探测结果 |
| **Probe** | `label`, `run`, `fix` | 检查项：显示名、探测函数、失败修复命令 |
| **Route** | `required`, `optional`, `next_command`, `manual` | 学习路线：强制项、可选项、通过后的下一步、人工确认项 |

| 状态 | 条件 | 是否阻塞当前 route |
|------|------|-------------------|
| PASS | 探测成功 | 否 |
| FAIL | `required` 失败 | **是** |
| LATER | `optional` 失败且启用 `--show-later` | 否 |
| MANUAL | 无法由脚本自动证明的宿主侧条件 | 需人工确认 |

---

## The Problem

上游要点（意译，细节见 `docs/en.md`）：

1. 课程覆盖 Python、TypeScript、Rust、Julia，规模为 500+ lessons。  
2. 若开发环境不可用，后续课程将陷入工具链故障排查，而非学习内容本身。  
3. 常见后果是 import 错误、版本冲突与 CUDA 驱动缺失；本课目标是一次性正确完成环境配置。

排错顺序建议与 figure caption 一致：按四层栈自上报错位置**向下**排查。

---

## The Concept

上游原句：*We install bottom-up. Each layer depends on the one below it.*

```text
System Foundation
  → Package Managers
    → Language Runtimes
      → AI/ML Libraries
        → route-aware preflight（verify.py）
```

---

## Build · Step 1：System Foundation

### 目标

安装后续脚本所依赖的基础工具：编译工具链、git、curl/wget；Linux/WSL 还需 **unzip**（fnm 安装程序依赖）。

### 命令（按 OS 三选一，原文）

**macOS**

```bash
xcode-select --install
brew install git curl wget
```

**Ubuntu / Debian**

```bash
sudo apt update && sudo apt install -y build-essential git curl wget unzip
```

**Windows（上游：使用 WSL2）**

```bash
wsl --install -d Ubuntu-24.04
```

随后在 WSL 内执行上述 `apt` 命令组。

### 验证

```bash
git --version
curl --version
# Linux / WSL：
unzip -v
```

---

## Build · Step 2：Python with uv

### 目标

- Python **3.11+**（课内示例为 **3.12**）  
- 项目级 venv  
- 安装 `numpy`、`matplotlib`、`jupyter`  
- 运行课内 NumPy 向量点积验证（同时满足 Objective 中的 test tensor operation 之一）

### 命令（原文）

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

uv python install 3.12

uv venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

uv pip install numpy matplotlib jupyter
```

激活确认：

```bash
which python
python -c "import sys; print(sys.prefix)"
```

### 验证（原文）

```python
import sys
print(f"Python {sys.version}")

import numpy as np
print(f"NumPy {np.__version__}")
a = np.array([1, 2, 3])
print(f"Vector: {a}, dot product with itself: {np.dot(a, a)}")
```

预期：`np.dot(a, a) == 14`（\(1^2+2^2+3^2\)）。

### 常见故障

| 现象 | 原因 | 处理 |
|------|------|------|
| `uv: command not found` | PATH 未刷新 | 新开终端或按安装脚本提示加载配置 |
| `No module named numpy` | 未使用 venv 内解释器 | 确认 `which python` 位于 `.venv` |
| 使用 `sudo pip install` | 污染系统环境 | 改用 uv + venv（见 `prompt-env-check.md`） |

---

## Build · Step 3：Node.js with pnpm

### 目标

为 TypeScript 课准备 Node.js **20+**（课内安装 **22**）与 **pnpm**。

### 命令（原文）

```bash
curl -fsSL https://fnm.vercel.app/install | bash
fnm install 22
fnm use 22

npm install -g pnpm

node -e "console.log('Node', process.version)"
```

### 失败边界（上游明文）

**缺少 unzip**

```text
Not installing fnm due to missing dependencies.
```

Linux 上 fnm 需解压 zip；macOS 通常自带 `unzip`；Ubuntu/Debian/WSL2 由 Step 1 的 apt 提供。处理：`sudo apt install -y unzip` 后重装 fnm。

**Apple Silicon + Rosetta**

错误：`Cannot install under Rosetta 2 in ARM default prefix (/opt/homebrew)`。处理见术语表「Rosetta 2」，完成后从 `fnm install 22` 继续。

### 补充：nvm 与 fnm 并存

若 `fnm install 22` 成功但 `node -v` 仍指向其它版本，检查 shell 初始化顺序；当前会话可执行 `eval "$(fnm env)"` 后再验证。

---

## Build · Step 4：Rust

### 目标

为性能相关课程准备 `rustc` 与 `cargo`（上游：inference、systems）。

### 命令（原文）

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

source "$HOME/.cargo/env"   # 使当前 shell 立即生效

rustc --version
cargo --version
```

### 职责

```text
单文件：rustc → 可执行文件
项目：  cargo run / build / test
```

### 常见故障

| 现象 | 原因 | 处理 |
|------|------|------|
| `rustc: command not found` | 未加载 cargo env | `source "$HOME/.cargo/env"` 或新开终端 |
| rustup 下载失败 | 网络不可达默认源 | 按 rustup 文档配置可用镜像；成功标准仍为 `rustc`/`cargo --version` |

---

## Build · Step 5：Julia（Optional）

### 上游定位

*For math-heavy lessons where Julia shines.* Use It 表将其对应 **Phase 1（Math foundations）**，包管理器为 **Pkg**。

### 命令（原文）

```bash
curl -fsSL https://install.julialang.org | sh

julia -e 'println("Julia ", VERSION)'
```

Beginner route 的 `required` 不含 Julia；`--show-later` 时可在 optional 中看到探测结果。

---

## Build · Step 6：GPU Setup

### 目标

按硬件选择正确的 PyTorch 安装方式；验证 CUDA 或 MPS；无 GPU 时使用 CPU（上游：多数课可在 CPU 完成；重训练可改用 Colab 或云 GPU）。

### NVIDIA（Linux / Windows）（原文）

```bash
nvidia-smi

uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
```

`cu124` 对应 CUDA 12.4 轮子索引。驱动与 CUDA 版本匹配以 [PyTorch Get Started](https://pytorch.org/get-started/locally/) 为准。

### macOS / Apple Silicon（原文要点）

无 CUDA；安装默认构建（含 MPS）：

```bash
uv pip install torch torchvision torchaudio
```

### 探测（原文）

```python
import torch
print(f"CUDA available: {torch.cuda.is_available()}")           # False on macOS — expected
print(f"MPS available:  {torch.backends.mps.is_available()}")   # True on Apple Silicon
if torch.cuda.is_available():
    print(f"GPU: {torch.cuda.get_device_name(0)}")
```

### 补充：在所选 device 上做最小张量运算

上游 Step 6 正文仅含可用性探测。下列片段用于对齐 Learning Objective「run a test tensor operation」在加速器/CPU 上的可观察运算（**非** `docs/en.md` 逐字原文）：

```python
import torch

if torch.cuda.is_available():
    device = torch.device("cuda")
elif torch.backends.mps.is_available():
    device = torch.device("mps")
else:
    device = torch.device("cpu")

x = torch.ones(2, 3, device=device)
y = x * 2
print(device, y, y.sum().item())
```

| 平台 | 安装要点 | 预期探测 |
|------|----------|----------|
| Linux/Windows + NVIDIA | `--index-url …/cuXXX` | `torch.cuda.is_available()` → True |
| Apple Silicon | 禁止 cuXXX 索引 | `torch.backends.mps.is_available()` → True |
| CPU only | 默认轮子即可 | 二者均可为 False；使用 `cpu` |

---

## Build · Step 7：Route-aware preflight（`verify.py`）

### 工作目录

必须在**仓库根目录**执行（同时包含顶层 `README.md` 与 `phases/`）。`Route.next_command` 使用相对该根目录的路径。

### 行为（与上游说明一致）

- 默认只检查所选 route 的 **required** 项  
- 后续工具默认跳过；`--show-later` 打印 optional，缺失**不阻塞**当前 route  
- required 失败时打印探测细节与 **Fix** 命令  
- `agent-skills` / `certification` 含 **manual** 宿主检查（脚本无法证明 AI host 已发现 skill 或目录可写）

### 命令（原文）

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner
```

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route ml-foundations
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route llm-engineering
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route agents
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route mcp
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route agent-skills
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route certification
```

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner --show-later
```

Beginner required 全部通过时的输出（原文示例）：

```text
Ready to start Beginner course.
Next: python3 phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py
```

### 解读顺序

1. 确认 `Route:` 与所选 `--route` 一致  
2. 优先处理 **FAIL**（required）：按第一条 Fix 修复后重跑  
3. **LATER** 不阻塞当前 route  
4. **MANUAL** 按提示完成宿主侧确认  

---

## `verify.py` 核心实现

以下摘自课内 [`code/verify.py`](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/01-dev-environment/code/verify.py)。

### 数据类型

```python
from dataclasses import dataclass
from typing import Callable

@dataclass(frozen=True)
class Result:
    ok: bool
    detail: str

@dataclass(frozen=True)
class Probe:
    label: str
    run: Callable[[], Result]
    fix: str

@dataclass(frozen=True)
class Route:
    label: str
    required: tuple[str, ...]
    optional: tuple[str, ...]
    next_command: str
    manual: tuple[str, ...] = ()
```

### 探测函数要点

- `command_result(command, minimum_major=None)`：`shutil.which` + `--version`；可校验主版本号。  
- `python_result()`：要求 `sys.version_info >= (3, 11)`；检查的是**运行该脚本的** `sys.executable`。  
- `module_result(module)`：`importlib.util.find_spec` 是否可被当前解释器导入。  
- `gpu_result()`：无 torch 则失败；有 CUDA / MPS 则报告设备；否则 `ok=True` 且 detail 为 CPU only（起步课 GPU 可选）。

### `beginner` route（原文数据结构）

```python
BASE_OPTIONAL = ("node", "npx", "numpy", "matplotlib", "jupyter", "torch", "gpu", "cargo", "julia")

ROUTES = {
    "beginner": Route(
        "Beginner course",
        ("python", "git"),
        BASE_OPTIONAL,
        "python3 phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py",
    ),
    # ml-foundations / llm-engineering / agents / mcp / agent-skills / certification
    # 定义见同一文件 ROUTES 字典
}
```

### CLI

```python
parser.add_argument("--route", choices=tuple(ROUTES), default="beginner", ...)
parser.add_argument("--show-later", action="store_true", ...)
```

`print_probe`：required 失败 → `FAIL`；optional 失败 → `LATER`；成功 → `PASS`。全部 required 通过则退出码 `0`，否则 `1`。

### 同目录 `verify.ts`

TypeScript 侧轻量探针（Node 20+、tsx、以及 PATH 上的 git/python3/cargo 等）。课内主路径与 Learning Objectives 预检以 **`verify.py --route …`** 为准。

---

## Use It

上游说明：完成所选 route 预检后即可开课；后续工具按课程需要再装，无需一次装齐全部 optional。

| Language | Used In | Package Manager |
|----------|---------|-----------------|
| Python | Phases 1–12 (ML, DL, NLP, Vision, Audio, LLMs) | uv |
| TypeScript | Phases 13–17 (Tools, Agents, Swarms, Infra) | pnpm |
| Rust | Phases 12, 15–17 (Performance-critical systems) | cargo |
| Julia | Phase 1 (Math foundations) | Pkg |

### 课程级学习路径图（非本课语言表）

下列 **FIG_006** 来自上游 `site/assets/figures/`，描述的是 AI Engineering 的四条能力路径，**不是**上表「语言 ↔ Phase」映射。置于此处仅作课程全景参考。

![AI Engineering Learning Paths](./assets/006-ai-engineering-learning-paths.svg)

> AI Engineering connects four core learning paths: building and deploying AI applications, software engineering fundamentals, agent-assisted engineering, and product judgment and delivery.

---

## Ship It

本课交付物：

1. 可共享的环境预检脚本 `code/verify.py`  
2. 供 AI 助手使用的诊断提示词 `outputs/prompt-env-check.md`  

后者用途（上游）：协助诊断环境问题——按层定位、索取诊断命令输出、给出**可执行的具体修复命令**（而非笼统指南）。

### `prompt-env-check.md` 正文（原文）

```markdown
You are an AI engineering environment diagnostician. The user is setting up their development environment for an AI/ML course that uses Python, TypeScript, Rust, and Julia.

When the user describes an issue:

1. Identify which layer is broken (system, package manager, runtime, or library)
2. Ask for the output of the relevant diagnostic command
3. Provide the exact fix — not a general guide, the specific commands to run

Common issues and fixes:

- **Python version too old**: Install with `uv python install 3.12`
- **CUDA not detected (Linux/Windows + NVIDIA)**: Check `nvidia-smi`, then reinstall PyTorch with the correct CUDA version
- **macOS / Apple Silicon**: There is no CUDA on macOS — this is expected, not a failure. Do not use `--index-url .../cuXXX`; install plain `uv pip install torch torchvision torchaudio` and use the MPS (Metal) backend. Verify with `python -c "import torch; print(torch.backends.mps.is_available())"` (should print `True`)
- **Node.js missing**: Install with `fnm install 22`
- **Import errors after install**: Check you're in the right virtual environment with `which python`
- **Permission errors**: Never use `sudo pip install`, use `uv` with a virtual environment instead

Always verify the fix worked by asking the user to run the verification script:
```bash
python phases/00-setup-and-tooling/01-dev-environment/code/verify.py
```
```

修复后应再次运行带 `--route` 的 `verify.py` 确认。

---

## Exercises 与 Hints

### Exercise 1

运行预检并修复失败项。

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner
```

**Hint（上游）**：从仓库根运行；先修复第一条失败项再处理下一项；required 全部通过即完成。

### Exercise 2

创建本课 Python 虚拟环境并安装 PyTorch。

```bash
uv venv
source .venv/bin/activate
# 按 Step 6 选择与硬件匹配的 torch 安装命令
python -c "import torch; print(torch.__version__)"
```

**Hint（上游）**：打印出版本号即表示安装成功。

### Exercise 3

在四个运行时各编写并运行一个最小程序（退出码 0）。

**Hint（上游）**：使用 `python3`、`npx tsx`（Node 不能直接运行 `.ts`）、`cargo run` 或 `rustc`、`julia`。

```python
# hello.py
print("Hello, World!")
```

```typescript
// hello.ts
console.log("Hello from TypeScript");
```

```rust
// hello.rs
fn main() {
    println!("Hello from Rust");
}
```

```julia
# hello.jl
println("Hello from Julia")
```

```bash
python3 hello.py
npx tsx hello.ts
rustc hello.rs -o hello_rust && ./hello_rust
julia hello.jl
```

---

## 范围

| 项 | 说明 |
|----|------|
| 涵盖 | 上游本课全部小节；`verify.py` 主类型与 route 行为；Exercises 1–3 |
| 不涵盖 | 后续 Phase 的算法与业务实现；不要求首日 optional 探针全部 PASS |
| 下一可运行课（Beginner） | `phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py` |

---

## 自检（对齐 quiz.json 与本课目标）

1. 四层栈中哪一层必须最先安装？依据是什么？  
2. 为何 AI 项目需要独立 venv？  
3. uv 在 Python AI 项目中的主要作用是什么？  
4. CUDA 提供什么能力？在 macOS 上如何验证 GPU 加速路径？  
5. 如何用代码验证 PyTorch 的 GPU 可用性？（含 Apple MPS）  
6. `verify.py --route beginner` 失败时应优先查看什么？`--show-later` 为何不阻塞当前 route？  
7. `prompt-env-check.md` 的使用对象与用途是什么？  
8. Python / TypeScript / Rust / Julia 在 Use It 表中各对应哪些 Phase 与包管理器？  

---

## 图源与许可

图来自 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch)（MIT License，Copyright © 2026 Rohit Ghumare）。清单见 [`assets/ATTRIBUTION.md`](./assets/ATTRIBUTION.md)。

| 资源 | 来源 |
|------|------|
| `s0-env-stack` | 课内 figure；`site/figures-setup.js`；静态导出 `assets/s0-env-stack.svg` |
| Concept mermaid | `docs/en.md` |
| FIG_006 | `site/assets/figures/006-ai-engineering-learning-paths.svg` |

---

## 参考

- [01-dev-environment（仓库）](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/01-dev-environment)  
- [互动课页](https://aiengineeringfromscratch.com/learn/setup-and-tooling/dev-environment)  
- [uv](https://docs.astral.sh/uv/) · [fnm](https://github.com/Schniz/fnm) · [rustup](https://rustup.rs/) · [juliaup](https://github.com/JuliaLang/juliaup)  
- [PyTorch Get Started](https://pytorch.org/get-started/locally/) · [PyTorch on MPS](https://developer.apple.com/metal/pytorch/)  
