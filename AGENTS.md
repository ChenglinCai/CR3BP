# AGENTS.md

## Cursor Cloud specific instructions

This repository (**CR3BP**) is a self-contained Python/Jupyter research project: a set of Jupyter notebooks that simulate the Circular Restricted Three-Body Problem near Lagrange points. There is no web app, backend, API, database, or long-running service — the "application" is the notebooks themselves, run in Jupyter.

### Dependencies / stack
- Python 3 with `numpy`, `scipy` (`scipy.integrate.odeint`), and `matplotlib`, plus `jupyterlab`/`notebook`/`nbconvert`. Standard-library `math` and `copy` are also used.
- There is no dependency manifest (no `requirements.txt`/`pyproject.toml`), no lint config, and no automated test suite. "Testing" a change means executing the relevant notebook(s) and checking the outputs/plots.

### Running (non-obvious notes)
- The Jupyter CLI is installed into `~/.local/bin`, which is not always on `PATH`. If `jupyter` is "command not found", run `export PATH="$HOME/.local/bin:$PATH"` first (or invoke via `python3 -m jupyterlab` / `python3 -m nbconvert`).
- Interactive server: `jupyter lab --no-browser --ip=0.0.0.0 --port=8888 --ServerApp.token="" --ServerApp.password=""` (serves on port 8888).
- Headless end-to-end execution (best for verifying a notebook runs without the UI):
  `jupyter nbconvert --to notebook --execute --output /tmp/out.ipynb "<Notebook Name>.ipynb"`.

### Gotchas
- Two notebooks are intentionally empty (0 bytes) and will not produce anything: `Escape Time vs. Initial Disturbance.ipynb` and `Static Frame Simulation + Conservation Error Analysis 【No Modification】.ipynb`. Use the other four notebooks for verification.
- Several notebook filenames contain spaces and full-width CJK brackets (`【】`); quote paths carefully in shell commands.
