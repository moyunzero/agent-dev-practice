# AI Engineering 轨（阶段③）— From Scratch 全 20 Phase

[中文](./README.md) · [English](./README.en.md)

> **状态**：`in_progress`（按课增量发布可跑切片）  
> **轨登记**：[docs/TRACKS.md](../../docs/TRACKS.md) · **上游**：[AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch)

先手撕小实现，再对照生产库——把框架从黑盒变成你能拆开的工具。本目录是本仓**可跑切片**：学会一课再同步一课，命名对齐上游 `phases/<phase>/<lesson>/`。

教学长文在 [`notes/ai-engineering/`](../../notes/ai-engineering/)；完整教案、测验与多语言代码仍以上游仓库为准。归属见 [NOTICE.md](./NOTICE.md)。

## Phase 索引

| Phase | 主题 | 状态 | 切片根 |
|------:|------|:----:|--------|
| 0 | Setup & Tooling | `available` | [p00-setup-and-tooling](./p00-setup-and-tooling/)（[01](./p00-setup-and-tooling/01-dev-environment/) · [02](./p00-setup-and-tooling/02-git-and-collaboration/) · [03](./p00-setup-and-tooling/03-gpu-setup-and-cloud/) · [04](./p00-setup-and-tooling/04-apis-and-keys/) · [05](./p00-setup-and-tooling/05-jupyter-notebooks/) · [06](./p00-setup-and-tooling/06-python-environments/) · [07](./p00-setup-and-tooling/07-docker-for-ai/) · [08](./p00-setup-and-tooling/08-editor-setup/) · [09](./p00-setup-and-tooling/09-data-management/) · [10](./p00-setup-and-tooling/10-terminal-and-shell/) · [11](./p00-setup-and-tooling/11-linux-for-ai/) · [12](./p00-setup-and-tooling/12-debugging-and-profiling/) · [13](./p00-setup-and-tooling/13-python-for-ai-engineering/) `available`） |
| 1 | Math Foundations | `planned` | — |
| 2 | ML Fundamentals | `planned` | — |
| 3 | Deep Learning Core | `planned` | — |
| 4 | Computer Vision | `planned` | — |
| 5 | NLP Foundations to Advanced | `planned` | — |
| 6 | Speech and Audio | `planned` | — |
| 7 | Transformers Deep Dive | `planned` | — |
| 8 | Generative AI | `planned` | — |
| 9 | Reinforcement Learning | `planned` | — |
| 10 | LLMs from Scratch | `planned` | — |
| 11 | LLM Engineering | `planned` | — |
| 12 | Multimodal AI | `planned` | — |
| 13 | Tools and Protocols | `planned` | — |
| 14 | Agent Engineering | `planned` | — |
| 15 | Autonomous Systems | `planned` | — |
| 16 | Multi-Agent and Swarms | `planned` | — |
| 17 | Infrastructure and Production | `planned` | — |
| 18 | Ethics, Safety, Alignment | `planned` | — |
| 19 | Capstone Projects | `planned` | — |

## 课切片约定

```text
tracks/ai-engineering/
  p00-setup-and-tooling/
    01-dev-environment/     # 掌握后出现
      README.md             # 状态 + 验收命令 + 长文链
      code/                 # 可跑入口（自上游同步的最小集）
```

状态词：`planned` → `in_progress` → `available`（与全仓公开文档一致）。

## 和轨①②的关系

轨①②已通关亦可独立开本轨。建议从 **Phase 0 · Dev Environment** 起按上游顺序推进，不跳 Phase。
