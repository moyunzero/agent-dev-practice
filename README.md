# Agent Dev Practice

[中文](README.md) · [English](README.en.md)

**按天可跑的 Agent / RAG 跟练仓：有验收命令、有零基础长文，通关带走能写进简历的项目。**

三条学习轨：① 对齐 [AgentGuide](https://github.com/adongwanai/AgentGuide) 开发岗 Day1–60（API → RAG → Agent → 可观测 → 工业项目）；② 对齐 [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) 的 Harness s01–s24（桌面 Agent 循环 / 权限 / 记忆 / 审计）；③ 对齐 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) 全 20 Phase（数学 → LLM → Agent，手撕后再对照生产库）。阶段①结束时，你会有两套可演示项目：智能客服 RAG + 投研 Multi-Agent。

[![Python](https://img.shields.io/badge/Python-3.12+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/uv-ready-orange)](https://docs.astral.sh/uv/)
[![Ollama](https://img.shields.io/badge/LLM-Ollama-black)](https://ollama.com/)
[![Day 1–60](https://img.shields.io/badge/Day_1--60-available-brightgreen)](docs/ROADMAP.md)
[![Harness s01–s24](https://img.shields.io/badge/Harness-s01--s24-available-brightgreen)](tracks/harness/)
[![AIEFS 20 Phase](https://img.shields.io/badge/AIEFS-20_Phase-in_progress-yellow)](tracks/ai-engineering/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![GitHub stars](https://img.shields.io/github/stars/moyunzero/agent-dev-practice?style=social)](https://github.com/moyunzero/agent-dev-practice)

**[60 秒跑通 Day 1](#quickstart)** · **[按目标选路径](#choose-path)** · **[怎么学](docs/STUDY.md)** · **[一起完善](#learn-together)** · **[Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)** · **[贡献指南](CONTRIBUTING.md)**

```mermaid
flowchart TB
  subgraph T1["轨① AgentGuide · 8 周"]
    direction LR
    W12[Week1–2<br/>API + RAG] --> W34[Week3–4<br/>Agent + 性能]
    W34 --> W56[Week5–6<br/>可观测 + Multi-Agent]
    W56 --> W78[Week7–8<br/>客服 / 投研 / 简历 / Mock]
  end
  subgraph T2["轨② Harness · 24 章"]
    direction LR
    H1[Loop / 工具 / 权限] --> H2[壳 / Sidecar / Session]
    H2 --> H3[记忆 / 上下文 / Prompt]
    H3 --> H4[Skills / MCP / 审计]
  end
  subgraph T3["轨③ AI Engineering · 20 Phase"]
    direction LR
    A1[Setup / Math / ML] --> A2[DL / LLM / RAG]
    A2 --> A3[Tools / Agents / Prod]
  end
  T1 -.->|通关后再深入| T2
  T1 -.->|可并行或接续| T3
```

| 公开代码 | 对外长文 | 轨登记 |
|----------|----------|--------|
| [`tracks/agentguide/`](tracks/agentguide/) · [`tracks/harness/`](tracks/harness/) · [`tracks/ai-engineering/`](tracks/ai-engineering/) | [`notes/agentguide/`](notes/agentguide/) · [`notes/learn-workbuddy/`](notes/learn-workbuddy/) · [`notes/ai-engineering/`](notes/ai-engineering/) | [`docs/TRACKS.md`](docs/TRACKS.md) |

本仓和上游的分工：路线图、完整教案以各上游仓库为准；这里提供**可跑切片 + 验收命令 + 零基础长文**。欢迎边学边补文档、补边界、补你机器上的复现记录。

---

## 学完带走什么

| 轨 | 结束时你能拿出手的东西 |
|----|------------------------|
| **① AgentGuide Day 1–60** | 文档问答 API、研究助手、可观测客服整栈、投研 Multi-Agent；简历能量化、系统设计能口述 |
| **② Harness s01–s24** | 桌面 Agent 循环、工具分发、权限、会话、记忆、MCP、审计与沙盒的教学切片 |
| **③ AI Engineering** | 从环境与数学起，按课手撕；本仓按学会进度发布可跑切片（当前 Phase 0） |

---

<a id="choose-path"></a>

## 按你的目标选入口

| 你现在想做的事 | 从这里开始 | 接着去 |
|----------------|------------|--------|
| 按 8 周把 Agent / RAG 工程跑通 | [Day 1 · FastAPI](tracks/agentguide/week01/day01-fastapi-hello/) | [Day 索引](#day-index) |
| 已经会调 API，想补 RAG | [Day 3 加载分块](tracks/agentguide/week01/day03-rag-load-split/) → [Day 5–6 Naive RAG](tracks/agentguide/week01/day05-06-naive-rag/) | Week 2 混合检索 |
| 求职，需要可演示项目 | [Day 43–47 客服 RAG](tracks/agentguide/week07/day43-47-customer-service-rag/) | [简历](notes/agentguide/week07/day57-58-resume.md) · [Mock](notes/agentguide/week07/day59-60-interview-mock.md) |
| 想搞懂桌面 Agent 循环 / 权限 | [s01 Agent Loop](tracks/harness/s01_agent_loop/)（`--demo` 可离线） | [Harness 索引](#harness-index) |
| 想从环境和数学重新打底 | [Phase 0 · 01 Dev Environment](tracks/ai-engineering/p00-setup-and-tooling/01-dev-environment/) | [轨③索引](#aie-index) |
| 只想 60 秒确认本机能跑 | 下面「60 秒跑通 Day 1」 | 再走推荐体验 |

第一次打开仓库，建议只做一件事：跑通 Day 1 或 s01 `--demo`，确认本机环境，再按上表选轨。

---

## 你是不是也被这些卡住了

- 路线很长，收藏了一堆星标仓库，**不知道明天打开哪个目录敲命令**
- 教程讲完概念就结束，**没有可抄的验收命令**，不知道自己算不算学会
- 做过 chatbot / 调过 API，一到桌面 Agent 就懵：**会话常驻、工具爆炸、权限、sidecar** 从哪下手
- 工业项目写进简历只有「用了 LangChain」，**缺 QPS / P99 / Compose 监控这类证据**
- 面试问系统设计，**讲不清 Agent 四步骨架和追问**

本仓按天 / 按章拆目录：每个目录 README 写清**文件说明 → 推荐顺序 → 验收命令**；轨①默认 Ollama，轨② `--demo` 可离线。

| | 学习地图 | 本仓库配套 |
|--|----------|------------|
| 轨① | [AgentGuide](https://github.com/adongwanai/AgentGuide) 开发岗路线 | [`tracks/agentguide/`](tracks/agentguide/) + [`notes/agentguide/`](notes/agentguide/) |
| 轨② | [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) Harness 课 | [`tracks/harness/`](tracks/harness/) + [`notes/learn-workbuddy/`](notes/learn-workbuddy/) |
| 轨③ | [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | [`tracks/ai-engineering/`](tracks/ai-engineering/) + [`notes/ai-engineering/`](notes/ai-engineering/) |

> 第 7–8 周共用 [`tracks/agentguide/week07/`](tracks/agentguide/week07/README.md)（AgentGuide 把工业项目与面试合成一块），不是少做一周。

---

<a id="quickstart"></a>

## 60 秒跑通 Day 1

**前置：** Python 3.12+ · [uv](https://docs.astral.sh/uv/) · [Ollama](https://ollama.com/)（先 `ollama pull qwen2:7b` 或任意 chat 模型）

```bash
git clone https://github.com/moyunzero/agent-dev-practice.git
cd agent-dev-practice/tracks/agentguide/week01/day01-fastapi-hello
cp .env.example .env          # 纯 Ollama 可不填 Key
uv run uvicorn main:app --reload --port 8000
```

另开终端：

```bash
curl -s http://127.0.0.1:8000/health
curl -s http://127.0.0.1:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"用一句话介绍 FastAPI","provider":"ollama","temperature":0}'
```

Swagger：[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) · 教程：[Day1 长文](notes/agentguide/week01/day01-fastapi.md)

只要离线看桌面 Agent 循环（无 Key）：

```bash
cd tracks/harness && pip install -r requirements.txt && python3 s01_agent_loop/code.py --demo
```

---

## 三条学习轨

| 轨 | 适合谁 | 代码 | 长文 | 状态 |
|----|--------|------|------|------|
| **① AgentGuide** | 按 8 周把 API / RAG / Agent / 可观测 / 工业项目跑通 | [`tracks/agentguide/`](tracks/agentguide/) | [`notes/agentguide/`](notes/agentguide/) | `available` |
| **② Harness** | 通关后深挖桌面 Agent（loop → 权限 → 壳 → 记忆 → MCP → 审计） | [`tracks/harness/`](tracks/harness/) | [`notes/learn-workbuddy/`](notes/learn-workbuddy/) | `available`（s01–s24） |
| **③ AI Engineering** | 从环境与数学起手撕到 LLM / Agent / 生产；按课发布可跑切片 | [`tracks/ai-engineering/`](tracks/ai-engineering/) | [`notes/ai-engineering/`](notes/ai-engineering/) | `in_progress` |

**建议路径：** 轨①体验下表 #1–#3 → Week7–8 工业项目写进简历 → 再跑轨② s01 / s04 `--demo`；轨③可自 Phase 0 起独立跟练（与①②可并行）。

---

## 怎么学（一天 / 一章 / 一课）

更完整的节奏见 [学习指南](docs/STUDY.md)。最短闭环是：

1. 打开该目录 `README`：看文件说明、推荐顺序、验收命令  
2. 对照长文跑验收命令，确认终端输出和 README 一致  
3. 改一处参数、提示词或分支，再跑一遍，确认输出按预期变化  
4. 能用自己的话讲清：输入是什么、中间发生了什么、失败时先看哪  

卡在环境或命令上，把**轨 + 编号 + 系统 + 完整命令 + 报错**贴到 [Issue](https://github.com/moyunzero/agent-dev-practice/issues/new/choose)。同一天一起跑、互相贴验收输出，到 [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)。

---

## 推荐体验（先建立体感）

### 轨① · 五个里程碑

| # | 体验 | 你会看到 | 入口 |
|:-:|------|----------|------|
| 1 | **最小 API** | FastAPI + Ollama | [Day1](tracks/agentguide/week01/day01-fastapi-hello/) |
| 2 | **Naive RAG** | `POST /ask` + sources | [Day5–6](tracks/agentguide/week01/day05-06-naive-rag/) |
| 3 | **研究助手** | RAG + Web 工具 Agent | [Day21](tracks/agentguide/week03/day21-research-assistant/) |
| 4 | **客服整栈** | Compose + Prom/Grafana + Locust | [Day48–51](tracks/agentguide/week07/day48-51-customer-service-optimize/) |
| 5 | **投研 Crew** | 三人 sequential + ≥5 工具 | [Day52–56](tracks/agentguide/week07/day52-56-research-agent/) |

```bash
# Day 5–6 快速验收（首次 uv sync 会拉 Embedding，稍慢）
cd tracks/agentguide/week01/day05-06-naive-rag && uv sync
uv run uvicorn main:app --reload --port 8002
curl -s -X POST http://127.0.0.1:8002/ask \
  -H 'Content-Type: application/json' \
  -d '{"question":"chunk_overlap 是干什么的？"}'
```

收官文档：[简历怎么写量化](notes/agentguide/week07/day57-58-resume.md) · [系统设计怎么口述](notes/agentguide/week07/day59-60-interview-mock.md)  
完整 Day 表：[下方索引](#day-index) · 周细则：[docs/ROADMAP.md](docs/ROADMAP.md)

### 轨② · 五个切入点（建议通关轨①后）

| # | 体验 | 你会看到 | 入口 |
|:-:|------|----------|------|
| A | **Agent Loop** | 离线 `--demo` 讲清循环位置 | [s01](tracks/harness/s01_agent_loop/) |
| B | **Permission & Hooks** | 决策 → 审批 → 执行三岗 | [s04](tracks/harness/s04_permission_hooks/) |
| C | **Electron Shell** | Main / Renderer / Preload + IPC | [s05](tracks/harness/s05_electron_shell/) |
| D | **Sidecar Server** | 宿主 + JSON-RPC + RingBuffer | [s06](tracks/harness/s06_sidecar_server/) |
| E | **Audit & Sandbox** | 哈希链审计 + 命令沙盒边界 | [s23](tracks/harness/s23_audit_sandbox/) |

```bash
cd tracks/harness
pip install -r requirements.txt
python3 s01_agent_loop/code.py --demo
python3 s04_permission_hooks/code.py --demo
```

完整 24 章：[下方索引](#harness-index) · [tracks/harness/README.md](tracks/harness/README.md) · [notes/learn-workbuddy](notes/learn-workbuddy/)

---

## 8 周你将走上的路

| 周 | 主题 | 状态 | 结束时能演示 |
|:--:|------|:----:|--------------|
| 1 | FastAPI + Naive RAG | `available` | 文档问答 API + Docker |
| 2 | Advanced RAG | `available` | Hybrid / Milvus / RAGAs |
| 3 | Agent + Tools | `available` | 研究助手（含重试降级） |
| 4 | 性能 | `available` | Redis · 异步 · 压测 |
| 5 | 可观测与部署 | `available` | Trace · Prom · Grafana · 故障演练 → [week05](tracks/agentguide/week05/README.md) |
| 6 | Multi-Agent | `available` | AutoGen + CrewAI → [week06](tracks/agentguide/week06/README.md) |
| 7–8 | 工业项目 + 面试 | `available` | 客服 · 投研 · 简历 · Mock → [week07](tracks/agentguide/week07/README.md) |

---

## 关键特性

- **分轨清晰**：新学习项目先登 [`docs/TRACKS.md`](docs/TRACKS.md)，代码进 `tracks/<id>/`
- **一天 / 一章一目录**：轨①多数 day 自带 `uv.lock`；轨②章脚本支持离线 `--demo`
- **验收可抄**：README 写清文件说明、推荐顺序、curl / compose / `--demo` 命令
- **本地优先**：轨①默认 Ollama；轨②默认无 Key demo；付费 API 可选
- **长文自洽**：[`notes/`](notes/) 名词表 + 代码 + 坑 + 边界，可单独转发
- **路线可对上**：轨①跟 [AgentGuide](https://github.com/adongwanai/AgentGuide)；轨②跟 [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy)（教学切片，见 [NOTICE](tracks/harness/NOTICE.md)）

---

## Tech Stack

**轨①：** Python 3.12 · uv · FastAPI · LangChain / LangGraph · Chroma / Milvus · PostgreSQL · Ollama · Redis · AutoGen AgentChat · CrewAI · Prometheus / Grafana · Locust · Docker Compose · RAGAs · LangSmith（可选）

**轨②：** Python 3 · `mini_workbuddy` 教学辅助 · Anthropic Messages 风格协议 · 可选 DeepSeek / Anthropic（`--provider`）

---

## 适合谁 / 不适合谁

**适合**

- 有一点 Python，想按工程顺序把 Agent / RAG 跑通（轨①）
- 在跟 AgentGuide，缺「配套代码 + 教程」
- 求职需要**可量化项目经历**和**系统设计口述**
- 通关后想搞懂桌面 Agent 的 loop / 工具治理 / 权限（轨②）
- 想从环境、数学、手撕小实现重新打底（轨③）
- 愿意边学边改文档、补 FAQ、帮别人复现

**不太适合**

- 要开箱 SaaS → 看 [Dify](https://github.com/langgenius/dify) / [RAGFlow](https://github.com/infiniflow/ragflow)
- 零编程基础 → 先补 Python
- 要 WorkBuddy 产品源码 → 本仓是 clean-room 教学切片，不是逆向

---

## 环境与依赖（摘要）

| 层级 | 需要什么 |
|------|----------|
| 轨①几乎所有 day | Python 3.12+ · uv · Ollama |
| Embedding 日（Day4+） | 首次 sync 拉 torch，约 5–15 分钟，磁盘预留 ~2GB |
| 向量库 / 缓存 / 监控 | Docker Desktop（Milvus、Redis、Grafana、客服整栈等） |
| 工业客服 Day48–51 | Compose：API + Postgres + Prom + Grafana；Locust |
| 投研 Day52–56 | CrewAI + Ollama；默认 fixture，无付费 Key |
| 轨② Harness | `pip install -r tracks/harness/requirements.txt`；纯 `--demo` 可不填 Key |
| 轨③ AI Engineering | 按课目录 README；起步课常含 Python / Node / Rust 校验 |

某天 / 某章要 Docker / 端口 / Key，以**该目录 README**为准。

---

## 仓库结构

```text
agent-dev-practice/
├── tracks/
│   ├── agentguide/        # 轨①：week01/ … week07/
│   ├── harness/           # 轨②：s01–s24 可跑切片
│   └── ai-engineering/    # 轨③：按 Phase/课增量切片
├── notes/
│   ├── agentguide/        # 轨① 长文：week01/…week07/ + 索引
│   ├── learn-workbuddy/   # 轨② 长文：s01–s24 + 索引
│   └── ai-engineering/    # 轨③ 长文：按课发布
├── docs/
│   ├── TRACKS.md          # 全仓学习轨登记
│   ├── ROADMAP.md         # 轨① 8 周落地
│   └── STUDY.md           # 学习节奏与一起学
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── README.md              # 中文
└── README.en.md           # English
```

---

<a id="day-index"></a>

## 轨① · Day 1–60 完整索引

按周浏览也可：[notes/agentguide/](notes/agentguide/)

| Day | 主题 | 代码 | 教程 |
|:---:|------|------|------|
| 1 | FastAPI 最小 API | [day01](tracks/agentguide/week01/day01-fastapi-hello/) | [📖](notes/agentguide/week01/day01-fastapi.md) |
| 2 | LangChain LCEL + Memory | [day02](tracks/agentguide/week01/day02-langchain-lcel/) | [📖](notes/agentguide/week01/day02-langchain-lcel.md) |
| 3 | 文档加载 + 分块 | [day03](tracks/agentguide/week01/day03-rag-load-split/) | [📖](notes/agentguide/week01/day03-rag-load-split.md) |
| 4 | Embedding + Chroma | [day04](tracks/agentguide/week01/day04-rag-embed-store/) | [📖](notes/agentguide/week01/day04-rag-embed-store.md) |
| 5–6 | Naive RAG API | [day05-06](tracks/agentguide/week01/day05-06-naive-rag/) | [📖](notes/agentguide/week01/day05-06-naive-rag.md) |
| 7 | Docker 打包 | [day07](tracks/agentguide/week01/day07-docker/) | [📖](notes/agentguide/week01/day07-docker.md) |
| 8 | Query Transformation | [day08](tracks/agentguide/week02/day08-query-transform/) | [📖](notes/agentguide/week02/day08-query-transform.md) |
| 9 | 混合检索 + Rerank | [day09](tracks/agentguide/week02/day09-hybrid-rerank/) | [📖](notes/agentguide/week02/day09-hybrid-rerank.md) |
| 10–11 | RAGAs 评估 | [day10-11](tracks/agentguide/week02/day10-11-ragas-eval/) | [📖](notes/agentguide/week02/day10-11-ragas-eval.md) |
| 12 | Milvus | [day12](tracks/agentguide/week02/day12-milvus/) | [📖](notes/agentguide/week02/day12-milvus.md) |
| 13 | 复杂 PDF | [day13](tracks/agentguide/week02/day13-unstructured-pdf/) | [📖](notes/agentguide/week02/day13-unstructured-pdf.md) |
| 14 | 周度 RAG 升级 | [day14](tracks/agentguide/week02/day14-rag-upgrade/) | [📖](notes/agentguide/week02/day14-rag-upgrade.md) |
| 15 | ReAct Agent | [day15](tracks/agentguide/week03/day15-react-agent/) | [📖](notes/agentguide/week03/day15-react-agent.md) |
| 16 | 自定义天气工具 | [day16](tracks/agentguide/week03/day16-custom-weather-tool/) | [📖](notes/agentguide/week03/day16-custom-weather-tool.md) |
| 17 | SQL Agent | [day17](tracks/agentguide/week03/day17-sql-agent/) | [📖](notes/agentguide/week03/day17-sql-agent.md) |
| 18 | Function Calling | [day18](tracks/agentguide/week03/day18-function-calling/) | [📖](notes/agentguide/week03/day18-function-calling.md) |
| 19 | Agent Memory | [day19](tracks/agentguide/week03/day19-agent-memory/) | [📖](notes/agentguide/week03/day19-agent-memory.md) |
| 20 | Agent 错误处理 | [day20](tracks/agentguide/week03/day20-agent-error-handling/) | [📖](notes/agentguide/week03/day20-agent-error-handling.md) |
| 21 | 研究助手 Agent | [day21](tracks/agentguide/week03/day21-research-assistant/) | [📖](notes/agentguide/week03/day21-research-assistant.md) |
| 22 | 性能画像 | [day22](tracks/agentguide/week04/day22-perf-profile/) | [📖](notes/agentguide/week04/day22-perf-profile.md) |
| 23 | Redis 缓存 | [day23](tracks/agentguide/week04/day23-redis-cache/) | [📖](notes/agentguide/week04/day23-redis-cache.md) |
| 24–25 | 异步处理 | [day24-25](tracks/agentguide/week04/day24-25-async/) | [📖](notes/agentguide/week04/day24-25-async.md) |
| 26 | 批处理 | [day26](tracks/agentguide/week04/day26-batching/) | [📖](notes/agentguide/week04/day26-batching.md) |
| 27 | vLLM-Metal | [day27](tracks/agentguide/week04/day27-vllm/) | [📖](notes/agentguide/week04/day27-vllm.md) |
| 28 | Locust / JMeter | [day28](tracks/agentguide/week04/day28-load-test/) | [📖](notes/agentguide/week04/day28-load-test.md) |
| 29 | LangSmith | [day29](tracks/agentguide/week05/day29-tracing/) | [📖](notes/agentguide/week05/day29-tracing.md) |
| 30 | Prometheus | [day30](tracks/agentguide/week05/day30-prometheus/) | [📖](notes/agentguide/week05/day30-prometheus.md) |
| 31 | Grafana | [day31](tracks/agentguide/week05/day31-grafana/) | [📖](notes/agentguide/week05/day31-grafana.md) |
| 32 | Dockerfile | [day32](tracks/agentguide/week05/day32-docker/) | [📖](notes/agentguide/week05/day32-docker.md) |
| 33 | Compose + Redis | [day33](tracks/agentguide/week05/day33-compose/) | [📖](notes/agentguide/week05/day33-compose.md) |
| 34 | JSON 日志 | [day34](tracks/agentguide/week05/day34-logging/) | [📖](notes/agentguide/week05/day34-logging.md) |
| 35 | 故障演练 | [day35](tracks/agentguide/week05/day35-incident/) | [📖](notes/agentguide/week05/day35-incident.md) |
| 36–37 | AutoGen 核心 | [day36-37](tracks/agentguide/week06/day36-37-autogen-core/) | [📖](notes/agentguide/week06/day36-37-autogen-core.md) |
| 38 | AutoGen 三人实战 | [day38](tracks/agentguide/week06/day38-autogen-team/) | [📖](notes/agentguide/week06/day38-autogen-team.md) |
| 39–40 | CrewAI 核心 | [day39-40](tracks/agentguide/week06/day39-40-crewai-core/) | [📖](notes/agentguide/week06/day39-40-crewai-core.md) |
| 41 | CrewAI 旅行实战 | [day41](tracks/agentguide/week06/day41-crewai-travel/) | [📖](notes/agentguide/week06/day41-crewai-travel.md) |
| 42 | 框架对比 | [day42](tracks/agentguide/week06/day42-framework-compare/) | [📖](notes/agentguide/week06/day42-framework-compare.md) |
| 43–47 | 智能客服 RAG | [day43-47](tracks/agentguide/week07/day43-47-customer-service-rag/) | [📖](notes/agentguide/week07/day43-47-customer-service-rag.md) |
| 48–51 | 客服优化与部署 | [day48-51](tracks/agentguide/week07/day48-51-customer-service-optimize/) | [📖](notes/agentguide/week07/day48-51-customer-service-optimize.md) |
| 52–56 | 投研 Agent | [day52-56](tracks/agentguide/week07/day52-56-research-agent/) | [📖](notes/agentguide/week07/day52-56-research-agent.md) |
| 57–58 | 简历与项目总结 | [day57-58](tracks/agentguide/week07/day57-58-resume/) | [📖](notes/agentguide/week07/day57-58-resume.md) |
| 59–60 | 系统设计 Mock | [day59-60](tracks/agentguide/week07/day59-60-interview-mock/) | [📖](notes/agentguide/week07/day59-60-interview-mock.md) |

---

<a id="harness-index"></a>

## 轨② · Harness 章节（已发布）

| 章 | 主题 | 代码 | 教程 |
|----|------|------|------|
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

完整说明：[tracks/harness/README.md](tracks/harness/README.md)

---

<a id="aie-index"></a>

## 轨③ · AI Engineering（按课发布）

上游：[AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) · 本仓切片：[tracks/ai-engineering/](tracks/ai-engineering/) · 长文：[notes/ai-engineering/](notes/ai-engineering/)

课级可跑切片随学会进度增量发布；Phase 索引见轨 README。已发布：Phase 0 · [01](tracks/ai-engineering/p00-setup-and-tooling/01-dev-environment/) · [02](tracks/ai-engineering/p00-setup-and-tooling/02-git-and-collaboration/) · [03 GPU Setup & Cloud](tracks/ai-engineering/p00-setup-and-tooling/03-gpu-setup-and-cloud/) · [04 APIs & Keys](tracks/ai-engineering/p00-setup-and-tooling/04-apis-and-keys/) · [05 Jupyter Notebooks](tracks/ai-engineering/p00-setup-and-tooling/05-jupyter-notebooks/) · [06 Python Environments](tracks/ai-engineering/p00-setup-and-tooling/06-python-environments/) · [07 Docker for AI](tracks/ai-engineering/p00-setup-and-tooling/07-docker-for-ai/) · [08 Editor Setup](tracks/ai-engineering/p00-setup-and-tooling/08-editor-setup/) · [09 Data Management](tracks/ai-engineering/p00-setup-and-tooling/09-data-management/) · [10 Terminal & Shell](tracks/ai-engineering/p00-setup-and-tooling/10-terminal-and-shell/) · [11 Linux for AI](tracks/ai-engineering/p00-setup-and-tooling/11-linux-for-ai/) · [12 Debugging & Profiling](tracks/ai-engineering/p00-setup-and-tooling/12-debugging-and-profiling/) · [13 Python for AI Engineering](tracks/ai-engineering/p00-setup-and-tooling/13-python-for-ai-engineering/)。

---

## FAQ

<details>
<summary><strong>为什么代码在 <code>tracks/</code> 下，而不再是根目录 <code>week01/</code>？</strong></summary>

多轨并存后，公开代码统一放在 `tracks/<轨名>/`。轨①仍是原来的 `week01/`…`week07/`，只是挪到了 [`tracks/agentguide/`](tracks/agentguide/)。
</details>

<details>
<summary><strong>为什么是 8 周，文件夹却只有 week01–week07？</strong></summary>

AgentGuide 第 7–8 周是一块（工业项目 + 面试）。本仓放在 [`tracks/agentguide/week07/`](tracks/agentguide/week07/README.md)，不另建空的 `week08/`。
</details>

<details>
<summary><strong>必须按 Day 1→60 顺序吗？轨②呢？</strong></summary>

轨①建议按序；跳关前看该 day README「前置」。轨②建议先通关轨①，再按 s01→s04… 顺序；章与章有依赖（loop → 分发 → 可见性 → 权限）。
</details>

<details>
<summary><strong>没有 NVIDIA GPU 能跟完吗？</strong></summary>

可以。轨①默认 Ollama（CPU / Apple Metal）。Day27 走 vLLM-Metal，不是 CUDA 官方 vLLM。轨② `--demo` 完全离线。
</details>

<details>
<summary><strong><code>uv sync</code> 很慢或 OOM？</strong></summary>

Day4+ 会装 torch。关其它占内存程序，或只进单个 day 目录 sync。学完可删 `.venv`。
</details>

<details>
<summary><strong>8 周主线 / Harness / AIEFS 更新到哪了？</strong></summary>

轨①：**Day 1–60 全部 `available`。** 轨②：**s01–s24 全部 `available`（收官章已发布）。** 轨③：**`in_progress`**（从 Phase 0 起按课发布切片，见 [tracks/ai-engineering/](tracks/ai-engineering/)）。
</details>

<details>
<summary><strong>可以组队学，或帮忙改文档吗？</strong></summary>

可以。约好同一 Day / 章，各自跑验收命令，把输出贴到 [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)。命令失败开 Issue。发现步骤含糊、命令过时、另一套系统多出来的坑，直接按 [CONTRIBUTING.md](CONTRIBUTING.md) 提小 PR。节奏见 [docs/STUDY.md](docs/STUDY.md)。
</details>

---

<a id="learn-together"></a>

## 一起学 · 一起补

这是跟练仓，欢迎学习者一起把材料补完整。优先欢迎这些贡献：

| 类型 | 你可以做什么 |
|------|----------------|
| 提问 / 组队 | 到 [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions) 约同一 Day / 章、贴验收输出 |
| 文档 | 改错字、补你踩过的坑、把含糊步骤写成可抄命令 |
| 复现 | 在 Linux / Windows / 其他模型上跑通后，补环境说明 |
| 代码 | 修验收命令、补失败路径；范围尽量落在单日 / 单章 / 单课 |
| 翻译 | 按篇翻译 `notes/` 长文 |

- 组队、进度、互相核对 → [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)
- 跑不通 → [选模板开 Issue](https://github.com/moyunzero/agent-dev-practice/issues/new/choose)（写明轨 + Day/章/课 + 环境）
- 改教程 / 代码 → [CONTRIBUTING.md](CONTRIBUTING.md)
- 学习节奏 → [docs/STUDY.md](docs/STUDY.md)

觉得有用可以给本仓、[AgentGuide](https://github.com/adongwanai/AgentGuide)、[learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) 和 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) 点个 Star。Star 方便你之后回来，也让更多人找得到这份跟练材料。

---

## Acknowledgments

- 轨①路线：[AgentGuide · 开发岗 8 周计划](https://github.com/adongwanai/AgentGuide/blob/main/docs/05-roadmaps/learning-roadmap-development.md)（[@adongwanai](https://github.com/adongwanai)）
- 轨②蓝图：[learn-workbuddy](https://github.com/adongwanai/learn-workbuddy)（教学切片说明见 [tracks/harness/NOTICE.md](tracks/harness/NOTICE.md)）
- 轨③课程：[AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch)（教学切片说明见 [tracks/ai-engineering/NOTICE.md](tracks/ai-engineering/NOTICE.md)）

## License

[MIT](LICENSE) · Copyright (c) 2026 [moyunzero](https://github.com/moyunzero)
