# Python Environments：隔离依赖与可复现安装

> Dependency hell is real. Virtual environments are the cure.  
> —— 上游课首题记（[Python Environments · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/06-python-environments/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 06 · Python Environments** 全文：Learning Objectives → Problem → Concept → Build → pyproject.toml → Lockfiles → Common Mistakes → Use It → Exercises / Hints → Key Terms，并纳入 `quiz.json`。可跑入口：`code/env_setup.sh`。本课无 `outputs/`、无 Ship It。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | Shell |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~30 minutes |
| 课目录 | [06-python-environments](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/06-python-environments) |
| 互动课页 | [python-environments](https://aiengineeringfromscratch.com/learn/setup-and-tooling/python-environments) |
| 可跑切片 | [tracks/…/06-python-environments](../../../tracks/ai-engineering/p00-setup-and-tooling/06-python-environments/) |

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Create isolated virtual environments using `uv`, `venv`, or `conda` | 至少一种路径能建环境并 `activate`；`which python` 指向该环境 |
| 2 | Write a `pyproject.toml` with optional dependency groups and generate lockfiles for reproducibility | 能区分 toml 范围声明与 lock 精确钉扎；理解 optional extras |
| 3 | Diagnose and fix common pitfalls: global installs, pip/conda mixing, CUDA version mismatches | 五条常见错误能指出修法；CUDA：PyTorch 版本 ≤ 驱动版本 |
| 4 | Implement a per-phase environment strategy for projects with conflicting dependencies | 说明为何不宜整课共用一个环境 |

---

## Key Terms

| Term | Colloquial | Definition |
|------|------------|------------|
| Virtual environment | "A venv" | Isolated directory with its own interpreter and packages, separate from system Python |
| Lockfile | "Pinned dependencies" | Exact versions of every package, including transitive dependencies |
| pyproject.toml | "The new setup.py" | Standard project config replacing setup.py / setup.cfg / requirements.txt |
| Transitive dependency | "A dependency of a dependency" | If A depends on B and B depends on C, C is transitive for A |
| CUDA mismatch | "My GPU isn't working" | PyTorch built for a CUDA version the driver does not support |

---

## The Problem

A global `pip install` overwrites the previous package set. AI stacks amplify this: PyTorch / JAX / TensorFlow ship distinct CUDA bindings; model libraries pin framework versions; CUDA 11.8 builds and 12.x drivers are not interchangeable. Isolation per project is the remedy.

---

## The Concept

```mermaid
graph TD
    subgraph without["Without virtual environments"]
        SP[System Python] --> CONFLICT["only one torch version"]
    end
    subgraph with["With virtual environments"]
        PA["Project A .venv"] --> T24["torch 2.4"]
        PB["Project B .venv"] --> T21["torch 2.1"]
    end
```

### Figure `s0-env-isolation`

![Per-project venv vs colliding global site-packages](./assets/s0-env-isolation.svg)

Both pins can be correct; they cannot share one interpreter. A second global install overwrites the first. Per-project environments keep separate `site-packages`.

---

## Build · Option 1 — uv（Recommended）

`uv` manages virtualenvs, Python versions, and resolution; typically much faster than pip.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv python install 3.12
cd your-project
uv venv
source .venv/bin/activate
uv pip install torch numpy
```

Project bootstrap:

```bash
uv init my-ai-project
cd my-ai-project
uv add torch numpy matplotlib
```

Official notes: `uv add` updates `pyproject.toml` and the lockfile; optional extras use `uv add <pkg> --optional <extra>`. See [uv dependencies](https://docs.astral.sh/uv/concepts/projects/dependencies/) and [project layout / lockfile](https://docs.astral.sh/uv/concepts/projects/layout/).

---

## Build · Option 2 — venv（Built-in）

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install torch numpy
```

---

## Build · Option 3 — conda（When needed）

Use conda for non-Python stacks (CUDA toolkit, cuDNN, C libraries), restricted clusters, or when upstream docs require it. Prefer Miniconda over full Anaconda.

Rule: if the environment is a conda environment, install packages with conda. Mixing `pip install` bypasses conda’s solver and desynchronizes its view of the environment. If pip is unavoidable, install all conda packages first, pip last.

---

## Build · Per-phase strategy

Do not use one environment for the entire curriculum. Phases 0–3 can share a lightweight env; later phases may need distinct `.venv` trees. `code/env_setup.sh` creates the course base environment at the repository root.

---

## pyproject.toml Basics

```toml
[project]
name = "ai-engineering-from-scratch"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "numpy>=1.26",
    "matplotlib>=3.8",
    "jupyter>=1.0",
    "scikit-learn>=1.4",
]

[project.optional-dependencies]
torch = ["torch>=2.3", "torchvision>=0.18"]
llm = ["anthropic>=0.39", "openai>=1.50"]
```

```bash
uv pip install -e ".[torch]"
uv pip install -e ".[llm]"
uv pip install -e ".[torch,llm]"
```

`pyproject.toml` declares **ranges**. Editable installs (`-e`) require a build backend and a discoverable package layout.

---

## Lockfiles

A lockfile pins every package, including transitive dependencies, for identical installs across machines. Commit the lockfile; do not commit `.venv`.

```bash
uv add numpy                                          # updates uv.lock
uv pip compile pyproject.toml -o requirements.lock    # pip-tools style
uv pip install -r requirements.lock
```

`uv.lock` is uv-specific, human-readable TOML, and should not be edited by hand. See [locking environments](https://docs.astral.sh/uv/pip/compile/).

---

## Common Mistakes

| # | Mistake | Check / fix |
|---|---------|-------------|
| 1 | Global `pip install` | Activate venv; `which python` / `which pip` must resolve inside `.venv` |
| 2 | pip + conda mix | Prefer conda-only; pip last if required |
| 3 | Forgot `activate` | Prompt shows `(.venv)`; otherwise system Python is used |
| 4 | Commit `.venv/` | Add `.venv/` to `.gitignore`; commit toml + lockfile |
| 5 | CUDA mismatch | Compare `nvidia-smi` driver CUDA with `torch.version.cuda`; PyTorch CUDA must be ≤ driver CUDA |

Homebrew / PEP 668 may reject `pip install --user` on the system interpreter (`externally-managed-environment`). That is a platform guard, not a substitute for a project venv. Do not pass `--break-system-packages` for routine work.

---

## Use It

From the **upstream course repository root**:

```bash
bash phases/00-setup-and-tooling/06-python-environments/code/env_setup.sh
```

The script locates `uv` or falls back to `venv`, requires Python ≥ 3.11, creates/reuses `.venv`, asserts `which python` is inside the venv, installs `numpy matplotlib jupyter scikit-learn pandas`, verifies imports (`sklearn`, `jupyter_core`), runs a NumPy matmul check, and WARNs if PyTorch is absent.

真跑以**克隆上游课仓后**从该仓根目录执行为准。脚本用 `code/` 向上四级定位仓库根；目录深度与上游课布局绑定。

---

## Exercises

1. Run `env_setup.sh`; all checks PASS (PyTorch may WARN).  
2. Second environment with a different numpy pin (e.g. `numpy==1.26.4`); versions must differ.  
3. `pyproject.toml` listing `torch` and `anthropic`; install until both import.  
4. Without a venv, `pip install --user <small pkg>`, read `Location` from `pip show`, then uninstall. If the OS blocks user installs, document `Location` semantics using a package already inside a project `.venv`.

---

## Checklist

1. What problem do virtual environments solve?  
2. What is a lockfile, and why commit it?  
3. How to verify python/pip belong to the venv?  
4. Why is mixing pip and conda harmful?  
5. Likely cause of CUDA not available with an NVIDIA GPU present?  
6. Why not one `.venv` for the whole course?  

---

## References

- Upstream lesson: [docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/06-python-environments/docs/en.md)  
- [uv documentation](https://docs.astral.sh/uv/)  
- [PEP 668](https://peps.python.org/pep-0668/)  
- Figure `s0-env-isolation`: `site/figures-setup.js`  
