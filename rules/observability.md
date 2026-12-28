---
trigger: model_decision
description: 'Apply when configuring or editing structured logging (structlog/stdlib), OpenTelemetry tracing/metrics, OTLP exporters, correlation IDs, wide canonical events, log redaction, multiprocessing/worker logging, SLO/burn-rate alerting, dashboards, or GenAI/ML telemetry.'
---

# Observability, telemetry, and alerting

## Architecture and modularity
- Centralize logging, tracing, metrics, and redaction setup in one `observability` module and initialize it **once** at each composition root (app factory, CLI entrypoint, queue worker entrypoint, and subprocess initializer)—never configure handlers or exporters inside domain modules.
- Instrument domain and service code strictly against **vendor-neutral OpenTelemetry APIs** and `structlog`, exporting over **OTLP** so backends (Grafana/Tempo/Loki, Jaeger, Datadog, Langfuse, etc.) can swap via config without code changes.
- Avoid duplicating sibling rules: HTTP ASGI middleware, `X-Request-ID` validation, `uvicorn.access` suppression, and FastAPI native OpenTelemetry wiring live in `fastapi.md`; GenAI cost/eval metrics live in `llm-agents.md`; audit-event requirements and rate-limited failure logging live in `security.md`.
- Keep telemetry **fail-safe**: collector outages, exporter timeouts, or full export queues must drop diagnostic telemetry with an internal counter/warning rather than crashing, blocking, or OOMing application traffic.

## Unified structured logging (`structlog` + stdlib)
- Route both `structlog` and stdlib `logging` (including third-party libraries and `uvicorn.error`) through `structlog.stdlib.ProcessorFormatter` (`foreign_pre_chain` + `ProcessorFormatter.wrap_for_formatter`) so every log line shares one consistent schema.
- Build the shared processor chain with `merge_contextvars`, `add_log_level`, `TimeStamper(fmt="iso", utc=True)`, redaction, active OpenTelemetry `trace_id`/`span_id` injection, and structured exception formatting. Enable `cache_logger_on_first_use=True` for lower hot-path overhead.
- Use `JSONRenderer` in staging/production and `ConsoleRenderer` in local development (sanitize CR/LF control characters in any non-JSON sink). In stdlib logging calls, keep lazy `%s` formatting (`logger.info("id=%s", item_id)`); in `structlog`, pass structured keyword fields (`logger.info("order_created", order_id=order_id)`).
- **Non-blocking output topologies:**
  - **Containers / cloud (default):** emit JSON lines to `stdout`/`stderr` with `PYTHONUNBUFFERED=1` (`deployment.md`) and let the platform collector ship them—avoid direct disk writes on the async event loop.
  - **Local/VM file rotation (when required):** route log records through stdlib `QueueHandler` and a background `QueueListener` writing to rotating files, using a bounded queue (defining drop policy for low-severity diagnostic records if the writer stalls) and calling `listener.stop()` during graceful shutdown so buffered records flush.
- **Multiprocessing and context isolation:**
  - `ProcessPoolExecutor` workers do not inherit parent `structlog` config or `contextvars`. Always pass a dedicated `initializer` that configures logging per worker process, and pass explicit correlation IDs (`request_id`, `tenant_id`, trace context) into submitted jobs.
  - Call `structlog.contextvars.clear_contextvars()` at the start (or in a `finally` block) of every request, queue message, and scheduled job so tenant or request context never leaks across pooled workers.
  - Inject scoped bound loggers (for example carrying `tenant_id` or agent/workflow node name) via dependencies or adapters rather than mutating global state.
- **Log levels and signal-to-noise:**
  - Emit **one wide canonical log event** per logical unit of work (HTTP request, queue job, batch run, or agent execution) containing key identifiers, route/job name, outcome/status, duration (`time.monotonic()`), retry count, and domain counters—instead of scattering many partial `INFO` lines across layers.
  - Log **exceptions once** at the boundary that handles or translates them (never log-and-re-raise at every intermediate frame). Reserve `WARNING` for recoverable anomalies/fallbacks, `ERROR` for failed operations requiring attention, and keep `DEBUG` disabled by default in production.

## Distributed tracing and correlation
- Propagate **W3C Trace Context** (`traceparent`, `tracestate`) across every boundary: outbound `httpx` calls, async task boundaries, queue/outbox message headers, and background workers—so one `trace_id` connects edge → API → DB → queue → external/LLM calls.
- Avoid **double instrumentation**: when using framework-native OpenTelemetry (for example FastAPI native telemetry in `fastapi.md`), do not stack redundant auto-instrumentation middleware over the same layer.
- Use parameterized, low-cardinality **span names** (for example `GET /api/v1/items/{item_id}` or `db.query.orders`)—never raw URLs with IDs, SQL literals, or user strings.
- Configure `BatchSpanProcessor` with bounded queue sizes, batch sizes, and export timeouts, and call `force_flush()` / `shutdown()` on `SIGTERM` before closing process resources (`architecture.md`, `deployment.md`).
- For ML/GPU and LLM spans, follow the current pinned OpenTelemetry semantic conventions (note GenAI attribute conventions evolve frequently—verify against installed packages) and record model version, prompt version, step/node name, queue wait time, batch size, token counts, and finish reason (`llm-agents.md`).

## Metrics and cardinality discipline
- Emit core signals using **RED** (Rate, Errors, Duration) for APIs, workers, and external/LLM tools, and **USE** (Utilization, Saturation, Errors) for pools, queues, CPUs, RAM, and GPUs (VRAM, queue depth, batch fill).
- Enforce **strict low-cardinality metric labels**: allow only bounded sets (HTTP method, route template, status class, job type, model tier, error category). **Never** attach unbounded values (`user_id`, `request_id`, `order_id`, raw URLs, email addresses, stack traces, or prompt text) as metric labels—keep high-cardinality attributes inside logs and sampled traces instead.
- Keep `tenant_id` out of high-cardinality Prometheus/metric labels unless the tenant set is small and explicitly bounded.
- Define **explicit histogram buckets** aligned to real latency SLO thresholds (avoid huge default bucket arrays across many label dimensions that multiply time-series storage costs).
- Also track business/cost counters alongside infrastructure metrics: completed jobs, fallback/retry rates, DLQ depth, cache hit rates, and unit cost/token totals (`llm-agents.md`).

## Security, privacy, and audit separation
- Apply a **centralized redaction processor** (case-insensitive key matching for `authorization`, `cookie`, `password`, `secret`, `token`, `api_key`, plus header/credential patterns) **and** prefer explicit allowlists of safe fields over dumping raw request/response dicts.
- Disable **local-variable capture** in traceback formatters in production so function locals holding secrets, credentials, or PII never enter log records (`field(repr=False)` on sensitive dataclasses per `python-core.md`).
- Never log or trace raw passwords, tokens, full PII payloads, raw LLM prompts, retrieved private documents, embeddings, or completions in production by default; gate diagnostic payload inspection behind explicit opt-in, strict sampling, and pre-export redaction.
- Separate **security/compliance audit logs** (auth events, permission denials, admin/billing mutations per `security.md`) from diagnostic telemetry so sampling, debug filters, or log rate-limiters never silently drop required audit records.
- Authenticate and encrypt OTLP egress (`TLS` + least-privilege credentials via secret manager/settings), and scope observability dashboards/backends by team or environment to avoid cross-tenant leakage.

## Cost, sampling, and latency efficiency
- Exclude healthy liveness/readiness probes (`/health`, `/ready`), static assets, and redundant internal chatter from `INFO` logs and exported traces.
- Use deliberate **sampling** as traffic scales: head-based deterministic sampling for predictable high-volume services, or **tail-based sampling** in an OpenTelemetry Collector to retain errors and slow tail traces while aggressively sampling routine healthy traffic.
- Cap attribute string lengths, span event counts, and stack-frame verbosity to keep export CPU, network egress, and storage bills bounded.
- Rate-limit or aggregate repetitive error/probe logs (for example bot floods or upstream outages per `security.md`) to prevent log-volume billing spikes and collector saturation.
- Set tiered **retention policies** (`architecture.md`): short hot retention for high-volume debug/raw traces, longer retention for aggregated metrics, SLO history, and required audit logs.

## SLOs, health checks, and actionable alerting
- For HTTP services, expose shallow `/health` and dependency-checking `/ready` (`fastapi.md`, `deployment.md`). For non-HTTP queue/batch workers, emit a periodic heartbeat metric or timestamped readiness signal (and track time-since-last-success) so silent hangs are caught.
- Tie alerts to **user-impacting symptoms and SLO burn rates** (availability, p95/p99 latency, error-budget exhaustion, queue lag age, DLQ growth, readiness failures, GPU/memory saturation, or spend-ceiling trips)—avoid noisy alerts on transient single spikes or raw CPU alone.
- Route alerts by severity (page only for actionable, urgent impact; ticket/dashboard for degraded headroom), include environment/service metadata and a runbook link, and group/deduplicate alert bursts so on-call responders receive clear root signals.
- Always document `service.name`, `service.version`, and `deployment.environment` resource attributes consistently across logs, metrics, and traces so deployments and regressions correlate cleanly.