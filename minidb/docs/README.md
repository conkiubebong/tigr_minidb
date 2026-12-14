# tigr-minidb documentation

| Page | Read it for |
|---|---|
| [Using the store](usage.md) | handles, running statements, reading rows, errors |
| [SQL subset](sql.md) | the statements and expressions that are understood |
| [Limitations](limitations.md) | what is not enforced, not supported or surprising |
| [Troubleshooting](troubleshooting.md) | error messages and unexpected results |
| [Architecture](developers/architecture.md) | storage layout, row encoding, running the test |

## Platforms

The verified targets listed in `update.json` are Windows x64 and Linux x64. Other platforms have not been verified.

## Install

```
daomai install tigr-minidb
```

The import name is `minidb`. The package depends on `tigr-bytesutil`, which supplies the hex and UTF-8 conversion used to store fields.
