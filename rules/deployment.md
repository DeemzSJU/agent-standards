---
trigger: model_decision
description: 'Apply when creating or editing Dockerfiles, .dockerignore, Compose files, CI/CD pipelines, reverse-proxy/Nginx configs, container/orchestrator manifests, startup scripts, GPU/ML image builds, or production deployment config.'
---

# Production deployability, CI/CD, and container hardening

## Multi-stage container builds (Docker + uv)
- Use multi-stage builds with minimal official base images (such as `python:*-slim` or distroless for CPU services). Pin base images, build tools, and copied `uv` binaries to specific versions or SHA256 digests—never `:latest`.
- Separate **dependency layers from source layers** for cache speed and rebuild cost:
  1. Set `UV_LINK_MODE=copy` (avoids cross-layer hardlink overhead/warnings), `UV_NO_DEV=1`, and `UV_COMPILE_BYTECODE=1` (speeds container cold starts).
  2. Copy only `pyproject.toml`, `uv.lock`, and required metadata first; run `uv sync --locked --no-install-project` using a BuildKit cache mount (`--mount=type=cache,target=/root/.cache/uv`).
  3. Copy application source and run the final `uv sync --locked --no-editable` (skip `--no-editable` / project install only when `package = false` is set for non-packaged apps).
- Use BuildKit secret mounts (`--mount=type=secret`) when pulling from private registries—never bake tokens, credentials, or `.env` files into `ENV`, `ARG`, or image layers.
- Exclude `.venv`, `.env*`, `.git`, `tests`, caches, docs, notebooks, and local artifacts via a strict `.dockerignore`.
- Keep **GPU/CUDA inference images separate** from lean CPU API images: use runtime-only CUDA base images (not bloated `devel` images unless compiling kernels), match driver/runtime compatibility (`tooling.md`), and mount or pull large checksum-verified model weights from versioned object storage rather than baking gigabytes into image layers or downloading at container startup.
- **Layer heavy ML dependencies separately** so app deploys stay fast:
  - In single-repo GPU builds, install heavy extras first (`uv sync --locked --no-dev --extra cuda --no-install-project`) before regular app deps and source so cached CUDA layers stay warm across code changes.
  - For high-churn ML repos, publish a versioned internal **ML runtime base image** (CUDA runtime + locked heavy deps, rebuilt only when `gpu` lockfile deps change) and install lightweight app deps/code on top with `--inexact` (trade-off: rebuild the base image when removing heavy packages so stale libraries do not linger).

## Runtime hardening and filesystem hygiene
- Create and run as an explicit non-root numeric UID/GID (for example `10001:10001`), drop all unnecessary Linux capabilities (`cap_drop: [ALL]`), enable `no-new-privileges` and a default **seccomp profile** (`RuntimeDefault`), and avoid `privileged: true` or mounting `/var/run/docker.sock` inside app containers.
- Prefer **read-only root filesystems** with explicit writable `tmpfs` mounts (for example `/tmp`), and redirect library caches (`HOME`, Hugging Face/Matplotlib/Numba cache paths) to writable mounts when dependencies write to disk.
- Set `PYTHONUNBUFFERED=1` so structured JSON logs flush immediately to `stdout`/`stderr`, and `PYTHONDONTWRITEBYTECODE=1` alongside build-time bytecode compilation so runtime never tries to write `.pyc` files to read-only layers.
- Never persist user uploads, session files, or production SQLite databases on container writable layers; store state in managed databases, Redis, or object storage (`architecture.md`).
- Expose only required service ports. In Docker Compose deployments, isolate databases, caches, queues, and internal workers on private networks (never bind DB/Redis ports to `0.0.0.0` in production), set restart policies, use `depends_on` with `condition: service_healthy`, and bound container log disk usage with rotation limits (`max-size`, `max-file`).

## Lifecycle, probes, migrations, and zero-downtime rollout
- Use **exec-form** `CMD`/`ENTRYPOINT` (never shell form, which swallows signals as PID 1), or run an init shim (such as `tini` / `init: true`) when spawning child subprocesses, so `SIGTERM` reaches the app cleanly.
- Choreograph **graceful shutdown**: give orchestrator deregistration time (for example a brief `preStop` sleep where needed), set `terminationGracePeriodSeconds` / `stop_grace_period` strictly above the app's `--timeout-graceful-shutdown`, stop accepting new work/jobs first, drain in-flight requests, flush telemetry, and then close pools (`architecture.md`, `fastapi.md`).
- Configure distinct probes:
  - **Startup probe** for slow-starting ML/GPU or cache-warming containers so liveness does not restart them mid-load.
  - **Liveness (`/health`)** checking only process responsiveness (zero external I/O).
  - **Readiness (`/ready`)** checking critical dependencies before routing traffic.
- Validate required configuration and secrets at boot (`pydantic.md`) so missing or insecure production settings exit non-zero immediately rather than failing on the first user request.
- Run **database migrations as a separate one-shot pre-deploy job**—never inside app container startup where multiple replicas race on DDL. Pair schema changes with expand-and-contract rollouts (`architecture.md`) so old and new replicas coexist safely during rolling deploys.
- Define clear rollout strategies (rolling update with readiness gates, or canary/blue-green for high-risk changes—plus shadow/canary rollouts for LLM prompt/model changes per `llm-agents.md`) with automated rollback criteria tied to error rate, p95/p99 latency, and readiness failures. Maintain an executable runbook for emergency secret rotation and feature-flag kill switches.

## Reverse proxy, TLS, and edge alignment
- Terminate TLS at the edge proxy or load balancer using modern protocols (TLS 1.2/1.3) and HSTS, redirecting HTTP to HTTPS. Consider **same-origin reverse proxying** (routing web UI and `/api` behind one origin) to eliminate unnecessary CORS preflight latency and cross-site cookie complexity.
- Configure the edge proxy to **overwrite or strip untrusted client `X-Forwarded-For` / `X-Forwarded-Proto` headers** and align the app's `--forwarded-allow-ips` strictly to proxy IPs (`fastapi.md`) so rate limits, audit logs, and secure-cookie flags cannot be spoofed.
- Match proxy body limits (for example Nginx `client_max_body_size`) with FastAPI `max_body_size` (`fastapi.md`) so oversized payloads fail fast at the edge before consuming app memory.
- For SSE/LLM streaming routes, disable proxy buffering (for example `proxy_buffering off` / honoring `X-Accel-Buffering: no`) and tune proxy read/send timeouts above stream keep-alive and LLM generation limits.

## CI/CD pipeline architecture and supply-chain security
- **Build once, promote everywhere:** build an immutable image digest once per commit and promote that exact digest across staging and production (injecting environment config/secrets at runtime via mounted files or secret managers, never rebuilding per environment).
- Structure branch-based promotions cleanly (PR checks → staging deploy/smoke → protected production approval/rollout) using reusable workflow definitions across services.
- **Fast-fail stage ordering (minimizing CI time and cost):** run cheap static checks first (`ruff`, `mypy`, secret scan, SAST, dependency audit via `uv audit --locked` preview if available or `pip-audit`, unit tests) before heavier integration tests, Docker builds, GPU jobs, or live LLM eval suites. Use dependency caching, path filters, and cancel-in-progress concurrency for superseded PR runs.
- **Harden CI runners and workflows:**
  - Pin third-party CI actions/plugins by **full commit SHA**, not mutable tags.
  - Set least-privilege workflow permissions (`contents: read` by default; grant write/OIDC scopes per job only).
  - Use short-lived **OIDC federation** for cloud/registry auth instead of long-lived static cloud keys.
  - Never run untrusted pull-request code with access to repository secrets (avoid unsafe `pull_request_target` checkouts).
- Scan built container images in CI (for example Trivy or Grype), failing on fixable critical/high vulnerabilities (track unavoidable exceptions in a time-boxed file with owner and expiry—never permanent ignores); generate and attach an **SBOM** (for Python dependencies, `uv export --frozen --no-dev --format cyclonedx1.5` emits CycloneDX 1.5 natively from `uv.lock` on `uv 0.13.7+`; pair with container scanning for OS layers), sign images with provenance attestations (for example Cosign/SLSA), and **verify signatures at admission/deploy time**. Upload `uv audit --locked --output-format sarif` results when supported by the installed `uv` (`tooling.md`).

## Scalability and compute cost efficiency
- On orchestrated platforms, run **one app process per container** and scale horizontally via replicas (`fastapi.md`); use multi-worker process counts only on dedicated VMs sized to RAM and DB pool limits.
- Set explicit memory `requests` and `limits` to prevent OOM eviction storms and noisy neighbors; tune CPU limits thoughtfully for latency-sensitive async Python services to avoid severe CFS throttling.
- Autoscale I/O-bound APIs and LLM proxies on **request concurrency or latency**, and workers on **queue lag/depth**—not CPU utilization alone. Add disruption budgets so maintenance or scale-downs keep minimum serving capacity online.
- Build multi-arch images (`linux/amd64` and `linux/arm64`) where dependencies allow so workloads can run on lower-cost ARM64 compute when available.
- Right-size idle GPU/worker capacity (scale-to-zero or scheduled pools for non-interactive batch/training jobs where cold-start latency is acceptable), and avoid duplicating bulky shared caches or full CUDA layers across unrelated services.
- Put boilerplate Dockerfile/Compose/workflow templates inside `skills/` rather than duplicating long snippets in this rule file.