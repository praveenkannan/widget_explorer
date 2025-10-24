# SMPO Workflow Widget Explorer

A compact, product-style toolkit for **exploring Jupyter notebooks as workflows**. It’s designed for data scientists who want to see a notebook **cell-by-cell** as *widgets* with inputs/outputs and metadata — and to switch any cell into **code view** instantly.

This package includes:
- **`mini_pipeline_iris_loop_branch.ipynb`** — a small, realistic notebook that:
  - loads a public dataset (Iris),
  - performs simple transforms,
  - supports **branching** (`MODE="train"` vs `MODE="transform"`),
  - implements a **retry loop** in training to meet a target metric,
  - persists artifacts (model, metrics).
- **`notebook_interview_ui_toggle.html`** — the **SMPO Workflow Widget Explorer**: an interactive HTML that renders the notebook *as a stack of workflow widgets.* Each cell toggles between **Properties** and **Code** without needing Jupyter.
- **`README.md`** — this file, with setup and product notes.

> **Why “SMPO”?** It’s shorthand for “Simple, Metadata-Driven, Pipeline-Oriented.” The Explorer treats each cell as a widget with a small contract: *what it reads, what it writes, and what it’s for.*

---

## 1) Quick Start

### Option A — Open the Explorer
1. Open **`notebook_interview_ui_toggle.html`** in your browser (no server required).
2. Use search and filters (by tag or control: `loop`, `branch`) to focus the view.
3. Click the **toggle** on any cell to switch between **Properties** and **Code**.

### Option B — Run the notebook
1. Open **`mini_pipeline_iris_loop_branch.ipynb`** in Jupyter or VS Code.
2. Set `MODE = "train"` (default) or `"transform"` in the **Config** cell.
3. Run all cells. In train mode, the retry loop will attempt several hyperparameter/seed variants to hit `TARGET_ACCURACY` and save the best model + metrics under `artifacts/`.

---

## 2) What the Python “engine” does (explained like a product)

Think of the Explorer as a *read-only runtime* that understands your notebook’s structure:

1. **Parse the `.ipynb`** (nbformat v4).
2. **Infer Inputs/Outputs per cell** via lightweight AST analysis of code:
   - **Inputs**: variables *read* in the cell (`ast.Load`).
   - **Outputs**: variables *written* in the cell (`ast.Store`), plus import aliases and function/class names.
   - Ignores Python builtins and avoids unsafe eval. Pure static scan.
3. **Read cell metadata**:
   - `metadata.tags` label role (e.g., `setup`, `data`, `transform`, `split`, `function`, `train`, `evaluate`, `persist`, `inference`).
   - Heuristic **control hints** from code and tags (detects `loop`, `branch`).
4. **Render as widgets** in HTML:
   - **Properties view**: tags, control hints, **Inputs**/**Outputs**.
   - **Code view**: full source for that cell.
   - Global controls: text search; filters by tag/control; show/hide by `cell_type`.
   - **No Python kernel required** — it’s static HTML + JS.

> In short: the Python layer turns notebooks into a **structured graph of cell widgets**; the HTML layer gives you an **interactive, explainable UI** for that graph.

---

## 3) What’s in the notebook (for reference)

- **Public data**: Iris dataset via `sklearn.datasets.load_iris`.
- **Transforms**: feature ratios and scaling (switchable strategy in a helper).
- **Branching**: `MODE` controls *transform-only* vs *training* path.
- **Looping**: retry loop over `C` and `random_state` to reach `TARGET_ACCURACY` (early exits on success).
- **Persistence**: writes artifacts (model `.joblib`, `metrics.json`) with timestamps.
- **Tags** sprinkled in `metadata` to make the Explorer more expressive.

---

## 4) Limitations (honest notes)

- **Static inference**: the I/O detection is best-effort. Attribute flows (`obj.attr`) or dynamic names aren’t tracked.
- **No execution state**: the Explorer doesn’t run your code; it reads the notebook file.
- **Cross-language** cells (`%%bash`, `%%sql`) show as code but won’t get precise I/O inference unless extended.

If you want exact I/O, add an explicit block in the cell’s metadata (future extension):
```json
"metadata": {
  "io": { "inputs": ["df"], "outputs": ["X","y","model"] }
}
```

---

## 5) Customize / Extend

- **Add more tags** to cells; they’ll show up as badges and are filterable.
- **Group by phases**: extend the HTML to add collapsible sections for tags like `setup`, `transform`, `train`.
- **Mermaid export**: convert the inferred graph to a `.md` with Mermaid for docs.
- **Theming & shortcuts**: simple CSS and JS; add `j/k` nav, `c` toggle, `f` focus search.
- **Security**: keep the Explorer self-contained and read-only for sharing in reviews.

---

## 6) Folder layout

```
smpo_workflow_widget_explorer/
├─ README.md
├─ mini_pipeline_iris_loop_branch.ipynb
└─ notebook_interview_ui_toggle.html
```

Drop this folder into a repo, or zip it and share with your team.

---

## 7) Credits

- Built with `nbformat` (notebook parsing) and a small static analyzer for I/O inference.
- The Iris pipeline uses scikit-learn (LogReg) for a minimal, reproducible example.
