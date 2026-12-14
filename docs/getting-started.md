# Getting started

## Goal

Add the package, confirm libsqlite3, open a database, and run the package smoke.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Pin | Package **0.2.0** expects toolchain **Kyanos 1.0.105** |
| Link | Product link adds `-lsqlite3` when MIR `uses_db` (import `sqlite` / FFI) — KYANOS-346 |
| Soft-fail | Without libsqlite3 / `KYANOS_HAS_SQLITE` / amalgamation, open/ping soft-fail |

## Dependency

```toml
[dependencies.sqlite]
path = "../../../kpkgs/sqlite_driver"
# or registry form when published
```

Package manifest pin (`kyanos.toml`): `kyanos = "1.0.105"`, `name = "sqlite"`.

## First query

```kya
mod std;
mod sqlite;

import sqlite::engine::Db;
import sqlite::open_context;
import sqlite::select;
import std::error::SimpleError;
import std::result::Result;

fn load(db: &Db) -> Result<(), SimpleError> {
    let mut query = select("people");
    query.column("id");
    query.column("name");
    query.where_i32("id", "=", 7);
    let prepared = query.build()?.prepare(db)?;
    if prepared.step()? == 1 {
        println(prepared.column_text(1));
    }
    return Ok(());
}
```

Low-level open / prepare / bind demo: `src/examples/open_query/`.

## Build and smoke

```bash
export KYANOS_LIB=/path/to/kyanos/lib
kyanos check --manifest-path kyanos.toml
./scripts/build_smoke.sh
./target/sqlite_smoke
```

Persist / ORM consumer dogfood: `tests/persist/` (path-deps this package).

Example check:

```bash
export KYANOS_LIB=/path/to/kyanos/lib
kyanos check --manifest-path src/examples/open_query/kyanos.toml
```

## Pitfalls

- Forgetting `KYANOS_LIB` / a runtime built without SQLite → soft-fail opens look like logic bugs.
- Treating the package as part of `std` — always `mod sqlite` + a dependency entry.
- Sharing one `:memory:` expectation across pool connections (each memory connection is a separate database).

## Related

- [Engine](engine.md) · [Query builder](query-builder.md) · [Errors](errors.md)
