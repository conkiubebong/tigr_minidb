# SQL subset

Keywords, table names and column names are case-insensitive. Text literals use single quotes, with `''` for a quote inside. Numbers are integers, optionally negative.

Each call takes one statement, which may end with one `;`. Anything left over is an error. A statement that reports an error changes nothing.

## CREATE TABLE

```sql
CREATE TABLE IF NOT EXISTS member (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE,
    role TEXT DEFAULT 'user',
    team_id INTEGER REFERENCES team(id) ON DELETE CASCADE,
    UNIQUE (team_id, email)
)
```

- Every column needs a type name. Values are not checked against it.
- `PRIMARY KEY` and `UNIQUE` are checked by `INSERT` and `UPDATE` on single columns, written on the column or as a one-column table constraint.
- `NOT NULL` is checked by `INSERT` and `UPDATE`.
- `DEFAULT` applies when `INSERT` leaves the column out.
- An omitted `INTEGER PRIMARY KEY` without a default gets the largest existing value plus one.
- `REFERENCES`, `FOREIGN KEY`, `ON DELETE`, `CHECK` and multi-column constraints are accepted but **not enforced**.

## INSERT

The column list is required and each statement adds one row.

```sql
INSERT INTO member (email) VALUES ('a@example.com')
INSERT INTO member (id, email) VALUES (1, 'b@example.com') ON CONFLICT(id) DO UPDATE SET email = excluded.email
INSERT INTO member (id) VALUES (1) ON CONFLICT(id) DO NOTHING
```

The column list must name existing columns and match the number of values.

`DO UPDATE SET` takes the same right sides as [`UPDATE`](#update), and also `excluded.column`, the value the `INSERT` proposed. `visits = visits + 1` and `visits = excluded.visits + 1` work; `visits = visits + excluded.visits` does not. A column name in arithmetic means the existing row. A conflict on a unique column other than the one in `ON CONFLICT(col)` is an error.

## SELECT

```sql
SELECT * FROM member
SELECT m.email, t.name FROM member AS m JOIN team t ON m.team_id = t.id
SELECT email FROM member WHERE role = 'admin' ORDER BY email DESC, id LIMIT 10
SELECT COUNT(*) FROM member WHERE team_id IS NOT NULL
```

- One join per query, on a single equality. `JOIN` and `INNER JOIN` are inner joins. `LEFT JOIN` (or `LEFT OUTER JOIN`) also keeps each row of the first table that has no match, with NULL in the joined columns.
- The select list is `*`, column names, `table.column` or `COUNT(*)`. There are no column aliases or expressions.
- `ORDER BY` takes one or more columns, each with optional `ASC` or `DESC`.
- `LIMIT` takes a number.

## WHERE

Comparisons are `=`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `IS NULL` and `IS NOT NULL`, combined with `AND`, `OR` and parentheses. `AND` binds tighter than `OR`.

- When both sides look like integers they are compared as numbers; otherwise as text.
- A comparison with NULL is false. An unknown column name is an error.

## UPDATE

```sql
UPDATE member SET role = 'admin' WHERE id = 1
UPDATE member SET visits = visits + 1
UPDATE member SET seconds = 5 * 60 WHERE seconds IS NULL
```

The right side is a literal, or one operation (`+ - * /`) between a column or literal and a literal. The value after the operator must be a number. `/` is integer division, and dividing by zero is an error. `SET a = b` (a bare column) is rejected. If any row would break `NOT NULL`, `UNIQUE` or `PRIMARY KEY`, no row is changed.

## DELETE and others

```sql
DELETE FROM member WHERE id = 2
```

`BEGIN`, `COMMIT` and `ROLLBACK`, each optionally followed by `TRANSACTION`, are accepted and do nothing. `PRAGMA name`, `PRAGMA name = value` and `PRAGMA name(value)` do nothing; `query` returns one row, `0`.

## A complete example

```tigr
import minidb

def main() -> None:
    db: int = minidb.connect("club")
    minidb.execute(db, "CREATE TABLE team (id INTEGER PRIMARY KEY, name TEXT)")
    minidb.execute(db, "CREATE TABLE member (id INTEGER PRIMARY KEY, email TEXT UNIQUE, team_id INTEGER, visits INTEGER DEFAULT 0)")
    minidb.execute(db, "INSERT INTO team (name) VALUES ('red')")
    minidb.execute(db, "INSERT INTO member (email, team_id) VALUES ('a@example.com', 1)")
    minidb.execute(db, "INSERT INTO member (email) VALUES ('b@example.com')")
    minidb.execute(db, "UPDATE member SET visits = visits + 1 WHERE team_id IS NOT NULL")
    rows: list[str] = minidb.query(db, "SELECT m.email, t.name, m.visits FROM member m JOIN team t ON m.team_id = t.id")
    for row in rows:
        print(row)    # a@example.com|red|1
    minidb.close(db)

main()
```
