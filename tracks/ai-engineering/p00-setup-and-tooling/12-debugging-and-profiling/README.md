# Phase 0 · 12 — Debugging & Profiling

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 12-debugging-and-profiling](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/12-debugging-and-profiling)  
> **长文**：[notes/ai-engineering/p00/12-debugging-and-profiling.md](../../../../notes/ai-engineering/p00/12-debugging-and-profiling.md)

可跑最小切片：tensor 打印、计时、内存、形状 / NaN / 设备检查，以及诊断提示。完整教案与测验以上游为准。无 CUDA 时脚本走 MPS 或「无 GPU」分支，不要假装跑过 `torch.cuda.memory_summary()`。`breakpoint()` 练习须在真实终端进一次 `(Pdb)`；本脚本第 10 段默认只打印模式，不会停住。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/debug_tools.py` | 十段演示：print、Timer、tracemalloc、形状、NaN、设备、梯度体检、GPU/MPS 内存、logging、条件断点说明 |
| `outputs/prompt-debug-ai-code.md` | 按 NaN / 形状 / 不收敛 / OOM / 数据 / 设备 / 静默失败分类的诊断提示 |

## 推荐顺序

1. 读长文：三层调试、火焰图、四类 AI bug、TensorBoard 读图  
2. 在已安装 PyTorch 的隔离环境运行 `python code/debug_tools.py`，确认末尾 `All demos complete.`  
3. 需要定位训练 bug 时，对照 `outputs/prompt-debug-ai-code.md`  
4. 条件断点与 TensorBoard 曲线按长文与上游练习自行跑通  

## 验收命令

```bash
python -c "import torch; print(torch.__version__)"
python code/debug_tools.py
```

期望：能打印 PyTorch 版本；脚本依次跑完 10 段；有加速器时内存段给出分配数字，清理后接近 0；末尾出现 `All demos complete.` 无 torch 时脚本只跑 memory 与 logging，并返回 1。脚本会在当前目录写 `training.log`，验收后可删。
