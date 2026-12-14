# `app::db` adapter

## Goal

Wire SQLite handles into framework lifecycle DI (`app::db_backend`) without
replacing query, ORM, fixture, or pool APIs.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Explicit wiring | Callbacks are registered by the application — no silent global attach |
| Transfer | Prefer `db_take_handle` / `app_db_take_handle` when moving ownership |
| No replacement | Adapter does not subsume query builder, ORM, fixtures, or pool |
| Exec for hooks | `db_exec` / `app_db_exec` serve migration and seed callbacks |

## Callbacks

Public package aliases (and matching `app_db_*` names):

| Function | Role |
| :--- | :--- |
| `db_driver_name` / `db_driver_version` | Metadata for backend registration |
| `db_handle` | Peek handle without taking ownership |
| `db_take_handle` | Transfer ownership; **do not use `Db` afterward** |
| `db_ping` / `db_begin` / `db_commit` / `db_rollback` / `db_close` | Lifecycle over raw handle |
| `db_exec` | Execute SQL for migration/seed hooks |

Wire these into `app::db_backend`, then pass the resulting `app::db_context` to
handlers or jobs.

## Pitfalls

- Using `Db` after `db_take_handle`.
- Expecting the adapter to open or migrate automatically at process start.
- Confusing this with `jobsqlite` (`app::job` queue) — different product surface.

## Related

- [Engine](engine.md) · [Migrations](migrations.md) · [Overview](overview.md)
