# Phase 0 · 09 — Data Management

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 09-data-management](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/09-data-management)  
> **长文**：[notes/ai-engineering/p00/09-data-management.md](../../../../notes/ai-engineering/p00/09-data-management.md)

可跑最小切片：数据集加载、流式、格式转换、可复现切分与模型文件下载工具。完整教案与测验以上游为准。

把 `datasets` 与 `huggingface_hub` 装进隔离环境，不要装进系统 Python。数据集缓存在 `~/.cache/huggingface/datasets/`，模型缓存在 `~/.cache/huggingface/hub/`。当前 Hub 上 GLUE 需使用带命名空间的 ID `nyu-mll/glue`。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/data_utils.py` | 加载检查、流式、转格式、切分、下载模型文件、缓存汇总与指纹 |
| `outputs/prompt-data-helper.md` | 按任务推荐数据集并给出 `load_dataset` 代码的提示词 |

## 推荐顺序

1. 读长文：流水线、四种格式、train/val/test、gitignore / LFS / DVC  
2. 隔离环境安装 `datasets` 与 `huggingface_hub`，确认能 import  
3. 运行 `python code/data_utils.py`，确认末尾 `All checks passed`  
4. 需要按任务找数据集时，对照 `outputs/prompt-data-helper.md`

## 验收命令

```bash
python -c "import datasets, huggingface_hub; print(datasets.__version__); print(huggingface_hub.__version__)"
python code/data_utils.py
```

期望：版本号有输出；脚本打印八段摘要；MiniLM 的 `config.json` 路径落在 `~/.cache/huggingface/hub/`；末尾出现 `All checks passed. Your data pipeline is ready.`
