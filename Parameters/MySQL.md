# MySQL options

General.db_type must be set to `mysql`

Database options drives the PyMySQL options :

|Option|Usage|Format|Default|
|:--|:--|:--|:--|
|host|Host name or IP address to MySQL server.|`string`|`None`|
|port|Port used for connection.|`int`|`0`|
|user|MySQL user name|`string`|`None`|
|password|MySQL password. WARNING ! It is plaintext. You MUST protect it your way (by cyphering your hard disk, or by using key manager).|`string`|`None`|
|database|Default database to connect.|`string`|`None`|
|bind_address|If your client has multiple IPs, you can chose which one will be used (and thus which network interface will be used)|`string`|`None`|
|unix_socket|Un*x only. Connect MySQL through socket.|`string`|`None`|
|read_timeout|Read timeout. Crashes if a SQL script takes more than `read_timeout` seconds to execute. `None` or `0` means unlimited.|`int`|`None`|
|write_timeout|Write timeout. Crashes if a SQL script takes more than `read_timeout` seconds to execute. `None` or `0` means unlimited.|`int`|`None`|
|charset|Charset used by your connection. See your server documentation for more informations (there is too many differences between versions)|`string`|Empty string|
|sql_mode|Sets SQL_MODE for your connection. See your server documentation for more informations (there is too many differences between versions)|`string`|`None`|
|read_default_file|Defines if your client will read `my.cnf` files. See your server documentation for more informations.|`string`|`False`|
|conv|Conversion dictionary used instead of the default one. See [this page](https://pymysql.readthedocs.io/en/latest/modules/connections.html) for more informations.|`string`|`None`|
|use_unicode|Set if strings are treated as unicode.|`bool`|`True`|
|client_flag|Set client flags. If one or more scripts must execute multiple queries, you MUST set this value to 65536. This value is a bitwise, if you want to enable multiple options, just add it. See next section for more informations.|`int`|`0`|
|init_command|Run this SQL script before THE FIRST script.|`string`|`None`|
|connect_timeout|Connection crashes if it takes more than `connect_timeout` seconds to complete. Value must be set between 1 and 31536000.|`int`|`10`|
|ssl|DO NOT SET FOR NOW !|`string`|`None`|
|read_default_group|Set the group read in `my.cnf` file.|`string`|`False`|
|autocommit|Autocommit transactions. You should not enable this if your scripts does not write data.|`bool`|`False`|
|local_infile|Enables `LOAD DATA LOCAL INFILE` to import file from local machine instead of server machine (or with current user rights instead of mysql's user one)|`string`|`False`|
|max_allowed_packet|Set max packet size when using `LOAD DATA LOCAL INFILE`. Default value is 16MiB |`int`|`16777216`|
|defer_connect|Don't connect to MySQL before first SQL command. If set to true, it will run prehooks BEFORE connection check. If set to false, the scipt will crash if the connection fails BEFORE prehooks.|`bool`|`False`|
|server_public_key|SHA256 authentication plugin public key value.|`string`|`None`|
|binary_prefix|Adds a `b` prefix before bytes and bytearrays.|`bool`|`False`|

For more informations, you can check [PyMySQL documentation](https://pymysql.readthedocs.io/en/latest/modules/connections.html).
You can see that `ssl_*` options are not used. This is for backward compatibility with 0.9+ which is used by Debian 10 and 0.10+ used by CentOS/Redhat 8.

## Client flags

Client flags are set via bitmask, but must be provided as decimal value. To enable 2 options, just add it.

Launch this command to get available options (bash).

```Shell
python3 << EOF
from pymysql.constants import CLIENT

print ('CLIENT.CAPABILITIES', CLIENT.CAPABILITIES)
print ('CLIENT.COMPRESS', CLIENT.COMPRESS)
print ('CLIENT.CONNECT_WITH_DB', CLIENT.CONNECT_WITH_DB)
print ('CLIENT.FOUND_ROWS', CLIENT.FOUND_ROWS)
print ('CLIENT.IGNORE_SIGPIPE', CLIENT.IGNORE_SIGPIPE)
print ('CLIENT.IGNORE_SPACE', CLIENT.IGNORE_SPACE)
print ('CLIENT.INTERACTIVE', CLIENT.INTERACTIVE)
print ('CLIENT.LOCAL_FILES', CLIENT.LOCAL_FILES)
print ('CLIENT.LONG_FLAG', CLIENT.LONG_FLAG)
print ('CLIENT.LONG_PASSWORD', CLIENT.LONG_PASSWORD)
print ('CLIENT.MULTI_RESULTS', CLIENT.MULTI_RESULTS)
print ('CLIENT.MULTI_STATEMENTS', CLIENT.MULTI_STATEMENTS)
print ('CLIENT.ODBC', CLIENT.ODBC)
print ('CLIENT.NO_SCHEMA', CLIENT.NO_SCHEMA)
print ('CLIENT.PROTOCOL_41', CLIENT.PROTOCOL_41)
print ('CLIENT.SECURE_CONNECTION', CLIENT.SECURE_CONNECTION)
print ('CLIENT.SSL', CLIENT.SSL)
print ('CLIENT.TRANSACTIONS', CLIENT.TRANSACTIONS)
EOF
```

Example results for Fedora 34 with Python 3.9 (These variables should not change between different clients) :

```Text
CLIENT.CAPABILITIES 3842565
CLIENT.COMPRESS 32
CLIENT.CONNECT_WITH_DB 8
CLIENT.FOUND_ROWS 2
CLIENT.IGNORE_SIGPIPE 4096
CLIENT.IGNORE_SPACE 256
CLIENT.INTERACTIVE 1024
CLIENT.LOCAL_FILES 128
CLIENT.LONG_FLAG 4
CLIENT.LONG_PASSWORD 1
CLIENT.MULTI_RESULTS 131072
CLIENT.MULTI_STATEMENTS 65536
CLIENT.ODBC 64
CLIENT.NO_SCHEMA 16
CLIENT.PROTOCOL_41 512
CLIENT.SECURE_CONNECTION 32768
CLIENT.SSL 2048
CLIENT.TRANSACTIONS 8192
```

If you want to enable MULTI_RESULTS and MULTI_STATEMENTS, set `client_flag` to 196608 (which is 65536 + 131072).
