# Troubleshooting

Clear the message with `minidb.set_last_error("")` before the statement you are checking; an old message stays until then. See [Errors](usage.md#errors).

| Message starts with | Cause |
|---|---|
| `no such table:` | The table was not created on this handle. A `connect` after `close` starts empty. |
| `table '...' already exists` | Use `CREATE TABLE IF NOT EXISTS`. |
| `UNIQUE constraint failed on` | The row repeats a `UNIQUE` or `PRIMARY KEY` value. |
| `unexpected trailing SQL` | Something after the parts `SELECT` understands, for example a final `;` or `GROUP BY`. |
| `multi-row VALUES is not supported` | Insert one row per statement. |
| `expected keyword VALUES` | `INSERT` needs a column list. |
| `expected comparison operator` | `WHERE` uses `LIKE`, `IN`, `NOT` or another unsupported form. |
| `unsupported SET expression` | `SET a = b` with a bare column. |
| `unsupported statement starting with` | Only the statements in [SQL subset](sql.md) exist. |
| `unexpected character` | For example a double quote; text uses single quotes. |

If rows disappeared or were added without the expected result, see [Errors do not undo changes](limitations.md#errors-do-not-undo-changes).
