# Query builder

## Goal

Build parameterised SQL with validated identifiers; keep values as `?` binds.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Bound values | Identifiers validated; values rendered as `?` parameters |
| Predicate required | `UPDATE` and `DELETE` require a predicate (no accidental whole-table writes) |
| Value types | Supported binds: `i32`, text, blobs |
| Explicit decode | Rows via `BoundQuery.column_*` (or helper `bound_column_*`) |

## How to

```kya
import sqlite::select;
import sqlite::insert;
import sqlite::update;
import sqlite::delete;

let mut q = select("people");
q.column("id");
q.column("name");
q.where_i32("id", "=", 7);
let prepared = q.build()?.prepare(db)?;
if prepared.step()? == 1 {
    let name = prepared.column_text(1);
}

let mut ins = insert("people");
// set columns / values, then build / execute

let mut upd = update("people");
// WHERE required

let mut del = delete("people");
// WHERE required
```

Helpers at the package root:

| Helper | Role |
| :--- | :--- |
| `query_sql` | Render SQL string from a built `Query` |
| `query_prepare` | Prepare against `&Db` |
| `query_execute` | Execute non-row statements |
| `bound_step` / `bound_column_*` | Step and read from `BoundQuery` |

## Pitfalls

- Interpolating application values into SQL strings — use the builder (or prepared binds).
- Omitting `WHERE` on update/delete — the builder rejects it.
- Decoding columns by guesswork — keep ordinals aligned with `column(...)` order.

## Related

- [ORM and persist](orm.md) · [Engine](engine.md)
