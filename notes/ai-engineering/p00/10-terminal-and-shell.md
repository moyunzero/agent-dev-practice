# Terminal & Shell：管道滤日志、tmux 留现场、SSH 传文件

> The terminal is where AI engineers live. Get comfortable here.  
> —— 上游课首题记（[Terminal & Shell · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 10 · Terminal & Shell** 全文：Learning Objectives → Problem → Concept mermaid → figure `s0-shell-pipeline` → Build Step 1–8 → Use It → Exercises / Hints → Key Terms，并纳入 `quiz.json` 与 `code/shell_aliases.sh` 全文。本课无 Ship It、无 `outputs/`、无 Further Reading、无 Common Mistakes 专节。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Learn |
| Languages | -- |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~35 minutes |
| 课目录 | [10-terminal-and-shell](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/10-terminal-and-shell) |
| 互动课页 | [terminal-and-shell](https://aiengineeringfromscratch.com/learn/setup-and-tooling/terminal-and-shell) |
| 可跑切片 | [tracks/…/10-terminal-and-shell](../../../tracks/ai-engineering/p00-setup-and-tooling/10-terminal-and-shell/) |

读完应能：用管道、重定向和 `grep` 处理训练日志；建可 detach / reattach 的多窗格 tmux 会话；用 `htop`、`nvtop`、`nvidia-smi` 看系统和 GPU；用 SSH、`scp`、`rsync` 在本地和远程之间传文件。

命令以课内 `docs/en.md` 与 `code/shell_aliases.sh` 为准。`tmux`、OpenSSH（`ssh` / `scp` / `ssh -L` / `~/.ssh/config`）、`rsync`、`pkill`、`tar` 的开关对齐本机手册。凡标注「补充」的段落，均为本机平台对照或官方文档核对，**不冒充上游原文**。

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Use piping, redirects, and `grep` to filter and process training logs from the command line | 能从训练日志计数、抽出 loss、边跑边滤 `ERROR`；能分清 `>` `>>` `2>` `2>&1` `\|` |
| 2 | Create persistent tmux sessions with multiple panes for concurrent training and GPU monitoring | 能建命名会话、横分/竖分、换格、detach、`tmux ls`、attach、kill；离开后再接回，窗格里的程序仍在跑 |
| 3 | Monitor system and GPU resources with `htop`, `nvtop`, and `nvidia-smi` | 能用 `htop` 搜索、按列排序、看树、打开信号菜单；有 NVIDIA 才跑 GPU 命令；无卡时能认出 `command not found` |
| 4 | Transfer files between local and remote machines using SSH, `scp`, and `rsync` | 能讲清 `ssh user@host`、`-i`、双向 `scp`、`rsync -avz`、`-L` 端口转发和 `Host gpu`；无远程机时用 `ssh -G gpu` 验收配置 |

---

## 零基础名词表

动手之前先建立上下文。每个词按「是什么 / 本文干什么 / 怎么区分」写。

### Terminal 与 Shell

**是什么：** 终端是你看见的窗口；Shell 是窗口里解释命令的程序，常见 `bash`、`zsh`、`fish`。  
**本文干什么：** 训练、盯 GPU、追日志、SSH、管环境都从这里发出。先跑 `echo $SHELL` 看自己用的是哪一种。  
**怎么区分：** 关掉窗口不等于「命令解释器换了一种」。Key Terms 写明：人们说 terminal，实际干活的是 shell。

### Pipe（管道）`|`

**是什么：** 把左边命令的 stdout 交给右边命令的 stdin。中间不落临时文件。  
**本文干什么：** figure 里日志从「每一行」收窄成「只含 loss 的行」，再收窄成一个数字。  
**怎么区分：** `|` 连接两个命令；`>` 把输出写进文件。`cat train.log | grep loss | wc -l` 是在数行，不是把结果存盘。

### Redirect（重定向）

**是什么：** 改 stdout / stderr 的去向。`>` 覆盖写 stdout；`>>` 追加 stdout；`2>` 只写 stderr；`2>&1` 把 stderr 送到 stdout 当前去向。  
**本文干什么：** `python train.py > output.log 2> errors.log` 分文件；`python train.py > train_full.log 2>&1` 合成一个文件。  
**怎么区分：** `2>&1` 必须写在已经改过 stdout 去向之后，错误才会跟着进同一个文件。只写 `> output.log` 时，错误仍可能出现在终端。

### `&`、PID、`nohup`

**是什么：** `&` 把命令放到后台，输出仍打到当前终端。PID 是每个运行中进程的编号。`nohup` 让命令不受 hangup 信号影响。  
**本文干什么：** 短任务用 `&`；需要关窗口后继续、但不必接回现场时用 `nohup`。超过几分钟的训练，课内要求用 tmux。  
**怎么区分：** `command &` 关终端默认不存活；`nohup command &` 能存活，但不能重新接回交互现场；tmux 两者都能。

### tmux

**是什么：** terminal multiplexer。一个窗口里跑多个终端会话，并能脱离后再接回来。  
**本文干什么：** Phase 3 起每次训练都用。典型会话：一格跑训练，一格跑 `watch -n1 nvidia-smi`，一格跑 `tail -f` 滤日志。  
**怎么区分：** detach（`Ctrl+B` 再 `d`）只断开当前终端，会话继续；`tmux kill-session` 才销毁会话。`nohup` 做不到接回现场。

### `htop`、`nvtop`、`nvidia-smi`

**是什么：** `htop` 看整机 CPU、内存和进程。`nvidia-smi` 是 NVIDIA 驱动提供的 GPU 管理工具。`nvtop` 是面向 GPU 的交互监视器。  
**本文干什么：** 训练变慢或 OOM 时先看是整机内存还是显卡。课内 `htop` 键：`F6` 或 `>` 排序，`F5` 树状，`F9` 杀进程，`/` 按名字搜。  
**怎么区分：** 整机内存用 `htop`，不要拿 `nvidia-smi` 代替。没有 NVIDIA 驱动时，GPU 命令会 `command not found`，这表示程序不存在，不是「利用率为 0」。

### SSH、`scp`、`rsync`

**是什么：** SSH（Secure Shell）是在远程机器上跑命令的加密协议。`scp` 在主机之间拷文件。`rsync` 把目标目录与源对齐。  
**本文干什么：** 租云 GPU 时用 SSH 登录；`scp` 传单个检查点或指标文件；`rsync -avz` 同步整个数据目录。  
**怎么区分：** `ssh user@host` 成功后，后续命令在远程执行。`scp` / `rsync` 跑完仍回到本机提示符。`ssh -G gpu` 只打印将使用的配置，并不登录。

### `ssh -L` 与 `~/.ssh/config`

**是什么：** `-L` 把本机某个端口经加密通道转到远端一侧的主机和端口。`~/.ssh/config` 给主机起短名字，并写上真实地址、用户和密钥。  
**本文干什么：** `ssh -L 8888:localhost:8888 user@gpu-box-ip` 之后，本机浏览器打开 `localhost:8888` 看远端 Jupyter / TensorBoard。写好 `Host gpu` 后可直接 `ssh gpu`。  
**怎么区分：** `-L` 中间的 `localhost` 是从**远程那台机器自己**看出去的地址。`Host gpu` 里的 `gpu` 是本地短名字，真正连接的是 `HostName`。

---

## The Problem

你会在终端里待得比在编辑器里更久：训练、盯 GPU、追日志、SSH、管环境。这里慢，别处也慢。

本课只讲 AI 工作需要的终端技能。不讲 Unix 史，不深挖 Bash 脚本。

---

## The Concept

```mermaid
graph TD
    subgraph tmux["tmux session: training"]
        subgraph top["Top row"]
            P1["Pane 1: Training run<br/>python train.py<br/>Epoch 12/100 ..."]
            P2["Pane 2: GPU monitor<br/>watch -n1 nvidia-smi<br/>GPU: 78% | Mem: 14/24G"]
        end
        P3["Pane 3: Logs + experiments<br/>tail -f logs/train.log | grep loss"]
    end
```

三件事同时跑，只用一个终端。你可以 detach，回家，再 SSH 回来 reattach，训练继续跑。

### figure `s0-shell-pipeline`

图题：**PIPES NARROW THE STREAM**。每个命令读取上一个命令的输出，再交出更少的内容。

```text
tail -f train.log          every line
        |
        v
grep loss                  不含 loss 的行丢掉
        |
        v
awk '{print $8}'           只留下第 8 列，示例 0.342
```

主张：管道把上一命令的 stdout 交给下一命令的 stdin。日志洪流变成可盯、可画的数字序列。

**补充：** 本机练习日志若字段位置不同，抽最后一列用 `awk '{print $NF}'`。图用 `$8`，意思仍是「只留那个数字」。

---

## Build It

假定已克隆上游课仓。工作目录：

```bash
cd phases/00-setup-and-tooling/10-terminal-and-shell
```

### Step 1: Know your shell

```bash
echo $SHELL
```

多数系统是 `bash` 或 `zsh`。本课命令两边都能用。

走动：

```bash
cd ~/projects/ai-engineering-from-scratch
pwd
ls -la
```

历史：`Ctrl+R` 搜旧命令，再按一次换下一条匹配。清屏：`clear` 或 `Ctrl+L`。取消：`Ctrl+C`。暂停：`Ctrl+Z`，再用 `fg` 拉回。

**补充：** `Ctrl+C` 结束当前命令。`Ctrl+Z` 只是停住，进程还在，要用 `fg` 才继续。

### Step 2: Piping and redirects

管道把命令接起来，用来处理日志、过滤输出、串工具。

```bash
# Count how many times "loss" appears in a log
cat train.log | grep "loss" | wc -l

# Extract just the loss values from training output
grep "loss:" train.log | awk '{print $NF}' > losses.txt

# Watch a log file update in real time, filtering for errors
tail -f train.log | grep --line-buffered "ERROR"

# Sort experiments by final accuracy
grep "final_accuracy" results/*.log | sort -t= -k2 -n -r

# Redirect stdout and stderr to separate files
python train.py > output.log 2> errors.log

# Redirect both to the same file
python train.py > train_full.log 2>&1
```

| Symbol | What it does |
|--------|-------------|
| `>` | Write stdout to file (overwrite) |
| `>>` | Append stdout to file |
| `2>` | Write stderr to file |
| `2>&1` | Send stderr to same place as stdout |
| `\|` | Send stdout of one command as stdin to the next |

`--line-buffered` 让匹配到的行马上显示，适合 `tail -f` 这种还在增长的输入。

### Step 3: Background processes

训练要跑几个小时。你不会想一直开着同一个终端窗口。

```bash
# Run in background (output still goes to terminal)
python train.py &

# Run in background, immune to hangup (closing terminal won't kill it)
nohup python train.py > train.log 2>&1 &

# Check what's running in background
jobs
ps aux | grep train.py

# Bring a background job to foreground
fg %1

# Kill a background process
kill %1
# or find its PID and kill that
kill $(pgrep -f "train.py")
```

| Method | Survives terminal close? | Can reattach? |
|--------|-------------------------|---------------|
| `command &` | No | No |
| `nohup command &` | Yes | No (check log file) |
| `screen` / `tmux` | Yes | Yes |

关掉启动进程的终端时，进程默认收到 `SIGHUP` 并结束。超过几分钟，用 tmux。`screen` 在本课只作为同类工具出现在这张表里。

### Step 4: tmux

tmux 能建持久会话和多窗格。课内称它是管理训练最有用的工具。

```bash
# Install
# macOS
brew install tmux
# Ubuntu
sudo apt install tmux

# Start a named session
tmux new -s training

# Split horizontally
# Ctrl+B then "

# Split vertically
# Ctrl+B then %

# Navigate between panes
# Ctrl+B then arrow keys

# Detach (session keeps running)
# Ctrl+B then d

# Reattach
tmux attach -t training

# List sessions
tmux ls

# Kill a session
tmux kill-session -t training
```

典型 AI 工作流：

```bash
tmux new -s train

# Pane 1: start training
python train.py --epochs 100 --lr 1e-4

# Ctrl+B, " to split, then run GPU monitor
watch -n1 nvidia-smi

# Ctrl+B, % to split vertically, tail the logs
tail -f logs/experiment.log

# Now detach with Ctrl+B, d
# SSH out, go get coffee, come back
# tmux attach -t train
```

状态栏里，方括号中的名字是会话名。`Ctrl+B` 是前缀键：先按它，再按第二个键。`"` 把**当前窗格**分成上下；`%` 分成左右。方向键只移动焦点，不会把刚才那条命令送到别的窗格。

**补充：** 输入法若处于拼音状态，`"` 和 `%` 可能打成别的字符，tmux 会弹出 `index` 或 `key` 提示。先切到英文再按。本机若 `F5` 在 `htop` 里无反应，见 Step 5。

### Step 5: Monitoring with htop and nvtop

```bash
# System processes (better than top)
htop

# GPU processes (if you have NVIDIA GPU)
# Install: sudo apt install nvtop (Ubuntu) or brew install nvtop (macOS)
nvtop

# Quick GPU check without nvtop
nvidia-smi

# Watch GPU usage update every second
watch -n1 nvidia-smi

# See which processes are using the GPU
nvidia-smi --query-compute-apps=pid,name,used_memory --format=csv
```

`htop` 键：

- `F6` 或 `>` 按列排序（按内存找泄漏）
- `F5` 切换树状视图（看子进程）
- `F9` 杀进程
- `/` 按进程名搜索

**补充：** `/` 是增量搜索：整张表还在，高亮跳到匹配行，不是把不匹配的行藏起来。`F9` 先打开信号菜单，第一项常见为默认信号。macOS 上若 `F5` / `Fn+F5` 无反应，手册里的树状切换键是 `t`。Apple Silicon 机器通常没有 NVIDIA：`nvidia-smi`、`nvtop`、`watch -n1 nvidia-smi` 会得到 `command not found`（退出码 127）。先装课内点名的工具，再对照这条失败，不要把「找不到命令」读成「GPU 空闲」。

### Step 6: SSH for remote GPU boxes

租云 GPU（Lambda、RunPod、Vast.ai）时，用 SSH 连接。

```bash
# Basic connection
ssh user@gpu-box-ip

# With a specific key
ssh -i ~/.ssh/my_gpu_key user@gpu-box-ip

# Copy files to remote
scp model.pt user@gpu-box-ip:~/models/

# Copy files from remote
scp user@gpu-box-ip:~/results/metrics.json ./

# Sync a whole directory (faster for many files)
rsync -avz ./data/ user@gpu-box-ip:~/data/

# Port forward (access remote Jupyter/TensorBoard locally)
ssh -L 8888:localhost:8888 user@gpu-box-ip
# Now open localhost:8888 in your browser

# SSH config for convenience
# Add to ~/.ssh/config:
# Host gpu
#     HostName 192.168.1.100
#     User ubuntu
#     IdentityFile ~/.ssh/gpu_key
#
# Then just:
# ssh gpu
```

手册要点（补充，对齐 OpenSSH）：

- `ssh` 的目的地写作 `[user@]hostname`。连上之后，你敲的命令在远程机器上执行。
- `-i identity_file` 指定公钥登录用的身份文件，通常是私钥。`user` 仍由 `@` 前面那段指定。
- `scp` 的远程路径写作 `[user@]host:[path]`。带冒号的一侧是远程。拷完后 shell 仍在本机。
- 本机 `rsync` 可能是 `openrsync`。`-a` 是归档模式，手册写作 `-Dgloprt` 的缩写，包含递归以及尽量保留权限、时间等。`-v` 列出正在传的文件。`-z` 在传输时压缩。
- 源路径以 `/` 结尾时，只同步目录**里面**的内容；写成 `./data` 而没有斜杠时，会把 `data` 这个目录本身送过去，远端容易变成 `~/data/data/`。
- `-L 8888:localhost:8888`：本机听 8888；中间的 `localhost` 从远程机器看；后面的 8888 是远端 Jupyter 实际端口。这条 SSH 必须保持连着。
- 配置关键字不区分大小写。`HostName` 与手册里的 `Hostname` 都能认。`ssh -G gpu` 会在算完 `Host` / `Match` 后打印配置并退出。

没有可达的云主机时，不要假装已经登上 GPU 机器。练习 4 用 `localhost` 和本机用户名写配置，再用 `ssh -G gpu` 验收。只有服务器可达且接受你的密钥时，才运行 `ssh gpu`。

### Step 7: Useful aliases for AI work

把下面这行加进 `~/.bashrc` 或 `~/.zshrc`，或只拷你需要的行：

```bash
source phases/00-setup-and-tooling/10-terminal-and-shell/code/shell_aliases.sh
```

路径必须指向真实文件。从家目录或仓库根目录 `source` 时，相对路径会对不上；写成绝对路径更稳。`source` 让**当前 shell** 读入文件。文件只躺在磁盘上、却没有加载，当前终端不会认识这些短名字。

课内点名的四条：

```bash
# GPU status at a glance
alias gpu='nvidia-smi --query-gpu=index,name,utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv,noheader'

# Kill all Python training processes
alias killtraining='pkill -f "python.*train"'

# Quick virtual environment activate
alias ae='source .venv/bin/activate'

# Watch training loss
alias watchloss='tail -f logs/*.log | grep --line-buffered "loss"'
```

`gpu` 一眼打出编号、名称、利用率、显存、温度。`killtraining` 用 `pkill -f` 按完整命令行匹配 `python.*train`，范围宽，只应对自己的训练进程使用。`ae` 激活**当前目录**的 `.venv`。`watchloss` 盯 `logs/*.log` 里带 `loss` 的新行。

完整脚本如下。Step 7 的摘录不能代替全文。

```bash
#!/usr/bin/env bash
#
# Shell aliases and functions for AI development.
# Source this from your ~/.bashrc or ~/.zshrc:
#   source /path/to/shell_aliases.sh

# --- GPU ---

alias gpu='nvidia-smi --query-gpu=index,name,utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv,noheader'
alias gpuwatch='watch -n1 nvidia-smi'
alias gpumem='nvidia-smi --query-gpu=memory.used,memory.total --format=csv,noheader'
alias gpuprocs='nvidia-smi --query-compute-apps=pid,name,used_memory --format=csv'

# --- Training control ---

alias killtraining='pkill -f "python.*train"'

killtrain() {
    if [ -z "$1" ]; then
        pkill -f "python.*train"
        echo "Killed all python training processes"
    else
        pkill -f "$1"
        echo "Killed processes matching: $1"
    fi
}

# --- Virtual environments ---

alias ae='source .venv/bin/activate'
alias de='deactivate'
alias mkvenv='python -m venv .venv && source .venv/bin/activate'
alias uvvenv='uv venv && source .venv/bin/activate'

# --- Log watching ---

alias watchloss='tail -f logs/*.log | grep --line-buffered "loss"'
alias watchacc='tail -f logs/*.log | grep --line-buffered "accuracy\|acc"'
alias watcherr='tail -f logs/*.log | grep --line-buffered "ERROR\|error\|Exception"'

taillog() {
    local pattern="${1:-loss}"
    tail -f logs/*.log 2>/dev/null | grep --line-buffered "$pattern"
}

# --- Disk space (training data fills disks fast) ---

alias diskuse='df -h .'
alias bigfiles='find . -type f -size +100M | xargs du -h 2>/dev/null | sort -rh | head -20'
alias bigmodels='find . \( -name "*.pt" -o -name "*.pth" -o -name "*.safetensors" -o -name "*.ckpt" -o -name "*.bin" \) | xargs du -h 2>/dev/null | sort -rh | head -20'

# --- Quick environment checks ---

alias checkgpu='python -c "import torch; print(f\"CUDA: {torch.cuda.is_available()}\"); print(f\"Device: {torch.cuda.get_device_name(0)}\") if torch.cuda.is_available() else None"'
alias checkcuda='env | grep -i cuda'
alias checkenv='python --version && pip --version && python -c "import torch; print(f\"PyTorch {torch.__version__}, CUDA {torch.cuda.is_available()}\")" 2>/dev/null'

# --- tmux shortcuts ---

alias ta='tmux attach -t'
alias tls='tmux ls'
alias tn='tmux new -s'
alias tk='tmux kill-session -t'

trainenv() {
    local name="${1:-train}"
    tmux new-session -d -s "$name"
    tmux split-window -h -t "$name"
    tmux split-window -v -t "$name"
    tmux send-keys -t "$name:0.1" 'watch -n1 nvidia-smi' C-m
    tmux send-keys -t "$name:0.2" 'htop' C-m
    tmux select-pane -t "$name:0.0"
    tmux attach -t "$name"
}

# --- SSH helpers ---

syncto() {
    if [ -z "$1" ] || [ -z "$2" ]; then
        echo "Usage: syncto <host> <remote_path> [local_path]"
        echo "Example: syncto gpu ~/data ./data"
        return 1
    fi
    local host="$1"
    local remote="$2"
    local local_path="${3:-.}"
    rsync -avz --progress "$local_path" "${host}:${remote}"
}

syncfrom() {
    if [ -z "$1" ] || [ -z "$2" ]; then
        echo "Usage: syncfrom <host> <remote_path> [local_path]"
        echo "Example: syncfrom gpu ~/results ./results"
        return 1
    fi
    local host="$1"
    local remote="$2"
    local local_path="${3:-.}"
    rsync -avz --progress "${host}:${remote}" "$local_path"
}

# --- Experiment management ---

newexp() {
    local name="${1:-experiment}"
    local dir="experiments/${name}_$(date +%Y%m%d_%H%M%S)"
    mkdir -p "$dir/logs" "$dir/checkpoints" "$dir/configs"
    echo "Created experiment directory: $dir"
    echo "$dir"
}

lastexp() {
    ls -dt experiments/*/ 2>/dev/null | head -1
}

# --- Model download helpers ---

hfdownload() {
    if [ -z "$1" ]; then
        echo "Usage: hfdownload <model_id> [filename]"
        echo "Example: hfdownload meta-llama/Llama-2-7b config.json"
        return 1
    fi
    local model="$1"
    local file="${2:-}"
    if [ -n "$file" ]; then
        wget "https://huggingface.co/${model}/resolve/main/${file}"
    else
        echo "Cloning full repo (use git-lfs)..."
        git lfs install
        git clone "https://huggingface.co/${model}"
    fi
}

# --- Process management ---

memhogs() {
    ps aux --sort=-%mem 2>/dev/null | head -11 || ps aux -m | head -11
}

psg() {
    ps aux | grep -v grep | grep -i "$1"
}
```

对照阅读：

| 名字 | 做什么 |
|------|--------|
| `gpuwatch` / `gpumem` / `gpuprocs` | 每秒刷新 `nvidia-smi`；只看显存；列出占卡进程 |
| `killtrain` | 无参数时等同按 `python.*train` 杀；有参数则按该模式杀 |
| `de` / `mkvenv` / `uvvenv` | 退出环境；`python -m venv` 后激活；`uv venv` 后激活。`&&` 保证创建失败就不激活 |
| `watchacc` / `watcherr` / `taillog` | `accuracy` 或 `acc`；`ERROR` / `error` / `Exception`；`taillog` 默认滤 `loss`，可传入别的词 |
| `diskuse` / `bigfiles` / `bigmodels` | `df -h .` 看当前目录所在磁盘；大于 100M 的文件取前 20；按模型后缀取前 20，无 100M 门槛 |
| `checkgpu` / `checkcuda` / `checkenv` | 用本机 Python 问 CUDA；`env \| grep -i cuda`；打印 Python / pip，并尝试打印 PyTorch 与 CUDA |
| `ta` / `tls` / `tn` / `tk` / `trainenv` | attach、list、new -s、kill-session。`trainenv` 默认会话名 `train`：后台新建，先左右分再在右侧上下分，向 `0.1` 送 `watch -n1 nvidia-smi`，向 `0.2` 送 `htop`，选中 `0.0` 后 attach |
| `syncto` / `syncfrom` | 参数顺序是 host、远端路径、可选本地路径（默认 `.`）。这和课内 `rsync -avz ./data/ user@host:~/data/` 的源/目标写法不同。缺前两个参数时打印用法并 `return 1` |
| `newexp` / `lastexp` | 默认名 `experiment`，目录形如 `experiments/<name>_<时间戳>/`，内含 `logs` `checkpoints` `configs`。`lastexp` 只列最近修改的一个实验目录 |
| `hfdownload` | 缺 model id 则失败；有文件名则 `wget` 单文件；否则 `git lfs install` 后 `git clone` 整仓 |
| `memhogs` / `psg` | 按内存列出进程。Linux 用 `--sort=-%mem`；macOS 的 `ps` 不认这个开关，会走 `ps aux -m`。`psg` 在 `ps aux` 里搜名字，并用 `grep -v grep` 去掉搜索命令自己那一行 |

**补充：** 脚本调用的是 `python`，不是 `python3`。若当前 shell 找不到 `python`，`mkvenv`、`checkgpu`、`checkenv` 会在第一步失败。`checkenv` 末尾的 `2>/dev/null` 只作用于最后那段 `python -c`；前面的 `python --version` 失败时，`&&` 会短路。`env | grep -i cuda` 没有输出，只说明环境变量名里没有 `cuda`，不能单独证明 CUDA 不可用。

加载后用下面命令确认：

```bash
source ~/.zshrc
type tls
```

成功时应看到类似 `tls is an alias for tmux ls`。无 NVIDIA 时运行 `gpu` 仍会 `command not found`，这与别名是否加载成功是两件事。

### Step 8: Common AI terminal patterns

```bash
# Run training, log everything, notify when done
python train.py 2>&1 | tee train.log; echo "DONE" | mail -s "Training complete" you@email.com

# Compare two experiment logs side by side
diff <(grep "accuracy" exp1.log) <(grep "accuracy" exp2.log)

# Find the largest model files (clean up disk space)
find . -name "*.pt" -o -name "*.safetensors" | xargs du -h | sort -rh | head -20

# Download a model from Hugging Face
wget https://huggingface.co/model/resolve/main/model.safetensors

# Untar a dataset
tar xzf dataset.tar.gz -C ./data/

# Count lines in all Python files (see how big your project is)
find . -name "*.py" | xargs wc -l | tail -1

# Check disk space (training data fills disks fast)
df -h
du -sh ./data/*

# Environment variable check before training
env | grep -i cuda
env | grep -i torch
```

- `tee` 把输出分成两路：一路写文件，一路仍显示在终端。只写 `> train.log 2>&1` 时，训练过程中终端看不到输出。
- `<(命令)` 是进程替换：先跑括号里的命令，再把输出临时当成文件交给 `diff`。上面这条比较的是两份日志里带 `accuracy` 的行，不是两份完整日志。
- Step 8 找最大模型的写法只含 `.pt` 和 `.safetensors`，最后同样 `head -20`。
- `wget` 下载 URL 指向的单个文件。要整仓时用脚本里的 `hfdownload` 无文件名分支。
- `tar xzf ... -C ./data/` 把内容解到 `./data/`。`-C` 不是把压缩包改名。
- `wc -l` 在多个文件后会多打一行 `total`，`tail -1` 留下的是总行数。
- `df -h` 看整块磁盘；`du -sh ./data/*` 看 `./data/` 下每一项各占多大。
- `mail` 取决于本机有没有邮件投递，点到即可。

**补充：** macOS 的 `tar` 在解开时会自动识别 gzip，手册写明此时 `-z` 会被忽略。课内仍写 `xzf`。`env | grep -i torch` 若无输出且退出码为 1，只说明环境变量名里没有 `torch`。

---

## Use It

| Tool | When you use it |
|------|----------------|
| tmux | Every training run (Phases 3+) |
| `tail -f` + `grep` | Monitoring training logs |
| `nohup` / `&` | Quick background tasks |
| `htop` / `nvtop` | Debugging slow training, OOM errors |
| SSH + `rsync` | Working on cloud GPUs |
| Piping + redirects | Processing experiment results |
| Aliases | Saving time on repetitive commands |

两小时训练、离开后再看三窗格现场：选 tmux。`nohup` 能让进程活着，接不回原来的窗格。

---

## Exercises

1. 安装 tmux，建一个三窗格会话，分别跑 `htop`、`watch -n1 date` 和一个 Python 脚本。Detach 再 attach。
2. 把 `code/shell_aliases.sh` 加进 shell 配置并 `source`。用 `alias` 或 `type <name>` 确认。
3. 用课内循环生成约 100 行的 `fake_train.log`，再用 `grep`、`tail`、`awk` 抽出 loss。
4. 为你能访问的服务器（或 `localhost`）写 SSH 配置。

生成假日志的课内命令：

```bash
for i in $(seq 1 100); do echo "epoch $i loss: $(echo "scale=4; 1/$i" | bc)"; sleep 0.1; done > fake_train.log
```

### Hints

**Exercise 1.** 从 `tmux new -s practice` 开始，用前缀 `Ctrl+B` 再加 `"` 与 `%` 分屏，用 `Ctrl+B` 加方向键换窗格，用 `Ctrl+B` 再 `d` 脱离，运行 `tmux ls`，再用 `tmux attach -t practice` 接回。三个程序都必须仍在运行。

第三格若粘贴多行 Python 卡在 `quote>`，先 `Ctrl+C`，再改用一行命令，例如：

```bash
python3 -c 'import time; [(print("tick", i, flush=True), time.sleep(1)) for i in range(10**9)]'
```

**补充：** 课内原文写的是 `python`。若当前环境只有 `python3`，用上面这条，意图仍是「第三格有一个持续打印的脚本」。

**Exercise 2.** 把 `code/shell_aliases.sh` 的行追加到 `~/.zshrc` 或 `~/.bashrc` 末尾，再对该文件运行 `source`。对其中一个新名字运行 `alias` 或 `type <name>`，确认 shell 已经认识它。改配置前先看现有内容，只追加本课需要的行。

**Exercise 3.** 先运行 `tail -5 fake_train.log` 看行格式。再用 `grep loss` 过滤，并用 `awk '{print $NF}'` 只打印最后一列。输出必须是 100 个越来越小的数。需要 `bc`；没有就先安装。

**Exercise 4.** 把课内 `Host gpu` 块复制进 `~/.ssh/config`，并把 `HostName` 和 `User` 改成你的服务器，或改成 `localhost` 与你的用户名。运行 `ssh -G gpu`，打印 SSH 将使用的设置。若有可达且接受你密钥的 SSH 服务器，再运行 `ssh gpu` 连接。

`ssh -G gpu` 成功时，应能看到与配置对应的 `host`、`user`、`hostname`、`identityfile`。这只说明将来会按这些设置去连，并不表示已经登录。课内示例密钥路径若本机并不存在，`-G` 仍可能打印出该路径；真要 `ssh gpu` 时才会在认证阶段失败。

---

## 新手向坑

| 现象 | 原因 | 处理 |
|------|------|------|
| `Ctrl+B` 再 `"` 后出现 `index` 或 `key` | 输入法把引号或百分号打成了别的字符 | 切到英文输入，按 Esc 离开提示，再按正确的第二个键 |
| `nvidia-smi: command not found` | 本机没有 NVIDIA 工具，不是 GPU 利用率为 0 | 用 `htop` 看整机；有卡的机器再跑课内 GPU 命令 |
| `source ~/.zshrc` 报 `no such file`，随后 `tls not found` | `source` 路径少了中间目录，别名文件没被读入 | 用 `find` 或从课目录核对真实路径后再 `source` |
| `rsync` 之后远端多出一层 `data/data` | 源路径写成了 `./data`，没有末尾 `/` | 要同步目录内容时写成 `./data/` |
| `checkenv` 只看到 `python: command not found` | 脚本调用 `python`；且 `2>/dev/null` 绑在最后一段，`&&` 已短路 | 先确认 `python` 或改用本机实际的解释器名字；不要以为重定向吞掉了第一段报错 |

---

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Shell | "The terminal" | The program that interprets your commands (bash, zsh, fish) |
| tmux | "Terminal multiplexer" | A program that lets you run multiple terminal sessions inside one window, and detach/reattach |
| Pipe | "The bar thing" | The `\|` operator that sends one command's output as input to another |
| PID | "Process ID" | A unique number assigned to every running process, used to monitor or kill it |
| nohup | "No hangup" | Runs a command immune to the hangup signal, so closing the terminal won't kill it |
| SSH | "Connecting to the server" | Secure Shell, an encrypted protocol for running commands on a remote machine |

---

## Checklist

1. 管道符 `|` 在 shell 命令里做什么？  
2. 关掉启动某个进程的终端之后，这个进程默认会怎样？  
3. 长时间训练时，tmux 相对 `nohup command &` 的关键好处是什么？  
4. `python train.py > output.log 2>&1` 做成了什么？  
5. 要从本机浏览器打开远程 GPU 机器 8888 端口上的 Jupyter，该用哪条命令？连上之后浏览器打开哪里？  
6. figure 里日志先经过哪三个命令，每一步少掉了什么？  
7. `scp` 和 `rsync` 各适合什么情况？`syncto gpu ~/data ./data` 三个参数分别是什么？

对应 `quiz.json`：第 1–2 题为课前概念，第 3–5 题为课后验收。第 6–7 题覆盖 figure 与传文件 / `syncto` 参数顺序，正文已给出判断依据。

---

## 边界

本课覆盖：认识 shell 与基础快捷键；管道与五种重定向符号；后台、`nohup`、PID；tmux 安装与会话操作；`htop` 与 GPU 监视命令；SSH / `scp` / `rsync` / `-L` / `~/.ssh/config`；`shell_aliases.sh` 全部别名与函数；Step 8 常用模式；Use It；四道练习与 Hints；Key Terms；quiz。  
本课不覆盖：Unix 历史、Bash 脚本深挖、真的租用云 GPU、把 `killtraining` 拿去结束本机无关进程。`screen` 只在对照表出现。`mail` 取决于本机邮件投递。无 NVIDIA、无远程机时，用失败现象和 `ssh -G` 验收，不假装已经看到 GPU 表或登上云主机。

---

## References

- 上游全文：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md)  
- [tmux · Getting Started](https://github.com/tmux/tmux/wiki)  
- [OpenSSH · ssh](https://man.openbsd.org/ssh)  
- [OpenSSH · ssh_config](https://man.openbsd.org/ssh_config)  
- [OpenSSH · scp](https://man.openbsd.org/scp)  
- Figure `s0-shell-pipeline`：上游课页  
