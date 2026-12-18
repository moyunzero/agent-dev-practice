# Jupyter Notebooks：交互实验台与生产脚本边界

> Notebooks are the lab bench of AI engineering. You prototype here, then move what works into production.  
> —— 上游课首题记（[Jupyter Notebooks · docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/05-jupyter-notebooks/docs/en.md)）

本文对应 [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) **Phase 0 · Lesson 05 · Jupyter Notebooks** 全文：Learning Objectives → Problem → Concept → Build → Use It → Ship It → Exercises / Hints → Key Terms，并纳入 `quiz.json`。可跑入口：`code/notebook_tips.py`；产物：`outputs/prompt-notebook-helper.md`。

| 元数据 | 值（上游） |
|--------|------------|
| Type | Build |
| Languages | Python |
| Prerequisites | Phase 0, Lesson 01 |
| Time | ~30 minutes |
| 课目录 | [05-jupyter-notebooks](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/05-jupyter-notebooks) |
| 互动课页 | [jupyter-notebooks](https://aiengineeringfromscratch.com/learn/setup-and-tooling/jupyter-notebooks) |
| 可跑切片 | [tracks/…/05-jupyter-notebooks](../../../tracks/ai-engineering/p00-setup-and-tooling/05-jupyter-notebooks/) |

---

## Learning Objectives

| # | Upstream objective | Completion criteria |
|---|--------------------|---------------------|
| 1 | Install and launch JupyterLab, Jupyter Notebook, or VS Code with the Jupyter extension | 至少一种界面可新建 `.ipynb` 并执行 cell |
| 2 | Use magic commands (`%timeit`, `%%time`, `%matplotlib inline`) to benchmark and visualize inline | 能区分 `%timeit`（多次平均）与 `%%time`（整格一次） |
| 3 | Distinguish when to use notebooks vs scripts and apply "explore in notebooks, ship in scripts" | 口述口诀与工作流四步 |
| 4 | Identify and avoid out-of-order execution, hidden state, and memory leaks | 能用 Restart & Run All 自检；说明隐藏状态与内存处理 |

---

## Key Terms

| Term | Colloquial | Definition |
|------|------------|------------|
| Kernel | "The thing running my code" | Separate Python process that executes cells and keeps variables in memory |
| Cell | "A code block" | Independently runnable unit: code or markdown |
| Magic command | "Jupyter tricks" | Commands prefixed with `%` / `%%` that control the notebook environment |
| `.ipynb` | "Notebook file" | JSON file of cells, outputs, and metadata (IPython Notebook) |

---

## The Problem

AI papers, tutorials, and Kaggle workflows rely on notebooks: execute code in pieces, render outputs inline, interleave explanation, iterate quickly. Used indiscriminately, notebooks also create debugging failures that scripts would have avoided. The skill is knowing **when** to use each form.

---

## The Concept

A notebook is an ordered list of cells (code or markdown).

```mermaid
graph TD
    A["Markdown Cell"] --> B["Code Cell → output"]
    B --> C["Code Cell → inline plot"]
```

The **kernel** is a background Python process. Running a cell sends code to the kernel; results return to the UI. All cells share one kernel, so variables persist across cells. Cells may be executed in any click order—flexible, and a common source of latent bugs.

### Figure `s0-cell-order`

![Execution counters and stale state after re-running an earlier cell](./assets/s0-cell-order.svg)

Bracket numbers record **when** a cell last ran, not its position in the file. Re-running an earlier cell can leave later cells dependent on stale in-memory state that the saved `.ipynb` does not fully express. Honest check: **Kernel → Restart & Run All**.

---

## Build · Step 1 — Interfaces

| Interface | Install / launch | Fit |
|-----------|------------------|-----|
| JupyterLab | `pip install jupyterlab` → `jupyter lab` | Common in AI work; tabs, file browser, terminal |
| Jupyter Notebook | `pip install notebook` → `jupyter notebook` | Lightweight, one notebook at a time |
| VS Code | Jupyter extension | Editor-native; Git and debugging |

All three read/write the same `.ipynb` format.

```bash
pip install jupyterlab
jupyter lab
```

---

## Build · Step 2 — Modes and shortcuts

| Mode | Enter | Purpose |
|------|-------|---------|
| Command | `Esc` | Cell-level ops (insert, delete, type change, run) |
| Edit | `Enter` | Edit cell contents |

Primary shortcut: **`Shift+Enter`** (run cell, move to next).

Command mode (selected): `A` / `B` insert above/below; `DD` delete; `M` / `Y` markdown/code; `Z` undo cell op.

Edit mode: `Tab` autocomplete; `Shift+Tab` signature help.

---

## Build · Step 3 — Cell types

**Code cells** execute Python and display outputs. **Markdown cells** render documentation (headers, emphasis, LaTeX `$E=mc^2$`, tables, images) and do not run as Python.

---

## Build · Step 4 — Magic commands

Not Python: line magic `%` / cell magic `%%`.

| Command | Behavior | Use when |
|---------|----------|----------|
| `%timeit …` | Many runs; statistical average | Microbenchmarks |
| `%%time` | Entire cell once; wall time | Training / long cells |
| `%matplotlib inline` | Plots render under the cell | Before plotting |
| `!pip install …` | Shell command from the notebook | Install into the **kernel's** interpreter |
| `%env VAR` | Inspect environment variable | e.g. CUDA visibility |

---

## Build · Step 5 — Rich output

The last expression in a cell is displayed (e.g. `df` → HTML table; prefer not wrapping in `print` for tables). Plots via matplotlib appear under the cell. Images:

```python
from IPython.display import Image, display
display(Image(filename="architecture.png"))
```

Lesson script `code/notebook_tips.py` demonstrates timing, plotting to file, DataFrame printing, memory sizing, and magic equivalents without a GUI:

```python
# entry: timing_comparison / inline_plotting / dataframe_display /
#        memory_check / magic_command_equivalents
python code/notebook_tips.py
```

---

## Build · Step 6 — Google Colab

[Colab](https://colab.research.google.com): hosted notebook, free GPU tier, preinstalled scientific stack.

1. Upload or create a notebook  
2. **Runtime → Change runtime type → T4 GPU** (free tier naming may vary)  

| Topic | Local Jupyter | Colab free tier |
|-------|---------------|-----------------|
| Files | Persist on disk | Ephemeral workspace across sessions |
| Packages | Manual install | Many preinstalled |
| GPU | Local hardware | Runtime selector; contention possible |
| Persistence | Local paths | `drive.mount('/content/drive')` or download |
| Idle | Until you stop | ~90 minutes inactivity may disconnect |

---

## Use It — Notebooks vs scripts

| Notebooks | Scripts (`.py`) |
|-----------|-----------------|
| Explore data, prototype models, visualize, explain, course labs | Training pipelines, reusable utilities, scheduled jobs, production packages |

Rule: **explore in notebooks, ship in scripts**.

Workflow: explore → prototype in notebook → move working code to `.py` → import back into notebooks for further experiments.

### Common traps

| Trap | Symptom | Mitigation |
|------|---------|------------|
| Out-of-order execution | Works locally; fails top-to-bottom for others | Restart & Run All before sharing |
| Hidden state | Deleted cell; variable still in memory | Restart kernel regularly |
| Memory leaks | Large frames/models accumulate | `del` + `gc.collect()`, or restart |

---

## Ship It

Artifact: `outputs/prompt-notebook-helper.md` — diagnostic prompt covering kernel crashes, display failures, memory growth, execution-order bugs, and Colab-specific failures, plus a short diagnostic checklist.

---

## Exercises

1. In JupyterLab, `%timeit` list comprehension vs NumPy for 100,000 elements (same size both cells).  
2. Markdown + code: load CSV, display `df`, plot; then **Restart & Run All** with no errors.  
3. Paste `code/notebook_tips.py` into Colab with a GPU runtime; confirm section prints and `torch.cuda.is_available()` is `True` (may be deferred if Colab is unavailable; criteria remain required knowledge).

---

## Checklist

1. What is a Jupyter notebook? What does the kernel do?  
2. Difference between `%timeit` and `%%time`  
3. Most common cause of “works for me, fails top-to-bottom”  
4. When to move code from notebook to `.py`  
5. Purpose of `prompt-notebook-helper.md`  

---

## References

- Upstream lesson: [docs/en.md](https://github.com/rohitg00/ai-engineering-from-scratch/blob/main/phases/00-setup-and-tooling/05-jupyter-notebooks/docs/en.md)  
- [JupyterLab documentation](https://jupyterlab.readthedocs.io/)  
- [Google Colab FAQ](https://research.google.com/colaboratory/faq.html)  
- Figure `s0-cell-order`: `site/figures-setup.js`  
