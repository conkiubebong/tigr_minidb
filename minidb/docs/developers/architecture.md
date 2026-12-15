# Architecture

The whole engine is [`minidb/__init__.tg`](../../__init__.tg): a tokenizer, a parser and executor, and one global store. Each statement is parsed to its end (`finish_statement`) before it changes data; `UPDATE` writes the new rows, checks constraints and restores the old rows if one fails.

## Storage

Tables, columns, rows and handles are kept in parallel lists. A row is one string of encoded fields joined by `,`. Each field is either `~` (NULL) or the hex form of the value's UTF-8 bytes, so user text cannot collide with the separator. The conversion comes from `tigr_bytesutil`.

## Row helpers

These are importable from `minidb`. They expose the row format and are not needed to use the SQL functions.

| Function | What it does |
|---|---|
| `encode_field(raw: str, is_null: int) -> str` | `~` when `is_null` is 1, otherwise hex |
| `decode_field(encoded: str) -> str` | Back to text; `~` gives `""` |
| `field_is_null(encoded: str) -> int` | 1 for `~` |
| `build_row(fields: list[str]) -> str` | Joins fields with `,` |
| `split_row(row: str) -> list[str]` | Splits on `,` |

```tigr
from minidb import encode_field, decode_field, field_is_null, build_row, split_row

def main() -> None:
    fields: list[str] = [encode_field("a,b", 0), encode_field("", 1)]
    row: str = build_row(fields)
    print(row)    # 612c62,~
    parts: list[str] = split_row(row)
    print(decode_field(parts[0]))    # a,b
    print(field_is_null(parts[1]))   # 1

main()
```

The other names in the source are internal and can change. [MODULE_MAP.md](../../MODULE_MAP.md) lists them.

## Running the tests

From the repository root, with `tigr_bytesutil` checked out next to it:

```
daomai run --path . --path ../tigr_bytesutil tests/test_enc_import.tg
daomai run --path . --path ../tigr_bytesutil tests/test_sql.tg
```

The first test covers the row helpers and the error message. The second covers the SQL statements and exits non-zero if a check fails.
