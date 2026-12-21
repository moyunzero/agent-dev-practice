# Docker for AI：用同一镜像固定 CUDA、PyTorch 与多服务环境

> Containers make "works on my machine" a thing of the past.  
> —— 上游课首题记（[Docker for AI · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 07 · Docker for AI** 全文：Learning Objectives → Problem → Concept → Why AI needs Docker → Key vocabulary → container patterns → figure `s0-image-layers` → Build Step 1–7 → Use It / No GPU → Exercises / Hints → Key Terms，并纳入 `quiz.json`。可跑入口：`code/Dockerfile`、`code/docker-compose.yml`。本课无 `outputs/`、无 Ship It。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | Docker |
| Prerequisites | Phase 0, Lessons 01 and 03 |
| Time | ~60 minutes |
| 课目录 | [07-docker-for-ai](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/07-docker-for-ai) |
| 互动课页 | [docker-for-ai](https://aiengineeringfromscratch.com/learn/setup-and-tooling/docker-for-ai) |
| 可跑切片 | [tracks/…/07-docker-for-ai](../../../tracks/ai-engineering/p00-setup-and-tooling/07-docker-for-ai/) |

读完应能：从 Dockerfile 构建带 CUDA / PyTorch 的开发镜像；用 volume 保住模型与数据；说明 NVIDIA Container Toolkit 与 `--gpus` 的分工；用 Compose 同时拉起开发容器与 Qdrant，并用服务名互访。

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Build a GPU-enabled Docker image with CUDA, PyTorch, and AI libraries from a Dockerfile | `docker build` 得到镜像；容器内 `torch.__version__` 以 `2.6.0` 开头 |
| 2 | Mount host directories as volumes to persist models, datasets, and code across container rebuilds | `-v` 挂上代码 / 模型 / 数据；停容器后宿主机文件仍在 |
| 3 | Configure the NVIDIA Container Toolkit to expose GPUs inside containers | Linux+NVIDIA：按课内步骤安装并以 `nvidia-smi` 验收；macOS/WSL2 可跳过安装，但须能讲清 toolkit 与驱动的分工 |
| 4 | Orchestrate multi-service AI applications (inference server + vector database) using Docker Compose | `compose up` 后从 AI 容器访问 `http://qdrant:6333/collections` 得到 JSON |

---

## 零基础名词表

动手之前先建立上下文。每个词按「是什么 / 本文干什么 / 怎么区分」写。

### Image（镜像）

**是什么：** 只读模板，相当于菜谱。由 Dockerfile 构建出来，里面冻住了操作系统用户态、Python、库和启动约定。  
**本文干什么：** 课内镜像名 `ai-dev`。同一份镜像在笔记本和 GPU 服务器上应跑出相同用户态。  
**怎么区分：** 镜像是静态文件；容器是镜像跑起来之后的进程。删容器不等于删镜像。`docker images` 看镜像，`docker ps` 看正在跑的容器。

### Container（容器）

**是什么：** 镜像的运行实例。它隔离文件系统、进程和网络，但**共用宿主机内核**，所以比虚拟机轻、启动以秒计。  
**本文干什么：** `docker run` 或 `docker compose up` 之后出现的 `ai-dev`、Jupyter、Qdrant 进程。  
**怎么区分：** 虚拟机自带完整客户操作系统和内核；容器没有自己的内核。课内把容器叫 “Lightweight VM” 只是口语，准确定义以「用宿主机内核的隔离进程」为准。

### Dockerfile

**是什么：** 按顺序书写的文本说明书。Docker 逐条执行 `FROM` / `RUN` / `WORKDIR` 等指令来构建镜像。  
**本文干什么：** `code/Dockerfile` 规定 CUDA 底图、Python 3.12、PyTorch 2.6.0+cu124 和科学计算栈。  
**怎么区分：** Dockerfile 描述**如何构建镜像**；`docker-compose.yml` 描述**如何同时启动多个容器**。改了依赖应改 Dockerfile 再 rebuild，只在 Jupyter 里临时 `pip install` 不会写进镜像。

### Image layer（镜像层）

**是什么：** Dockerfile 里几乎每一条指令都会生成一层只读层。未改动的层可以缓存，后续构建直接复用。  
**本文干什么：** 理解为何第一次 build 很慢、第二次很快；也理解为何改 `FROM` 底图后，后面各层几乎都要重做。  
**怎么区分：** 层缓存加速的是**构建**；volume 保住的是**运行期写到宿主机的数据**。二者不是同一件事。

### Volume / volume mount

**是什么：** 把宿主机目录映射进容器路径。容器停止或删除后，写在该目录里的文件仍留在宿主机。  
**本文干什么：** `-v $(pwd):/workspace`、`-v ~/models:/models`、`-v ~/datasets:/data`。7B 模型 fp16 约 14GB，不应每次重建都重新下载。  
**怎么区分：** Dockerfile 里的 `VOLUME ["/workspace", "/models"]` 只声明挂载点；**真正绑到你 Mac/Linux 上的某个文件夹，靠运行时的 `-v` 或 Compose 的 `volumes:`**。只写 `VOLUME` 不会自动挂上 `~/models`。

### Base image（基础镜像）

**是什么：** `FROM` 指定的起点，决定预装了什么。  
**本文干什么：** 课内默认 `nvidia/cuda:12.4.1-devel-ubuntu22.04`。  
**怎么区分：** `devel` 带 `nvcc` 与编译工具，适合编 flash-attn；`runtime` 只留运行库；`pytorch/pytorch:…-runtime` 已预装 PyTorch；`python:3.12-slim` 无 CUDA，只适合 CPU。

### NVIDIA Container Toolkit

**是什么：** 运行时挂钩（runtime hook）。让 Docker 通过 `--gpus` 把**宿主机 GPU** 交给容器。  
**本文干什么：** Linux + NVIDIA 上按 Step 2 安装。CUDA **toolkit** 放在镜像里；GPU **driver** 留在宿主机。  
**怎么区分：** Toolkit 不是把驱动再装进容器。没有 Toolkit / 没有 `--gpus` 时，容器看不见卡。macOS 与 WSL2 课内写明可跳过本步安装。

### Docker Compose

**是什么：** 用一份 YAML 定义多容器应用的工具。`docker compose up` 按文件创建网络、卷并启动服务。  
**本文干什么：** 同时起 `ai-dev`（Jupyter）和 `qdrant`（向量库）。  
**怎么区分：** 单容器用 `docker run`；多服务用 Compose。同一 Compose 网络里，容器互访用**服务名**当主机名（`qdrant`），不要写 `localhost`——容器里的 localhost 是它自己。

### 端口映射 `-p` 与 `EXPOSE` 与 `0.0.0.0`

**是什么：** `-p 宿主机端口:容器端口` 把宿主机端口转到容器。`EXPOSE` 只是镜像元数据声明。容器内服务若要被外面访问，必须监听 `0.0.0.0`，不能只听 `127.0.0.1`。  
**本文干什么：** Jupyter 用 `-p 8888:8888` 且 `--ip=0.0.0.0`；练习 3 的 Flask 用 `-p 5000:5000` 且 `host="0.0.0.0"`。  
**怎么区分：** 只改 Dockerfile 的 `EXPOSE 5000`、运行时不加 `-p`，宿主机浏览器打不开容器服务。Flask 日志里的 `127.0.0.1` 是**容器内部**回环，不是笔记本自己的地址。

---

## The Problem

笔记本上是 PyTorch 2.3、CUDA 12.4、Python 3.12；同事是 2.1、CUDA 11.8、Python 3.10。同一份模型代码换机器就崩。Dockerfile 把解释器、CUDA 用户态库和 Python 依赖钉在同一镜像里，两边按同一说明书构建即可。

AI 栈通常同时依赖：Python、PyTorch、CUDA 驱动、cuDNN、系统 C 库，以及需要精确编译器版本的 flash-attn 等包。虚拟环境解决「同一台机器上的 Python 包冲突」，解决不了「换一台机器后 CUDA / 系统库对不上」。

---

## The Concept

Docker 把代码、运行时、库和系统工具装进称为容器的隔离单元。它常被比作轻量虚拟机，差别是共享宿主机内核，因此启动是秒级而不是分钟级。

```mermaid
graph TD
    subgraph without["Without Docker"]
        A1["Your machine<br/>Python 3.12<br/>CUDA 12.4<br/>PyTorch 2.3"] -->|crashes| X1["???"]
        A2["Their machine<br/>Python 3.10<br/>CUDA 11.8<br/>PyTorch 2.1"] -->|crashes| X2["???"]
        A3["Server<br/>Python 3.11<br/>CUDA 12.1<br/>PyTorch 2.2"] -->|crashes| X3["???"]
    end

    subgraph with_docker["With Docker — Same image everywhere"]
        B1["Your machine<br/>Python 3.12 | CUDA 12.4<br/>PyTorch 2.3 | Your code"]
        B2["Their machine<br/>Python 3.12 | CUDA 12.4<br/>PyTorch 2.3 | Your code"]
        B3["Server<br/>Python 3.12 | CUDA 12.4<br/>PyTorch 2.3 | Your code"]
    end
```

无 Docker：三台机器三套版本，模型互拷即崩。有 Docker：三台机器跑同一镜像里的同一套 Python / CUDA / PyTorch / 代码。

### Why AI projects need Docker more than most

1. **GPU drivers are fragile.** CUDA 12.4 代码不能直接跑在 CUDA 11.8 上。Toolkit 把 CUDA toolkit 留在容器内，通过宿主机 GPU 驱动使用显卡。  
2. **Model weights are large.** 7B 参数 fp16 约 14GB。Volume 把宿主机 `models` 目录挂进容器，重建不必重下。  
3. **Multi-service architectures are common.** 真实应用往往是推理服务 + 向量库 + 可选前端。Compose 用一条命令编排。

### Key vocabulary

| Term | What it means |
|------|----------------|
| Image | A read-only template. Your recipe. Built from a Dockerfile. |
| Container | A running instance of an image. Your kitchen. |
| Dockerfile | Instructions to build an image. Layer by layer. |
| Volume | Persistent storage that survives container restarts. |
| docker-compose | A tool for defining multi-container applications in YAML. |

### Common container patterns in AI

```
Dev Container
  Full toolkit. Editor support. Jupyter. Debugging tools.
  Used during development and experimentation.

Training Container
  Minimal. Just the training script and dependencies.
  Runs on GPU clusters. No editor, no Jupyter.

Inference Container
  Optimized for serving. Small image. Fast cold start.
  Runs behind a load balancer in production.
```

本课构建的 `ai-dev` 属于 **Dev**：带 Jupyter 与调试空间。训练镜像会更瘦；推理镜像追求体积与冷启动。

### Figure `s0-image-layers`

课内图意：Dockerfile 把层叠成镜像；`docker run` 之后，笔记本与云 GPU 机器得到字节级一致的容器。

```text
FROM cuda:12.4          ← 底层
python 3.12
pip: torch
COPY train.py           ← 顶层（本课示例图；正文 Dockerfile 用挂载代码而非 COPY）

        docker run
       /            \
your laptop      cloud GPU box
container · identical
```

主张：镜像是整叠层的冻结快照；同一镜像在任何宿主机上应给出相同用户态。未改动的层可缓存。

---

## Build It

以下命令默认已克隆**上游课仓**，并在该仓**根目录**执行（Compose 一步除外，见 Step 6）。

### Step 1: Install Docker

```bash
# macOS
brew install --cask docker
open /Applications/Docker.app

# Ubuntu
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in for group change to take effect
```

验收：

```bash
docker --version
docker run hello-world
```

`docker --version` 证明 CLI 可用；`hello-world` 证明能拉镜像并创建容器。Ubuntu 把用户加入 `docker` 组后必须重新登录，否则仍会权限失败。

### Step 2: Install NVIDIA Container Toolkit（Linux with NVIDIA GPU）

本步让容器访问 GPU。**macOS 与 Windows（WSL2）可跳过安装**；Docker Desktop 在这些平台上的 GPU 通路与 Linux 不同。本课镜像面向 x86_64 Linux + NVIDIA；Apple Silicon 上的 GPU 课业用 Lesson 01 的 MPS 原生跑。

```bash
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

验收：

```bash
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

若输出里有 GPU 信息，Toolkit 工作正常。无 NVIDIA 的机器不要假装跑通这一步：机制上记住「toolkit 在运行时暴露宿主机 GPU，`--gpus` 是开关」。

### Step 3: Understand base images

选对底图能省掉大量调试时间。

```
nvidia/cuda:12.4.1-devel-ubuntu22.04
  Full CUDA toolkit. Compilers included.
  Use for: building packages that need nvcc (flash-attn, bitsandbytes)
  Size: ~4 GB

nvidia/cuda:12.4.1-runtime-ubuntu22.04
  CUDA runtime only. No compilers.
  Use for: running pre-built code
  Size: ~1.5 GB

pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime
  PyTorch pre-installed on top of CUDA.
  Use for: skipping the PyTorch install step
  Size: ~6 GB

python:3.12-slim
  No CUDA. CPU only.
  Use for: inference on CPU, lightweight tools
  Size: ~150 MB
```

| 底图 | 预装重点 | 典型用途 | 课内约体积 |
|------|----------|----------|------------|
| `cuda:…-devel` | 完整 toolkit + `nvcc` | 需要现场编译 CUDA 扩展 | ~4 GB |
| `cuda:…-runtime` | 运行库，无编译器 | 只跑已构建好的代码 | ~1.5 GB |
| `pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime` | CUDA + PyTorch | 跳过自己装 PyTorch | ~6 GB |
| `python:3.12-slim` | CPython，无 CUDA | CPU 推理、轻量工具 | ~150 MB |

注意：换成 `runtime` **只缩小 CUDA 底图**。若 Dockerfile 后续仍 `apt-get install build-essential`，镜像里仍可能有 Ubuntu 的 `gcc`。课内 Hints 说 runtime「去掉编译器和头文件」，指的是 CUDA devel 组件（如 `nvcc`），不是自动卸掉你后来 apt 装上的工具链。

### Step 4: Write a Dockerfile for AI development

课内 `code/Dockerfile` 全文如下（练习 3 会再追加 Flask 层，见 Exercises）：

```dockerfile
FROM --platform=linux/amd64 nvidia/cuda:12.4.1-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    software-properties-common \
    git \
    curl \
    build-essential \
    && add-apt-repository -y ppa:deadsnakes/ppa \
    && apt-get update && apt-get install -y --no-install-recommends \
    python3.12 \
    python3.12-venv \
    python3.12-dev \
    && rm -rf /var/lib/apt/lists/*

RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.12 1

RUN curl -sSL https://raw.githubusercontent.com/pypa/get-pip/3b73145063be545b649ad9ca83ea8da5fc915a4f/public/get-pip.py -o /tmp/get-pip.py \
    && echo "a341e1a43e38001c551a1508a73ff23636a11970b61d901d9a1cad2a18f57055  /tmp/get-pip.py" | sha256sum -c - \
    && python /tmp/get-pip.py \
    && rm /tmp/get-pip.py \
    && update-alternatives --install /usr/bin/pip pip /usr/local/bin/pip3.12 1

RUN python -m pip install --no-cache-dir --upgrade pip setuptools wheel

RUN python -m pip install --no-cache-dir \
    torch==2.6.0+cu124 \
    torchvision==0.21.0+cu124 \
    torchaudio==2.6.0+cu124 \
    --index-url https://download.pytorch.org/whl/cu124

RUN python -m pip install --no-cache-dir \
    numpy \
    pandas \
    scikit-learn \
    matplotlib \
    jupyter \
    transformers \
    datasets \
    accelerate \
    safetensors

WORKDIR /workspace

VOLUME ["/workspace", "/models"]

EXPOSE 8888

CMD ["python"]
```

逐段含义：

| 指令 | 作用 |
|------|------|
| `FROM --platform=linux/amd64 nvidia/cuda:12.4.1-devel-ubuntu22.04` | 钉死 x86_64 CUDA devel 底图 |
| `ENV DEBIAN_FRONTEND=noninteractive` | apt 不弹交互提示 |
| `ENV PYTHONUNBUFFERED=1` | 日志即时打出，便于 `docker logs` |
| 第一段 `RUN apt-get …` | 装编译工具、curl、git，并用 deadsnakes 装 Python 3.12 |
| `update-alternatives … python` | 让 `python` 指向 3.12 |
| get-pip + sha256 | 校验安装脚本后再装 pip |
| `pip install torch==2.6.0+cu124 … --index-url …/cu124` | 安装与 CUDA 12.4 匹配的 PyTorch 轮子 |
| 科学计算 + Jupyter + HF 栈 | 开发容器常用库 |
| `WORKDIR /workspace` | 默认工作目录 |
| `VOLUME ["/workspace", "/models"]` | 声明挂载点，不自动绑定宿主机路径 |
| `EXPOSE 8888` | 声明 Jupyter 端口；真正映射仍靠 `-p` |
| `CMD ["python"]` | 默认进入解释器；Compose 里会被 jupyter 命令覆盖 |

构建（课仓根目录；首次需下载 CUDA 底图与 PyTorch，之后走缓存层）：

```bash
docker build -t ai-dev -f phases/00-setup-and-tooling/07-docker-for-ai/code/Dockerfile .
```

**macOS / Apple Silicon：** `FROM` 上的 `--platform=linux/amd64` 是本机构建成功的条件。CUDA 底图**也提供** arm64 变体，Desktop 在 Apple Silicon 上可能自动选用；但 PyTorch 的 `cu124` wheel 只发布 x86_64，不钉平台时 `pip install torch==2.6.0+cu124` 会失败，报错大意是 `No matching distribution found for torch==2.6.0+cu124`。钉平台后拉取 x86_64 镜像并在模拟下运行：构建更慢，容器内无 GPU（Mac 本身也没有 CUDA）。Mac 上后面所有 `docker run` 都去掉 `--gpus all`。Apple Silicon 的 GPU 课业用 Lesson 01 的 MPS；本镜像留给 x86_64 Linux + NVIDIA。

运行（Linux + NVIDIA 保留 `--gpus all`；Mac 删除该旗标）：

```bash
docker run --rm -it --gpus all \
    -v $(pwd):/workspace \
    -v ~/models:/models \
    ai-dev python -c "import torch; print(f'PyTorch {torch.__version__}, CUDA: {torch.cuda.is_available()}')"
```

期望：版本号以 `2.6.0` 开头。无 GPU 时 `CUDA: False`，PyTorch 走 CPU，课程 CPU 部分仍可继续。

容器内 Jupyter：

```bash
docker run --rm -it --gpus all \
    -v $(pwd):/workspace \
    -v ~/models:/models \
    -p 8888:8888 \
    ai-dev jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser --allow-root
```

`--ip=0.0.0.0` 让 Jupyter 接受从容器外进来的连接；只绑 `127.0.0.1` 时，即使 `-p 8888:8888`，宿主机浏览器也进不去。

### Step 5: Volume mounts for data and models

没有挂载时，容器停止后其可写层里的 14GB 权重会一起消失。

```bash
# Mount your code
-v $(pwd):/workspace

# Mount a shared models directory
-v ~/models:/models

# Mount datasets
-v ~/datasets:/data
```

训练脚本从挂载路径加载：

```python
from transformers import AutoModel

model = AutoModel.from_pretrained("/models/llama-7b")
```

模型文件住在宿主机。容器可以反复重建，不必重新下载。无 `-v` 时，写在容器内的文件随容器删除而消失；有 `-v` 时，文件落在宿主机对应目录。`docker cp` 可在未挂载时把容器内文件拷回宿主机，但那是一次性搬运，不是持续共享目录。

### Step 6: Docker Compose for multi-service AI apps

RAG 类应用需要推理侧与向量库。Compose 用一条命令拉起两者。课内 `code/docker-compose.yml`：

```yaml
services:
  ai-dev:
    build:
      context: .
      dockerfile: Dockerfile
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    volumes:
      - ../../../:/workspace
      - ~/models:/models
      - ~/datasets:/data
    ports:
      - "8888:8888"
    stdin_open: true
    tty: true
    command: jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser --allow-root

  qdrant:
    image: qdrant/qdrant:v1.12.5
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - qdrant_data:/qdrant/storage

volumes:
  qdrant_data:
```

职责对照：

| 组件 | 存什么 / 干什么 | 停掉或删错会怎样 |
|------|-----------------|------------------|
| `ai-dev` | 开发环境；默认命令被 Jupyter 覆盖 | 停容器后，未挂载的可写层数据丢失；挂载目录仍在宿主机 |
| `qdrant` | 向量库；数据在 `/qdrant/storage` | `compose down` 默认保留命名卷 `qdrant_data`；`down -v` 会删卷 |
| 共享网络 | 服务名 DNS：`qdrant` → 向量库容器 | 在 `ai-dev` 里写 `localhost:6333` 会打到自己，而不是 Qdrant |
| `deploy.resources…nvidia` | 向 Compose 申请 NVIDIA GPU | 无 Toolkit / 无 NVIDIA 时，创建容器失败，常见报错含 `could not select device driver "nvidia"` |

启动：

```bash
cd phases/00-setup-and-tooling/07-docker-for-ai/code
docker compose up -d
```

`ai-dev` 通过服务名访问 `http://qdrant:6333`。Compose 自动创建共享网络。

容器内验收（二选一，另一条能口述即可）：

```bash
docker compose exec ai-dev bash
curl http://qdrant:6333/collections
```

期望 JSON 形态类似：`{"result":{"collections":[]},"status":"ok"}`（空库时 collections 为空列表）。

Python 客户端写法：

```python
from qdrant_client import QdrantClient

client = QdrantClient(host="qdrant", port=6333)
print(client.get_collections())
```

`QdrantClient(host=..., port=...)`：`host` 在 Compose 网络里填服务名 `qdrant`；`port` 为容器内端口 `6333`（不是随便一个宿主机映射端口）。返回集合列表。

停止：

```bash
docker compose down
```

连同 Qdrant 数据卷一起删：

```bash
docker compose down -v
```

`down` 停并移除容器与默认网络，**保留**命名卷。`down -v` 额外删除 Compose 文件声明的命名卷，Qdrant 落盘数据会丢。

### Step 7: Useful Docker commands for AI work

```bash
# List running containers
docker ps

# List all images and their sizes
docker images

# Remove unused images (reclaim disk space)
docker system prune -a

# Check GPU usage inside a running container
docker exec -it <container_id> nvidia-smi

# Copy a file from container to host
docker cp <container_id>:/workspace/results.csv ./results.csv

# View container logs
docker logs -f <container_id>
```

| 命令 | 入参要点 | 出参 / 效果 | 何时用 |
|------|----------|-------------|--------|
| `docker ps` | 默认只列**正在运行**的容器；加 `-a` 含已停止 | 表：ID、镜像、状态、端口、名字 | 确认栈是否 Up、端口是否映射 |
| `docker images` | 可跟镜像名过滤 | 含 SIZE / DISK USAGE | 对比 devel 与 runtime 体积 |
| `docker system prune -a` | 清理未使用镜像等 | 回收磁盘；**不**删除正在运行的容器 | 磁盘紧时；会清掉当前不用的镜像，执行前确认 |
| `docker exec … nvidia-smi` | 容器须在跑，且已暴露 GPU | GPU 进程与显存 | Linux+NVIDIA 查容器内是否看到卡 |
| `docker cp` | `容器:路径` → 宿主机路径（方向可反） | 拷贝文件 | 未挂载时取出结果文件 |
| `docker logs -f` | `-f` 跟踪新日志；`--tail N` 看末尾 N 行 | 容器 stdout/stderr | Jupyter 是否已 `running at`；旧行要用更大 tail，不是死等 `-f` |

无 NVIDIA 时，对 `ai-dev` 执行 `nvidia-smi` 会失败（容器内无此二进制或看不到设备）。这与「容器没在跑」不是同一类问题。

---

## Use It

后续课程建议工作流：

- 用 `docker compose up` 同时启动开发环境与向量库  
- 代码、模型、数据一律 volume 挂载，重建不丢  
- 某课需要新 Python 包时，把安装写进 Dockerfile 再 rebuild  
- 把 Dockerfile 交给队友，对方得到同一套环境  

Jupyter 里临时 `pip install` 只改变**当前容器**可写层；容器按镜像重建后会消失。

### No GPU?

去掉 `--gpus all` 以及 Compose 里的 NVIDIA `deploy` 块。容器仍可用于 CPU 课程。PyTorch 检测不到 CUDA 时自动回退 CPU。

Mac / 无卡机器上，带着 `driver: nvidia` 执行 `compose up` 时，Qdrant 仍可能先起来，`ai-dev` 则在创建阶段失败。删掉 `deploy` 整块后再 `up`，两服务应为 `Up`。

---

## Exercises

1. 构建 Dockerfile，在容器内运行 `python -c "import torch; print(torch.__version__)"`。  
2. 启动 Compose，确认从 AI 容器能访问 `http://qdrant:6333/collections`。  
3. 把 `flask` 加入 Dockerfile，rebuild，在端口 5000 跑一个简单 API，并用 `-p 5000:5000` 映射。  
4. 用 `docker images` 记录 SIZE；把底图从 `devel` 换成 `runtime`，用**新标签**构建并比较体积。

### Hints

**Exercise 1.** 使用课内 build 命令，再 `docker run --rm ai-dev …`。Mac 去掉 `--gpus all`。打印版本必须以 `2.6.0` 开头。

**Exercise 2.** 在 `code/` 下 `docker compose up -d`，再 `docker compose exec ai-dev bash`，然后 `curl http://qdrant:6333/collections`。返回 JSON 即表示 Compose 网络上的服务名可解析。

**Exercise 3.** Dockerfile 增加安装 Flask 的 `RUN`，rebuild。启动服务时设 `host="0.0.0.0"`，因为绑在容器内 localhost 上的服务从外面不可达。在宿主机打开 `http://localhost:5000` 确认映射生效。

Flask 官方开发服务器（勿用于生产）：

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "ok"

app.run(host="0.0.0.0", port=5000)
```

`Flask.run(host=None, port=None, …)`：`host` 默认 `'127.0.0.1'`；要让外部可访问须设 `'0.0.0.0'`。`port` 默认 `5000`。返回 `None`，进程会一直监听直到停止。参见 [Flask API · Flask.run](https://flask.palletsprojects.com/en/stable/api/#flask.Flask.run)。

示例运行：

```bash
docker run --rm -p 5000:5000 ai-dev python -c '
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "ok"

app.run(host="0.0.0.0", port=5000)
'
```

若 Ubuntu 底图自带由 distutils 安装的旧 `blinker`，而新 Flask 需要更高版本，`pip` 在卸载系统包时可能被保护机制拦住。可用 `python -m pip install --ignore-installed flask`：忽略已安装的同名包，直接装入本次解析到的版本，避免去卸载那份 distutils 包。优先 `python -m pip`，确保 pip 属于当前 `python`。

**Exercise 4.** `docker images ai-dev` 记下 SIZE。把 `FROM` 中的 `devel` 改为 `runtime`，用新标签构建（不要覆盖原 `ai-dev:latest`），比较两个 SIZE。runtime 镜像去掉的是 CUDA 编译器与头文件。对比时建议：

```bash
docker build -t ai-dev:runtime -f phases/00-setup-and-tooling/07-docker-for-ai/code/Dockerfile .
docker images ai-dev
```

测完把 `FROM` 改回 `devel`，以免后续课程误用 runtime 说明书。

---

## 常见坑

| 现象 | 原因 | 处理 |
|------|------|------|
| Mac 上 `pip` 报 `No matching distribution found for torch==2.6.0+cu124` | 未钉 `linux/amd64`，拉到 arm64 底图，而 cu124 wheel 只有 x86_64 | `FROM --platform=linux/amd64 …` |
| `compose up` 时 `could not select device driver "nvidia"` | YAML 仍申请 NVIDIA，本机无 Toolkit / 无卡 | 按 No GPU 节删除 `deploy` 块，并去掉 `--gpus` |
| 宿主机打开映射端口无响应，容器内服务已启动 | 进程只绑了 `127.0.0.1` | Jupyter 用 `--ip=0.0.0.0`；Flask 用 `host="0.0.0.0"` |
| 只写了 `EXPOSE`，浏览器仍打不开 | `EXPOSE` 不发布端口 | `docker run -p 宿主机:容器` 或 Compose `ports:` |
| `ai-dev` 里 `curl localhost:6333` 失败 | 容器的 localhost 是自己 | 改用 `http://qdrant:6333` |
| 重建后模型没了 | 权重写在容器可写层，未 `-v` | `-v ~/models:/models`，代码读 `/models/...` |
| Mac 上 `-p 5000:5000` 失败 | 常见是隔空播放接收器让 Control Center 占用 5000 | 在系统设置关闭 AirPlay Receiver，或改用其他宿主机端口并仍映射到容器 5000 |
| `pip install flask` 无法卸载 `blinker` | 系统 distutils 包受保护 | `python -m pip install --ignore-installed flask` 后 rebuild |

---

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Container | "Lightweight VM" | An isolated process using the host kernel, with its own filesystem and network |
| Image layer | "Cached step" | Each Dockerfile instruction creates a layer. Unchanged layers are cached, so rebuilds are fast. |
| NVIDIA Container Toolkit | "GPU in Docker" | A runtime hook that exposes host GPUs to containers via `--gpus` flag |
| Volume mount | "Shared folder" | A directory on the host mapped into the container. Changes persist after the container stops. |
| Base image | "Starting point" | The `FROM` image your Dockerfile builds on top of. Determines what is pre-installed. |

---

## Checklist

1. 容器与虚拟机最主要的差别是什么？  
2. Dockerfile 是干什么的？指令与镜像层是什么关系？  
3. 为何 AI 场景下 volume 挂载关键？`VOLUME` 与 `-v` 有何不同？  
4. NVIDIA Container Toolkit 让 Docker 能做什么？toolkit 与 driver 各在哪？  
5. Compose 里 `ai-dev` 如何访问 `qdrant`？为何不能写 `localhost`？  
6. Apple Silicon 上为何要 `--platform=linux/amd64`？`runtime` 底图为何通常更小？  
7. 容器内服务要给宿主机访问，监听地址与 `-p` 各解决哪一半问题？

---

## 边界

本课覆盖：Docker 安装验收、Linux NVIDIA Toolkit、四种底图、本课 Dockerfile 与 Compose、volume、常用命令、无 GPU 退化路径、四道练习与 quiz。  
本课不覆盖：Kubernetes、自建镜像仓库、生产级多阶段推理镜像的完整优化、WSL2 GPU 逐步安装（课内写明 macOS/WSL2 跳过 Toolkit 安装）。

---

## References

- 上游全文：[docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md)  
- [Docker build](https://docs.docker.com/build/) · [docker run](https://docs.docker.com/reference/cli/docker/container/run/) · [Compose](https://docs.docker.com/compose/)  
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)  
- [Flask `Flask.run`](https://flask.palletsprojects.com/en/stable/api/#flask.Flask.run)  
- [Qdrant](https://qdrant.tech/documentation/)  
- Figure `s0-image-layers`：上游课页 / `site/figures-setup.js`  
