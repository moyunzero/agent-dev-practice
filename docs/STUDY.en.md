# Study guide

[中文](STUDY.md) · [English](STUDY.en.md)

This repo splits work by **day / chapter / lesson**. Each folder README lists files, order, and acceptance commands. Write-ups live under [`notes/`](../notes/).

First visit: pick a path in the root [README](../README.en.md#choose-path), then run [Day 1](../tracks/agentguide/week01/day01-fastapi-hello/) or [s01 `--demo`](../tracks/harness/s01_agent_loop/).

## One study loop

For any day, chapter, or lesson:

1. **Open the folder README**: prereqs, files, recommended order  
2. **Run the acceptance commands**: the step counts when output matches the README  
3. **Read the write-up**: terms, code, pitfalls, and bounds live in the matching `notes/` article  
4. **Change one thing and run again**: a parameter, prompt, or branch  
5. **Explain it in your own words**: input, what happened, where to look on failure  

A green acceptance run means the environment works. Passing the lesson also means you can explain it and make a small change.

## Suggested cadence

| Cadence | What to do |
|---------|------------|
| Weekdays | One Day / chapter / lesson; run first, then read bounds in the write-up |
| Weekend | Revisit the week's milestone; keep outputs you can quantify (QPS, P99, Compose, tool list) |
| Study pair | Agree on the same id and paste acceptance output; use Issues when stuck |

Track ① is best in Day order. Check a folder README before skipping. Track ② fits after track ①, s01 → s24. Track ③ starts at Phase 0; slices appear as lessons publish.

## Minimum environment

| Track | Needs |
|-------|--------|
| ① | Python 3.12+ · [uv](https://docs.astral.sh/uv/) · [Ollama](https://ollama.com/) |
| ② | Python 3 · `pip install -r tracks/harness/requirements.txt`; `--demo` needs no key |
| ③ | Follow that lesson folder's README |

From Day 4, the first `uv sync` can be slow. Docker, ports, and keys follow **that folder's README**.

## When you get stuck

1. Read the folder README and the root README FAQ  
2. Concept or next-step questions: [Discussions Q&A](https://github.com/moyunzero/agent-dev-practice/discussions/categories/q-a)  
3. Failed commands: use the [bug template](../.github/ISSUE_TEMPLATE/bug_report.md) with track, id, OS, full commands, expected vs actual  

If your machine needed an extra step, a docs PR helps the next learner. See [CONTRIBUTING.en.md](../CONTRIBUTING.en.md).

## Learning together

- Solo: fork and move folder by folder; keep personal notes in your own repo  
- Two or more: run the same entry on the same day and compare acceptance output in [Discussions](https://github.com/moyunzero/agent-dev-practice/discussions)  
- Fuzzy tutorial or stale command: a docs PR helps more than a private complaint  

See [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md).
