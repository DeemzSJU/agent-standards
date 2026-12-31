---
name: new-python-project
description: 'Scaffold a new production-grade Python 3.12+ or full-stack repository from scratch using uv, src/ modular monolith layout, strict typing, Ruff, mypy, pytest, security checks, and optional FastAPI, Next.js, PostgreSQL/SQLAlchemy, Redis, Agentic AI/RAG, PyTorch CUDA, Docker, and CI layers. Do NOT use when editing or refactoring an existing project that already has pyproject.toml.'
---

# New Python project scaffold

Scaffolding orchestrator for `~/agent-standards/`. Keep generated repos minimal for their stated purpose—never add databases, queues, Docker, or agent frameworks speculatively.

## Step 0 — Safety check and single-batch confirmation
1. **Abort overwrite on existing repos:** Check the target directory first. If `pyproject.toml`, `src/`, or `.git` already exists with code, stop and ask whether the user wants to switch to auditing/migrating the existing project instead of scaffolding.
2. **Confirm scope in one message** (satisfies `AGENTS.md` approval gates for dependencies, CI, and deployment files without multi-turn friction). State inferred defaults clearly and confirm:
   - Project name (distribution + snake_case `package_name`) and target directory.
   - Base archetype: `lib` (reusable package), `cli` (command-line tool), `api` (async FastAPI service), or `worker` (async queue/batch worker).
   - Optional modules: `+db` (async SQLAlchemy 2.0 + Alembic + PostgreSQL), `+redis`, `+llm` (provider port + versioned prompts + eval harness), `+rag` (ingestion, chunking, hybrid retrieval, reranking, vector index), `+agents` (stateful graphs, checkpoints, tool registry, guardrails), `+web` (Next.js App Router frontend in `apps/web/`), `+gpu` (PyTorch CUDA worker), `+otel` (OpenTelemetry OTLP), `+docker` (multi-stage images + Compose + edge proxy), `+ci` (hardened CI/CD workflows).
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
  - `pydantic.md` — whenever external inputs, config settings, or structured outputs exist (`cli`, `api`, `worker`, `+llm`, `+rag`, `+agents`).
  - `architecture.md` — for `api`, `worker`, multi-module apps, or `+db`/`+llm`/`+rag`/`+agents`/`+web`.
  - `observability.md` — for `api`, `worker`, or `+otel`.
  - `fastapi.md` — for `api`.
  - `database.md` — for `+db` or `+rag` (vector stores).
  - `llm-agents.md` — for `+llm`, `+rag`, or `+agents`.
  - `deployment.md` — for `+docker` or `+ci`.
  - `git.md` — when initializing git hooks, `.gitattributes`, `CODEOWNERS`, or branch/release setup.

If `resources/pyproject-tools.toml` is missing or unreadable, note that and apply `tooling.md` directly.

## Step 2 — Initialize repository, `uv`, and dependencies
1. Create the repository root with `uv`:
   - For `api`, `cli`, or `worker`: `uv init --app --python 3.12 <target>` (editable `src/` layout).
   - For `lib`: `uv init --lib --python 3.12 <target>`.
   - Avoid `--bare` unless the user explicitly asks for a single-script repo.
2. Confirm `requires-python` (`>=3.12,<3.13` for deployed apps `api`/`cli`/`worker`, `>=3.12` for reusable `lib`, matching `tooling.md`), `.python-version`, and `src/<package_name>/` layout exist; keep virtual environments strictly project-local (`.venv`).
3. Merge `resources/pyproject-tools.toml` into `pyproject.toml` (customizing `files`, package name, `import-linter` root module if multi-module, and `pytest` markers for enabled tiers).
4. **Add dependencies cleanly** (only the approved list; check `AGENTS.md` if adding anything unplanned):
   - Keep `[project.dependencies]` minimal (runtime only, async-native for FastAPI per `fastapi.md`; apply `tooling.md` bounds policy—lower bounds everywhere, selective next-major upper bounds on framework/ORM/ABI-coupled packages for deployed apps, lower-only for libraries).
   - Put tooling/test/type-stub packages in PEP 735 `[dependency-groups]` (`dev`, plus `eval` if `+llm`).
   - Put heavy optional stacks (`gpu`, `otel`, vendor extras) in `[project.optional-dependencies]` so lean CPU images stay fast.
   - **If `+gpu` (PyTorch) is selected:** run `nvidia-smi` first (or confirm target driver CUDA version if building on a CPU-only machine), verify the highest compatible CUDA wheel tag (`<cuXXX>`) against the official PyTorch installation selector/docs, configure `[[tool.uv.index]]` with `explicit = true` plus platform-marked `[tool.uv.sources]` (and `[tool.uv] conflicts` if shipping dual `cpu`/`cuda` extras) inside `pyproject.toml` (`tooling.md`), install into the optional `gpu` extra rather than default runtime dependencies, and layer heavy deps separately in Docker (`deployment.md`).
5. Lock reproducibly via `uv sync --locked` (or `uv lock` + `uv sync --locked` right after dependency additions). Keep `uv.lock` and `.python-version` tracked in git.

## Step 3 — Generate minimal modular layout
Create **only** the directories tagged for the approved archetype/modules—never scaffold empty placeholder trees or dead stub services:

```text
<project-root>/
├── .env.example                 # Root only (never in src/); synthetic placeholders only
├── .gitattributes               # LF endings, binary markers, uv.lock linguist-generated=true (+git)
├── .gitignore                   # .venv, node_modules, .next, .env*, caches, dist, coverage, *.part
├── .pre-commit-config.yaml      # SHA-pinned hooks + local `uv run --no-sync` ruff/mypy
├── .python-version              # Single minor pin (e.g. 3.12)
├── justfile                     # Thin task wrappers matching CI (or Makefile)
├── pyproject.toml               # uv, Ruff, mypy, pytest, coverage, optional import-linter
├── uv.lock                      # Exact reproducible lockfile (committed)
├── README.md                    # Architecture, setup, run, test, audit, and deploy guide
├── .github/                     # [+ci / +git]
│   ├── CODEOWNERS               # Protect migrations, workflows, auth/security, lockfiles
│   └── workflows/               # ci.yml, security.yml, eval.yml (+llm), release.yml
├── docs/
│   ├── adr/0001-initial-architecture.md   # Architecture decisions (api / worker / multi-module)
│   └── runbooks/                # [+docker/prod] Secret rotation, rollback, kill-switch guides
├── alembic/                     # [+db] Async migration env + linear versions/ (immutable once applied)
│   ├── env.py
│   └── versions/
├── src/<package_name>/          # Python core / modular-monolith backend (for monorepo w/ +web, may sit at apps/api/src/)
│   ├── __init__.py              # Clean; __all__ only, zero runtime logic
│   ├── config.py                # BaseSettings + SecretStr + lru_cache(maxsize=1) get_settings()
│   ├── exceptions.py            # Single AppError base + domain error subclasses
│   ├── types.py                 # Shared Annotated aliases / Protocols / boundary types
│   ├── observability.py         # [api/worker/+otel] structlog + ProcessorFormatter + OTLP setup
│   ├── main.py                  # [api] create_app(), AsyncExitStack lifespan, LIFO middleware, /health, /ready
│   ├── dependencies.py          # [api] Annotated Depends aliases (SessionDep, AuthDep, SettingsDep)
│   ├── api/v1/                  # [api] Thin HTTP layer (no business logic or raw ORM queries)
│   │   ├── routers/             # Domain APIRouter modules (versioned under /api/v1)
│   │   └── schemas/             # Pydantic RequestSchema / ResponseSchema (Create/Update/Read)
│   ├── domain/                  # Pure business logic & frozen dataclasses (zero framework/SDK imports)
│   │   └── <feature>/           # Single-owner bounded context (models, policies, state machines)
│   ├── services/                # Application use-cases orchestrating domain + ports
│   ├── repositories/            # [+db] SQLAlchemy 2.0 async repositories (single owner per table)
│   ├── adapters/                # ACL implementations of Protocol ports (httpx, Redis, storage, LLM, vector)
│   ├── workers/                 # [worker/+redis/+gpu] Queue consumers, batch jobs, GPU inference entrypoint
│   ├── prompts/                 # [+llm] Versioned Jinja2 templates (SandboxedEnvironment + StrictUndefined)
│   ├── agents/                  # [+agents] Deterministic graphs, checkpoints, HITL gates
│   │   ├── graphs/              # Explicit typed workflows / state machines
│   │   ├── tools/               # Least-privilege, Pydantic-validated tool adapters + allowlists
│   │   └── guardrails/          # Fail-closed input/output policy, PII/secret checks, budget breakers
│   └── rag/                     # [+rag] Isolated ingestion & precision retrieval pipeline
│       ├── ingest/              # Parsers, deduplication, deterministic chunkers
│       ├── indexing/            # Versioned embeddings cache + alias-swapped vector/BM25 writes
│       └── retrieval/           # Tenant/ACL pre-filtered hybrid search + reranker
├── apps/web/                    # [+web] Next.js (App Router, TypeScript strict) frontend
│   ├── next.config.ts           # Standalone output, strict headers/CSP, image/API config
│   ├── package.json             # Pinned dependencies + lockfile (pnpm/npm)
│   ├── src/
│   │   ├── app/                 # App Router layouts, routes, error/loading boundaries, route handlers
│   │   ├── components/          # Reusable UI primitives & feature components
│   │   ├── lib/                 # Typed API client (OpenAPI-generated), auth helpers, env validation
│   │   └── types/               # Shared frontend boundary types
│   └── tests/                   # Unit/component (Vitest) & E2E (Playwright) tests
├── infra/                       # [+docker] Production deployment & edge infrastructure
│   ├── docker/
│   │   ├── api.Dockerfile       # Lean CPU multi-stage uv image (non-root 10001, exec CMD)
│   │   ├── gpu-worker.Dockerfile # [+gpu] Separate CUDA runtime / pre-built ML base image
│   │   ├── web.Dockerfile       # [+web] Multi-stage Next.js standalone image
│   │   └── .dockerignore        # Excludes .venv, node_modules, .env*, .git, tests, weights
│   ├── compose.yaml             # Private-network local/prod stack + healthchecks + log rotation
│   ├── nginx/                   # Optional edge reverse proxy (TLS, header stripping, SSE no-buffer)
│   └── k8s/                     # Optional manifests/Helm (probes, PDBs, network/egress policies)
├── scripts/                     # One-off ops/dev CLIs (seed, benchmark, export OpenAPI)
└── tests/
    ├── conftest.py              # Lean fixtures + override/cache/contextvars teardown
    ├── unit/                    # Mirrors src/<package_name>/ (zero network/DB/GPU)
    ├── contract/                # OpenAPI/Pydantic schema, Protocol fake parity, import-linter checks
    ├── integration/             # [+db/+redis/adapters] Real PostgreSQL (Testcontainers), migrations, Redis
    ├── e2e/                     # Full app/workflow smoke tests
    └── eval/                    # [+llm/+rag/+agents] Golden accuracy + adversarial red-team suites (isolated)
```

Archetype-specific requirements (apply corresponding rule files—do not duplicate rules inline):
- **Single-repo vs. monorepo:** Keep `src/<package_name>/` at root for Python-only repos; move Python to `apps/api/src/<package_name>/` (with root `uv` workspace or per-app `pyproject.toml`) only when pairing with `+web` (`apps/web/`).
- **`api`:** `create_app()` factory + `lifespan` `AsyncExitStack` + LIFO ASGI middleware + `max_body_size`/`form_limits` + RFC 9457 errors + `/health` & `/ready` (`fastapi.md`).
- **`+db`:** Async SQLAlchemy 2.0 `DeclarativeBase` + `MetaData(naming_convention=...)`, `expire_on_commit=False`, `lazy="raise"`, async Alembic, single `alembic heads` check (`database.md`).
- **`+llm` / `+rag` / `+agents`:** Immutable model snapshot IDs in `Settings`, versioned Jinja2 templates, `Protocol` ACL provider ports, tenant/ACL pre-filtered hybrid RAG, fail-closed guardrail pipeline, and isolated `tests/eval/` (golden + red-team, zero live tokens in PR unit CI) (`llm-agents.md`, `security.md`).
- **`+web`:** Strict TypeScript, server-side env validation, same-origin reverse proxy via `infra/nginx/` when possible to avoid CORS preflight complexity, and generated types from FastAPI OpenAPI (`deployment.md`).
- **`.env` placement:** Always place local `.env` at the repo root (or app root for monorepos), never inside `src/<package_name>/` where wheel builds can package it.
- **Plain-language clarity:** Follow `python-core.md` and `AGENTS.md`—Google-style **what/why** docstrings on Python modules/classes/functions and concise plain-language `#` comments on non-obvious code/config lines (skipping self-evident lines).
- **`.pre-commit-config.yaml`, `+docker`, `+ci`:** Follow `tooling.md`, `deployment.md`, and `git.md` (SHA-pinned hooks/actions, non-root numeric UID/GID, separate GPU base/runtime images, BuildKit caches, least-privilege `contents: read`, OIDC, Trivy/Grype + SBOM + signature verification).

## Step 4 — Verify everything cleanly
Run checks in order (skip only checks for disabled tools/archetypes and report why):
1. `uv run ruff check --fix`
2. `uv run ruff format`
3. `uv run mypy` (fallback: `uv run mypy src tests`)
4. `uv run pytest` (ensure minimal smoke tests exist and pass with zero `skip`/`xfail`—for `api`, wrap with explicit lifespan if using `app.state` alongside `ASGITransport`, testing `/health`, `/ready`, `X-Request-ID`, docs-disabled-in-prod, and `get_settings` override hygiene; for `lib`/`cli`, test one core pure function and `AppError`).
5. Security & supply chain:
   - `uv run ruff check --select S` (if `S` is not already in `pyproject.toml`).
   - `uv audit --locked` (or `uv export --frozen --no-emit-project -o /tmp/req.txt && uvx pip-audit -r /tmp/req.txt && rm -f /tmp/req.txt` if `uv audit` is unavailable in the installed `uv` version; add `--no-dev` for runtime-only audits).
6. Conditional checks:
   - If `import-linter` is configured: `uv run lint-imports`.
   - If `+gpu` on a CUDA-capable host: `uv run python -c "import torch; assert torch.cuda.is_available(), f'CUDA unavailable: {torch.__version__} (cuda={torch.version.cuda})'"`
   - If `+docker` and Docker daemon is available: validate build (and confirm `.env`, `.venv`, and `.git` are excluded).
   - If `+db` with Alembic: confirm single `alembic heads`.
7. Quick clarity & hygiene pass: confirm generated functions and non-obvious Python/config blocks carry plain-language **what/why** docstrings or comments, and check `git status` to verify `.env`, secrets, temp audit files, and caches are untracked/ignored. Do **not** auto-commit unless requested (if a later commit fails for missing git identity, remind the user to configure `user.name` and `user.email`).
8. If an installed tool/package diverges from `~/agent-standards/` (for example deprecated flag, changed default, or preview command behavior), write a sanitized `P-DRAFT` (`PENDING`) file to `~/agent-standards/proposals-inbox/YYYY-MM-DDTHHMMZ-<short-topic>.md` using `~~~markdown` fences per `AGENTS.md` and `PROPOSALS.md` (marking `UNVERIFIED (<reason>)` if offline). Never edit `PROPOSALS.md` directly.

## Step 5 — Report cleanly
Follow `AGENTS.md` `## Final response`:
- **Changes & rationale:** Archetype chosen, key layout/ADR decisions, and dependencies installed (noting why any requested package was declined or wrapped).
- **Rules loaded:** Exact comma-separated list of rule files + `new-python-project` skill.
- **Quality gate:** One status line per check run (explicitly stating any check that could not run offline or without GPU/Docker and why).
- **Standards proposals / Open questions:** Include only when non-empty (for example populating `.env` from `.env.example`, installing `pre-commit` hooks if skipped, or configuring git/CI secrets).
