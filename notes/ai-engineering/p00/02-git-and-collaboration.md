# Git 与协作：跟课必需的版本控制工作流

> Version control is not optional. Every experiment, every model, every lesson you build here gets tracked.  
> —— 上游课首题记（[Git & Collaboration · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/02-git-and-collaboration/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 02 · Git & Collaboration** 全文：Learning Objectives → Problem → Concept → Build → Use It → Exercises / Hints → Key Terms，并纳入课内 `quiz.json`（与官网 Pre/Post 选择题同源）。本课上游无 `code/` 目录，以命令真跑与概念为准。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Learn |
| Languages | — |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~30 minutes |
| 课目录 | [02-git-and-collaboration](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/02-git-and-collaboration) |
| 互动课页 | [git-and-collaboration](https://aiengineeringfromscratch.com/learn/setup-and-tooling/git-and-collaboration) |
| 可跑切片 | [tracks/…/02-git-and-collaboration](../../../tracks/ai-engineering/p00-setup-and-tooling/02-git-and-collaboration/)（同步后） |

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Configure git identity and use the daily workflow of add, commit, and push | 已配置或确认 `user.name` / `user.email`；能按序 add → commit → push |
| 2 | Create and merge branches for isolated experiments without breaking main | 能 `checkout -b`、在分支提交、回 main、`merge` |
| 3 | Write a `.gitignore` that excludes model checkpoints and large binary files | `*.pt` / `*.pth` / `*.safetensors` 不出现在 `git status` 的未跟踪列表 |
| 4 | Navigate the commit history with `git log` to understand project evolution | 能用 `log --oneline` 与 `show --stat` 读一条提交 |

---

## 术语表

### Version control 与 repository

**定义**：版本控制用于跟踪文件变更并支持协作；repository（仓库）是被 Git 跟踪的项目目录，包含文件及其完整历史。

**作用**：避免丢改动、支持回退与协作（课内 Problem）。

### 四区工作流

```mermaid
sequenceDiagram
    participant WD as Working Directory
    participant SA as Staging Area
    participant LR as Local Repo
    participant R as Remote (GitHub)
    WD->>SA: git add
    SA->>LR: git commit
    LR->>R: git push
    R->>LR: git fetch
    LR->>WD: git pull
```

| 区 | 含义 |
|----|------|
| Working Directory | 正在编辑的文件 |
| Staging Area | `git add` 选中、准备进入下一次快照的内容 |
| Local Repo | `git commit` 形成的本机历史 |
| Remote | `git push` 备份到 GitHub；`fetch` / `pull` 从远程取回 |

课内三句：常 commit；要 push 远程；用分支做实验。

### Key Terms（上游表）

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Commit | "Saving" | 某一时刻整个项目的快照 |
| Branch | "A copy" | 指向某次 commit 的指针，随提交前移 |
| Merge | "Combining code" | 把另一分支的改动并入当前分支 |
| Remote | "The cloud" | 别处托管的仓库副本（GitHub、GitLab 等） |

### figure `s0-commit-dag`

上游主张：历史是图不是单行列表；可在分支上实验，成功后再 merge 回 `main`。

![COMMIT DAG — experiment on a branch, merge when it works](./assets/s0-commit-dag.svg)

> Caption（figure 原文意）：Every commit points at its parent… A branch is just a diverging path… merge commit joins both parents. This is why you can try a risky change without ever touching main.

互动版见[课页](https://aiengineeringfromscratch.com/learn/setup-and-tooling/git-and-collaboration)。

---

## The Problem

跨 20 个 Phase 会写大量文件。没有版本控制会丢工作、改坏无法撤销、也无法协作。  
**Git** 是工具；**GitHub** 是代码托管处。本课只覆盖跟课所需命令，不展开 rebase / cherry-pick / submodules。

---

## Build · Step 1：配置身份

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list | grep -E 'user\.(name|email)'
```

---

## Build · Step 2：日常工作流

```bash
git status
git add file.py
git commit -m "Add perceptron implementation"
git push origin main
```

正确备份顺序：**add → commit → push**（先暂存，再本机快照，再上传远程）。

---

## Build · Step 3：分支实验

```bash
git checkout -b experiment/new-optimizer
# ... 修改并 commit ...

git checkout main
git merge experiment/new-optimizer
```

`git checkout -b 名字`：**创建**新分支并**切换**过去，从而不直接改坏 `main`。

---

## Build · Step 4：对本课仓要用 Fork

不能直接 push 到课仓上游（无写权限）。正确做法：

1. 在 GitHub 上 Fork `rohitg00/ai-engineering-from-scratch`  
2. Clone **自己的 fork**（使 `origin` 指向你的副本）  
3. `git checkout -b my-progress` → 提交 → `git push -u origin my-progress`  
4. 在网页上确认 fork 出现该分支  

| Clone 来源 | `origin` | push |
|------------|----------|------|
| 上游课仓 | `rohitg00/...` | 失败 |
| 自己的 fork | `你的用户名/...` | 成功 |

---

## Use It

课内明确：本课需要的就是这些命令。

| Command | When |
|---------|------|
| `git clone` | 获取仓库 |
| `git add` + `git commit` | 保存工作 |
| `git push` | 备份到 GitHub |
| `git checkout -b` | 实验且不破坏 main |
| `git log --oneline` | 查看做过什么 |

**本课不需要**：rebase、cherry-pick、submodules。

---

## Exercises 与 Hints

1. **Fork 课仓** → clone 自己的 fork → `my-progress` → 建文件 → commit → push → 网页确认分支。  
2. 在仓库根 `.gitignore` 中加入 `*.pt`、`*.pth`、`*.safetensors`；`touch` 同名空文件后，`git status` 不得将它们列为 untracked。追加规则时注意**文件末尾换行**，避免注释粘到上一行导致规则失效。  
3. `git log --oneline`；可用路径过滤；`git show --stat <hash>` 查看某次提交改动了哪些文件。

---

## 范围

| 项 | 说明 |
|----|------|
| 涵盖 | 上游本课全部小节、figure、Key Terms、quiz 考点、Exercises |
| 不涵盖 | rebase / cherry-pick / submodules；复杂冲突策略仅点到「有冲突需手工解决」 |
| 可扩充 | 本机已有仓库上的练习；课仓 Fork 可在具备账号与意愿时补做 |

---

## 自检（含 quiz.json）

1. version control 主要帮你做什么？repository 是什么？  
2. 保存并备份的正确顺序？  
3. `git checkout -b experiment/new-optimizer` 做什么？  
4. 为何 ignore `.pt` / `.pth` / `.safetensors`？  
5. 为何不能直接 push 课仓上游？正确做法？  

---

## 图源与参考

- 课程：[AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch)（MIT）  
- figure `s0-commit-dag`：`site/figures-setup.js`；笔记内静态导出见 `assets/s0-commit-dag.svg`  
- [互动课页](https://aiengineeringfromscratch.com/learn/setup-and-tooling/git-and-collaboration)  
