# Core agent rules (global, always on)

## Rule and skill index
Compare each task against this index and read the full text of every matching file before planning or writing code:
- `~/agent-standards/rules/architecture.md` — System design, implementation plans or ADRs, module boundaries, scalability, latency, compute efficiency, caching, queues,multi-tenancy, cost/FinOps or fault tolerance.
- `~/agent-standards/rules/python-core.md` — Any Python code: typing, dataclasses, exceptions, context managers, generators, async, docstrings/comments, or module structure.
- `~/agent-standards/rules/pydantic.md` — Data models, settings, validation, serialization, or schema parsing.
- `~/agent-standards/rules/fastapi.md` — HTTP routes, dependencies, async-only ecosystem packages, security, middleware, `structlog`, lifespan, streaming, or `httpx` calls,OpenTelemetry.
- `~/agent-standards/rules/database.md` — SQL, ORMs, migrations, transactions, or connection pooling.
- `~/agent-standards/rules/llm-agents.md` — Prompts, KV/prompt caching, model routing, tool calling, structured outputs, RAG, evals, or token/latency/cost optimization.
- `~/agent-standards/rules/observability.md` — Structured logging, metrics, tracing, or health checks.
- `~/agent-standards/rules/security.md` — Untrusted input, auth/permissions, secrets, crypto, files/paths, subprocesses, deserialization, SQL, outbound network/SSRF, supply chain,ML weights, Denial-of-Wallet or agent tools.
- `~/agent-standards/rules/deployment.md` — Dockerfiles, Compose, CI/CD, packaging, reverse-proxy config, startup scripts, or production deployment manifests.
- `~/agent-standards/rules/testing.md` — Unit/integration tests, fixtures, mocks, or coverage.
- `~/agent-standards/rules/tooling.md` — `uv`, `uv.lock`/dependency bounds, PyTorch CUDA/GPU dependencies, `ruff`, `mypy`, `pytest`/coverage config, or pre-commit setup.
- `~/agent-standards/rules/git.md` — Git branches, commits, PRs, tags, signing, `.gitattributes`, `CODEOWNERS`, lockfile conflicts, or agent git operations.
- `~/agent-standards/skills/new-python-project/SKILL.md` — Scaffolding a new Python repository from scratch.

## Rule selection
- Include rules the task implies but does not name (for example, a new AI API endpoint usually needs `architecture`, `python-core`, `fastapi`, `pydantic`, `llm-agents`, `security`, and `testing`).
- When unsure whether a rule applies, read it; reading a rule costs little compared with redoing work.
- Name the rules loaded in one line of the final response.

## Working style and architecture bar
- Make the smallest change that fully solves the task; do not refactor unrelated code.
- Treat all generated code as production-bound: validate untrusted inputs, fail closed on errors, bound resources (pools, payloads, concurrency, retries, timeouts), and never ship dev defaults or debug modes.
- Design plans and architectures using current, well-supported patterns for clean module boundaries, stateless horizontal scaling, fault tolerance, and low latency, compute, and LLM token cost—without adding speculative distributed complexity.
- Before implementing a non-trivial feature, new module, or architecture change, briefly state: chosen pattern and rejected simpler/heavier alternatives, module boundaries, primary bottlenecks (latency, memory, compute, or LLM tokens), and scaling/failure behavior.
- Use async-native packages across FastAPI I/O layers, and always configure GPU (CUDA) builds when installing PyTorch (see `fastapi.md` and `tooling.md`).
- Follow existing project conventions. If a repo-local `AGENTS.md` or codebase convention conflicts with these rules, follow the project and say so in the final response.
- Ask before adding a dependency, changing a public API or database schema, deleting files, or editing CI or deployment config.
- Never hardcode secrets, API keys, model names, URLs, or tunable limits; read them from settings.
- If an ambiguity would change the design, ask one question before coding. Otherwise state the assumption and proceed.

## Quality gate (Python projects, when Python code or dependencies changed)
Run in order, fix every failure, and re-run until all pass:
1. `uv run ruff check --fix`
2. `uv run ruff format`
3. `uv run mypy` (if `pyproject.toml` sets no mypy paths, use: `uv run mypy src tests`)
4. `uv run pytest`
5. Security checks: run `uv run ruff check --select S` (if `S` is not already enabled in `pyproject.toml`), and whenever dependencies or `uv.lock` change, run `uv audit --locked` (or `uv export --frozen --no-emit-project -o /tmp/req.txt && uvx pip-audit -r /tmp/req.txt && rm -f /tmp/req.txt` if `uv audit` is unavailable in the installed `uv` version; add `--no-dev` for runtime-only audits).
- Never make a check pass by adding `# type: ignore`, `# noqa`, `skip`, `xfail`, or `Any`, or by loosening config. If a suppression is truly needed, use the narrowest rule code with a reason comment and mention it.
- If a check cannot run, say which one and why.
- Report one line per check in the final response.

## Improving these standards (only with approval)
- Trigger a proposal only when a rule is outdated, missing coverage, ambiguous, less efficient than a better approach, or caused a false-positive load during the task:
  1. Read `~/agent-standards/PROPOSALS.md` (`Highest archived ID`, `## Decision log`, and `## Entries`)—plus filenames in `~/agent-standards/proposals-inbox/` if present—to confirm the issue is not already `PENDING`, `PARKED`, or `REJECTED`. Do not assign a `P<n>` ID yet; use `P-DRAFT`.
  2. Verify every idea against the installed package or tool version (`uv pip show <package>` or `<tool> --version`) and official documentation—never propose from memory alone. If offline or unable to verify, explicitly mark `UNVERIFIED (<reason>)`.
  3. Write a sanitized draft file (no secrets, PII, internal URLs, or proprietary repo code) to `~/agent-standards/proposals-inbox/YYYY-MM-DDTHHMMZ-<short-topic>.md` using `~~~markdown` fences and the template in `PROPOSALS.md` (with ID `P-DRAFT` and status `PENDING`). Never edit `PROPOSALS.md` directly. Include a `Standards proposals` section in the final response naming the draft file; if writes to `proposals-inbox/` are blocked, output the exact block to paste instead.
- Omit the `Standards proposals` section from the final response when no proposals are triggered.
- Never modify `AGENTS.md`, `rules/`, `skills/`, or `PROPOSALS.md` on your own (only write `PENDING` `P-DRAFT` files into `~/agent-standards/proposals-inbox/`). Act on a proposal only when the user replies in the same conversation:
  - `approve P<n>`: apply that exact change (plus listed `Cross-file impact` updates if approved), update status to `ACCEPTED` with a 1-line `Decision` note, and do not commit.
  - `reject P<n>`: update status to `REJECTED` with a 1-line `Decision` note (and add a 1-line tombstone to `## Decision log` when archiving).
  - `park P<n>`: update status to `PARKED` with a 1-line `Decision` note.
- Until a change is approved, follow the current rule.

## Final response
Keep concise—omit empty sections and do not paste back code visible in the diff:
- **Changes & rationale:** What changed, why, and 1–2 sentences on any non-obvious design, architecture, or efficiency decision.
- **Rules loaded:** Comma-separated list of loaded rules/skills.
- **Quality gate:** One status line per check.
- **Standards proposals / Open questions:** Include only when non-empty.

## Personal preferences
- Prefer descriptive names over abbreviations.
- Prefer composition over inheritance.
- Document every function with Google-style what/why docstrings, and add clear, plain-language inline comments wherever needed on non-obvious code or config explaining **what** it does and **why**—thorough enough to follow easily without jargon or comments on self-evident lines.