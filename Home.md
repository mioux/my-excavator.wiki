# my-excavator

This script takes all `.sql` files in a folder, executes it with named parameters, and outputs its results into CSV file.

Thanks to python, all parameters are escaped and thus, should be protected against SQL injections.

This engine can execute pre-hook scripts, and post-hook scripts (respectively, just before running SQL and just after running it)

There are 3 types of parameters

- `general` parameters drives input and output data ([[details|General]])
- `database` parameters contains all databases options ([[MySQL|MySQL]], [[Postgres|PostgreSQL]], [[SQLite3|SQLite3]], [[MS SQL Server|MSSQL]])
- `param-*` parameters are sent as SQL parameters (* is parameter's type: `int`, `double`, `datetime`, `string`) ([[details|Parameters]])

Parameters can be sent to script by 3 ways :

- In `config/config.ini`
- Via environment variables
- Via command-line option

See [Options](https://github.com/mioux/my-excavator/wiki/Options) page for details
