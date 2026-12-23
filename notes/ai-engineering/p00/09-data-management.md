# Data Management：加载、缓存、格式转换、可复现切分与大文件管理

> Data is the fuel. How you manage it determines how fast you go.  
> —— 上游课首题记（[Data Management · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/09-data-management/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 09 · Data Management** 全文：Learning Objectives → Problem → Concept mermaid → figure `s0-data-pipeline` → Build Step 1–8 → Datasets Used in This Course → Use It → Ship It → Exercises / Hints → Key Terms，并纳入 `quiz.json`。可跑入口：`code/data_utils.py`、`outputs/prompt-data-helper.md`。本课无 Further Reading、无 Common Mistakes 专节。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Language | Python |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~45 minutes |
| 课目录 | [09-data-management](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/09-data-management) |
| 互动课页 | [data-management](https://aiengineeringfromscratch.com/learn/setup-and-tooling/data-management) |
| 可跑切片 | [tracks/…/09-data-management](../../../tracks/ai-engineering/p00-setup-and-tooling/09-data-management/) |

读完应能：用 Hugging Face `datasets` 加载、流式读取并走本地缓存；在 CSV / JSON / Parquet / Arrow 之间转换并说明取舍；用固定 seed 做出可复现的 train / validation / test；用 `.gitignore`、Git LFS 或 DVC 管理大模型和大数据文件。

命令与 API 以课内 `docs/en.md`、`code/data_utils.py` 为准。`load_dataset`、`train_test_split`、`hf_hub_download`、`snapshot_download` 的入参与返回值对齐 Hugging Face 官方文档及课内锁定安装的库签名。凡标注「补充」的段落，均为本机版本对照、官方文档核对或课内脚本相对教案摘录的差异，**不冒充上游原文**。

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Load, stream, and cache datasets using the Hugging Face `datasets` library | 能 `load_dataset`；第二次加载走 `~/.cache/huggingface/datasets/`；`streaming=True` 得到按行到来的数据，不必先下全集 |
| 2 | Convert between CSV, JSON, Parquet, and Arrow formats and explain their tradeoffs | 能 `to_csv` / `to_json` / `to_parquet` 并用 `from_*` 读回；能讲清四种格式分工 |
| 3 | Create reproducible train/validation/test splits with fixed random seeds | 固定 seed 后两次划分的第一行相同；三份长度之和等于原长 |
| 4 | Manage large model and dataset files using `.gitignore`, Git LFS, or DVC | 能默写课内 gitignore 名单；能讲清 LFS 指针与 DVC 版本指针的差别；本课练习用 `.gitignore` |

---

## 零基础名词表

动手之前先建立上下文。每个词按「是什么 / 本文干什么 / 怎么区分」写。

### Hugging Face Hub

**是什么：** 托管和分享模型、数据集的平台。数据集 ID 常见形态是 `命名空间/名字`，例如 `stanfordnlp/imdb`。  
**本文干什么：** 本课的 IMDB、Wikipedia、Rotten Tomatoes、GLUE/`mrpc` 和 MiniLM 权重都从 Hub 取。  
**怎么区分：** Hub 不是 Python 虚拟环境，也不是 GitHub 代码仓。`datasets` 库按 ID 拉数据；`huggingface_hub` 按仓库下载模型文件。

### `datasets` 与 `load_dataset`

**是什么：** Hugging Face 的数据集加载库。官方签名中，`path` 是第一个位置参数；`name` 是可选配置名（第二个位置参数）；`split` 指定切分；`streaming` 默认 `False`。  
**本文干什么：** Step 2 起几乎每一步都调用它。  
**怎么区分：** 不指定 `split` 时返回 `DatasetDict`（全部预切分）；指定 `split` 且 `streaming=False` 时返回单个 `Dataset`；`streaming=True` 且指定 `split` 时返回 `IterableDataset`。

### Dataset / DatasetDict / IterableDataset

**是什么：** `Dataset` 是可按行索引的表；`DatasetDict` 按名字存放多份 `Dataset`；`IterableDataset` 按到达顺序产出样本。  
**本文干什么：** 对照「整集加载」和「流式」。  
**怎么区分：** 对 `IterableDataset` 写 `ds[0]` 会失败。要前 N 条就循环，满 N 条停下。脚本 `load_and_inspect` 默认 `split="train"`，返回的是单个 `Dataset`，看前几条用 `ds[:5]`，不要再写 `ds["train"]`。

### Cache（缓存）

**是什么：** 先前取回数据的本地副本，默认在 `~/.cache/huggingface/`。  
**本文干什么：** 数据集进 `datasets/`，模型进 `hub/`。第二次加载应明显更快。  
**怎么区分：** 「已经下过了」只是结果；缓存是磁盘上那份带路径的副本。`cache_summary()` 只统计 `datasets/`，不把 `hub/` 里的模型算进去。课末不删 `~/.cache/huggingface`，因为它是全机共用缓存。

### Streaming（流式）

**是什么：** 从远端按行处理，不必先把完整数据集下到磁盘。官方 `load_dataset` 文档写明：streaming 时不下载、不缓存整集，迭代时按需取。  
**本文干什么：** 大数据、只看前几条、或练习里限时计数时使用。内存占用与全集大小无关，保持常数。  
**怎么区分：** 不是「懒加载」一句就能概括。返回的 `IterableDataset` 只能顺着读。终端里出现 `README.md` 或 `Resolving data files`，是元数据，不是整集已经下完。

### CSV / JSON / Parquet / Arrow

**是什么：** 四种常见表格形态。CSV、JSON 是文本交换格式；Parquet 是列式磁盘格式；Arrow 是 `datasets` 在内存里用的列式格式，支持零拷贝读取。  
**本文干什么：** Step 4 转换并比较体积。`to_json` 默认写成 JSON Lines（一行一条）。  
**怎么区分：** Parquet 不是「压缩过的 CSV」。Arrow 也不是「更快的 dataframe」这么窄。课内结论：AI 工作里 Parquet 是最佳存储格式；Arrow 是内存里干活的格式；CSV / JSON 用于交换。

### train / validation / test

**是什么：** 三个命名子集，用在机器学习生命周期的不同阶段。  
**本文干什么：** train 学参数；validation 训练中途看进度、调参；test 全部训练和调参结束后做最终评估。  
**怎么区分：** 不要把三份都叫「训练数据」。同一份又练又考，分数会虚高。有的数据集已经预切；没有时自己切。

### seed

**是什么：** 随机划分时的种子。课内反复使用 `seed=42`。本机 `datasets` 的 `Dataset.train_test_split` 文档：`seed` 用来初始化默认随机生成器；传入固定整数后，同一数据、同一比例应得到同一划分。`shuffle` 默认 `True`。  
**本文干什么：** 同一数据版本、同一比例、同一 seed，每次得到同一批行。  
**怎么区分：** 只比较三份行数不够。还要比较各 split 第一行，或对前若干行做 fingerprint。数据集版本变了，即使 seed 相同，也可能得到不同划分。

### `.gitignore` / Git LFS / DVC

**是什么：** 三条处理大文件的路。gitignore 让大文件不进 git；LFS 在仓内留指针、真文件放另一台服务器；DVC 给数据和模型做版本，真数据可放 S3/GCS。  
**本文干什么：** Step 7。本课练习用 `.gitignore` 足够。  
**怎么区分：** gitignore 不能按版本找回旧数据。LFS 解决「团队用 git 共享权重」。DVC 解决「按版本复现实验」。只避免大文件进 Git，用 `.gitignore`；要按版本找回当时那份数据并复现实验，用 DVC。

### 本地存储 vs 云存储

**是什么：** 本地指本机磁盘，包括 HF cache；云指 `s3://`、`gs://` 这类对象存储路径。  
**本文干什么：** Step 8。约 10 GB 以下用本地；更大、要跨机器共享、或在远程 GPU 上微调时才考虑云。  
**怎么区分：** `dvc push` 推的是 DVC 管理的真实数据，不是 git 里的代码。没有云账号时，书面讲清命令意图即可，不要假装已经 push。

---

## The Problem

每个 AI 项目都从数据开始：找数据集、下载、转格式、切成训练/评估、再版本化，实验才能复现。每次手做又慢又容易错。需要一条可重复的工作流。手做最常见的失败是：前后两次实验用的数据集或划分对不上，结果无法比较。

---

## The Concept

上游 mermaid：

```mermaid
graph TD
    A["Hugging Face Hub"] --> B["datasets library"]
    B --> C["Load / Stream"]
    C --> D["Local Cache<br/>~/.cache/huggingface/"]
    B --> E["Format Conversion<br/>CSV, JSON, Parquet, Arrow"]
    E --> F["Data Splits<br/>train / val / test"]
    F --> G["Your Training Pipeline"]
```

主张：Hugging Face `datasets` 是 AI 加载数据的标准方式。下载、缓存、转格式、流式都是库内能力。另一支是格式转换 → 切分 → 训练流水线。

### figure `s0-data-pipeline`

图题主张：raw file, typed artifact, then seeded splits you can reproduce。

```text
data.csv  →  cast + dedupe  →  data.parquet  →  split(seed=42)  →  train / val / test
  raw                         typed                 versioned
```

三阶段：

| 阶段 | 文件 / 动作 | 含义 |
|------|-------------|------|
| raw | `data.csv` | 原始表，不原地改 |
| typed | `cast + dedupe` 之后的 `data.parquet` | 改类型、去重后的带类型存储 |
| versioned | `split(seed=42)` 得到的 train / val / test | 固定 seed 的划分 |

主张：原始 CSV 不原地改；每一步是脚本，seed 钉死，别人能再生你算指标时的那些行。底注：raw stays untouched; every step is re-runnable；same seed, same rows, every run。

---

## Build It

从空目录起步。课内安装原文是：

```bash
pip install datasets huggingface_hub
```

**补充：** 安装进隔离环境，不要装进系统 Python。可用：

```bash
uv venv .venv-l09
source .venv-l09/bin/activate
uv pip install datasets huggingface_hub
python -c "import datasets, huggingface_hub; print(datasets.__version__); print(huggingface_hub.__version__)"
```

一次本机验收得到 `datasets 5.2.0`、`huggingface_hub 2.8.0`。新开终端若出现 `python: command not found`，先重新 `source` 该环境。进入课目录后再跑脚本：

```bash
cd tracks/ai-engineering/p00-setup-and-tooling/09-data-management
# 克隆上游课仓时：cd phases/00-setup-and-tooling/09-data-management
python -c "import datasets, huggingface_hub; print('ok')"
```

### Step 1：安装

课内：`pip install datasets huggingface_hub`。验收：能 `import datasets` 与 `import huggingface_hub`。

### Step 2：加载数据集

```python
from datasets import load_dataset

dataset = load_dataset("stanfordnlp/imdb")
print(dataset)
print(dataset["train"][0])
```

首次下载 IMDB 影评集。之后从 `~/.cache/huggingface/datasets/` 加载。

`load_dataset` 本课用到的入参：

| 参数 | 含义 |
|------|------|
| `path` | 数据集 ID，第一个位置参数 |
| `name` | 可选 config，例如 Wikipedia 的 `"20231101.en"`、GLUE 的 `"mrpc"` |
| `split` | 可选。指定后返回单个 `Dataset`（非流式） |
| `streaming` | 可选，默认 `False`。`True` 时流式 |

不指定 `split` 时，IMDB 会给出 `train` / `test` / `unsupervised` 三份：25000 / 25000 / 50000。指定 `split="train"` 后行数是该份自己的 25000；`dataset["train"][0]` 含 `text` 与 `label`。指定 `split="unsupervised"` 则 `Rows` 为 50000。

**补充（本机一次观察）：** 第一次加载出现下载进度；第二次无下载进度条。缓存目录名形态为 `stanfordnlp___imdb`。未登录 Hub 时可能出现 `You are sending unauthenticated requests` 警告，这是限速提示，不是重新下载。

脚本对应函数：

```python
def load_and_inspect(dataset_name: str, config: str = None, split: str = "train"):
    kwargs = {"path": dataset_name}
    if config:
        kwargs["name"] = config
    if split:
        kwargs["split"] = split
    ds = load_dataset(**kwargs)
    print(f"Dataset: {dataset_name}")
    print(f"  Split: {split}")
    print(f"  Rows: {len(ds)}")
    print(f"  Columns: {ds.column_names}")
    print(f"  Features: {ds.features}")
    print(f"  First row: {ds[0]}")
    return ds
```

默认 `split="train"`。IMDB 默认调用打印 `Rows: 25000`。缺 `datasets` 时脚本打印 `Install the datasets library: pip install datasets` 并 `sys.exit(1)`。

### Step 3：流式加载

有的数据集大到装不进磁盘。`streaming=True` 按行加载，不必先下完整集。

```python
dataset = load_dataset("wikimedia/wikipedia", "20231101.en", split="train", streaming=True)

for i, example in enumerate(dataset):
    print(example["title"])
    if i >= 4:
        break
```

返回 `IterableDataset`。按到达顺序处理。内存占用与数据集大小无关。循环必须用 `for`，不能写 `dataset[0]`。

**补充：** 本机一次 Wikipedia 流式前 5 个 title 为 Anarchism、Albedo、A、Alabama、Achilles。

脚本对应函数固定 `split="train"`、`streaming=True`，`max_rows` 默认 5，返回已取到的行列表：

```python
def stream_dataset(dataset_name: str, config: str = None, max_rows: int = 5):
    kwargs = {"path": dataset_name, "split": "train", "streaming": True}
    if config:
        kwargs["name"] = config
    ds = load_dataset(**kwargs)
    rows = []
    for i, example in enumerate(ds):
        rows.append(example)
        if i >= max_rows - 1:
            break
    print(f"Streamed {len(rows)} rows from {dataset_name}")
    return rows
```

对 IMDB 调用默认参数，应打印 `Streamed 5 rows from stanfordnlp/imdb`。

### Step 4：四种格式

`datasets` 底层用 Apache Arrow。

```python
dataset = load_dataset("stanfordnlp/imdb", split="train")

dataset.to_csv("imdb_train.csv")
dataset.to_json("imdb_train.json")
dataset.to_parquet("imdb_train.parquet")
```

| Format | Size | Read Speed | Best For |
|--------|------|------------|----------|
| CSV | Large | Slow | Human readability, spreadsheets |
| JSON | Large | Slow | APIs, nested data |
| Parquet | Small | Fast | Analytics, columnar queries |
| Arrow | Small | Fastest | In-memory processing（`datasets` 内部格式） |

课内结论：AI 工作里 Parquet 是最佳存储格式；Arrow 是内存里干活的格式；CSV / JSON 用于交换。存盘反复读用 Parquet；给人用表格软件打开看用 CSV。

读回：

```python
from datasets import Dataset

Dataset.from_parquet("imdb_train.parquet")
Dataset.from_csv("imdb_train.csv")
Dataset.from_json("imdb_train.json")
```

**补充（本机一次观察）：** IMDB train 写出后 CSV / JSON 约 32M，Parquet 约 20M；`from_parquet` 读回 25000 行。格式转换不丢行。

脚本 `convert_format` 写出三种文件，打印字节数与 Parquet 相对 CSV 小多少倍，返回三路径字典。`load_from_parquet` / `load_from_csv` / `load_from_json` 分别调用 `Dataset.from_parquet` / `from_csv` / `from_json`，打印行数并返回 Dataset。

### Step 5：train / validation / test

- **Train**：模型从这里学（通常 80%）
- **Validation**：训练中途看进度（通常 10%）
- **Test**：训完后最终评估（通常 10%）

有的数据集已预切。自切示例：

```python
dataset = load_dataset("stanfordnlp/imdb", split="train")

split = dataset.train_test_split(test_size=0.2, seed=42)
train_val = split["train"].train_test_split(test_size=0.125, seed=42)

train_ds = train_val["train"]
val_ds = train_val["test"]
test_ds = split["test"]

print(f"Train: {len(train_ds)}, Val: {len(val_ds)}, Test: {len(test_ds)}")
```

必须设 seed。同一 seed 每次得到同一划分。

`train_test_split` 本课用到的入参：

| 参数 | 含义 |
|------|------|
| `test_size` | 划走的比例（如 `0.2`）或绝对条数 |
| `seed` | 固定随机划分；`None` 时每次可能不同 |
| `shuffle` | 默认 `True`，切之前先打乱 |

返回 `DatasetDict`，键为 `train` 与 `test`。`train_test_split` 一次只切成两份，所以要切两次才能得到三份。

**补充：** 上面这段课内代码对 25000 行 IMDB train 的实际结果是 `Train: 17500, Val: 2500, Test: 5000`，即 70/10/20，不是口头上的 80/10/10。同一 `seed=42` 再跑，Train 第一条开头相同。切分前会先打乱，所以第一条不再是原始 train 的第一条。

脚本 `make_splits` 默认才是 80/10/10：

```python
def make_splits(ds, train_ratio: float = 0.8, val_ratio: float = 0.1, seed: int = 42):
    test_ratio = 1.0 - train_ratio - val_ratio
    assert test_ratio > 0, "train_ratio + val_ratio must be less than 1.0"

    test_size = val_ratio + test_ratio
    split1 = ds.train_test_split(test_size=test_size, seed=seed)
    train_ds = split1["train"]

    val_fraction = val_ratio / test_size
    split2 = split1["test"].train_test_split(test_size=(1.0 - val_fraction), seed=seed)
    val_ds = split2["train"]
    test_ds = split2["test"]
    ...
    return {"train": train_ds, "val": val_ds, "test": test_ds}
```

对 25000 行 IMDB train 调用默认 `make_splits`，得到 20000 / 2500 / 2500。`train_ratio + val_ratio` 必须小于 1，否则没有 Test。

`fingerprint` 取前 `num_rows`（默认 100）行 JSON 序列化后 SHA-256，打印前 16 位十六进制。同一份未改动的数据应得同指纹。本机对 IMDB train 两次都是 `ed9c0ceb829d6207`。

### Step 6：下载并缓存模型

模型是大文件。`huggingface_hub` 负责下载和缓存。这和数据集缓存不是同一个子目录。

```python
from huggingface_hub import hf_hub_download, snapshot_download

model_path = hf_hub_download(
    repo_id="sentence-transformers/all-MiniLM-L6-v2",
    filename="config.json"
)
print(f"Cached at: {model_path}")

model_dir = snapshot_download("sentence-transformers/all-MiniLM-L6-v2")
print(f"Full model at: {model_dir}")
```

| 函数 | 必填入参 | 返回值 | 何时用 |
|------|----------|--------|--------|
| `hf_hub_download` | `repo_id`、`filename` | 该文件的本地路径 | 只要单个文件 |
| `snapshot_download` | `repo_id` | 整个快照目录的路径 | 后面要用权重、分词器等一整套 |

默认缓存到 `~/.cache/huggingface/hub/`。官方说明：已在缓存中的文件不会重复下载；返回路径指向缓存，不要改这份文件。

路径形态：

```text
~/.cache/huggingface/hub/models--sentence-transformers--all-MiniLM-L6-v2/snapshots/<commit>/config.json
```

`snapshot_download` 返回的路径停在 `<commit>` 目录，末尾没有文件名。

**补充（本机一次观察）：** 首次 `hf_hub_download` 出现 `config.json` 的 `612/612`，文件大小 612 bytes；第二次无进度条，路径不变。首次 `snapshot_download` 出现 `Fetching 30 files`、约 878MB；第二次仍 `Fetching 30 files`，但 `Download complete: 0.00B`，是在核对本机缓存，不是又从网上下了一遍。

脚本 `download_model_file` 调用 `hf_hub_download` 后打印路径与字节数。`cache_summary` 遍历 `CACHE_DIR`（`~/.cache/huggingface/datasets`）：无缓存则打印 `No HF cache found yet.`，否则打印文件数与 MB。MiniLM 的约 878MB 不会被算进 `cache_summary`。

### Step 7：大文件不要进 git

模型权重和大训练集不应进 git。三条路：

**Option A：`.gitignore`（最简单）**

```
*.bin
*.safetensors
*.pt
*.onnx
data/*.parquet
data/*.csv
models/
```

**Option B：Git LFS**

```bash
git lfs install
git lfs track "*.bin"
git lfs track "*.safetensors"
git add .gitattributes
```

仓库里是指针，真文件在另一台服务器。课内写 GitHub 免费 1 GB。clone 时先拿到指针，再由 LFS 拉真文件。

**Option C：DVC**

```bash
pip install dvc
dvc init
dvc add data/training_set.parquet
git add data/training_set.parquet.dvc data/.gitignore
git commit -m "Track training data with DVC"
```

git 提交的是 `.dvc` 与 `data/.gitignore`，不是 parquet 本身。真数据在 S3、GCS 或其他远端。

| Approach | Complexity | Best For |
|----------|-----------|----------|
| .gitignore | Low | Personal projects, downloaded data you can re-fetch |
| Git LFS | Medium | Teams sharing model weights via git |
| DVC | High | Reproducible experiments, large datasets, teams |

本课 `.gitignore` 够用。要跨机器复现当时那一份实验，再用 DVC。`.gitignore` 只挡住文件进 Git，不记录 v1/v2 版本；训练集改成 v2 后，本地原文件可能已被覆盖。

**补充：** 无 Git LFS 时，把三条命令与「指针 vs 真文件」讲清即可，不必改练习仓的 git 配置。禁止把权重或大数据提交进仓库。

### Step 8：本地与云存储

约 10 GB 以下用本地。HF cache 自动处理。

```python
import os

local_path = os.path.expanduser("~/.cache/huggingface/datasets/")

# s3_path = "s3://my-bucket/datasets/"
# gcs_path = "gs://my-bucket/datasets/"
```

`os.path.expanduser` 把开头的 `~` 换成家目录，打印出的是绝对路径，末尾是 `datasets`，不是 `hub`。注释行是云路径示例，不会去连 S3/GCS。

DVC 接远端：

```bash
dvc remote add -d myremote s3://my-bucket/dvc-store
dvc push
```

`dvc push` 推的是 DVC 管理的真实数据，不是 git 里的代码。Git 仍然只保存 `.dvc` 指针和版本记录。本课本地存储足够；云存储在远程 GPU 上微调时才变得相关。没有云账号时，书面讲清命令意图。

---

## Datasets Used in This Course

| Dataset | Lessons | Size | What It Teaches |
|---------|---------|------|----------------|
| IMDB | Tokenization, classification | 84 MB | Text classification basics |
| WikiText | Language modeling | 181 MB | Next-token prediction |
| SQuAD | QA systems | 35 MB | Question answering, spans |
| Common Crawl (subset) | Embeddings | Varies | Large-scale text processing |
| MNIST | Vision basics | 21 MB | Image classification fundamentals |
| COCO (subset) | Multimodal | Varies | Image-text pairs |

现在不必全下。每课会指定需要什么。

---

## Use It

```bash
python code/data_utils.py
```

脚本下载小数据集、转换、切分、打印摘要。缺 `datasets` 或 `huggingface_hub` 时打印安装提示并退出。

`code/data_utils.py` 主函数：

| 函数 | 入参 | 出参 / 打印 |
|------|------|-------------|
| `load_and_inspect` | `dataset_name`，可选 `config`、`split` 默认 `"train"` | 返回 Dataset；打印 Rows / Columns / Features / First row |
| `stream_dataset` | 数据集名，可选 config，`max_rows` 默认 5 | 固定 `split="train"`、`streaming=True`；返回已取到的行列表 |
| `convert_format` | Dataset、输出目录、文件名前缀 | 写出 csv/json/parquet；打印字节数与倍数 |
| `make_splits` | Dataset，默认 0.8 / 0.1 / seed 42 | `train_ratio + val_ratio` 必须小于 1；打印三份长度与百分比 |
| `download_model_file` | `repo_id`、`filename` | `hf_hub_download` 后打印路径与字节数 |
| `cache_summary` | 无 | 只遍历 `~/.cache/huggingface/datasets` |
| `load_from_parquet` / `from_csv` / `from_json` | 路径 | 打印行数并返回 Dataset |
| `fingerprint` | Dataset，默认前 100 行 | SHA-256 前 16 位十六进制 |

`__main__` 八段：

1. `load_and_inspect("cornell-movie-review-data/rotten_tomatoes", split="train")`
2. `stream_dataset` 同集 3 行，打印截断后的 `text`
3. 取 500 行 `convert_format` 到 `/tmp/data_utils_demo`
4. `make_splits` 80/10
5. `load_from_parquet` 读回并打印列名
6. `download_model_file` MiniLM 的 `config.json`
7. `fingerprint(ds)`
8. `cache_summary()`

结尾应出现 `All checks passed. Your data pipeline is ready.`

**补充（本机一次观察）：** 第 1 步 `rotten_tomatoes` train 8530 行，列 `text`、`label`；第 2 步 `Streamed 3 rows`；第 3 步 500 行样本的 Parquet 比 CSV 小 1.4 倍；第 4 步切成 400 / 50 / 50；第 5 步读回 500 行；第 6 步 `config.json` 仍是 612 bytes。第 8 步若刚下过新数据集，文件数与总大小会增加；多出来的是 `datasets` 缓存，不是 `hub` 里的 MiniLM。

完整脚本：

```python
import hashlib
import json
import sys
from pathlib import Path

try:
    from datasets import Dataset, load_dataset
except ImportError:
    print("Install the datasets library: pip install datasets")
    sys.exit(1)

try:
    from huggingface_hub import hf_hub_download
except ImportError:
    print("Install huggingface_hub: pip install huggingface_hub")
    sys.exit(1)


CACHE_DIR = Path.home() / ".cache" / "huggingface" / "datasets"


def load_and_inspect(dataset_name: str, config: str = None, split: str = "train"):
    kwargs = {"path": dataset_name}
    if config:
        kwargs["name"] = config
    if split:
        kwargs["split"] = split

    ds = load_dataset(**kwargs)
    print(f"Dataset: {dataset_name}")
    print(f"  Split: {split}")
    print(f"  Rows: {len(ds)}")
    print(f"  Columns: {ds.column_names}")
    print(f"  Features: {ds.features}")
    print(f"  First row: {ds[0]}")
    return ds


def stream_dataset(dataset_name: str, config: str = None, max_rows: int = 5):
    kwargs = {"path": dataset_name, "split": "train", "streaming": True}
    if config:
        kwargs["name"] = config

    ds = load_dataset(**kwargs)
    rows = []
    for i, example in enumerate(ds):
        rows.append(example)
        if i >= max_rows - 1:
            break

    print(f"Streamed {len(rows)} rows from {dataset_name}")
    return rows


def convert_format(ds, output_dir: str, name: str):
    output_path = Path(output_dir)
    output_path.mkdir(parents=True, exist_ok=True)

    csv_path = output_path / f"{name}.csv"
    json_path = output_path / f"{name}.json"
    parquet_path = output_path / f"{name}.parquet"

    ds.to_csv(str(csv_path))
    ds.to_json(str(json_path))
    ds.to_parquet(str(parquet_path))

    csv_size = csv_path.stat().st_size
    json_size = json_path.stat().st_size
    parquet_size = parquet_path.stat().st_size

    print(f"Format comparison for {name}:")
    print(f"  CSV:     {csv_size:>10,} bytes")
    print(f"  JSON:    {json_size:>10,} bytes")
    print(f"  Parquet: {parquet_size:>10,} bytes")
    print(f"  Parquet is {csv_size / parquet_size:.1f}x smaller than CSV")

    return {"csv": csv_path, "json": json_path, "parquet": parquet_path}


def make_splits(ds, train_ratio: float = 0.8, val_ratio: float = 0.1, seed: int = 42):
    test_ratio = 1.0 - train_ratio - val_ratio
    assert test_ratio > 0, "train_ratio + val_ratio must be less than 1.0"

    test_size = val_ratio + test_ratio
    split1 = ds.train_test_split(test_size=test_size, seed=seed)
    train_ds = split1["train"]

    val_fraction = val_ratio / test_size
    split2 = split1["test"].train_test_split(test_size=(1.0 - val_fraction), seed=seed)
    val_ds = split2["train"]
    test_ds = split2["test"]

    total = len(train_ds) + len(val_ds) + len(test_ds)
    print(f"Splits (seed={seed}):")
    print(f"  Train: {len(train_ds):>6} ({len(train_ds)/total:.1%})")
    print(f"  Val:   {len(val_ds):>6} ({len(val_ds)/total:.1%})")
    print(f"  Test:  {len(test_ds):>6} ({len(test_ds)/total:.1%})")

    return {"train": train_ds, "val": val_ds, "test": test_ds}


def download_model_file(repo_id: str, filename: str):
    path = hf_hub_download(repo_id=repo_id, filename=filename)
    size = Path(path).stat().st_size
    print(f"Downloaded {filename} from {repo_id}")
    print(f"  Path: {path}")
    print(f"  Size: {size:,} bytes")
    return path


def cache_summary():
    cache_path = CACHE_DIR
    if not cache_path.exists():
        print("No HF cache found yet.")
        return

    total_size = 0
    file_count = 0
    for f in cache_path.rglob("*"):
        if f.is_file():
            total_size += f.stat().st_size
            file_count += 1

    print(f"HF Dataset Cache: {cache_path}")
    print(f"  Files: {file_count}")
    print(f"  Total size: {total_size / (1024 * 1024):.1f} MB")


def load_from_parquet(path: str):
    ds = Dataset.from_parquet(path)
    print(f"Loaded {len(ds)} rows from {path}")
    return ds


def load_from_csv(path: str):
    ds = Dataset.from_csv(path)
    print(f"Loaded {len(ds)} rows from {path}")
    return ds


def load_from_json(path: str):
    ds = Dataset.from_json(path)
    print(f"Loaded {len(ds)} rows from {path}")
    return ds


def fingerprint(ds, num_rows: int = 100):
    sample = ds.select(range(min(num_rows, len(ds))))
    content = json.dumps([row for row in sample], default=str).encode()
    digest = hashlib.sha256(content).hexdigest()[:16]
    print(f"Dataset fingerprint (first {num_rows} rows): {digest}")
    return digest


if __name__ == "__main__":
    print("=" * 60)
    print("Data Management Utility")
    print("=" * 60)

    print("\n--- 1. Load and inspect a dataset ---")
    ds = load_and_inspect("cornell-movie-review-data/rotten_tomatoes", split="train")

    print("\n--- 2. Stream a dataset ---")
    rows = stream_dataset("cornell-movie-review-data/rotten_tomatoes", max_rows=3)
    for row in rows:
        print(f"  {row['text'][:80]}...")

    print("\n--- 3. Convert formats ---")
    small_ds = ds.select(range(500))
    paths = convert_format(small_ds, "/tmp/data_utils_demo", "rotten_tomatoes_sample")

    print("\n--- 4. Create train/val/test splits ---")
    splits = make_splits(small_ds, train_ratio=0.8, val_ratio=0.1, seed=42)

    print("\n--- 5. Reload from Parquet ---")
    reloaded = load_from_parquet(str(paths["parquet"]))
    print(f"  Columns: {reloaded.column_names}")

    print("\n--- 6. Download a model file ---")
    download_model_file("sentence-transformers/all-MiniLM-L6-v2", "config.json")

    print("\n--- 7. Dataset fingerprint ---")
    fingerprint(ds)

    print("\n--- 8. Cache summary ---")
    cache_summary()

    print("\n" + "=" * 60)
    print("All checks passed. Your data pipeline is ready.")
    print("=" * 60)
```

---

## Ship It

本课产物：

- `code/data_utils.py`：可复用的加载与缓存工具
- `outputs/prompt-data-helper.md`：按任务找对数据集并给出加载代码的提示词

helper 提示词角色：别人描述想做什么任务时，帮他找对数据集并给出加载代码。流程四步：

1. **澄清任务**：分类、生成、问答、摘要、翻译、向量、图像识别，或多模态。
2. **推荐数据集**：每条推荐给出 Hugging Face 数据集 ID、大小和条数、列/特征含义、为什么适合这个任务。课内例子包括 `stanfordnlp/imdb`、`rajpurkar/squad`、`nyu-mll/glue`（config: `mrpc`）。
3. **给出加载代码**：

```python
from datasets import load_dataset
ds = load_dataset("dataset_name", split="train")
```

4. **处理特殊情况**：大于 5 GB 改流式；需要 config 就写上，如 `load_dataset("glue", "mrpc")`；需要登录就提 `huggingface-cli login`；没有公开集就建议自建数据该怎么组织。

任务对照表：

| Task | Starter Dataset | HF ID |
|------|-----------------|-------|
| Text classification | Rotten Tomatoes | `cornell-movie-review-data/rotten_tomatoes` |
| Sentiment analysis | IMDB | `stanfordnlp/imdb` |
| Natural language inference | MNLI | `nyu-mll/glue` (config:`mnli`) |
| Question answering | SQuAD | `rajpurkar/squad` |
| Summarization | CNN/DailyMail | `abisee/cnn_dailymail`(config: `3.0.0`) |
| Translation | WMT | `wmt/wmt16`(config: `cs-en`) |
| Language modeling | WikiText | `Salesforce/wikitext` |
| Token classification | CoNLL-2003 | `lhoestq/conll2003` |
| Image classification | MNIST / CIFAR-10 | `ylecun/mnist` / `uoft-cs/cifar10` |
| Object detection | COCO | `detection-datasets/coco` |

学习与原型优先小数据集。推荐前核实 Hub 上是否存在；不确定就说不确定，并建议搜 [huggingface.co/datasets](https://huggingface.co/datasets)。文本分类入门优先 `cornell-movie-review-data/rotten_tomatoes`。大于 5 GB 应改用：

```python
load_dataset("dataset_name", split="train", streaming=True)
```

---

## Exercises

1. 加载 `glue` 数据集，配置名用 `mrpc`，查看前 5 条。每条都必须有 `sentence1`、`sentence2`、`label`。
2. 流式加载 `c4`，统计 10 秒内能处理多少条。跑两次；第一次含连接启动。
3. 同一数据集写成 CSV 与 Parquet，比大小；用 `load_from_parquet` 读回，行数不变。
4. 固定 seed 做 70/15/15 划分，并核对三份长度。

### Hints

**Exercise 1.** 调用 `load_and_inspect("glue", "mrpc")`，或直接 `load_dataset("glue", "mrpc")`，再打印前 5 条。每条必须有 `sentence1`、`sentence2`、`label`。

**补充：** 当前 Hub / `datasets` 要求带命名空间的 ID。课内短名 `glue` 可能报错，应改用 `nyu-mll/glue`。`load_and_inspect` 默认已是 train，看前 5 条用 `ds[:5]`。一次本机观察：train 3668 行，列含 `sentence1`、`sentence2`、`label`、`idx`；`label` 的 `ClassLabel` 名为 `not_equivalent`、`equivalent`，`1` 表示等价改写。

**Exercise 2.** 用 `streaming=True`，循环读取直到 `time.time()` 超过开始时间加 10 秒。打印计数；跑两次。一次本机观察：第一次 13603 条，第二次 22591 条。第二次更多，因为第一次还要拉 README、建连接、解析分片。

**Exercise 3.** 用 `to_csv` 与 `to_parquet` 写出同一份数据，用 `ls -lh` 或 `os.path.getsize` 比大小。再用 `load_from_parquet` 读回，确认行数不变。IMDB train：CSV 约 32M，Parquet 约 20M，读回 25000 行。

**Exercise 4.** 用固定 `seed` 调用两次 `train_test_split`：先切走 30%，再把这 30% 对半。三份长度之和必须等于原长；同一 seed 再跑，各 split 第一行相同。IMDB train 25000 行：17500 / 3750 / 3750。

---

## 常见坑

| 现象 | 原因 | 处理 |
|------|------|------|
| `python: command not found` | 新开终端后虚拟环境未激活 | `source` 本课隔离环境后再跑 |
| `load_dataset("glue", "mrpc")` 报仓库 ID 格式错误 | 当前库要求 `namespace/name` | 改用 `nyu-mll/glue` |
| 对 `load_and_inspect(...)` 的返回值写 `ds["train"]` | 默认已指定 `split="train"`，返回的是单个 Dataset | 用 `ds[:5]` 或 `ds[0]` |
| 流式数据集写 `dataset[0]` | `IterableDataset` 只能顺序读 | 用 `for` 循环，满 N 条停下 |
| 第二次加载仍看到 unauthenticated 警告 | 未登录 Hub 的限速提示 | 数据仍可能来自本地缓存；要更高限额再设 token |
| `cache_summary` 的 MB 远小于刚下的模型 | 它只统计 `datasets/`，不统计 `hub/` | 模型缓存去 `~/.cache/huggingface/hub/` 看 |
| Step 5 示例切出 70/10/20，和口头 80/10/10 不一致 | 教案示例代码与口头比例不是同一套切法 | 以代码输出为准；要 80/10/10 用 `make_splits` 默认参数 |
| 把大数据或 `.safetensors` 提交进 git | 未写 `.gitignore`，或误把真文件当 DVC 指针提交 | 用课内七行忽略名单；DVC 只提交 `.dvc` 与 `data/.gitignore` |

---

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Dataset split | "Training data" | A named subset (train/val/test) used at different stages of the ML lifecycle |
| Streaming | "Load it lazily" | Processing data row by row from a remote source without downloading the full dataset |
| Parquet | "Compressed CSV" | A columnar file format optimized for analytical queries and storage efficiency |
| Arrow | "Fast dataframe" | An in-memory columnar format used internally by the datasets library for zero-copy reads |
| Git LFS | "Git for big files" | An extension that stores large files outside the git repo while keeping pointers in version control |
| DVC | "Git for data" | A version control system for datasets and models that integrates with cloud storage |
| Cache | "Already downloaded" | A local copy of previously fetched data, stored at ~/.cache/huggingface/ by default |

---

## Checklist

1. 机器学习里为什么要分开 train、validation、test？  
2. Hugging Face Hub 在 AI/ML 工作流里主要用来做什么？  
3. 存机器学习数据集时，Parquet 相对 CSV 有什么优势？  
4. `load_dataset(..., streaming=True)` 做了什么？返回的对象能不能用下标取第一行？  
5. 什么时候该用 DVC，而不是只用 `.gitignore`？  
6. 同一 seed 切两次，怎样验收划分可复现？只比较三份行数够不够？  
7. 按任务找数据集时，helper 提示词要求推荐前先做什么？数据集大于 5 GB 要改用什么加载方式？  
8. `hf_hub_download` 与 `snapshot_download` 的返回值差在哪？`cache_summary` 统计的是哪个目录？

对应 `quiz.json`：第 1–2 题为课前概念，第 3–5 题为课后验收。第 6–8 题覆盖本课切分复现、helper 提示词与模型缓存，正文已给出判断依据。

---

## 边界

本课覆盖：安装 `datasets` / `huggingface_hub`、加载与数据集缓存、流式、四种格式、可复现切分、模型单文件与整仓下载、`.gitignore` / Git LFS / DVC、本地与云存储、课程数据集表、`data_utils.py` 全文、helper 提示词、四道练习与 quiz。  
本课不覆盖：从零训练分类模型、自己实现 Parquet 编解码、申请并配置真实 S3/GCS 账号、把 LFS/DVC 接到练习仓远程。`huggingface-cli login` 仅在数据集需认证时点到。`~/.cache/huggingface` 全机共用，收工保留。

---

## References

- 上游全文：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/09-data-management/docs/en.md)  
- [Hugging Face Datasets · Load](https://huggingface.co/docs/datasets/load_hub)  
- [Hugging Face Datasets · Stream](https://huggingface.co/docs/datasets/stream)  
- [Hugging Face Datasets · Process / Save](https://huggingface.co/docs/datasets/process)  
- [Hugging Face Datasets · Arrow](https://huggingface.co/docs/datasets/about_arrow)  
- [huggingface_hub · Download files](https://huggingface.co/docs/huggingface_hub/guides/download)  
- Figure `s0-data-pipeline`：上游课页 / `site/figures-setup.js`  
