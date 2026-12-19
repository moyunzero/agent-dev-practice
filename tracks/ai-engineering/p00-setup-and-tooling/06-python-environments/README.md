# Phase 0 · 06 — Python Environments

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 06-python-environments](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/06-python-environments)  
> **长文**：[notes/ai-engineering/p00/06-python-environments.md](../../../../notes/ai-engineering/p00/06-python-environments.md)

可跑最小切片：课程环境初始化脚本 `env_setup.sh`。完整教案与测验以上游为准。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/env_setup.sh` | 检测 uv/Python、创建 `.venv`、安装核心包并验收 |

脚本把「仓库根」算作 `code/` **向上四级**，与上游课目录深度一致。请在**克隆后的上游课仓根目录**执行下方命令。不要在本练习仓根目录直接跑这份切片脚本来「代替」上游布局，否则 `.venv` 会落到错误的父目录。

## 推荐顺序

1. 读长文：隔离、`pyproject.toml`、lockfile、五条坑  
2. 本机 `uv venv` 或 `python3 -m venv`，用 `which python` 确认  
3. 跑环境脚本，确认核心包 PASS（PyTorch 可为 WARN）  
4. 第二环境安装不同 numpy 版本，确认互不影响  

## 验收命令

```bash
# 上游课仓根目录
bash phases/00-setup-and-tooling/06-python-environments/code/env_setup.sh

# 隔离抽查
which python
python -c "import numpy; print(numpy.__version__)"
```
