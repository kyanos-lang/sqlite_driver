# Errors

## Goal

Map soft-fail, lifecycle, and store failures to actionable checks.

## Invariants

| Invariant | Meaning |
| :--- | :--- |
| Package APIs | Inherent APIs return `Result<_, SimpleError>` |
| Portable interface | `std::db::sql` methods return `Result<_, StoreError>` |
| Soft-fail link | Missing libsqlite3 → open/ping soft-fail (not a silent success path) |
| Lifecycle alignment | Codes **1001–1003** align with `app::db` closed / invalid lifecycle |

## Common failure modes

| Symptom | Check |
| :--- | :--- |
| Open/ping fails in CI | Runtime built with SQLite? `KYANOS_HAS_SQLITE` / pkg-config / amalgamation? |
| Use-after-close | Nested transaction or operating on closed context |
| Checksum reject on migrate | Edited applied migration without new version |
| Pool acquire timeout | Limit exhausted; lease not released; `drain` in progress |
| Empty find | `model_find` returns `None` when `step` is not a row — not necessarily an error |

## Store error display

`Display` / `Error::message` for `StoreError` print `store error code=N <phrase>`.
Codes **1–4** match transitional SQLite inherent failures; see toolchain
`std::db` docs for the portable table.

## Pitfalls

- Treating soft-fail as “empty database”.
- Logging bound parameter values via SQL log — redacted log keeps placeholders only.
- Swallowing rollback errors after a failed commit inside custom transaction code
  (prefer `with_transaction`).

## Related

- [Getting started](getting-started.md) · [Pool](pool.md) · [Migrations](migrations.md)
