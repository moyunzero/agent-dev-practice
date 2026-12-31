# Python for AI Engineering：先认后面课反复用的写法，再抓住不报错的错和慢循环

> Most code in this course uses the same small set of Python idioms. Learn that set here, before the math and model lessons depend on it.  
> —— 上游课首题记（[Python for AI Engineering · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/13-python-for-ai-engineering/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 13 · Python for AI Engineering** 全文：Learning Objectives → The Problem → Concept（统计表、名字指向对象、list 指针 / 数组数字、list / generator 与 figure `s0-list-vs-generator`）→ Idioms 1–10 → Build Step 1–6 → Use It → Ship It → Exercises / Hints → Key Terms → Further Reading，并纳入 `code/main.py`、`code/main.ts`、`code/tests/test_main.py`、`outputs/prompt-python-review.md` 与 `quiz.json`。本课无 Common Mistakes、无课级 README。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | Python, TypeScript |
| Prerequisites | Dev Environment, Python Environments |
| Time | ~120 minutes |
| 课目录 | [13-python-for-ai-engineering](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/13-python-for-ai-engineering) |
| 互动课页 | [python-for-ai-engineering](https://aiengineeringfromscratch.com/learn/setup-and-tooling/python-for-ai-engineering) |
| 切片 | [tracks/…/13-python-for-ai-engineering](../../../tracks/ai-engineering/p00-setup-and-tooling/13-python-for-ai-engineering/) |

读完应能：读写解包、f-string、推导式、dataclass 等课内高频写法；找出共享 list、可变默认参数、用尽的 generator 这三种不报错的错；只用标准库做出 CSV/JSON 加载、带种子切分和 mini-batch 生成器；用纯 Python 写点积、均值、标准差并测速度与内存；说明纯 Python 数字循环为何慢，以及 NumPy broadcasting 怎样把循环交给编译代码。

命令与形状以课内 `docs/en.md`、`code/main.py` 为准。`zip(..., strict=True)`、`@dataclass`、`pathlib.Path`、`csv`、`random.Random`、`timeit.repeat`、`tracemalloc.get_traced_memory`、NumPy broadcasting 对齐 Python 3.12 / NumPy 官方文档。凡标注「补充」的段落，均为官方文档核对或本机对照，**不冒充上游原文**。课块要求 Python 3.11+。课程为兼容 3.11，`main.py` 自带 `dot` 与 `batches`，不依赖 3.12 才有的 `math.sumprod` / `itertools.batched`。

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Read and write the idioms that most course code uses, from unpacking and f-strings to dataclasses and comprehensions | 能指出解包、f-string、推导式、dataclass 在课内各干什么 |
| 2 | Find three Python mistakes that give wrong results with no error: shared lists, mutable defaults, and used-up generators | 三种各能说一种错法和一种改法 |
| 3 | Build a CSV and JSON loader, a seeded split, and a mini-batch generator with only the standard library | 加载器交出 `Record`；同一种子切分可复现；`batches(range(10), 4)` 默认得 `4,4,2` |
| 4 | Write dot product, mean, and standard deviation in pure Python, and measure their speed and memory use | `dot` 用 `strict=True`；`best_time` 取最小值；`peak_bytes` 取峰值 |
| 5 | Explain why a pure-Python loop over numbers is slow, and how NumPy broadcasting moves the loop into compiled code | 能讲逐元素查类型与造对象；能讲 `(3,2)` 与 `(2,)` 如何对齐，以及 `keepdims` |

---

## 课堂心智总图

```text
后面课的数学 / 模型代码
        │
        ▼
一小撮写法：解包、f-string、推导式、dataclass、generator、with
        │
        ├── 三种静默错误：共享 list · 可变默认 · 用尽的 generator
        ├── 标准库工具包：Record 加载 · 带种子切分 · mini-batch · 纯 Python 向量
        └── 速度：list 存指针，循环走解释器；NumPy 连续 float64 + 编译循环 + broadcasting
```

做事顺序：先认写法，再查静默错误，再用标准库把数据变成可复现的训练输入，最后才决定数字循环留在纯 Python 还是交给 NumPy。标准化的均值和标准差只能来自训练集。

---

## 零基础名词表

下列名词按「是什么 / 在本文干什么 / 怎么区分」展开。读完这一节再进入动手代码。

### 名字与对象

**是什么：** 变量是贴在对象上的名字。赋值把名字绑到对象，不复制对象。  
**在本文干什么：** 解释为什么 `alias = weights` 之后改 `alias[0]`，`weights` 一起变。  
**怎么区分：** 数字、字符串、tuple 不可变，改不了内部；list、dict、set 可变。要独立副本用 `list(weights)` 或 `weights[:]`。

### list / tuple / dict / set

**是什么：** Python 四种内置集合。list 有序可变；tuple 有序不可变；dict 按插入顺序存键值；set 无序、元素唯一。  
**在本文干什么：** 样本和权重用 list；形状和冻结记录用 tuple；配置和 JSON 行用 dict；去重和交集用 set。  
**怎么区分：** 形状写成 `(32, 784)` 而不是 `[32, 784]`，因为 tuple 能当 dict 键，也不能被误改。

### 推导式与生成器表达式

**是什么：** 一行写出的循环。方括号得 list，花括号带冒号得 dict，花括号不带冒号得 set。圆括号得生成器表达式。  
**在本文干什么：** 课内几乎不用 `map` / `filter`，用推导式完成同样的变换和过滤。`sum(s * s for s in scores)` 一次取一个平方。  
**怎么区分：** `[i * i for i in range(n)]` 先做出完整 list；`(i * i for i in range(n))` 按需产出，内存不随 n 线性涨到全部平方都在。

### dataclass

**是什么：** 带字段标注的 class。`@dataclass` 根据标注写出 `__init__`、`__repr__`、`__eq__`。官方文档：[dataclasses](https://docs.python.org/3/library/dataclasses.html)。  
**在本文干什么：** `Record` 用 `frozen=True`，加载后的样本能进 set、能比较是否往返相等。  
**怎么区分：** 普通 class 要手写这三个方法。可变默认字段要用 `field(default_factory=list)`，不能写 `hidden: list[int] = []`。

### Iterable / Iterator / Generator

**是什么：** Iterable 是 `iter()` 能接受的对象。Iterator 每次 `__next__` 给出一项，结束时抛 `StopIteration`。Generator 是带 `yield` 的函数或生成器表达式产出的 iterator。  
**在本文干什么：** `batches` 返回 generator；每个 epoch 必须再调用一次 `batches()`。  
**怎么区分：** 调用带 `yield` 的函数时，函数体一行都不跑，先返回 generator。普通函数一调用就执行函数体。

### 闭包

**是什么：** 函数里面再定义的函数。内层函数保住创建它的外层函数当时的变量。  
**在本文干什么：** `make_standardizer` 在外层用训练行算出 `means` 和 `scales`，内层 `standardize` 一直拿着这些数。  
**怎么区分：** 闭包保住的是外层局部变量，不是全局配置。测试行只调用 `standardize`，不会改这些统计量。

### 上下文管理器

**是什么：** 配合 `with` 使用的对象。进入时 `__enter__`，离开时 `__exit__`。官方：[with 语句](https://docs.python.org/3.12/reference/compound_stmts.html#the-with-statement)、[contextlib.contextmanager](https://docs.python.org/3.12/library/contextlib.html#contextlib.contextmanager)。  
**在本文干什么：** `path.open(...)` 读完或中途抛错都会关文件；`TemporaryDirectory` 离开块后删临时目录。  
**怎么区分：** `@contextmanager` 装饰的生成器必须恰好 `yield` 一次。`yield` 前是准备，`finally` 是收尾。这和「按批吐数据」的 generator 不是同一种用法。

### Seed

**是什么：** 伪随机数生成器的起点。同一 seed 给出同一序列。官方：[random](https://docs.python.org/3.12/library/random.html)。  
**在本文干什么：** `random.Random(seed)` 做私有生成器，切分和造数据可复现。  
**怎么区分：** `random.seed(seed)` 改的是所有模块共用的全局生成器。库代码应自建 `Random` 实例。

### 向量化与 Broadcasting

**是什么：** 向量化指写下对整个数组的一次运算，循环由库的编译代码执行。Broadcasting 是 NumPy 在形状不同时按规则对齐维度。官方：[What is NumPy?](https://numpy.org/doc/stable/user/whatisnumpy.html)、[Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)。  
**在本文干什么：** `a @ b` 算点积；`(X - mu) / sigma` 做标准化。  
**怎么区分：** 向量化说的是「循环在哪一层跑」。Broadcasting 说的是「形状怎么对上」。按行 reduce 再和原数组算时，要用 `keepdims=True`。

---

## The Problem

后面各课用纯 Python 写数学和模型。541 个课内 Python 文件里，276 个 import `dataclasses`，187 个调用 `random.seed` 或创建 `random.Random`。这些写法不熟，就会把时间花在读语法上，而不是读数学。

Python 还有三种不报错却给错结果的行为：

1. 两个名字指向同一个 list，改一边两边都变。  
2. 默认参数把第一次创建的对象留到下一次调用。  
3. generator 走完一遍就空了，第二个 epoch 拿不到数据，loss 不再变化。

最后是速度。课内测试笔记本上，纯 Python 对一百万个 float 做点积大约 30 ms，NumPy 不到 1 ms。要知道原因，才能在「清楚的循环」和「数组运算」之间做选择。

---

## The Concept

### What the course code uses

课内用 `ast` 解析了 `phases/*/*/code/` 下全部 541 个 Python 文件。下表统计「至少用过一次该构造」的文件数。数字是写课时的快照，后面加课会变。

| Construct | Files | Share |
|-----------|------:|------:|
| Function definitions | 541 | 100% |
| `if __name__ == "__main__":` | 529 | 98% |
| f-strings | 517 | 96% |
| Tuple unpacking | 448 | 83% |
| Classes | 379 | 70% |
| List comprehensions | 375 | 69% |
| Type hints on functions | 342 | 63% |
| Generator expressions | 326 | 60% |
| Slices | 314 | 58% |
| `lambda` | 175 | 32% |
| `try` and `except` | 120 | 22% |
| `with` statements | 96 | 18% |
| Dict comprehensions | 93 | 17% |
| Generator functions with `yield` | 14 | 3% |

导入方面：340 个文件以 `from __future__ import annotations` 开头，276 个 import `dataclasses`。`math` / `random` / `json` 分别出现在 187 / 175 / 126 个文件。`collections` 70 个，`itertools` 仅 4 个。没有课调用 `map()` 或 `filter()`。带 `key=` 的 `sorted` / `min` / `max` / `.sort` 出现在 140 多个文件。本课把时间花在表上部的写法上。

### Names refer to objects

赋值绑定名字，不复制对象。两个名字指向同一 list 时，从任一名字修改，另一边都能看见。需要独立版本时显式拷贝。

### A list holds pointers, an array holds numbers

64 位 CPython 上，list 存 8 字节指针，每个 `float` 对象 24 字节。NumPy `float64` 数组把 8 字节原始值挨排放在一块内存里。

```mermaid
graph LR
    subgraph PY["Python list of 3 floats"]
        L["list object<br/>3 pointers, 8 bytes each"] --> F1["float object<br/>24 bytes"]
        L --> F2["float object<br/>24 bytes"]
        L --> F3["float object<br/>24 bytes"]
    end
    subgraph NP["NumPy float64 array of 3 values"]
        A["one data block<br/>3 values, 8 bytes each"]
    end
```

对 list 做循环时，解释器一条一条跑字节码。每个元素都要跟指针、查两个操作数的类型、调用 float 乘法、再新建一个 float 装结果。NumPy 在编译循环里对原始值做同样的算术：整块数组只查一次类型，不为每个元素新建 Python 对象。向量化代码描述的是对整个数组的一次运算，例如 `(x - mean) / std`，由库来跑循环。本课的向量函数按这个规则写：每个函数做一次数组运算，以后可以换成一次 NumPy 调用。

补充：三个 float 的 NumPy 数组，`dtype` 为 `float64`，`itemsize` 为 8，`nbytes` 为 24。这 24 字节是原始数值本身。对应的 Python list 另外还有三个 float 对象。

### A list holds every item, a generator holds one

list 推导式在下一行运行前做出全部元素。generator 在调用方要下一项时才做出一项。list 的内存随元素个数增长；generator 的内存几乎不随元素个数变。

generator 只能走一遍。最后一项之后每次再要都是 `StopIteration`，第二次 `for` 拿不到数据。训练每个 epoch 读一遍数据，所以每个 epoch 都要新建 generator。

带 `yield` 的函数在课内文件里不多。深度学习课的 data loader 是「一批一批的 iterable」，这个想法出现在每个训练循环里。

### figure `s0-list-vs-generator`

同一份磁盘上的 8 行：

```text
磁盘 8 行
   │
   ├── list(read_rows)          内存里 8 / 8     全部读完才能开始第一步
   └── batches(read_rows, 2)    内存里 2 / 8     第一批到了就能开始
```

`list(read_rows)` 把 8 行全部装进内存。`batches(read_rows, 2)` 每次只拿 2 行。同一批数据，内存不同。generator 用尽后，第二次再遍历拿不到行。

---

## The Idioms You Need

下列代码块各自独立。保存后用 `python3` 运行。需要 Python 3.11 或更新。

### 1. Values, collections, and unpacking

| Type | Example | Ordered | Can change | Typical use in the course |
|------|---------|---------|------------|---------------------------|
| `list` | `[0.5, 1.2]` | Yes | Yes | Samples, losses, weights |
| `tuple` | `(32, 784)` | Yes | No | Shapes, fixed records, dict keys |
| `dict` | `{"lr": 0.01}` | Insertion order | Yes | Configs, vocabularies, JSON rows |
| `set` | `{"cat", "dog"}` | No | Yes | Unique tokens, overlap checks |

```python
weights = [0.5, -1.2, 3.0]
alias = weights
alias[0] = 99.0
print(weights)

independent = list(weights)
independent[1] = 0.0
print(weights, independent)

grid = [[0] * 3] * 2
grid[0][0] = 1
print(grid)

grid = [[0] * 3 for _ in range(2)]
grid[0][0] = 1
print(grid)
```

```text
[99.0, -1.2, 3.0]
[99.0, -1.2, 3.0] [99.0, 0.0, 3.0]
[[1, 0, 0], [1, 0, 0]]
[[1, 0, 0], [0, 0, 0]]
```

`[[0] * 3] * 2` 做出的外层 list 里，两个引用指向同一个内层 list。推导式为每一行新建内层 list。后面数学课用 list 搭矩阵，要用推导式那种写法。

解包把序列的各项一次赋给多个名字。带星号的名字收集剩下的项。f-string 把表达式的值放进字符串，冒号后可写格式。

```python
shape = (32, 784)
batch_size, n_features = shape
first, *middle, last = [1, 2, 3, 4, 5]
x, y = 1.0, 3.0
x, y = y, x

config = {"lr": 0.01, "epochs": 5}
config["seed"] = 7
tokens = ["the", "cat", "sat", "on", "the", "mat"]
vocab = set(tokens)

print(batch_size, n_features, first, middle, last, x, y)
print(config.get("momentum", 0.9), "cat" in vocab, len(vocab))
print(f"lr={config['lr']:.0e} loss={0.123456:.3f} n={60_000:,} {batch_size=}")
```

```text
32 784 1 [2, 3, 4] 5 3.0 1.0
0.9 True 5
lr=1e-02 loss=0.123 n=60,000 batch_size=32
```

`dict.get` 在键缺失时返回默认值。set 上的 `in` 对任意大小的 set 都大约同样快。`{batch_size=}` 同时打印名字和值，便于调试。

切片 `a[start:stop:step]` 含 `start`、不含 `stop`。负索引从末尾数。list 的切片是新 list，大切片会复制全部指针。

```python
tokens = ["<s>", "the", "cat", "sat", "on", "the", "mat", "</s>"]
print(tokens[1:-1])
print(tokens[:3], tokens[-3:])
print(tokens[::2])
print(tokens[::-1][:2])
windows = [tokens[i:i + 3] for i in range(len(tokens) - 2)]
print(len(windows), windows[0])
```

```text
['the', 'cat', 'sat', 'on', 'the', 'mat']
['<s>', 'the', 'cat'] ['the', 'mat', '</s>']
['<s>', 'cat', 'on', 'mat']
['</s>', 'mat']
6 ['<s>', 'the', 'cat']
```

### 2. Comprehensions

```python
scores = [0.91, 0.42, 0.77, 0.15, 0.66]
labels = [1 if s >= 0.5 else 0 for s in scores]
high = [s for s in scores if s > 0.6]
squares = {i: i * i for i in range(4)}
lengths = {len(word) for word in ["a", "bb", "cc", "ddd"]}
sum_sq = sum(s * s for s in scores)

matrix = [[1, 2, 3], [4, 5, 6]]
transposed = [list(column) for column in zip(*matrix)]
flat = [v for row in matrix for v in row]

print(labels, high, squares, lengths, round(sum_sq, 4))
print(transposed, flat)
```

```text
[1, 0, 1, 0, 1] [0.91, 0.77, 0.66] {0: 0, 1: 1, 2: 4, 3: 9} {1, 2, 3} 2.0555
[[1, 4], [2, 5], [3, 6]] [1, 2, 3, 4, 5, 6]
```

末尾的 `if` 只保留部分项。`for` 前面可以写条件表达式 `a if condition else b`。两个 `for` 子句的顺序与两层嵌套循环相同。圆括号做出生成器表达式。`zip(*matrix)` 里的星号把每一行当作单独参数传进去，`zip` 再按位置配对。

### 3. Functions, arguments, and closures

```python
def clip(value, low=0.0, high=1.0):
    return max(low, min(high, value))


def train(data, *, lr=0.01, epochs=3):
    return f"{len(data)} samples, lr={lr}, epochs={epochs}"


def make_scaler(factor):
    def scale(values):
        return [v * factor for v in values]
    return scale


print(clip(1.7), clip(-3.0, low=-1.0), clip(0.4, high=0.3))
print(train([1, 2, 3], lr=0.1))
to_percent = make_scaler(100)
print(to_percent([0.25, 0.5]))
```

```text
1.0 -1.0 0.3
3 samples, lr=0.1, epochs=3
[25.0, 50.0]
```

参数列表里单独的 `*` 让后面的参数只能用关键字传入。`train(data, 0.1, 3)` 会 `TypeError`。内层 `scale` 使用创建它的函数里的 `factor`。只要 `scale` 还在，Python 就保住 `factor`。Build It 的 standardizer 用闭包保住训练集统计量。`lambda` 是没有名字的单表达式函数，课内多用作 `key=`。

默认值在执行 `def` 时只计算一次。之后每次走默认值的调用都拿到同一个对象。

```python
def add_bad(item, bucket=[]):
    bucket.append(item)
    return bucket


def add_good(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket


add_bad("a")
print(add_bad("b"))
add_good("a")
print(add_good("b"))
```

```text
['a', 'b']
['b']
```

list / dict / set 的默认值用 `None`，在函数内部新建对象。

### 4. Classes and dataclasses

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class Example:
    features: tuple[float, ...]
    label: int


@dataclass
class TrainConfig:
    lr: float = 0.01
    epochs: int = 5
    hidden: list[int] = field(default_factory=lambda: [64, 32])

    def describe(self):
        return f"lr={self.lr} epochs={self.epochs} hidden={self.hidden}"


ex = Example((1.5, 2.0), 1)
print(ex)
print(ex == Example((1.5, 2.0), 1), len({ex, Example((1.5, 2.0), 1)}))
print(TrainConfig(epochs=10).describe())
try:
    ex.label = 0
except AttributeError as err:
    print(type(err).__name__)
```

```text
Example(features=(1.5, 2.0), label=1)
True 1
lr=0.01 epochs=10 hidden=[64, 32]
FrozenInstanceError
```

`field(default_factory=...)` 给每个实例一份新 list。`len(ds)` 调用 `__len__`，`ds[2]` 调用 `__getitem__`。

```python
class SquaresDataset:
    def __init__(self, n):
        self.n = n

    def __len__(self):
        return self.n

    def __getitem__(self, index):
        if not 0 <= index < self.n:
            raise IndexError(index)
        return index, index * index


ds = SquaresDataset(4)
print(len(ds), ds[2])
print(list(ds))
```

```text
4 (2, 4)
[(0, 0), (1, 1), (2, 4), (3, 9)]
```

没有 `__iter__` 时，`for` 仍会用 `__getitem__` 从 0 起取，直到 `IndexError`。PyTorch 的 map-style dataset 同样靠 `__len__` 和 `__getitem__`。

### 5. Iterators and generators

```python
numbers = [10, 20, 30]
it = iter(numbers)
print(next(it), next(it), next(it))
try:
    next(it)
except StopIteration:
    print("no more items")


def countdown(n):
    while n > 0:
        yield n
        n -= 1


gen = countdown(3)
print(type(gen).__name__)
print(list(gen))
print(list(gen))
```

```text
10 20 30
no more items
generator
[3, 2, 1]
[]
```

```python
import os
import tempfile


def read_rows(path):
    with open(path, encoding="utf-8") as fh:
        header = fh.readline().rstrip("\n").split(",")
        for line in fh:
            yield dict(zip(header, line.rstrip("\n").split(",")))


with tempfile.TemporaryDirectory() as tmp:
    path = os.path.join(tmp, "rows.csv")
    with open(path, "w", encoding="utf-8") as fh:
        fh.write("x,label\n")
        fh.writelines(f"{i * 0.5},{i % 2}\n" for i in range(5))
    rows = read_rows(path)
    print(next(rows))
    print(sum(1 for _ in rows))
```

```text
{'x': '0.0', 'label': '0'}
4
```

`read_rows` 一次只在内存里留一行。示意代码用 `split(",")`；真 CSV 可能在引号字段里含逗号，Build It 改用 `csv` 模块。

```python
import sys

as_list = [i * i for i in range(1_000_000)]
as_generator = (i * i for i in range(1_000_000))
print(sys.getsizeof(as_list), sys.getsizeof(as_generator))
print(sum(as_list) == sum(as_generator))
```

64 位 CPython 上，list 大约报 8 MB，generator 大约 200 字节。`sys.getsizeof` 只统计 list 的指针，整数对象还要另占内存。Build It 用上一课的 `tracemalloc` 测真实峰值。

### 6. Context managers and exceptions

```python
import time
from contextlib import contextmanager


@contextmanager
def timer(label):
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"{label}: {(time.perf_counter() - start) * 1000:.1f} ms")


def parse_label(text):
    try:
        return int(text)
    except ValueError:
        raise ValueError(f"label must be an integer, got {text!r}") from None


with timer("sum of squares"):
    total = sum(i * i for i in range(200_000))

print(parse_label("3"))
try:
    parse_label("cat")
except ValueError as err:
    print("rejected:", err)
```

补充：官方规定，`__enter__()` 成功返回之后，离开 `with` 时 `__exit__()` 一定会被调用。`@contextmanager` 的入参是一个生成器函数，调用后必须恰好 yield 一次；出参是上下文管理器。块内未处理的异常会在 `yield` 处重新抛出，因此 `finally` 仍能跑。计时数字随机器变化。

`except` 要点名异常类型，例如 `ValueError` 或 `KeyError`。不写类型的 `except:` 也会接住 `KeyboardInterrupt`，循环里的 Ctrl+C 可能停不下来。输入不合法时抛出带信息的异常。自己的信息替换原 traceback 时加 `from None`。

### 7. Type hints, modules, and the main guard

```python
from __future__ import annotations

from collections.abc import Iterable, Sequence


def mean(values: Sequence[float]) -> float:
    if not values:
        raise ValueError("mean() needs at least one value")
    return sum(values) / len(values)


def count_tokens(docs: Iterable[str]) -> int:
    return sum(len(doc.split()) for doc in docs)


def main() -> None:
    print(mean([1.0, 2.0, 4.0]))
    print(count_tokens(["the cat sat", "on the mat"]))
    print(mean.__annotations__)


if __name__ == "__main__":
    main()
```

```text
2.3333333333333335
6
{'values': 'Sequence[float]', 'return': 'float'}
```

类型标注给人看，运行时不检查。mypy 这类检查器在运行前读它们。`from __future__ import annotations` 把标注存成字符串。`Sequence` 表示有 `len()` 和下标的对象；`Iterable` 表示能 `for` 的对象。直接运行文件时 `__name__` 为 `"__main__"`；被 import 时是模块名。有了 guard，`code/tests/` 才能 import `main.py` 而不启动 demo。

### 8. Files, JSON, CSV, and sorting

```python
import csv
import json
import tempfile
from pathlib import Path

rows = [
    {"text": "great movie", "label": 1, "score": 0.93},
    {"text": "boring plot", "label": 0, "score": 0.12},
    {"text": "fine acting", "label": 1, "score": 0.58},
]

with tempfile.TemporaryDirectory() as tmp:
    json_path = Path(tmp) / "reviews.json"
    json_path.write_text(json.dumps(rows, indent=2), encoding="utf-8")
    from_json = json.loads(json_path.read_text(encoding="utf-8"))

    csv_path = Path(tmp) / "reviews.csv"
    with csv_path.open("w", newline="", encoding="utf-8") as fh:
        writer = csv.DictWriter(fh, fieldnames=["text", "label", "score"])
        writer.writeheader()
        writer.writerows(rows)
    with csv_path.open(newline="", encoding="utf-8") as fh:
        from_csv = list(csv.DictReader(fh))

print(from_json == rows)
print(from_csv[0])

by_score = sorted(rows, key=lambda r: r["score"], reverse=True)
print([r["text"] for r in by_score])
print(max(rows, key=lambda r: r["score"])["text"])
print([r["text"] for r in sorted(rows, key=lambda r: (-r["label"], r["text"]))])
```

```text
True
{'text': 'great movie', 'label': '1', 'score': '0.93'}
['great movie', 'fine acting', 'boring plot']
great movie
['fine acting', 'great movie', 'boring plot']
```

补充：`pathlib.Path` 用 `/` 拼接路径；`read_text` / `write_text` 一次读写整个文件。始终写 `encoding="utf-8"`。JSON 保住数字类型；CSV 读回来每个字段都是字符串，必须自己转换。`csv` 文档要求打开时加 `newline=""`。`key=` 返回用来比较的值。tuple key 先比第一项，平手再比第二项。负号让较大的 label 排在前面。Python 的排序是稳定的。

### 9. Counting, grouping, and iterator tools

```python
from collections import Counter, defaultdict, deque
from itertools import chain, islice, product

labels = ["cat", "dog", "cat", "bird", "cat", "dog"]
counts = Counter(labels)
print(counts.most_common(2))

positions = defaultdict(list)
for i, label in enumerate(labels):
    positions[label].append(i)
print(dict(positions))

recent = deque(maxlen=3)
for loss in [2.0, 1.5, 1.2, 1.1, 0.9]:
    recent.append(loss)
print(list(recent), round(sum(recent) / len(recent), 3))

print(list(product([0.1, 0.01], [16, 32])))
print(list(chain([1, 2], [3], [4, 5])))
print(list(islice(range(100), 5, 10)))
```

```text
[('cat', 3), ('dog', 2)]
{'cat': [0, 2, 4], 'dog': [1, 5], 'bird': [3]}
[1.2, 1.1, 0.9] 1.067
[(0.1, 16), (0.1, 32), (0.01, 16), (0.01, 32)]
[1, 2, 3, 4, 5]
[5, 6, 7, 8, 9]
```

`Counter` 统计可哈希项。`defaultdict(list)` 在第一次用到新键时自动建空 list。`deque(maxlen=3)` 写入第四项时丢掉最旧的一项，适合最近若干步的 loss 窗口。`enumerate` 给出下标和元素。`product` 做超参网格。`chain` 把多个 iterable 首尾相接。`islice` 能给任意 iterator 切片，包括 generator。Build It 的 mini-batch 用 `islice`，因为 generator 不能写 `gen[0:n]`。

### 10. Why loops over numbers are slow

```python
import dis


def dot(a, b):
    total = 0.0
    for x, y in zip(a, b):
        total += x * y
    return total


dis.dis(dot)
```

从 `FOR_ITER` 到跳回它的那些指令，每个元素跑一遍，大约十条。指令名随 Python 版本变化。`sum`、`map`、`zip` 用 C 写成，循环里走字节码的步骤更少。Build It 在纯 Python 里测量这个效应，Use It 把整段循环交给 NumPy。

---

## Build It

完整实现是 `code/main.py`，测试是 `code/tests/test_main.py`。下面各块也可单独运行。

### Step 1: A record type and a dataset loader

```python
import csv
import json
import tempfile
from dataclasses import dataclass
from pathlib import Path


@dataclass(frozen=True)
class Record:
    features: tuple[float, ...]
    label: int


def row_to_record(row, names, label_field="label"):
    if label_field not in row:
        raise ValueError(f"row has no {label_field!r} field: {row}")
    if set(row) != {*names, label_field}:
        raise ValueError(f"row fields {list(row)} do not match {[*names, label_field]}")
    return Record(tuple(float(row[name]) for name in names), int(row[label_field]))


def load_records(path, label_field="label"):
    path = Path(path)
    if path.suffix == ".json":
        rows = json.loads(path.read_text(encoding="utf-8"))
    elif path.suffix == ".csv":
        with path.open(newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    else:
        raise ValueError(f"unsupported file type: {path.suffix!r}")
    if not rows:
        return []
    names = [key for key in rows[0] if key != label_field]
    return [row_to_record(row, names, label_field) for row in rows]


with tempfile.TemporaryDirectory() as tmp:
    csv_path = Path(tmp) / "data.csv"
    csv_path.write_text("x1,x2,label\n1.5,60,1\n1.8,82.5,0\n", encoding="utf-8")
    json_path = Path(tmp) / "data.json"
    json_path.write_text('[{"x1": 1.5, "x2": 60, "label": 1}]', encoding="utf-8")
    print(load_records(csv_path))
    print(load_records(json_path))
```

```text
[Record(features=(1.5, 60.0), label=1), Record(features=(1.8, 82.5), label=0)]
[Record(features=(1.5, 60.0), label=1)]
```

第一行决定特征名和顺序。JSON 标准不规定对象键序，所以 `row_to_record` 按第一行的名字读取，不依赖 JSON 对象自己的键序。缺 label、字段对不上、未知后缀都抛带信息的 `ValueError`。空文件返回 `[]`。`main.py` 还有 `save_records`，写回这两种格式。

`main.py` 的加载与保存：

```python
LABEL_FIELD = "label"


def record_to_row(record: Record) -> dict[str, float | int]:
    row: dict[str, float | int] = {f"x{i + 1}": v for i, v in enumerate(record.features)}
    row[LABEL_FIELD] = record.label
    return row


def save_records(records: Sequence[Record], path: str | Path) -> Path:
    path = Path(path)
    rows = [record_to_row(r) for r in records]
    if not rows:
        raise ValueError("no records to save")
    if path.suffix == ".json":
        path.write_text(json.dumps(rows, indent=2), encoding="utf-8")
    elif path.suffix == ".csv":
        with path.open("w", newline="", encoding="utf-8") as fh:
            writer = csv.DictWriter(fh, fieldnames=list(rows[0]))
            writer.writeheader()
            writer.writerows(rows)
    else:
        raise ValueError(f"unsupported file type: {path.suffix!r}")
    return path
```

### Step 2: A seeded train and test split

```python
import random


def train_test_split(items, test_fraction=0.2, seed=0):
    if not 0.0 < test_fraction < 1.0:
        raise ValueError(f"test_fraction must be between 0 and 1, got {test_fraction}")
    if len(items) < 2:
        raise ValueError(f"need at least 2 items to split, got {len(items)}")
    order = list(range(len(items)))
    random.Random(seed).shuffle(order)
    n_test = min(max(1, round(len(items) * test_fraction)), len(items) - 1)
    test = [items[i] for i in order[:n_test]]
    train = [items[i] for i in order[n_test:]]
    return train, test


items = list(range(10))
print(train_test_split(items, seed=1))
print(train_test_split(items, seed=1) == train_test_split(items, seed=1))
print(train_test_split(items, seed=2)[1])
print(items)
```

```text
([9, 7, 5, 3, 0, 4, 1, 2], [6, 8])
True
[5, 9]
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

补充：`random.Random([seed])` 创建独立生成器；模块顶层的 `random()`、`shuffle()` 绑在一个隐藏实例上。`random.seed(a=None, version=2)` 初始化那个全局生成器。课内统计：100 个文件调用 `random.seed`，96 个创建 `random.Random`。新代码用私有生成器。

函数打乱的是下标 list，输入 list 保持不变。同一种子永远得到同一切分。两侧至少各留 1 条，少于 2 条抛 `ValueError`。先切分，再做会从数据学习的步骤，例如标准化。训练/测试重叠会让测试分虚高。

### Step 3: A mini-batch generator

```python
from itertools import islice


def batches(items, batch_size, drop_last=False):
    if batch_size < 1:
        raise ValueError(f"batch_size must be at least 1, got {batch_size}")
    return _batch_iter(iter(items), batch_size, drop_last)


def _batch_iter(iterator, batch_size, drop_last):
    while True:
        batch = list(islice(iterator, batch_size))
        if not batch or (drop_last and len(batch) < batch_size):
            return
        yield batch


print(list(batches(range(10), 4)))
print(list(batches(range(10), 4, drop_last=True)))
squares = (i * i for i in range(7))
print([len(b) for b in batches(squares, 3)])

for epoch in range(2):
    sizes = [len(b) for b in batches(range(10), 4)]
    print(f"epoch {epoch}: {sizes}")
```

```text
[[0, 1, 2, 3], [4, 5, 6, 7], [8, 9]]
[[0, 1, 2, 3], [4, 5, 6, 7]]
[3, 3, 1]
epoch 0: [4, 4, 2]
epoch 1: [4, 4, 2]
```

检查放在普通函数 `batches` 里，真正 `yield` 在 `_batch_iter`。若把检查写进 generator 函数体，`batches(data, 0)` 调用时不会报错，要等到训练循环第一次 `next()` 才炸。`batches` 只要求 `iter()`，因此 list、文件、其他 generator 都能当源。每个 epoch 必须再调用一次 `batches()`。

### Step 4: Vector math and a standardizer

```python
import math


def dot(a, b):
    return sum(x * y for x, y in zip(a, b, strict=True))


def mean(values):
    if not values:
        raise ValueError("mean() needs at least one value")
    return sum(values) / len(values)


def std(values):
    mu = mean(values)
    return math.sqrt(sum((v - mu) ** 2 for v in values) / len(values))


def make_standardizer(rows):
    columns = list(zip(*rows))
    means = [mean(c) for c in columns]
    scales = [s if s > 0 else 1.0 for s in (std(c) for c in columns)]

    def standardize(row):
        return [(v - m) / s for v, m, s in zip(row, means, scales, strict=True)]

    return standardize


print(dot([1.0, 2.0, 3.0], [4.0, 5.0, 6.0]))
values = [2.0, 4.0, 4.0, 4.0, 5.0, 5.0, 7.0, 9.0]
print(mean(values), std(values))

train_rows = [(1.0, 100.0), (2.0, 300.0), (3.0, 500.0)]
standardize = make_standardizer(train_rows)
print([[round(v, 3) for v in standardize(r)] for r in train_rows])
print([round(v, 3) for v in standardize((4.0, 700.0))])
```

```text
32.0
5.0 2.0
[[-1.225, -1.225], [0.0, 0.0], [1.225, 1.225]]
[2.449, 2.449]
```

`strict=True` 时长度不同抛 `ValueError`；不写 `strict` 时 `zip` 在较短一侧停住，错得无声。`strict` 需要 Python 3.10+。`std` 除以 `n`，是总体标准差，对齐 `statistics.pstdev`。从样本估计更大总体的离散程度时才除以 `n - 1`。常数列标准差为 0，scale 改用 1。

### Step 5: A complete run

`code/main.py` 做 400 条两团数据，写成 CSV 和 JSON 再读回，然后切分，用训练集拟合标准化，再按 48 一条的 batch 累加各类中心。最近中心分类器保存每一类的平均特征向量，预测时选最近的那一类。`fit_centroids` 按 batch 累加，不必把整个训练集一次装进内存。`predict` 用带 `key=` 的 `min()` 找最近中心。

```python
def fit_centroids(labelled_batches):
    sums = {}
    counts = Counter()
    for batch in labelled_batches:
        for row, label in batch:
            previous = sums.get(label, [0.0] * len(row))
            sums[label] = [s + v for s, v in zip(previous, row, strict=True)]
            counts[label] += 1
    return {label: [s / counts[label] for s in sums[label]] for label in sorted(sums)}


def squared_distance(a, b):
    diff = [x - y for x, y in zip(a, b, strict=True)]
    return dot(diff, diff)


def predict(centroids, row):
    return min(centroids, key=lambda label: squared_distance(row, centroids[label]))
```

在上游仓库根目录：

```bash
python3 phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py
npx tsx phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.ts
```

```text
Python for AI engineering: a standard-library toolkit
data     400 records, CSV and JSON load back unchanged: True
split    320 train, 80 test, records in both: 0
batches  size 48: [48, 48, 48, 48, 48, 48, 32]
scale    train feature means after standardizing: [0.0, 0.0]
model    nearest-centroid test accuracy: raw 0.86, standardized 0.89
speed    dot product of 200,000 floats, best of 5:
           index loop         6.60 ms
           zip generator      5.93 ms
           map + mul          2.89 ms
memory   peak bytes to sum 100,000 squares:
           list              4,000,616
           generator               472
```

两个特征尺度差很多：第二维的离散程度大约是第一维的十倍，原始距离被第二维主导，所以 raw 准确率更低。速度和内存数字随机器变化。TypeScript 入口只用 Node 标准库，报告结构相同；随机源是 `mulberry32`，准确率不必与 Python 相同。`main.ts` 在文件末尾直接调用 `main()`。

测试：

```bash
python3 -m unittest phases/00-setup-and-tooling/13-python-for-ai-engineering/code/tests/test_main.py
```

覆盖加载往返、CSV 类型、自定义 label、缺字段、JSON 按第一行列序、未知后缀；切分大小、不相交、同/异种子、不改输入、非法 fraction；batch 尾巴、`drop_last`、generator 源、lazy、size 0 立刻报错；向量、标准化、模型、测量、demo。

### Step 6: Measure speed and memory

```python
import operator
import random
import time
import tracemalloc


def dot_index_loop(a, b):
    total = 0.0
    for i in range(len(a)):
        total += a[i] * b[i]
    return total


def dot_zip(a, b):
    return sum(x * y for x, y in zip(a, b, strict=True))


def dot_map(a, b):
    return sum(map(operator.mul, a, b))


def best_time(fn, *args, repeat=5):
    times = []
    for _ in range(repeat):
        start = time.perf_counter()
        fn(*args)
        times.append(time.perf_counter() - start)
    return min(times)


def peak_bytes(fn):
    tracemalloc.start()
    try:
        fn()
        return tracemalloc.get_traced_memory()[1]
    finally:
        tracemalloc.stop()


rng = random.Random(0)
a = [rng.random() for _ in range(1_000_000)]
b = [rng.random() for _ in range(1_000_000)]
for fn in (dot_index_loop, dot_zip, dot_map):
    print(f"{fn.__name__:15} {best_time(fn, a, b) * 1000:7.2f} ms")

print(peak_bytes(lambda: sum([i * i for i in range(100_000)])))
print(peak_bytes(lambda: sum(i * i for i in range(100_000))))
```

补充：`timeit.repeat(stmt, repeat=5, number=...)` 的返回值是长度为 `repeat` 的时间 list，报告 `min`。官方说明：其他进程只能让某一次变慢，最小值最接近真实成本。[timeit](https://docs.python.org/3.12/library/timeit.html)  
`tracemalloc.get_traced_memory()` 返回 `(current, peak)`。`peak_bytes` 取 `[1]`。对象释放后 `current` 会下降，`peak` 保留运行期间的最高占用。[tracemalloc](https://docs.python.org/3.12/library/tracemalloc.html)

课内 Python 3.11 笔记本：index loop 约 33 ms，zip 约 30 ms，`map` 约 14 ms。三者算术相同。`map` 更快，因为 `map` 和 `operator.mul` 用 C 写成。内存重复 figure：list 约 4 MB，generator 不到 1 KB。

---

## Use It

### The standard library versions

| You built | Standard library | Note |
|-----------|------------------|------|
| `mean`, `std` | `statistics.fmean`, `statistics.pstdev` | The tests compare against these |
| `dot` | `math.sumprod` | Python 3.12 or newer |
| `batches` | `itertools.batched` | Python 3.12 or newer, gives tuples |
| `best_time` | `timeit.repeat` | Also turns off garbage collection during the runs |
| `peak_bytes` | `tracemalloc` | The same module, with snapshots and per-line statistics |

```python
import statistics
import sys

values = [2.0, 4.0, 4.0, 4.0, 5.0, 5.0, 7.0, 9.0]
print(statistics.fmean(values), statistics.pstdev(values))

if sys.version_info >= (3, 12):
    import math
    from itertools import batched

    print(math.sumprod([1.0, 2.0, 3.0], [4.0, 5.0, 6.0]))
    print(list(batched(range(10), 4)))
```

```text
5.0 2.0
32.0
[(0, 1, 2, 3), (4, 5, 6, 7), (8, 9)]
```

课内 `batches` 产出 list；`itertools.batched` 产出 tuple。课程支持 3.11，所以 `main.py` 自带这两段。Python 3.11 上这块只打印第一行。

### The same math with compiled arrays

在 Lesson 6 的虚拟环境里安装 NumPy，例如 `uv pip install numpy`。课内代码和测试不需要它。

```python
import time

import numpy as np

n = 1_000_000
rng = np.random.default_rng(0)
a = rng.random(n)
b = rng.random(n)
a_list, b_list = a.tolist(), b.tolist()

start = time.perf_counter()
slow = sum(x * y for x, y in zip(a_list, b_list))
python_ms = (time.perf_counter() - start) * 1000

start = time.perf_counter()
fast = float(a @ b)
numpy_ms = (time.perf_counter() - start) * 1000

print(f"pure Python {python_ms:8.2f} ms")
print(f"NumPy       {numpy_ms:8.2f} ms")
print(f"difference  {abs(slow - fast):.1e}")
print(a.dtype, a.itemsize, a.nbytes)
```

课内笔记本上 NumPy 不到 1 ms，纯 Python 大约 30 ms。最后几位可以不同，因为两边加总乘积的顺序不同。浮点加法换顺序，结果会有细微差别。

NumPy 更快有三个原因：

1. 数组把原始 `float64`、每个 8 字节，放在一块内存里。float 的 list 每个值还要 8 字节指针加 24 字节对象。  
2. 循环在编译代码里跑。整块数组只查一次类型，不为每个元素新建 Python 对象。  
3. 数值挨在一起，NumPy 能用 SIMD：一条指令处理多个值。

数组特别小时，一次 NumPy 调用的固定开销可能大于很短的 Python 循环。Exercise 4 找本机上 NumPy 开始更快的尺寸。

### Broadcasting

```python
import numpy as np

X = np.array([[1.0, 100.0], [2.0, 300.0], [3.0, 500.0]])
mu = X.mean(axis=0)
sigma = X.std(axis=0)
Z = (X - mu) / sigma
print(X.shape, mu.shape, Z.shape)
print(Z.round(3))

norms = np.sqrt((X ** 2).sum(axis=1, keepdims=True))
print(norms.shape, (X / norms).shape)
```

```text
(3, 2) (2,) (3, 2)
[[-1.225 -1.225]
 [ 0.     0.   ]
 [ 1.225  1.225]]
(3, 1) (3, 2)
```

NumPy 从最后一维往前比。两维兼容的条件：相等，或其中一个是 1。缺的前导维当成 1。大小为 1 的维会沿较大的那一维重复使用，数据不复制。

| Shape of `X` | Shape of the other array | Result |
|--------------|--------------------------|--------|
| `(3, 2)` | `(2,)`，列均值 | `(3, 2)` |
| `(3, 2)` | `(3, 1)`，带 `keepdims=True` 的行范数 | `(3, 2)` |
| `(3, 2)` | `(3,)`，不带 `keepdims` 的行范数 | `ValueError` |

最后一行是常见错误：末维 2 对 3，两边都不是 1。按行 reduce 再和原数组组合时，保留 `keepdims=True`。

补充：`numpy.sum(a, axis=None, dtype=None, out=None, keepdims=False, ...)`。`axis` 指定沿哪一维求和；`keepdims=True` 时被减掉的轴留成大小为 1 的维，结果才能和原数组广播。官方：[numpy.sum](https://numpy.org/doc/stable/reference/generated/numpy.sum.html)。

---

## Ship It

本课产出 `outputs/prompt-python-review.md`。给它一个文件或一份 diff。它按下面顺序检查：

1. 共享可变对象：两个名字指向同一 list；`[[x] * n] * m`；可变默认参数；dataclass 的 list/dict 默认值。  
2. Iterator / generator：读了两遍；参数检查写在 generator 函数体里；只为交给 `sum` 而先建 list。  
3. 可复现：无种子；库代码改全局 seed；原地 shuffle 调用方的 list。  
4. 训练/测试分离：统计量含测试集；同一记录出现在两侧。  
5. 文件：`open` 不用 `with` 或不用 utf-8；CSV 不用 `newline=""` 或手写 `split(",")`；字段当数字却不转换；缺字段仍继续。  
6. 异常与静默截断：裸 `except:`；`zip` 不写 `strict=True`；除以可能为 0 的标准差或计数。  
7. 数值速度：训练步里对上万数字做纯 Python 循环；能广播却按行写 Python 循环；按行 reduce 后不用 `keepdims`；计时只报一次或报平均值。  
8. 结构：import 时就跑的模块级代码；用 tuple/dict 传固定字段；公开函数没有类型标注。

报告表四列：Location / Problem / Why it matters / Fix。风险顺序：先错误结果，再失去可复现，再速度，再结构。修法写成可粘贴代码。最后给一条能跑的验证，例如同一种子切分两次并比较，或让 batch generator 跑两个 epoch 并数各 epoch 的批次数。

可变默认的最小对照：

```python
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item("a"))
print(add_item("b"))
```

未改时两次打印 `['a']` 然后 `['a', 'b']`。改成 `bucket=None` 并在函数内新建后，第二次只打印 `['b']`。

---

## Exercises

1. 从 `main.py` 运行 `run_demo(seed=8)`。找出变化的输出行和不变的输出行。解释切分大小为什么不变。  
2. 用纯 Python 写 `median(values)`。在奇数长度和偶数长度上对照 `statistics.median`。  
3. 写 `stream_records(path)`，从 CSV 一次 yield 一条 `Record`。做一份 200,000 行的文件。用 `tracemalloc` 比较 `stream_records` 与 `load_records` 的峰值内存。  
4. 分别用纯 Python 和 NumPy 写 `matvec(matrix, vector)`。用 `best_time` 测尺寸 4、64、1024。找出本机上 NumPy 开始更快的尺寸。  
5. 按 The Concept 做构造扫描。对 `phases/*/*/code/*.py` 使用 `ast.parse` 和 `ast.walk`。统计含 `ast.ListComp`、`ast.Yield`、`ast.With` 的文件数，并与表对照。

### Hints

**Exercise 1.** import `run_demo`，分别以 `seed=7` 和 `seed=8` 调用，再用 `format_report` 打印。来自随机数据的值会变；切分大小只取决于 `n` 和 `test_fraction`。

**Exercise 2.** 先排序一份副本。奇数长度取中间项，偶数长度取中间两项的平均。对照 `[3, 1, 2]` 与 `[4, 1, 3, 2]`，结果必须与 `statistics.median` 相同。

```python
import statistics

def median(values):
    if not values:
        raise statistics.StatisticsError("no median for empty data")
    arr = sorted(values)
    n = len(arr)
    mid = n // 2
    if n % 2 == 1:
        return arr[mid]
    return (arr[mid - 1] + arr[mid]) / 2
```

**Exercise 3.** 保留 `load_records` 的解析步骤，改为 `yield` 每条 `Record`。用 `save_records` 与 `make_dataset(200_000)` 造文件。比较 `peak_bytes(lambda: load_records(path))` 与 `peak_bytes(lambda: sum(1 for _ in stream_records(path)))`。必须在 `peak_bytes` 的 callable 里把 generator 消费掉，否则只测到创建 generator 的成本。峰值应明显更小。

**Exercise 4.** 纯 Python 版以 `dot` 为模型，对每一行调用一次。NumPy 版用 `np.array(matrix) @ np.array(vector)`。比时间前两个结果必须相等。

**Exercise 5.** `Path.read_text` 读文件，`ast.parse` 解析，用 `any(isinstance(node, ast.ListComp) for node in ast.walk(tree))` 判断一种构造。每个文件只计一次。表上的数字会随仓库变化，以当场扫描为准。

---

## Key Terms

| Term | What people say | What it means |
|------|-----------------|----------------|
| Iterable | "Something you can loop over" | An object that `iter()` accepts, such as a list, a file, or a generator |
| Iterator | "A cursor" | An object whose `__next__` method returns one item per call and raises `StopIteration` at the end |
| Generator | "A lazy list" | An iterator from a `yield` function or a generator expression. It makes each item on request and runs only once. |
| Comprehension | "A one-line loop" | An expression that builds a list, dict, or set from an iterable, with an optional filter |
| Closure | "A function inside a function" | A function that keeps variables from the function that created it |
| Dataclass | "A struct" | A class whose `__init__`, `__repr__`, and `__eq__` methods Python writes from the annotated fields |
| Context manager | "A with block" | An object that runs setup code at the start of a `with` block and cleanup code at the end, even after an exception |
| Seed | "The random number" | The start value of a pseudo-random generator. The same seed gives the same sequence. |
| Vectorized code | "Fast code" | Code that applies one operation to a whole array, so that compiled code runs the loop |
| Broadcasting | "Automatic shape matching" | The NumPy rules that combine arrays of different shapes by using size-1 dimensions again, with no copy |

---

## Further Reading

- [The Python Tutorial: Data Structures](https://docs.python.org/3/tutorial/datastructures.html)：list、tuple、set、dict 与推导式。  
- [The Python Tutorial: Classes](https://docs.python.org/3/tutorial/classes.html)：作用域、class、迭代器、生成器。  
- [dataclasses](https://docs.python.org/3/library/dataclasses.html)：装饰器全部选项，含 `frozen` 与 `field`。  
- [collections](https://docs.python.org/3/library/collections.html)：`Counter`、`defaultdict`、`deque`。  
- [itertools](https://docs.python.org/3/library/itertools.html)：`islice`、`chain`、`product`、`batched`。  
- [Sorting Techniques](https://docs.python.org/3/howto/sorting.html)：`key=`、稳定排序、多关键字。  
- [timeit](https://docs.python.org/3/library/timeit.html)：怎样测一小段代码，以及为什么报告最小值。  
- [random](https://docs.python.org/3/library/random.html)：全局生成器、`random.Random`、可复现。  
- [PEP 255: Simple Generators](https://peps.python.org/pep-0255/)：当初为什么加入 `yield`。  
- [NumPy: Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)：完整形状规则与图。  
- [Harris et al., Array programming with NumPy, Nature 585, 2020](https://doi.org/10.1038/s41586-020-2649-2)：NumPy 数组的设计与速度原因。

---

## 新手向坑

**现象：** 第二次 `for batch in batch_gen` 一个 batch 都没有，第二个 epoch 的 loss 不再变。  
**原因：** generator 只能走一遍。  
**处理：** 每个 epoch 重新调用 `batches(train, batch_size)`。

**现象：** `(X / norms)` 抛 `ValueError: operands could not be broadcast together with shapes (3,2) (3,)`。  
**原因：** 按行 `sum` 时没写 `keepdims=True`，`norms` 变成 `(3,)`，末维 2 对 3。  
**处理：** `sum(axis=1, keepdims=True)`，得到 `(3, 1)`。

**现象：** CSV 读回来的 `label` 是 `'1'`，拿去和整数比较失败，或特征无法做减法。  
**原因：** `csv` 模块把每个字段都读成字符串。  
**处理：** `float(...)` / `int(...)` 转换。加载器 `row_to_record` 已经做了这一步。

---

## Checklist

1. 同一训练脚本跑两次，测试分不一样。怎样让训练集/测试集切分每次都相同？  
2. 调用一个带 `yield` 的函数，返回的是什么？  
3. `batches(range(10), 4)` 且默认 `drop_last=False`，各批大小是什么？  
4. 为什么纯 Python 对一百万个 float 做点积，比 NumPy 慢很多？  
5. `def add(item, bucket=[]):` 先 `add(1)` 再 `add(2)`，第二次返回什么？为什么？  
6. 标准化特征时，均值和标准差必须从哪一份数据算？

对应 `quiz.json`：pre 1 题，check 3 题，post 2 题。

---

## 边界

本课覆盖：课内写法地图；三种静默错误；list 指针与 NumPy 连续值；list / generator 与 figure；Idioms 1–10；标准库加载、切分、batch、向量与标准化；完整 demo、测试、TypeScript 对照；测速测内存；标准库对照与 NumPy / broadcasting；Ship It 审查提示；五道练习与 Hints；Key Terms；Further Reading；quiz。  
本课不覆盖：从零讲完一门计算机导论；把 NumPy 扩成完整数组编程手册；展开 TypeScript 语言本身。SIMD 只保留「一条指令处理多个值」。`timeit` 关掉 GC 的细节不展开。

与上一课的关系：Lesson 12 用 `tracemalloc` 和 `Timer` 看训练过程；本课把同一套测量接到纯 Python 数字循环和 list / generator 峰值上。

---

## References

- 上游全文：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/13-python-for-ai-engineering/docs/en.md)
- [dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [random](https://docs.python.org/3/library/random.html)
- [timeit](https://docs.python.org/3/library/timeit.html)
- [tracemalloc](https://docs.python.org/3/library/tracemalloc.html)
- [csv](https://docs.python.org/3/library/csv.html)
- [NumPy Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- figure `s0-list-vs-generator`：上游课页与 `site/figures-python.js`
- 审查提示：课内 `outputs/prompt-python-review.md`
