# Limitations

## Constraints

- `NOT NULL`, `CHECK`, `REFERENCES`, `FOREIGN KEY` and `ON DELETE` actions are parsed and ignored.
- `UNIQUE` or `PRIMARY KEY` over several columns is ignored.
- `UPDATE` and `ON CONFLICT ... DO UPDATE` do not check `UNIQUE` or `PRIMARY KEY`, so they can create duplicates.
- With `ON CONFLICT(col)`, only `col` is checked. A duplicate in another unique column is inserted.

## Errors do not undo changes

- There are no transactions: `ROLLBACK` does nothing.
- Some statements report an error and still change data. An `INSERT` without a column list, or with a decimal number, sets an error and adds a row of default or partial values.
- Text left over after `INSERT`, `UPDATE` or `DELETE` is not reported. A misspelled keyword such as `DELETE FROM member WHER id = 1` **deletes every row** without an error.

Check the statement text before you run it, especially for `DELETE`.

## Silent results

- `LEFT JOIN` drops rows that have no match, like an inner join.
- In a join, a column name that both tables have resolves to the first table when not qualified. This includes `SELECT *`, which therefore repeats the first table's value for the shared name. Name the columns as `table.column`.
- An unknown column in the select list gives an empty string; in `WHERE` it counts as NULL.
- An unknown column in an `INSERT` column list or in `SET` is ignored.
- `a = a + 1` inside `DO UPDATE SET` stores the text `a`.
- A non-numeric value used in arithmetic or in `LIMIT` is converted digit by digit, with other characters counted as 0.

## Not supported

Subqueries, `GROUP BY`, `HAVING`, aggregates other than `COUNT(*)`, `LIKE`, `IN`, `NOT` before a condition, functions, column aliases, quoted identifiers, decimal numbers, multi-row `VALUES`, a second join, `?` parameters, `DROP TABLE`, `ALTER TABLE` and indexes.

## Storage and speed

- Data is lost when the process ends. There is no save or load.
- Deleted rows are only marked, so memory is not reclaimed.
- Lookups, joins and uniqueness checks scan all rows, and `ORDER BY` uses an insertion sort. It suits small data sets.
- All handles share one global store, with no locking.
