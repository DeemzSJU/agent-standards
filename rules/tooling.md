---
trigger: model_decision
description: 'Apply when configuring or changing uv, pyproject.toml, uv.lock, Python versions, dependency groups/extras, PyTorch CUDA/GPU installations, Ruff, mypy, pre-commit, secret scanning, dependency audits, import-linter, task runners (Makefile/justfile), or local/CI tooling.'
---

# Tooling, dependencies, and static quality gates

## `uv` and project layout
- Standardize on `uv` for Python version management (`.python-version`), virtual environments (`.venv`), lockfiles (`uv.lock`), dependency resolution, and command execution (`uv run`, `uv sync --locked`). Never mix raw `pip install`, `poetry`, or `conda` into a `uv`-managed repo unless existing project conventions require it (`AGENTS.md`).
- Keep virtual environments project-local (`.venv`); never mutate system/OS-managed Python installations.
- Set `requires-python = ">=3.12"` (matching `python-core.md`) and commit both `.python-version` and `uv.lock` to version control.
- Prefer a packaged `src/` layout (`uv init --app`) for applications and libraries. Use `[tool.uv] package = false` (or `--no-package`) only for non-packaged standalone scripts or services where wheel installation is unnecessary.
- Use `uv add` / `uv remove` so `pyproject.toml` and `uv.lock` stay synchronized; run `uv sync --locked` in CI and container builds (`deployment.md`).
- Separate dependencies cleanly:
  - Keep `[project.dependencies]` minimal (runtime only, async-native for FastAPI per `fastapi.md`) so production images built with `UV_NO_DEV=1` stay small and fast.
  - Put linters, type checkers, test frameworks, and stubs in PEP 735 `[dependency-groups]` (for example `dev`, `lint`, `test`, `eval`).
  - Put heavy or optional runtime stacks (such as `gpu`, `ml`, or vendor telemetry extras) in `[project.optional-dependencies]` so CPU-only API images and unit-test runners avoid downloading unnecessary artifacts.
- Ask before adding or upgrading dependencies (`AGENTS.md`), verify package names, publishers, and maintenance against typosquatting/slopsquatting (`security.md`), and prune unused packages periodically (for example with `deptry`) to minimize image size, solver time, and attack surface.

## PyTorch and GPU (CUDA) dependencies
- Whenever installing PyTorch (`torch`, `torchvision`, `torchaudio`), **always install the NVIDIA CUDA (GPU) build**—never run a bare `uv add torch` without explicit CUDA index routing in `pyproject.toml`, because default PyPI resolution can pull CPU-only or mismatched runtime wheels depending on platform.
- Before configuring the index:
  1. Check host driver CUDA compatibility (`nvidia-smi`).
  2. Verify the highest compatible CUDA wheel tag (`<cuXXX>`) against the official PyTorch installation selector/docs—never guess a wheel tag from memory.
- Pin the PyTorch CUDA index with `explicit = true` (preventing dependency confusion per `security.md`) and scope `[tool.uv.sources]` with platform markers so non-CUDA platforms fail intentionally or route cleanly rather than silently breaking lockfiles:

```toml
[[tool.uv.index]]
name = "pytorch-cuda"
url = "[https://download.pytorch.org/whl/](https://download.pytorch.org/whl/)<cuXXX>"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cuda", marker = "sys_platform == 'linux' or sys_platform == 'win32'" }]
torchvision = [{ index = "pytorch-cuda", marker = "sys_platform == 'linux' or sys_platform == 'win32'" }]