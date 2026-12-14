# Module map

Generated from the current .tg source tree for **tigr-minidb**.

- Distribution/import identifiers: `minidb`

## Capabilities

Install with `daomai install tigr-minidb`. Imports: `minidb`. Dependencies: `tigr-bytesutil` (`hexcodec`, `strbytes`). Verified targets: Windows x64 and Linux x64. See the [documentation](docs/README.md).

| Task | Public API | Source owner |
| --- | --- | --- |
| Create tables and read, insert, update or delete in-memory rows | `connect`, `execute`, `query`, `close`, `get_last_error` | `__init__.tg` |
| Encode and decode stored row fields with a null marker | `encode_field`, `decode_field`, `field_is_null`, `build_row`, `split_row` | `__init__.tg` |

SQL is an in-memory subset with no persistence or parameter binding. Transactions are no-ops. Text projections cannot distinguish NULL from empty text or escape the column delimiter.

## Source ownership

- `__init__.tg`

## Public API

- `__init__.tg` — `advance(lx: Lexer)`
- `__init__.tg` — `apply_update_to_row(row_id: int, table_id: int, sets: SetList)`
- `__init__.tg` — `at_end(lx: Lexer)`
- `__init__.tg` — `build_result_row(sel_alias: list[str], sel_col: list[str], table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int)`
- `__init__.tg` — `build_row(fields: list[str])`
- `__init__.tg` — `close(handle: int)`
- `__init__.tg` — `cmp_result(op: str, c: int)`
- `__init__.tg` — `col_count(table_id: int)`
- `__init__.tg` — `col_id_at(table_id: int, ordinal: int)`
- `__init__.tg` — `col_id_by_name(table_id: int, name: str)`
- `__init__.tg` — `col_ordinal_by_name(table_id: int, name: str)`
- `__init__.tg` — `column_violation(table_id: int, row_id: int, ordinal: int)`
- `__init__.tg` — `compare_values(a: str, b: str)`
- `__init__.tg` — `connect(path: str)`
- `__init__.tg` — `cur_kind(lx: Lexer)`
- `__init__.tg` — `cur_val(lx: Lexer)`
- `__init__.tg` — `decode_field(encoded: str)`
- `__init__.tg` — `drop_new_table(table_id: int, first_col: int)`
- `__init__.tg` — `eat_ident(lx: Lexer)`
- `__init__.tg` — `eat_kw(lx: Lexer, kw: str)`
- `__init__.tg` — `eat_op(lx: Lexer, op: str)`
- `__init__.tg` — `encode_field(raw: str, is_null: int)`
- `__init__.tg` — `eval_and(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `__init__.tg` — `eval_condition(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `__init__.tg` — `eval_operand(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `__init__.tg` — `eval_or(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `__init__.tg` — `eval_where_row(lx: Lexer, where_start: int, table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int)`
- `__init__.tg` — `exec_create_table(lx: Lexer, handle: int)`
- `__init__.tg` — `exec_delete(lx: Lexer, handle: int)`
- `__init__.tg` — `exec_insert(lx: Lexer, handle: int)`
- `__init__.tg` — `exec_pragma_query(lx: Lexer)`
- `__init__.tg` — `exec_select(lx: Lexer, handle: int)`
- `__init__.tg` — `exec_select_count(lx: Lexer, handle: int)`
- `__init__.tg` — `exec_transaction_noop(lx: Lexer)`
- `__init__.tg` — `exec_update(lx: Lexer, handle: int)`
- `__init__.tg` — `execute(handle: int, sql: str)`
- `__init__.tg` — `field_is_null(encoded: str)`
- `__init__.tg` — `fields_for_row(row_id: int)`
- `__init__.tg` — `fields_for_side(table_id: int, row_id: int)`
- `__init__.tg` — `find_conflict_row(table_id: int, ordinal: int, raw_value: str, skip_row: int)`
- `__init__.tg` — `find_index_str(lst: list[str], v: str)`
- `__init__.tg` — `find_table(handle: int, name: str)`
- `__init__.tg` — `finish_statement(lx: Lexer)`
- `__init__.tg` — `get_last_error()`
- `__init__.tg` — `is_arith_op(lx: Lexer)`
- `__init__.tg` — `is_digit_str(s: str)`
- `__init__.tg` — `is_ident(lx: Lexer)`
- `__init__.tg` — `is_ident_char(c: str)`
- `__init__.tg` — `is_ident_start(c: str)`
- `__init__.tg` — `is_kw(lx: Lexer, kw: str)`
- `__init__.tg` — `is_literal_start(lx: Lexer)`
- `__init__.tg` — `is_op(lx: Lexer, op: str)`
- `__init__.tg` — `is_reserved(lx: Lexer)`
- `__init__.tg` — `join_side_is_null(alias: str, col: str, table_a: int, alias_a: str, row_a: int, table_b: int, alias_b: str, row_b: int)`
- `__init__.tg` — `join_side_value(alias: str, col: str, table_a: int, alias_a: str, row_a: int, table_b: int, alias_b: str, row_b: int)`
- `__init__.tg` — `lex_fail(lx: Lexer, msg: str)`
- `__init__.tg` — `lex_ntok(lx: Lexer)`
- `__init__.tg` — `literal_is_null(lx: Lexer)`
- `__init__.tg` — `make_dummy_fields(table_id: int)`
- `__init__.tg` — `matching_rows(lx: Lexer, table_id: int, table_name: str, where_present: int, where_start: int)`
- `__init__.tg` — `next_autoincrement(table_id: int, ordinal: int)`
- `__init__.tg` — `order_key_value(idx: int, match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, colref: str)`
- `__init__.tg` — `parse_composite_pk(lx: Lexer, table_id: int)`
- `__init__.tg` — `parse_composite_unique(lx: Lexer, table_id: int)`
- `__init__.tg` — `parse_int(s: str)`
- `__init__.tg` — `parse_set_item(lx: Lexer, table_id: int, excluded_raw: list[str], excluded_null: list[int], sets: SetList)`
- `__init__.tg` — `parse_set_list(lx: Lexer, table_id: int, excluded_raw: list[str], excluded_null: list[int], sets: SetList)`
- `__init__.tg` — `parse_type_name(lx: Lexer)`
- `__init__.tg` — `project_value(alias: str, col: str, table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int)`
- `__init__.tg` — `query(handle: int, sql: str)`
- `__init__.tg` — `read_literal(lx: Lexer)`
- `__init__.tg` — `require_column(lx: Lexer, table_id: int, name: str)`
- `__init__.tg` — `resolve_colref(alias: str, colname: str, table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str)`
- `__init__.tg` — `resolve_set_rhs_raw(row_id: int, table_id: int, is_expr: int, base_raw: str, expr_col: str, expr_op: str, expr_rhs: str)`
- `__init__.tg` — `resolved_null(packed: int, table_a: int, fields_a: list[str], has_b: int, table_b: int, fields_b: list[str])`
- `__init__.tg` — `resolved_value(packed: int, table_a: int, fields_a: list[str], has_b: int, table_b: int, fields_b: list[str])`
- `__init__.tg` — `row_field_null(row_id: int, ordinal: int)`
- `__init__.tg` — `row_field_value(row_id: int, ordinal: int)`
- `__init__.tg` — `rows_less(i_idx: int, j_idx: int, match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, order_cols: list[str], order_dirs: list[str])`
- `__init__.tg` — `run_statement(lx: Lexer, handle: int)`
- `__init__.tg` — `set_last_error(msg: str)`
- `__init__.tg` — `skip_balanced(lx: Lexer)`
- `__init__.tg` — `skip_delete_action(lx: Lexer)`
- `__init__.tg` — `skip_pragma_value(lx: Lexer)`
- `__init__.tg` — `skip_where_expr(lx: Lexer, where_start: int, table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str)`
- `__init__.tg` — `sort_matches(match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, order_cols: list[str], order_dirs: list[str])`
- `__init__.tg` — `split_row(row: str)`
- `__init__.tg` — `tokenize(sql: str)`
- `__init__.tg` — `update_rows(lx: Lexer, table_id: int, row_ids: list[int], sets: SetList)`

## Dependencies

- `__init__.tg` → `hexcodec`
- `__init__.tg` → `strbytes`
