---
trigger: model_decision
description: 'Apply when writing, editing, or reviewing tests, pytest/pytest-asyncio configuration, fixtures, factories, mocks/fakes (respx), DB rollback/Testcontainers tests, FastAPI/SSE tests, Pydantic/OpenAPI contract tests, Hypothesis property tests, security/tenant tests, GenAI evals, load tests, or coverage rules.'
---

# Testing, verification, and CI efficiency

## Suite taxonomy, layout, and configuration
- Organize tests into explicit tiers enforced via registered `pytest` markers:
  - `unit` — pure domain logic, validators, helpers, and state machines (zero network, DB, GPU, or filesystem outside `tmp_path`).
  - `integration` — real database, Redis, queue, migration, or adapter boundaries (ephemeral containers/services).
  - `contract` — Pydantic/OpenAPI schemas, external API mock parity, event schemas, `Protocol` fake compliance, and module import-boundary rules.
  - `e2e` — full request/workflow paths against an assembled app.
  - `eval` — offline GenAI/LLM golden evaluation datasets (isolated from routine PR checks; dedicated CI workflow).
  - `load` — latency, throughput, and concurrency benchmarks (for example Locust or k6 against staging).
  - `gpu` — tests requiring CUDA hardware (selected explicitly on GPU runners; never run silently as CPU fallbacks).
- Mirror the source tree (`tests/unit/...`, `tests/integration/...`, `tests/contract/...`, `tests/e2e/...` matching `src/<package>/` or `app/`). Keep shared helpers in small domain-scoped fixture modules rather than one oversized root `conftest.py`.
- Configure `pytest` in `pyproject.toml` (`[tool.pytest.ini_options]`) with `testpaths = ["tests"]`, `addopts = ["-ra", "--strict-markers", "--strict-config"]`, and registered marker descriptions.
- When using `pytest-asyncio`, set `asyncio_mode = "auto"` and set `asyncio_default_fixture_loop_scope` explicitly (when supported by the installed version) to prevent cross-loop fixture mismatches.
- Track test integrity strictly (`AGENTS.md`): never silence a failing check by adding `skip`, `xfail`, loose tolerances, or deleted assertions—fix the underlying bug or escalate. Filtering tiers by marker in CI (such as `-m "not e2e and not eval and not load and not gpu"`) is for stage selection, not hiding broken tests.

## Test design, modularity, and determinism
- Structure every test around **Arrange–Act–Assert** with one clear behavioral reason to fail, and name tests descriptively (`test_<behavior>_<condition>_<outcome>`, matching `AGENTS.md`).
- Test **public contracts and observable outcomes**, not private helper internals or exact SQL strings, so refactors inside modules do not trigger brittle test churn.
- Build test data with typed factory functions or lightweight builders (sensible defaults, explicit overrides for the field under test) instead of duplicating giant dicts or relying on fragile shared mutable fixtures.
- Guarantee **determinism and isolation**:
  - Inject clocks (or use a controlled time helper) and fixed UTC timestamps (`datetime.now(UTC)`)—never depend on wall-clock `now`, local timezones, or real `sleep()` calls.
  - Seed every PRNG explicitly (`random.Random`, `numpy.random.default_rng`, `torch.manual_seed`).
  - Use `tmp_path` for file tests and `monkeypatch` for environment/attribute overrides.
  - Reset global/process caches in fixture teardown: `app.dependency_overrides.clear()`, `get_settings.cache_clear()`, and `structlog.contextvars.clear_contextvars()`.
- Annotate fixtures and test functions clearly (or satisfy the project's `mypy` config) and add brief comments explaining non-obvious test wiring (such as savepoint rollback hooks or lifespan wrappers).

## FastAPI, async HTTP, and streaming tests
- Use `httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://test")` for async FastAPI route tests—avoid relying on the deprecated `app=` shortcut on `AsyncClient`, and note `ASGITransport` **does not** execute `lifespan` automatically. Wrap app creation with an explicit lifespan manager (such as `asgi-lifespan`) whenever routes depend on `app.state` resources initialized in `lifespan`.
- Use `respx` (with strict matching / unmocked-route failure) to mock outbound `httpx` calls, covering `2xx`, `429`/`5xx` retry backoff, timeouts, malformed JSON, and domain-exception translation.
- Test streaming/SSE endpoints (`fastapi.sse` / `StreamingResponse` per `fastapi.md`) for incremental chunk delivery, keep-alive/error handling, and clean upstream cancellation on client disconnect.
- Assert API boundary contracts explicitly: status codes, RFC 9457 Problem Details fields, `X-Request-ID` echoing/sanitization, and rejection of oversized/malformed payloads (`413`/`422`).
- Use `FastAPI` `app.dependency_overrides` to swap settings, DB sessions, auth context, or external adapters cleanly per test.

## Database, migrations, and concurrency tests
- For fast SQLAlchemy 2.0 async DB tests, bind an `AsyncSession` per test to a connection inside an outer transaction using `join_transaction_mode="create_savepoint"` and roll back the outer transaction in teardown so commits inside services remain isolated without truncating tables.
- Do **not** rely solely on SQLite to validate PostgreSQL behavior: run `integration` tests against real PostgreSQL (Testcontainers or a CI service container) whenever code uses `JSONB`, RLS policies, partial/covering indexes, `FOR UPDATE SKIP LOCKED`, `ON CONFLICT`, `NUMERIC`, `TIMESTAMPTZ`, `COPY`, or transaction-mode pooler quirks.
- Add a migration smoke test verifying a single Alembic head (`alembic heads`), clean `upgrade head` from an empty database, and a reversible `downgrade` → `upgrade head` pass on reversible revisions (`database.md`).
- Test race-sensitive flows explicitly (idempotency keys, duplicate queue/outbox deliveries, optimistic locking conflicts, `Depends(max_concurrency=...)` gates, and `asyncio.TaskGroup` cancellation/`ExceptionGroup` paths).

## Security, tenant-isolation, and observability tests
- Write **negative authorization tests** for every protected endpoint and repository query: unauthenticated (`401`), unauthorized role (`403`), and **cross-tenant / BOLA** access (user/tenant A attempting to read, update, or delete tenant B's IDs must fail closed).
- Cover key attack surfaces where applicable (`security.md`, `pydantic.md`):
  - Mass assignment (`extra_forbidden` or privileged fields left unchanged).
  - SSRF defenses (loopback/private/metadata IPs, IPv4-mapped IPv6, redirect blocking).
  - Path traversal (`../`), symlink rejection, magic-byte upload checks, and archive/size limits.
  - Malformed regex/JSON/float (`NaN`/`Infinity`) inputs and fail-closed `except` branches.
  - CSRF `Origin`/custom-header enforcement and `HttpOnly`/`Secure`/`SameSite` cookie flags.
- Assert **redaction and telemetry hygiene** (`observability.md`): verify secrets, tokens, cookies, and raw payloads never appear in captured logs, `exc.errors(include_input=False, include_url=False)`, or error bodies; verify `request_id` propagates cleanly and `contextvars` do not leak across back-to-back requests.
- Never commit real API keys, PII, or unredacted production payloads inside test fixtures, golden datasets, or recorded HTTP cassettes—use clearly synthetic placeholders.

## Contracts, property-based testing, and fakes
- Prefer narrow **`Protocol`-backed fakes** and in-memory adapters over deep `unittest.mock.patch` chains coupled to internal module paths; when `unittest.mock` is unavoidable, pass `autospec=True` (or `AsyncMock` for coroutines) so signature drift fails tests immediately.
- Run **contract tests** verifying that every test fake satisfies the same behavioral edge cases as its real adapter (error types, pagination, empty results, timeouts), and check OpenAPI/Pydantic/event schema compatibility so breaking public changes are caught early.
- Use **property-based testing** (`Hypothesis`, with explicit example bounds in CI) for parsers, normalizers, serialization round-trips, pagination cursors, financial/numeric invariants, and security sanitizers where hand-picked examples miss edge cases.
- Include lightweight architecture/import-contract tests (for example `import-linter` or targeted AST checks) when enforcing modular boundaries (`architecture.md`).

## GenAI/LLM, ML/GPU, and load testing
- Spend **zero live LLM tokens** in `unit`, `integration`, and `contract` tests by injecting faked or recorded provider adapters (`llm-agents.md`).
- Explicitly test deterministic agent failure modes: stop/finish-reason refusals and truncation, malformed structured-output retry cap, repeated tool-call loop detection, step/token/cost budget cutoffs, checkpoint resume without duplicate side effects (idempotency), and prompt-injection delimiter escaping.
- Keep offline golden evaluation suites under `@pytest.mark.eval`, running cheap deterministic graders before LLM-as-a-judge checks, tracking quality alongside latency/token-cost regressions, and checking pinned rubrics.
- Keep performance/load scenarios (`load` marker) outside unit CI and gate releases against measured p95/p99 latency, error rate, and memory/queue-lag thresholds.

## Coverage, latency, and CI cost efficiency
- Block accidental outbound network calls in `unit` tests (strict `respx` or socket-blocking plugin) so a missing fake fails immediately rather than flaking or hitting real APIs.
- Keep tests **parallel-safe for `pytest-xdist` (`-n auto`)**: no hardcoded temp filenames, fixed TCP ports (use ephemeral port `0`), or shared mutable module state.
- Scope expensive fixtures deliberately: `session` scope for immutable containers, compiled schemas, or loaded model artifacts; `function` scope for mutable state, mocks, and rollback sessions.
- Run **fast-fail stage ordering** (`deployment.md`): `unit` + `contract` first (seconds), then DB/Redis `integration` tests, then `e2e` / container / `eval` / `gpu` jobs only when relevant paths or schedules trigger.
- Measure **branch coverage** (`coverage` / `pytest-cov`) on critical domain, auth, payment, and security modules as a gap-finding signal—do not inflate coverage with assertion-free smoke tests chasing arbitrary 100% line counts.