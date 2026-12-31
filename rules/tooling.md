---
trigger: model_decision
description: 'Apply when configuring or changing uv, pyproject.toml, uv.lock, Python versions, dependency groups/extras, PyTorch CUDA/GPU installations, Ruff, mypy, pytest/coverage config, pre-commit, secret scanning, dependency audits, or local/CI tooling.'
---

# Python Tooling & Environment Standards (`tooling.md`)

**Scope:** `uv` dependency/lockfile management, PyTorch CUDA/GPU wheel routing, `ruff`, `mypy`, `pytest`/coverage config, `pre-commit`, and CI check parity.
**Boundary:** Test design/fixtures/mocking live in `testing.md`; Dockerfiles/CI workflows live in `deployment.md`; secrets, SSRF, and model-weight loading live in `security.md`.

## Non-negotiables
- Never loosen tool configs, disable rule groups globally, add blanket `# noqa` / `# type: ignore`, introduce `Any` to silence type checks, or add `skip` / `xfail` just to make a check pass. Any justified suppression uses the narrowest rule code plus a reason comment and is called out in the final response.
- Never commit `.venv/`, `__pycache__/`, `.mypy_cache/`, `.pytest_cache/`, `.ruff_cache/`, `.coverage`, or `.env`.
- Always commit `uv.lock`. Never maintain a hand-edited `requirements.txt` alongside it; export only when an external consumer requires it.
- Always treat existing repo conventions and applied database migrations as authoritative: never auto-format or rewrite already-applied migration files (`alembic/versions/`).
- Ask before adding dependencies, changing `requires-python`, editing CI/pre-commit workflows, or modifying `pyproject.toml` tool gates in an existing repo.

---

## 1. Python version, layout, and `uv`

- Pin a single minor Python line per project in `.python-version` (`uv python pin 3.12`) and constrain `requires-python` to match:
  - Deployed apps/services: `requires-python = ">=3.12,<3.13"` (prevents untested minor-version jumps).
  - Reusable libraries: `requires-python = ">=3.12"` (with CI matrix testing supported minors).
- Use `src/` layout so tests never accidentally import unbuilt root directories. Put dev tools in PEP 735 `[dependency-groups].dev` (`uv add --dev ...`), never in runtime `dependencies`.
- Distinguish apps vs. packages explicitly:
  - **Installable package / library:** declare `[build-system]` and install editable so imports match production.
  - **App / service (`uv init --app`):** set `pythonpath = ["src"]` in pytest, `src = ["src", "tests"]` in Ruff, and `files = ["src", "tests"]` in mypy (or package it cleanly if Alembic/workers invoke modules across entrypoints).
- Reproduce environments strictly:
  - **Local sync:** `uv sync --locked`
  - **Production / container build:** `uv sync --locked --no-dev` (plus `--no-editable` for packaged builds)
  - **CI lockfile check:** `uv lock --check` (fails if `pyproject.toml` drifted from `uv.lock` without rewriting it)
  - **Dependency exports (when required):** `uv export --frozen --no-dev --no-emit-project --format requirements-txt -o requirements.txt` (includes hashes by default unless disabled)
- Keep tool versions consistent across local, pre-commit, and CI by executing via `uv run` rather than global installs or mismatched hook mirrors.

### Baseline `[project]` & `[dependency-groups]`
```toml
[project]
name = "service-name"
version = "0.1.0"
requires-python = ">=3.12,<3.13"
dependencies = []

[dependency-groups]
dev = [
  "mypy",
  "pre-commit",
  "pytest",
  "pytest-asyncio", # Omit if the project has no async tests
  "pytest-cov",
  "ruff",
]
```

### Supply-chain hygiene
- Keep dependency additions minimal and pin compatible lower/upper bounds for critical runtime/ABI packages only where breakage is documented; let `uv.lock` pin exact transitive versions and hashes.
- Run vulnerability audits whenever dependencies or `uv.lock` change:
  1. `uv audit --locked` *(verify flags via `uv audit --help` on the installed `uv` version)*
  2. Fallback if `uv audit` is unavailable in the installed `uv`:
     ```bash
     uv export --frozen --no-dev --no-emit-project -o /tmp/audit-req.txt \
       && uvx pip-audit -r /tmp/audit-req.txt \
       && rm -f /tmp/audit-req.txt
     ```
- On high-assurance repos, consider setting `exclude-newer` in `[tool.uv]` to cool down newly published releases against account-takeover pushes (verify exact config syntax for the installed `uv --version` before enabling).

---

## 2. PyTorch CUDA / GPU dependencies

Never run a bare `uv add torch` without configuring wheel index routing—default PyPI wheels vary by platform (for example, Windows CPU-only vs. bundled Linux CUDA versions) and can silently install a CPU build or mismatch the host driver.

### Rules
1. **Verify target driver first — never guess a CUDA tag from memory.** Inspect `nvidia-smi` (max CUDA version reported by the driver) on the target host/container and cross-check the current compatible wheel index URL on `pytorch.org`.
2. **Always mark PyTorch indexes `explicit = true`.** This prevents `uv` from resolving unrelated packages against PyTorch's wheel index (dependency-confusion protection).
3. **Route `torch`, `torchvision`, and `torchaudio` through the same index** so ABI versions match.
4. **Separate host driver vs. wheel runtime:** containers require the NVIDIA Container Toolkit (`--gpus`) on the host; wheels do not install kernel drivers.
5. **Check model loading separately:** weight deserialization safety (`weights_only=True`, `safetensors`) is governed by `security.md`.

### Single-target GPU app pattern (replace `cuXXX` after checking `nvidia-smi` + `pytorch.org`)
```toml
[[tool.uv.index]]
name = "pytorch-cuXXX"
url = "https://download.pytorch.org/whl/cuXXX"
explicit = true

[tool.uv.sources]
torch = [
  { index = "pytorch-cuXXX", marker = "sys_platform == 'linux' or sys_platform == 'win32'" },
]
torchvision = [
  { index = "pytorch-cuXXX", marker = "sys_platform == 'linux' or sys_platform == 'win32'" },
]
```

### Dual-target pattern (CPU-only CI runners + GPU production hosts)
Use mutually exclusive extras (`cpu` / `cuda`) so CI stays small and fast while GPU environments resolve CUDA wheels deterministically *(verify syntax against `uv --version` and Astral's PyTorch guide if using an older `uv`)*:
```toml
[project.optional-dependencies]
cpu = ["torch>=2.0"]
cuda = ["torch>=2.0"]

[tool.uv]
conflicts = [[{ extra = "cpu" }, { extra = "cuda" }]]

[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[[tool.uv.index]]
name = "pytorch-cuXXX"
url = "https://download.pytorch.org/whl/cuXXX"
explicit = true

[tool.uv.sources]
torch = [
  { index = "pytorch-cpu", extra = "cpu" },
  { index = "pytorch-cuXXX", extra = "cuda" },
]
```
Install explicitly with `uv sync --locked --extra cuda` (GPU) or `uv sync --locked --extra cpu` (CPU CI).

### Post-install GPU verification (always run after installing or bumping PyTorch)
```bash
uv run python -c "import torch; print('torch:', torch.__version__, 'cuda:', torch.version.cuda, 'available:', torch.cuda.is_available())"
```
If `torch.cuda.is_available()` is `False` on a GPU host, check driver version vs. `torch.version.cuda`, container `--gpus` flags, and whether a CPU wheel was pulled before changing code.

---

## 3. Ruff (lint + format)

- Select rule families **explicitly** instead of `select = ["ALL"]` so Ruff upgrades do not unexpectedly break CI with unrelated rules.
- Keep `ruff format` as the single formatter (do not add Black, isort, or Flake8 alongside Ruff). Do not enable formatter-conflicting lint rules (such as `COM812` or `ISC001`).
- Keep `S` (Bandit security checks) enabled in `select` so security checks run automatically during `ruff check`. Never ignore `S` globally; scope test-only exceptions via `per-file-ignores`.
- **Migrations:** keep `alembic/versions` out of auto-formatting. For newly generated migrations, run `ruff check` on the specific new file before applying it; once applied, keep migration history immutable.
- **Optional rule notes:**
  - `D` (`pydocstyle` with `convention = "google"`): enable on greenfield repos to enforce Google-style docstrings; adopt incrementally on legacy repos.
  - `TC` (`flake8-type-checking`): do **not** enable blindly on FastAPI/Pydantic/SQLAlchemy models that evaluate type annotations at runtime.

```toml
[tool.ruff]
target-version = "py312"
line-length = 100
src = ["src", "tests"]
extend-exclude = [".venv", "build", "dist", "node_modules", "alembic/versions"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "lf"
docstring-code-format = true

[tool.ruff.lint]
select = [
  "E",     # pycodestyle errors (includes E501 line length)
  "W",     # pycodestyle warnings
  "F",     # pyflakes
  "I",     # import sorting (isort)
  "N",     # pep8-naming
  "UP",    # pyupgrade
  "B",     # flake8-bugbear
  "C4",    # flake8-comprehensions
  "SIM",   # flake8-simplify
  "PIE",   # flake8-pie
  "RET",   # flake8-return
  "ARG",   # unused arguments
  "DTZ",   # timezone-aware datetime usage
  "PTH",   # prefer pathlib over os.path
  "ASYNC", # blocking calls inside async functions
  "S",     # security checks (flake8-bandit)
  "T20",   # forbid stray print(); use structured logging
  "LOG",   # logging misuse
  "G",     # logging format strings
  "PT",    # pytest style
  "RUF",   # Ruff-specific rules
]
ignore = []

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = [
  "S101", # assert is standard in pytest
  "ARG",  # fixtures/stubs often leave args unused
]
"scripts/**/*.py" = [
  "T20", # intentional CLI stdout
]

[tool.ruff.lint.isort]
known-first-party = ["package_name"]
```

---

## 4. `mypy` (static typing)

- Set `files = ["src", "tests"]` in `pyproject.toml` so plain `uv run mypy` checks both runtime code and tests consistently across local runs, hooks, and CI.
- Enable `strict = true` and `ignore-without-code` so bare `# type: ignore` comments fail immediately.
- Never set `ignore_missing_imports = true` globally; scope it to named untyped dependencies inside `[[tool.mypy.overrides]]`.
- Add `"pydantic.mypy"` to `plugins` **only** when Pydantic is installed; add `"sqlalchemy.ext.mypy.plugin"` only if the repo relies on legacy ORM patterns (SQLAlchemy 2.x typed `Mapped[...]` generally works cleanly without a plugin).
- On legacy repos, tighten incrementally per module via `[[tool.mypy.overrides]]` rather than turning `strict = false` globally.

```toml
[tool.mypy]
python_version = "3.12"
files = ["src", "tests"]
mypy_path = ["src"]
strict = true
explicit_package_bases = true
warn_unreachable = true
warn_redundant_casts = true
warn_unused_ignores = true
warn_unused_configs = true
disallow_any_unimported = true
show_error_codes = true
enable_error_code = ["ignore-without-code", "redundant-expr", "truthy-bool"]
plugins = [] # Add "pydantic.mypy" only when Pydantic is a dependency

# Optional — include only when "pydantic.mypy" is enabled:
# [tool.pydantic-mypy]
# init_forbid_extra = true
# init_typed = true
# warn_required_dynamic_aliases = true

[[tool.mypy.overrides]]
module = ["some_untyped_library.*"]
ignore_missing_imports = true
```

---

## 5. `pytest` & coverage

- Use `--strict-markers` and `--strict-config` to catch misspelled markers and stale config keys immediately.
- Include `asyncio_mode` and `asyncio_default_fixture_loop_scope` **only** when `pytest-asyncio` is installed; otherwise `--strict-config` will reject them as unknown options.
- Treat warnings as errors (`"error"`). Silence noisy third-party deprecations only with targeted entries specifying message regex, warning class, originating module, and an inline reason/issue link.
- Keep unit tests fast and isolated (no live network, paid LLM APIs, or shared local DBs); mark heavier suites (`integration`, `contract`, `e2e`, `eval`, `load`, `gpu` per `testing.md`) so edit-loop checks stay rapid.
- Enable branch coverage (`branch = true`) and adjust `fail_under` to fit repository maturity (baseline `80%`; raise for core domain/security paths rather than chasing `100%` on boilerplate).

```toml
[tool.pytest.ini_options]
minversion = "8.0"
testpaths = ["tests"]
pythonpath = ["src"] # Omit if the package is installed editable in .venv
asyncio_mode = "auto" # Requires pytest-asyncio
asyncio_default_fixture_loop_scope = "function" # Requires pytest-asyncio
addopts = [
  "--strict-markers",
  "--strict-config",
  "-ra",
]
filterwarnings = [
  "error",
  # "ignore:<msg>:DeprecationWarning:<third_party_pkg>", # Reason: upstream #123
]
markers = [
  "unit: pure logic with zero external network, DB, GPU, or shared state",
  "integration: tests requiring DB, Redis, filesystem, or external adapters",
  "contract: schema, fake-parity, and import-boundary tests",
  "e2e: full request or workflow paths against an assembled app",
  "eval: offline GenAI/LLM golden evaluation datasets",
  "load: latency, throughput, and concurrency benchmarks",
  "gpu: tests requiring a CUDA-capable GPU",
]

[tool.coverage.run]
branch = true
source = ["src"]
omit = ["*/migrations/*", "*/__init__.py"]

[tool.coverage.report]
show_missing = true
skip_covered = true
fail_under = 80
```

Targeted test runs during iteration:
- Fast loop: `uv run pytest -q -m "not e2e and not eval and not load and not gpu"`
- Coverage check (CI / pre-release): `uv run pytest --cov --cov-report=term-missing`

---

## 6. `pre-commit`

- Pin every external hook repo to a **full 40-character commit SHA** (never a mutable branch or floating tag) to prevent supply-chain tampering. Look up real release SHAs before writing `.pre-commit-config.yaml` — never invent or guess SHAs.
- Run `ruff` and `mypy` via `language: system` calling `uv run --no-sync` so hooks use the exact versions locked in `uv.lock` and see project dependencies/plugins (isolated `mirrors-mypy` environments routinely miss project plugins and installed deps).
- Keep `pass_filenames: false` on `mypy` so signature changes catch broken callers outside the staged file list.
- Keep commits fast: put `pytest` and `uv audit --locked` in `pre-push` or CI rather than `pre-commit`.
- For check-only hooks (no auto-edits during commit), drop `--fix` and add `--check` to `ruff format`.

```yaml
default_install_hook_types: [pre-commit]
fail_fast: false

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: <40-char-commit-sha> # Verify release SHA before committing
    hooks:
      - id: check-merge-conflict
      - id: check-added-large-files
        args: ["--maxkb=500"]
      - id: check-toml
      - id: check-yaml
      - id: check-json
      - id: detect-private-key
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: debug-statements

  - repo: https://github.com/gitleaks/gitleaks
    rev: <40-char-commit-sha> # Verify release SHA before committing
    hooks:
      - id: gitleaks

  - repo: local
    hooks:
      - id: ruff-check
        name: ruff check
        entry: uv run --no-sync ruff check --fix
        language: system
        types_or: [python, pyi]
        exclude: ^alembic/versions/

      - id: ruff-format
        name: ruff format
        entry: uv run --no-sync ruff format
        language: system
        types_or: [python, pyi]
        exclude: ^alembic/versions/

      - id: mypy
        name: mypy (strict)
        entry: uv run --no-sync mypy
        language: system
        types_or: [python, pyi]
        pass_filenames: false
```

Enable once per clone with `uv run pre-commit install`. Run against the entire repo during initial setup with `uv run pre-commit run --all-files`.

---

## 7. Quality gate & CI parity commands

Matches the global `AGENTS.md` quality gate (CI swaps `--fix` / format write for non-mutating check flags). Report one status line per check in the final response, explicitly stating which check could not run and why if any step is skipped:

| Step | Local (agent / dev) | CI (non-mutating, fail-fast) |
| --- | --- | --- |
| Lockfile | `uv sync --locked` | `uv lock --check && uv sync --locked` |
| Lint + security (`S`) | `uv run ruff check --fix` *(run `--select S` explicitly if `S` is absent from `pyproject.toml`)* | `uv run ruff check` |
| Format | `uv run ruff format` | `uv run ruff format --check` |
| Types | `uv run mypy` *(or `uv run mypy src tests` if no mypy paths are set)* | `uv run mypy` |
| Tests | `uv run pytest` | `uv run pytest --cov --cov-report=term-missing` |
| Dep audit *(on lock changes)* | `uv audit --locked` *(or `pip-audit` fallback)* | `uv audit --locked` |

---

## 8. Common anti-patterns to avoid
- Mixing `pip install`, `conda`, or `poetry` into a `uv`-managed `.venv`.
- Adding `ruff` `select = ["ALL"]` or blanket `ignore = ["S", "E501"]`.
- Running `mirrors-mypy` in pre-commit without project dependencies/plugins.
- Leaving `asyncio_mode` in `pyproject.toml` when `pytest-asyncio` is not installed (breaks `--strict-config`).
- Guessing CUDA wheel tags (`cuXXX`) or pre-commit SHAs instead of reading `nvidia-smi` / official sources.
- Reformatting already-applied Alembic migrations during unrelated PRs.
- Putting `torch` in runtime `dependencies` without an explicit index when targeting GPU hosts.
