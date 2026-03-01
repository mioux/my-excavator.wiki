# MSSQL options

General.db_type must be set to `mssql`

Database options drives the mssqloptions :

|Option|Usage|Format|Default|
|:--|:--|:--|:--|
|server|Database host. Format : `<host\|ip>[\instance][,port]`|`string`|`.`|
|uid|Database username. Leave blank for Trusted connection.|`string`|`None`|
|pwd|Password. Warning: this is plaintext. You should protect it. Leave blank for Trusted connection.|`string`|`None`|
|Authentication|Authentication type in `SqlPassword`, `ActiveDirectoryPassword`, `ActiveDirectoryIntegrated`, `ActiveDirectoryInteractive`, `ActiveDirectoryMsi`, `ActiveDirectoryServicePrincipal`|`string`|`None`|
|Trusted_Connection|If set to Yes, connects with Windows username instead of uid/pwd|`bool`|`False`|
|database|Default database to connect to.|`string`|`None`|
|Encrypt|Set encryption: `yes` = mandatory, `no` = optional, `strict` = TLS 1.3|`string`|`yes`|
|TrustServerCertificate|If set to Yes, don't check the server certificate|`bool`|`no`|
|HostnameInCertificate|Specifies the hostname to validate against the server certificate|`string`|`None`|
|ServerCertificate|Specifies the path to the server certificate file for validation|`string`|`None`|
|ServerSPN|Specifies the Service Principal Name (SPN) of the server for Kerberos authentication|`string`|`None`|
|MultiSubnetFailover|When set to `yes`, enables faster detection of and connection to the currently active server in AlwaysOn Availability Groups|`bool`|`None`|
|ApplicationIntent|Specifies the application workload type when connecting to AlwaysOn : `ReadWrite` (default) or `ReadOnly`|`string`|`ReadWrite`|
|ConnectRetryCount|Number of connections to try if failures (0-255)|`int`|`1`|
|ConnectRetryInterval|Time in seconds between each of the connections|`int`|`10`|
|KeepAlive|TCP Keep alive time in seconds|`int`|`30`|
|KeepAliveInterval|Time between each TCP Keep Alive packets|`int`|`1`|
|IpAddressPreference|Type of connection in `IPv4First`, `IPv6First`, `UsePlatformDefault`|`string`|`UsePlatformDefault`|
|PacketSize|Network packet size in bytes |`int`|`4096`|
|timeout|Query timeout in seconds. 0 for unlimited.|`int`|`0`|
|autocommit|Turns on or off autocommit.|`bool`|`False`|

For more informations, you can check [mssql-python documentation](https://github.com/microsoft/mssql-python/wiki/Connection-to-SQL-Database).

## Warning

!! REMEMBER !! autocommit is FALSE by default !! If you need to change data, remember to activate it or finish your script witha COMMIT !!
