# Reference cheat sheet

## Package

| Field | Value |
| :--- | :--- |
| Import name | `sqlite` |
| Source | [github.com/kyanos-lang/sqlite_driver](https://github.com/kyanos-lang/sqlite_driver) |
| Version | **0.2.1** |
| Toolchain | **Kyanos 1.0.105** |
| Entry | `src/lib.kya` |

## Public exports (package root)

| Area | Symbols |
| :--- | :--- |
| Engine | `Db`, `Stmt`, `open`, `open_context` |
| Query | `select`, `insert`, `update`, `delete`, `query_sql`, `query_prepare`, `query_execute`, `bound_*` |
| ORM | `model_table`…`model_delete_sql`, `BindValues`, `RowValues`, `PersistStmt`, `bind_values`, `model_insert` / `upsert` / `update` / `find` / `delete`, `seed_models` |
| Tx / fixtures | `with_transaction`, `fixture_apply`, `fixture_reset`, `fixture_open`, `fixture_open_memory` |
| Pool | `open_pool` → `SqlitePool` / `DbLease` |
| Migrations | `migration_status` / `pending` / `dry_run` / `up` / `down` / `reset` |
| `app::db` | `db_driver_name`, `db_driver_version`, `db_handle`, `db_take_handle`, `db_ping`, `db_begin`, `db_commit`, `db_rollback`, `db_close`, `db_exec` |

## Examples and smoke

| Path | Role |
| :--- | :--- |
| `scripts/build_smoke.sh` | Build smoke + persist binaries |
| `src/smoke.kya` | End-to-end driver smoke |
| `tests/persist/` | Consumer-style `#[orm]` persist |
| `src/examples/open_query/` | Low-level open / prepare / bind |

## Related docs in this tree

[Index](index.md) · [Overview](overview.md) · [Getting started](getting-started.md) ·
[Engine](engine.md) · [Query builder](query-builder.md) · [ORM](orm.md) ·
[Transactions and fixtures](transactions-and-fixtures.md) · [Pool](pool.md) ·
[Migrations](migrations.md) · [app-db](app-db.md) · [Errors](errors.md)
