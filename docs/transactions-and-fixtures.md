# Transactions and fixtures

## Goal

Commit or roll back a typed unit of work, and build isolated test databases
from ordered schema/seed SQL.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Result-scoped | Successful callback commits; callback or commit failure rolls back |
| No nesting | Nested transactions and use-after-close are rejected |
| Statement scope | Keep prepared statements/results inside the callback before return |
| Fixture trust | Fixture SQL is for trusted test setup — not application user input |

## `with_transaction`

```kya
import sqlite::engine::Db;
import sqlite::open_context;
import sqlite::with_transaction;
import std::error::SimpleError;

fn create_person(db: &mut Db) -> Result<(), SimpleError> {
    return db.exec("INSERT INTO people (id, name) VALUES (7, 'Ada')");
}

let mut db = open_context(":memory:")?;
let outcome = with_transaction(&mut db, create_person);
```

The helper does **not** attach database state to an HTTP request. Prefer the
query builder for application values inside the callback.

## Fixtures

```kya
import sqlite::fixture_open_memory;
import sqlite::fixture_open;
import sqlite::fixture_apply;
import sqlite::fixture_reset;

let db = fixture_open_memory(schema, seeds)?;
let file_db = fixture_open("tmp-test.db", schema, seeds)?;
fixture_apply(&db, &statements)?;
fixture_reset(&db, &statements)?;
```

| API | Role |
| :--- | :--- |
| `fixture_open` | File path; apply schema then seeds; return caller-owned `Db` |
| `fixture_open_memory` | Same for `:memory:` |
| `fixture_apply` | Ordered statements on an existing `Db` |
| `fixture_reset` | Reset helper for re-apply patterns |

Canonical temp-DB path for SQLite integration tests. Use `app::db_fake_*` when
you only need lifecycle contract tests without a real store.

## Pitfalls

- Embedding untrusted strings in fixture SQL.
- Returning still-live statements from a transaction callback.
- Assuming fixture open selects a framework-wide default database.

## Related

- [Pool](pool.md) · [Migrations](migrations.md) · [Errors](errors.md)
