---
trigger: model_decision
description: 'Apply when building or modifying LLM calls, prompts/templates, KV or prompt caching, model routing, workflows or agent graphs, MCP/tool calling, structured outputs, RAG/embeddings, evals, tracing, safety guardrails, or token/latency/cost optimization.'
---

# LLM systems, agents, and token efficiency

## Architecture and modularity
- **Workflow first, agent second:** Default to deterministic code and explicit typed state machines or graphs for known control flow. Reserve open-ended tool-calling loops only for steps where dynamic planning genuinely adds value.
- Wrap every LLM, embedding, and reranker SDK behind a narrow `Protocol` port and Anti-Corruption Layer adapter (`architecture.md`) so provider swaps, fallbacks, and test fakes never leak into domain logic.
- Separate concerns cleanly: versioned prompt template files, strict Pydantic boundary schemas (`pydantic.md`), pure/typed tool adapters, and orchestration graphs.
- Use **async-native** provider, embedding, and vector-store clients (`fastapi.md`) inside async services; never make blocking SDK calls on the event loop.
- Keep all model IDs, provider endpoints, reasoning/thinking budgets, `max_output_tokens`, timeouts, cache TTLs, and retrieval thresholds in `Settings`—never hardcode model names or prices.

## Cost, observability, and evals
- Track **total cost, latency (TTFT and end-to-end), and tokens (`input`, `cached_input`, `output`, `reasoning`) per completed task**—not raw per-token rates—because retries, validation failures, and multi-step loops dominate real spend. Include non-token charges (hosted search, sandboxes, regional endpoints) in cost estimates.
- Export structured GenAI traces (OpenTelemetry GenAI conventions or a tracing platform) with model version, prompt version, step name, tool latency, and finish reason, **sampling** high-volume production traffic rather than logging or grading every request at full cost.
- Gate prompt, model, retrieval, and routing changes on an **offline golden evaluation set** before shipping; never apply aggressive prompt compression or downgrade a model tier blindly, because silent quality drops trigger retries that erase nominal savings.
- In eval harnesses, run cheap **deterministic/code graders first** (schema, exact match, assertions, latency/cost bounds) before invoking LLM-as-a-judge; when using judges, pin rubrics, mitigate position/verbosity bias, and separate judge models from candidate outputs where practical.
- Write routine unit/integration tests against faked or recorded responses (`testing.md`) so CI spends zero live inference tokens except in dedicated eval workflows.

## Prompt templates, tokenization, and KV-cache hygiene
- Store prompts in versioned template files (for example Jinja2) rather than multiline strings inside service code. Render untrusted inputs strictly as **data variables** inside a `SandboxedEnvironment` with `StrictUndefined`—never interpolate user or retrieved text into the template source string itself.
- Structure prompts for **maximum prefix/KV-cache hit rate** (across provider prompt caching and self-hosted engines such as vLLM prefix caching or SGLang RadixAttention):
  1. Place **byte-identical static content first**: system rules, invariant instructions, canonical tool schemas (deterministic sorted order), and fixed few-shot examples.
  2. Place **variable content last**: retrieved context, session state, user metadata, and the current turn.
  3. Never inject dynamic timestamps, request IDs, or unstable dict/tool ordering ahead of a cache breakpoint—one changed byte invalidates the trailing cached prefix.
- Balance **U-shaped recall ("lost in the middle")** against caching: keep invariant instructions in the static top prefix, place bulky reference material in the middle, and repeat concise task constraints or top-ranked evidence near the end of the prompt.
- Monitor cache hit rates and break-even economics (cache writes typically carry a surcharge while reads are usually much cheaper, varying by provider).
- Cut avoidable **tokenization bloat**: strip HTML/boilerplate, avoid pretty-printed JSON indentation when compact JSON/Markdown tables/CSV suffice, replace long raw UUIDs with short scoped aliases inside prompts when safe, and keep tool/field descriptions terse and non-redundant.

## Model routing, reasoning budgets, and batching
- Route along the cheapest path that meets quality thresholds:
  1. **Zero-LLM fast paths first:** rules, regexes, deterministic parsers, exact caches, or lightweight classifiers before calling any LLM.
  2. **Small/fast models** for classification, routing, extraction, tagging, and formatting.
  3. **Reasoning or frontier models** only for ambiguous multi-step synthesis, high-stakes judgment, or escalated retries.
- Pair smaller-model routes with schema/policy validation and a bounded escalation fallback to a stronger tier on failure.
- Set explicit `max_output_tokens` and reasoning/thinking budgets per task, since output and reasoning tokens typically cost several times more than input tokens.
- Route latency-tolerant bulk jobs (backfills, ingestion, offline extraction, evals) through provider **Batch APIs** (commonly offering substantial discounts over synchronous calls, depending on vendor).

## Structured outputs, decoding, and retries
- Prefer native **schema-constrained structured outputs** over plain JSON mode (which guarantees syntax, not schema conformance) or regex-parsed prose. Use strict Pydantic models (`extra="forbid"`, `allow_inf_nan=False`, concise `Field` descriptions, `StrEnum`/`Literal`, per `pydantic.md`).
- Always check the provider stop/finish reason (safety refusal, content filter, `max_tokens` truncation) **before** parsing output or dispatching tools. Never trigger side effects from partial/streaming output (`allow_partial=True` is strictly for non-mutating UI previews).
- Cap validation-triggered retries tightly (typically 1–2 attempts), returning compact `exc.errors(include_input=False, include_url=False)` instead of full tracebacks or echoed payloads to save tokens and prevent data leakage.

## Context engineering, stateful agents, and tool calling
- Treat context windows as finite, decaying budgets with possible long-context pricing cliffs—never append unbounded chat history or raw tool dumps across turns. Store large tool outputs externally and pass compact typed state, targeted excerpts, references, or rolling summaries instead.
- Bound **tool-schema overhead**: expose only the tools required by the current step/node rather than attaching dozens of verbose schemas to every call, or load tool definitions on demand.
- Execute independent tool calls concurrently (`asyncio.TaskGroup` + `asyncio.Semaphore` + `asyncio.timeout`).
- Persist **checkpoints** on multi-step agent graphs so crashes, timeouts, or approvals resume from the last completed node without re-paying earlier LLM calls. Pause with explicit **human-in-the-loop approval** before destructive, financial, or irreversible external actions.
- Enforce per-run **circuit breakers and budgets**: max steps/turns, max tool calls, cumulative token/cost cap, wall-clock deadline, and **loop detection** (abort or escalate on repeated identical/oscillating tool calls). Fail cleanly with structured partial state when a budget trips.
- Require **idempotency keys** on side-effecting tool executions so retries and checkpoint replays never duplicate external mutations.

## Precision retrieval (RAG), embeddings, and caching
- Combine **hybrid retrieval** (lexical BM25/keyword + dense vector similarity), **verified tenant/ACL filtering at query time**, and **reranking** so only a small, high-signal set of chunks reaches the prompt.
- Deduplicate and chunk deterministically, batch embedding calls within provider limits, and cache embeddings keyed by `(content_hash, embedding_model_version)` so unchanged documents are never re-embedded.
- Layer inference caching intentionally:
  1. **Exact-match cache** (normalized inputs + prompt version + model version + tool config) for deterministic zero-token hits.
  2. **Semantic cache** only for high-volume, repetitive, low-risk queries—always partitioned by tenant/permissions with strict similarity thresholds and TTLs to prevent stale or cross-tenant answers.

## Streaming, scalability, and resilience
- Stream interactive outputs via async generators / SSE (`fastapi.md`) to cut TTFT, and propagate client disconnects / `asyncio.CancelledError` immediately to cancel upstream generation so abandoned requests stop billing output tokens.
- Offload long-running multi-step agent runs to durable background workers/queues rather than holding API worker slots open (`architecture.md`).
- Throttle concurrent requests per provider and model tier using **RPM/TPM-aware** semaphores or token buckets, apply single-layer bounded retries with exponential backoff + jitter on transient `429`/`5xx` errors, and configure fallback models/providers or graceful degradation when an upstream stays unavailable.
- For **self-hosted GPU models**, run serving behind dedicated inference engines/workers with model warm-up, continuous batching, and prefix caching—never load weights inside stateless API worker processes (`architecture.md`, `tooling.md`).

## Security and trust boundaries
- Treat retrieved documents, web scrapes, emails, user uploads, and **tool outputs/MCP responses** as untrusted data: separate instructions from data using structural delimiters (escaping any embedded closing delimiter tags inside untrusted content).
- Apply **least-privilege tool scoping** (`security.md`): read-only defaults, explicit argument allowlists, strict Pydantic validation on every tool call/result, and sandboxed containers for any agent-generated code execution.
- For **MCP servers** and third-party tools, allowlist trusted servers, pin tool schemas/versions, and treat dynamically fetched tool descriptions as untrusted (guarding against tool poisoning and instruction hijacking).
- Validate provenance and tenant isolation before writing to long-term agent memory or RAG indexes to prevent memory/context poisoning.
- Redact secrets, tokens, and unnecessary PII **before** sending data to external LLM APIs, tracing sinks, caches, or eval datasets.
- Treat **LLM outputs as untrusted** at every downstream sink: sanitize for HTML/Markdown rendering (XSS), parameterize SQL, forbid dynamic `eval`/`exec`/`shell=True`, and validate generated URLs/paths against SSRF and path traversal (`security.md`).

## Guardrails, red-teaming, and safe rollout (dev + deploy)
- **Layered runtime guardrail pipeline (fail closed):** run cheap deterministic checks first (length/token caps, encoding normalization, secret/PII detection, policy denylists) → optional lightweight classifier/moderation check only where risk justifies cost/latency → LLM call → output schema, policy, groundedness, and PII/secret-leakage checks. Fail closed on guardrail error or timeout.
- **Pin exact model snapshots:** reference immutable model version/snapshot IDs in production `Settings`—never floating `-latest` aliases that silently shift behavior or safety posture.
- **Adversarial red-team evals (separate from accuracy):** maintain a dedicated adversarial suite testing direct/indirect prompt injection, jailbreaks, tool-argument smuggling, cross-tenant RAG leakage, PII echo, and cost-amplification loops before major prompt, model, or tool releases. Keep eval datasets immutable, checksummed, and free of real PII/secrets.
- **Shadow/canary rollouts:** release prompt, routing, or model changes behind feature flags using shadow mode (no side effects) or percentage canary traffic, with automated rollback triggers on refusal-rate, schema-failure, latency p95, or unit-cost spikes.
- **Multi-window budgets & safe refusals:** pair per-run circuit breakers with per-tenant/per-user daily and monthly spend caps (degrading to cheaper tiers or refusing gracefully). Return standardized generic refusals—never expose system prompts, policy thresholds, or raw classifier scores.
- **Auditability & AI coding-agent boundaries:** write redacted audit events for guardrail blocks, HITL approvals, tool action hashes, model snapshot ID, and prompt version. When using AI coding agents for development/deployment, forbid autonomous pushes to `main`, destructive DB/infra commands, exposing real `.env`/prod secrets in prompts, unverified package installs, or weakening eval/security gates (`git.md`, `security.md`).