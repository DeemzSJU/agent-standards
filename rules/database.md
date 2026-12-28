---
trigger: model_decision
description: 'Apply when writing or changing SQL, SQLAlchemy 2.0 async models/queries, repositories, Alembic migrations, PostgreSQL or SQLite schemas, transactions, connection pooling/PgBouncer, RLS, indexing, query tuning, or vector databases (pgvector, Qdrant).'
---

# Databases, migrations, and vector storage

## Async-only drivers and SQLAlchemy 2.0 style
- Use **async-native** database drivers inside async services (`fastapi.md`): `asyncpg` (`postgresql+asyncpg://`) for high-throughput PostgreSQL, `psycopg` v3 (`postgresql+psycopg://`) when sharing sync/`COPY` features, `asyncmy` for MySQL, or `aiosqlite` strictly for local dev/tests/embedded edge apps—never `psycopg2` or sync `sqlite3` on the event loop.
- Use SQLAlchemy 2.0+ typed syntax exclusively: `DeclarativeBase`, `Mapped[...]`, `mapped_column(...)`, `select()`, `insert()`, `update()`, `delete()`, and `AsyncSession`. Never use legacy 1.x APIs (`session.query()`, `declarative_base()`, or raw string queries without `text()`).
- Always construct `async_sessionmaker(..., expire_on_commit=False)`. Leaving `expire_on_commit=True` triggers implicit refresh queries after `commit()`, causing `MissingGreenlet` crashes in async code.
- Disable implicit lazy loading on relationships (`lazy="raise"` by default) so accidental attribute access fails loudly in tests instead of triggering `MissingGreenlet` errors or hidden N+1 queries. Load relations explicitly per query:
  - `joinedload(...)` for scalar / many-to-one links (call `.unique()` on results when joining collections).
  - `selectinload(...)` for one-to-many / many-to-many collections to avoid Cartesian row multiplication.

## Modularity and transaction boundaries
- Enforce **single-owner state** (`architecture.md`): each table or vector collection belongs to one domain module. Repositories own ORM models, queries, and `AsyncSession` usage; services accept and return domain dataclasses or boundary DTOs (`python-core.md`, `pydantic.md`), never live ORM instances or SQLAlchemy `Select` objects.
- Keep `DeclarativeBase`, engine/session factories, ORM models, and repositories cleanly separated, using lightweight mixins only for shared columns (such as timestamps) rather than deep ORM inheritance trees.
- Keep transactions **short and strictly scoped to DB work**. Never hold an open transaction across outbound HTTP calls, LLM inference, file uploads, or SSE streams (`Depends(..., scope="function")` in `fastapi.md`)—`idle in transaction` sessions exhaust pools, hold locks, and block PostgreSQL vacuum.
- Call `flush()` only when DB-generated values are needed mid-transaction, `commit()` once at the unit-of-work boundary, and `rollback()` on any error.
- Make concurrent writes race-safe using DB constraints plus atomic patterns: conditional `UPDATE ... WHERE ...`, `INSERT ... ON CONFLICT` upserts, optimistic locking (`version` column check), or `SELECT ... FOR UPDATE` (`SKIP LOCKED` for outbox/queue polling).

## Connection pooling and timeouts
- Configure explicit bounds on every engine: `pool_size`, `max_overflow`, `pool_timeout`, `pool_recycle`, and `pool_pre_ping=True`.
- Budget total connections across the whole fleet: `(pool_size + max_overflow) * workers * replicas` must stay safely below database `max_connections` (leaving headroom for migrations, admin, and monitoring), or front PostgreSQL with an external pooler such as PgBouncer.
- When running behind transaction-mode poolers (for example PgBouncer), disable incompatible client-side prepared-statement caching (`statement_cache_size=0` for `asyncpg`, or `prepare_threshold=None` for `psycopg` v3, per current driver docs) to avoid duplicate-statement errors.
- Set server-side safety timeouts on application roles/sessions (`statement_timeout`, `lock_timeout`, and `idle_in_transaction_session_timeout`) so runaway queries or stalled transactions fail fast rather than piling up and saturating the database.

## Schema design and data integrity
- Define an explicit `MetaData(naming_convention=...)` on `DeclarativeBase` so primary keys, foreign keys, unique constraints, indexes, and checks get deterministic names across environments (critical for safe Alembic migrations).
- Enforce invariants in the database—not just Pydantic—using `NOT NULL`, `FOREIGN KEY` (with deliberate `ondelete` rules), `UNIQUE`, and `CHECK` constraints.
- Choose primary keys intentionally: time-ordered **UUIDv7** (via a maintained library or DB function, since Python 3.12 stdlib does not include `uuid.uuid7()`) to prevent B-tree fragmentation caused by random UUIDv4, or `BIGINT GENERATED ALWAYS AS IDENTITY` for compact internal keys (avoid exposing sequential IDs externally where enumeration matters).
- Use `NUMERIC(precision, scale)` / Python `Decimal` for money and exact quantities—never `FLOAT`/`DOUBLE PRECISION`.
- Store timestamps as `TIMESTAMPTZ` in UTC (`datetime.now(UTC)`)—never naive `TIMESTAMP`.
- In PostgreSQL, prefer `TEXT` (paired with Pydantic/`CHECK` length bounds) over arbitrary `VARCHAR(N)`. Use `JSONB` (not `JSON`) strictly for genuinely semi-structured attributes, never as a shortcut for relational data that is frequently filtered or joined.
- Use soft deletes (`deleted_at`) only when audit or recovery requires them; pair them with **partial unique indexes** (`WHERE deleted_at IS NULL`) and explicit purge/retention jobs.
- Avoid hot single-row global counters under heavy write concurrency; prefer append-only events or rolled-up aggregates.

## Alembic and zero-downtime migrations
- Keep a single linear migration chain (check for multiple `alembic heads` in CI), and run migrations as a **one-shot pre-deploy job** (`deployment.md`)—never inside replica startup code.
- Use an async `env.py` or isolate a sync migration driver strictly to the migration job so sync DB drivers are never imported by the runtime app.
- Always **review auto-generated migrations manually**—autogenerate routinely misses column renames, data backfills, partial indexes, `CHECK` constraints, custom enums, and RLS policies.
- Follow **expand-and-contract** (`architecture.md`) so old and new app versions coexist safely during rolling deploys:
  - Add nullable columns first, backfill in throttled batches, and add `NOT NULL` safely via `CHECK (col IS NOT NULL) NOT VALID` → `VALIDATE CONSTRAINT` → `SET NOT NULL`.
  - Create or drop large production indexes online using `CONCURRENTLY` inside `with op.get_context().autocommit_block():` (outside transaction blocks).
  - Never rename or drop actively read/written columns in the same release as code changes; transition across sequential deploys.
  - Set a short `lock_timeout` at the start of DDL migrations so blocked migrations fail fast instead of stalling live traffic behind an `ACCESS EXCLUSIVE` lock queue.
- Write clean `downgrade()` paths when safely reversible; explicitly document and guard irreversible data migrations.

## Query performance, compute, and cost efficiency
- Never use `SELECT *`; project only needed columns, and return lightweight row tuples/DTOs instead of hydrating full ORM graphs on read-heavy endpoints.
- Use **cursor (keyset) pagination** (for example `WHERE (created_at, id) < (:cursor_ts, :cursor_id) ORDER BY created_at DESC, id DESC LIMIT :limit`) rather than `OFFSET` on large or growing tables.
- Verify non-trivial and hot-path queries with `EXPLAIN (ANALYZE, BUFFERS)` against realistic data volumes; watch for unexpected sequential scans, misestimated rows, excessive heap fetches, and temp disk spills.
- Index deliberately (every extra index slows writes and increases RAM/storage cost):
  - **Explicitly index foreign keys** (PostgreSQL does not auto-index FK columns, slowing joins and locking child tables on parent deletes).
  - Put `tenant_id` as the leading column on composite indexes for tenant-scoped queries (`security.md`).
  - Use partial indexes for hot subsets (for example unprocessed outbox rows), covering indexes (`INCLUDE`) for index-only scans, and GIN indexes selectively for `JSONB`/`tsvector`/arrays. Periodically drop unused or redundant indexes.
- Batch bulk writes with `INSERT ... ON CONFLICT`, `executemany`, or PostgreSQL `COPY` in bounded chunks instead of looping per-row inserts. Stream large result sets with server-side cursors (`stream_scalars` / `yield_per`) rather than `.all()`.
- Keep heavy aggregations, backfills, reporting exports, and ML feature extraction off the primary OLTP node—route them to read replicas, materialized views (`REFRESH MATERIALIZED VIEW CONCURRENTLY`), or columnar stores (such as Parquet).
- Enforce retention, partitioning, or archival policies on fast-growing log/event tables so storage, backups, vacuum overhead, and IOPS costs stay bounded.

## Security and multi-tenant isolation
- Parameterize **every** SQL value via SQLAlchemy bindings/`bindparam`—never interpolate user input into SQL strings. Validate dynamic column names, sort directions, or identifiers against strict allowlists.
- Separate DB credentials by least privilege (`security.md`): a DDL-capable `migrator` role used exclusively in migration jobs, and DML-only `app_rw` / `app_ro` roles (no superuser, no `DROP`/`ALTER`) for runtime services.
- For high-risk multi-tenant PostgreSQL tables, layer **Row-Level Security (RLS)** (`ENABLE` and `FORCE ROW LEVEL SECURITY` with a non-owner, non-`BYPASSRLS` app role). Set tenant context transaction-locally via parameterized `SELECT set_config('app.tenant_id', :tenant_id, true)`—never session-level `SET`, which leaks tenant context across pooled connections.
- Require TLS with certificate verification in production (`sslmode=verify-full` where supported), keep `echo=False` and avoid logging bound SQL parameters in production so secrets and PII stay out of logs, and apply field-level AEAD encryption where compliance requires secrecy beyond storage encryption.

## Vector and hybrid databases (`pgvector`, Qdrant)
- Enforce **verified `tenant_id` / ACL pre-filtering** at query time on every similarity or hybrid search—never fetch global top-k and filter in application memory.
- Create payload/metadata indexes for filtered fields before production load, and tune ANN parameters (such as HNSW `m`/`ef_construction`/`ef_search`) plus quantization (scalar/binary quantization) against measured recall@k, p95 latency, and RAM cost.
- Version collections or indexes with the **embedding model ID and content hash** (`llm-agents.md`); rebuild into a new versioned collection and switch via **alias swap** for zero-downtime re-embedding and instant rollback.
- Avoid duplicating large raw document blobs inside high-memory vector payloads; keep minimal filter metadata and IDs in the vector store and fetch full text lazily from relational or object storage.