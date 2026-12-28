---
name: new-python-project
description: 'Scaffold a new production-grade Python 3.12+ repository from scratch using uv, src/ layout, strict typing, Ruff, mypy, pytest, security checks, plain-language docstrings/comments, and optional modular-monolith layers (FastAPI async, PostgreSQL/SQLAlchemy, Redis, LLM/agents, PyTorch CUDA, Docker, CI). Do NOT use when editing or refactoring an existing project that already has pyproject.toml.'
---

# New Python project scaffold

Scaffolding orchestrator for `~/agent-standards/`. Keep generated repos minimal for their stated purpose—never add databases, queues, Docker, or agent frameworks speculatively.

## Step 0 — Safety check and single-batch confirmation
1. **Abort overwrite on existing repos:** Check the target directory first. If `pyproject.toml`, `src/`, or `.git` already exists with code, stop and ask whether the user wants to switch to auditing/migrating the existing project instead of scaffolding.
2. **Confirm scope in one message** (satisfies `AGENTS.md` approval gates for dependencies, CI, and deployment files without multi-turn friction). State inferred defaults clearly and confirm:
   - Project name (distribution + snake_case `package_name`) and target directory.
   - Base archetype: `lib` (reusable package), `cli` (command-line tool), `api` (async FastAPI service), or `worker` (async queue/batch worker).
   - Optional modules: `+db` (async SQLAlchemy 2.0 + Alembic + PostgreSQL), `+redis`, `+llm` (provider port + versioned prompts + eval harness), `+gpu` (PyTorch CUDA), `+otel` (OpenTelemetry OTLP), `+docker` (multi-stage container + Compose), `+ci` (hardened CI workflow).
   - Exact **initial runtime and dev dependency list** to install (verified against official names/publishers, async-only for FastAPI per `fastapi.md`, and flagging any sync-only SDK).
   - Python target (default: `3.12+`).
3. Do not run `uv add`, install `pre-commit`, or generate CI/Docker files until confirmed.

## Step 1 — Load only matching standards and resources
Apply progressive disclosure—read **only** the files matching the approved archetype (never load unrelated rules):
- **Always load:**
  - `~/agent-standards/skills/new-python-project/resources/pyproject-tools.toml`
  - `~/agent-standards/rules/python-core.md`
  - `~/agent-standards/rules/tooling.md`
  - `~/agent-standards/rules/testing.md`
  - `~/agent-standards/rules/security.md`
- **Load conditionally:**
  - `pydantic.md` — whenever external inputs, config settings, or structured outputs exist (`cli`, `api`, `worker`, `+llm`).
  - `architecture.md` — for `api`, `worker`, multi-module apps, or `+db`/`+llm`.
  - `observability.md` — for `api`, `worker`, or `+otel`.
  - `fastapi.md` — for `api`.
  - `database.md` — for `+db`.
  - `llm-agents.md` — for `+llm`.
  - `deployment.md` — for `+docker` or `+ci`.

If `resources/pyproject-tools.toml` is missing or unreadable, note that and apply `tooling.md` directly.

## Step 2 — Initialize repository, `uv`, and dependencies
1. Create the repository root with `uv`:
   - For `api`, `cli`, or `worker`: `uv init --app --python 3.12 <target>` (editable `src/` layout).
   - For `lib`: `uv init --lib --python 3.12 <target>`.
   - Avoid `--bare` unless the user explicitly asks for a single-script repo.
2. Confirm `requires-python = ">=3.12"`, `.python-version`, and `src/<package_name>/` layout exist; keep virtual environments strictly project-local (`.venv`).
3. Merge `resources/pyproject-tools.toml` into `pyproject.toml` (customizing `files`, package name, `import-linter` root module if multi-module, and `pytest` markers for enabled tiers).
4. **Add dependencies cleanly** (only the approved list; check `AGENTS.md` if adding anything unplanned):
   - Keep `[project.dependencies]` minimal (runtime only, async-native for FastAPI; check current patched minimums such as `pydantic-settings>=2.16.4` when used, per `pydantic.md`).
   - Put tooling/test/type-stub packages in PEP 735 `[dependency-groups]` (`dev`, plus `eval` if `+llm`).
   - Put heavy optional stacks (`gpu`, `otel`, vendor extras) in `[project.optional-dependencies]`.
   - **If `+gpu` (PyTorch) is selected:** run `nvidia-smi` first (or confirm target driver CUDA version if building on a CPU-only machine), verify the highest compatible CUDA wheel tag (`<cuXXX>`) against the official PyTorch installation selector/docs, configure `[[tool.uv.index]]` with `explicit = true` plus platform-marked `[tool.uv.sources]` inside `pyproject.toml` (`tooling.md`), and install into the optional `gpu` extra rather than default CPU runtime dependencies.
5. Lock reproducibly via `uv sync --locked` (or `uv lock` + `uv sync --locked` right after dependency additions). Keep `uv.lock` and `.python-version` tracked in git.

## Step 3 — Generate minimal modular layout
Create only the directories and modules required by the approved archetype—no empty placeholder trees or dead stub services:

```text
<project-root>/
├── .env.example                 # Only when env config is used; synthetic values (never real secrets)
├── .gitignore                   # Includes .venv, .env*, caches, dist, coverage, *.part
├── .python-version
├── justfile                     # Thin wrappers over `uv run ...` matching CI (or Makefile)
├── pyproject.toml
├── uv.lock
├── README.md                    # Setup, run, test, audit, and layout guide
├── docs/adr/0001-initial-architecture.md   # Only for api / worker / multi-module apps
├── src/<package_name>/
│   ├── __init__.py              # Clean; __all__ only, zero runtime logic
│   ├── config.py                # BaseSettings + lru_cache(maxsize=1) get_settings() (if configured)
│   ├── exceptions.py            # Single base AppError + domain error base
│   ├── types.py                 # Shared Annotated aliases / Protocols
│   ├── observability.py         # structlog + stdlib ProcessorFormatter (api / worker / +otel)
│   └── <core-or-domain>/        # Pure domain logic + thin adapters / composition root
└── tests/
    ├── conftest.py              # Lean fixtures + override/cache/contextvars teardown
    ├── unit/                    # Mirrors src/<package_name>/
    ├── contract/                # Schema / Protocol fake / import-boundary tests (as applicable)
    └── integration/             # DB / Redis / adapter tests (only when +db / +redis / adapters exist)
```

Archetype-specific additions (apply corresponding rule files—do not duplicate rules inline here):
- **`api`:** Add `main.py` (`create_app()` factory + `lifespan` `AsyncExitStack` + middleware in LIFO order + `max_body_size` / `form_limits` + RFC 9457 error handlers + `/health` & `/ready`), `dependencies.py` (`Annotated` aliases), `schemas.py` (`RequestSchema`/`ResponseSchema`), and one tiny smoke router (or health-only until the first domain feature is requested).
- **`+db`:** Async SQLAlchemy 2.0 `DeclarativeBase` with explicit `MetaData(naming_convention=...)`, `async_sessionmaker(expire_on_commit=False)`, `lazy="raise"` default, async Alembic setup, and migration smoke test (`alembic heads` single-head check).
- **`+llm`:** Add `prompts/` (versioned Jinja2 templates rendered via `SandboxedEnvironment` + `StrictUndefined`), provider `Protocol` port + ACL adapter stub, strict Pydantic output schema base, and `tests/eval/` (marker-isolated from PR unit CI).
- **`.env` placement:** Always place local `.env` at the **project root** (never inside `src/<package_name>/`, where wheel builds can accidentally include it).
- **Comments and plain-language clarity in all scaffolded files:**
  - In every generated Python file (`main.py`, `config.py`, `dependencies.py`, `observability.py`, `exceptions.py`, adapters, and tests), apply `python-core.md` and `AGENTS.md`: write Google-style docstrings explaining **what** each module, class, and function does and **why** it exists in simple, plain words (with `Args`/`Returns`/`Raises` on public or non-trivial functions), and add clear, sufficiently detailed plain-language comments above non-obvious lines or blocks explaining both **what** happens and **why** (skipping self-evident lines).
  - In non-Python starter files (`pyproject.toml`, `Dockerfile`, `.dockerignore`, `justfile`, `.env.example`, `.pre-commit-config.yaml`, CI workflows), add short, plain-language `#` comments above non-obvious settings explaining **what** the setting does and **why** it is there (for example `UV_LINK_MODE=copy`, `exec`-form `CMD`, `explicit = true` index scoping, `LIFO` middleware order, `strict_content_type=True`, or `PYTHONDONTWRITEBYTECODE=1`).
- **`.pre-commit-config.yaml`:** Fast checks only (`ruff-check`, `ruff-format`, basic file hygiene, and secret scanning such as `gitleaks` or `detect-secrets`).
- **`+docker`:** Multi-stage `uv` Dockerfile (`UV_LINK_MODE=copy`, `UV_NO_DEV=1`, `UV_COMPILE_BYTECODE=1`, BuildKit cache mount, dependency-before-source layers, pinned image/binary versions or digests, non-root numeric UID/GID, exec-form `CMD`, `PYTHONUNBUFFERED=1`, `PYTHONDONTWRITEBYTECODE=1`), strict `.dockerignore`, and private-network Compose file if local DB/Redis is needed (keep GPU images separate from CPU API images).
- **`+ci`:** Workflow with full commit-SHA pinned actions, least-privilege `permissions: { contents: read }`, cancel-in-progress concurrency, path filters, fast-fail static checks before integration/Docker builds, and container/SBOM scanning when `+docker` is enabled.

## Step 4 — Verify everything cleanly
Run checks in order (skip only checks for disabled tools/archetypes and report why):
1. `uv run ruff check --fix`
2. `uv run ruff format`
3. `uv run mypy` (fallback: `uv run mypy src tests`)
4. `uv run pytest` (ensure minimal smoke tests exist and pass with zero `skip`/`xfail`—for `api`, wrap with explicit lifespan if using `app.state` alongside `ASGITransport`, testing `/health`, `/ready`, `X-Request-ID`, docs-disabled-in-prod, and `get_settings` override hygiene; for `lib`/`cli`, test one core pure function and `AppError`).
5. Security & supply chain:
   - `uv run ruff check --select S` (if `S` is not already in `pyproject.toml`).
   - `uv audit --locked` (or export to a temp requirements file, run `uvx pip-audit -r <tmp>`, and delete `<tmp>` if `uv audit` is unavailable in the installed `uv` version).
6. Conditional checks:
   - If `import-linter` is configured: `uv run lint-imports`.
   - If `+gpu` on a CUDA-capable host: `uv run python -c "import torch; assert torch.cuda.is_available(), f'CUDA unavailable: {torch.__version__} (cuda={torch.version.cuda})'"`
   - If `+docker` and Docker daemon is available: validate build (and confirm `.env`, `.venv`, and `.git` are excluded).
   - If `+db` with Alembic: confirm single `alembic heads`.
7. Quick clarity & hygiene pass: confirm generated functions and non-obvious Python/config blocks carry plain-language **what/why** docstrings or comments, and check `git status` to verify `.env`, secrets, temp audit files, and caches are untracked/ignored. Do **not** auto-commit unless requested (if a later commit fails for missing git identity, remind the user to configure `user.name` and `user.email`).
8. If an installed tool/package diverges from `~/agent-standards/` (for example deprecated flag, changed default, or preview command behavior), append a sanitized `PENDING` entry to `~/agent-standards/PROPOSALS.md` under `## Entries` using `~~~markdown` fences per `AGENTS.md` (marking `UNVERIFIED (<reason>)` if offline).

## Step 5 — Report cleanly
Follow `AGENTS.md` `## Final response`:
- **Changes & rationale:** Archetype chosen, key layout/ADR decisions, and dependencies installed (noting why any requested package was declined or wrapped).
- **Rules loaded:** Exact comma-separated list of rule files + `new-python-project` skill.
- **Quality gate:** One status line per check run (explicitly stating any check that could not run offline or without GPU/Docker and why).
- **Standards proposals / Open questions:** Include only when non-empty (for example populating `.env` from `.env.example`, installing `pre-commit` hooks if skipped, or configuring git/CI secrets).