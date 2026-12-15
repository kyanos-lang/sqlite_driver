# Kyanos SQLite driver (`sqlite`)

Embedded SQLite **engine** (`Db` / `Stmt` / `open`) plus query builder, ORM,
fixtures, pool, migrations, and `app::db` adapter glue. Not part of the `app`
framework core or `std::db` — applications choose when to open. Implements
`std::db::sql::{Connection,Statement}`.

| | |
|---|---|
| Package | **`sqlite` 0.2.1** |
| Requires Kyanos | **1.0.105** |
| Link | **libsqlite3** (pkg-config / `KYANOS_HAS_SQLITE` / amalgamation) or open/ping soft-fail |
| Docs | [docs/index.md](docs/index.md) |

## Documentation

Field notes for developers and architects:
[docs/index.md](docs/index.md) — layers, engine, query builder, ORM, transactions,
fixtures, pool, migrations, `app::db` wiring, and errors.

## Usage

```toml
[dependencies.sqlite]
version = "0.2.1"
```

```bash
kyanos pkg add sqlite@0.2.1
```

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

## Build and smoke

```bash
export KYANOS_LIB=/path/to/kyanos/lib
kyanos check --manifest-path kyanos.toml
./scripts/build_smoke.sh
./target/sqlite_smoke
```

Low-level demo: `src/examples/open_query/`. Catalogue: [Packages](https://kyanoslang.org/packages).
