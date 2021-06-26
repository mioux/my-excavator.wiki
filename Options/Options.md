# Options

Options are composed of 3 items :

- Option SECTION (`general`, `database`, `param-*`)
- Option NAME (see each section page in `Parameters`)
- Option VALUE

## In `config.ini`

SECTION and NAME must be down case. An option is defined as this :

```INI
[SECTION]
NAME=VALUE
```

Example :

```INI
[general]
data_in=/mnt/sqlfiles/
data_out=/mnt/outfiles/

[database]
host=10.42.0.128
user=extract_user
password=plain-text-password

[param-int]
my_var=7
```

## Via environment variables

SECTION and NAME can be uppercase. It will be down cased by the script. An environment variable is defined like this :

```Shell
SECTION_NAME=VALUE
```

Example (with bash) :

```Shell
#!/bin/bash

# This parameter will NOT be available in script, as it has not been exported
DATABASE_HOST=10.42.0.128

# This works
DATABASE_USER=extract_user
export DATABASE_USER

# This works too
export DATABASE_PASSWORD=plain-text-password
export PARAM_INT_my_var=7

# These work too
DATA_IN=/mnt/sqlfiles/ data_out=/mnt/outfiles/ ./my-excavator.py
```

## Via command-line option

SECTION and NAME must be down case. WARNING : variable names contains UNDERSCORE `_`, not dash `-` A command line option is defined like this :

```Shell
--SECTION-NAME=value
```

Example :

```Shell
./my-excavator.py --general-data_in=/mnt/sqlfiles/ --general-data_out=/mnt/outfiles/ --param-int-my_var=7
```

## Script behavior

Options are read in this order :

1. `config.ini`
2. Environment variable
3. Command line parameter

Each redefinition overwrites the previous value. If an option is provided multiple times, only the last one is kept.
