# Migrations

## Goal

Apply versioned, checksummed schema changes defined in application code.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| App-defined | Pass a `Vec<Migration>` built with `app::db_migration` |
| History table | Runner records version, name, checksum, order in `kyanos_schema_migrations` |
| Lock | Immediate transaction acts as the migration lock |
| Checksum | A changed checksum is rejected **before** any migration runs |
| Failure | Rolls back both schema work and history on failure |

## How to

```kya
import std::vec::with_capacity;

let mut migrations = with_capacity<app::db::migrations::Migration>(2usize);
migrations.push(app::db_migration(
    1, "create_people", "sha256:...",
    "CREATE TABLE people (id INTEGER PRIMARY KEY, name TEXT);",
    "DROP TABLE people;"
));
sqlite::migration_up(&mut db, &migrations)?;
```

| API | Role |
| :--- | :--- |
| `migration_status` | Read-only applied / pending view |
| `migration_pending` | Pending only |
| `migration_dry_run` | Report without applying |
| `migration_up` | Apply pending versions ascending |
| `migration_down` | Roll back one latest version |
| `migration_reset` | Roll back all versions descending |

## Pitfalls

- Editing an already-applied migration body without bumping version — checksum reject.
- Running migrations on a `Db` you already transferred via `db_take_handle`.
- Treating dry-run as a substitute for backups on production files.

## Related

- [`app::db` adapter](app-db.md) · [Transactions and fixtures](transactions-and-fixtures.md)
