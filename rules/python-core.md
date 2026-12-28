---
trigger: model_decision
description: 'Apply to any task that writes, edits, reviews, or refactors Python code: typing, dataclasses, exceptions, context managers, generators, async, performance, security idioms, documentation, and module structure.'
---

# Python core

## Version and syntax
- Target Python 3.12+. Use built-in generics (`list[str]`), `X | None`, PEP 695 type parameters (`def first[T](items: Sequence[T]) -> T:`), and the `type` statement for aliases instead of legacy `TypeVar` or `TypeAlias`.
- Do not add `from __future__ import annotations` blindly; keep runtime annotations compatible with PEP 695 and boundary libraries (Pydantic, FastAPI), using string quotes only for rare forward references.
- Use `pathlib.Path` for paths, always pass `encoding="utf-8"` on text file I/O, and use timezone-aware UTC timestamps (`datetime.now(UTC)`)—never naive `datetime.utcnow()`.
- Use f-strings for formatting, except in stdlib logging calls where lazy `%s` formatting avoids wasted interpolation (`structlog` uses keyword fields).

## Typing and annotations
- Annotate every parameter and return type, including `-> None`. Code must pass `mypy --strict`.
- Never use `Any`. Use `object` (narrowed with `isinstance` or `TypeGuard`), PEP 695 type parameters, `Protocol`, `TypedDict`, or a precise union.
- Import `Callable`, `Iterable`, `Sequence`, `Mapping`, `Set`, `Iterator`, and `AsyncIterator` from `collections.abc`. Accept the most abstract input type needed; return concrete types.
- Use `Protocol` for structural interfaces, `Final` for constants, `Literal` or `StrEnum` for fixed choices, `Self` for fluent/factory methods, and `@typing.override` on overridden methods.
- Use `typing.assert_never` in the default branch of `match` or `if/elif` chains over `Literal`, `StrEnum`, or closed unions to enforce exhaustiveness statically.
- Type decorators with PEP 695 `ParamSpec` (`def traced[**P, R](fn: Callable[P, R]) -> Callable[P, R]:`) so wrapped signatures never degrade to `Callable[..., Any]`.
- Define reusable `Annotated` aliases once in a shared types module rather than repeating metadata across signatures.

## Dataclasses and value objects
- Default to `@dataclass(slots=True, frozen=True, kw_only=True)` for internal domain objects, configs, and DTOs. Omit `frozen=True` only when in-place mutation is genuinely required.
- Keep `frozen=True` deeply immutable: use `tuple`, `frozenset`, or `types.MappingProxyType` for container fields rather than mutable `list`/`dict`/`set`.
- Use `field(default_factory=...)` for mutable defaults, `ClassVar[...]` for class constants, `field(repr=False)` on sensitive fields (tokens, keys, secrets, PII) so they never leak into logs or tracebacks, and `__post_init__` (via `object.__setattr__` when frozen) for lightweight invariants.
- Never combine `slots=True` with `@functools.cached_property` (fails at runtime with `TypeError` because slotted instances lack `__dict__`).
- Keep Pydantic strictly at external trust boundaries (`pydantic.md`) and convert validated payloads to dataclasses inward.

## Exceptions and error handling
- Define one base exception per project (`class AppError(Exception):`) carrying a message plus optional structured context attributes, and derive domain exceptions from it.
- Keep `try` blocks narrow around the exact failing operation. Never use bare `except:` or silently swallow errors.
- Catch `Exception` only at top-level boundaries (request handlers, CLI entrypoints, worker loops) that log with traceback or translate to a boundary response—fail closed on auth, validation, or permission errors.
- Never catch or suppress `asyncio.CancelledError` or `BaseException` without re-raising after cleanup.
- Chain causal errors with `raise DomainError("...") from err`, or `from None` when deliberately hiding internal implementation details at a public boundary.
- Handle concurrent failures from `asyncio.TaskGroup` with `except*` and `ExceptionGroup`.
- Use `contextlib.suppress(SpecificError)` when ignoring an expected error is intentional. Never use exceptions for normal control flow.

## Context managers and generators
- Implement resource lifecycles with `@contextlib.contextmanager` or `@contextlib.asynccontextmanager` (annotated `-> Iterator[T]` / `-> AsyncIterator[T]`) with `try ... finally` around `yield`. Write `__enter__`/`__exit__` classes only when the object exposes stateful methods.
- Use `contextlib.ExitStack` / `AsyncExitStack` for dynamic resource sets or three or more context managers instead of nested `with` blocks, and `contextlib.closing(...)` for legacy `.close()` objects.
- Stream large files, query results, and paginated APIs lazily with generators (`yield`) instead of materializing intermediate lists.
- Annotate standard generators as `Iterator[T]` / `AsyncIterator[T]`; reserve `Generator[YieldT, SendT, ReturnT]` for coroutines using `.send()` or return values.
- Wrap generators holding open handles, cursors, or locks in `try ... finally` so cleanup runs on early break or close. Prefer `itertools` (`batched`, `islice`, `chain`) over manual slicing loops.

## Async and CPU concurrency
- Never call blocking I/O inside `async def` (`requests`, `time.sleep`, sync DB/file calls). Use native async libraries, or offload unavoidable blocking I/O with `asyncio.to_thread`.
- Do not rely on `asyncio.to_thread` for pure-Python CPU-bound work (GIL contention serializes threads in standard CPython builds); offload heavy compute to `ProcessPoolExecutor`, vectorized native libraries (NumPy, PyTorch, Polars), or worker queues (`architecture.md`).
- Run independent awaits concurrently with `asyncio.TaskGroup`, bound fan-out with `asyncio.Semaphore`, and enforce deadlines with `asyncio.timeout`.
- Keep strong references to background tasks (for example in a tracked `set`); never fire-and-forget `asyncio.create_task(...)`.

## Latency, memory, and cost efficiency
- Use $O(1)$ `set`/`dict` lookups instead of repeated linear scans over `list`, build large strings with `"".join(...)` rather than loop `+=`, and pre-compile hot regular expressions once at module level.
- Bound every in-memory buffer (`collections.deque(maxlen=...)`) and cache (`@functools.lru_cache(maxsize=...)`). Never apply `@lru_cache` directly to instance methods—it pins `self` in memory and leaks.
- Short-circuit cheap deterministic checks (validation, allowlists, exact cache) before expensive I/O, GPU inference, or LLM calls to reduce latency and compute/token spend.
- Prefer vectorized operations (NumPy, PyTorch, Polars, SQL aggregations) over pure-Python row loops for bulk numeric or tabular transforms.

## Security baseline (cross-cutting)
- Use `secrets` (never `random`) for tokens, nonces, and IDs. Never use `eval`, `exec`, `pickle`, `marshal`, unsafe `yaml.load`, or `subprocess(..., shell=True)` on dynamic input.
- Guard filesystem paths built from external input with `(base / name).resolve().is_relative_to(base.resolve())`. For auth, SSRF, SQL, supply chain, and agent-tool defenses, apply `security.md`.

## Modularity and structure
- Use the `src/` layout with absolute imports and a **functional core, imperative shell** split: keep domain logic pure and side-effect free; isolate I/O in thin adapter modules.
- Favor composition and `Protocol` dependency injection over deep inheritance trees or module-level singletons. Keep `__init__.py` free of logic and import-time side effects, exposing public symbols via `__all__`.
- Use keyword-only parameters (`*`) on public functions with more than 2–3 arguments to prevent positional swap bugs. Break circular imports by extracting shared types/protocols into a leaf module.
- Never use mutable default arguments.

## Documentation and comments
- Write Google-style docstrings on every module, class, and function explaining **what** it does and **why** it exists in simple, plain words. Include `Args`, `Returns`, and `Raises` on public or non-trivial functions; keep trivial private helpers concise (1–2 lines) to avoid bloat.
- Add clear, sufficiently detailed inline comments in plain, easy-to-follow words above non-obvious lines or blocks (shape transforms, regexes, math invariants, locks, edge-case guards, query/cache tricks, security checks, framework quirks) explaining both **what** the step does and **why** that approach is chosen.
- Skip redundant comments on self-evident single lines (such as `count += 1` or trivial getters) so explanations stay high-signal and easy to scan.