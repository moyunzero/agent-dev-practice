# Phase 0 · 11 — Linux for AI

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 11-linux-for-ai](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/11-linux-for-ai)  
> **长文**：[notes/ai-engineering/p00/11-linux-for-ai.md](../../../../notes/ai-engineering/p00/11-linux-for-ai.md)

本课无上游 `code/`。切片只发布验收说明；完整教案、练习与测验以上游为准。无 Ubuntu 时，`apt` / `systemctl` 会 `command not found`；无远程机时，用本机两目录对照 `rsync`，不要假装已经 `scp` 上云。

## 文件说明

| 路径 | 说明 |
|------|------|
| `README.md` | 本课验收命令与推荐顺序；机制与命令全文在长文 |

## 推荐顺序

1. 读长文：目录树、权限、apt 与 sudo、进程树、磁盘、传文件、tmux、macOS 踩坑  
2. 在终端跑 `pwd`、`ls -la`、`df -h`，对照长文读输出  
3. 有 Ubuntu 再跑课内 `sudo apt update` 与 `systemctl`；无则对照 `command not found`  
4. 有可达 SSH 主机再做 `scp` / 远程 `rsync`；无则本机两目录二次 `rsync -avP`

## 验收命令

```bash
pwd
ls -la
df -h
whoami
```

期望：`pwd` 打印当前目录；`ls -la` 含以 `.` 开头的条目；`df -h` 有 `Avail`（或 macOS 的 `Available`）列；`whoami` 打印当前用户名。Ubuntu 上再运行 `sudo apt update`。无远程机时，不要把失败的 `scp user@host` 当成已经传完。
