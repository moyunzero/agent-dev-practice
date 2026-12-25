# Linux for AI：远程 Ubuntu 上找路、改权限、装包、躲开 macOS 习惯坑

> Most AI runs on Linux. You need to know enough to not be stuck.  
> —— 上游课首题记（[Linux for AI · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 11 · Linux for AI** 全文：Learning Objectives → The Problem → File System Layout → Essential Commands → Permissions → Package Management (`apt`) → Users and sudo → Processes and systemd → Disk Space → Networking → tmux → WSL2 → Gotchas: macOS to Linux → Quick Reference Card → figure `s0-process-fork` → Exercises / Hints，并纳入 `quiz.json`。本课无 Ship It、无 `code/`、无 `outputs/`、无 Further Reading、无 Common Mistakes、无 Key Terms、无课级 README。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Learn |
| Languages | -- |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~30 minutes |
| 课目录 | [11-linux-for-ai](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/11-linux-for-ai) |
| 互动课页 | [linux-for-ai](https://aiengineeringfromscratch.com/learn/setup-and-tooling/linux-for-ai) |
| 切片 | [tracks/…/11-linux-for-ai](../../../tracks/ai-engineering/p00-setup-and-tooling/11-linux-for-ai/) |

读完应能：在只有终端的 Ubuntu 上走动并完成基本文件操作；用 `chmod` / `chown` 处理 Permission denied；用 `apt` 给新 GPU 机器装系统包；指出从 macOS 登上 Linux 时最常见的差异。

命令以课内 `docs/en.md` 为准。`chmod`、`apt`、`sed`、`curl` 的开关对齐本机或 Ubuntu 手册。凡标注「补充」的段落，均为本机平台对照或官方文档核对，**不冒充上游原文**。

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Navigate the Linux file system and perform essential file operations from the command line | 能讲 `/` 与 `~`；会 `pwd`/`ls`/`cd`；会建、拷、移、删、读、搜；知道 `rm -rf` 不可恢复 |
| 2 | Manage file permissions with `chmod` and `chown` to resolve "Permission denied" errors | 能读 `ls -l` 三组权限；脚本无执行位时会 `chmod +x`；能分清 chmod 改权限、chown 改主人 |
| 3 | Install system packages with `apt` and set up a fresh GPU box for AI work | 先 `sudo apt update` 再 `install`；能列出课内 8 个常用包；`sudo` 只提权一条命令 |
| 4 | Identify macOS-to-Linux differences that commonly trip up developers working on remote machines | 能对照踩坑表；Mac 写 `sed -i ''`，Linux 写 `sed -i`；WSL2 里 Windows 盘在 `/mnt/c/` |

---

## 零基础名词表

动手之前先建立上下文。每个词按「是什么 / 本文干什么 / 怎么区分」写。

### 根目录 `/`

**是什么：** Linux 把整台机器的文件收在同一棵树里，树根写成一个斜杠。  
**本文干什么：** 任何绝对路径都从这里开始，例如 `/home/ubuntu/data/train.py`。  
**怎么区分：** `/` 是整棵树的根。`~` 是当前用户自己的家。没有 `C:\`，也没有 macOS 的 `/Volumes` 盘符写法。

### 家目录 `~`

**是什么：** 当前登录用户自己的目录。路径里的波浪号就是它的缩写。  
**本文干什么：** 克隆仓库、跑训练、放数据，几乎都在这里。`cd ~` 从任何地方回家。  
**怎么区分：** Ubuntu 上常见 `/home/用户名`。macOS 上常见 `/Users/用户名`。`~` 的含义两边一样，落点路径不同。

### 权限位

**是什么：** 每个文件规定三组人分别能不能读、写、执行：主人、同组、其他人。  
**本文干什么：** `ls -l` 最前面那 10 个字符就是权限。没有执行位时，即使你是主人，也不能把文件当程序跑。  
**怎么区分：** `chmod` 改这三组开关。`chown` 改主人是谁。两件事不要混。

### `sudo` 与 root

**是什么：** root 是管理员。`sudo` 让紧接着的**这一条**命令临时以 root 身份运行。  
**本文干什么：** 装系统软件、改别人的文件时才用。  
**怎么区分：** `sudo apt install ...` 只提权这一条。`sudo su` 会整段变成 root，用完要 `exit`，少用。

### `apt`

**是什么：** Ubuntu 安装、卸载系统软件的工具。  
**本文干什么：** 给新 GPU 机器装编译器、`git`、`tmux`、`htop` 等。  
**怎么区分：** `apt` 装操作系统软件。`pip` 装 Python 包。macOS 上对应的习惯是 `brew`，不是 `apt`。

### PID 与进程树

**是什么：** 每个正在运行的程序有一个编号，叫 PID。新程序由已有程序 fork（生成）出来，形成树。  
**本文干什么：** 训练卡住时用 `ps` / `htop` 找到 PID，再用 `kill`。figure 里树从 `systemd`（PID 1）落到 `python train.py`。  
**怎么区分：** `kill PID` 请进程自己退出。`kill -9 PID` 强制结束，来不及清理。

### `df` 与 `du`

**是什么：** `df` 看整块盘。`du` 看某个文件或目录占了多少。  
**本文干什么：** 盘满了先 `df -h` 看哪块盘，再用 `du` 往下追。  
**怎么区分：** `df` 回答「哪块盘满了」。`du` 回答「是谁占了空间」。谁在吃内存，看 `htop`，不看 `du`。

### `tmux` 会话

**是什么：** 在远程机器上开一个可脱离的终端会话。  
**本文干什么：** SSH 断开或合上笔记本时，会话里的训练继续跑；回来再 `tmux attach`。  
**怎么区分：** 脱离不是结束。`tmux ls` 还能看到会话，说明它还活着。

---

## The Problem

你平时在 macOS 或 Windows 上开发。一旦 SSH 进云 GPU、Lambda 或 EC2，通常会落到 Ubuntu。界面只剩终端：没有 Finder，没有 Explorer，没有图形界面。

不会在命令行里找路、装包、管进程，就会一边空烧 GPU 小时，一边搜索「how to unzip a file in Linux」。本课是生存指南：远程 Linux 上做 AI，刚好够用。范围就是这些，不再往下挖 Unix 史。

SSH 登录成功之后，你接着敲的命令在**远程机器**上执行。本机只负责把按键送过去、把结果显示回来。

---

## File System Layout

Linux 一切挂在单一根 `/` 下。远程干活时真正会走进去的地方：

```text
/home/your-username/     你的文件：克隆仓库、跑训练
/tmp                     临时文件，重启后清空
/usr                     系统程序和库
/etc                     配置文件
/var/log                 日志；机器坏了先看这里
/mnt 或 /media           外接盘、挂上来的卷
/proc 与 /sys            虚拟文件，看内核和硬件信息
```

家目录是 `~`，在 Ubuntu 上通常等于 `/home/your-username`。自己的训练、代码、数据默认放在家目录，不要随手写到 `/usr` 或 `/etc`。

---

## Essential Commands

课内称下面 13 条覆盖远程 GPU 盒子上大部分工作：`pwd` `ls` `cd` `mkdir` `cp` `mv` `rm` `cat` `head` `tail` `less` `grep` `find`。练习里还会用到 `touch`，用来创建空文件。

### Moving Around

```bash
pwd                         # 我在哪
ls                          # 这里有什么
ls -la                      # 含隐藏文件，并带细节
cd /path/to/dir             # 去那里
cd ~                        # 回家
cd ..                       # 上一层
```

名字以 `.` 开头的文件，普通 `ls` 默认不显示。要看 `.zshrc`、`.bashrc` 这类配置，用 `ls -la`。

### Files and Directories

```bash
mkdir my-project            # 建一个目录
mkdir -p a/b/c              # 一次建好多层

cp file.txt backup.txt      # 复制一个文件
cp -r src/ src-backup/      # 复制整个目录，必须加 -r

mv old.txt new.txt          # 改名
mv file.txt /tmp/           # 移动

rm file.txt                 # 删文件，没有回收站
rm -rf my-dir/              # 删目录以及里面的全部内容
```

`rm -rf` 永久删除，没有撤销。回车前核对路径。尤其不要对 `/` 或 `~` 下手。

`touch a.txt`：文件不存在就建一个空文件；已存在则更新日期，不改内容。空文件在 `ls -l` 里大小是 `0`。

### Reading Files

```bash
cat file.txt                # 整份打出
head -20 file.txt           # 前 20 行
tail -20 file.txt           # 后 20 行
tail -f log.txt             # 盯着新行；Ctrl+C 停
less file.txt               # 翻页看；q 退出
```

训练还在写日志时，用 `tail -f train.log` 持续看新行。

### Searching

`grep` 搜文件**里面的文字**。`find` 搜文件**本身**（名字、大小）。

```bash
grep "error" training.log
grep -r "learning_rate" .
grep -i "cuda" config.yaml

find . -name "*.py"
find . -name "*.ckpt" -size +1G
```

找「哪一行写了 error」用 `grep`。找「硬盘上有哪些大于 1GB 的 checkpoint」用 `find`。

---

## Permissions

每个文件有主人和权限位。脚本跑不起来、目录写不进去，先看这里。

```bash
ls -l train.py
# -rwxr-xr-- 1 user group 2048 Mar 19 10:00 train.py
#  rwx             主人：读、写、执行
#     r-x          组：读、执行
#        r--       其他人：只读
```

第一位：`-` 表示普通文件，`d` 表示目录。后面九位每三个一组，依次是主人、组、其他人。`r` 读，`w` 写，`x` 执行，`-` 表示没有这项。

常见修法：

```bash
chmod +x train.sh           # 加上执行权限
chmod 755 deploy.sh         # 主人全权；组和其他人读+执行
chmod 644 config.yaml       # 主人读写；组和其他人只读
chown user:group file.txt   # 改主人（通常要 sudo）
```

看到 `Permission denied`，先查权限。没有执行位时，`./train.sh` 会被拒绝。`chmod +x train.sh` 加上执行位后才能当程序跑。

**补充（本机实测）：** 对没有执行位的 `hi.sh` 执行 `./hi.sh`，zsh 报 `permission denied`。`chmod +x hi.sh` 之后权限从 `-rw-r--r--` 变成 `-rwxr-xr-x`，因为只写 `+x`、不写 `u+x` 时，主人、组、其他人都会加上执行位。只想给主人加执行，写 `chmod u+x hi.sh`。再 `chmod 644 hi.sh`，执行位被拿掉，再次 permission denied。

`chmod` 改权限，主人不变。`chown` 改主人和组，通常要 `sudo`。

---

## Package Management (apt)

Ubuntu 用 `apt` 装系统级软件。先刷新软件列表，再安装：

```bash
sudo apt update
sudo apt install -y htop
sudo apt install -y build-essential
sudo apt install -y tmux
apt list --installed
sudo apt remove htop
```

`update` 下载各软件源的目录。不先做这一步，机器可能还不知道有哪些包、哪个版本。`-y` 表示安装时不再询问确认。`build-essential` 提供 C 编译器、`make` 等，许多 Python 包在安装时要编译。

新 GPU 机器上，课内一次装这些：

```bash
sudo apt update && sudo apt install -y \
    build-essential \
    git \
    curl \
    wget \
    tmux \
    htop \
    unzip \
    python3-venv
```

| 包 | 干什么 |
|----|--------|
| `build-essential` | C 编译器、`make` 等 |
| `git` | 克隆仓库 |
| `curl` / `wget` | 下载 |
| `tmux` | 断线后保住会话 |
| `htop` | 看进程 |
| `unzip` | 解压 zip |
| `python3-venv` | 建 Python 虚拟环境 |

**补充：** macOS 没有 `apt`。本机执行 `apt update` 会得到 `command not found`。这台 Mac 装系统软件用 `brew`。

---

## Users and sudo

你通常以普通用户登录。部分操作需要 root。

```bash
whoami                      # 我是谁
sudo command                # 只把这一条命令提权成 root
sudo su                     # 变成 root；exit 回去；少用
```

云 GPU 实例上通常只有你一个用户，并且已经有 sudo。不要把每条命令都加上 `sudo`。只在需要时用。

---

## Processes and systemd

训练卡住或要看正在跑什么：

```bash
htop                        # 交互看进程；q 退出
ps aux | grep python        # 找 Python 进程
kill 12345                  # 温和请 PID 12345 退出
kill -9 12345               # 强制杀；温和的 kill 无效时再用
nvidia-smi                  # GPU 进程和显存
```

先 `kill`，给程序机会保存状态、关文件。它不理你，再用 `kill -9`。

**补充：** 在 Cursor 集成终端里，`F6` 可能被编辑器截走。`htop` 里改用 `>` 打开排序菜单，选 `MEM%`。macOS 的 `htop` 常把 `kernel_task`、`launchd` 留在最上面，它们的 `MEM%` 可能是 `0.0`；看内存时跳过这两行。本机没有 NVIDIA 时，`nvidia-smi` 会 `command not found`。

systemd 管服务（后台守护进程）。跑推理服务器时会用到：

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl status nginx
sudo systemctl enable nginx     # 开机自动启动
```

**补充：** macOS 不用 systemd。本机执行 `systemctl status nginx` 得到 `command not found`。

---

## Disk Space

GPU 盒子磁盘常紧。模型和数据集会很快填满。

```bash
df -h
df -h /home

du -sh *
du -sh ~/.cache
du -sh /data/checkpoints/

du -h --max-depth=1 / 2>/dev/null | sort -hr | head -20
```

`df -h` 看所有已挂载盘；剩余空间看 `Avail` 列。`du -sh ~/.cache`：pip、Hugging Face 模型常落在这里。最后一条从根目录往下看一层，按体积从大到小列出前 20 项。`2>/dev/null` 丢掉没有权限查看的报错。

省空间：

```bash
pip cache purge
sudo apt clean
rm -rf checkpoints/epoch_01/ checkpoints/epoch_02/
```

删 checkpoint 前确认那些 epoch 真的不再需要。

**补充：** macOS 的 `du` 不认 `--max-depth=1`，会报 `unrecognized option`。本机看一层目录用 `du -h -d 1 路径`。Linux GPU 机器上仍用课内的 `--max-depth=1`。

---

## Networking

从网址下载，和在两台机器之间传文件，不是同一件事。

```bash
wget https://example.com/model.bin
curl -O https://example.com/data.tar.gz
curl -s https://api.example.com/health | python3 -m json.tool
```

`curl` 默认把内容打印到屏幕。`-O`（`--remote-name`）把文件存成远程文件名，落在当前目录。`-s`（`--silent`）不显示进度条，响应正文仍会输出，所以能交给 `python3 -m json.tool` 排版。

机器之间：

```bash
scp model.bin user@remote:/data/
scp user@remote:/data/results.csv .
scp -r user@remote:/data/checkpoints/ ./local-dir/

rsync -avz --progress ./data/ user@remote:/data/
rsync -avz --progress user@remote:/results/ ./results/
```

单个或少量明确文件用 `scp`。大目录、可能中断、需要反复同步，优先 `rsync`：只传有变化的部分。目标文件没变时，第二次 `rsync` 几乎不再发送文件内容。

**补充：** 无远程机、本机 SSH 端口拒绝连接时，不要假装已经 `scp` 到云主机。可用本机两个目录跑两次 `rsync -avP`，对照 `sent ... bytes`。

---

## tmux: Keep Sessions Alive

SSH 上远程盒子后，训练跑在当前登录会话里。合上笔记本或网络断开，默认会掐掉这次登录，训练也可能停。把长时间训练放进 `tmux`：

```bash
tmux new -s train
# 启动训练后：Ctrl+B，再按 d     脱离，训练继续

tmux ls
tmux attach -t train

# 会话内：
# Ctrl+B，再按 %     竖分
# Ctrl+B，再按 "     横分
# Ctrl+B，再按方向键  换窗格
```

长时间训练放进 tmux。脱离之后用 `tmux ls` 应仍能看到会话名；再 attach 回去，里面的程序应还在跑。

---

## WSL2 for Windows Users

Windows 上可用 WSL2 得到真正的 Linux，不必双系统。

```powershell
# 管理员 PowerShell
wsl --install -d Ubuntu-24.04
```

重启后从开始菜单打开 Ubuntu，再执行：

```bash
sudo apt update && sudo apt upgrade -y
```

WSL2 跑真 Linux 内核，本课命令都适用。Windows 文件在 WSL 里从 `/mnt/c/` 开始：`C:\Users\YourName\` 对应 `/mnt/c/Users/YourName/`。

GPU：在 **Windows 这边**安装 NVIDIA 驱动，不要装 Linux 那份。装对了，CUDA 才能在 WSL2 里用。

---

## Gotchas: macOS to Linux

| macOS | Linux | 说明 |
|-------|-------|------|
| `brew install` | `sudo apt install` | 包名有时不同。`htop` 两边同名可用；Mac 的 `readline` 在 Ubuntu 上常叫 `libreadline-dev`。 |
| `open file.txt` | `xdg-open file.txt` | 远程机器通常没有图形界面。看文件用 `cat` 或 `less`。 |
| `pbcopy` / `pbpaste` | 不可用 | SSH 过去后，本机剪贴板命令用不了。 |
| `~/.zshrc` | `~/.bashrc` | macOS 默认 zsh。多数 Linux 服务器用 bash。改错文件，别名不会生效。 |
| `/opt/homebrew/` | `/usr/bin/`、`/usr/local/bin/` | 程序安装位置不同。 |
| `sed -i '' 's/a/b/' file` | `sed -i 's/a/b/' file` | macOS 的 `-i` 后面必须跟备份后缀；不留备份写空字符串 `''`。Linux 的 GNU sed 里后缀可选，不留备份就直接跟表达式。 |
| 文件名通常不区分大小写 | 区分大小写 | `Model.py` 和 `model.py` 在 Linux 上是两个文件。 |
| 行尾 `\n` | 行尾 `\n` | 两端 Unix 换行相同。Windows 的 `\r\n` 会弄坏 bash 脚本，用 `dos2unix` 修。 |

从 Mac 拷到 Linux 的脚本里若写着 `sed -i '' ...`，在 Linux 上要删掉 `''`。若仍带着空串，`''` 可能被当成 sed 脚本，后面的 `s/a/b/` 可能被当成文件名。

---

## Quick Reference Card

```text
Navigation:     pwd, ls, cd, find
Files:          cp, mv, rm, mkdir, cat, head, tail, less
Search:         grep, find
Permissions:    chmod, chown, sudo
Packages:       apt update, apt install
Processes:      htop, ps, kill, nvidia-smi
Services:       systemctl start/stop/restart/status
Disk:           df -h, du -sh
Network:        curl, wget, scp, rsync
Sessions:       tmux new/attach/detach
```

---

## figure `s0-process-fork`

图题：**PROCESSES FORK**。主张：机器上每个程序都从父进程 fork 出来；信号沿着树走到叶子。

```text
systemd · pid 1
    └── sshd
          └── bash
                └── python train.py
```

`pid 1` 拉起 `sshd`，登录拉起 `bash`，再启动训练。按下 `Ctrl-C` 发出 `SIGINT`，走到叶子。图上结果：

```text
exited (130) · GPU freed
```

训练进程退出，退出码 130，它占的 GPU 显存被释放。`ps aux` 能看到这棵树；对某个 PID 执行 `kill`，发出的是同类信号。死掉的训练若仍占着卡，结束叶子才能把机器收回来。

静态课页可能省略这张交互图。图意以上面的树和结果行为准。figure 源在上游 `site/figures-setup.js` 的 `s0-process-fork`。

---

## Exercises

本机若不是 Ubuntu：能跑的命令就跑；`apt` / `systemctl` / 真远程 `scp` 以失败现象或书面命令验收，不假装已经登上 GPU 机器。

1. 进入家目录，建项目文件夹，用 `touch` 建三个空文件，`ls -la` 确认大小为 0、主人是自己。  
   Hint：`cd ~`，`mkdir`，再 `touch` 三个名字。
2. 用 apt 安装 `htop`，打开后按 `MEM%` 排序，指出占内存最多的进程。  
   Hint：`sudo apt install -y htop`；`F6` 或点列名。本机无 apt 时，对照 `command not found`，用已安装的 `htop` 完成排序。Cursor 里 `F6` 可能无效，改用 `>`。
3. `tmux new -s train`，里面跑 `sleep 300`，`Ctrl+B` 再 `d`，`tmux ls`，再 `tmux attach -t train`。`sleep` 必须还在跑。
4. `df -h` 读家目录所在文件系统的 `Avail`。`du -sh ~/.cache/* | sort -h`，最大的目录在最后一行。
5. 有远程机时：先 `scp file.txt user@host:~/`，再对同一文件 `rsync -avP file.txt user@host:~/`；第二次再跑 rsync，应几乎不传数据。无远程机时：本机两目录做两次 `rsync -avP`，对照 `sent` 字节；`scp` 命令书面记下。

---

## 坑

**现象：** 脚本从 Mac 拷到 Linux，执行 `sed -i '' 's/a/b/' file` 失败。  
**原因：** Linux 的 `sed` 不需要 `-i` 后面的空备份后缀。  
**处理：** 改成 `sed -i 's/a/b/' file`。

**现象：** `./train.sh` 报 Permission denied，但 `ls -l` 显示主人是你。  
**原因：** 权限串没有 `x`。  
**处理：** `chmod +x train.sh` 后再跑。

**现象：** 在 Mac 上执行 `apt update` 或 `systemctl status nginx`，提示找不到命令。  
**原因：** 这台机器不是 Ubuntu，没有 apt / systemd。  
**处理：** 把失败当成平台差异。上 Ubuntu 后再用课内命令。

**现象：** 合上笔记本后，远程训练停了。  
**原因：** 训练跑在 SSH 当前会话里，断线会挂断。  
**处理：** 先 `tmux new -s train`，在会话里启动训练，再脱离。

**现象：** `du -h --max-depth=1 ~` 在 Mac 上报 unrecognized option。  
**原因：** macOS 的 `du` 用 `-d` 表示深度。  
**处理：** 本机改用 `du -h -d 1 ~`。Linux 上继续用 `--max-depth=1`。

---

## Checklist

1. 路径里的 `~` 代表什么？  
2. 命令前面加 `sudo` 是为了做什么？  
3. 运行 shell 脚本时出现 Permission denied，哪条命令能修好？  
4. 远程 GPU 机器的磁盘被训练数据填满，哪条命令能看出最大的那些目录？  
5. macOS 和 Linux 的 `sed -i` 有什么关键差别？  
6. figure 里进程树从谁开始，最后落到哪条训练命令？`Ctrl-C` 之后图上写了什么？  
7. `rm -rf` 为什么危险？大文件为什么优先 `rsync` 而不是 `scp`？

对应 `quiz.json`：第 1–2 题为课前概念，第 3–5 题为课后验收。第 6–7 题覆盖 figure、危险删除与传文件，正文已给出判断依据。

---

## 边界

本课覆盖：问题定位；目录树；13 条基本命令与 `touch`；权限；apt 与新 GPU 机器常用包；sudo；进程、kill、systemd；磁盘；下载与传文件；tmux 断线保活；WSL2；macOS 踩坑表；速查卡；figure；五道练习与 Hints；quiz。  
本课不覆盖：真的租用云 GPU；在 macOS 上安装完整 Ubuntu 虚拟机；把 `rm -rf` / `kill -9` 用到练习范围以外。`less` 除 `q` 以外的翻页键、`curl`/`wget` 的全部旗标不展开。无 apt、无 systemd、无 NVIDIA、无远程机时，用失败现象和书面命令验收。

---

## References

- 上游全文：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md)  
- [Ubuntu · apt](https://manpages.ubuntu.com/manpages/noble/en/man8/apt.8.html)  
- [Ubuntu · GNU sed](https://manpages.ubuntu.com/manpages/noble/en/man1/sed.1.html)  
- [curl · -O / -s](https://curl.se/docs/manpage.html)  
- figure `s0-process-fork`：上游课页与 `site/figures-setup.js`  
