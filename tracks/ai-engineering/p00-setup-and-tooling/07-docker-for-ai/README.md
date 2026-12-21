# Phase 0 · 07 — Docker for AI

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 07-docker-for-ai](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/07-docker-for-ai)  
> **长文**：[notes/ai-engineering/p00/07-docker-for-ai.md](../../../../notes/ai-engineering/p00/07-docker-for-ai.md)

可跑最小切片：AI 开发镜像 `Dockerfile` 与 Compose 栈（`ai-dev` + `qdrant`）。完整教案与测验以上游为准。

首次 `docker build` 会拉取 CUDA 底图与 PyTorch，耗时长、镜像体积大。需要本机已安装 Docker。Linux + NVIDIA 才走 `--gpus` 与 Compose 的 `deploy`；macOS / 无卡机器去掉这两处，CPU 课仍可跑。Apple Silicon 须保留 `FROM --platform=linux/amd64`，否则 `torch==2.6.0+cu124` 可能因 arm64 底图装不上。

本切片 `code/` 与上游课目录布局一致。从**上游课仓根目录**构建时，把 `-f` 换成上游路径；只验收本切片时，在本目录的 `code/` 下构建即可。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/Dockerfile` | CUDA 12.4 devel 底图；Python 3.12；PyTorch 2.6.0+cu124；科学计算与 Jupyter |
| `code/docker-compose.yml` | `ai-dev`（Jupyter :8888）+ `qdrant` v1.12.5；命名卷 `qdrant_data` |

## 推荐顺序

1. 读长文：容器 vs 虚拟机、层缓存、volume、`0.0.0.0` 与 `-p`、Compose 服务名  
2. `docker --version` 与 `docker run hello-world`  
3. 构建 `ai-dev`，容器内打印 torch 版本（须以 `2.6.0` 开头）  
4. `docker compose up -d`，在 `ai-dev` 内 `curl http://qdrant:6333/collections`  
5. 无 NVIDIA 时去掉 `--gpus all` 与 YAML 里的 `deploy` 块后再起栈  

## 验收命令

```bash
# 本切片 code/ 目录
docker build -t ai-dev .
docker run --rm ai-dev python -c "import torch; print(torch.__version__)"

# Linux + NVIDIA 可加 --gpus all；Mac / 无卡不要加
# docker run --rm --gpus all ai-dev python -c "import torch; print(torch.__version__, torch.cuda.is_available())"

docker compose up -d
docker compose exec ai-dev curl -sS http://qdrant:6333/collections
docker compose down
```

期望：torch 版本以 `2.6.0` 开头；curl 返回含 `"status":"ok"` 的 JSON。`compose down` 默认保留 `qdrant_data`；只有需要清空向量库时才加 `-v`。
