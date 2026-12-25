# Phase 0 · 10 — Terminal & Shell

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 10-terminal-and-shell](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/10-terminal-and-shell)  
> **长文**：[notes/ai-engineering/p00/10-terminal-and-shell.md](../../../../notes/ai-engineering/p00/10-terminal-and-shell.md)

可跑最小切片：AI 训练常用的 shell 别名与函数。完整教案、练习与测验以上游为准。无 NVIDIA 时，`gpu` / `gpuwatch` / `gpumem` / `gpuprocs` 会 `command not found`；无远程 GPU 时，用 `ssh -G` 验收 SSH 配置，不要假装已经登录云主机。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/shell_aliases.sh` | GPU 监视、训练控制、虚拟环境、日志过滤、磁盘、tmux、`syncto` / `syncfrom`、实验目录、模型下载、进程检索 |

## 推荐顺序

1. 读长文：管道与重定向、tmux 会话、htop / GPU 命令、SSH 传文件与端口转发  
2. 在当前 shell 执行 `source code/shell_aliases.sh`  
3. 用 `type tls` 确认别名已加载  
4. 无远程机时，把 `Host gpu` 写成 `localhost` 后运行 `ssh -G gpu`

## 验收命令

```bash
source code/shell_aliases.sh
type tls
type watchloss
```

期望：`tls is an alias for tmux ls`；`watchloss` 显示为过滤 `logs/*.log` 中含 `loss` 行的别名。有可达 SSH 配置时再运行 `ssh -G gpu`，应打印 `hostname`、`user`、`identityfile`。
