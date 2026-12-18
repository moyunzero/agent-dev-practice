# Phase 0 · 05 — Jupyter Notebooks

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 05-jupyter-notebooks](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/05-jupyter-notebooks)  
> **长文**：[notes/ai-engineering/p00/05-jupyter-notebooks.md](../../../../notes/ai-engineering/p00/05-jupyter-notebooks.md)

可跑最小切片：`notebook_tips.py`（计时 / 绘图 / DataFrame / 内存 / magic 对照）与 notebook 排错提示词。完整教案与测验以上游为准。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/notebook_tips.py` | 无 GUI 的 notebook 能力等价演示 |
| `outputs/prompt-notebook-helper.md` | kernel / 显示 / 内存 / 乱序 / Colab 排错提示词 |

## 推荐顺序

1. 读长文：cell、kernel、乱序与 Restart & Run All  
2. 安装并启动 JupyterLab（或 VS Code Jupyter）  
3. 跑 `python code/notebook_tips.py`；在 notebook 里做 `%timeit` 对比（Ex1）  
4. Ex2：CSV + `df` + 图 → Restart & Run All  
5. 对照 `outputs/` 提示词；Colab+GPU 为 Ex3（可延后）  

## 验收命令

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install jupyterlab numpy matplotlib pandas
python code/notebook_tips.py

# 交互界面（另开终端）
jupyter lab
```
