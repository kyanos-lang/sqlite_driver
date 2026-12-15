# Overview and mental model

## Goal

Choose this package deliberately: an embedded SQLite product engine for native
Kyanos apps — not a re-export inside `std::db`, and not automatic boot-time
database selection by the framework.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Opt-in open | Applications call `sqlite::open` / `open_context`; nothing attaches a store at HTTP request start |
| Brand split | `std::db` owns portable verbs; `sqlite` owns the engine and product APIs |
| Caller-owned `Db` | Context owns its native handle and closes via `Drop` |
| Native-only | Rejected on wasm32-wasi (`uses_db`); needs libsqlite3 |
| No global ORM state | Models and persist verbs do not create process-wide database singletons |

## Layers

```text
Application / jobs
        |
        +-- sqlite query / ORM / fixtures / pool / migrations
        |
        +-- sqlite::engine::{Db, Stmt}  (implements std::db::sql)
        |
        +-- optional app_db_* --> app::db_backend (lifecycle DI)
        |
   libsqlite3 (link) / soft-fail open when absent
```

| Layer | Module surface |
| :--- | :--- |
| Engine | `open`, `Db`, `Stmt` |
| Query builder | `select` / `insert` / `update` / `delete` |
| ORM | `#[orm]`, `model_*`, `BindValues` / `RowValues` |
| Transactions / fixtures | `with_transaction`, `fixture_*` |
| Pool | `open_pool`, `SqlitePool`, `DbLease` |
| Migrations | `migration_*` |
| Framework adapter | `db_driver_*` / `db_*` / `app_db_*` |

## When to use

- Local or embedded SQL OLTP inside a native service.
- Integration tests with file or `:memory:` fixtures.
- Framework DI via `app::db` after an explicit handle transfer.

## When not to use

- Portable brand-free interfaces only → depend on `std::db` traits, not this package’s product APIs.
- Cross-process HTTP KV / vectors → see `vyradb_cli`, not SQLite.
- WASI / wasm targets → drivers are native-only.

## Related

- [Getting started](getting-started.md) · [Engine](engine.md) · [`app::db` adapter](app-db.md)
