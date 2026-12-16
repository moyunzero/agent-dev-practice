# AgentGuide track (stage ①) — eng Day 1–60

[中文](./README.md) · [English](./README.en.md)

> **Status**: `available`  
> **Registry**: [docs/TRACKS.md](../../docs/TRACKS.md) · **Landing map**: [docs/ROADMAP.md](../../docs/ROADMAP.md)  
> **Roadmap**: [AgentGuide eng track](https://github.com/adongwanai/AgentGuide/blob/main/docs/05-roadmaps/learning-roadmap-development.md)

All **runnable code** for stage ① lives here (`week01/`…`week07/`). Write-ups: [`notes/agentguide/`](../../notes/agentguide/README.en.md) (articles are Chinese; use day folder READMEs + acceptance commands to follow in English).

## 60-second start

```bash
cd tracks/agentguide/week01/day01-fastapi-hello
cp .env.example .env
uv sync
uv run uvicorn main:app --reload --port 8000
```

## Weeks

| Week | Theme | Entry |
|:----:|-------|-------|
| 1 | FastAPI + Naive RAG | [week01](./week01/) |
| 2 | Advanced RAG | [week02](./week02/) |
| 3 | Agent + Tools | [week03](./week03/) |
| 4 | Performance | [week04](./week04/) |
| 5 | Observability & deploy | [week05](./week05/) |
| 6 | Multi-Agent | [week06](./week06/) |
| 7–8 | Industry projects + interview | [week07](./week07/) |

Full day index: root [README.en.md](../../README.en.md). After finishing, go to stage ②: [tracks/harness](../harness/README.en.md).
