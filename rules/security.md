---
trigger: model_decision
description: 'Apply to any code handling untrusted input, auth/permissions, sessions, secrets, cryptography, files/uploads/paths, subprocesses, parsers/deserialization, SQL, outbound network/SSRF, supply chain, ML weights, audit logging, or agent tools.'
---

# Secure coding, supply chain, and Denial-of-Wallet defense

## Modularity and secure-by-default design
- Centralize security primitives (authz checks, token verification, SSRF-safe HTTP client wrapper, safe path resolver, upload validator, secret/PII redactor) in shared, unit-tested modules—never copy-paste ad hoc checks across routes or scripts.
- Separate **policy** (RBAC/ABAC rules, tenant scopes, allowlists) from **enforcement** (middleware, dependencies, repositories) so rules stay auditable and composable.
- Enforce **deny by default** and **least privilege** everywhere: separate DB/service roles, scoped credentials, minimal OAuth scopes, and read-only defaults.
- Avoid duplicating sibling rules: HTTP headers, `TrustedHostMiddleware`, CORS, `strict_content_type`, and `structlog` live in `fastapi.md`; schema bounds and error redaction live in `pydantic.md`; container hardening lives in `deployment.md`; prompt/MCP hygiene lives in `llm-agents.md`.

## Access control, auth, and sessions
- Verify **object- and tenant-level authorization** server-side on every protected resource, row, and bulk query—never trust client-supplied `user_id`, `tenant_id`, or `role` fields. Use database **Row-Level Security (RLS)** as defense-in-depth for high-risk multi-tenant tables.
- Prevent **mass assignment**: bind external inputs strictly through explicit allowlisted schemas (`Create`/`Update`), never unpack raw request dicts directly onto ORM models or privilege fields (`is_admin`, `role`, `tenant_id`, `balance`).
- Hash passwords with a modern memory-hard KDF (**Argon2id**, or **bcrypt**/**scrypt** where constrained)—never raw SHA-256/SHA-512/MD5. Compare API keys, tokens, and webhook HMAC signatures with `hmac.compare_digest`, and return generic auth errors to avoid account enumeration.
- For **JWTs**: explicitly pin `algorithms=[...]` (reject `none` and algorithm confusion), validate `exp`, `iat`, `iss`, and `aud`, keep access tokens short-lived, and support revocation/rotation for refresh tokens (detect **refresh-token reuse** and revoke the token family on replay).
- Verify webhook HMAC signatures with `hmac.compare_digest` alongside a **timestamp/replay window check** (reject stale or replayed event IDs).
- For **sessions and cookies**: rotate session identifiers on login and privilege changes, set `HttpOnly`, `Secure`, and `SameSite=Lax` (or `Strict`), and pair cookie-authenticated mutations with CSRF protection (`Origin` check, custom header, or CSRF token).
- For **OAuth/OIDC** flows: enforce **PKCE** and validate the single-use `state` parameter (plus `nonce` for OIDC) to prevent login CSRF and code interception.
- Never place secrets, session tokens, or API keys in URL query strings (they leak into proxy/access logs, browser history, and `Referer` headers). Require step-up auth or MFA for destructive, admin, or billing actions where applicable.

## Injection, parsing, files, and SSRF
- Parameterize every SQL/NoSQL query and ORM filter; never interpolate untrusted strings into queries, shell commands, or template source strings.
- Pass `subprocess` commands as argument lists with `shell=False`, validated inputs, and `--` before any untrusted positional argument to block option injection. Never run `eval`, `exec`, or dynamic code execution on untrusted strings.
- Never deserialize untrusted payloads with `pickle`, `marshal`, `shelve`, or unsafe `yaml.load`; use JSON/Pydantic or `yaml.safe_load`.
- Guard against **parser attacks**: use `defusedxml` (never raw stdlib XML parsers on untrusted input), `jinja2.sandbox.SandboxedEnvironment` with `StrictUndefined` for dynamic templates (autoescaping HTML), non-backtracking regexes/bounded input lengths against ReDoS (`pydantic.md`), and neutralize leading formula characters (`=`, `+`, `-`, `@`, `\t`, `\r`) when exporting untrusted text to CSV/spreadsheets.
- Strip unexpected control characters (especially CR/LF) from HTTP headers, filenames, and plain-text logs to prevent header/log injection.
- **Files, archives, and uploads:**
  - Validate paths with `target = (base / name).resolve()` and `target.is_relative_to(base.resolve())`, rejecting symlinks from untrusted sources.
  - Enforce compressed and **uncompressed** size limits, file-count caps (zip/decompression bombs), and pixel limits (`PIL.Image.MAX_IMAGE_PIXELS` for images).
  - Verify actual file content via magic bytes/MIME sniffing (never trust extensions or client `Content-Type`), store under generated random keys outside the web root with non-executable permissions, and check archive member paths against zip-slip.
- **SSRF defense** on user-influenced outbound URLs: allowlist schemes (`https` by default) and hosts where possible; block loopback, private, link-local, multicast, reserved, unspecified, and cloud-metadata IP ranges across **both IPv4 and IPv6** (including IPv4-mapped IPv6 addresses); disable blind redirects (`follow_redirects=False`) or re-validate every redirect hop; and pin/resolve DNS carefully to prevent DNS-rebinding TOCTOU bypasses.

## Cryptography, keys, and secret hygiene
- Use `secrets` (CSPRNG), never `random`, for tokens, nonces, OTPs, password resets, and security-sensitive IDs.
- Use standard AEAD ciphers (for example `cryptography` AES-GCM, ChaCha20-Poly1305, or Fernet) with TLS verification enabled (`verify=True`). Never use ECB mode, weak hashes (MD5/SHA-1) for security, custom crypto, or reused IVs/nonces.
- Separate keys by purpose (signing vs. encryption vs. per-tenant/envelope DEKs) and design for zero-downtime **key rotation** using key IDs (`kid`) or versioned prefixes (such as `MultiFernet`).
- Never commit `.env` files, keys, certificates, or tokens; keep only synthetic placeholders in `.env.example` and strip Jupyter notebook outputs before commit (`git.md`). Run automated secret scanning in pre-commit/CI—any allowlist entry must carry a narrow scope, reason, and expiry (never blanket ignores). If a secret ever enters version control, **rotate and revoke it immediately**—history rewriting alone is insufficient. Fail fast at startup if required production secrets are missing or set to insecure defaults.

## Supply chain, ML artifacts, and CI verification
- Pin dependencies via `uv.lock` and install reproducibly with `uv sync --locked`. Watch for typosquatting and hallucinated packages ("slopsquatting"): verify package name, publisher, and maintenance before approving new dependencies.
- Scope custom/private package indexes with `explicit = true` in `pyproject.toml` to prevent **dependency confusion** attacks. Enable dependency cooldowns (`exclude-newer`) and install-time OSV malware checks via `[tool.uv.audit] malware-check = true` in `pyproject.toml` (or `UV_MALWARE_CHECK=1` per shell/CI run when supported by the installed `uv` version).
- Audit dependencies regularly via `uv audit --locked` (supports `--output-format sarif` for code-scanning upload on `uv 0.13.7`; verify flags per version, or fall back to `pip-audit`), and run static security checks (Ruff `S` rules, plus Bandit in CI where deeper AST checks help). Configure dependency-update bots (Dependabot/Renovate) with cooldowns and never auto-merge major or security-sensitive bumps.
- For **ML/AI weights and datasets**, prefer safe tensor formats (`safetensors`, ONNX) over pickle-based artifacts. Never call `torch.load(..., weights_only=False)` on untrusted or unverified checkpoints; verify cryptographic checksums/hashes for downloaded binaries and model weights.
- Pin CI actions and external build tools by commit SHA or immutable digest (`deployment.md`).

## Fail-closed errors, audit logging, and data minimization
- **Fail closed** on every error in authentication, authorization, signature checks, CSRF, rate limits, or safety filters—never fall back to "allow" inside an `except` block.
- Emit structured, tamper-resistant audit logs for privileged and security-relevant events (auth failures, permission denials, rate-limit trips, key rotations, admin/billing mutations) with `request_id`, actor ID, target resource, action, and outcome—never raw secrets, tokens, or full payloads.
- Apply **data minimization**: do not collect, cache, index, or log PII/secrets beyond functional necessity. Minimizing stored sensitive data directly shrinks breach blast radius, compliance scope, and storage cost.

## Latency, compute, and Denial-of-Wallet efficiency
- **Reject cheap at the edge:** run auth, signature, body/form size, schema bounds, and rate limits at the outermost boundary *before* expensive DB queries, archive/image parsing, GPU inference, or paid LLM/API calls.
- Keep **auth & crypto fast and scalable**: cache JWKS/public keys with TTL plus `kid`-miss refresh (never fetch per request); back rate limits, quotas, and token revocations with Redis (not process-local dicts) for multi-replica consistency; and offload CPU-heavy password hashing (Argon2id/bcrypt) to worker threads/executors so concurrent logins do not block the async event loop or starve API throughput.
- Stream uploads and downloads while computing hashes/HMACs and enforcing byte limits in a **single pass** rather than buffering entire payloads into memory twice.
- Put `tenant_id` as the leading column on composite indexes for tenant-scoped queries and RLS policies so security isolation stays $O(\log N)$ at scale.
- Rate-limit or aggregate repetitive security-failure logs (for example bot probes or auth floods) so attacks cannot exhaust disk or spike observability bills.

## Agentic and LLM security
- Treat retrieved docs, web content, emails, uploads, sub-agent outputs carrying untrusted context, and MCP/tool responses as **untrusted data**; separate instructions from data and validate all tool arguments/results against strict Pydantic schemas before execution (`llm-agents.md`).
- Scope tools to least privilege with explicit argument allowlists, require **out-of-band human approval** (never LLM self-approval) for destructive, financial, or external side-effecting actions, and execute generated code only inside network-restricted, credential-free sandboxes—never on the host process.
- Enforce tenant isolation and provenance checks on RAG/memory writes to block context poisoning, and maintain hard per-run and per-tenant cost/step/loop breakers plus a kill switch to stop runaway agent loops (`llm-agents.md`).
- For new endpoints, integrations, or privileged flows, run a brief **STRIDE-lite check** (assets, trust boundaries, authz, abuse/DoW paths, egress) and enforce infrastructure-level **egress allowlists** on workers and sandboxes as defense-in-depth beyond app-level SSRF checks.