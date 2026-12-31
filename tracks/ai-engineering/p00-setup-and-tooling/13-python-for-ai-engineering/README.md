# Phase 0 · 13 — Python for AI Engineering

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 13-python-for-ai-engineering](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/13-python-for-ai-engineering)  
> **长文**：[notes/ai-engineering/p00/13-python-for-ai-engineering.md](../../../../notes/ai-engineering/p00/13-python-for-ai-engineering.md)

可跑最小切片：标准库数据加载、带种子切分、mini-batch、纯 Python 向量与测速测内存，以及 TypeScript 对照入口。完整教案、测验与练习以上游为准。课内代码要求 Python 3.11+。NumPy 对照与 broadcasting 见长文，本切片默认入口不依赖 NumPy。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/main.py` | Python 入口：400 条记录、CSV/JSON 往返、切分、标准化、最近中心、测速与峰值内存 |
| `code/main.ts` | TypeScript 同构入口，只用 Node 标准库；`npx tsx` 运行 |
| `code/tests/test_main.py` | unittest：加载、切分、batch、向量、标准化、模型、测量、demo |
| `outputs/prompt-python-review.md` | 审查静默错误、不可复现与慢循环的提示 |

## 推荐顺序

1. 读长文：课内写法、三种静默错误、list / generator、broadcasting  
2. 运行 `python3 code/main.py`，对照报告结构  
3. 运行 `python3 code/tests/test_main.py`，确认测试通过
4. 有 Node 时运行 `npx tsx code/main.ts`，对照同结构报告  
5. 需要审自己的训练代码时，对照 `outputs/prompt-python-review.md`

## 验收命令

在本切片目录执行：

```bash
python3 code/main.py
python3 code/tests/test_main.py
npx tsx code/main.ts
```

期望：Python 报告含 `CSV and JSON load back unchanged: True`、切分 `320 train, 80 test`、两侧重叠 `0`、batch 大小末项为 `32`、标准化后训练均值接近 `[0.0, 0.0]`。准确率、毫秒和峰值字节随机器变化。unittest 全部通过。TypeScript 报告字段与 Python 同结构；准确率不必与 Python 相同。
