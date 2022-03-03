# General options

General options drives input and output files :

|Option|Usage|Format|Default|
|:--|:--|:--|:--|
|`data_in`|Folder containing `.sql` files that will be executed. It can be full or relative path.|string|`data/in` (Un*x) or `data\in` (Windows)|
|`data_out`|Folder where `.csv` files will be written.|string|`data/out` (Un*x) or `data\out` (Windows)|
|`prehooks`|Folder containing all scripts that will be executed BEFORE extraction. Scripts are executed in the same order your OS sorts files. Files must be executable to be launched (x mode in Un*x)|string|`hooks/prehook` (Un*x) or `hooks\prehook` (Windows)|
|`posthooks`|Folder containing all scripts that will be executed AFTER extraction. Scripts are executed in the same order your OS sorts files. Files must be executable to be launched (x mode in Un*x)|string|`hooks/posthook` (Un*x) or `hooks\posthook` (Windows)|
|`headers`|Defines if first line contains columns names.|boolean|`True`|
|`output_format`|Defines `.csv` file format. See Available encoding for available formats. There is a script available to get the list at the end of the document.|string|`utf_8`|
|`separator`|Defines separator for `.csv`. It is defined as `;` by default, as it is the most used separator I had to use.|string|`;`|
|`quotechar`|Defines which character will be used to enclose values containing separator.|string|`"`|
|`quote`|Defines when quotechar will be used. It is case-insensitive.|`minimal`, `nonnumeric`, `all` or `none`|`minimal`|
|`end_line`|Defines lines separator.|string|`\n` (Un*x) or `\r\n` (Windows)|
|`db_type`|Defines which driver my-excavator should use. Available options : `mysql`, `postgres`, `mssql`, `sqlite`|string|`mysql`|
|`stop_on_sql_error`|Should the script continue on SQL error ? You will get the "raw" error message.|boolean|`False`|

## Hooks behavior

All executable files will be launched with current working directory (it will not change working directory for `prehooks` or `posthooks` before launch).

ALL GENERAL and DATABASE options will be sent to hooks AS ENVIRONMENT VARIABLES, even if it has been set via another way. Params are NOT sent to hooks. All other environment variables are sent to hooks. All environment variables are sent UPPERCASE.

Example with this call :

```Shell
./my-excavator.py --general-output_format=iso8859_15
# Hooks will receive these environment variables
# GENERAL_data_in=data/in
# GENERAL_data_out=data/out
# ...
# GENERAL_OUTPUT_FORMAT=iso8859_15
# ...
# DATABASE_HOST=localhost
# ...
```

## Available encoding

To get available encoding, run this command :

```Shell
python -c "import encodings ; print (''.join(e + '\n' for e in sorted(set(encodings.aliases.aliases.values()))))"
```

Example output for Fedora 34 with Python 3.9.5. You may not have all these encoding available with lower versions of Python, or with another OS :

```Text
ascii
base64_codec
big5
big5hkscs
bz2_codec
cp037
cp1026
cp1125
cp1140
cp1250
cp1251
cp1252
cp1253
cp1254
cp1255
cp1256
cp1257
cp1258
cp273
cp424
cp437
cp500
cp775
cp850
cp852
cp855
cp857
cp858
cp860
cp861
cp862
cp863
cp864
cp865
cp866
cp869
cp932
cp949
cp950
euc_jis_2004
euc_jisx0213
euc_jp
euc_kr
gb18030
gb2312
gbk
hex_codec
hp_roman8
hz
iso2022_jp
iso2022_jp_1
iso2022_jp_2
iso2022_jp_2004
iso2022_jp_3
iso2022_jp_ext
iso2022_kr
iso8859_10
iso8859_11
iso8859_13
iso8859_14
iso8859_15
iso8859_16
iso8859_2
iso8859_3
iso8859_4
iso8859_5
iso8859_6
iso8859_7
iso8859_8
iso8859_9
johab
koi8_r
kz1048
latin_1
mac_cyrillic
mac_greek
mac_iceland
mac_latin2
mac_roman
mac_turkish
mbcs
ptcp154
quopri_codec
rot_13
shift_jis
shift_jis_2004
shift_jisx0213
tis_620
utf_16
utf_16_be
utf_16_le
utf_32
utf_32_be
utf_32_le
utf_7
utf_8
uu_codec
zlib_codec
```
