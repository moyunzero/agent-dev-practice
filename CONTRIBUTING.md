# Contributing

[中文](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md)

感谢关注 **Agent Dev Practice**。本仓是三条学习轨的动手配套，欢迎提问、组队跟练、Issue 与 PR。组队和进度交流走 [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)；命令失败和文档缺陷走 Issue。

| 轨 | 上游 | 公开代码 | 长文 |
|----|------|----------|------|
| ① AgentGuide | [AgentGuide 开发岗](https://github.com/adongwanai/AgentGuide) | [`tracks/agentguide/`](tracks/agentguide/) | [`notes/agentguide/`](notes/agentguide/) |
| ② Harness | [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) | [`tracks/harness/`](tracks/harness/) | [`notes/learn-workbuddy/`](notes/learn-workbuddy/) |
| ③ AI Engineering | [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | [`tracks/ai-engineering/`](tracks/ai-engineering/) | [`notes/ai-engineering/`](notes/ai-engineering/) |

轨登记见 [`docs/TRACKS.md`](docs/TRACKS.md)。学习节奏见 [`docs/STUDY.md`](docs/STUDY.md)。行为约定见 [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)。

第一次贡献，优先选下面「好上手的贡献」。改动保持小，方便审。

## 好上手的贡献

- 修正错字、失效链接、复制后跑不通的命令  
- 把你卡住的那一步补进该目录 README 或 FAQ  
- 在另一套系统（Linux / Windows）或另一个本地模型上复现后，补环境说明  
- 按篇翻译一篇 `notes/` 长文  
- 给验收命令补上期望输出片段  

这些改动通常只动一个目录或一篇笔记，适合作为第一个 PR。维护者也会用 `good first issue` 标出适合新手的 Issue。

## 提问与报告问题

组队学习、互相核对验收输出：用 [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)。  
命令失败、教程和代码对不上：用 [Issue 模板](https://github.com/moyunzero/agent-dev-practice/issues/new/choose)，并尽量提供：

| 项 | 轨①示例 | 轨②示例 | 轨③示例 |
|----|---------|---------|---------|
| **编号** | Week 2 / Day 12 | s04 Permission Hooks | Phase 0 / 04 APIs & Keys |
| **目录** | `tracks/agentguide/week02/day12-milvus/` | `tracks/harness/s04_permission_hooks/` | `tracks/ai-engineering/p00-setup-and-tooling/04-apis-and-keys/` |
| **环境** | macOS / Python 3.12 / Ollama | Python 3.12；是否 `--demo` | 该课 README 要求的工具链 |
| **已执行命令** | 完整复制终端命令 | 同上 | 同上 |
| **期望 vs 实际** | 截图或日志片段 | 同上 | 同上 |

学习提问和「跑不通」分开提，方便后来的人搜索。

## 提交 PR

1. Fork 本仓库，从 `main` 拉分支  
2. 改动范围尽量**单日 / 单章 / 单课目录**或**单篇 notes**  
3. 若改验收命令，请同步对应长文里的相同步骤：  
   - 轨① → `notes/agentguide/weekXX/dayYY-*.md`  
   - 轨② → `notes/learn-workbuddy/sXX-*.md`  
   - 轨③ → `notes/ai-engineering/pXX/NN-*.md`  
4. PR 描述写明：哪一轨、哪 Day/章/课、复现步骤、验证方式  

### PR 自检

- [ ] 未提交 `.venv/`、`chroma_db/`、`.env`、密钥、私人沙盒目录  
- [ ] 公开文档不含个人学习日期  
- [ ] day / 章 / 课 README 不链接仅本地使用的进度文件  
- [ ] 若改了索引，中英文入口一起改（`README.md` / `README.en.md`）  

## 内容贡献方向

- 修正教程中的错误或过时 API  
- 补充常见问题与边界说明  
- 改进某 day / 章 / 课的验收命令可读性  
- 长文 `notes/` 的英文译本（按篇单独 PR）  
- 轨③：在已发布切片上补复现说明；新课切片需与上游课次对齐，并遵守 [`tracks/ai-engineering/NOTICE.md`](tracks/ai-engineering/NOTICE.md)  
- 轨②：改动需与上游 clean-room / [`tracks/harness/NOTICE.md`](tracks/harness/NOTICE.md) 一致  

请勿把专有源码、密钥、个人进度文件或未授权材料推进本仓。

## License

贡献即表示同意 [MIT License](LICENSE)。Harness 切片另见 [`tracks/harness/NOTICE.md`](tracks/harness/NOTICE.md)。AI Engineering 切片另见 [`tracks/ai-engineering/NOTICE.md`](tracks/ai-engineering/NOTICE.md)。
