# sqlite — SQLite driver for Kyanos

Package source of truth for integrating **`sqlite`** (**0.2.0**): embedded
SQLite **engine** plus query builder, ORM, fixtures, pool, migrations, and
`app::db` adapter glue (KYANOS-344).

Aimed at Kyanos **developers**, **programmers**, and **architects** who open
a store deliberately from application code.

This package is **not** part of `std::db` or `kyanos_app`. Brand-free verbs
live in `std::db::sql`; this driver implements `Connection` / `Statement` and
owns product surfaces (query builder, ORM, pool). Requires a matching
**Kyanos 1.0.105** toolchain and **libsqlite3** at link time.

## What you will be able to do

- Open a caller-owned `Db` (`open` / `open_context`) and prepare / bind / step.
- Build parameterised `SELECT` / `INSERT` / `UPDATE` / `DELETE` safely.
- Use `#[orm]` models and persist verbs without global database state.
- Scope work with `with_transaction`, fixtures, and a bounded connection pool.
- Run embedded migrations and wire handles into `app::db_backend`.

## Contents

- [Overview and mental model](overview.md)
- [Getting started](getting-started.md)
- [Engine](engine.md)
- [Query builder](query-builder.md)
- [ORM and persist](orm.md)
- [Transactions and fixtures](transactions-and-fixtures.md)
- [Connection pool](pool.md)
- [Migrations](migrations.md)
- [`app::db` adapter](app-db.md)
- [Errors](errors.md)
- [Reference cheat sheet](reference.md)

## Related reading

| Need | Go here |
| :--- | :--- |
| Package stub / dependency pin | [../README.md](../README.md) |
| Brand-free SQL / KV verbs | Toolchain `std::db` docs |
| Driver policy | `kyanos_ecosystem/policies/db-drivers.md` |
| Registry catalogue | [Packages](https://kyanoslang.org/packages) |
