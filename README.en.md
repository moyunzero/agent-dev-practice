# Agent Dev Practice

[中文](README.md) · [English](README.en.md)

**A day-by-day Agent / RAG practice repo: copy-paste acceptance checks, beginner-friendly write-ups, and portfolio-ready projects when you finish.**

Three tracks: ① aligned with [AgentGuide](https://github.com/adongwanai/AgentGuide) eng track Day1–60 (API → RAG → Agent → observability → industry projects); ② aligned with [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) Harness s01–s24 (desktop agent loop / permissions / memory / audit); ③ aligned with [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) across 20 phases (math → LLM → agents; build from scratch, then map to production). After track ① you leave with two demos: customer-service RAG + research Multi-Agent.

> **For English readers:** start here → [Track ① code](tracks/agentguide/README.en.md), [Track ② code](tracks/harness/README.en.md), or [Track ③ code](tracks/ai-engineering/README.en.md). Each day/chapter/lesson folder has acceptance commands you can copy. Long-form tutorials under `notes/` are still **Chinese**; English indexes: [notes/agentguide](notes/agentguide/README.en.md) · [notes/learn-workbuddy](notes/learn-workbuddy/README.en.md) · [notes/ai-engineering](notes/ai-engineering/README.en.md).

[![Python](https://img.shields.io/badge/Python-3.12+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/uv-ready-orange)](https://docs.astral.sh/uv/)
[![Ollama](https://img.shields.io/badge/LLM-Ollama-black)](https://ollama.com/)
[![Day 1–60](https://img.shields.io/badge/Day_1--60-available-brightgreen)](docs/ROADMAP.md)
[![Harness s01–s24](https://img.shields.io/badge/Harness-s01--s24-available-brightgreen)](tracks/harness/)
[![AIEFS 20 Phase](https://img.shields.io/badge/AIEFS-20_Phase-in_progress-yellow)](tracks/ai-engineering/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.en.md)
[![GitHub stars](https://img.shields.io/github/stars/moyunzero/agent-dev-practice?style=social)](https://github.com/moyunzero/agent-dev-practice)

**[Day 1 in 60 seconds](#quickstart)** · **[Choose a path](#choose-path)** · **[How to study](docs/STUDY.en.md)** · **[Learn together](#learn-together)** · **[Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)** · **[Contributing](CONTRIBUTING.en.md)**

```mermaid
flowchart TB
  subgraph T1["Track ① AgentGuide · 8 weeks"]
    direction LR
    W12[Week1–2<br/>API + RAG] --> W34[Week3–4<br/>Agent + Perf]
    W34 --> W56[Week5–6<br/>Obs + Multi-Agent]
    W56 --> W78[Week7–8<br/>CS / Research / Resume / Mock]
  end
  subgraph T2["Track ② Harness · 24 chapters"]
    direction LR
    H1[Loop / Tools / Permissions] --> H2[Shell / Sidecar / Session]
    H2 --> H3[Memory / Context / Prompt]
    H3 --> H4[Skills / MCP / Audit]
  end
  subgraph T3["Track ③ AI Engineering · 20 phases"]
    direction LR
    A1[Setup / Math / ML] --> A2[DL / LLM / RAG]
    A2 --> A3[Tools / Agents / Prod]
  end
  T1 -.->|after track ①| T2
  T1 -.->|parallel or next| T3
```

| Runnable code | Write-ups (EN indexes) | Track registry |
|---------------|------------------------|----------------|
| [`tracks/agentguide/`](tracks/agentguide/README.en.md) · [`tracks/harness/`](tracks/harness/README.en.md) · [`tracks/ai-engineering/`](tracks/ai-engineering/README.en.md) | [`notes/agentguide/`](notes/agentguide/README.en.md) · [`notes/learn-workbuddy/`](notes/learn-workbuddy/README.en.md) · [`notes/ai-engineering/`](notes/ai-engineering/README.en.md) | [`docs/TRACKS.md`](docs/TRACKS.md) |

Roadmaps and full curricula stay with the upstream repos. This repo ships **runnable slices, acceptance commands, and beginner write-ups**. If you hit a gap while studying, a docs fix or a repro note is a real contribution.

---

## What you leave with

| Track | What you can show |
|-------|-------------------|
| **① AgentGuide Day 1–60** | Doc QA API, research assistant, observable CS stack, research Multi-Agent; quantified resume bullets and system-design narration |
| **② Harness s01–s24** | Teaching slices for desktop-agent loop, tool dispatch, permissions, sessions, memory, MCP, audit and sandbox |
| **③ AI Engineering** | Lesson-by-lesson builds from setup and math; this repo publishes runnable slices as lessons land (Phase 0 now) |

---

<a id="choose-path"></a>

## Choose a path

| Your goal | Start here | Then |
|-----------|------------|------|
| Ship Agent / RAG engineering in 8 weeks | [Day 1 · FastAPI](tracks/agentguide/week01/day01-fastapi-hello/) | [Day index](#day-index) |
| You can call APIs and want RAG | [Day 3 load/split](tracks/agentguide/week01/day03-rag-load-split/) → [Day 5–6 Naive RAG](tracks/agentguide/week01/day05-06-naive-rag/) | Week 2 hybrid retrieval |
| Job hunt needs a demo project | [Day 43–47 CS RAG](tracks/agentguide/week07/day43-47-customer-service-rag/) | [Resume](notes/agentguide/week07/day57-58-resume.md) · [Mock](notes/agentguide/week07/day59-60-interview-mock.md) (Chinese) |
| Understand desktop-agent loop / permissions | [s01 Agent Loop](tracks/harness/s01_agent_loop/) (`--demo` works offline) | [Harness index](#harness-index) |
| Rebuild from environment and math | [Phase 0 · 01 Dev Environment](tracks/ai-engineering/p00-setup-and-tooling/01-dev-environment/) | [Track ③ index](#aie-index) |
| Confirm the machine can run this repo | Day 1 in 60 seconds below | Then pick a path above |

On a first visit, do one thing: run Day 1 or s01 `--demo`, confirm the environment, then pick a track.

---

## Stuck on these?

- Long roadmaps, dozens of starred repos — **no idea which folder to open tomorrow**
- Tutorials stop at concepts — **no acceptance commands**, so you never know if you “got it”
- You’ve shipped a chatbot / called APIs, but desktop agents feel opaque: **sessions, tool explosion, permissions, sidecars**
- Resume bullets say “used LangChain” — **no QPS / P99 / Compose monitoring evidence**
- System-design interviews — **can’t narrate an Agent skeleton or follow-ups**

This repo splits work by day / chapter. Every directory README lists **files → recommended order → acceptance commands**. Track ① defaults to Ollama; track ② `--demo` runs offline.

| | Learning map | This repo |
|--|--------------|-----------|
| Track ① | [AgentGuide](https://github.com/adongwanai/AgentGuide) eng roadmap | [`tracks/agentguide/`](tracks/agentguide/) + [`notes/agentguide/`](notes/agentguide/) |
| Track ② | [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) Harness course | [`tracks/harness/`](tracks/harness/) + [`notes/learn-workbuddy/`](notes/learn-workbuddy/) |
| Track ③ | [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | [`tracks/ai-engineering/`](tracks/ai-engineering/) + [`notes/ai-engineering/`](notes/ai-engineering/) |

> Weeks 7–8 share [`tracks/agentguide/week07/`](tracks/agentguide/week07/README.md) (AgentGuide merges industry projects + interview prep). Not a missing week.

---

<a id="quickstart"></a>

## Day 1 in 60 seconds

**Prereqs:** Python 3.12+ · [uv](https://docs.astral.sh/uv/) · [Ollama](https://ollama.com/) (`ollama pull qwen2:7b` or any chat model)

```bash
git clone https://github.com/moyunzero/agent-dev-practice.git
cd agent-dev-practice/tracks/agentguide/week01/day01-fastapi-hello
cp .env.example .env          # Ollama-only: Key optional
uv run uvicorn main:app --reload --port 8000
```

In another terminal:

```bash
curl -s http://127.0.0.1:8000/health
curl -s http://127.0.0.1:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Introduce FastAPI in one sentence","provider":"ollama","temperature":0}'
```

Swagger: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) · Tutorial: [Day1 write-up](notes/agentguide/week01/day01-fastapi.md) (Chinese)

Offline desktop-agent loop (no API key):

```bash
cd tracks/harness && pip install -r requirements.txt && python3 s01_agent_loop/code.py --demo
```

---

## Three tracks

| Track | Who it’s for | Code | Write-ups | Status |
|-------|--------------|------|-----------|--------|
| **① AgentGuide** | Ship API / RAG / Agent / observability / industry projects in 8 weeks | [`tracks/agentguide/`](tracks/agentguide/) | [`notes/agentguide/`](notes/agentguide/) | `available` |
| **② Harness** | After track ①, go deep on desktop agents (loop → permissions → shell → memory → MCP → audit) | [`tracks/harness/`](tracks/harness/) | [`notes/learn-workbuddy/`](notes/learn-workbuddy/) | `available` (s01–s24) |
| **③ AI Engineering** | Build from math/tooling through LLM / agents / production; slices publish per lesson | [`tracks/ai-engineering/`](tracks/ai-engineering/) | [`notes/ai-engineering/`](notes/ai-engineering/) | `in_progress` |

**Suggested path:** Track ① milestones #1–#3 → Week7–8 projects on your resume → Track ② s01 / s04 `--demo`. Track ③ can start at Phase 0 independently (parallel with ①/② is fine).

---

## How to study (one day / chapter / lesson)

See the [study guide](docs/STUDY.en.md) for the full loop. The short version:

1. Open that folder’s `README`: files, order, acceptance commands  
2. Run the commands and match the output to the README  
3. Change one parameter, prompt, or branch and run again  
4. Explain in your own words: input, what happened, where to look on failure  

Stuck on setup or a command? Paste **track + id + OS + full commands + error** in an [Issue](https://github.com/moyunzero/agent-dev-practice/issues/new/choose). Running the same day together and posting acceptance output belongs in [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions).

---

## Recommended first runs

### Track ① · five milestones

| # | Experience | What you’ll see | Entry |
|:-:|------------|-----------------|-------|
| 1 | **Minimal API** | FastAPI + Ollama | [Day1](tracks/agentguide/week01/day01-fastapi-hello/) |
| 2 | **Naive RAG** | `POST /ask` + sources | [Day5–6](tracks/agentguide/week01/day05-06-naive-rag/) |
| 3 | **Research assistant** | RAG + web tools Agent | [Day21](tracks/agentguide/week03/day21-research-assistant/) |
| 4 | **CS full stack** | Compose + Prom/Grafana + Locust | [Day48–51](tracks/agentguide/week07/day48-51-customer-service-optimize/) |
| 5 | **Research Crew** | Three-agent sequential + ≥5 tools | [Day52–56](tracks/agentguide/week07/day52-56-research-agent/) |

```bash
# Day 5–6 quick check (first uv sync pulls Embedding — slower)
cd tracks/agentguide/week01/day05-06-naive-rag && uv sync
uv run uvicorn main:app --reload --port 8002
curl -s -X POST http://127.0.0.1:8002/ask \
  -H 'Content-Type: application/json' \
  -d '{"question":"What is chunk_overlap for?"}'
```

Capstone notes: [resume metrics](notes/agentguide/week07/day57-58-resume.md) · [system-design interview](notes/agentguide/week07/day59-60-interview-mock.md) (Chinese)  
Full day table: [below](#day-index) · Weekly detail: [docs/ROADMAP.md](docs/ROADMAP.md)

### Track ② · five entry points (after track ①)

| # | Experience | What you’ll see | Entry |
|:-:|------------|-----------------|-------|
| A | **Agent Loop** | Offline `--demo` clarifies the loop | [s01](tracks/harness/s01_agent_loop/) |
| B | **Permission & Hooks** | Decide → approve → execute | [s04](tracks/harness/s04_permission_hooks/) |
| C | **Electron Shell** | Main / Renderer / Preload + IPC | [s05](tracks/harness/s05_electron_shell/) |
| D | **Sidecar Server** | Host + JSON-RPC + RingBuffer | [s06](tracks/harness/s06_sidecar_server/) |
| E | **Audit & Sandbox** | Hash-chain audit + command sandbox | [s23](tracks/harness/s23_audit_sandbox/) |

```bash
cd tracks/harness
pip install -r requirements.txt
python3 s01_agent_loop/code.py --demo
python3 s04_permission_hooks/code.py --demo
```

All 24 chapters: [below](#harness-index) · [tracks/harness/README.md](tracks/harness/README.md) · [notes/learn-workbuddy](notes/learn-workbuddy/)

---

## Your 8-week path

| Week | Theme | Status | You can demo |
|:----:|-------|:------:|--------------|
| 1 | FastAPI + Naive RAG | `available` | Doc QA API + Docker |
| 2 | Advanced RAG | `available` | Hybrid / Milvus / RAGAs |
| 3 | Agent + Tools | `available` | Research assistant (retry + fallback) |
| 4 | Performance | `available` | Redis · async · load tests |
| 5 | Observability & deploy | `available` | Trace · Prom · Grafana · incident drill → [week05](tracks/agentguide/week05/README.md) |
| 6 | Multi-Agent | `available` | AutoGen + CrewAI → [week06](tracks/agentguide/week06/README.md) |
| 7–8 | Industry + interview | `available` | CS · research · resume · mock → [week07](tracks/agentguide/week07/README.md) |

---

## Why this repo

- **Clear tracks**: register new curricula in [`docs/TRACKS.md`](docs/TRACKS.md); code lives under `tracks/<id>/`
- **One day / chapter per folder**: most track-① days ship `uv.lock`; track-② scripts support offline `--demo`
- **Copy-paste acceptance**: each README lists files, order, and curl / compose / `--demo` checks
- **Local-first**: track ① defaults to Ollama; track ② demos need no key; paid APIs optional
- **Self-contained write-ups**: [`notes/`](notes/) glossaries + code + pitfalls (Chinese today)
- **Maps to public roadmaps**: track ① → [AgentGuide](https://github.com/adongwanai/AgentGuide); track ② → [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) (teaching slice — see [NOTICE](tracks/harness/NOTICE.md))

---

## Tech stack

**Track ①:** Python 3.12 · uv · FastAPI · LangChain / LangGraph · Chroma / Milvus · PostgreSQL · Ollama · Redis · AutoGen AgentChat · CrewAI · Prometheus / Grafana · Locust · Docker Compose · RAGAs · LangSmith (optional)

**Track ②:** Python 3 · `mini_workbuddy` teaching helpers · Anthropic Messages-style protocol · optional DeepSeek / Anthropic (`--provider`)

---

## Who it’s for / not for

**For you if**

- You know some Python and want an engineering order for Agent / RAG (track ①)
- You’re following AgentGuide and need **matching code + tutorials**
- Job hunting needs **quantified project evidence** and **system-design narration**
- After track ① you want desktop-agent loop / tool governance / permissions (track ②)
- You want to rebuild from environment, math, and small implementations (track ③)
- You are willing to fix docs, add FAQs, or help others reproduce a run

**Not a great fit if**

- You want an out-of-box SaaS → [Dify](https://github.com/langgenius/dify) / [RAGFlow](https://github.com/infiniflow/ragflow)
- Zero programming background → learn Python first
- You want WorkBuddy product source → this is a clean-room teaching slice, not a reverse-engineer

---

## Environment (summary)

| Layer | Needs |
|-------|-------|
| Almost every track-① day | Python 3.12+ · uv · Ollama |
| Embedding days (Day4+) | First sync pulls torch (~5–15 min); leave ~2GB disk |
| Vector DB / cache / monitoring | Docker Desktop (Milvus, Redis, Grafana, CS stack, …) |
| CS Days 48–51 | Compose: API + Postgres + Prom + Grafana; Locust |
| Research Days 52–56 | CrewAI + Ollama; fixtures by default; no paid key |
| Track ② Harness | `pip install -r tracks/harness/requirements.txt`; pure `--demo` needs no key |
| Track ③ AI Engineering | Per-lesson README; early lessons often check Python / Node / Rust |

Docker / ports / keys for a given day → that directory’s README wins.

---

## Layout

```text
agent-dev-practice/
├── tracks/
│   ├── agentguide/        # Track ①: week01/ … week07/
│   ├── harness/           # Track ②: s01–s24 runnable slices
│   └── ai-engineering/    # Track ③: per-phase/lesson slices
├── notes/
│   ├── agentguide/        # Track ① write-ups + indexes (Chinese)
│   ├── learn-workbuddy/   # Track ② write-ups + indexes (Chinese)
│   └── ai-engineering/    # Track ③ write-ups (Chinese; publish per lesson)
├── docs/
│   ├── TRACKS.md          # Track registry
│   ├── ROADMAP.md         # Track ① 8-week landing notes
│   └── STUDY.md           # Study loop and learning together
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── README.md              # Chinese
└── README.en.md           # English (this file)
```

---

<a id="day-index"></a>

## Track ① · Day 1–60 index

Browse by week: [notes/agentguide/](notes/agentguide/)

| Day | Topic | Code | Write-up |
|:---:|-------|------|----------|
| 1 | FastAPI minimal API | [day01](tracks/agentguide/week01/day01-fastapi-hello/) | [📖](notes/agentguide/week01/day01-fastapi.md) |
| 2 | LangChain LCEL + Memory | [day02](tracks/agentguide/week01/day02-langchain-lcel/) | [📖](notes/agentguide/week01/day02-langchain-lcel.md) |
| 3 | Load + chunk | [day03](tracks/agentguide/week01/day03-rag-load-split/) | [📖](notes/agentguide/week01/day03-rag-load-split.md) |
| 4 | Embedding + Chroma | [day04](tracks/agentguide/week01/day04-rag-embed-store/) | [📖](notes/agentguide/week01/day04-rag-embed-store.md) |
| 5–6 | Naive RAG API | [day05-06](tracks/agentguide/week01/day05-06-naive-rag/) | [📖](notes/agentguide/week01/day05-06-naive-rag.md) |
| 7 | Docker packaging | [day07](tracks/agentguide/week01/day07-docker/) | [📖](notes/agentguide/week01/day07-docker.md) |
| 8 | Query Transformation | [day08](tracks/agentguide/week02/day08-query-transform/) | [📖](notes/agentguide/week02/day08-query-transform.md) |
| 9 | Hybrid + Rerank | [day09](tracks/agentguide/week02/day09-hybrid-rerank/) | [📖](notes/agentguide/week02/day09-hybrid-rerank.md) |
| 10–11 | RAGAs eval | [day10-11](tracks/agentguide/week02/day10-11-ragas-eval/) | [📖](notes/agentguide/week02/day10-11-ragas-eval.md) |
| 12 | Milvus | [day12](tracks/agentguide/week02/day12-milvus/) | [📖](notes/agentguide/week02/day12-milvus.md) |
| 13 | Complex PDF | [day13](tracks/agentguide/week02/day13-unstructured-pdf/) | [📖](notes/agentguide/week02/day13-unstructured-pdf.md) |
| 14 | Weekly RAG upgrade | [day14](tracks/agentguide/week02/day14-rag-upgrade/) | [📖](notes/agentguide/week02/day14-rag-upgrade.md) |
| 15 | ReAct Agent | [day15](tracks/agentguide/week03/day15-react-agent/) | [📖](notes/agentguide/week03/day15-react-agent.md) |
| 16 | Custom weather tool | [day16](tracks/agentguide/week03/day16-custom-weather-tool/) | [📖](notes/agentguide/week03/day16-custom-weather-tool.md) |
| 17 | SQL Agent | [day17](tracks/agentguide/week03/day17-sql-agent/) | [📖](notes/agentguide/week03/day17-sql-agent.md) |
| 18 | Function Calling | [day18](tracks/agentguide/week03/day18-function-calling/) | [📖](notes/agentguide/week03/day18-function-calling.md) |
| 19 | Agent Memory | [day19](tracks/agentguide/week03/day19-agent-memory/) | [📖](notes/agentguide/week03/day19-agent-memory.md) |
| 20 | Agent error handling | [day20](tracks/agentguide/week03/day20-agent-error-handling/) | [📖](notes/agentguide/week03/day20-agent-error-handling.md) |
| 21 | Research assistant | [day21](tracks/agentguide/week03/day21-research-assistant/) | [📖](notes/agentguide/week03/day21-research-assistant.md) |
| 22 | Perf profiling | [day22](tracks/agentguide/week04/day22-perf-profile/) | [📖](notes/agentguide/week04/day22-perf-profile.md) |
| 23 | Redis cache | [day23](tracks/agentguide/week04/day23-redis-cache/) | [📖](notes/agentguide/week04/day23-redis-cache.md) |
| 24–25 | Async | [day24-25](tracks/agentguide/week04/day24-25-async/) | [📖](notes/agentguide/week04/day24-25-async.md) |
| 26 | Batching | [day26](tracks/agentguide/week04/day26-batching/) | [📖](notes/agentguide/week04/day26-batching.md) |
| 27 | vLLM-Metal | [day27](tracks/agentguide/week04/day27-vllm/) | [📖](notes/agentguide/week04/day27-vllm.md) |
| 28 | Locust / JMeter | [day28](tracks/agentguide/week04/day28-load-test/) | [📖](notes/agentguide/week04/day28-load-test.md) |
| 29 | LangSmith | [day29](tracks/agentguide/week05/day29-tracing/) | [📖](notes/agentguide/week05/day29-tracing.md) |
| 30 | Prometheus | [day30](tracks/agentguide/week05/day30-prometheus/) | [📖](notes/agentguide/week05/day30-prometheus.md) |
| 31 | Grafana | [day31](tracks/agentguide/week05/day31-grafana/) | [📖](notes/agentguide/week05/day31-grafana.md) |
| 32 | Dockerfile | [day32](tracks/agentguide/week05/day32-docker/) | [📖](notes/agentguide/week05/day32-docker.md) |
| 33 | Compose + Redis | [day33](tracks/agentguide/week05/day33-compose/) | [📖](notes/agentguide/week05/day33-compose.md) |
| 34 | JSON logging | [day34](tracks/agentguide/week05/day34-logging/) | [📖](notes/agentguide/week05/day34-logging.md) |
| 35 | Incident drill | [day35](tracks/agentguide/week05/day35-incident/) | [📖](notes/agentguide/week05/day35-incident.md) |
| 36–37 | AutoGen core | [day36-37](tracks/agentguide/week06/day36-37-autogen-core/) | [📖](notes/agentguide/week06/day36-37-autogen-core.md) |
| 38 | AutoGen team lab | [day38](tracks/agentguide/week06/day38-autogen-team/) | [📖](notes/agentguide/week06/day38-autogen-team.md) |
| 39–40 | CrewAI core | [day39-40](tracks/agentguide/week06/day39-40-crewai-core/) | [📖](notes/agentguide/week06/day39-40-crewai-core.md) |
| 41 | CrewAI travel lab | [day41](tracks/agentguide/week06/day41-crewai-travel/) | [📖](notes/agentguide/week06/day41-crewai-travel.md) |
| 42 | Framework compare | [day42](tracks/agentguide/week06/day42-framework-compare/) | [📖](notes/agentguide/week06/day42-framework-compare.md) |
| 43–47 | Customer-service RAG | [day43-47](tracks/agentguide/week07/day43-47-customer-service-rag/) | [📖](notes/agentguide/week07/day43-47-customer-service-rag.md) |
| 48–51 | CS optimize & deploy | [day48-51](tracks/agentguide/week07/day48-51-customer-service-optimize/) | [📖](notes/agentguide/week07/day48-51-customer-service-optimize.md) |
| 52–56 | Research Agent | [day52-56](tracks/agentguide/week07/day52-56-research-agent/) | [📖](notes/agentguide/week07/day52-56-research-agent.md) |
| 57–58 | Resume & project summary | [day57-58](tracks/agentguide/week07/day57-58-resume/) | [📖](notes/agentguide/week07/day57-58-resume.md) |
| 59–60 | System-design mock | [day59-60](tracks/agentguide/week07/day59-60-interview-mock/) | [📖](notes/agentguide/week07/day59-60-interview-mock.md) |

---

<a id="harness-index"></a>

## Track ② · Harness chapters (published)

| Ch | Topic | Code | Write-up |
|----|-------|------|----------|
| s01 | Agent Loop | [s01](tracks/harness/s01_agent_loop/) | [📖](notes/learn-workbuddy/s01-agent-loop.md) |
| s02 | Tool Dispatch | [s02](tracks/harness/s02_tool_dispatch/) | [📖](notes/learn-workbuddy/s02-tool-dispatch.md) |
| s03 | Deferred Loading | [s03](tracks/harness/s03_deferred_loading/) | [📖](notes/learn-workbuddy/s03-deferred-loading.md) |
| s04 | Permission & Hooks | [s04](tracks/harness/s04_permission_hooks/) | [📖](notes/learn-workbuddy/s04-permission-hooks.md) |
| s05 | Electron Shell | [s05](tracks/harness/s05_electron_shell/) | [📖](notes/learn-workbuddy/s05-electron-shell.md) |
| s06 | Sidecar Server | [s06](tracks/harness/s06_sidecar_server/) | [📖](notes/learn-workbuddy/s06-sidecar-server.md) |
| s07 | Session Management | [s07](tracks/harness/s07_session_management/) | [📖](notes/learn-workbuddy/s07-session-management.md) |
| s08 | Model Routing | [s08](tracks/harness/s08_model_routing/) | [📖](notes/learn-workbuddy/s08-model-routing.md) |
| s09 | JSONL Transcript | [s09](tracks/harness/s09_jsonl_transcript/) | [📖](notes/learn-workbuddy/s09-jsonl-transcript.md) |
| s10 | Workspace Memory | [s10](tracks/harness/s10_workspace_memory/) | [📖](notes/learn-workbuddy/s10-workspace-memory.md) |
| s11 | User Memory | [s11](tracks/harness/s11_user_memory/) | [📖](notes/learn-workbuddy/s11-user-memory.md) |
| s12 | Remote Memory | [s12](tracks/harness/s12_cloud_memory/) | [📖](notes/learn-workbuddy/s12-remote-memory.md) |
| s13 | Output Externalization | [s13](tracks/harness/s13_output_externalization/) | [📖](notes/learn-workbuddy/s13-output-externalization.md) |
| s14 | Context Compact | [s14](tracks/harness/s14_context_compact/) | [📖](notes/learn-workbuddy/s14-context-compact.md) |
| s15 | Prompt Assembly | [s15](tracks/harness/s15_prompt_assembly/) | [📖](notes/learn-workbuddy/s15-prompt-assembly.md) |
| s16 | Skills System | [s16](tracks/harness/s16_skills_system/) | [📖](notes/learn-workbuddy/s16-skills-system.md) |
| s17 | MCP Connectors | [s17](tracks/harness/s17_mcp_connectors/) | [📖](notes/learn-workbuddy/s17-mcp-connectors.md) |
| s18 | Experts System | [s18](tracks/harness/s18_experts_system/) | [📖](notes/learn-workbuddy/s18-experts-system.md) |
| s19 | Visualizer | [s19](tracks/harness/s19_visualizer/) | [📖](notes/learn-workbuddy/s19-visualizer.md) |
| s20 | Result Presentation | [s20](tracks/harness/s20_result_presentation/) | [📖](notes/learn-workbuddy/s20-result-presentation.md) |
| s21 | SQLite Database | [s21](tracks/harness/s21_sqlite_database/) | [📖](notes/learn-workbuddy/s21-sqlite-database.md) |
| s22 | Automation Scheduler | [s22](tracks/harness/s22_automation_scheduler/) | [📖](notes/learn-workbuddy/s22-automation-scheduler.md) |
| s23 | Audit & Sandbox | [s23](tracks/harness/s23_audit_sandbox/) | [📖](notes/learn-workbuddy/s23-audit-sandbox.md) |
| s24 | Comprehensive | [s24](tracks/harness/s24_comprehensive/) | [📖](notes/learn-workbuddy/s24-comprehensive.md) |

Details: [tracks/harness/README.md](tracks/harness/README.md)

---

<a id="aie-index"></a>

## Track ③ · AI Engineering (publish per lesson)

Upstream: [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) · slices: [tracks/ai-engineering/](tracks/ai-engineering/) · write-ups: [notes/ai-engineering/](notes/ai-engineering/)

Runnable lesson slices publish as lessons are mastered. Phase index: track README. Published: Phase 0 · [01](tracks/ai-engineering/p00-setup-and-tooling/01-dev-environment/) · [02](tracks/ai-engineering/p00-setup-and-tooling/02-git-and-collaboration/) · [03 GPU Setup & Cloud](tracks/ai-engineering/p00-setup-and-tooling/03-gpu-setup-and-cloud/) · [04 APIs & Keys](tracks/ai-engineering/p00-setup-and-tooling/04-apis-and-keys/) · [05 Jupyter Notebooks](tracks/ai-engineering/p00-setup-and-tooling/05-jupyter-notebooks/) · [06 Python Environments](tracks/ai-engineering/p00-setup-and-tooling/06-python-environments/) · [07 Docker for AI](tracks/ai-engineering/p00-setup-and-tooling/07-docker-for-ai/) · [08 Editor Setup](tracks/ai-engineering/p00-setup-and-tooling/08-editor-setup/) · [09 Data Management](tracks/ai-engineering/p00-setup-and-tooling/09-data-management/) · [10 Terminal & Shell](tracks/ai-engineering/p00-setup-and-tooling/10-terminal-and-shell/) · [11 Linux for AI](tracks/ai-engineering/p00-setup-and-tooling/11-linux-for-ai/) · [12 Debugging & Profiling](tracks/ai-engineering/p00-setup-and-tooling/12-debugging-and-profiling/) · [13 Python for AI Engineering](tracks/ai-engineering/p00-setup-and-tooling/13-python-for-ai-engineering/).

---

## FAQ

<details>
<summary><strong>Why is code under <code>tracks/</code> instead of root <code>week01/</code>?</strong></summary>

With multiple tracks, public code lives under `tracks/<name>/`. Track ① is still `week01/`…`week07/`, moved under [`tracks/agentguide/`](tracks/agentguide/).
</details>

<details>
<summary><strong>Why 8 weeks but only week01–week07 folders?</strong></summary>

AgentGuide weeks 7–8 are one block (industry projects + interview). They live in [`tracks/agentguide/week07/`](tracks/agentguide/week07/README.md); there is no empty `week08/`.
</details>

<details>
<summary><strong>Must I go Day 1→60 in order? What about track ②?</strong></summary>

Track ①: recommended in order; check each day README “prereqs” before skipping. Track ②: finish track ① first, then s01→s04… (loop → dispatch → visibility → permissions).
</details>

<details>
<summary><strong>No NVIDIA GPU — can I finish?</strong></summary>

Yes. Track ① defaults to Ollama (CPU / Apple Metal). Day27 uses vLLM-Metal, not CUDA vLLM. Track ② `--demo` is fully offline.
</details>

<details>
<summary><strong><code>uv sync</code> is slow or OOMs?</strong></summary>

Day4+ installs torch. Close other apps, or sync inside a single day folder. You can delete `.venv` after learning.
</details>

<details>
<summary><strong>How far are the tracks?</strong></summary>

Track ①: **Day 1–60 all `available`.** Track ②: **s01–s24 all `available`.** Track ③: **`in_progress`** (slices from Phase 0; see [tracks/ai-engineering/](tracks/ai-engineering/)).
</details>

<details>
<summary><strong>Can we study together or fix docs?</strong></summary>

Yes. Agree on the same Day / chapter, run the acceptance commands, and paste output in [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions). Failed commands go to Issues. If a step is fuzzy, a command is stale, or another OS needs an extra note, send a small PR via [CONTRIBUTING.en.md](CONTRIBUTING.en.md). Cadence: [docs/STUDY.en.md](docs/STUDY.en.md).
</details>

---

<a id="learn-together"></a>

## Learn together

This is a practice repo. Learners are welcome to fill gaps while they study:

| Kind | What you can do |
|------|-----------------|
| Questions / study pairs | Use [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions) to run the same Day / chapter and paste acceptance output |
| Docs | Typos, pitfalls you hit, steps that should be copy-pasteable |
| Repro | After a Linux / Windows / other-model run, add environment notes |
| Code | Fix acceptance commands or failure paths; keep the change to one day / chapter / lesson |
| Translation | Translate `notes/` articles one at a time |

- Study pairs and progress → [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)
- Broken run → [choose an Issue template](https://github.com/moyunzero/agent-dev-practice/issues/new/choose) (track + Day/chapter/lesson + environment)
- Docs / code fixes → [CONTRIBUTING.en.md](CONTRIBUTING.en.md)
- Study loop → [docs/STUDY.en.md](docs/STUDY.en.md)

If this helps, star this repo plus [AgentGuide](https://github.com/adongwanai/AgentGuide), [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy), and [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch). A star helps you find the repo later and helps other learners find the practice material.

---

## Acknowledgments

- Track ① roadmap: [AgentGuide · eng 8-week plan](https://github.com/adongwanai/AgentGuide/blob/main/docs/05-roadmaps/learning-roadmap-development.md) ([@adongwanai](https://github.com/adongwanai))
- Track ② blueprint: [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) (teaching-slice note: [tracks/harness/NOTICE.md](tracks/harness/NOTICE.md))
- Track ③ curriculum: [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) (teaching-slice note: [tracks/ai-engineering/NOTICE.md](tracks/ai-engineering/NOTICE.md))

## License

[MIT](LICENSE) · Copyright (c) 2026 [moyunzero](https://github.com/moyunzero)
