# Engine

## Goal

Open and own a typed SQLite context; prepare statements; bind and step rows.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Caller-owned | `open` / `open_context` return `sqlite::engine::Db` owned by the caller |
| Drop closes | The context owns the native handle and closes it through `Drop` |
| Interface | Implements `std::db::sql::{Connection,Statement}` |
| Transfer once | `db_take_handle` moves ownership to `app::db`; do not use `Db` afterward |

## Open

```kya
import sqlite::open;
import sqlite::open_context;

let db = open("app.db")?;
let mut ctx = open_context(":memory:")?;
```

`open` and `open_context` both delegate to the engine open path today; prefer
`open_context` when emphasising typed caller-owned lifecycle.

## `Db` / `Stmt`

Typical methods (via trait + inherent APIs):

| Surface | Operations |
| :--- | :--- |
| Connection | `exec`, `prepare`, `begin_*_transaction`, `commit` / `rollback`, `is_open`, `close`, `last_insert_rowid`, … |
| Statement | `bind_i32` / `bind_text` / `bind_blob`, `step` (1 = row, 0 = done), `reset`, `column_*` |

`prepare` stays on the concrete `Db` type (no associated statement type on the
portable interface).

## Ownership transfer

```kya
import sqlite::db_take_handle;

let handle = db_take_handle(&mut db);
// db must not be used after this point
```

Use transfer only when wiring `app::db_backend`. See [`app::db` adapter](app-db.md).

## Pitfalls

- Passing a live context to `db_take_handle` “just in case” — that is a deliberate ownership move.
- Holding prepared statements across transaction helpers that expect them dropped before return.
- Assuming open succeeds without libsqlite3 — see [Errors](errors.md).

## Related

- [Query builder](query-builder.md) · [Transactions and fixtures](transactions-and-fixtures.md)
