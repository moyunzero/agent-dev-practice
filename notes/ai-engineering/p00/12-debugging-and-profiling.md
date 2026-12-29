# Debugging & Profiling：训练不报错时，先看 tensor，再看时间和内存

> The worst AI bugs don't crash. They train silently on garbage and report a beautiful loss curve.  
> —— 上游课首题记（[Debugging and Profiling · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 12 · Debugging & Profiling** 全文：Learning Objectives → The Problem → The Concept mermaid → figure `s0-flame-hot` → Build Part 1–9 → Use It → Ship It → Exercises / Hints，并纳入 `code/debug_tools.py`、`outputs/prompt-debug-ai-code.md` 与 `quiz.json`。本课无 Further Reading、无 Common Mistakes、无 Key Terms、无课级 README。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Language | Python |
| Prerequisites | Lesson 1 (Dev Environment), basic PyTorch familiarity |
| Time | ~60 minutes |
| 课目录 | [12-debugging-and-profiling](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/12-debugging-and-profiling) |
| 互动课页 | [debugging-and-profiling](https://aiengineeringfromscratch.com/learn/setup-and-tooling/debugging-and-profiling) |
| 切片 | [tracks/…/12-debugging-and-profiling](../../../tracks/ai-engineering/p00-setup-and-tooling/12-debugging-and-profiling/) |

读完应能：用条件 `breakpoint()` 和 `debug_print` 在训练中途查看 tensor 的形状、dtype 和 NaN；用 `cProfile`、`line_profiler`、`tracemalloc` 找瓶颈；抓住形状不匹配、NaN loss、数据泄漏、tensor 设备错误；用 TensorBoard 看 loss 曲线、权重直方图和梯度分布。

命令与 API 以课内 `docs/en.md`、`code/debug_tools.py` 为准。`SummaryWriter`、`add_scalar`、`add_histogram` 对齐 [PyTorch · torch.utils.tensorboard](https://pytorch.org/docs/stable/tensorboard.html)。凡标注「补充」的段落，均为平台对照或官方文档核对，**不冒充上游原文**。

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Use conditional `breakpoint()` and `debug_print` to inspect tensor shapes, dtypes, and NaN values mid-training | 能讲两个工具各干什么；能在 `(Pdb)` 里打印 shape / device / grad，再用 `c` 继续 |
| 2 | Profile training loops with `cProfile`, `line_profiler`, and `tracemalloc` to find bottlenecks | 能读 `cumtime`；热点函数再逐行看；`tracemalloc` 看分配最大的文件与行号 |
| 3 | Detect common AI bugs: shape mismatches, NaN loss, data leakage, and wrong-device tensors | 四类各能说一种抓法；测试 99% 先查泄漏 |
| 4 | Set up TensorBoard to visualize loss curves, weight histograms, and gradient distributions | 会写 `runs/`、启动 `--logdir=runs`；能读不降、振荡、NaN、过拟合、权重塌缩、梯度爆炸 |

---

## 课堂心智总图

```text
训练看起来正常
        │
        ▼
第 3 层  Training Dynamics     loss 曲线、梯度范数、激活     ← 多数人一上来就盯 TensorBoard
第 2 层  Tensor Operations     形状、dtype、设备、NaN/Inf
第 1 层  Standard Python       断点、日志、profiling、内存
        │
        └── 课内主张：80% 的 AI bug 在第 1、2 层
```

做事顺序：先判断现场（print / 断点），再定位慢和胀（Timer / profiler / tracemalloc），再抓四类 AI bug，最后才用 TensorBoard 看跨 step 的趋势。修完必须再跑一条能验证的检查。

---

## The Problem

网页应用崩了，通常有堆栈。配错的训练循环可以跑 8 小时，烧掉昂贵的 GPU 时间，产出一个对每个输入都预测均值的模型，代码却从未报错。

常见静默原因：

- tensor 在错误的设备上
- 忘了 `.detach()`
- 标签漏进了特征

需要能在浪费时间和算力之前抓住这些失败的工具。loss 下降只说明数字在变，不证明模型在学对的东西。

---

## The Concept

AI 调试分三层：

```mermaid
graph TD
    L3["3. Training Dynamics<br/>Loss curves, gradient norms, activations"] --> L2
    L2["2. Tensor Operations<br/>Shapes, dtypes, devices, NaN/Inf values"] --> L1
    L1["1. Standard Python<br/>Breakpoints, logging, profiling, memory"]
```

多数人直接跳到第 3 层盯 TensorBoard。课内主张：**80% 的 AI bug 在第 1 层和第 2 层。**

### figure `s0-flame-hot`

图题是 WHERE THE TIME GOES：profiling 把火焰加宽在真正烧时间的函数上。

```text
train_step · 100%
├── data loading          ← 变宽
│     └── DataLoader.__next__   ← 热点
├── forward               ← 变窄
└── backward              ← 变窄

字：62% of the step is fetching batches
修法：num_workers, pin_memory
```

cProfile 按每次调用的累计时间画成火焰。柱越宽越该修。这里该加 loader workers 和 pinned memory，而不是先改模型。你怀疑的 GPU 数学，往往不是瓶颈。

---

## 零基础名词表

动手之前先建立上下文。每个词按「是什么 / 本文干什么 / 怎么区分」写。

### tensor 的 shape / dtype / device

**是什么：** shape 是各维长度，例如 `[32, 784]` 表示 32 条样本、每条 784 个数。dtype 是元素类型，常见 `float32`。device 是这块数据住在 CPU、CUDA GPU 还是 Apple 的 MPS 上。  
**本文干什么：** 训练中途先看这三样，再谈 loss。  
**怎么区分：** 形状对不上会在矩阵乘法处报错。设备不一致可能直接 `RuntimeError`，也可能只是悄悄变慢。dtype 错了，后面的层可能算出 NaN。

### NaN / Inf

**是什么：** NaN 是 Not a Number，表示这次计算已经没有合法数值。Inf 是无穷大。  
**本文干什么：** loss 或梯度一旦变成 NaN，训练已经炸了。  
**怎么区分：** loss 停在很高的有限数字，是不收敛。loss 变成 NaN，是数值不稳定。

### `debug_print` 与 `breakpoint()`

**是什么：** `debug_print` 是一次打印 tensor 现场的函数。`breakpoint()` 会暂停程序，进入 Python 调试器，提示符是 `(Pdb)`。  
**本文干什么：** 前者适合每个可疑操作后扫一眼。后者适合 loss 爆了或变成 NaN 时停在现场。  
**怎么区分：** print 不打断训练。条件断点只在看起来不对时停下。一万步训练时，不要每一步都停。

### profiler：`cProfile` / `line_profiler` / `tracemalloc`

**是什么：** profiler 测量代码各部分用了多少时间和内存。  
**本文干什么：** `cProfile` 按累计时间列出函数。`line_profiler` 看热点函数里哪一行慢。`tracemalloc` 看 Python 层哪一行分配最多。  
**怎么区分：** `Timer` 是手写分段秒表，不在官方第二条目标的三个工具名单里。`cProfile` 看时间。`tracemalloc` 看内存分配，并给出文件名和行号。

### 数据泄漏

**是什么：** 测试时模型已经见过不该见的信息。训练集和测试集样本重叠，或标签、未来信息进了特征。  
**本文干什么：** 测试准确率异常高，例如第一轮就 99%，先当 bug。  
**怎么区分：** 过拟合通常是训练很好、测试变差。泄漏是测试分数好得不像真的。

### TensorBoard / `SummaryWriter`

**是什么：** TensorBoard 是把训练记录画成曲线和直方图的查看器。`SummaryWriter` 是 PyTorch 往磁盘写这些记录的入口。  
**本文干什么：** 训练时记下 loss、学习率、权重和梯度；之后用浏览器打开看趋势。  
**怎么区分：** TensorBoard 看跨很多 step 的变化。某一步某一个 tensor 的 shape，仍用 `debug_print` 或断点。

### OOM

**是什么：** Out of Memory，内存或显存不够。  
**本文干什么：** 前向就炸，常常是 batch 或模型太大。反向才炸，先查每一步有没有 `optimizer.zero_grad()`。  
**怎么区分：** `empty_cache()` 只释放空闲缓存。还活着的 tensor 不会因此消失。

---

## Build It

环境：Python 3，以及能 `import torch` 的环境。没有 torch 时，课内脚本只跑 memory 与 logging 两段并返回 1。

```bash
python -c "import torch; print(torch.__version__)"
```

### Part 1: Print Debugging (Yes, It Works)

print 调试不该被看不起。tensor 代码里，一次针对性 print 往往比单步进调试器更有用，因为要同时看到形状、dtype 和数值范围。

```python
def debug_print(name, tensor):
    print(
        f"  {name}: shape={tensor.shape}, dtype={tensor.dtype}, "
        f"device={tensor.device}, "
        f"min={tensor.min().item():.4f}, max={tensor.max().item():.4f}, "
        f"mean={tensor.mean().item():.4f}, "
        f"has_nan={tensor.isnan().any().item()}"
    )
```

签名是 `debug_print(name, tensor)`，名字在前。每个可疑操作后调用。找到 bug 后删掉 print。

最小演示：

```python
import torch

x = torch.randn(32, 784)
debug_print("input batch", x)

w = torch.randn(784, 128)
out = x @ w
debug_print("after matmul", out)

with_nan = out.clone()
with_nan[0, 0] = float("nan")
debug_print("with injected NaN", with_nan)
```

正常时应看到 `[32, 784]` 变成 `[32, 128]`，`has_nan=False`。注入 NaN 后，`min` / `max` / `mean` 都会变成 `nan`，`has_nan=True`。

### Part 2: Python Debugger (pdb and breakpoint)

把 `breakpoint()` 丢进训练循环，交互查看 tensor。

```python
def training_step(model, batch, criterion, optimizer):
    inputs, labels = batch
    outputs = model(inputs)
    loss = criterion(outputs, labels)

    if loss.item() > 100 or torch.isnan(loss):
        breakpoint()

    loss.backward()
    optimizer.step()
```

进入调试器后常用：

- `p outputs.shape` 看形状
- `p loss.item()` 看 loss
- `p torch.isnan(outputs).sum()` 数 NaN
- `p model.fc1.weight.grad` 看梯度
- `c` 继续，`q` 退出

这是条件调试：只在看起来不对时停下。一万步训练时，这一点很重要。课内脚本默认只打印这套模式，不会真的停住；要练习，需自己在循环里放 `breakpoint()`，并在真实终端运行。

练习要求：把 `breakpoint()` 放在 `loss.backward()` **之后**，在 `(Pdb)` 打印 `x.shape`、`x.device`、`next(model.parameters()).grad`，再 `c`。

### Part 3: Python Logging

调试超出快速检查时，用 logging 替换 print。

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    handlers=[
        logging.FileHandler("training.log"),
        logging.StreamHandler(),
    ],
)
logger = logging.getLogger(__name__)

logger.info("Starting training: lr=%.4f, batch_size=%d", lr, batch_size)
logger.warning("Loss spike detected: %.4f at step %d", loss.item(), step)
logger.error("NaN loss at step %d, stopping", step)
```

logging 带时间戳、级别，并且能同时写文件和屏幕。凌晨 3 点训练失败时，要的是日志文件，不是滚出屏幕的终端输出。`FileHandler` 和 `StreamHandler` 要一起配，否则屏幕上的 WARNING 不会进 `training.log`。

### Part 4: Timing Code Sections

先知道时间花在哪。

```python
import time

class Timer:
    def __init__(self, name=""):
        self.name = name

    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, *args):
        elapsed = time.perf_counter() - self.start
        print(f"[{self.name}] {elapsed:.4f}s")

with Timer("data loading"):
    batch = next(dataloader_iter)

with Timer("forward pass"):
    outputs = model(batch)

with Timer("backward pass"):
    loss.backward()
```

常见发现：data loading 占训练时间 60%。修法是 DataLoader 里 `num_workers > 0`，不是换更快的 GPU。

### Part 5: cProfile and line_profiler

需要比手写秒表更多信息时：

```bash
python -m cProfile -s cumtime train.py
```

这会按累计时间排序，显示每次函数调用。读表时看 `cumtime` 列。自己代码里累计时间最大的函数，就是最慢的那段。若表被库内部调用占满，不要把局部第一名直接当成业务瓶颈。

需要逐行时：

```bash
pip install line_profiler
```

```python
@profile
def train_step(model, data, target):
    output = model(data)
    loss = F.cross_entropy(output, target)
    loss.backward()
    return loss

# Run with: kernprof -l -v train.py
```

`@profile` 只在用 `kernprof` 跑时生效。普通 `python train.py` 会因为找不到 `profile` 而失败，查完要拿掉。

### Part 6: Memory Profiling

#### CPU Memory with tracemalloc

```python
import tracemalloc

tracemalloc.start()

# your code here
model = build_model()
data = load_dataset()

snapshot = tracemalloc.take_snapshot()
top_stats = snapshot.statistics("lineno")
for stat in top_stats[:10]:
    print(stat)
```

`start()` 之后才开始追踪。`statistics("lineno")` 按行汇总，第一行是分配最大的文件与行号。练习要求打印 `[:5]`。`tracemalloc` 追踪的是 Python 层分配，不是把 CUDA / MPS 上整块 tensor 数据都算进去。课内 `100` 个 `100×100` 列表，第一行常见 `count=101`：100 个 tensor 对象，加上列表本身。

若要看两次快照之间涨了多少，用 `compare_to(..., "lineno")`。本课演示用的是单次快照。

#### CPU Memory with memory_profiler

```bash
pip install memory_profiler
```

```python
from memory_profiler import profile

@profile
def load_data():
    raw = read_csv("data.csv")       # watch memory jump here
    processed = preprocess(raw)       # and here
    return processed
```

运行：`python -m memory_profiler your_script.py`。看逐行的 Mem usage 和 Increment。它默认看进程占用，和 `tracemalloc` 的 Python 层字节数不是同一把尺子。

#### GPU Memory with PyTorch

有 CUDA 时：

```python
import torch

if torch.cuda.is_available():
    print(torch.cuda.memory_summary())

    print(f"Allocated: {torch.cuda.memory_allocated() / 1e9:.2f} GB")
    print(f"Cached: {torch.cuda.memory_reserved() / 1e9:.2f} GB")
```

`memory_allocated()` 是已分配。课内把 `memory_reserved()` 标成 Cached。

碰到 OOM，按这个顺序：

1. 永远先减 batch size
2. `torch.cuda.empty_cache()` 释放缓存
3. 大中间量先 `del tensor`，再 `empty_cache()`
4. mixed precision（`torch.cuda.amp`）大约能把显存减半
5. 很深的模型用 gradient checkpointing，用计算换内存

**补充（Apple Silicon）：** 没有 CUDA 时，课内脚本走 MPS 分支，用 `torch.mps.current_allocated_memory()` 和 `torch.mps.empty_cache()`。不要假装跑过 `torch.cuda.memory_summary()`。一块 `10000×10000` 的 MPS tensor，分配后大约四百 MB 量级；`del` 再 `empty_cache()` 后应回到接近 0。还握在手里的 tensor，清缓存不会让数字掉下去。

### Part 7: Common AI Bugs and How to Catch Them

#### Shape Mismatch

最常见。tensor 是 `[batch, features]`，模型却要 `[batch, channels, height, width]`。

```python
def check_shapes(model, sample_input):
    print(f"Input: {sample_input.shape}")
    hooks = []

    def make_hook(name):
        def hook(module, inp, out):
            in_shape = inp[0].shape if isinstance(inp, tuple) else inp.shape
            out_shape = out.shape if hasattr(out, "shape") else type(out).__name__
            print(f"    {name}: {in_shape} -> {out_shape}")
        return hook

    for name, module in model.named_modules():
        if name:  # 跳过空名字的根模块
            hooks.append(module.register_forward_hook(make_hook(name)))

    with torch.no_grad():
        model(sample_input)

    for h in hooks:
        h.remove()
```

`register_forward_hook` 返回 handle，用完必须 `remove()`。钩子在该层 `forward` **成功返回之后**才触发。用 sample batch 在 `no_grad` 下跑一次，就能画出每一次形状变换。正常输入 `[4, 784]` 时，第一层应是 `[4, 784] -> [4, 256]`。若误把 `[4, 1, 28, 28]` 送进 `Linear(784, 256)`，前向会在矩阵乘法处失败，第 0 层的形状行不会出现。

#### NaN Loss

NaN 表示有东西炸了。常见原因：学习率太大；自定义 loss 除以零；对 0 或负数取 log；RNN 梯度爆炸。

```python
def detect_nan(model, loss, step):
    if torch.isnan(loss):
        print(f"NaN loss detected at step {step}")
        for name, param in model.named_parameters():
            if param.grad is not None:
                if torch.isnan(param.grad).any():
                    print(f"    NaN gradient in {name}")
                if torch.isinf(param.grad).any():
                    print(f"    Inf gradient in {name}")
        return True
    return False
```

`backward()` 遇到 NaN loss 不一定抛异常。要靠检测函数打印 step，再扫参数梯度。练习：把 dummy 模型的 forward 改成除以零，检测器必须打出带 step 的 NaN 警告。

#### Data Leakage

测试集 99% 准确率听起来很好，其实是 bug。

```python
def check_data_leakage(train_set, test_set, id_column="id"):
    train_ids = set(train_set[id_column].tolist())
    test_ids = set(test_set[id_column].tolist())
    overlap = train_ids & test_ids
    if overlap:
        print(f"DATA LEAKAGE: {len(overlap)} samples in both train and test")
        return True
    return False
```

还要查时间泄漏：用未来数据预测过去。按时间戳排序后再切分。没有表格库时，用两个 id 列表做集合交集，同样能看见重叠。

#### Wrong Device

不同设备上的 tensor 会运行时报错。但有时 tensor 静默留在 CPU，其余都在 GPU，训练只是变慢。

```python
def check_devices(model, *tensors):
    model_device = next(model.parameters()).device
    print(f"Model device: {model_device}")
    for i, t in enumerate(tensors):
        if t.device != model_device:
            print(f"  WARNING: tensor {i} on {t.device}, model on {model_device}")
```

课内 `debug_tools.py` 打印的是 `OK` / `MISMATCH`，教案示例写的是 `WARNING`。意思相同：拿模型第一个参数的 device，逐个对比传入 tensor。修好后，模型、输入、标签都要 `.to(device)`，并再跑至少一个训练 step，确认不再报设备错误。

#### 补充：`check_gradient_health`

课内脚本比教案 Part 7 多一个梯度体检：逐参数算 L2 范数，大于 100 或等于 0 就告警，最后打印总范数。它不替代 TensorBoard 直方图，适合在一次 `backward()` 后快速看梯度是不是全 0 或大得离谱。

```python
def check_gradient_health(model):
    total_norm = 0.0
    for name, param in model.named_parameters():
        if param.grad is not None:
            grad_norm = param.grad.data.norm(2).item()
            total_norm += grad_norm**2
            if grad_norm > 100:
                print(f"    WARNING: large gradient in {name}: {grad_norm:.2f}")
            if grad_norm == 0:
                print(f"    WARNING: zero gradient in {name}")
    total_norm = total_norm**0.5
    print(f"  Total gradient norm: {total_norm:.4f}")
    return total_norm
```

### Part 8: TensorBoard Basics

TensorBoard 显示训练内部随时间发生的事。

```bash
pip install tensorboard
```

若当前环境没有名为 `pip` 的命令，改用：

```bash
python -m pip install tensorboard
```

确认装好：

```bash
python -c "from torch.utils.tensorboard import SummaryWriter; print('ok')"
```

没装时会看到 `ModuleNotFoundError: No module named 'tensorboard'`。PyTorch 的 writer 依赖这个包。

```python
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter("runs/experiment_1")

for step in range(num_steps):
    loss = train_step(model, batch)

    writer.add_scalar("loss/train", loss.item(), step)
    writer.add_scalar("lr", optimizer.param_groups[0]["lr"], step)

    if step % 100 == 0:
        for name, param in model.named_parameters():
            writer.add_histogram(f"weights/{name}", param, step)
            if param.grad is not None:
                writer.add_histogram(f"grads/{name}", param.grad, step)

writer.close()
```

官方要点：

- `SummaryWriter(log_dir=None, ...)`：`log_dir` 是保存目录。不传时默认 `runs/当前时间_主机名`，每次运行都会变。课内显式写 `"runs/experiment_1"`，方便查找和对比。
- `add_scalar(tag, scalar_value, global_step=None)`：`tag` 是曲线名，建议写成 `loss/train` 这种分层名字；`scalar_value` 应是普通数字，所以 loss 要 `.item()`；`global_step` 是横轴步数。
- `add_histogram(tag, values, global_step=None)`：`values` 可以是 tensor，因为它要看一整组权重或梯度的分布。`backward()` 之前 `param.grad` 常常是 `None`，所以要先判断。
- `close()`：把尚未落盘的记录写完。

写完后目录里会出现 `events.out.tfevents.` 开头的事件文件。查看器要另起：

```bash
tensorboard --logdir=runs
```

`--logdir` 会从该目录往下递归查找事件文件。指到 `runs`，才能同时看到 `experiment_1`、`experiment_2`。默认在本机 `localhost` 打开页面，常见地址是 `http://localhost:6006/`。看完后在启动它的终端按 Ctrl+C。

怎么看：

| 看到的现象 | 课内解读 |
|------------|----------|
| Loss 不降 | 学习率太小，或模型结构有问题 |
| Loss 剧烈振荡 | 学习率太大 |
| Loss 变成 NaN | 数值不稳定，回到 NaN 那一节 |
| train loss 降、val loss 升 | 过拟合 |
| 权重直方图塌向 0 | 梯度消失 |
| 梯度直方图爆炸 | 需要 gradient clipping |

判断过拟合必须同时有 train 和 val 两条曲线。只看 train 下降，不够。

### Part 9: VS Code Debugger

交互调试时，配置 `launch.json`：

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Training",
            "type": "debugpy",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": false
        }
    ]
}
```

点行号槽设断点。Variables 面板看 tensor 属性。Debug Console 可在中途跑任意 Python。`justMyCode: false` 才能走进库代码，例如 logging 内部。这适合逐步看数据预处理的每一步变换。练习里的 `(Pdb)` 仍须在真实终端进一次，不能只用编辑器按钮代替。

---

## Use It

能抓住大多数 AI bug 的流程：

1. **训练前**：用 sample batch 跑 `check_shapes`，确认输入输出维数符合预期。
2. **前 10 步**：对 loss、outputs、gradients 用 `debug_print`，确认没有 NaN，数值范围合理。
3. **训练中**：记录 loss、学习率、梯度范数，用 TensorBoard 看。
4. **坏了**：在失败点丢 `breakpoint()`，交互查看 tensor。
5. **性能问题**：给 data loading、forward、backward 计时。接近 OOM 再 profile 内存。

---

## Ship It

跑工具脚本：

```bash
python phases/00-setup-and-tooling/12-debugging-and-profiling/code/debug_tools.py
```

脚本按顺序跑 10 段：print、计时、tracemalloc、形状、NaN、设备、梯度体检、GPU/MPS 内存、logging、条件断点说明。最后应出现 `All demos complete.`

`outputs/prompt-debug-ai-code.md` 是一份诊断提示。用法是：

1. 先分类：NaN/Inf、形状、不收敛、OOM、数据、设备、静默失败。
2. 再按类要诊断输出：梯度是否 NaN/Inf；输入 / 期望 / 输出 / 标签形状；学习率与若干步 loss；是否 shuffle；是否 `zero_grad`；batch、参数量、显存。
3. 修法要具体，不要只说「试试把学习率调小」。
4. 最后给一条对方能当场跑的验证步骤。

根因对照：

| 现象 | 先做什么 |
|------|----------|
| 几步之后才 NaN | 学习率太大，先降 10 倍，并加 gradient clipping |
| 一开始就 NaN | loss 里对 0 或负数取了 log，加 epsilon：`torch.log(x + 1e-8)` |
| 某一层 NaN | 查除零；`batch_size=1` 的 BatchNorm 会 NaN |
| loss 停在 `ln(num_classes)` | 模型在均匀瞎猜。10 类时大约 2.30。查 forward 是否被 `.detach()` 或 `no_grad` 切断 |
| loss 停在很高 | 损失函数用错。`CrossEntropyLoss` 要原始 logits，不要先 softmax |
| 先降后爆 | 后期学习率太大，用 scheduler |
| 训练很准、测试很差 | 过拟合 |
| 第一轮测试 99% | 数据泄漏 |
| 前向就 OOM | 减半 batch；CUDA 上可用 mixed precision |
| 反向才 OOM | 梯度在累积。每一步 `optimizer.zero_grad()`。只有故意做梯度累积时，才按累积步数再清零 |
| RuntimeError 提到 device | 全部 `.to(device)` |
| 训练慢、GPU 利用率低 | DataLoader 设 `num_workers=4` 或更高，并 `pin_memory=True` |

---

## Exercises

1. 跑 `debug_tools.py`，读每一段输出。改 dummy 模型，让 forward 除以零，再跑；`detect_nan` 必须打出带 step 的 NaN 警告。
2. 用 `cProfile` 剖析训练循环，找出最慢的函数。看 `cumtime` 列。
3. 用 `tracemalloc` 找出数据加载流程里分配内存最多的那一行。打印前 5 条，第一行是文件与行号。
4. 为一次简单训练接上 TensorBoard，判断是否过拟合。每个 epoch 把 train / val loss 写入 `SummaryWriter`，再 `tensorboard --logdir=runs`。train 继续降而 val 升，就是过拟合。
5. 在训练循环里使用 `breakpoint()`。在调试器提示符下查看 tensor 形状、设备和梯度。

Hints 原文要求：练习 1 先完整跑脚本再改 `demo_nan_detection`；练习 2 用 `python -m cProfile -s cumtime` 或 `cProfile.Profile()`；练习 3 在加载前 `start()`、之后 `take_snapshot()`；练习 4 看两条曲线；练习 5 断点放在 `loss.backward()` 之后。

---

## 新手向坑

**现象：** `pip install tensorboard` 提示 `command not found: pip`。  
**原因：** 当前 shell 找不到名叫 `pip` 的命令。虚拟环境里也可能只有 `pip3`，或要用解释器去调用模块。  
**处理：** 用将要跑训练的那个 Python：`python -m pip install tensorboard`。然后再测 `SummaryWriter` 能否导入。

**现象：** `from torch.utils.tensorboard import SummaryWriter` 报 `No module named 'tensorboard'`。  
**原因：** 装了 PyTorch，不等于装了 TensorBoard。  
**处理：** 先安装 `tensorboard` 包，再导入。

**现象：** 把 `[4, 1, 28, 28]` 送进第一层 `Linear(784, 256)`，只打印了 Input，没有第 0 层的 `in -> out`。  
**原因：** 钩子要等该层 forward 成功返回。矩阵乘法已经失败。  
**处理：** 先把输入收成 `[batch, 784]`，或换与四维输入匹配的层。

**现象：** 反向传播阶段才 OOM，显存一步比一步高。  
**原因：** PyTorch 默认累加梯度。上一步没 `zero_grad()`，梯度会越堆越多。  
**处理：** 标准顺序是 `zero_grad()` → forward → loss → `backward()` → `step()`。只有故意做梯度累积时，才隔若干步再清零。

**现象：** 在 `(Pdb)` 里输入 `q` 后出现 `BdbQuit`。  
**原因：** `q` 是退出调试器，调试器按中止处理。  
**处理：** 要继续训练用 `c`。真要离开再用 `q`。

---

## Checklist

1. 调试 AI 代码和调试普通网页应用，最根本的差别是什么？
2. profiler 测量的是什么？
3. 模型在测试集上 99% 准确率，首先该怀疑哪种 AI 特有的 bug？
4. profiling 训练循环的时间分配时，最常见的发现是什么？
5. 第 500 步出现 NaN loss，哪种做法能帮你找到根因？
6. 火焰图变宽的是哪一层？课内给出的修法是什么？
7. 条件 `breakpoint()` 为什么比每一步都停更适合长训练？train loss 降、val loss 升说明什么？

对应 `quiz.json`：第 1–2 题为课前概念，第 3–5 题为课后验收。第 6–7 题覆盖 figure、条件断点与过拟合曲线。

---

## 边界

本课覆盖：静默失败；三层调试；火焰图；print / 条件断点 / logging / Timer / cProfile / line_profiler / tracemalloc / memory_profiler / GPU 与 OOM；四类常见 bug；梯度体检；TensorBoard 读写与六种读图；VS Code `launch.json`；Use It 五步；Ship It 脚本与诊断提示；五道练习与 Hints；quiz。  
本课不覆盖：从零讲完一堂 PyTorch 训练课；真的租云 GPU；把调试器当成日常唯一手段而丢掉 print。mixed precision 与 gradient checkpointing 只保留在 OOM 清单里的位置与作用。无 CUDA 时，用本机 MPS 或「无 GPU」分支对照，不假装跑过 `nvidia-smi` 或 `memory_summary()`。

---

## References

- 上游全文：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md)
- [PyTorch · torch.utils.tensorboard](https://pytorch.org/docs/stable/tensorboard.html)
- [TensorBoard · Get started](https://www.tensorflow.org/tensorboard/get_started)
- figure `s0-flame-hot`：上游课页与 `site/figures-setup.js`
- 诊断提示：课内 `outputs/prompt-debug-ai-code.md`
