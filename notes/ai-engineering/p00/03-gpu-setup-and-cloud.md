# GPU Setup & Cloud：本地、Colab 与云上的加速车道

> Training on CPU is fine for learning. Training for real needs a GPU.  
> —— 上游课首题记（[GPU Setup & Cloud · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 03 · GPU Setup & Cloud** 全文：Learning Objectives → Problem → Concept → Build（三选项 + No GPU + 基准）→ Exercises / Hints → Key Terms，并纳入课内 `quiz.json`（与官网 Pre/Post 选择题同源）。可跑入口：`code/gpu_check.py`。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | Python |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~45 minutes |
| 课目录 | [03-gpu-setup-and-cloud](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/03-gpu-setup-and-cloud) |
| 互动课页 | [gpu-setup-and-cloud](https://aiengineeringfromscratch.com/learn/setup-and-tooling/gpu-setup-and-cloud) |
| 可跑切片 | [tracks/…/03-gpu-setup-and-cloud](../../../tracks/ai-engineering/p00-setup-and-tooling/03-gpu-setup-and-cloud/) |

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Verify local GPU availability using `nvidia-smi` and PyTorch's CUDA API | 能解释 `nvidia-smi` 与 `torch.cuda.is_available()`；无 NVIDIA 时能走 Colab 或脚本 MPS 分支 |
| 2 | Configure Google Colab with a T4 GPU for free cloud-based experiments | Runtime 选 GPU 后 `!nvidia-smi` 能看到设备名（如 Tesla T4） |
| 3 | Benchmark matrix multiplication on CPU vs GPU and measure the speedup | 理解须 `synchronize`；二次测量；记下 CPU/GPU/Speedup |
| 4 | Estimate the largest model that fits in your VRAM using the fp16 rule of thumb | 能用「每参数 2 字节」粗算，并说明须留激活/优化器余量 |

---

## 术语表

| 术语 | 白话 | 准确定义（上游） |
|------|------|------------------|
| CUDA | 「GPU 编程那一套」 | NVIDIA 的并行计算平台，让代码跑在 GPU 上 |
| VRAM | 「显存」 | GPU 上的视频内存，与系统 RAM **分开**；限制模型与 batch 大小 |
| fp16 | 「半精度」 | 16 位浮点，约一半于 fp32 的内存，精度损失通常可接受 |
| Tensor Core | 「专算矩阵的硬件」 | GPU 上专做矩阵乘的单元，可比普通核心快数倍 |

---

## The Problem

Phase 1–3 多数课用 CPU 足够。进入 Phase 4+（CNN、Transformer、LLM）后，同一份训练在 CPU 上可能数小时，在 GPU 上往往十几分钟量级。可选路径有三条：**本机 NVIDIA**、**Google Colab（免费）**、**云 GPU（按小时）**。

---

## The Concept

| 路径 | 成本 | Setup | 更适合 |
|------|------|--------|--------|
| 本机 NVIDIA | $0（已有卡） | 装 CUDA + cuDNN / 对应 PyTorch | 常用、大数据集 |
| Google Colab 免费档 | $0 | 网页改 Runtime | 家无卡、快速实验 |
| 云 GPU（Lambda / RunPod / Vast.ai 等） | 约 $0.20–2/hr | SSH + 装环境 | 认真大训、大模型 |

### figure `s0-gpu-dispatch`

![同一批 matmul：CPU 窄车道 vs GPU 宽车道](./assets/s0-gpu-dispatch.svg)

主张：矩阵乘是海量可并行的乘加；CPU 一件件过，GPU 并行铺开。先确认车道存在（`nvidia-smi`，再 `torch.cuda.is_available()`）。

---

## Build It

### Option 1：本机 NVIDIA

```bash
nvidia-smi
pip install torch torchvision torchaudio
```

```python
import torch

print(f"CUDA available: {torch.cuda.is_available()}")
print(f"CUDA version: {torch.version.cuda}")
if torch.cuda.is_available():
    print(f"GPU: {torch.cuda.get_device_name(0)}")
    print(f"Memory: {torch.cuda.get_device_properties(0).total_memory / 1e9:.1f} GB")
```

Linux 默认轮子常带 CUDA；Windows 从 [pytorch.org](https://pytorch.org) 选择器复制命令。Apple Silicon **不要**装 cuXXX 索引轮子。

### Option 2：Google Colab

1. 打开 [colab.research.google.com](https://colab.research.google.com)，**新建笔记本**（首页没有 Runtime 菜单）。  
2. 中文界面：**代码执行程序 → 更改运行时类型 → T4 GPU / GPU**。  
3. 单元格运行 `!nvidia-smi`（`!` = 在 notebook 里跑 shell）。  
4. 看到 GPU 名称后，再贴基准代码才有意义。

### Option 3：云 GPU

```bash
ssh user@your-gpu-instance
pip install torch torchvision torchaudio
python -c "import torch; print(torch.cuda.get_device_name(0))"
```

### 没有 GPU？

多数课可在 CPU 上完成；需要 GPU 的课会标明并给 Colab 链接。

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print(f"Using: {device}")
```

注意：这行**只判断 CUDA**。无 NVIDIA 时结果是 `cpu`，即使 Mac 上 MPS 可用。本课脚本额外检查 MPS。

---

## Build It：CPU vs GPU 基准

教案示例（`5000×5000`）。要点：

1. GPU 计算常为**异步**：`a @ b` 可能立刻返回，卡还在算。  
2. 停表前调用 `torch.cuda.synchronize()`（MPS 用 `torch.mps.synchronize()`），等队列清空再读时间。  
3. Hints：**跑第二次**再比——第一次含启动开销。

```python
import torch
import time

size = 5000
a_cpu = torch.randn(size, size)
b_cpu = torch.randn(size, size)

start = time.time()
c_cpu = a_cpu @ b_cpu
cpu_time = time.time() - start
print(f"CPU: {cpu_time:.3f}s")

if torch.cuda.is_available():
    a_gpu = a_cpu.to("cuda")
    b_gpu = b_cpu.to("cuda")
    torch.cuda.synchronize()
    start = time.time()
    c_gpu = a_gpu @ b_gpu
    torch.cuda.synchronize()
    gpu_time = time.time() - start
    print(f"GPU: {gpu_time:.3f}s")
    print(f"Speedup: {cpu_time / gpu_time:.0f}x")
```

---

## 课内脚本 `code/gpu_check.py`（完整）

入口：`check_gpu()`。顺序：探测 CUDA → 否则 MPS → 否则提示 Colab；再跑 `4000×4000` 基准；CUDA 上按 fp16 估参数量。

```python
import time


def _sync(backend):
    """Block until queued GPU work finishes, for accurate timing."""
    if backend == "cuda":
        import torch
        torch.cuda.synchronize()
    elif backend == "mps":
        import torch
        torch.mps.synchronize()


def check_gpu():
    try:
        import torch
    except ImportError:
        print("PyTorch not installed. Run: pip install torch")
        return

    print("=== GPU Check ===\n")
    print(f"PyTorch version: {torch.__version__}")
    print(f"CUDA available: {torch.cuda.is_available()}")
    print(f"MPS (Apple Silicon) available: {torch.backends.mps.is_available()}")

    if torch.cuda.is_available():
        backend = "cuda"
    elif torch.backends.mps.is_available():
        backend = "mps"
    else:
        print("\nNo GPU detected. That's fine for most lessons.")
        print("For GPU-heavy lessons, use Google Colab (free).")
        return

    props = None
    if backend == "cuda":
        print(f"CUDA version: {torch.version.cuda}")
        print(f"GPU: {torch.cuda.get_device_name(0)}")
        props = torch.cuda.get_device_properties(0)
        print(f"Memory: {props.total_memory / 1e9:.1f} GB")
        print(f"Compute capability: {props.major}.{props.minor}")
    else:
        print("GPU: Apple Silicon (MPS) — unified memory shared with system RAM")

    print("\n=== CPU vs GPU Benchmark ===\n")
    size = 4000

    a = torch.randn(size, size)
    b = torch.randn(size, size)

    start = time.time()
    _ = a @ b
    cpu_time = time.time() - start
    print(f"CPU matrix multiply ({size}x{size}): {cpu_time:.3f}s")

    a_gpu = a.to(backend)
    b_gpu = b.to(backend)
    _sync(backend)

    start = time.time()
    _ = a_gpu @ b_gpu
    _sync(backend)
    gpu_time = time.time() - start
    print(f"GPU matrix multiply ({size}x{size}): {gpu_time:.3f}s")
    print(f"Speedup: {cpu_time / gpu_time:.0f}x")

    if props is not None:
        vram_gb = props.total_memory / 1e9
        params_fp16 = vram_gb * 1e9 / 2
        params_billions = params_fp16 / 1e9
        print(f"\nEstimated max model size (fp16): ~{params_billions:.0f}B parameters")
    else:
        print("\nApple Silicon shares memory with the system; max model size depends")
        print("on total RAM, not a dedicated VRAM pool.")


if __name__ == "__main__":
    check_gpu()
```

建议在课目录用 Python 3.12 venv（勿用过新的系统 Python）：

```bash
uv venv --python 3.12 && source .venv/bin/activate
uv pip install torch
python code/gpu_check.py   # 建议连跑两次
```

---

## Exercises / Hints

1. 跑基准，记下 CPU / GPU / Speedup；**第二次**再比。  
2. 无本机 NVIDIA → Colab 选 GPU，先 `!nvidia-smi` 再贴基准。  
3. 读 VRAM：`total_memory / 1e9`；fp16 下字节数 ÷ 2 ≈ 参数个数；**留余量**（激活、优化器、CUDA 上下文）。

例：24 GB → 约 **120 亿**参数；T4 ≈15 GB → 粗算约 **7～8B**，实际可加载通常更小。

---

## 平台对照（扩充，不替代上游）

| 场景 | 做法 |
|------|------|
| 本机 NVIDIA | `nvidia-smi` + CUDA 版 torch |
| Apple Silicon | 脚本走 MPS；上游 `device = cuda else cpu` 仍得 `cpu` |
| 要免费真 NVIDIA | Colab T4 |
| 大训 | 云按小时租 |

---

## 自检

1. GPU 相对 CPU 训练更快的主要原因是什么？  
2. VRAM 与系统 RAM 的关系？  
3. 验 NVIDIA 卡的标准命令？  
4. 为何计时前要 `synchronize`？  
5. 24 GB fp16 粗算约多少参数？为何还要留余量？  
6. Colab 与云 GPU 最短验通各怎么做？  

---

## 参考

- 上游课：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md)  
- 脚本：`phases/00-setup-and-tooling/03-gpu-setup-and-cloud/code/gpu_check.py`  
- figure `s0-gpu-dispatch`：`site/figures-setup.js`；静态导出见 `assets/s0-gpu-dispatch.svg`  
- PyTorch：[Get Started](https://pytorch.org/get-started/locally/) · CUDA 同步语义见官方 `torch.cuda.synchronize` 文档  
