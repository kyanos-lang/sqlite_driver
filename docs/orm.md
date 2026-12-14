# ORM and persist

## Goal

Opt-in typed models with compiler-checked SQL templates and parameterised
persist verbs — without global database state.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Attributes | `#[orm(table = …)]`, `#[orm(primary_key)]`, optional `#[weave(rename = …)]` |
| PK rule | Exactly one `i32` primary key |
| Field types | Mapped fields limited to `i32`, `string`, and `Vec<u8>` |
| Parameters | Persist verbs keep values as binds (`BindValues` / `RowValues`) |
| Native-only | Models do not create process-wide store singletons |

## Model declaration

```kya
#[orm(table = "people")]
struct Person {
    #[orm(primary_key)]
    id: i32,
    #[weave(rename = "full_name")]
    name: string,
}
```

The compiler validates table/column identifiers and rejects duplicates.

## Generated SQL metadata

| Function | Role |
| :--- | :--- |
| `model_table<T>()` | Table name |
| `model_primary_key<T>()` | Primary-key column |
| `model_insert_sql<T>()` / `model_upsert_sql<T>()` / `model_ignore_sql<T>()` | Write templates |
| `model_find_sql<T>()` / `model_update_sql<T>()` / `model_delete_sql<T>()` | Read / mutate templates |

Bodies are compiler intrinsics (stubs in `orm.kya` are replaced at compile time).

## Persist verbs

```kya
import sqlite::bind_values;
import sqlite::model_insert;
import sqlite::model_find;
import sqlite::model_update;
import sqlite::model_upsert;
import sqlite::model_delete;

let mut values = bind_values();
values.push_i32(7);
values.push_text("Ada");
model_insert<Person>(db, values)?;

match model_find<Person>(db, 7)? {
    Some(row) => { /* row.column_i32 / column_text */ }
    None => {}
};
```

| Verb | Behaviour |
| :--- | :--- |
| `model_insert` / `model_upsert` / `model_update` | Execute generated SQL with `BindValues` |
| `model_find` | Bind PK; return `Option<RowValues>` |
| `model_delete` | Delete by PK |

## Seeding

`seed_models<T>` applies a `Vec<T>` in bounded transactions using `SeedOptions`
conflict policy (`insert` / `CONFLICT_UPDATE` / `CONFLICT_IGNORE`). Progress
callbacks fire only after each committed batch. Uses `PersistStmt` binders
supplied by the caller.

## Pitfalls

- Expecting ORM to open or select a database — you still own `Db`.
- Mapping unsupported field types — stay within `i32` / `string` / `Vec<u8>`.
- Reusing `Db` after `db_take_handle` while still calling persist verbs.

## Related

- [Query builder](query-builder.md) · [Transactions and fixtures](transactions-and-fixtures.md) · Dogfood: `tests/persist/`
