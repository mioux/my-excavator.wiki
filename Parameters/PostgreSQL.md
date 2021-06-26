# Postgres options

General.db_type must be set to `postgres`

Database options that drive the Postgres options :

|Option|Usage|Format|Default|
|:--|:--|:--|:--|
|url|PostgreSQL connection string (For example : `postgres://localhost`)|`string`|Empty string|
|minconn|Minimum size of connection pool (only one should be used)|`int`|`1`|
|maxconn|Maximum size of connection pool (only one should be used, set to 10 by default)|`int`|`10`|
|iddle_timeout|Closes connection if no command is sent after `iddle_timeout` seconds.|`int`|`600`|
|readonly|Is connection read only. Warning ! Contrary to default Postgres option, THIS IS SET TO `True`.|`bool`|`True`|

For more information, you can check [Postgres documentation](https://postgres-py.readthedocs.io/en/latest/).
