# 学习指南

[中文](STUDY.md) · [English](STUDY.en.md)

本仓按 **天 / 章 / 课** 拆目录。每个目录的 README 写清文件说明、推荐顺序和验收命令。长文在 [`notes/`](../notes/)。

第一次来：先看根 [README 的路径表](../README.md#choose-path)，再跑 [Day 1](../tracks/agentguide/week01/day01-fastapi-hello/) 或 [s01 `--demo`](../tracks/harness/s01_agent_loop/)。

## 一次学习怎么闭环

对任意一天、一章或一课：

1. **打开目录 README**：确认前置、文件、推荐顺序  
2. **跑验收命令**：输出和 README 对得上，这一步才算跑通  
3. **对照长文**：名词、代码、坑、边界以对应 `notes/` 篇章为准  
4. **改一处再跑**：改参数、提示词或一个分支，确认输出按预期变化  
5. **用自己的话讲清**：输入是什么、中间发生了什么、失败时先看哪  

验收命令跑通，说明环境通了。能讲清、能小改，才说明这一课过关。

## 建议节奏

| 节奏 | 做法 |
|------|------|
| 工作日 | 一天一个 Day / 一章 / 一课；先跑通再读长文里的边界 |
| 周末 | 回看本周里程碑，补简历能量化的输出（QPS、P99、Compose、工具列表） |
| 组队 | 约定同一编号，各自贴验收输出；卡壳用 Issue，写清环境 |

轨①建议按 Day 顺序。跳关前先看该目录 README 的前置。轨②建议在轨①之后按 s01 → s24。轨③从 Phase 0 按课推进，切片随发布增量出现。

## 环境底线

| 轨 | 最少需要 |
|----|----------|
| ① | Python 3.12+ · [uv](https://docs.astral.sh/uv/) · [Ollama](https://ollama.com/) |
| ② | Python 3 · `pip install -r tracks/harness/requirements.txt`；纯 `--demo` 可不填 Key |
| ③ | 以该课目录 README 为准 |

Day 4 起首次 `uv sync` 可能较慢。Docker、端口、Key 以**该目录 README**为准。

## 卡住了怎么办

1. 先看该目录 README 和根 README 的 FAQ  
2. 概念和下一步：到 [Discussions Q&A](https://github.com/moyunzero/agent-dev-practice/discussions/categories/q-a)  
3. 命令失败：用 [跑不通模板](../.github/ISSUE_TEMPLATE/bug_report.md)，贴轨、编号、系统、完整命令、期望 vs 实际  

欢迎把你跑通后的环境差异补回文档，见 [CONTRIBUTING.md](../CONTRIBUTING.md)。

## 一起学

- 个人跟练：Fork 后按目录推进，笔记可以写在自己的仓库  
- 两人以上：同一天跑同一入口，到 [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions) 互相核对验收输出  
- 发现教程含糊或命令过时：直接提文档 PR，比只在聊天里吐槽更能帮到下一个人  

行为约定见 [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md)。
