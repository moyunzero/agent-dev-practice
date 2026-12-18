# Phase 0 · 03 — GPU Setup & Cloud

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 03-gpu-setup-and-cloud](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/03-gpu-setup-and-cloud)  
> **长文**：[notes/ai-engineering/p00/03-gpu-setup-and-cloud.md](../../../../notes/ai-engineering/p00/03-gpu-setup-and-cloud.md)

可跑最小切片：GPU/MPS 探测、CPU vs GPU 矩阵乘基准、fp16 参数量粗算。完整教案与测验以上游为准。

## 验收命令

```bash
# 建议 Python 3.12 venv
uv venv --python 3.12 && source .venv/bin/activate
uv pip install torch
python code/gpu_check.py
python code/gpu_check.py   # 第二次再比 Speedup
```

无本机 NVIDIA 时：用 Google Colab（Runtime → GPU）跑 `!nvidia-smi` 与教案基准。

## 内容

| 路径 | 说明 |
|------|------|
| `code/gpu_check.py` | 探测 CUDA/MPS + 基准 + fp16 估算 |
