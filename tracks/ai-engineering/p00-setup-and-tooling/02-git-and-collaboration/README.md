# Phase 0 · 02 — Git & Collaboration

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 02-git-and-collaboration](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/02-git-and-collaboration)  
> **长文**：[notes/ai-engineering/p00/02-git-and-collaboration.md](../../../../notes/ai-engineering/p00/02-git-and-collaboration.md)

本课上游**无 `code/`**：验收靠 Git 命令真跑与概念。完整教案与测验以上游为准；本切片只保留可对照的命令清单与 `.gitignore` 模板。

## 验收命令

在任意已 `git init` 的练习目录（或本仓根）按序自检：

```bash
git config --global --get user.name
git config --global --get user.email

git status
git add .
git commit -m "your message"
# git push   # 仅当已配置 remote 且你确认目标仓库时

git checkout -b experiment
# … 改文件并再 commit …
git checkout main   # 或 master
git merge experiment

git log --oneline -5
git show --stat HEAD
```

`.gitignore` 至少排除检查点（可对照本切片 `gitignore-checkpoints.example`）：

```gitignore
*.pt
*.pth
*.safetensors
```

`touch` 同名空文件后，`git status` **不得**把它们列为 untracked。

## 内容

| 路径 | 说明 |
|------|------|
| `gitignore-checkpoints.example` | 上游要求的检查点忽略规则（复制进目标仓 `.gitignore`） |
