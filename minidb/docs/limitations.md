# Limitations

## Released version

The `v0.1.2` release is older than this page. In it, text left over after a statement is ignored (`DELETE FROM member WHER id = 1` deletes every row), a statement that reports an error can still change data, `NOT NULL` is not enforced, `UPDATE` can create duplicate keys and `LEFT JOIN` behaves as an inner join. The behaviour described here is on the `main` branch.

## Constraints

- `CHECK`, `REFERENCES`, `FOREIGN KEY` and `ON DELETE` actions are parsed and ignored.
- `UNIQUE` or `PRIMARY KEY` over several columns is ignored.
- `UPDATE` checks `UNIQUE` and `PRIMARY KEY` against the table as it is after the whole statement, so `SET id = id + 1` is accepted where SQLite may reject it.
- `PRIMARY KEY` alone does not forbid NULL. Add `NOT NULL`.
- `ON CONFLICT(col)` does not require `col` to be unique. If it is not, only the first matching row is updated.

## No transactions

A statement that reports an error changes nothing, but statements are not grouped: `ROLLBACK` does nothing.

## Silent results

- In a join, a column name that both tables have resolves to the first table when not qualified. Name the columns as `table.column`.
- An unknown column in the select list or in `ORDER BY` gives an empty string.
- In arithmetic, NULL counts as 0, and a stored value that is not a number is converted digit by digit, with other characters counted as 0.
- Column types are not checked.

## Not supported

Subqueries, `GROUP BY`, `HAVING`, aggregates other than `COUNT(*)`, `LIKE`, `IN`, `NOT` before a condition, functions, column aliases, quoted identifiers, comments, decimal numbers, multi-row `VALUES`, a second join, `RIGHT`, `FULL` and `CROSS` joins, `?` parameters, `DROP TABLE`, `ALTER TABLE` and indexes. Each of these is reported as an error.

## Storage and speed

- Data is lost when the process ends. There is no save or load.
- Deleted rows are only marked, so memory is not reclaimed.
- Lookups, joins and uniqueness checks scan all rows, and `ORDER BY` uses an insertion sort. It suits small data sets.
- All handles share one global store, with no locking.
