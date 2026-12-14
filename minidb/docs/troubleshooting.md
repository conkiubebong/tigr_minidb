# Troubleshooting

Clear the message with `minidb.set_last_error("")` before the statement you are checking; an old message stays until then. See [Errors](usage.md#errors).

| Message starts with | Cause |
|---|---|
| `no such table:` | The table was not created on this handle. A `connect` after `close` starts empty. |
| `table '...' already exists` | Use `CREATE TABLE IF NOT EXISTS`. |
| `UNIQUE constraint failed on` | The row repeats a `UNIQUE` or `PRIMARY KEY` value. |
| `NOT NULL constraint failed on` | A `NOT NULL` column would be left empty. |
| `no such column:` | A column in `WHERE`, `SET`, `ON` or an `INSERT` column list does not exist. |
| `unexpected trailing SQL` | Something after the parts the statement understands, for example a misspelled `WHERE`, `GROUP BY` or a second statement. |
| `expected '(' got` | `INSERT` needs a column list. |
| `multi-row VALUES is not supported` | Insert one row per statement. |
| `... values for ... columns` | The `INSERT` column list and `VALUES` differ in length. |
| `expected keyword VALUES` | Something is wrong before `VALUES`. |
| `expected comparison operator` | `WHERE` uses `LIKE`, `IN`, `NOT` or another unsupported form. |
| `unsupported SET expression` | `SET a = b` with a bare column. |
| `unsupported statement starting with` | Only the statements in [SQL subset](sql.md) exist. |
| `unexpected character` | For example a double quote; text uses single quotes. |

A statement that reports an error changes nothing. The `v0.1.2` release behaves differently; see [Released version](limitations.md#released-version).
