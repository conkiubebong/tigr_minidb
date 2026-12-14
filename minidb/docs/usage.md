# Using the store

## Functions

| Function | What it does |
|---|---|
| `connect(path: str) -> int` | Returns a handle for the named database |
| `execute(handle: int, sql: str)` | Runs a statement and returns nothing |
| `query(handle: int, sql: str) -> list[str]` | Runs a statement and returns its rows |
| `close(handle: int)` | Marks the handle closed |
| `get_last_error() -> str` | The most recent error message, or `""` |
| `set_last_error(msg: str)` | Replaces the message; pass `""` to clear it |

## Handles

`path` is only a name. Nothing is read from or written to disk.

- Calling `connect` again with the same name, while the handle is open, returns the same handle.
- Each handle has its own tables.
- `close` does not free anything. A later `connect` with the same name returns a new, empty database, and the old tables cannot be reached through it.
- `execute` and `query` do not check whether a handle is closed.

## Reading rows

Each row is one string with its values joined by `|`, in the order you selected them (`SELECT *` uses the order of the columns in `CREATE TABLE`). NULL comes back as an empty string. `SELECT COUNT(*)` returns one row holding the count.

The separator is not escaped. If a value can contain `|`, select that column alone or make it the last column and split with that in mind.

## Errors

Errors do not stop the program. They are stored as a message that stays until another error replaces it or you clear it, so clear it before a statement you want to check.

```tigr
import minidb

def run(db: int, sql: str) -> None:
    minidb.set_last_error("")
    minidb.execute(db, sql)
    if minidb.get_last_error() != "":
        print("failed:", minidb.get_last_error())

def main() -> None:
    db: int = minidb.connect("shop")
    run(db, "CREATE TABLE item (id INTEGER PRIMARY KEY, sku TEXT UNIQUE, qty INTEGER)")
    run(db, "INSERT INTO item (sku, qty) VALUES ('a-1', 3)")
    run(db, "INSERT INTO item (sku, qty) VALUES ('a-1', 5)")    # UNIQUE constraint failed on item
    rows: list[str] = minidb.query(db, "SELECT COUNT(*) FROM item")
    print(rows[0])    # 1
    minidb.close(db)

main()
```

A failed statement changes nothing, and a failed `query` returns no rows. There are no transactions across statements.

## Values from your program

There is no `?` parameter binding. You build the SQL text yourself, so double every single quote in text values.

```tigr
import minidb

def quoted(value: str) -> str:
    return "'" + value.replace("'", "''") + "'"

def main() -> None:
    db: int = minidb.connect("notes")
    minidb.execute(db, "CREATE TABLE note (id INTEGER PRIMARY KEY, body TEXT)")
    minidb.execute(db, "INSERT INTO note (body) VALUES (" + quoted("it's done") + ")")
    rows: list[str] = minidb.query(db, "SELECT body FROM note")
    print(rows[0])    # it's done
    minidb.close(db)

main()
```

See also [SQL subset](sql.md).
