# Postgres options

General.db_type must be set to `sqlite3`

Database options drives the Postgres options :

|Option|Usage|Format|Default|
|:--|:--|:--|:--|
|database|Either URI, filename or `:memory:`. URI can be used to add parameters to the connection (See: (link)[https://www.sqlite.org/uri.html]). If so, `uri` must be set to `True`.|`string`|`:memory:`|
|timeout|Connection timeout, if the file is used by multiple processes.|`int`|`5`|
|detect_types|Turns on type detection. 2 options are available (See: (link)[https://docs.python.org/3/library/sqlite3.html#sqlite3.PARSE_DECLTYPES] and next section). |`int`|`0`|
|isolation_level|Set isolation level for connection. Value can be set in `DEFERRED`, `IMMEDIATE`, `EXCLUSIVE`. See (documentation)[https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.isolation_level] for more information.|`string`|`IMMEDIATE`|
|check_same_thread|If set to `True`, only one connection can use the file.|`bool`|`True`|
|cached_statements|Number of cached statements.|`int`|`True`|
|uri|If set to `True`, `database` is treated as URI and not filename.|`bool`|`False`|

For more informations, you can check [SQLite documentation](https://docs.python.org/3/library/sqlite3.html).

## detect_types values

To enable type detection, you have 2 options that can be used together:

- PARSE_DECLTYPES = 1
- PARSE_COLNAMES = 2
- PARSE_DECLTYPES and PARSE_COLNAMES = 3
