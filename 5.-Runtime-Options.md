
RQuery also provide many runtime options to run complex query, make the result more accurate, format output and show more extra information. <br/>

**Quick Links**<br/>
[--help](#--help--h)<br/>
[--readmode](#--readmode--r)<br/>
[--fileheader](#--fileheader--e)<br/>
[--buffsize](#--buffsize--b)<br/>
[--skip](#--skip--s)<br/>
[--recursive](#--recursive--c)<br/>
[--nameline](#--nameline--n)<br/>
[--progress](#--progress--p)<br/>
[--detecttyperows](#--detecttyperows--d)<br/>
[--textonly](#--textonly--t)<br/>
[--variable](#--variable--v)<br/>
[--outputformat](#--outputformat--o)<br/>
[--delimiter](#--delimiter--i)<br/>
[--fieldheader](#--fieldheader--f)<br/>
[--msglevel](#--msglevel--m)<br/>

-----------

# --help (-h)
`help` option will display the usage of rquery.<br/>
**Syntax**: `--help|-h`<br/>

**Example**<br/>

```
[oracle@oem-web-ss rquery]$ rq -h

Program Name: RQuery AKA RQ Version v1.0
Contact Email: fuyuncat@gmail.com
Search string block/file/folder using regular/delimiter/wildcard/ expression parttern, and filter/group calculate/sort the matched result. One command can do what grep/xgrep/sort/uniq/awk/wc/sed/cut/tr can do and more.

Usage: rquery [OPTION]... [FILE|FOLDER|VARIABLE]...  -q[uery] "p[arse] [w|d]/<regular expression>/[<quoters>/][r] | m[eanwhile] <expr> .. [where filter] | s[elect] <expr>... | [se]t field datatype,... | f[ilter] <filters> | group <expr>,... | [s]o[rt] <expr>,... | l[imit] n[,topN] | u[nique] " "file, folder or string to be queried"
...
```

-----------

# --readmode (-r)
`readmode` indicates rquery how to read the content from files, it can read either by buffer size or by lines.<br/>
**Syntax**: --readmode|-r buffer|line <br/>
If keyword `buffer` is provided, rquery will read the file content into a fixed-size buffer, the default size is 16384 (Which can be modified by option --buffsize); if keyword `line` is provided, rquery will read the file content line by line. If this option is not provided, the default read mode is buffer, with default buffer size 16384 .<br/>
**Note**: Generally, `buffer` mode is more efficient than `line` more, especially when reading large files. <br/>

**Example**<br/>

```
$ rq -r line -q "s count(1)" access.log
672
```

-----------

# --fileheader (-e)
`fileheader` indicates rqurey to read the file basic info only, not read the file content.  If this option is not provided, the default value is `no`.<br/>
**Syntax**: `--fileheader|-e [y[es]|n[o]]` <br/>
`yes` or `y` indicates to read the file header only, `no` or `n` indicates to read the file content. If no keyword is provided, the default value is `yes`. <br/>
**Note**: If you only want to do operations against the file itself, not the file content, e.g., searching file name, get file size, rename file, you can turn this option on, it will skip reading file content, hence, improve performance. <br/>

**Example**<br/>

```
$ ./rq -c -e -q "s filesize(@file), @file | f filesize(@file)>1000000" ./
3471402 ./samples/mydb_ora_63823.trc
429254130       ./apache_access_log.08072022
2446680 ./rquery.o
...
```

-----------

# --buffsize (-b)
`buffsize` indicates the size of the buffer when the read mode is `buffer`, it only works when the read mode is `buffer`. If this option is not provided, the default value is 16384. <br/>
**Syntax**: `--buffsize|-b <size>` <br/>

**Example**<br/>

```
$ rq -r buffer -b 8192 -q "s count(1)" access.log
673
```

-----------

# --skip (-s)
`skip` indicates how much buffer or how many lines to be skipped before matching the data. When the read mode is `buffer`, it will skip the specified size of content, when the read mode is `line`, it will skip the specified number of lines. If this option is not provided, the default value is 0.<br/>
**Syntax**: `--skip|-s <size | number of lines>` <br/>
**Note**: This option can help you to avoid processing those already processed data previously. For example, you can use it in a scheduled job to monitor an increasing log file. <br/>

**Example**<br/>

```
$ rq -r line -s 300 -q "s count(1)" access.log
372
```

-----------

# --recursive (-c)
`recursive` indicates rqurey to read the files in the subfolders recursively or not.  If this option is not provided, the default value is `no`.<br/>
**Syntax**: `--recursive|-c [y[es]|n[o]]` <br/>
`yes` or `y` indicates to read the files recursively, `no` or `n` indicates to read the files under the root folder only. If no keyword is provided, the default value is `yes`. <br/>

**Example**<br/>

```
$ rq -c -q "s @file, count(1) | g @file" logs/
logs/access.log 692
logs/g_access_log.loh   4855
logs/n1.log     10
logs/nswh_small.log     10
logs/result.lst 702
logs/sublogs/timezone.log       10
```

-----------

# --nameline (-n)
`nameline` indicates whether to use the data of the first line as field (column) name.  If this option is not provided, the default value is `no`.<br/>
**Syntax**: `--nameline|-c [y[es]|n[o]]` <br/>
`yes` or `y` indicates to use the data of the first line as field (column) name, `no` or `n` indicates not to use the data of the first line as field (column) name. If no keyword is provided, the default value is `yes`. <br/>
**Note**: Some files ( like .csv files) usually use the first line to store the column name. This option allows you to use them directly. If the option is specified, the first line is no long a part of data set. <br/>

**Example**<br/>

```
$ cat samples/csvnum.csv
h1 h2 h3
a  4d  1
b  5e  2
c  6f  3
$ rq -n -q "s h1" samples/csvnum.csv
a
b
c
```

-----------

# --progress (-p)
`progress` indicates show the processing progress or not.  If this option is not provided, the default value is `off`.<br/>
**Syntax**: `--progress|-c [on|off]` <br/>
`on` indicates to show the processing progress, `off` indicates not to show the processing progress. If no keyword is provided, the default value is `on`. <br/>
**Note**: It might take a while to process large files. Turning this option on allows you see the processing progress, it will show the percent of processed data and how long it took. Hence, you can estimate how much time remain to complete the whole task. <br/>

**Example**<br/>

```
$ rq -p -q "s count(1)" samples/athletes.csv
'samples/athletes.csv': 245745 bytes(29.18%) read in 2.082000 seconds.
...
```

-----------

# --detecttyperows (-d)
`detecttyperows` indicates how many rows will be used for detecting data type. If this option is not provided, the default value is 1.<br/>
**Syntax**: `--detecttyperows|-d <Row Number>` <br/>
**Note**: More rows to be used to detect the data type, the result will be more accurate. <br/>
**Note**: If the size of the field number is variable, each time the field number changed, it will trigger to detect the data types again. <br/>

**Example**<br/>
```
$ rq -q "s @1, datatype(@1)" samples/datatypes.txt
8       LONG
8.8     LONG
Eight   LONG
$ rq -d 3 -q "s @1, datatype(@1)" samples/datatypes.txt
8       LONG
8.8     DOUBLE
Eight   STRING
```

-----------

# --textonly (-t)
`textonly` indicates whether treat all fields as string. If this option is not provided, the default value is `No`.<br/>
**Syntax**: `--textonly|-t [y[es]|n[o]]` <br/>
`Yes` indicates to process all fields to string, `no` indicates to detect the data type against the content. If no keyword is provided, the default value is `yes`. <br/>
**Note**: If the size of the field number is variable, each time the field number changed, it will trigger to detect the data types again. If you only use string data type in your query, setting this option on will not detect the data type, hence, it will improve performance. <br/>

**Example**<br/>
```
$ rq -p -q "s sum(countword(@raw))" samples/mydb_ora_63823.trc
'samples/mydb_ora_63823.trc': 3471402 bytes(100.00%) read in 48.040000 seconds.
269851
$ ./rq -t -p -q "s sum(countword(@raw))" samples/mydb_ora_63823.trc
'samples/mydb_ora_63823.trc': 3471402 bytes(100.00%) read in 12.749000 seconds.
269851
```

-----------

# --variable (-v)
`variable` defines user defined variables to be used in rquery. The variable name can not be any one of the system variables (Please refer to the variable chapter). The user defined variable can be either a static variable (the value cannot be changed), a dynamic variable (the value can be changed by calculate the defined expression on each matched row), or an array variable whose data stored in the side work data set variable @R. <br/>
**Syntax**: `--variable|-v <name1>:<value1>[;<name2>:<value2>..]|<name1>:<initial value1>:<expression1>[:g][;<name2>:<initial value2>:<expression2>[:g]...]|r:<expression1>[:<filter>][;r:<expression2>...]` <br/>
**Note**: rquery supports three types of user defined variable: static variable, dynamic variable and array variable.<br/>
* If the variable is defined as `<name1>:<value1>`, it is a static variable. `<name1>` is the variable name, it will be referred as @name1 in rquery, for example, _@var_; `<value1>` is the value of the variable. The data type will be automatically detected.<br/>
* If the variable is defined as `<name1>:<initial value1>:<expression1>`, it is a dynamic variable. `<name1>` is the variable name; `<initial value1>` is the initial value of the variable. The `<expression1>` defines how the variable be set on each matched row. An optional `g` flag indicates whether the variable is a global variable. If the variable is set as a global variable, the data will not be reset after one file is completed when processing multiple files. The variable is a local variable by default.<br/>
* If the variable is defined as `r:<expression1>[:<filter>]`, it is an array variable. The array will be stored as the first side word data set in the variable `@R`. The calculated result of the `expression` on each matched row will be appended to the array. Multiple array variables can be defined in sequence. The `filter` is optional, if multiple array variables have a filter defined, only the first one takes effect.<br/>

**Note**: These three types of variables can be mixed defined. If multiple variables, they will be initialized and dynamically calculated according to their definition order, and all variables can be referred (with prefix `@`) in the dynamic variable expressions and array variable expressions. For example, in the variable definition, `-v "va:1;vb:0:@va+@1;r:@2/2:@3>@b;r@3-@b"`, `@va` is a static variable, whose value is `1`; `@vb` is a dynamic variable, whose value will be the result of `@va+@1`; and there are two array variables, if the matched row fulfills the condtion `@3>@b`, the results of the expressions `@2/2` and `@3-@b` will be appended to the arrays. <br/>
**Note**: The dynamic variable and array variable will be assigned new value (or new member) after a row is matched, before test the filter condition, thus the latest value can be used for filtering.<br/>
More examples can be found at [User defined Variables](#user-defined-variables) chapter. <br/>

**Example**<br/>
```
$ rq -v "v:1:@v*2;r:@1;r:@v" -q "s @raw,@r[1][2] | f @1=@r[1][1]" samples/dupids.txt -m error
1231    2
1231    2
11      8
23      16
11      8
255     64
21      128
121     256
21      128
1232    1024
```

-----------

# --outputformat (-o)
`outputformat` indicates to use which format to display the output result, the format can be `text` or `json`. If this option is not provided, the default value is text.<br/>
**Syntax**: `--outputformat|-o text|json` <br/>
**Note**: In `text` format, the default delimiter is a `tab` character, it can be changed by the `delimiter` option. <br/>

**Example**<br/>
```
$ rq -o json -q "s @1 as id, @2 as value" rand.txt
{
        "records": [
                {
                        "ID": "a",
                        "VALUE": "qwq"
                },
                {
                        "ID": "a",
                        "VALUE": "1213"
                },
                {
                        "ID": "b",
                        "VALUE": "1.3"
                },
                {
                        "ID": "b",
                        "VALUE": "1221"
                },
                {
                        "ID": "a",
                        "VALUE": "1"
                },
                {
                        "ID": "c",
                        "VALUE": "sf"
                }
        ],
        "MatchedLines": 6,
        "SelectedRows": 6
}
```

-----------

# --delimiter (-i)
`delimiter` sets the delimiter character or string to be used to separate the selected fields in `text` format. If this option is not provided, the default value is a `tab` character.<br/>
**Syntax**: `--delimiter|-d <character or string>` <br/>
**Note**: The special characters can be represented by escaped characters. `\t` for `tab`, `\n` for `newline`, `\r` for `return`, `\v` for `vertical tab`.<br/>

**Example**<br/>
```
$ rq -i "+++++" -q "s @1 as id, @2 as value" rand.txt
a+++++qwq
a+++++1213
b+++++1.3
b+++++1221
a+++++1
c+++++sf
```

-----------

# --fieldheader (-f)
`fieldheader` indicates whether to please the selected field names. If this option is not provided, the default value is a `no`.<br/>
**Syntax**: `--fieldheader|-f [on|off]` <br/>
`on` indicates to display the field names, `off` indicates not to display the field names. If no keyword is provided, the default value is `on`. <br/>
**Note**: Once the 'fieldheader' option set to on, a summary report will also be displayed at the of the output.<br/>

**Example**<br/>
```
$ rq -f -q "s @1 as id, @2 as value" rand.txt
ID      VALUE
--      -----
a       qwq
a       1213
b       1.3
b       1221
a       1
c       sf
Pattern matched 6 line(s).
Selected 6 row(s).
```

-----------

# --msglevel (-m)
`msglevel` indicates what logging messages should be displayed, the available levels include, `INFO`, `WARNING`, `ERROR` and `FATAL`. If this option is not provided, the default message level is a `FATAL`.<br/>
**Syntax**: `--msglevel|-m <message level>` <br/>
The message can help you to identify the root cause of a problem. For example, you might have a syntax error in the commands, or the data is not passed as you expected.<br/>
**Note**: Once the a message level is set, the messages with higher priority will also be displayed. For example, if the message level is set to `ERROR`, then all `ERROR` and `FATAL` messages will be displayed.<br/>

**Example**<br/>
```
$ rq -q "s @1, @1+1" samples/datatypes.txt -m error
ERROR:Invalid DOUBLE data detected!
8       9
8.8     9.8000000000000007
Eight   1.0185579797423812e-312
```

-----------

