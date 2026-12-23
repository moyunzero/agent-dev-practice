# Contributing

[中文](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md)

Thanks for checking out **Agent Dev Practice**. This repo is the hands-on companion for three learning tracks. Questions, study pairs, Issues, and PRs are welcome. Study pairs belong in [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions); failed commands and doc bugs belong in Issues.

| Track | Roadmap | Public code | Write-ups |
|-------|---------|-------------|-----------|
| ① AgentGuide | [AgentGuide eng track](https://github.com/adongwanai/AgentGuide) | [`tracks/agentguide/`](tracks/agentguide/) | [`notes/agentguide/`](notes/agentguide/) |
| ② Harness | [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) | [`tracks/harness/`](tracks/harness/) | [`notes/learn-workbuddy/`](notes/learn-workbuddy/) |
| ③ AI Engineering | [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | [`tracks/ai-engineering/`](tracks/ai-engineering/) | [`notes/ai-engineering/`](notes/ai-engineering/) |

Track registry: [`docs/TRACKS.md`](docs/TRACKS.md). Study loop: [`docs/STUDY.en.md`](docs/STUDY.en.md). Conduct: [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md). English entry: [`README.en.md`](README.en.md).

For a first contribution, start with the list below and keep the diff small.

## Good first contributions

- Typos, dead links, commands that fail after copy-paste  
- The step where you got stuck, written back into that folder README or the FAQ  
- A repro note after running on Linux / Windows or another local model  
- An English translation of one `notes/` article  
- Expected output snippets next to acceptance commands  

These usually touch one folder or one article. Maintainers also tag beginner-friendly Issues with `good first issue`.

## Questions and bug reports

Study pairs and acceptance-output check-ins: [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions).  
Failed commands or docs that don't match the code: an [Issue template](https://github.com/moyunzero/agent-dev-practice/issues/new/choose), including:

| Item | Track ① example | Track ② example | Track ③ example |
|------|-----------------|-----------------|-----------------|
| **ID** | Week 2 / Day 12 | s04 Permission Hooks | Phase 0 / 04 APIs & Keys |
| **Directory** | `tracks/agentguide/week02/day12-milvus/` | `tracks/harness/s04_permission_hooks/` | `tracks/ai-engineering/p00-setup-and-tooling/04-apis-and-keys/` |
| **Environment** | macOS / Python 3.12 / Ollama | Python 3.12; `--demo` or not | Toolchain from that lesson README |
| **Commands run** | Paste full terminal commands | same | same |
| **Expected vs actual** | Screenshot or log snippet | same | same |

File study questions separately from broken runs so later readers can search.

## Pull requests

1. Fork, branch from `main`  
2. Prefer a **single day / chapter / lesson** or **single notes article**  
3. If you change acceptance commands, sync the matching write-up steps:  
   - Track ① → `notes/agentguide/weekXX/dayYY-*.md`  
   - Track ② → `notes/learn-workbuddy/sXX-*.md`  
   - Track ③ → `notes/ai-engineering/pXX/NN-*.md`  
4. PR description: which track, which Day/chapter/lesson, repro steps, how you verified  

### PR checklist

- [ ] No `.venv/`, `chroma_db/`, `.env`, secrets, or private sandbox directories  
- [ ] No personal learning dates in public docs  
- [ ] Day / chapter / lesson READMEs do not link local-only progress files  
- [ ] If you touch indexes, update both Chinese and English (`README.md` / `README.en.md`) when both exist  

## Good contribution ideas

- Fix wrong or outdated APIs in tutorials  
- Add FAQ / edge-case notes  
- Improve readability of acceptance commands  
- English translations of long-form `notes/` articles (one article per PR)  
- Track ③: repro notes on published slices; new lesson slices must match upstream lesson ids and [`tracks/ai-engineering/NOTICE.md`](tracks/ai-engineering/NOTICE.md)  
- Track ②: stay clean-room / [`tracks/harness/NOTICE.md`](tracks/harness/NOTICE.md) compatible  

Do not push proprietary source, secrets, personal progress files, or unauthorized material.

## License

By contributing you agree to the [MIT License](LICENSE). Harness slices: [`tracks/harness/NOTICE.md`](tracks/harness/NOTICE.md). AI Engineering slices: [`tracks/ai-engineering/NOTICE.md`](tracks/ai-engineering/NOTICE.md).
