---
trigger: model_decision
description: 'Apply when creating or changing FastAPI apps, routers, endpoints, dependencies, async-only ecosystem packages, security, middleware, structlog logging, OpenTelemetry, lifespan startup/shutdown, SSE streaming, outbound httpx calls, or ASGI runtime flags.'
---

# FastAPI, security, and observability

## Async-only ecosystem
- Install and use **async-native** packages for every I/O layer—never add sync-only libraries to a FastAPI service:
  - **HTTP clients:** `httpx` (`AsyncClient`) instead of `requests` or `urllib3`.
  - **Databases & ORMs:** `sqlalchemy[asyncio]` with `asyncpg` (default for raw throughput) or `psycopg` v3 (`AsyncConnection` when sharing sync/COPY features), `asyncmy` for MySQL, or `aiosqlite` for local SQLite—never `psycopg2` or sync `sqlite3`.
  - **Cache & queues:** `redis` (`redis.asyncio`) instead of sync Redis clients.
  - **Filesystem I/O:** `anyio.Path` or `aiofiles` instead of blocking `open()` or `pathlib.Path.read_text()` inside async routes.
- Before adding any third-party SDK, verify native `async`/`await` support. If an unavoidable SDK is sync-only, ask before installing and isolate every call behind `asyncio.to_thread`.

## App factory, limits, and lifespan
- Build the app in a `create_app(settings: Settings) -> FastAPI` factory (targeting FastAPI 0.168+ / Python 3.11+ patterns; adjust flags if the repo pins an older FastAPI minor). Mount domain `APIRouter` modules under `/api/v1`.
- Never pass `root_path` to `FastAPI(...)` (deprecated in 0.146+); pass `--root-path` to `fastapi run` or `uvicorn` instead.
- Set explicit request size bounds on `FastAPI(...)`, routers, or upload routes—without them, bodies remain unlimited:
  - `max_body_size` (bytes, returns `413`; note middleware reading the body uses the app-level limit).
  - `form_limits` (`max_fields`, `max_files`, `max_part_size` for text fields, returns `400`).
- Keep endpoints thin: validate via Pydantic, delegate domain logic to services, and declare an explicit `response_model` (or concrete return annotation) and `status_code` on every endpoint so internal/ORM fields never leak.
- Manage shared resources (`httpx.AsyncClient`, async DB engine, Redis pool, LLM clients) in an `@asynccontextmanager` `lifespan` using `contextlib.AsyncExitStack` (attached to `app.state`) or `Depends(..., scope="lifespan")`—never `@app.on_event` or module-level singletons. Size DB pools per worker process conservatively (for example, `pool_size` + `max_overflow` budgeted across total workers/replicas, or fronted by PgBouncer).

## Dependencies and concurrency
- Define reusable `Annotated[..., Depends(...)]` aliases (for example `SessionDep`, `SettingsDep`, `CurrentUserDep`) in a shared `dependencies.py` module rather than repeating `= Depends(...)` in signatures.
- Use `async def` yield dependencies for per-request resources, committing on success and rolling back on error before cleanup.
- Use `Depends(..., scope="function")` on DB/session yield dependencies in streaming routes so connections release *before* the response stream finishes, rather than holding pool slots open for the entire stream.
- When using `Depends(..., max_concurrency=N)` (0.163+):
  - Reuse a single `Depends()` object via an `Annotated` alias—fresh `Depends()` calls create separate gates.
  - Remember the cap is per worker process and per event loop (not cluster-wide), and acquire multiple limited yield dependencies in a consistent global order to avoid deadlocks.
  - Do not rely on it to protect downstream APIs shared with queue workers, CLIs, or `BackgroundTasks`; enforce semaphores at the shared client too.

## Production security
- Disable interactive docs in production (`docs_url=None`, `redoc_url=None`, `openapi_url=None`) unless the API is intentionally public.
- Rely on FastAPI's `strict_content_type=True` default (0.132+) to block CSRF JSON posts sent as `text/plain` or without `Content-Type`, and never wrap request bodies in Pydantic's `Json[T]` (which bypasses that check).
- Enforce **object-level authorization (BOLA)** inside reusable dependencies on every ID-based route (verify ownership/tenant scope in the query, not just authentication).
- For JWT/token auth: explicitly pin `algorithms=[...]` on decode, keep access tokens short-lived (typically 15–30 min), store refresh tokens in `HttpOnly`, `Secure`, `SameSite=Lax`/`Strict` cookies, return generic `401` errors (no user enumeration), and verify static keys/webhook HMACs with `hmac.compare_digest`.
- Protect cookie-authenticated and bodyless state-changing endpoints against CSRF via `Origin`/custom-header validation (or same-origin reverse proxying).
- Add `TrustedHostMiddleware` with explicit `allowed_hosts` and `CORSMiddleware` with explicit `allow_origins`, `allow_methods`, and `allow_headers` from settings (never `allow_origins=["*"]` with `allow_credentials=True`).
- Inject baseline security headers via pure ASGI middleware: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Strict-Transport-Security` (over HTTPS), `Content-Security-Policy` (strict policy for API/HTML responses, e.g. `default-src 'none'; frame-ancestors 'none'` for JSON APIs), and `Cache-Control: no-store` on authenticated responses.
- Enforce rate limiting on public, auth, and expensive AI endpoints (backed by Redis when horizontally scaled), and validate/allowlist schemes, hosts, and resolved IPs before passing user-influenced URLs to `httpx` (SSRF defense). Note that with `convert_underscores=True` (default in 0.136.3+), headers containing underscores are rejected.

## Middleware stack and ordering
- Write custom middleware as pure ASGI callables (`async def __call__(self, scope, receive, send)`), never `BaseHTTPMiddleware` (breaks streaming behavior, hurts throughput, and obscures tracebacks).
- FastAPI applies middleware in LIFO order (**last** added runs **first** on incoming requests). Register from innermost to outermost:
  1. `GZipMiddleware` (Starlette's `DEFAULT_EXCLUDED_CONTENT_TYPES` already excludes `text/event-stream`, `application/grpc`, and `video/*`; extend it rather than replacing it if adding exclusions).
  2. Request context, `X-Request-ID`, and canonical `structlog` access logger (`StructlogRequestMiddleware`).
  3. Security headers ASGI middleware.
  4. `CORSMiddleware`.
  5. `TrustedHostMiddleware` (outermost).

## Logging, structlog, and OpenTelemetry
- Configure `structlog` once at startup with `merge_contextvars`, `add_log_level`, `TimeStamper(fmt="iso", utc=True)`, `dict_tracebacks`, and `cache_logger_on_first_use=True`. Render JSON in staging/production and `ConsoleRenderer` locally; terminate the `structlog` chain with `ProcessorFormatter.wrap_for_formatter` and route stdlib `logging` (including `uvicorn.error` and third-party libraries) through `structlog.stdlib.ProcessorFormatter` (`foreign_pre_chain`).
- Emit JSON logs to `stdout` with `PYTHONUNBUFFERED=1` in containers (never blocking disk writes on the event loop). Disable `uvicorn.access` (`--no-access-log`) and emit one wide canonical `http_request` event per request with `request_id`, `method`, `route`, `status_code`, `duration_ms`, and `client_ip`.
- In the ASGI request middleware, call `structlog.contextvars.clear_contextvars()` at request start, validate incoming `X-Request-ID` against `^[A-Za-z0-9._-]{8,64}$` (generate a new UUIDv4 if missing/invalid to prevent log injection), bind `request_id`, and echo it in response headers.
- Use FastAPI's native OpenTelemetry support (`0.142+`; auto-export requires `FASTAPI_OTEL_AUTO_CONFIGURE=true` in `0.143+`): pass `telemetry={"exclude": lambda scope: scope["path"] == "/health"}` to skip health-check noise, never double-configure exporters alongside OpenTelemetry contrib/Logfire/Sentry, and disable or redact exception logs (`"logs": False` or log processors) if they could leak secrets or PII.
- Never log `Authorization` headers, cookies, API keys, passwords, tokens, or raw request payloads containing PII.

## Outbound HTTP with httpx
- Share one `httpx.AsyncClient` per upstream service across the app lifecycle for connection/TLS pooling—never create a client inside a route or loop.
- Set explicit `httpx.Timeout` (connect/read/write/pool), `httpx.Limits`, and `base_url` per service.
- Use `async with client.stream(...)` for streaming reads; if using manual `client.send(req, stream=True)` with `StreamingResponse`, attach `BackgroundTask(response.aclose)` so connections never leak.
- Call `response.raise_for_status()` and translate `httpx.HTTPStatusError` and `httpx.RequestError` into domain exceptions at the integration boundary.
- Retry only idempotent requests (`GET`, `HEAD`, `OPTIONS`, or requests carrying `Idempotency-Key`) on transient `429`/`502`/`503`/`504` or transport errors using `tenacity` with bounded attempts and exponential backoff with jitter.

## Errors, streaming, and runtime
- Map domain exceptions to RFC 9457 Problem Details (`application/problem+json`) with `type`, `title`, `status`, `detail`, and `request_id`. Catch unhandled `Exception` at the outermost boundary, log with traceback, and return a generic `500` Problem Details payload without leaking traces, SQL, or internal hostnames.
- For routes streaming raw uploads via `request.stream()`, write chunks to a temporary `.part` file and atomically rename only after completion, because `max_body_size` raises `413` mid-stream after earlier chunks have been read.
- Use `async def` for async I/O routes; reserve `def` strictly for unavoidable sync/blocking libraries (FastAPI offloads them to its threadpool).
- Stream Server-Sent Events using native `from fastapi.sse import EventSourceResponse, ServerSentEvent` (`0.135+`), which sets `X-Accel-Buffering: no`, supports keep-alive pings, and handles `GET`/`POST` (including MCP-style streams). Declare typed return annotations (`-> AsyncIterable[Item]` or `-> AsyncIterable[ServerSentEvent]`) to enable Rust-side Pydantic serialization, and ensure upstream generation stops cleanly on client disconnect/cancellation (for custom `StreamingResponse`, poll `await request.is_disconnected()`).
- Use `BackgroundTasks` only for brief, best-effort post-response work; offload durable, slow, or retryable jobs to an external queue (`architecture.md`).
- Expose `/health` (shallow liveness returning `200`, zero external I/O) and `/ready` (readiness checking critical dependencies under `asyncio.timeout(2.0)`, returning `503` on failure).
- Production serving: run `uvicorn[standard]` (`uvloop` + `httptools` on Linux) or `fastapi run` with `--no-access-log`, `--timeout-graceful-shutdown`, and never `--reload`. Run one process per container on orchestrated platforms (scale via replicas) or `--workers N` sized to RAM and DB pools on VMs (if using Gunicorn, use `uvicorn-worker`, not deprecated `uvicorn.workers`). Restrict `--proxy-headers` with explicit `--forwarded-allow-ips` pointing only to trusted reverse proxies (or `*` only behind a private Unix socket).