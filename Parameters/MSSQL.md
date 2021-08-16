# Postgres options

General.db_type must be set to `mssql`

Database options drives the mssqloptions :

|Option|Usage|Format|Default|
|:--|:--|:--|:--|
|server|Database host. (NO INSTANCE HERE).|`string`|`.`|
|user|Database username. (Can be set with domain as `r'DOMAIN\user'`). Leave blank for Trusted connection.|`string`|`None`|
|password|Password. Warning: this is plaintext. You should protect it. Leave blank for Trusted connection.|`string`|`None`|
|database|Default database to connect to.|`string`|`None`|
|timeout|Query timeout in seconds. 0 for unlimited.|`int`|`0`|
|login_timeout|Login timeout in seconds. 0 for unlimited.|`int`|`60`|
|charset|Charset used to connect to the database.|`string`|`UTF-8`|
|host|Database host AND instance to connect to.|`string`|Empty string|
|appname|Set the application name. It is used for audit.|`string`|`my-excavator`|
|port|Port to connect to.|`int`|`1433`|
|conn_properties|SQL queries to send to the server once connected.|`string`|`None`|
|autocommit|Turns on or off autocommit.|`bool`|`False`|
|tds_version|TDS protocol version to use.|`string`|`None`|

For more informations, you can check [pymssql documentation](https://pymssql.readthedocs.io/en/stable/ref/pymssql.html).

## Warning

Currently, setting timeout or login_timeout has a process-wide effect because the FreeTDS db-lib API functions used to implement such timeouts have a global effect.
