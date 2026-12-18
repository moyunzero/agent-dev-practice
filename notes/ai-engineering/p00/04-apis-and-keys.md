# APIs & Keys：安全存密钥与第一次 LLM 调用

> Every AI API works the same way: send a request, get a response. The details change, the pattern doesn't.  
> —— 上游课首题记（[APIs & Keys · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 04 · APIs & Keys** 全文：Learning Objectives → Problem → Concept → Build → Use It → Ship It → Exercises / Hints → Key Terms，并纳入 `quiz.json`。可跑入口：`code/first_api_call.py`、`code/first_api_call.ts`；产物：`outputs/prompt-api-troubleshooter.md`。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | Python, TypeScript |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~30 minutes |
| 课目录 | [04-apis-and-keys](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/04-apis-and-keys) |
| 互动课页 | [apis-and-keys](https://aiengineeringfromscratch.com/learn/setup-and-tooling/apis-and-keys) |
| 可跑切片 | [tracks/…/04-apis-and-keys](../../../tracks/ai-engineering/p00-setup-and-tooling/04-apis-and-keys/) |

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Store API keys securely using environment variables and `.env` files | `.env` listed in `.gitignore`；密钥不进入版本库 |
| 2 | Make an LLM API call using both the Anthropic Python SDK and raw HTTP | 掌握 SDK 与 `call_raw_http`；具备 Key 时完成真调用，否则以 MOCK 验证响应形状并可延后真调用 |
| 3 | Compare SDK-based and raw HTTP request/response formats for debugging | 能对照 `content` / `usage` / `stop_reason` 等字段 |
| 4 | Identify and handle common API errors including authentication and rate limits | 区分鉴权失败（401/403）与限流（429）；理解 Ship It 排错提示词用途 |

---

## Key Terms

| Term | Colloquial | Definition |
|------|------------|------------|
| API key | "Password for the API" | Unique string that identifies the account and authorizes requests |
| Rate limit | "They're throttling me" | Max requests per minute/hour to prevent abuse |
| Token | "A word" (API billing) | Billing unit; input and output tokens counted separately |
| Streaming | "Real-time responses" | Incremental tokens instead of waiting for the full completion |

---

## The Problem

Phases 11+ invoke LLM HTTP APIs (Anthropic, OpenAI, Google). Phases 13–16 build agents that call those APIs in loops. Required skills: store credentials safely, issue a first authenticated request, and interpret common failure modes.

---

## The Concept

```mermaid
sequenceDiagram
    participant C as Your Code
    participant S as API Server
    C->>S: HTTP Request (with API key)
    S->>C: HTTP Response (JSON)
```

Every call consists of:

1. **Endpoint** — request URL  
2. **API key** — authentication / authorization  
3. **Request body** — model id, messages, limits  
4. **Response body** — typically JSON (`content`, `usage`, …)

### Figure `s0-secret-inject`

![Secret injection from .env into the request](./assets/s0-secret-inject.svg)

Committed source references environment variables only. Secret values live in a gitignored `.env` (or the process environment) and are attached to the outbound request headers at runtime.

---

## Build · Step 1 — Store keys

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
```

Or a project `.env` (must be listed in `.gitignore`):

```
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
```

Do not embed keys in source files or documentation that is committed.

---

## Build · Step 2 — Python SDK

```python
import os
import anthropic

client = anthropic.Anthropic()
MODEL = os.environ.get("LLM_MODEL", "claude-sonnet-5")

response = client.messages.create(
    model=MODEL,
    max_tokens=256,
    messages=[{"role": "user", "content": "What is a neural network in one sentence?"}],
)

print(response.content[0].text)
```

`LLM_MODEL` selects the Anthropic model id (default: undated Sonnet alias). Other providers follow the same “key + model id” pattern with provider-specific SDKs and schemas.

---

## Build · Step 3 — TypeScript

Upstream documents the `@anthropic-ai/sdk` shape. This repository’s lesson also ships `code/first_api_call.ts` (Node `fetch`, optional `.env` loader, `MOCK=1` fixture):

```bash
MOCK=1 npx --yes tsx code/first_api_call.ts
```

---

## Build · Step 4 — Raw HTTP

```python
import os
import json
import urllib.request

url = "https://api.anthropic.com/v1/messages"
headers = {
    "Content-Type": "application/json",
    "x-api-key": os.environ["ANTHROPIC_API_KEY"],
    "anthropic-version": "2023-06-01",
}
body = json.dumps({
    "model": os.environ.get("LLM_MODEL", "claude-sonnet-5"),
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "What is a neural network in one sentence?"}],
}).encode()

req = urllib.request.Request(url, data=body, headers=headers, method="POST")
with urllib.request.urlopen(req) as resp:
    result = json.loads(resp.read())
    print(result["content"][0]["text"])
```

Anthropic authenticates with the **`x-api-key`** header (not `Authorization: Bearer`). SDKs perform the equivalent request under the hood; printing full SDK objects vs raw JSON aligns fields such as `content`, `usage`, and `stop_reason`.

Lesson entrypoint: `code/first_api_call.py` (`call_with_sdk` / `call_raw_http`).

---

## Use It

| API | When | Free tier (lesson table) |
|-----|------|--------------------------|
| Anthropic (Claude) | Phases 11–16 | ~$5 credit on signup |
| OpenAI | Phase 11 (comparison) | ~$5 credit on signup |
| Hugging Face | Phases 4–10 | Free |

Provision keys when a later lesson requires them.

---

## Ship It

Artifact: `outputs/prompt-api-troubleshooter.md` — a diagnostic prompt covering common statuses (401, 403, 429, 400, 5xx, timeouts, connection errors) and a short checklist (`echo` key prefix, minimal request, docs comparison, `curl` health).

---

## Exercises

1. Obtain an Anthropic key and run `python code/first_api_call.py` (may be deferred until a key is available).  
2. Print full SDK and raw responses; compare field names.  
3. Set an invalid key (without `MOCK`) and inspect the HTTP status / error type (often 401 or 403).

---

## Checklist

1. Role of an API key when calling an LLM service  
2. Why keys must not be hardcoded; recommended local storage  
3. Which header carries the Anthropic API key in raw HTTP  
4. Typical status when exceeding a rate limit  
5. Purpose of `prompt-api-troubleshooter.md`  

---

## References

- Upstream lesson: [docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md)  
- [Anthropic Messages API](https://docs.anthropic.com/en/api/messages)  
- Figure `s0-secret-inject`: `site/figures-setup.js`  
