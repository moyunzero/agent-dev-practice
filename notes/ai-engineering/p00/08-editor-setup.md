# Editor Setup：一次配好 Python / Jupyter / lint 与 Remote SSH 工作台

> Your editor is your co-pilot. Configure it once so it stays out of your way and starts pulling its weight.  
> —— 上游课首题记（[Editor Setup · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/08-editor-setup/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 08 · Editor Setup** 全文：Learning Objectives → Problem → Concept 五层 → figure `s0-lsp-roundtrip` → Build Step 1–5 → Alternatives（Cursor / Windsurf / Neovim）→ Use It → Exercises / Hints → Key Terms，并纳入 `quiz.json`。可对照入口：`code/vscode/settings.json`、`code/vscode/extensions.json`。本课无 `outputs/`、无 Ship It。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | -- |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~20 minutes |
| 课目录 | [08-editor-setup](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/08-editor-setup) |
| 互动课页 | [editor-setup](https://aiengineeringfromscratch.com/learn/setup-and-tooling/editor-setup) |
| 可跑切片 | [tracks/…/08-editor-setup](../../../tracks/ai-engineering/p00-setup-and-tooling/08-editor-setup/) |

读完应能：安装 VS Code（或对等的 VS Code 分支编辑器）与本课扩展；合并五条 AI 相关设置并验收保存时格式化、类型提示、notebook 输出滚动；说清 Remote SSH 的本机界面 / 远程服务端分工；比较 Cursor、Windsurf（现站点称 Devin Desktop）与 Neovim 的取舍。

命令与设置键以课内 `docs/en.md` 与 `code/vscode/` 为准。VS Code 设置作用域、Remote SSH 连接顺序、终端快捷键、LSP 定义，对齐 Microsoft / OpenSSH 官方文档。凡标注「补充」的段落，均为本机平台对照或官方文档核对，**不冒充上游原文**。

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Install VS Code with essential extensions for Python, Jupyter, linting, and remote SSH | `code --version` 有输出；Step 2 八个扩展已装或能说明本机对等 ID；`extensions.json` 已对照 |
| 2 | Configure format-on-save, type checking, and notebook output scrolling for AI workflows | `formatOnSave`、`typeCheckingMode: basic`、`notebook.output.scrolling` 已生效；悬停能看到类型；乱空格保存后被 Black 排回 |
| 3 | Set up Remote SSH to edit and debug code on remote GPU machines as if they were local | 能讲清文件/终端在远程、画面在本机；有远程机则连上后状态栏显示主机名；无远程机则书面走完密钥、`~/.ssh/config`、验收条件 |
| 4 | Evaluate editor alternatives (Cursor, Windsurf, Neovim) and their tradeoffs for AI work | 能说明三家各适合谁；用 Cursor 时本课扩展、设置、Remote SSH 仍须做 |

---

## 零基础名词表

动手之前先建立上下文。每个词按「是什么 / 本文干什么 / 怎么区分」写。

### VS Code（Visual Studio Code）

**是什么：** Microsoft 出品的免费代码编辑器。本身是通用文本编辑器；语言能力、调试、远程开发主要靠扩展补上。  
**本文干什么：** 课内推荐的底编辑器。验收命令是终端里的 `code --version`。macOS 若提示找不到 `code`，在编辑器内 `Cmd+Shift+P` → 搜 Shell Command → 选 **Install 'code' command in PATH**。  
**怎么区分：** 编辑器窗口负责显示与输入；它**不懂** Python 语义。没装语言扩展时，它接近纯文本框。Cursor、Windsurf 是 VS Code 的分支产品，设置文件仍是同一套 JSON 键。

### Extension（扩展）

**是什么：** 装进编辑器的插件。标识是 `publisher.name`，例如 `ms-python.python`。  
**本文干什么：** Step 2 安装 Python、Pylance、Jupyter、GitLens、Remote SSH、Debugpy、Black、Ruff。完整推荐列表在 `code/vscode/extensions.json` 的 `recommendations` 数组。把该文件复制到项目的 `.vscode/extensions.json` 后，打开该文件夹时编辑器会提示安装列表中的扩展。  
**怎么区分：** 扩展解决「编辑器会不会这件事」；`settings.json` 解决「这件事开到什么程度」。只装扩展、不改 AI 相关设置，五层模型里缺第 3 层。

### LSP（Language Server Protocol）

**是什么：** 编辑器与**语言服务器**之间的标准协议。消息用 JSON-RPC。语言服务器负责补全、类型、跳转定义、诊断；编辑器负责画波浪线、弹出补全。官方定义见 [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)。  
**本文干什么：** 解释 figure `s0-lsp-roundtrip`：每次按键把改动发给服务器，服务器把诊断送回来。  
**怎么区分：** LSP 不是「自动补全引擎」这么窄，也不是远程传文件协议。没有语言服务器时，编辑器仍能打开 `.py`，但不会按 Python 规则报「括号未闭合」。

### Pylance

**是什么：** Microsoft 的 Python 语言服务器扩展。官方 Python 文档写明：Pylance 是 VS Code 里 Python 的默认语言服务器，基于 Pyright，用类型存根（`.pyi`）和类型推断提供 IntelliSense。  
**本文干什么：** 提供类型检查、补全、解析 import。悬停带类型标注的函数调用，应看到推断类型。  
**怎么区分：** `ms-python.python` 管语言支持、识别虚拟环境、运行/调试；Pylance 管「看懂代码并报类型」。二者一起装。分支编辑器上可能没有 Microsoft 市场的 `ms-python.vscode-pylance`，而用基于 Pyright 的对等实现；以本机 `code --list-extensions` 为准，不要把课内 ID 写成「已经对照上」却实际没装。

### Format on save（保存时格式化）

**是什么：** 设置 `editor.formatOnSave: true` 后，每次保存由已配置的格式化工具重排当前文件。官方 Basic editing 文档写明：该设置控制保存时是否格式化文件。Python 侧本课指定 `ms-python.black-formatter`，并用 `black-formatter.args` 把行宽设为 88。  
**本文干什么：** 保存后不再手调空格与换行。验收：一行故意多打空格，保存后应变回 Black 风格。  
**怎么区分：** Black 管**样子**（空格、换行、引号风格）。Ruff 管 **lint**（常见错误与坏味道）。`files.trimTrailingWhitespace` 只删行尾空白，不管函数调用怎么排版。

### Type checking mode

**是什么：** `python.analysis.typeCheckingMode` 控制 Pylance 做多严的类型分析。官方 Python settings 参考：可选 `off` / `basic` / `strict`；默认 `off`（仍会报未解析的 import/变量等非类型规则）；`basic` 在此之上启用基本类型规则；`strict` 启用全部类型规则且严重级别为 error。  
**本文干什么：** 课内设为 `basic`，在运行训练脚本之前标出错误参数类型，减少张量形状、错误 API 参数的调试时间。  
**怎么区分：** 类型检查在**编辑期**报错，不代替真正运行。语法坏了脚本常常起不来；参数类型错了，脚本有时仍能启动，只是结果错或中途炸。

### Integrated terminal（集成终端）

**是什么：** 嵌在编辑器窗口里的系统终端。官方 Terminal Basics：`` Ctrl+` `` 开关面板；`` Ctrl+Shift+` `` 新建终端；分屏为 macOS `Cmd+\`、Windows/Linux `Ctrl+Shift+5`。`terminal.integrated.scrollback` 默认 1000 行。  
**本文干什么：** 跑训练脚本、`uv pip install`、盯 GPU。课内把 scrollback 提到 10000，字号 13；macOS 默认配置文件 `zsh`，Linux `bash`。  
**怎么区分：** 集成终端跑的是本机（或 Remote SSH 连上后的**远程机**）上的 shell，不是编辑器自己发明的命令语言。没有 NVIDIA 时，`nvidia-smi` 不会出现；分屏的意图仍是「一边跑脚本、一边看 GPU」。

### Remote SSH

**是什么：** VS Code 扩展。官方文档：连上带 SSH 服务的远程机器后，可打开远程文件夹；扩展在远程安装 **VS Code Server**，命令与其它扩展在远程执行；本机不必先放一份源码。状态栏显示当前主机。  
**本文干什么：** 把云 VM、实验室 GPU 机上的项目当成本地一样编辑、开终端、调试。课内称这是 AI 工作里最重要的扩展。  
**怎么区分：** 不是「把文件同步到本地再改回去」。文件和进程在远程；你看见的是本机窗口。验收：先在普通终端 `ssh user@host` 能通，再在编辑器里 `Remote-SSH: Connect to Host`；连上后状态栏出现主机名。

### SSH 密钥与 `~/.ssh/config`

**是什么：** 非对称密钥对。私钥留在本机，公钥放到服务器。`~/.ssh/config` 给主机起短别名，并写明真实地址、用户名、私钥路径。  
**本文干什么：** 课内命令：`ssh-keygen -t ed25519 -C "your-email@example.com"` 生成密钥；`ssh-copy-id user@your-gpu-box-ip` 把公钥拷到服务器。config 示例：

```
Host gpu-box
    HostName 203.0.113.50
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    ForwardAgent yes
```

`203.0.113.50` 是文档保留地址（TEST-NET-3），不是真实机器。  
**怎么区分：** `Host` 是你在本机起的别名；`HostName` 才是 DNS 名或 IP。配好后可用 `Remote-SSH: Connect to Host > gpu-box`。OpenSSH 文档写明 `ForwardAgent` 默认 `no`；课内示例写成 `yes`。代理转发应谨慎：能碰到远程机上该套接字的人，可以用你本机 agent 里的身份去认证，即使拿不到密钥材料。没有明确需要时不要打开。

### `files.exclude` 与 `search.exclude`

**是什么：** 两组 glob。`files.exclude` 从资源管理器（左侧文件树）隐藏匹配路径；官方 Basic editing：Search 会继承 `files.exclude` 的模式，`search.exclude` 再额外排除搜索与 Quick Open。隐藏的是视图，磁盘上的文件仍在。  
**本文干什么：** 把 `__pycache__`、`.ipynb_checkpoints`、`*.pyc` 以及 pytest / mypy / ruff 缓存从文件树藏掉；搜索再藏 `.venv`、`node_modules`、`dist`、`*.egg-info`。  
**怎么区分：** 文件树看不见 `__pycache__`，不代表 `python3 -m py_compile` 没生成它。`search.exclude` 藏的是全局搜索，不等于从磁盘删除。

### Notebook output scrolling

**是什么：** `notebook.output.scrolling: true` 让单元格输出在固定区域内滚动；`notebook.output.textLineLimit` 限制输出区展示的行数（本课 500）。  
**本文干什么：** 训练循环可能打印几千行。关掉滚动时，输出会把单元格和整个 notebook 撑得很长，难以浏览。  
**怎么区分：** 这不是编辑器正文的平滑滚动，也不是用滚轮在单元格之间跳转。它管的是**单元格输出面板**。

### Cursor / Windsurf（Devin Desktop） / Neovim

**是什么：** Cursor 是带内置 AI 写代码的 VS Code 分支，课内写明同一扩展生态、同一设置格式。Windsurf 课内同样描述为 AI 优先的 VS Code 分支；当前 [windsurf.com](https://windsurf.com) 写明 **Devin Desktop is the new name for Windsurf**，扩展与设置随更新保留。Neovim 是键盘驱动的终端编辑器，语言能力靠自行配置的 LSP 客户端。  
**本文干什么：** 评估替代编辑器。用 Cursor 时，本课 `settings.json` 与 `extensions.json` 仍然适用。已经用熟 Vim/Neovim 可以留下，并配最低 AI Python 工具链；现在还不会 Vim，课内明确不要现在开始，学习曲线会和学 AI 抢时间。  
**怎么区分：** 「用了带 AI 的分支」不等于「本课设置可以跳过」。Neovim 的最低配置是 pyright/pylsp、nvim-lspconfig、jupyter-vim 或 molten-nvim、telescope.nvim、none-ls.nvim 加 black 与 ruff——那是给已经熟练的人，不是入门默认路径。

---

## The Problem

后面会有大量时间花在编辑器里：写 Python、跑 notebook、调训练循环、SSH 上 GPU 机。编辑器配坏时，每次打开都会遇到同一类摩擦：

- 没有补全  
- 没有类型提示  
- 没有行内报错  
- 每次手动整理格式  
- 终端工作流别扭  

课内判断：配一次大约 20 分钟；一直不配，等于每天多耗大约 20 分钟。

---

## The Concept：五层从底叠到远程

上游 mermaid（箭头表示上层叠在下层之上）：

```mermaid
graph TD
    L5["5. Remote Development<br/>SSH into GPU boxes, cloud VMs"] --> L4
    L4["4. Terminal Integration<br/>Run scripts, debug, monitor GPU"] --> L3
    L3["3. AI-Specific Settings<br/>Auto-format, type checking, rulers"] --> L2
    L2["2. Extensions<br/>Python, Jupyter, Pylance, GitLens"] --> L1
    L1["1. Base Editor<br/>VS Code — free, extensible, universal"]
```

自下而上：

1. **底编辑器**：VS Code，免费、可扩展、各系统都能跑。  
2. **扩展**：Python、Jupyter、Pylance、GitLens 等。  
3. **AI 相关设置**：保存时格式化、类型检查、标尺。  
4. **集成终端**：跑脚本、调试、盯 GPU。  
5. **远程开发**：SSH 上 GPU 盒或云 VM。

缺底层，上层配了也用不满。只装了扩展、没开第 3 层设置，补全或许有了，保存时仍不会按 Black 排版，类型检查也可能停在默认的 `off`。

### figure `s0-lsp-roundtrip`

上游图题主张：每一道波浪线都是一次请求加一次回复，不是编辑器魔法。

```text
  编辑器                              语言服务器
  ┌─────────────────────┐            ┌──────────────────┐
  │ model.fit(X, y      │  didChange │ pyright          │
  │                     │ ─────────► │ language server  │
  │ "(" was never closed│ ◄───────── │                  │
  └─────────────────────┘ diagnostics└──────────────────┘
```

左侧编辑器里是未写完的 `model.fit(X, y`。去程通知名是 `didChange`。右侧 `pyright` language server 重新检查文件。回程是 `diagnostics`。编辑器画出波浪线和文案 `"(" was never closed`。

主张（上游 caption 原文）：**The editor does not understand Python; the language server does.** 装上 Python 与 Pylance 后，这条回路在每次按键时运行；不装，编辑器只是文本框。

验收时可在任意 Python 文件里故意少写右括号，保存或继续输入后看波浪线与诊断文案。诊断由语言服务器产生，波浪线由编辑器绘制。

---

## Build It

### Step 1：安装 VS Code

推荐理由（课内）：免费；各操作系统都能跑；Jupyter notebook 一等公民；扩展生态覆盖 AI 工作所需。从 [code.visualstudio.com](https://code.visualstudio.com/) 下载。

终端验收：

```bash
code --version
```

应打印版本号、commit 与架构。macOS 若 `code: command not found`：打开 VS Code，`Cmd+Shift+P`，输入 `Shell Command`，选择 **Install 'code' command in PATH**，再开一个新终端重试。

**补充（Cursor）：** 日常使用 Cursor 时，PATH 里的 `code` 可能指向 `Cursor.app`。版本命令仍要跑，用来证明命令行能找到编辑器；产品名以实际输出为准。本课后续设置与扩展步骤在 Cursor 上仍然要做。

### Step 2：安装必要扩展

打开集成终端（各平台 `` Ctrl+` ``），逐个安装：

```bash
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension ms-toolsai.jupyter
code --install-extension eamodio.gitlens
code --install-extension ms-vscode-remote.remote-ssh
code --install-extension ms-python.debugpy
code --install-extension ms-python.black-formatter
code --install-extension charliermarsh.ruff
```

| Extension | 作用 |
|-----------|------|
| Python | 语言支持、识别虚拟环境、运行/调试 |
| Pylance | 类型检查、补全、解析 import |
| Jupyter | 在编辑器内跑 notebook、变量查看器 |
| GitLens | 查看谁改了哪一行、行内 git blame |
| Remote SSH | 把远程 GPU 机上的文件夹当成本地打开 |
| Debugpy | Python 逐步调试 |
| Black Formatter | 保存时自动格式化，风格一致 |
| Ruff | 快速 lint，抓常见错误 |

Black 与 Ruff 不要并成「都是格式化」：一个管排版，一个管 lint。

课内 `code/vscode/extensions.json` 全文：

```json
{
    "recommendations": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "ms-toolsai.jupyter",
        "ms-python.debugpy",
        "ms-python.black-formatter",
        "charliermarsh.ruff",
        "eamodio.gitlens",
        "ms-vscode-remote.remote-ssh",
        "ms-vscode-remote.remote-containers",
        "ms-toolsai.vscode-jupyter-cell-tags",
        "ms-toolsai.vscode-jupyter-slideshow",
        "redhat.vscode-yaml",
        "tamasfe.even-better-toml"
    ]
}
```

比 Step 2 表格多出的五个 ID：

| ID | 用途（按扩展职责，本课不深挖容器） |
|----|-----------------------------------|
| `ms-vscode-remote.remote-containers` | 在容器里开发 |
| `ms-toolsai.vscode-jupyter-cell-tags` | notebook 单元格标签 |
| `ms-toolsai.vscode-jupyter-slideshow` | 把 notebook 当幻灯播放 |
| `redhat.vscode-yaml` | YAML 语言支持 |
| `tamasfe.even-better-toml` | TOML 语言支持 |

复制到项目 `.vscode/extensions.json` 后，打开该文件夹会提示安装。对照：

```bash
code --list-extensions
```

把输出里的 ID 与上表 13 项逐条核对。Hint Ex1 允许用表格或该文件安装。

**补充：** 分支编辑器的扩展市场不一定提供全部 Microsoft ID。安装命令可能回报 already installed，但 `--list-extensions` 里出现的是发行方对等 ID。以列表为准，缺哪项补哪项的对等扩展。

`code --install-extension` 的输入是扩展 ID；成功时终端打印已安装或已是最新。`--list-extensions` 的输出是当前用户配置下已装扩展 ID 列表，每行一个。

### Step 3：配置设置

官方设置文档：用户设置对这台机器上该编辑器的所有窗口生效；工作区设置写在项目 `.vscode/settings.json`，只在打开该工作区时覆盖用户设置。打开 JSON 的路径是 **Settings > Open Settings (JSON)**，或命令面板搜 `Preferences: Open User Settings (JSON)`。

已有设置时**合并键**，保持合法 JSON。文件损坏时，编辑器会用红线标出语法错误。不要整文件覆盖掉主题、字体等原有项。

课内五条关键设置：

```jsonc
{
    "python.analysis.typeCheckingMode": "basic",
    "editor.formatOnSave": true,
    "editor.rulers": [88, 120],
    "notebook.output.scrolling": true,
    "files.autoSave": "afterDelay"
}
```

为何重要：

- **Type checking on basic**：运行前抓住错误参数类型，节省张量形状不匹配、API 参数写错的调试时间。  
- **Format on save**：不用再想排版，交给 Black。  
- **Rulers at 88 and 120**：Black 在 88 列换行；120 标出 docstring 与注释是否过长。  
- **Notebook output scrolling**：训练循环可打印几千行；不开滚动，输出面板会撑爆。  
- **Auto-save**：人会忘记保存；训练脚本会跑到磁盘上的旧代码。自动保存避免这件事。官方默认 `files.autoSave` 为 `off`，必须显式保存（macOS `Cmd+S`）。`afterDelay` 的默认延迟是 1000 ms。本课把延迟写成 `files.autoSaveDelay: 1000`，与该默认一致。

完整 `code/vscode/settings.json`：

```json
{
    "python.analysis.typeCheckingMode": "basic",
    "python.analysis.autoImportCompletions": true,
    "python.analysis.inlayHints.functionReturnTypes": true,
    "python.analysis.inlayHints.variableTypes": false,

    "[python]": {
        "editor.defaultFormatter": "ms-python.black-formatter",
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
            "source.organizeImports": "explicit"
        }
    },

    "black-formatter.args": ["--line-length", "88"],

    "ruff.lint.run": "onSave",

    "editor.rulers": [88, 120],
    "editor.tabSize": 4,
    "editor.insertSpaces": true,
    "editor.renderWhitespace": "trailing",
    "editor.bracketPairColorization.enabled": true,
    "editor.stickyScroll.enabled": true,
    "editor.minimap.enabled": false,

    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000,
    "files.trimTrailingWhitespace": true,
    "files.insertFinalNewline": true,
    "files.exclude": {
        "**/__pycache__": true,
        "**/.ipynb_checkpoints": true,
        "**/*.pyc": true,
        "**/.pytest_cache": true,
        "**/.mypy_cache": true,
        "**/.ruff_cache": true
    },

    "notebook.output.scrolling": true,
    "notebook.output.textLineLimit": 500,
    "notebook.cellToolbarLocation": "right",

    "terminal.integrated.scrollback": 10000,
    "terminal.integrated.fontSize": 13,
    "terminal.integrated.defaultProfile.osx": "zsh",
    "terminal.integrated.defaultProfile.linux": "bash",

    "git.autofetch": true,
    "git.confirmSync": false,
    "gitlens.codeLens.enabled": false,

    "search.exclude": {
        "**/.venv": true,
        "**/node_modules": true,
        "**/__pycache__": true,
        "**/dist": true,
        "**/*.egg-info": true
    }
}
```

其余键各自做什么：

| 键 | 作用 |
|----|------|
| `python.analysis.autoImportCompletions` | 补全时提供自动 import。官方默认 `false`，本课打开 |
| `inlayHints.functionReturnTypes` | 在函数旁内联显示返回类型。官方默认 `false` |
| `inlayHints.variableTypes` | 变量类型内联提示；本课关闭，减少视觉噪音 |
| `[python].editor.defaultFormatter` | Python 文件默认用 Black |
| `[python].editor.formatOnSave` | Python 文件保存时格式化 |
| `source.organizeImports`: `explicit` | 整理 import 作为保存时代码动作；`explicit` 表示按显式保存动作触发，而不是把「整理 import」理解成 Black 排版的一部分 |
| `black-formatter.args` | 传给 Black 的参数，行宽 88 |
| `ruff.lint.run`: `onSave` | 保存时跑 Ruff lint |
| `editor.tabSize` / `insertSpaces` | 缩进 4，用空格 |
| `editor.renderWhitespace`: `trailing` | 只显示行尾空白，便于发现多余空格 |
| `bracketPairColorization` | 括号配对着色 |
| `stickyScroll` | 滚动时把当前作用域标题粘在编辑器顶部 |
| `editor.minimap.enabled`: `false` | 关掉右侧缩略图，把横向空间留给代码。官方默认 minimap 为开启 |
| `files.trimTrailingWhitespace` | 保存时删除行尾空白 |
| `files.insertFinalNewline` | 保存时保证文件末尾有换行 |
| `notebook.cellToolbarLocation`: `right` | 单元格工具条放在右侧 |
| `git.autofetch`: `true` | 后台自动 fetch。官方文档：编辑器窗口里该设置默认关闭；fetch 只下载提交，不自动 merge |
| `git.confirmSync`: `false` | 同步时不再弹出确认 |
| `gitlens.codeLens.enabled`: `false` | 关掉 GitLens 行内 CodeLens，减少编辑器上方的附加文字 |

**补充（Cursor 类型检查）：** 若界面上的 Type Checking 仍显示关闭，在 Cursor 用户设置中确认基于 Pyright 的分析模式已设为 `basic`。本课验收标准是：带类型标注的函数，把错误类型的实参传进去时，编辑期出现诊断；悬停调用处能看到签名。

### Step 4：集成终端

课内设置：

```jsonc
{
    "terminal.integrated.defaultProfile.osx": "zsh",
    "terminal.integrated.defaultProfile.linux": "bash",
    "terminal.integrated.fontSize": 13,
    "terminal.integrated.scrollback": 10000
}
```

快捷键（与官方 Terminal Basics 一致）：

| 动作 | macOS | Linux/Windows |
|------|-------|---------------|
| 开关终端 | `` Ctrl+` `` | `` Ctrl+` `` |
| 新终端 | `` Ctrl+Shift+` `` | `` Ctrl+Shift+` `` |
| 分屏 | `Cmd+\` | `Ctrl+Shift+5` |

分屏用途：一块跑训练脚本，一块执行 `nvidia-smi -l 1` 或 `watch -n 1 nvidia-smi`。`-l 1` 表示大约每秒刷新一次。Apple Silicon 或无 NVIDIA 的机器没有这张表；仍要会分屏，并说清命令意图。

验收：打开集成终端，提示符能看出当前 shell；再分屏，窗口里出现两块终端。

### Step 5：Remote SSH

官方连接顺序（与课内四步对齐，并补上官方要求的「先在终端验证 ssh」）：

1. 安装 Remote SSH 扩展（Step 2）。  
2. 在普通终端执行 `ssh user@hostname`，确认能登录。  
3. 命令面板（macOS `Cmd+Shift+P`，Windows/Linux `Ctrl+Shift+P`）运行 **Remote-SSH: Connect to Host**。  
4. 输入 `user@your-gpu-box-ip`（或 config 里的别名）。  
5. 编辑器在远程安装 VS Code Server。连上后窗口可能先是空的；用 **File > Open Folder** 打开远程目录。状态栏显示主机名。

课内把「命令面板 → Connect to Host → 输入 user@ip → 自动安装 server」写成四步；官方把「先 `ssh` 通」放在最前，Hint Ex4 同样要求先让终端 SSH 成功。两边一起做。

免密：

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
ssh-copy-id user@your-gpu-box-ip
```

`ssh-keygen` 生成密钥对；`-t ed25519` 指定算法；`-C` 是注释，常用邮箱。`ssh-copy-id` 把**公钥**追加到服务器对应用户的 `authorized_keys`。私钥不要上传、不要发到聊天里。

没有远程 GPU 机时：把上述步骤、config 字段、以及「状态栏出现主机名」写成书面验收，不要假装已经连上。

---

## Alternatives

### Cursor

[cursor.com](https://cursor.com) 是带内置 AI 代码生成的 VS Code 分支。同一扩展生态、同一设置格式。使用 Cursor 时，本课全部步骤仍然适用：导入同一份 `settings.json` 与 `extensions.json`。适合希望保留 VS Code 工作流、同时使用内置 AI 辅助的人。

### Windsurf

课内：[windsurf.com](https://windsurf.com) 是另一款 AI 优先的 VS Code 分支；同样同一扩展、同一设置格式、同样支持 Remote SSH。  
**补充（站点现状）：** 该域名当前展示产品名为 **Devin Desktop**，并写明这是 Windsurf 的新名称；扩展、设置、进行中的工作随更新保留。取舍结论不变：仍是 VS Code 体系上的 AI 编辑器，本课设置与扩展逻辑继续适用。

### Vim / Neovim

已经使用 Vim 或 Neovim 并且效率足够，可以留下。AI Python 工作的最低配置：

- **pyright** 或 **pylsp**：类型检查（Mason 或手动安装）  
- **nvim-lspconfig**：接入语言服务器  
- **jupyter-vim** 或 **molten-nvim**：类 notebook 执行  
- **telescope.nvim**：搜文件与符号  
- **none-ls.nvim** 配合 black 与 ruff：格式化与 lint  

若现在还不会 Vim，现在不要开始。学习曲线会和学 AI 工程抢时间。用 VS Code（或本课已说明可沿用同一套设置的 Cursor）。

---

## Use It

配好后的日常五步：

1. 在编辑器中打开项目文件夹；有 GPU 机时先 Remote SSH 连上再打开。  
2. 在编辑器里写 Python：有补全、类型提示、行内报错。  
3. 用 Jupyter 扩展在编辑器内跑 notebook。  
4. 用集成终端跑训练脚本、`uv pip install`、盯 GPU。  
5. 提交前用 GitLens 查看本次改动。

---

## Exercises

1. 安装 VS Code，以及 Step 2 列出的全部扩展。  
2. 把本课 `settings.json` 复制进编辑器配置。  
3. 打开 Python 文件，确认 Pylance 显示类型提示，且 Black 在保存时格式化。  
4. 若能访问远程机器，配置 Remote SSH 并打开其上的文件夹。

### Hints

**Exercise 1.** 按 Step 2 表格安装，或对 `code/vscode/extensions.json` 里每个 ID 执行 `code --install-extension <id>`。然后运行 `code --list-extensions`，逐项对照文件。

**Exercise 2.** 打开 Settings > Open Settings (JSON)，把 `code/vscode/settings.json` 的内容合并进去。已有设置则合并键并保持合法 JSON；损坏的文件会被标红线。

**Exercise 3.** 写一个带类型标注的函数，悬停其调用处；Pylance 应显示推断类型。在一行里故意多打空格并保存；Black 必须在保存时把该行排回去。最小例子：

```python
def add(a: int, b: int) -> int:
    return a + b

add(1, 2)
```

悬停 `add(1, 2)` 应能看到参数与返回类型。把调用改成 `add(  1,  2 )` 再保存，应回到 `add(1, 2)`。若传入 `add("1", 2)`，在 `typeCheckingMode` 为 `basic` 时应出现类型诊断。

**Exercise 4.** 先把服务器写入 `~/.ssh/config`，并确认终端里 `ssh <host>` 成功。再用 Remote SSH 连接；当编辑器在远程机器上运行时，状态栏显示主机名。

---

## 常见坑

| 现象 | 原因 | 处理 |
|------|------|------|
| 打开 `.py` 没有补全、没有类型波浪线 | 未装 Python / Pylance（或分支上的对等语言服务器）；编辑器退回文本框 | 安装扩展并重载窗口；用缺右括号的一行确认诊断回路 |
| `Cmd+,` 打开的是图形设置页，改不到 JSON | 图形页与 JSON 是两个入口 | 命令面板运行 **Open User Settings (JSON)** |
| 保存后空格还在 | `formatOnSave` 未开，或默认格式化工具不是 Black | 检查 `[python]` 段与用户设置；对 `.py` 保存再看 |
| 改了 `settings.json` 后编辑器行为不变，文件出现红线 | JSON 不合法（缺逗号、多注释） | 按红线修好；合并时不要留下残缺括号 |
| 运行 `python3 script.py` 后文件树没有 `__pycache__` | 作为主脚本运行不一定写 bytecode 缓存；`python3 -m py_compile` 会写 | 需要观察缓存时用 `py_compile`；`files.exclude` 只藏视图 |
| notebook 输出把页面撑得很长 | 未开 `notebook.output.scrolling` | 设为 `true`，并保留 `textLineLimit: 500` |
| 改完代码，终端跑出来的仍是旧结果 | 忘记保存；磁盘上仍是旧文件 | 打开 `files.autoSave: afterDelay` |
| Remote SSH 连不上 | 终端 `ssh` 本身就不通，或密钥/用户名不对 | 先让 `ssh user@host` 成功，再走 Connect to Host |
| 无 NVIDIA 却执行 `nvidia-smi` 报找不到命令 | 本机没有 NVIDIA 驱动与工具 | 分屏仍可练；GPU 监控换到有卡的机器上做 |

---

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| LSP | "Autocomplete engine" | Language Server Protocol: a standard for editors to get type info, completions, and diagnostics from a language-specific server |
| Pylance | "The Python plugin" | Microsoft's Python language server using Pyright for type checking and IntelliSense |
| Remote SSH | "Working on the server" | VS Code extension that runs a lightweight server on a remote machine and streams the UI to your local editor |
| Format on save | "Auto-prettier" | The editor runs a formatter (Black, Ruff) every time you save, so code style is always consistent |

---

## Checklist

1. 什么是语言服务器协议（LSP）？  
2. 团队项目里，为什么保存时自动格式化有用？  
3. 哪个扩展能让你把远程 GPU 机上的代码当成本地一样编辑？  
4. 做 AI 时为什么要打开 `notebook.output.scrolling`？  
5. 把 `python.analysis.typeCheckingMode` 设成 `basic` 会怎样？  
6. 编辑器五层从底到顶是哪五层？缺第 3 层时会出现什么？  
7. `files.exclude` 与 `search.exclude` 各藏什么？磁盘上的 `__pycache__` 还在不在？  
8. Cursor、Windsurf、Neovim 各适合什么人？用 Cursor 时本课哪些步骤仍然要做？

对应 `quiz.json`：第 1–2 题为课前概念，第 3–5 题为课后验收。第 6–8 题覆盖本课 Objectives 与 Alternatives，正文已给出判断依据。

---

## 边界

本课覆盖：VS Code 安装与 `code` PATH、八个必要扩展与完整 `extensions.json`、五条关键设置与完整 `settings.json`、集成终端与分屏、Remote SSH 与密钥/config、三家编辑器取舍、Use It 五步、四道练习与 quiz。  
本课不覆盖：从零学习 Vim 键位、自建语言服务器、Dev Containers 深挖（`remote-containers` 只确认推荐列表中有该 ID）、云 GPU 厂商开户流程。无远程机时 Exercise 4 以书面步骤验收；无 NVIDIA 时只验收分屏与命令意图。

---

## References

- 上游全文：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/08-editor-setup/docs/en.md)  
- [VS Code User and workspace settings](https://code.visualstudio.com/docs/configure/settings)  
- [VS Code Basic editing](https://code.visualstudio.com/docs/editing/codebasics)（Auto Save、Search 继承 `files.exclude`）  
- [VS Code Terminal Basics](https://code.visualstudio.com/docs/terminal/basics)  
- [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh)  
- [Python settings reference](https://code.visualstudio.com/docs/python/settings-reference)（`typeCheckingMode`）  
- [Editing Python in VS Code](https://code.visualstudio.com/docs/python/editing)（Pylance / Pyright）  
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)  
- [OpenSSH ssh_config · ForwardAgent](https://man.openbsd.org/ssh_config)  
- Figure `s0-lsp-roundtrip`：上游课页 / `site/figures-setup.js`  
