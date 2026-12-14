# Connection pool

## Goal

Bound the number of open SQLite connections and lease them safely for
single-threaded ownership transfer — not as a cross-task scheduler.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Ownership helper | Not a thread-safety or task-scheduling primitive |
| Limits | `max <= 0` → default **4**; explicit limits clamped to **1..32** |
| Memory DBs | Each `:memory:` connection is a **separate** database |
| Lease health | Prefer `acquire_with_timeout` + `release_lease` for health-checked leases |

## Open and acquire

```kya
import sqlite::open_pool;

let mut pool = open_pool("app.db", 8)?;
// acquire / release caller-owned Db
// or:
let mut lease = pool.acquire_with_timeout(250)?;
lease.ping()?;
pool.release_lease(lease)?;
let metrics = pool.metrics();
app::db_ops_set_pool_metrics(metrics); // optional /metrics snapshot
pool.shutdown(1000)?;
```

| API | Role |
| :--- | :--- |
| `acquire` / `release` | Checkout / return a `Db` |
| `acquire_with_timeout(ms)` | Health-checked `DbLease`; `0` = non-blocking |
| `release_lease` | Return a lease |
| `metrics()` | total, idle, leased, acquisitions, timeouts, failures |
| `drain(ms)` / `shutdown(ms)` | Stop new leases; wait; close idle |

## Observability

SQLite `exec` records query timing into process counters. Opt in to a redacted
SQL log with `app::use_sql_log()` / `app::use_sql_log_slow_ms(ms)` (placeholders
only; never bound values). Prepared ORM paths also call `kyanos_db_ops_observe`.

## Pitfalls

- Sharing a checked-out `Db` across tasks.
- Pooling `:memory:` and expecting shared state — use a file path.
- Ignoring `shutdown` / `drain` in process teardown.

## Related

- [Engine](engine.md) · [Transactions and fixtures](transactions-and-fixtures.md)
