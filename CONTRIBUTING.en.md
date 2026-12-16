# Contributing

[中文](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md)

Thanks for checking out **Agent Dev Practice**. This repo is the hands-on companion for two learning tracks — Issues and PRs welcome:

| Track | Roadmap | Public code | Write-ups |
|-------|---------|-------------|-----------|
| ① AgentGuide | [AgentGuide eng track](https://github.com/adongwanai/AgentGuide) | [`tracks/agentguide/`](tracks/agentguide/) | [`notes/agentguide/`](notes/agentguide/) |
| ② Harness | [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) | [`tracks/harness/`](tracks/harness/) | [`notes/learn-workbuddy/`](notes/learn-workbuddy/) |

Track registry: [`docs/TRACKS.md`](docs/TRACKS.md). English entry: [`README.en.md`](README.en.md).

## Reporting bugs

Use the [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.md) and include:

| Item | Track ① example | Track ② example |
|------|-----------------|-----------------|
| **ID** | Week 2 / Day 12 | s04 Permission Hooks |
| **Directory** | `tracks/agentguide/week02/day12-milvus/` | `tracks/harness/s04_permission_hooks/` |
| **Environment** | macOS / Python 3.12 / Ollama | Python 3.12; `--demo` or not |
| **Commands run** | Paste full terminal commands | same |
| **Expected vs actual** | Screenshot or log snippet | same |

## Pull requests

1. Fork, branch from `main`
2. Prefer a **single day / chapter** or **single notes article** — avoid drive-by formatting
3. If you change acceptance commands, sync the matching write-up steps:
   - Track ① → `notes/agentguide/weekXX/dayYY-*.md`
   - Track ② → `notes/learn-workbuddy/sXX-*.md`
4. PR description: which track, which Day/chapter, repro steps, how you verified

### PR checklist

- [ ] No `.venv/`, `chroma_db/`, `.env`, secrets, or `learn-workbuddy-main/` private sandbox
- [ ] No personal learning dates (`YYYY-MM-DD`) in public docs
- [ ] Day / chapter READMEs do not link `LEARN.md`, `PROGRESS.md`, `PROGRESS_STAGE2.md`, etc.
- [ ] If you touch indexes, update both Chinese and English (`README.md` / `README.en.md`) when both exist

## Good contribution ideas

- Fix wrong or outdated APIs in tutorials
- Add FAQ / edge-case notes
- Improve readability of acceptance commands
- Track ②: more public slices (must stay clean-room / NOTICE-compatible)
- English translations of long-form `notes/` articles (welcome as focused PRs)

## Maintainers (local)

After publishing a new day / chapter, sync public docs (Chinese + English indexes where present):

- Track ①: root README / README.en.md day indexes, `docs/ROADMAP.md`, day README, `notes/agentguide/`
- Track ②: `tracks/harness/` indexes + chapter README, `notes/learn-workbuddy/`, root dual-track tables

Local flow: `docs/PUBLIC_SYNC.md` (not published). Registry: `docs/TRACKS.md`.

## License

By contributing you agree to the [MIT License](LICENSE). Harness slices: also see [`tracks/harness/NOTICE.md`](tracks/harness/NOTICE.md).
