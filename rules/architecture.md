---
trigger: model_decision
description: 'Apply when designing systems, writing implementation plans or ADRs, defining module boundaries, evolving APIs/schemas, decoupling sync vs. async workflows, or optimizing scalability, multi-tenancy, latency, compute, infrastructure/LLM cost, and fault tolerance.'
---

# Architecture, scalability, and efficiency

## Architectural defaults and modularity
- Default to a **Modular Monolith** with strict internal domain boundaries rather than microservices. Split deployables only when concrete constraints justify distributed ops overhead—such as incompatible hardware footprints (for example GPU inference vs. stateless API), sharply different scaling profiles, security isolation zones, or independent team ownership.
- Combine modular boundaries with **Ports and Adapters (Hexagonal)** inside each module:
  - Keep core domain logic pure and free of framework or vendor imports (HTTP frameworks, ORMs, cloud/LLM SDKs).
  - Isolate external integrations behind narrow `Protocol` ports and **Anti-Corruption Layer (ACL)** adapters so third-party schema or SDK changes never ripple inward.
  - Wire concrete adapters once in a single **composition root** (for example `create_app`, `lifespan`, or worker entrypoint)—never instantiate clients deep inside domain services.
- Enforce **single-owner state**: each database table, vector collection, or state store has one owning module. Other modules interact exclusively through that owner's public service API or domain events—never reach into another module's repository or ORM models.
- Enforce module boundaries mechanically where practical (for example automated import-contract checks such as `import-linter` or architecture tests in CI), not by convention alone.
- Keep web/API processes **stateless** so horizontal scaling works safely. Keep sessions, rate limits, distributed locks, and shared caches in external stores (PostgreSQL, Redis), not local process memory.

## Sync vs. async boundaries and distributed patterns
- Prefer **in-process synchronous/awaitable calls** between modules inside a modular monolith for simple transactional flows. Introduce **queues or domain events** only to decouple lifecycles, smooth traffic spikes, isolate slow/flaky work, or feed specialized workers (such as GPU/ML batching).
- Adopt heavy distributed patterns only when concrete load or correctness invariants require them, and document the trade-off:
  - **CQRS / read replicas:** When read and write traffic shapes or contention diverge sharply.
  - **Event sourcing / sagas:** When full audit-log replay or multi-service compensating transactions are strictly necessary.
  - **Transactional outbox + idempotent inbox:** When a database write and an async event publish must stay consistent without distributed locks. Remember outbox guarantees *at-least-once* delivery—consumers must deduplicate via event IDs or idempotent updates.
- Route unrecoverable poison-pill messages to a **Dead-Letter Queue (DLQ)** with capped retry counts, alerting, and a replay path instead of blocking queue consumers indefinitely.

## Design plan and ADR checklist (non-trivial changes)
Before coding a new subsystem, external integration, or cross-module refactor, state concisely (and record lasting decisions in `docs/adr/NNNN-slug.md` with Context, Decision, Consequences, and Revisit Trigger):
1. **Selected pattern & rejected alternatives:** Why this fits current and near-term scale better than simpler and heavier options.
2. **Module boundaries, ownership & trust zones:** Public contracts (`Protocol` / boundary schemas), state owner, and where untrusted inputs cross into privileged code or external egress.
3. **Hot-path & unit-cost profile:** Expected I/O round trips, algorithmic complexity, memory/GPU footprint, storage growth, and compute/API/token cost per request.
4. **Failure modes, limits & rollout:** End-to-end deadline budget, retry/degradation behavior, idempotency, backward compatibility, and rollback/kill-switch plan.

## Security by architecture and multi-tenancy
- Map **trust boundaries** explicitly (edge/proxy → API → domain → workers/DB/external tools) and apply **least privilege** per component (separate DB roles, scoped credentials, minimal tool permissions) to limit blast radius.
- Enforce **tenant isolation structurally** across every layer: scope queries, cache keys, queue payloads, rate limits, object-storage prefixes, and vector/RAG indexes by verified tenant context—never rely on ad hoc caller filtering.
- Protect against **noisy neighbors** with per-tenant quotas, rate limits, and bounded concurrency/queues so one heavy tenant or burst cannot starve shared capacity.
- For OWASP controls, cryptography, SSRF, and agent-tool defenses, apply `security.md`.

## Latency, tail performance, and compute efficiency
- Separate **interactive latency-sensitive paths** from **throughput-oriented batch/CPU/GPU paths**: offload heavy compute, ML inference, parsing, or slow jobs (typically above a few hundred milliseconds when immediate confirmation is not required) to dedicated queues or worker pools (`python-core.md`, `fastapi.md`).
- For ML/GPU workloads, avoid loading model weights per request or duplicating large models across many API workers. Isolate inference behind dedicated workers or services with model warm-up, explicit batching, and hardware-matched scaling.
- **Eliminate wasted I/O, serialization, and memory:**
  - Parallelize independent awaits with bounded concurrency and explicit deadlines (`python-core.md`).
  - Avoid N+1 queries, `SELECT *`, and unnecessary internal JSON parse/re-serialize hops; project required columns and batch reads/writes.
  - Use **cursor-based pagination** over `OFFSET` on growing datasets, and stream large payloads lazily rather than buffering whole responses in RAM.
  - Precompute/cache stable read-heavy aggregations (materialized views or rollups) instead of recomputing on every request; avoid hot single-row global counters under high write concurrency.
  - Use vectorized engines (NumPy, PyTorch, Polars, SQL) over pure-Python row loops for bulk numeric or tabular transforms.
- **Layer caching deliberately:**
  - Small bounded in-process LRU only for immutable, process-safe lookups (`python-core.md`).
  - Shared cache (Redis) using cache-aside, explicit TTLs, stampede protection (singleflight/request coalescing or jittered TTLs), and a documented invalidation strategy.

## Cost and FinOps discipline
- Optimize for **total cost per completed unit of work**—compute/GPU runtime, idle always-on capacity, managed DB IOPS, cross-AZ/egress traffic, log/trace volume, storage retention, and paid API/LLM calls (`llm-agents.md`).
- Set explicit **retention and lifecycle policies** (log sampling/filtering, DB archival, object-storage TTLs) so telemetry and historical data do not grow unboundedly.
- Enforce **hard spend/rate ceilings** (circuit breakers, per-tenant token/request budgets, capped batch sizes) around paid external APIs and GPU jobs so loops or traffic spikes cannot trigger runaway bills.
- Measure before micro-optimizing: tie structural changes to real bottlenecks (p95/p99 latency, RAM/VRAM, query count, queue lag, or cost per request).

## Resilience, evolution, and graceful operations
- Enforce **explicit bounds everywhere**: pool sizes, queue depths, batch sizes, payload sizes, pagination limits, concurrency caps, and timeouts on every network hop.
- **Prevent retry storms:** retry at **one deliberate layer** only (avoid stacked client + service + gateway + SDK retries), retry only idempotent operations with bounded attempts and exponential backoff + jitter, and propagate a **remaining deadline budget** across chained calls.
- Require **idempotency keys** on retriable write endpoints and external side effects. Use **circuit breakers** and **bulkheads** (isolated pools/semaphores per upstream), and define **load-shedding** priority so non-critical work degrades first under overload.
- Use **time safely**: `time.monotonic()` for elapsed durations, timeouts, and backoff; UTC wall-clock timestamps (`datetime.now(UTC)`) for persisted events and logs—never assume wall-clock ordering across nodes.
- Support **zero-downtime evolution**: apply **expand-and-contract** changes for DB schemas, queues, and APIs so old and new versions coexist during rolling deploys; version external APIs and event schemas explicitly.
- Put risky changes, new algorithms, or model swaps behind **feature flags / kill switches** for instant rollback without redeploying.
- Drain **gracefully on `SIGTERM`**: stop accepting new traffic/jobs, allow in-flight work to finish or checkpoint within the shutdown budget, flush telemetry buffers, and close pools (`deployment.md`).