# Agent Standards

Production-grade engineering rules, quality gates, and project-scaffolding templates for AI coding agents building Python 3.12+ services, APIs, data pipelines, and LLM systems.

This repository serves as a single source of truth for agent behavior across repositories: a compact always-on core ([`AGENTS.md`](AGENTS.md)), modular domain standards loaded on demand ([`rules/`](rules/)), a Python repository scaffolding skill ([`skills/new-python-project/`](skills/new-python-project/)), and an approval-gated proposal workflow for evolving standards safely ([`PROPOSALS.md`](PROPOSALS.md)).

---

## Key Design Principles

- **Progressive disclosure over prompt bloat:** [`AGENTS.md`](AGENTS.md) stays compact and always active. Domain rules under [`rules/`](rules/) use `trigger: model_decision` metadata so agents load only the standards relevant to the current task.
- **Production-bound defaults:** Validate untrusted inputs at boundaries, fail closed on errors, bound every pool/payload/retry/timeout/budget, and avoid shipping dev defaults or debug modes.
- **Architecture with clean boundaries:** Default to a **Modular Monolith** with **Ports and Adapters (Hexagonal)**, single-owner state, async-native I/O, and stateless horizontal scaling.
- **Approval-gated evolution:** Agents never silently edit [`AGENTS.md`](AGENTS.md), [`rules/`](rules/), [`skills/`](skills/), or [`PROPOSALS.md`](PROPOSALS.md). Improvements are drafted in [`proposals-inbox/`](proposals-inbox/) and applied only after explicit human review.
- **Repo-local precedence:** If a target repository defines its own `AGENTS.md` or established conventions that conflict with these global rules, the project's local conventions take precedence.

---

## Repository Structure

```text
agent-standards/
├── AGENTS.md                              # Always-on global core rules, quality gate, and rule index
├── PROPOSALS.md                           # Append-only standards governance log and entry template
├── README.md                              # Repository overview, integration, and usage guide
├── .gitignore                             # Excludes proposal drafts, editor backups, and local .env files
├── proposals-inbox/                       # Dropzone for sanitized agent P-DRAFT files (git-ignored)
│   └── .gitkeep
├── rules/                                 # On-demand engineering standards (loaded by task domain)
│   ├── architecture.md                    # Modular monoliths, hexagonal boundaries, resilience, FinOps
│   ├── database.md                        # Async SQLAlchemy 2.0, PostgreSQL, Alembic, pgvector/Qdrant
│   ├── deployment.md                      # Multi-stage Docker/uv, GPU layering, hardening, CI/CD, probes
│   ├── fastapi.md                         # FastAPI 0.168+ factories, lifespan, ASGI security, CSP, SSE, httpx
│   ├── git.md                             # Branching, commits, signing, lockfile conflicts, LFS, agent safety
│   ├── llm-agents.md                      # Workflows vs. agents, KV-cache, RAG, evals, guardrails, rollout
│   ├── observability.md                   # structlog, OpenTelemetry OTLP, metrics cardinality, SLOs
│   ├── pydantic.md                        # Pydantic v2 trust boundaries, pydantic-settings, LLM schemas
│   ├── python-core.md                     # Python 3.12+ typing, frozen dataclasses, async, docstrings
│   ├── security.md                        # Auth/BOLA, SSRF, uploads, crypto, supply chain, DoW, STRIDE-lite
│   ├── testing.md                         # Tiered pytest suites, async/DB tests, Hypothesis, evals
│   └── tooling.md                         # uv, bounds, uv.lock, PyTorch CUDA, Ruff, mypy, pytest, pre-commit
└── skills/
    └── new-python-project/
        ├── SKILL.md                       # 5-step orchestrator for scaffolding Python 3.12+ repos
        └── resources/
            └── pyproject-tools.toml       # Reusable uv, Ruff, mypy, pytest, coverage, import-linter config
```

---

## Core Standards ([`AGENTS.md`](AGENTS.md))

[`AGENTS.md`](AGENTS.md) defines the global baseline enforced across every task:

1. **Rule Selection:** Match each task against the rule and skill index, load every implied domain rule before planning or editing, and report the loaded rules in the final response.
2. **Working Style & Architecture Bar:**
   - Make minimal, scoped changes without unrelated refactoring.
   - Before non-trivial features or architectural changes, explicitly summarize the chosen pattern (and rejected alternatives), module boundaries, primary bottlenecks, and scaling/failure behavior.
   - Gate new dependencies, public API or schema changes, file deletions, and CI/deployment edits behind explicit user approval.
   - Never hardcode secrets, API keys, model IDs, URLs, or tunable limits—load them from settings.
3. **Mandatory Python Quality Gate:** Run sequentially on any Python or dependency change (see [Quality Gate](#quality-gate)).
4. **Personal Code Preferences:** Favor descriptive names over abbreviations, composition over inheritance, Google-style what/why docstrings on every module/class/function, and plain-language inline comments on non-obvious logic or configuration.

---

## Domain Rules ([`rules/`](rules/))

| Rule File | Scope & Trigger | Core Highlights |
| :--- | :--- | :--- |
| [`architecture.md`](rules/architecture.md) | System design, ADRs, boundaries, scaling, latency, FinOps | Modular Monolith + Hexagonal `Protocol`/ACL ports, single-owner state, `import-linter`, sync vs. async boundaries (outbox/DLQ), ADR checklist, tenant isolation, single-layer retries, graceful `SIGTERM` drain. |
| [`python-core.md`](rules/python-core.md) | Any Python code generation, review, or refactoring | Python 3.12+ (`PEP 695` generics/`type`), `mypy --strict` without `Any`, `@dataclass(slots=True, frozen=True, kw_only=True)`, `AppError` hierarchy, `ExitStack`/`AsyncExitStack`, `asyncio.TaskGroup`, `ProcessPoolExecutor`, `src/` layout, plain-language docstrings/comments. |
| [`pydantic.md`](rules/pydantic.md) | Validation, settings, serialization, LLM structured output | Trust-boundary Pydantic v2 converted to internal dataclasses, `pydantic-settings>=2.16.4` (`_secrets_dir`, `lru_cache` `get_settings()`, `SecretStr`), shared `RequestSchema`/`ResponseSchema`, ReDoS-safe `rust-regex`, input bounds, `include_input=False` error redaction. |
| [`fastapi.md`](rules/fastapi.md) | FastAPI apps, routes, middleware, SSE, `httpx`, runtime | Async-only ecosystem (`httpx`, `asyncpg`/`psycopg`, `redis.asyncio`, `anyio`), `create_app()` factory, `max_body_size`/`form_limits`, `AsyncExitStack` lifespan, `Annotated` `Depends` (`scope="function"`, `max_concurrency`), pure ASGI middleware in LIFO order, CSP + baseline security headers, native OTel & `fastapi.sse`, RFC 9457 errors, `/health` & `/ready`. |
| [`git.md`](rules/git.md) | Git branches, commits, PRs, tags, conflicts, agent safety | Short-lived branches & protected `main`, `CODEOWNERS`, Conventional Commits & signing, no `--no-verify` or destructive commands, `uv.lock` regeneration over manual merges, `.gitattributes`, LFS/object storage for large files, notebook output stripping, immutable SemVer tags. |
| [`database.md`](rules/database.md) | SQL, SQLAlchemy 2.0, Alembic, pooling, vector DBs | Async drivers, `DeclarativeBase` + `MetaData(naming_convention=...)`, `expire_on_commit=False`, `lazy="raise"`, short transactions, PgBouncer settings (`statement_cache_size=0`), UUIDv7/identity PKs, `NUMERIC`/`TIMESTAMPTZ`, single-head expand-and-contract migrations, keyset pagination, least-privilege roles & PostgreSQL RLS, `pgvector`/Qdrant tenant pre-filtering. |
| [`llm-agents.md`](rules/llm-agents.md) | Prompts, KV caching, routing, RAG, agents, evals, guardrails | Deterministic workflows first, `Protocol` + ACL adapters, task-level cost/latency/token tracking, golden & red-team evals, Jinja2 `SandboxedEnvironment`, static-first KV-cache ordering, tiered routing, schema-constrained outputs, checkpoints/HITL/loop breakers, layered fail-closed guardrails, snapshot pinning, shadow/canary rollouts, multi-window spend caps. |
| [`observability.md`](rules/observability.md) | Logging, OpenTelemetry, metrics, redaction, alerting | Centralized `observability` setup at composition roots, vendor-neutral OTel + `structlog` via OTLP, `ProcessorFormatter` unifying stdlib + `structlog`, one wide canonical event per unit of work, W3C Trace Context, low-cardinality RED/USE metrics, centralized redaction & separate audit logs, probe exclusion, SLO burn-rate alerts. |
| [`security.md`](rules/security.md) | Auth, sessions, crypto, files, SSRF, supply chain, DoW | Deny-by-default & BOLA/RLS, mass-assignment prevention, Argon2id & `hmac.compare_digest`, JWT reuse detection & webhook replay windows, OAuth PKCE, parameterized SQL, `subprocess(shell=False)`, uploads & dual-stack SSRF defense, `uv audit` SARIF & bot cooldowns, STRIDE-lite & egress allowlists, agent tool sandboxing. |
| [`deployment.md`](rules/deployment.md) | Docker, Compose, CI/CD, reverse proxies, GPU layering | Multi-stage `uv` Dockerfiles (`UV_LINK_MODE=copy`, `UV_NO_DEV=1`, `UV_COMPILE_BYTECODE=1`, digest pins), separate/layered GPU ML base images (`--no-install-project`, `--inexact`), non-root `10001:10001`, `cap_drop: [ALL]`, `seccomp: RuntimeDefault`, read-only root FS, exec-form `CMD`, probes, pre-deploy migrations, SHA-pinned CI + OIDC, Trivy/Grype + time-boxed CVE SLA + SBOM + admission-verified Cosign/SLSA. |
| [`testing.md`](rules/testing.md) | `pytest`, fixtures, async/DB tests, security, evals | 7 registered `pytest` tiers (`unit`, `integration`, `contract`, `e2e`, `eval`, `load`, `gpu`), mirrored `tests/` tree, zero `skip`/`xfail` suppression, `ASGITransport` + explicit lifespan + `respx`, savepoint rollback + real PostgreSQL integration, negative authz/BOLA/redaction tests, `Protocol` fakes + `Hypothesis`, zero-token unit LLM tests, `pytest-xdist` safety. |
| [`tooling.md`](rules/tooling.md) | `uv`, bounds, `uv.lock`, PyTorch CUDA, Ruff, mypy, `pytest`, `pre-commit` | App-vs-library dependency bounds, surgical `uv lock` & `--no-build`/`exclude-newer` hygiene, `uv audit --locked --output-format sarif`, single/dual-target PyTorch CUDA routing (`explicit = true`, lazy imports), Ruff + `S`, `mypy --strict`, `pytest` + branch coverage, SHA-pinned `pre-commit` with `uv run --no-sync`, local/CI parity table. |

---

## Project Scaffolding Skill ([`new-python-project`](skills/new-python-project/SKILL.md))

For greenfield Python 3.12+ repositories (without an existing `pyproject.toml`), [`skills/new-python-project/SKILL.md`](skills/new-python-project/SKILL.md) orchestrates a 5-step scaffold:

- **Step 0 — Safety & Confirmation:** Aborts if `pyproject.toml`, `src/`, or `.git` already contains code; confirms project name, base archetype (`lib`, `cli`, `api`, `worker`), optional modules (`+db`, `+redis`, `+llm`, `+rag`, `+agents`, `+web`, `+gpu`, `+otel`, `+docker`, `+ci`), exact initial dependencies, and Python target in a single batch.
- **Step 1 — Conditional Rule Loading:** Loads only the rule files matching the approved archetype and enabled modules.
- **Step 2 — `uv` Initialization:** Initializes `uv init --app` or `--lib` with `src/` layout, merges [`pyproject-tools.toml`](skills/new-python-project/resources/pyproject-tools.toml), separates runtime `[project.dependencies]` from `[dependency-groups]` and `[project.optional-dependencies]`, configures CUDA wheels if `+gpu` is selected, and locks via `uv sync --locked`.
- **Step 3 — Minimal Modular Layout:** Uses a composable full-stack template covering Python modular-monolith layers (`api/v1/`, `domain/`, `services/`, `repositories/`, `adapters/`, `workers/`), Agentic AI & RAG (`prompts/`, `agents/{graphs,tools,guardrails}/`, `rag/{ingest,indexing,retrieval}/`, `tests/eval/`), Next.js (`apps/web/`), Docker/infra (`infra/{docker,nginx,k8s}/`, `compose.yaml`), `.github/{CODEOWNERS,workflows/}`, `docs/{adr,runbooks}/`, and `alembic/`—scaffolding only approved modules with plain-language docstrings and config comments.
- **Step 4 — Verification:** Runs the full quality gate plus conditional checks (`lint-imports`, CUDA availability, Docker build validation, single `alembic heads`).
- **Step 5 — Structured Report:** Summarizes the archetype, loaded rules, quality-gate results, and any follow-up items.

### Reusable Tool Template ([`pyproject-tools.toml`](skills/new-python-project/resources/pyproject-tools.toml))

[`pyproject-tools.toml`](skills/new-python-project/resources/pyproject-tools.toml) provides a ready-to-merge baseline configuration covering:

- **`uv`:** `default-groups = ["dev"]`, optional `package = false`, optional `exclude-newer` supply-chain cooldown, and commented PyTorch CUDA index/source blocks.
- **Ruff:** `target-version = "py312"`, `line-length = 100`, `line-ending = "lf"`, curated correctness/async/security/logging/pytest rules (`N`, `ASYNC`, `S`, `PERF`, `DTZ`, `PTH`, `BLE`, `LOG`, `G`, `T20`, `PT`, `ERA`, `ARG`), `alembic/versions` excluded, `ignore = []`, and narrow `tests/**` per-file ignores.
- **mypy:** `strict = true` across `src` and `tests` (`mypy_path = ["src"]`, `explicit_package_bases = true`), `disallow_any_unimported = true`, `show_error_codes = true`, `warn_redundant_casts`, `warn_unused_ignores`, `warn_unused_configs`, `warn_unreachable`, extra error codes (`ignore-without-code`, `redundant-expr`, `truthy-bool`, `possibly-undefined`), and optional Pydantic v2 plugin settings.
- **pytest & Coverage:** `addopts = ["-ra", "--strict-markers", "--strict-config"]`, `filterwarnings = ["error"]`, 7 registered suite markers, optional `pytest-asyncio` settings, and `branch = true` coverage reporting on `src`.
- **Optional Contracts & SAST:** Commented `import-linter` layered architecture contract and `bandit` exclusion config.

---

## Quality Gate

Whenever Python code or dependencies change in a managed project, agents run these checks in order and fix all failures before reporting completion:

```bash
uv run ruff check --fix
uv run ruff format
uv run mypy                      # or `uv run mypy src tests` if paths are not set in pyproject.toml
uv run pytest
uv run ruff check --select S     # if `S` is not already enabled in pyproject.toml
uv audit --locked                # fallback: uv export --frozen --no-emit-project -o /tmp/req.txt && uvx pip-audit -r /tmp/req.txt && rm -f /tmp/req.txt
```

**Zero-suppression policy:** Checks may not be silenced via `# type: ignore`, `# noqa`, `skip`, `xfail`, `Any`, or loosened tool config. Any unavoidable suppression requires the narrowest rule code, an inline reason comment, and explicit mention in the final response.

> [!IMPORTANT]
> **Intentional per-repo placeholders in [`rules/tooling.md`](rules/tooling.md):** Values such as `<cuXXX>`, `<40-char-commit-sha>`, and `package_name` are deliberately left as placeholders so agents verify live `nvidia-smi` / PyTorch wheel compatibility, real release commit SHAs, and exact package names per repository rather than copying stale defaults.

---

## Integration & Setup

### 1. Clone into the Expected Location

Both [`AGENTS.md`](AGENTS.md) and [`skills/new-python-project/SKILL.md`](skills/new-python-project/SKILL.md) reference `~/agent-standards/` by path. Clone this repository there (or update the path references if you store it elsewhere):

```bash
git clone git@github.com:DeemzSJU/agent-standards.git ~/agent-standards
```

### 2. Wire into Your AI Coding Agent

Depending on your agent platform, attach the repository so changes pulled via `git pull` take effect immediately:

1. **Global instructions:** Point or register `~/agent-standards/AGENTS.md` as your agent's global `AGENTS.md` / always-on user rules file.
2. **On-demand rules & skills:** Symlink [`rules/`](rules/) and [`skills/new-python-project/`](skills/new-python-project/) into your agent config directory (for example `~/.gemini/config/`):

```bash
mkdir -p ~/.gemini/config/skills
ln -s ~/agent-standards/rules ~/.gemini/config/rules
ln -s ~/agent-standards/skills/new-python-project ~/.gemini/config/skills/new-python-project
```

> [!NOTE]
> If your agent uses a different global config path (such as Codex, Claude Code, or Cursor), map `AGENTS.md` to its global rules file and keep `~/agent-standards/` present so the agent can read `rules/*.md` and `skills/new-python-project/` on demand.

### 3. Per-Repository Overrides

To customize conventions for a specific codebase without mutating global standards, add an `AGENTS.md` at that repository's root. By rule, repo-local conventions override conflicting global defaults and are noted explicitly in the agent's final response.

---

## Standards Governance & Proposals ([`PROPOSALS.md`](PROPOSALS.md))

Rules stay reliable only if they stay accurate across package and runtime upgrades. This repository uses a two-stage, human-approved workflow so parallel or sandboxed agent sessions never collide or silently alter standards:

1. **Draft (`proposals-inbox/`):** When an agent encounters an outdated, missing, ambiguous, inefficient, or noisy rule, it verifies the gap against the installed tool/package version and official docs (or marks `UNVERIFIED (<reason>)` when offline) and writes a sanitized `P-DRAFT` file to `proposals-inbox/YYYY-MM-DDTHHMMZ-<short-topic>.md` using `~~~markdown` fences.
   - [`proposals-inbox/`](proposals-inbox/) is git-ignored (except `.gitkeep`) so local session drafts do not pollute commits.
2. **Triage ([`PROPOSALS.md`](PROPOSALS.md)):** Reviewed drafts are promoted into `## Entries` with sequential, never-reused IDs (`P1`, `P2`, ...).
3. **Human Decision:** Changes apply only when the maintainer explicitly responds:
   - `approve P<n>` — Apply the exact edit (and listed `Cross-file impact` updates) and mark `ACCEPTED`.
   - `reject P<n>` — Mark `REJECTED` with a one-line decision note.
   - `park P<n>` — Mark `PARKED` for later reconsideration.
4. **Archiving:** Once resolved entries exceed roughly 20–30 items, move resolved blocks into `PROPOSALS_ARCHIVE.md` and retain a one-line tombstone under `## Decision log` in [`PROPOSALS.md`](PROPOSALS.md).

> [!CAUTION]
> Never commit secrets, tokens, internal hostnames, PII, or proprietary repository code into [`PROPOSALS.md`](PROPOSALS.md) or [`proposals-inbox/`](proposals-inbox/).

---

## Contributing & Pushing Changes

1. **Adding or updating a rule:**
   - Include YAML frontmatter (`trigger: model_decision` and a concise `description` listing activation keywords) at the top of any file in [`rules/`](rules/).
   - Keep guidance deduplicated—cross-reference sibling rule files rather than repeating checklists across files.
   - Sync the index in [`AGENTS.md`](AGENTS.md) and the summary table in this `README.md` whenever a rule or skill is added, renamed, or removed.
2. **Verifying before pushing:**

```bash
git status
git diff
git add README.md
git commit -m "docs: add production-grade README"
git push origin main
```
