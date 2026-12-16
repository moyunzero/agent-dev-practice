# Phase 0 · 01 — Dev Environment

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 01-dev-environment](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/01-dev-environment)  
> **长文**：[notes/ai-engineering/p00/01-dev-environment.md](../../../../notes/ai-engineering/p00/01-dev-environment.md)

可跑最小切片：环境预检、诊断提示词、四语言 Hello 示例。完整教案与测验以上游为准。

## 验收命令

在**本仓库中对应上游布局的根**（或已克隆的上游仓库根）执行：

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner
# 或在本切片目录（需自行调整路径）对照 code/verify.py
python3 code/verify.py --route beginner
```

本切片内 `code/verify.py` 的 `Next:` 路径按上游仓库根编写；若仅检出本目录，请以探测 PASS/FAIL 为准。

```bash
python3 hello.py
npx tsx hello.ts
rustc hello.rs -o hello_rust && ./hello_rust
julia hello.jl
```

## 内容

| 路径 | 说明 |
|------|------|
| `code/verify.py` | Route-aware 环境预检 |
| `code/verify.ts` | Node 侧轻量探针 |
| `outputs/prompt-env-check.md` | AI 助手诊断提示词 |
| `hello.{py,ts,rs,jl}` | Exercise 3 示例 |
