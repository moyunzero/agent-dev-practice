# Phase 0 · 04 — APIs & Keys

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 04-apis-and-keys](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/04-apis-and-keys)  
> **长文**：[notes/ai-engineering/p00/04-apis-and-keys.md](../../../../notes/ai-engineering/p00/04-apis-and-keys.md)

可跑最小切片：Python SDK + 裸 HTTP、TypeScript（含 MOCK）、排错提示词。完整教案与测验以上游为准。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/first_api_call.py` | Anthropic Python SDK + 裸 HTTP（`x-api-key`） |
| `code/first_api_call.ts` | fetch 调用；支持 `MOCK=1` 与本地 `.env` 加载 |
| `outputs/prompt-api-troubleshooter.md` | API 排错提示词（401/403/429 等） |

## 推荐顺序

1. 读长文：请求四件套、密钥注入、`.env` + gitignore  
2. `MOCK=1` 跑 TS，看清响应形状（无 Key 可练）  
3. 有 Key 时跑 Python；对照 SDK 对象字段与 raw JSON  
4. Ex3：假 Key 看鉴权失败状态码；对照 `outputs/` 排错提示词  

## 验收命令

```bash
# 无 Key：练响应形状
MOCK=1 npx --yes tsx code/first_api_call.ts

# 有 Key：
# export ANTHROPIC_API_KEY=sk-ant-...
# pip install anthropic && python code/first_api_call.py

# Ex3 假 Key（勿设 MOCK）
ANTHROPIC_API_KEY=sk-fake-wrong npx --yes tsx code/first_api_call.ts
```
