# tigr-minidb

In-memory relational storage with a small SQL subset for Tigr programs: CREATE TABLE, INSERT (with upsert through `ON CONFLICT`), SELECT (one join, WHERE, ORDER BY, LIMIT, `COUNT(*)`), UPDATE and DELETE. It does not use SQLite, and data lives only in process memory.

It is not a drop-in SQL database: several constraints are not enforced. Read [Limitations](minidb/docs/limitations.md) before using it.

**The `v0.1.2` release can delete or add rows from a statement it should reject.** The fix is on `main` and is not released yet; see [Released version](minidb/docs/limitations.md#released-version).

## Install

```
daomai install tigr-minidb
```

## Quick start

```tigr
import minidb

def main() -> None:
    db: int = minidb.connect(":memory:")
    minidb.execute(db, "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, score INTEGER DEFAULT 0)")
    minidb.execute(db, "INSERT INTO users (name, score) VALUES ('Alice', 100)")
    minidb.execute(db, "INSERT INTO users (name, score) VALUES ('Bob', 80)")
    minidb.execute(db, "UPDATE users SET score = score + 10 WHERE name = 'Bob'")
    rows: list[str] = minidb.query(db, "SELECT name, score FROM users ORDER BY score DESC")
    for row in rows:
        print(row)    # Alice|100, then Bob|90
    if minidb.get_last_error() != "":
        print("error:", minidb.get_last_error())
    minidb.close(db)

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `minidb` | `connect`, `execute`, `query`, `close`, `get_last_error`, `set_last_error` | [Using the store](minidb/docs/usage.md) |

Verified targets: Windows x64 and Linux x64. Dependency: `tigr-bytesutil`.

Full index: [minidb/docs/README.md](minidb/docs/README.md). Licence: MIT or Apache-2.0.
