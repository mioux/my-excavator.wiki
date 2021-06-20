# Parameters

Parameters are sent with types. All typed parameters will be checked before sending it to SQL script.

There are only 4 types recognized by the script : `int`, `string`, `double` and `datetime`

See [[Options||Options]] page for a reminder on how to set parameters.

|Parameter type|Format|Comment|
|:--|:--|:--|
|int|`###0`|Only digits are available. No separator|
|double|`###0.#`|Digits and dot are available. No separator, dot and decimals is optionals.|
|datetime|`YYYYMMDD` or `YYYYMMDD HH:MM:SS`|This is an universal SQL format. WARNING : Hour must be set in 24 hour format. No timezone available.|
|string|Anything|String must NOT be escaped for SQL (it will be automatically escaped by the engine). WARNING : You MUST escape your string for your shell. For INI file, see [configparser](https://docs.python.org/3/library/configparser.html) documentation.|
