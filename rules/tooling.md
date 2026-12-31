---
trigger: model_decision
description: 'Apply when configuring or changing uv, pyproject.toml, uv.lock, Python versions, dependency groups/extras, PyTorch CUDA/GPU installations, Ruff, mypy, pytest/coverage config, pre-commit, secret scanning, dependency audits, or local/CI tooling.'
---

# Python tooling & environment standards (`tooling.md`)

**Scope:** `uv`, lockfiles, dependency bounds, PyTorch CUDA routing, Ruff, `mypy`, `pytest`/coverage config, `pre-commit`, and CI parity.
**Templates:** Copy full `[tool.ruff]`, `[tool.mypy]`, `[tool.pytest.ini_options]`, `[tool.coverage]`, and optional `[tool.importlinter]`/`[tool.bandit]` blocks from `skills/new-python-project/resources/pyproject-tools.toml` instead of duplicating them here.
**Boundaries:** Test design/fakes live in `testing.md`; Docker/CI live in `deployment.md`; secrets/model weights live in `security.md`; Git workflow lives in `git.md`.

## Non-negotiables
- Never loosen tool configs, disable rule groups globally, add blanket `# noqa` / `# type: ignore`, introduce `Any` to silence type checks, or add `skip` / `xfail` to make a check pass. Any justified suppression uses the narrowest rule code plus a reason comment and is noted in the final response.
- Never commit `.venv/`, caches (`__pycache__/`, `.mypy_cache/`, `.pytest_cache/`, `.ruff_cache/`), `.coverage`, or `.env`. Always commit `uv.lock` and `.python-version`; never maintain a hand-edited `requirements.txt` alongside `uv.lock`.
- Treat existing repo conventions and applied migrations (`alembic/versions/`) as authoritative—never auto-format or rewrite applied migration files.
- Ask before adding dependencies, changing `requires-python`, editing CI/`pre-commit` workflows, or modifying `pyproject.toml` tool gates in an existing repo.

---

## 1. Python version, `uv`, bounds, and lockfile hygiene

- **Python pin:** commit `.python-version` (`uv python pin 3.12`) and match `requires-python`: `">=3.12,<3.13"` for deployed apps/services; `">=3.12"` for reusable libraries (with CI minor matrix).
- **Layout & groups:** use `src/` layout. Runtime deps stay minimal in `[project.dependencies]`; dev tools go in PEP 735 `[dependency-groups].dev` (`uv add --dev ...`); heavy/optional stacks (`gpu`, `otel`, vendor SDKs) go in `[project.optional-dependencies]`. For `uv init --app`, set `pythonpath = ["src"]` in pytest, `src = ["src", "tests"]` in Ruff, and `files = ["src", "tests"]` in mypy (omit `pythonpath` when installed editable).
- **Reproducible commands:**
  - Local sync: `uv sync --locked`
  - Prod/container build: `uv sync --locked --no-dev` (add `--no-editable` for packaged builds, `--no-default-groups` on lean CPU images)
  - CI lock drift check: `uv lock --check`
  - Export (only when an external consumer requires it): `uv export --frozen --no-dev --no-emit-project --format requirements.txt -o requirements.txt` (includes hashes unless `--no-hashes` is passed)
- **Execute tools via `uv run`** so local, `pre-commit`, and CI share locked versions.

### Dependency bounds (apps vs. libraries)
- **Lower bounds (`>=X.Y.Z`) everywhere** on direct dependencies (including security floors such as `pydantic-settings>=2.16.4`). Deployments rely on `uv.lock` + `uv sync --locked`; `pyproject.toml` bounds govern upgrades.
- **Deployed apps/services:** add selective next-major upper bounds (`>=X.Y,<(X+1).0`) on critical runtime, framework, ORM, serialization, and C/CUDA-ABI-coupled packages (`fastapi`, `pydantic`, `sqlalchemy`, `alembic`, `torch`, `torchvision`, `torchaudio`, `transformers`, `numpy`), plus `requires-python = ">=3.12,<3.13"`. Avoid blanket upper bounds on trivial packages to limit upgrade churn and delayed security fixes.
- **Reusable libraries:** lower bounds only; add upper bounds strictly for proven incompatibilities with `# reason:`. Keep `torch`/`torchvision`/`torchaudio` aligned on compatible major/minor ranges (shared C++/CUDA ABIs).

### Efficient `uv.lock` & supply-chain hygiene
- Never hand-edit `uv.lock` (`git.md`). Prefer surgical `uv lock --upgrade-package <pkg>` or `--upgrade-group <grp>` over full `uv lock -U`.
- Use `--locked` in CI/deploys so drift fails immediately; reserve `--frozen` for pre-verified offline stages. Pass `--no-build` where pure wheels are expected (avoids slow/risky sdist builds).
- Set `[tool.uv] environments` to restrict lock resolution to actual deploy platforms (faster solver, smaller lockfile); use `required-environments` only for platforms that must resolve wheel-only packages without sdists (such as PyTorch).
- On high-assurance repos, enable `exclude-newer` (absolute RFC 3339 timestamp or rolling window like `"1 week"` / `"P7D"`) in `[tool.uv]`, bypassing cooldown *only* for one urgent security patch via `--exclude-newer-package <pkg>=<date>`.
- **SBOM & vulnerability audit** (on every dependency/`uv.lock` change):
  1. `uv audit --locked` *(verified on `uv 0.13.7`: supports `--output-format sarif|json|text`, `--no-dev`, `--no-extra`, `--only-group`; check `uv audit --help` on other versions)*.
  2. Fallback if `uv audit` is unavailable: `uv export --frozen --no-emit-project -o /tmp/audit-req.txt && uvx pip-audit -r /tmp/audit-req.txt && rm -f /tmp/audit-req.txt` (add `--no-dev` for runtime-only audits).
  3. Python SBOM (no extra tools): `uv export --frozen --no-dev --format cyclonedx1.5 -o sbom.cdx.json` *(verified on `uv 0.13.7`; pair with container scanner for OS layers)*.

---

## 2. PyTorch CUDA / GPU dependencies

Never run a bare `uv add torch`—default PyPI wheels can install CPU-only builds or mismatch host drivers.

1. **Verify host driver first:** check `nvidia-smi` (max CUDA version) and cross-check compatible wheel URLs on `pytorch.org`; never guess `cuXXX`.
2. **Scope index with `explicit = true`** (dependency-confusion defense) and route `torch`, `torchvision`, and `torchaudio` through the same index so ABIs match.
3. **Host vs. wheel runtime:** containers require NVIDIA Container Toolkit (`--gpus`). Model loading safety (`safetensors`, `weights_only=True`) lives in `security.md`.
4. **Isolate heavy ML deps:** keep `torch`/`torchvision`/`torchaudio`/`transformers` strictly in `[project.optional-dependencies]` (`cuda`/`cpu`), never default `[project.dependencies]`. Lean CPU services sync with `--no-default-groups`; GPU workers use layered/base images (`deployment.md`) and keep `import torch` lazy outside GPU entrypoints so CLI/health/migration startup stays fast.

```toml
# Single-target GPU (replace `cuXXX` after checking nvidia-smi + pytorch.org)
[[tool.uv.index]]
name = "pytorch-cuXXX"
url = "https://download.pytorch.org/whl/cuXXX"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cuXXX", marker = "sys_platform == 'linux' or sys_platform == 'win32'" }]
torchvision = [{ index = "pytorch-cuXXX", marker = "sys_platform == 'linux' or sys_platform == 'win32'" }]
```

For **dual-target (CPU CI + GPU prod)**, declare mutually exclusive extras (`cpu` / `cuda`) with `[tool.uv] conflicts = [[{ extra = "cpu" }, { extra = "cuda" }]]`, add an explicit `pytorch-cpu` index, map each extra in `[tool.uv.sources]`, and install with `uv sync --locked --extra cuda` or `--extra cpu`.

**Post-install check:**
```bash
uv run python -c "import torch; print(torch.__version__, 'cuda:', torch.version.cuda, 'avail:', torch.cuda.is_available())"
```

---

## 3. Ruff, `mypy`, and `pytest`/coverage (summary — full TOML in `pyproject-tools.toml`)

- **Ruff (single linter + formatter):** `target-version = "py312"`, `line-length = 100`, `line-ending = "lf"`, `extend-exclude` including `alembic/versions`. Select rule families explicitly (never `select = ["ALL"]`), keep `S` enabled, set `ignore = []` (do not enable formatter-conflicting `COM812`/`ISC001`), scope test relaxations (`S101`, `ARG`, `S105`, `S106`) to `tests/**` only, and set `[tool.ruff.lint.isort] known-first-party = ["package_name"]`. Enable `D` (Google style) on greenfield repos; avoid enabling `TC` blindly on FastAPI/Pydantic/SQLAlchemy models evaluated at runtime.
- **`mypy` (strict):** `python_version = "3.12"`, `strict = true`, `files = ["src", "tests"]`, `mypy_path = ["src"]`, `explicit_package_bases = true`, `warn_redundant_casts`, `warn_unused_ignores`, `warn_unused_configs`, `warn_unreachable`, `disallow_any_unimported = true`, `show_error_codes = true`, and `enable_error_code = ["ignore-without-code", "redundant-expr", "truthy-bool", "possibly-undefined"]`. Never set `ignore_missing_imports = true` globally—scope to named untyped modules in `[[tool.mypy.overrides]]`. Add `"pydantic.mypy"` only when Pydantic is installed.
- **`pytest` & coverage:** `testpaths = ["tests"]`, `addopts = ["-ra", "--strict-markers", "--strict-config"]`, `filterwarnings = ["error"]` (narrow targeted ignores with `# reason: upstream #...`), and registered markers matching `testing.md` (`unit`, `integration`, `contract`, `e2e`, `eval`, `load`, `gpu`). Add `asyncio_mode = "auto"` and `asyncio_default_fixture_loop_scope = "function"` **only** when `pytest-asyncio` is installed (`--strict-config` rejects unknown options). Enable `branch = true` on `src` (target baseline `fail_under = 80` on mature repos).
  - Fast loop: `uv run pytest -q -m "not e2e and not eval and not load and not gpu"`
  - Coverage: `uv run pytest --cov --cov-report=term-missing`

---

## 4. `pre-commit`

- Pin external hook repos to full **40-character commit SHAs** (never mutable tags/branches); verify real SHAs before committing.
- Run `ruff`/`mypy` via `language: system` calling `uv run --no-sync` (uses locked versions and sees project plugins; avoid isolated `mirrors-mypy`). Keep `pass_filenames: false` on `mypy`. Keep `pytest` and `uv audit` in `pre-push` or CI.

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

Enable with `uv run pre-commit install`; validate initially via `uv run pre-commit run --all-files`.

---

## 5. Quality gate & CI parity (`AGENTS.md`)

Report one status line per check in the final response (stating which check could not run and why if skipped):

| Step | Local (agent / dev) | CI (non-mutating, fail-fast) |
| --- | --- | --- |
| Lockfile | `uv sync --locked` | `uv lock --check && uv sync --locked` |
| Lint + security (`S`) | `uv run ruff check --fix` *(add `--select S` if absent)* | `uv run ruff check` |
| Format | `uv run ruff format` | `uv run ruff format --check` |
| Types | `uv run mypy` *(or `uv run mypy src tests`)* | `uv run mypy` |
| Tests | `uv run pytest` | `uv run pytest --cov --cov-report=term-missing` |
| Dep audit *(on lock changes)* | `uv audit --locked` *(or `pip-audit` fallback)* | `uv audit --locked` |

## 6. Anti-patterns to avoid
- Mixing `pip`/`conda`/`poetry` into a `uv`-managed `.venv`.
- `ruff` `select = ["ALL"]`, blanket `ignore = ["S", "E501"]`, or reformatting applied Alembic migrations.
- `mirrors-mypy` in `pre-commit`, or leaving `asyncio_mode` configured without `pytest-asyncio`.
- Guessing CUDA wheel tags (`cuXXX`) or commit SHAs (`<40-char-commit-sha>`), or putting `torch` in default runtime `dependencies` without an explicit index.
