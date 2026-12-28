---
trigger: model_decision
description: 'Apply when defining Pydantic v2 models, request/response schemas, validation, serialization, error formatting, structured LLM output, or pydantic-settings configuration.'
---

# Pydantic v2 and settings

## Boundaries
- Use Pydantic strictly at external trust boundaries (HTTP payloads, env/secret configs, untrusted files, webhooks, queue messages, LLM structured outputs). Convert validated payloads into internal frozen dataclasses (`python-core.md`) before passing them into domain logic.
- For lightweight internal or boundary dicts without model methods, prefer PEP 728 `TypedDict(..., closed=True)` or `extra_items=...` (from `typing_extensions` on Python <3.15) with a reused `TypeAdapter`.

## Settings (`pydantic-settings` 2.16+)
- Require `pydantic-settings>=2.16.4` (pulls `python-dotenv>=1.2.2` for `CVE-2026-28684`, hardens `secrets_dir` symlink/size handling, drops Python 3.10, and uses stdlib `tomllib`).
- Define one root `Settings` class inheriting from `BaseSettings` with `SettingsConfigDict(env_file=".env", env_nested_delimiter="__", env_ignore_empty=True, extra="ignore", hide_input_in_errors=True)`. Group related options into nested `BaseModel` classes (for example `DatabaseSettings`, `LlmSettings`).
- Set `nested_model_default_partial_update=True` when env vars or config files should override individual fields inside a nested default model without dropping sibling defaults.
- In production containers/Kubernetes, load mounted secrets via `_secrets_dir` (`SecretsSettingsSource` / `NestedSecretsSettingsSource`) rather than plaintext `.env` files. JSON/YAML/secret files default to UTF-8.
- Expose settings exclusively via `get_settings() -> Settings` decorated with `@functools.lru_cache(maxsize=1)` and inject via FastAPI `Depends(get_settings)`. Never instantiate `Settings()` directly elsewhere; in tests, override via `app.dependency_overrides` or call `get_settings.cache_clear()`.
- Remember that `validate_by_alias=False` ignores aliases across all settings sources, and resolve any forward references with `model_rebuild()` to avoid `IncompleteFieldDefinitionWarning`.
- Type all credentials and keys as `SecretStr` or `SecretBytes`. Call `.get_secret_value()` only at the exact client initialization boundary, never log or serialize `Settings`, keep `.env` out of git, and maintain `.env.example`.

## Models, v2.11–v2.14 APIs, and deprecations
- Use Pydantic v2 APIs exclusively (`model_validate`, `model_validate_json`, `model_dump`, `model_dump_json`, `field_validator`, `model_validator`, `ConfigDict`, `computed_field`). Never use v1 APIs (`.dict()`, `.parse_obj()`, `class Config`, `@validator`, `@root_validator`) or deprecated `json_encoders`.
- Use `validate_by_alias` / `validate_by_name` and `serialize_by_alias` (plus runtime `by_alias` / `by_name` flags on validation methods) instead of `populate_by_name` (pending deprecation in v3). Always access `model_fields` on the **class**, never on an instance (deprecated in v2.11+).
- Define shared base schemas instead of repeating `ConfigDict` across models:
  - `RequestSchema`: `ConfigDict(extra="forbid", str_strip_whitespace=True, allow_inf_nan=False, hide_input_in_errors=True)`. Add `strict=True` when implicit coercion must be rejected (note that JSON validation still parses string forms such as `date`/`UUID` more loosely than Python input).
  - `ResponseSchema`: `ConfigDict(from_attributes=True, hide_input_in_errors=True)`.
  - Add `frozen=True` on immutable value schemas, and remember `model_validate_json` in v2.14+ rejects unused alias/field keys as `extra_forbidden` to match Python validation.
- Separate schemas by operation (`Create`, `Update`, `Read`) and never return ORM objects directly. On partial `PATCH` updates, serialize with `payload.model_dump(exclude_unset=True)` so omitted fields do not overwrite existing values with `None`. (Treat `pydantic.experimental.missing_sentinel.MISSING` as opt-in only—it remains experimental pending PEP 661.)
- Use `AwareDatetime` on external schemas, discriminated unions (`Annotated[EventA | EventB, Field(discriminator="type")]`) for polymorphic inputs, `polymorphic_serialization=True` (v2.13+) instead of `serialize_as_any`, and `exclude_if` (v2.13+) on fields or computed fields where conditional omission is needed.

## Security and DoS hardening
- Keep `regex_engine="rust-regex"` (default, non-backtracking and ReDoS-safe). Avoid `regex_engine="python-re"` on untrusted input unless lookarounds/backreferences are unavoidable and input lengths are tightly bounded.
- Bound **every** external `str`, `bytes`, `list`, `dict`, and `set` with `Field(min_length=..., max_length=...)` (plus `StringConstraints(ascii_only=True)` in v2.13+ where ASCII is required) alongside HTTP `max_body_size` (`fastapi.md`) to prevent CPU and memory exhaustion.
- Keep `allow_inf_nan=False` on external float schemas so `NaN`/`Infinity` cannot break downstream JSON or math invariants.
- **Never rely on `hide_input_in_errors=True` alone**—it only masks values in `str(exc)`/`repr(exc)`. Always pass `include_input=False` (and usually `include_url=False`) to `exc.errors(...)` and `exc.json(...)` before logging or returning errors externally.

## Validators, errors, and serialization
- Attach reusable checks and transforms to `Annotated` types using `BeforeValidator`, `AfterValidator`, and `PlainSerializer` instead of duplicating decorators across models.
- When using `@field_validator` or `@model_validator(mode="before")`, place `@classmethod` **below** the Pydantic decorator so static type checkers infer `cls` properly; write `@model_validator(mode="after")` as an instance method returning `Self`.
- Inside validators, raise `ValueError` or `PydanticCustomError` (for stable machine-readable error `type` codes)—never `assert` (stripped under `python -O`) and never `ValidationError` directly. Keep `type` and `loc` as the stable API error contract, not human-facing `msg`.
- Validate raw JSON directly with `Model.model_validate_json(raw)` / `TypeAdapter.validate_json(raw)` (Rust/`jiter` parser) instead of `json.loads(...)`. Serialize outbound JSON with `model_dump_json()`, and use `model_dump(mode="json")` for JSON-safe dicts.

## Performance and scalability
- Instantiate `TypeAdapter(...)` once at module level and reuse it (leverages `TypeForm` static typing in v2.14+). Keep validators pure, fast, and free of I/O.
- Set `defer_build=True` on rarely hit or nested-only models in large services to reduce startup latency.
- For models dominated by high-cardinality unique strings (UUIDs, hashes, user prose), test `cache_strings="keys"` or `cache_strings=False` so Pydantic's internal 16,384-entry (<64 char) string cache does not waste lookup overhead or churn.
- Avoid unnecessary `model_copy(deep=True)` on large trees inside hot loops (v2.14+ only deep-copies non-updated fields).

## Structured LLM output
- Inherit output models from a strict base (`ConfigDict(extra="forbid", allow_inf_nan=False)`) so generated schemas set `additionalProperties: false`. Add a concise `Field(description=...)` on every field, use `StrEnum`/`Literal` for categorical values, and keep schemas shallow and non-recursive.
- When embedding raw JSON schemas directly in prompts, strip redundant auto-generated keys (such as verbose `title` strings) to reduce input token overhead.
- Check provider stop/finish reasons (safety refusals, `max_tokens` truncation) before accessing or validating parsed output.
- Use `pydantic_core.from_json(..., allow_partial=True)` only for non-mutating streaming UI previews—always run full `model_validate_json` before persisting or triggering tool side effects.
- On validation-triggered LLM retries, send back compact `exc.errors(include_input=False, include_url=False)` rather than full tracebacks or raw echoed payloads to save retry tokens and prevent secret leakage.