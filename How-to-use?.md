## Index
-----------
1. [Introduction](#introduction)
2. [Execution Mode](#execution-mode)
3. [Query Command Options](#query-command-options)
4. [Runtime Options](#runtime-options)
5. [Variables](#variables)
6. [Functions](#functions)

## Introduction
-----------

RQuery (A.K.A. rq) is a command line based text search tool.
<p>
It can find the specified content from the specified text content, such as log files of nginx/Apache, formatted text files such as csv/tsv, and even any other text file with disorganized structure. The content can be further grouped, analyzed, sorted, deduplicated, formatted, replaced, and even output in a tree structure using some simple query processing options.<br/>
The following is the detailed function introduction of rquery.
</p>

A quick example -- list the files with size greater than 10000 Bytes under a folder :<br/>
`ls -l /tmp/ | rq -q "s @9, @5 | f @5>10000"`

-----------
## Execution Mode

rquery supports two execution modes: command line mode and console mode

***

In command line mode, rquery can receive text content input in several ways: <br/>
 * A single filename is entered as a parameter<br/>
   For example: `rq [runtime options] [-q "<query commands>"] myfile`<br/>
 * Multiple file names are entered as parameters<br/>
   For example: `rq [runtime options] [-q "<query commands>"] myfile1 myfile2 ...`<br/>
 * A single folder is entered as a parameter<br/>
   For example: `rq [runtime options] [-q "<query commands>"] folder/`<br/>
 * Multiple folders are entered as parameters<br/>
   For example: `rq [runtime options] [-q "<query commands>"] folder1/ folder2/ ...`<br/>
 * File or folder fuzzy match input as parameter<br/>
   For example: `rq [runtime options] [-q "<query commands>"] /var/log/*/access_*.log`<br/>
 * The text content is entered directly as a parameter<br/>
   For example: `rq [runtime options] [-q "<query commands>"] "The text to te processed"`<br/>
 * Receive output from other commands as input via pipe<br/>
   For example: `echo "${var}" | rq [runtime options] [-q "<query commands>"]`<br/>


***

Adding the `--console` option puts rquery into console mode. Then execute commands in the console to set the input content, search method, output format, etc.<br/>
For example: `rq [runtime options] --console`<br/>
```
rquery >load access.log
File is loaded.
```

-----------

## Query Command Options
Query commands for rquery are given with the `-q "<query commands>"` or `--query "<query commands>"` options, which are the only mandatory options in rquery.<br/>
Multiple query commands are separated by `|`, and there is no sequence requirement between query commands. For example, select can be before or after filter.<br/>
But if there are multiple identical commands appearing, the content of the latter command will replace the content of the former.<br/>
For example: `rq -q "s @1, @2 | s @1" myfile`, will only output `@2` content.<br/>
**Note**: To make sure we can get the accurate result as expected, we will use the first matched row by default to detect the data type of each field (column). We currently support four data types: _string_, _long_, _double_ and _date_ . If mixed data type involved in an expression, the most compatible data type will be adopted. The compatibilities of different data types are listed below,<br/>

<html>
<body>
<!--StartFragment-->

compatibility | long | double | date | string
-- | -- | -- | -- | --
long | long | double | string | string
double | double | double | string | string
date | string | string | date | string
string | string | string | string | string

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>


The following are all query command options available in the current version:<br/>

**Quick links**<br/>
- [parse](#parse-abbr-p)<br/>
- [select](#select-abbr-s)<br/>
- [filter](#filter-abbr-f)<br/>
- [sort](#sort-abbr-o)<br/>
- [unique](#unique-abbr-u)<br/>
- [duplicate](#duplicate-abbr-d)<br/>
- [limit](#limit-abbr-l)<br/>
- [group](#group-abbr-g)<br/>
- [set](#set-abbr-t)<br/>
- [tree](#tree-abbr-h)<br/>
- [meanwhile](#meanwhile-abbr-m)<br/>
- [extrafilter](#extrafilter-abbr-e)<br/>
- [report](#report-abbr-r)<br/>
- [file output](#file-output--or-)<br/>

-----------

### parse (Abbr. p)
`parse` command indicates how to parse the text content to fields (AKA. Columns). <br/>
**Syntax**: `parse [d|w|q|l]/<pattern>/[<quoters>/][r|s|w]` <br/>
d|w flag indicate the parsing mode. RQuery supports three parsing modes.<br/>
* Delimiter Mode: `d` flag is specified. <br/>
In this mode, the pattern string is a string to be used to split the fields. For example, `p d/-/` specify `-` as the delimiter, a text line, like "abc-def-ghi" will be split to three fields.<br/>
The quoters specify the quoters (need to be paired) to quote the fields, the delimiters quoted between the quoters will be ignored. `p d/ /[]/` indicates the fields might be quoted by "[]", after the string line "aaa [12 333 21]", the second field is "[12 333 21]"<br/>
Extra flags in the tail can be used to specify more parsing behaviors.<br/>
   - `r` flag indicates the command to treat the repeated delimiters as one delimiter. For example, `p d/-/r` will split "abc--def" to two fields. If `s` is not provided, it will be split to three fields. <br/>
   - `s` flag indicates the command to reserve leading space need if a space is specified as a delimiter, otherwise, the leading space will be trimmed. For example, `p d/ /` will treat " abc" as one field, as the space is trimmed, while `p d/ /s` will treat it as two fields.<br/>
   - `c` flag indicates the command to treat each character instead of a whole string as delimiter. For example, `p d/-,/c` will split "abc-def,ghi" to three fields. If `c` is not provided, it will use the whole string to as delimiter. <br/>

   **Note**: If `parse` command is not provide, a space as a delimiter will be used by default, '""' will be the field quoters, and the delimiter can be repeated, which is equivalent to `p d/ /""/r` .<br/>
   **Note**: As `|` is a special character being used to split the query commands, if a `|` needs to be involved in the pattern string, it needs to be escaped using `\`, for example, `p d/\|/` .<br/>

* Wildcard Mode: `w` flag is specified. <br/>
In this mode, `*` in the pattern string will match one or more characters. For example, `p w/*-*.*/` will treat "ab-c.txt" as three fields, "ab", "c" and "txt".<br/>

* Line Mode: `l` flag is specified. <br/>
In this mode, the whole line will be treated as one field. It will more efficient than other modes if you don't need to split the lines.<br/>

* Quick Mode: `q` flag is specified. <br/>
In this mode, the whole line will returned if it matches the patter. This mode is much faster than other modes.<br/>
**Note**: all other query commands will not be available in this mode. <br/>
Extra flags in the tail can be used to specify more parsing behaviors.<br/>
   - `r` flag indicates to match regular pattern. <br/>
   - `w` flag indicates to match wildcard pattern. <br/>
   - If no flag is provided, it will match the lines containing the pattern string.<br/>

* Regular Expression Mode: None flag specified. <br/>
In this mode, the pattern string is a regular pattern expression. For example, `p /(\S+) (\S+) (\S+) \[([^\n]+)\]/`<br/>
The regular pattern expression can include named group, which can be used as field names in the other query commands. For example, `p /(?P<host>\S+) (\S+) (?P<user>\S+) \[(?P<time>[^\n]+)\]/ | s host, time`<br/>
A regular expression pattern is formed by a sequence of characters. <br/>
Regular expression operations look sequentially for matches between the characters of the pattern and the characters in the target sequence: In principle, each character in the pattern is matched against the corresponding character in the target sequence, one by one. But the regex syntax allows for special characters and expressions in the pattern:<br/>
More regular expression info can be found at [ECMAScript](https://cplusplus.com/reference/regex/ECMAScript/) and [regular-expressions.info](https://www.regular-expressions.info/refext.html).<br/>

**Example**<br/>
```
$ rq -q "p d/-/ | s @3" "abc-def-ghi"
ghi
$ rq -q "p w/*-*.*/ | s @3" "ab-c.txt"
txt
$ rq -q "p /(?P<host>\S+) (\S+) (?P<user>\S+) \[(?P<time>[^\n]+)\]/ | s host, time" "192.168.1.1 index.htm 200 [2022-11-08 15:18:58] some other stuff"
192.168.1.1     2022-11-08 15:18:58
```

-----------

### select (Abbr. s)
`select` specify the expressions to be returned/displayed. <br/>
**Syntax**: `select <expression1>[ as <alias1>][, <expression2>[ as <alias2>] ...]`<br/>

**Note**: If the select command is not provided, the entire line of output will be selected by default, which is equivalent to `select @raw`, where `@raw` is a system variable that refers to the entire record.<br/>

**Example**<br/>
```
$ rq -q "s @1, @7*2" timezone.log
192.168.1.2     600
192.168.1.1     600
192.168.1.3     600
192.168.1.1     600
192.168.1.1     600
192.168.1.1     600
192.168.1.3     600
192.168.1.1     600
192.168.1.2     600
192.168.1.2     600
```

-----------

### filter (Abbr. f)
`filter` command will use the provided logical expression(s) to fetch those only matched rows/lines. <br/>
**Syntax**: `filter <logical expression(s)>` <br/>
A logical expression will use a logical operator to compare the expressions on both sides. For example, `count > 100`. <br/>
The supported logical operators include,<br/>
 * `>`: The result of the left expression is larger than the result of the right expression. For example, `8 > 2` returns true. <br/>
 * `>=`: The result of the left expression is larger than or equal to the result of the right expression. For example, `8 >= 8` returns true. <br/>
 * `<`: The result of the left expression is less than the result of the right expression. For example, `5 < 10` returns true. <br/>
 * `<=`: The result of the left expression is less than or equal to the result of the right expression. For example, `10 <= 10` returns true. <br/>
 * `=`: The result of the left expression is equal to the result of the right expression. For example, `'A' = 'a'` returns false. <br/>
 * `!=`: The result of the left expression is not equal to the result of the right expression. For example, `'A' != 'a'` returns true. <br/>
 * `like`: The result of the left expression is matched to the result of the right expression using wildcard characters. Wildcard character `*` matches one or more characters, `?` matches one character. For example, `'Abcdefghi' like 'Abc?ef*'` returns true. <br/>
 * `nolike`: The result of the left expression is not matched to the result of the right expression using wildcard characters. Wildcard character `*` matches one or more characters, `?` matches one character. For example, `'Abcdefghi' nolike 'aaa?ef*'` returns true. <br/>
 * `reglike`: The result of the left expression is matched to the result of the right expression using regular expression. For example, `'ABC' reglike '(ABC|abc)'` returns true. <br/>
 * `noreglike`: The result of the left expression is not matched to the result of the right expression using regular expression. For example, `'123' noreglike '(ABC|abc)'` returns true. <br/>
 * `in`: The result of the left expression is one of the results of the right expressions quoted by parentheses `()`. For example, `'A' in ('A', 'B', 'C')` returns false. <br/>
 * `noin`: The result of the left expression is not any of the results of the right expressions quoted by `()`. For example, `'A' noin ('1', '2', '3')` returns false. <br/>

Multiple logical expressions can be joined together to do filtering. The operators to be used to join multiple logical expression include, <br/>
 * `and`: The results of both sides need to be true to get a true result returned, otherwise, it will return false. For example, `1=1 and 'A'='a'` returns false. <br/>
 * `or`: If the result of any sides is true, it will return true, otherwise, it will return false. For example, `1=1 or 'A'='a'` returns true. <br/>
'and' have a higher priority than `or`, which means if multiple `and` and `or` are involved in an expression, `and` will be compared first. For example, `b'='b' or 1=2 and 'a'='A'` returns true. <br/>

Parentheses `()` can be used to get the higher priority, from inside to outside. For example, `1=2 and ('a'='A' or 'b'='b')` returns false. <br/>

**Note**: You can use a special macro functions `all()` or `any()` to compare a range of field involved expressions to another expression. The `all()` expression will return true only if all expressions expanded from it tested true; The `any()` expression will return true if any one of expressions expanded from it tested true. More information can be found the function chapter.<br/> 

**Example**
```
$ rq -q "p d/ /\"\"[]/ | s @1, @7 | f @1 like '*127.0.0.1*' and @7=200" access.log
"127.0.0.1, 184.84.150.166"     200
"127.0.0.1, 23.32.5.161, 23.55.242.141" 200
"127.0.0.1, 104.88.70.101"      200
"127.0.0.1, 23.35.16.141"       200
"127.0.0.1, 23.44.4.157"        200
"127.0.0.1, 104.77.173.61"      200
"127.0.0.1, 23.47.73.52"        200
"127.0.0.1, 23.32.60.20"        200
"127.0.0.1, 23.54.30.79"        200
```

-----------

### sort (Abbr. o)
`sort` command will sort the result set according to the specified sorting key value order. <br/>
**Syntax**: `sort <expression1>|<selection sequence number1> [asc|desc] [, <expression2>|<selection sequence number2> [asc|desc] ...]` <br/>
The sorting key can be an expression, or an integer number represent the sequence of a selection part. For example, `o @1+@2` will sort the result set according to the order of result of @1+@2 in each row; `s @1, @2 | o 1` will sort the result set according to the order of @1 (the 1st part of the selections). <br/>
Keywords `asc` indicates the order is ascent (from the smallest to the largest); `desc` indicates the order is descent (from the largest to the smallest). default is `asc`.<br/>
If multiple sorting keys specified, it will sort by the 1st key, then the 2nd key and so on. <br/>

**Example**<br/>

```
$ rq -q "s @1, @2 | o 2" list.txt
001     jane
005     jane
008     jane
004     janez
002     kwood
006     kwood
009     kwood
003     pchow
007     pchow
010     pchow
```

-----------

### unique (Abbr. u)
`unique` command will eliminate the duplicated records or/and selection field to make sure each row in the result set is unique. <br/>
**Syntax**: `unique` [(r)ecord][(f)ield] <br/>
`(r)ecord` indicates to make the records unique, `(f)ield` indicates to make the selection fields unique, they can be combined to gother. If no option is provided, `record` is the default value. <br/>

**Example**<br/>

```
$ rq -q "s @2 | u" list.txt
jane
kwood
pchow
janez
```

-----------

### duplicate (Abbr. d)
`duplicate` command will make specific number of copies of the records fulfilled the filter condition. <br/>
**Syntax**: `unique` <number expression>[ where <filter condition>] <br/>
<number expression> is a expression to generate an integer number. <filter condition> is optional, it can be used to choose which records need to be duplicated. <br/>

**Example**<br/>

```
$ rq -q "p d/ /\"\"[]/ | s @6,count(1),@dupid |g @6 | o 2 | d 2 where count(1)>100" logs/g_access_log.loh
406     1       1
403     25      1
404     59      1
200     626     1
200     626     2
302     4073    1
302     4073    2
```

-----------

### limit (Abbr. l)
`limit` command will limit the number of output result. <br/>
**Syntax**: `limit <maximum number> | <bottom sequence number>, <top sequence number>` <br/>
`limit` accepts only integer numbers. If only one integer number is provided, it will represent the maximum number of the output result. If two integer numbers are provided, the first number represent the sequence number of the starting output result, the second number represent the sequence number of the ending output result. <br/>
**Note**: If `sort` command is also involved, it will sort the result set first, then limit the output according to the sorted sequence number.<br/>

**Example**<br/>

```
$ rq -q "s @1, @2 | l 3" list.txt
001     jane
002     kwood
003     pchow
$ rq -q "s @1, @2 | l 6, 8" list.txt
006     kwood
007     pchow
008     jane
$ rq -q "s @1, @2 | l 3 |o 2" list.txt
001     jane
005     jane
008     jane
```

-----------

### group (Abbr. g)
`group` command will group the result set according to the specified group keys, and the aggregation calculation functions can be applied. <br/>
**Syntax**: `group <expression1>[, <expression2> ...]` <br/>
The available aggregation functions include, `sum`, `count`, `uniquecount`, `average`, `max`, `min`, `grouplist`, please refer to the function section to get more information.<br/>
**Note**: The aggregation functions can be applied to the filter, but we recommend to use `extrafilter` to filter the aggregation function result. <br/>

**Example**<br/>

```
$ rq -q "s @2, count(1) | g @2 | f count(1)>1" list.txt
jane    3
kwood   3
pchow   3
```

-----------

### set (Abbr. t)
`set` command will set the data type for specified fields (columns). <br/>
**Syntax**: `set <field1> <data type> [date format] [, <field2> <data type> [date format] ...]` <br/>
We currently support four data types: `string`, `long`, `double` and `date`. The correct data type will help us to get the accurate result. For example, if "11" and "9" are treated as `string`, "11" is less than "9", if they are treated as `long`(integer), 11 is greater than 9.<br/>
By default, we will use the first matched row to detect the data type of each field (column). Sometimes, the detected result might not be accurate enough, we can set more rows to be used to detect the data type using the option `--detecttyperows`. Alternatively, we can use `set` command to set the data type of the specified field directly. <br/>
If you set a `date` type, you can also specify the date format. Otherwise, rquery will try to detect the date format. <br/>
The date format string contains any combination of regular characters and special format specifiers. These format specifiers represent the time in specified format. They all begin with a percentage (%) sign, and are: <br/>

<html>
<body>
<!--StartFragment-->

specifier | Replaced by | Example
-- | -- | --
%a | Abbreviated weekday name * | Thu
%A | Full weekday name * | Thursday
%b | Abbreviated month name * | Aug
%B | Full month name * | August
%c | Date and time representation * | Thu Aug 23 14:55:02 2001
%C | Year divided by 100 and truncated to integer (00-99) | 20
%d | Day of the month, zero-padded (01-31) | 23
%D | Short MM/DD/YY date, equivalent to %m/%d/%y | 08/23/01
%e | Day of the month, space-padded ( 1-31) | 23
%F | Short YYYY-MM-DD date, equivalent to %Y-%m-%d | 2001-08-23
%g | Week-based year, last two digits (00-99) | 01
%G | Week-based year | 2001
%h | Abbreviated month name * (same as %b) | Aug
%H | Hour in 24h format (00-23) | 14
%I | Hour in 12h format (01-12) | 02
%j | Day of the year (001-366) | 235
%m | Month as a decimal number (01-12) | 08
%M | Minute (00-59) | 55
%n | New-line character ('\n') |  
%p | AM or PM designation | PM
%r | 12-hour clock time * | 02:55:02 pm
%R | 24-hour HH:MM time, equivalent to %H:%M | 14:55
%S | Second (00-61) | 02
%t | Horizontal-tab character ('\t') |  
%T | ISO 8601 time format (HH:MM:SS), equivalent to %H:%M:%S | 14:55:02
%u | ISO 8601 weekday as number with Monday as 1 (1-7) | 4
%U | Week number with the first Sunday as the first day of week one (00-53) | 33
%V | ISO 8601 week number (01-53) | 34
%w | Weekday as a decimal number with Sunday as 0 (0-6) | 4
%W | Week number with the first Monday as the first day of week one (00-53) | 34
%x | Date representation * | 08/23/01
%X | Time representation * | 14:55:02
%y | Year, last two digits (00-99) | 01
%Y | Year | 2001
%z | ISO 8601 offset from UTC in timezone (1 minute=1, 1 hour=100)If timezone cannot be determined, no characters | +100
%Z | Timezone name or abbreviation *If timezone cannot be determined, no characters | CDT


<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

**Example**<br/>

```
$ rq -q "p d/ /\"\"[]/ | t @4 date '[%d/%b/%Y:%H:%M:%S %z]' | s truncdate(@4,3600), count(1) | g truncdate(@4,3600) | o truncdate(@4,3600)" logs/g_access_log.loh
[22/Jul/2022:01:00:00 -0700]    40
[22/Jul/2022:03:00:00 -0700]    4
[22/Jul/2022:05:00:00 -0700]    108
[22/Jul/2022:07:00:00 -0700]    77
[22/Jul/2022:08:00:00 -0700]    74
[22/Jul/2022:09:00:00 -0700]    41
[22/Jul/2022:10:00:00 -0700]    4422
[22/Jul/2022:11:00:00 -0700]    2
[22/Jul/2022:12:00:00 -0700]    1
[22/Jul/2022:16:00:00 -0700]    2
[22/Jul/2022:18:00:00 -0700]    6
[22/Jul/2022:19:00:00 -0700]    1
[22/Jul/2022:23:00:00 -0700]    6
```

-----------

### tree (Abbr. h)
`tree` command will specify the keys to be used for definition of a hierarchical (tree) structure, hence, it can display the hierarchical data and related attributes. <br/>
**Syntax**: `tree k:<expression1>[,<expression2> ...];p:<expression1>[,<expression2> ...]` <br/>
The `k` part defines the keys to identify each row, the combination of the expressions should be unique. The `p` part define the keys of the parent node in the tree structure. The number of the expressions in the `k` part should match the number of the expressions in the `p` part. The expressions in both parts will be paired in sequence. For example, `tree k:firstname,lastname;p:pfirstname,plastname` means each row has these four fields at least, "firstname" and "lastname" are the keys of the data, their combination is unique; "pfirstname" and "plastname" are the keys of the parent node. To match `pfirstname=firstname and plastname=lastname`,  rquery can find the parent node.<br/>
**Note**: In a hierarchical query, you can use a few extra functions: `root()`, `parent()` and `path()`, and a few extra variables: `@nodeid`, `@isleaf` and `@level`. More information can be found in the function chapter and variable chapter. <br/> 

**Example**<br/>

```
$ rq -n -q "s switch(comparenum(@level,0),1,'+','')+pad('-',@level-1)+@4+'('+@3+')', @isleaf | h k:@1;p:@2 " samples/tree.txt
/(Root) 0
+Sub1(Branch)   0
+-file1(Leaf)   1
+-file2(Leaf)   1
+-file3(Leaf)   1
+Sub2(Branch)   0
+-file4(Leaf)   1
+-file5(Leaf)   1
```

-----------

### meanwhile (Abbr. m)
`meanwhile` command will store one or more side work data set when matching data, these side work data set can be used in other query commands, such as `select`, `filter`.  The side work data set will be stored to a three dimension variable `@R`. The first dimension is the side work data set, the second dimension is the array of a map, which mapping selected expression sequence number or alias to the calculated result of the expression. For example, '@R[1][2]' refer to the second selection of the first side work data set.<br/>
**Syntax**: `meanwhile <expression1_1>[ as <alias1_1>][,<expression1_2>[ as <alias1_2>] ...][ where <logical expression1>][; <expression2_1>[ as <alias2_1>][,<expression2_2>[ as <alias2_2>] ...][ where <logical expression2>]]` <br/>
The expressions following the `meanwhile` or `m` keywork define the data to be stored in the side work data set, the optional `where` clause defines a filter to filter the data set. Multiple side work data set are separated by `;`. <br/>
**Note**: If an alias is defined for a selection part in the `meanwhile` command, the alias can be use as the subscript of the second dimension of the variable `@R`. For example, when `m @1 as abc` is involved in the query command, @r[1][aaa] refers to the first selection of the first side work data set. <br/>
**Note**: By using meanwhile command, you can join query two or more data sources (files). <br/>

**Example**:

```
$ rq -q "p d/ /\"\"[]/r |m @1 as aaa, @4 as bbb where @fileid=1 | s @1, @4 | f @fileid=2 and @1 in @r[1][aaa]" tz1.log timezone.log
192.168.1.2     [22/Jul/2022:01:10:41 -0700]
192.168.1.1     [22/Jul/2022:01:10:41 +1100]
192.168.1.1     [22/Jul/2022:01:10:41 -0800]
192.168.1.1     [22/Jul/2022:01:10:41 +0700]
192.168.1.1     [22/Jul/2022:01:10:41 +0700]
192.168.1.1     [22/Jul/2022:01:10:41 +1000]
192.168.1.2     [22/Jul/2022:01:10:41 -0800]
192.168.1.2     [22/Jul/2022:01:10:41 -0700]
```

-----------

### extrafilter (Abbr. e)
`extrafilter` command will do an extended filter on the result set, and it can further reorganize the selections using `trim` clause. `extrafilter` can not only make the whole query clear to show the exact expected result, it can also filter those unwanted data that the normal `filter` can not do.<br/>
**Syntax**: `extrafilter <logical expression>[ trim <expression1>[,<expression2> ...]]` <br/>
**Note**: The field variables @<N> do not represent the original fields any more in the `extrafilter`, instead, they represent the according sequence of the selection part. For example, `s @1*2, @3+10 | e @2 > 10`, `@2` in the `extrafilter` represents the second selection part, `@3+10`. <br/>
**Note**: Even though rquery supports to filter the aggregation functions, analytic functions and hierarchical query functions and variables in the normal `filter` command. But it might lead to an unexpected result if you don't understand how it works. We strongly suggest to use `extrafilter` to do such filtering.<br/>

**Example**<br/>

```
$ rq -q "p d/ /\"\"[]/r | s @1, count(1) | g @1 | e @2 > 2" timezone.log
192.168.1.1     5
192.168.1.2     3
```

-----------

### report (Abbr. r)
`report` command will generate a summary of specified selections at the end of the result set.<br/>
**Syntax**: `report <selection sequence number1>:<aggregation operation1>[,<selection sequence number2>:<aggregation operation2>]` <br/>
The supported aggregation operations include, `SUM`, `COUNT`, `AVERAGE`, `MAX` and `MIN`. And they can only be applied those selections whose data type are `double` or `long`.<br/>

**Example**<br/>

```
$ rq -n -q "p d/\t/ | s foreach(1,%,$) | r 2:sum,3:average,4:count,5:max | l 2,3" samples/matrix.tsv
b       0.9     0.2     0.4     0.7
c       0.2     0.0     0.6     0.5
        1.10    0.10    2.00    0.70
```

-----------

### File Output (> or >>)
File output command can write the result output to specified files.<br/>
**Syntax**: `>|>> <File Path Expression>` <br/>
`>` represents that rquery will overwrite the file if it already exists, otherwise it will create a new file.<br/>
`>>` represents that rquery will append to the file if it already exists, otherwise it will create a new file.<br/>
File Path Expression is a string expression. You can refer any available functions, variables in the file path expression, so you can separate the result into different files. <br/>

**Example**<br/>
```
$ rq -q "s @raw | > '/tmp/ip_'+@1+'.log'" timezone.log
$ ls /tmp/ip_*
/tmp/ip_192.168.1.1.log  /tmp/ip_192.168.1.2.log  /tmp/ip_192.168.1.3.log
$ cat /tmp/ip_192.168.1.1.log
192.168.1.1 - - [22/Jul/2022:01:10:41 +1100] "GET /images/favicon/favicon.png HTTP/1.1" 200 172 "-" "Slack-ImgProxy (+https://api.slack.com/robots)"
192.168.1.1 - - [22/Jul/2022:01:10:41 -0800] "GET /images/favicon/favicon.png HTTP/1.1" 200 172 "-" "Slack-ImgProxy (+https://api.slack.com/robots)"
192.168.1.1 - - [22/Jul/2022:01:10:41 +0700] "GET /images/favicon/favicon.png HTTP/1.1" 200 172 "-" "Slack-ImgProxy (+https://api.slack.com/robots)"
192.168.1.1 - - [22/Jul/2022:01:10:41 +0700] "GET /images/favicon/favicon.png HTTP/1.1" 200 172 "-" "Slack-ImgProxy (+https://api.slack.com/robots)"
192.168.1.1 - - [22/Jul/2022:01:10:41 +1000] "GET /images/favicon/favicon.png HTTP/1.1" 200 172 "-" "Slack-ImgProxy (+https://api.slack.com/robots)"
```

-----------

## Runtime Options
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

### --help (-h)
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

### --readmode (-r)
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

### --fileheader (-e)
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

### --buffsize (-b)
`buffsize` indicates the size of the buffer when the read mode is `buffer`, it only works when the read mode is `buffer`. If this option is not provided, the default value is 16384. <br/>
**Syntax**: `--buffsize|-b <size>` <br/>

**Example**<br/>

```
$ rq -r buffer -b 8192 -q "s count(1)" access.log
673
```

-----------

### --skip (-s)
`skip` indicates how much buffer or how many lines to be skipped before matching the data. When the read mode is `buffer`, it will skip the specified size of content, when the read mode is `line`, it will skip the specified number of lines. If this option is not provided, the default value is 0.<br/>
**Syntax**: `--skip|-s <size | number of lines>` <br/>
**Note**: This option can help you to avoid processing those already processed data previously. For example, you can use it in a scheduled job to monitor an increasing log file. <br/>

**Example**<br/>

```
$ rq -r line -s 300 -q "s count(1)" access.log
372
```

-----------

### --recursive (-c)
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

### --nameline (-n)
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

### --progress (-p)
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

### --detecttyperows (-d)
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

### --textonly (-t)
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

### --variable (-v)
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

### --outputformat (-o)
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

### --delimiter (-i)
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

### --fieldheader (-f)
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

### --msglevel (-m)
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

## Variables
You can use variables to make a simple command to complete a complex task. There are two categories of variables in rquery: **System Variables** and **User Defined Variables**.<br/>
* The **System Variables** allow you to get some properties easily, for example, the name of the file currently being processed, the line number of current row.<br/>
* The **User Defined Variables** makes your query more flexible, it can helps you complete a complex query with a few simple query commands.<br/>

**Quick Links**<br/>
* [System Variables](#system-variables)
   - [@raw](#raw)
   - [@field\<N\>](#fieldn-or-n)
   - [@file](#file)
   - [@fileid](#fileid)
   - [@line](#line)
   - [@fileline](#fileline)
   - [@row](#row)
   - [@%](#)
   - [@N or @(N-\<N\>)](#n-or-n-)
   - [@nodeid](#nodeid)
   - [@isleaf](#isleaf)
   - [@level](#level)
   - [@R](#r)
* [User defined Variables](#user-defined-variables)

-----------

### System Variables
The system variables are those pre-defined or automatically generated variables, you can use most of them in any expressions. A few of them might be restricted to be used under specific conditions.

-----------

#### @raw
`@raw` is the raw line of current row. <br/>
**Note**: `@raw` will keep everything in the line unchanged, including the leading/tailing space, special characters. <br/>

**Example**<br/>

```
$ rq -q "s @raw" rand.txt
a qwq
a 1213
b 1.3
b 1221
a 1
c sf
```

-----------

#### @field\<N\> or @\<N\>
`@field<N>` or `@<N>` represents the fields of the matched line, <N> is the field sequence number. For example `@1` or `@field1` represents the first field. <br/>
**Note**: In the `extrafilter`, `@field<n>` represents the selected fields instead of the original fields in the matched rows.<br/>

**Example**<br/>

```
$ rq -q "s @1" rand.txt
a
a
b
b
a
c
```

-----------

#### @file
`@file` is the name of the current being processed file. <br/>
**Note**: `@file` will be empty if the being processed content is a text block instead of a file.<br/>

**Example**<br/>

```
$ rq -q "s @file, count(1) | g @file" rand.txt numbers.csv
numbers.csv     14
rand.txt        6
```

-----------

#### @fileid
`@fileid` is the id of the current being processed file, it's a automatically generated sequence number, starting from 1. It's convenient to use `@fileid` to identify the content of the files. For example, you can separate the content of each file to be stored in different `@R` data set by `@fileid` when using `meanwhile` command. <br/>

**Example**<br/>

```
$ rq -q "s @file, @fileid, count(1) | g @file" rand.txt numbers.csv
numbers.csv     2       14
rand.txt        1       6
```

-----------

#### @line
`@line` is the id of the current being processed line, it's a automatically generated sequence number, starting from 1. <br/>
**Note**: If it is querying on multiple files, the `@line` number will continue increase across the files. If you want to get a new starting line number for each file, you can use `@fileline` variable.<br/> 

**Example**<br/>

```
$ rq -q "s @line, @raw | f @line<=3" rand.txt
1       a qwq
2       a 1213
3       b 1.3
```

-----------

#### @fileline
`@fileline` is the id of the current being processed line of current file, it's a automatically generated sequence number, starting from 1. <br/>
**Note**: If it is querying on multiple files, the `@fileline` is always starting from 1 for each file.<br/> 

**Example**<br/>

```
$ rq -q "s @file, @raw | f @fileline=1" rand.txt numbers.csv
rand.txt        a qwq
numbers.csv     220802,2249,3
```

-----------

#### @row
`@row` is a automatically generated sequence number of the output lines, starting from 1. <br/>
**Note**: Since the `@row` number will be generated after the matched row has been filtered, we don't recommend to use `@row` in the `filter`, instead, you can use `extrafilter` to filter `@raw`. If you want to page the output, you can use `limit` command.<br/> 

**Example**<br/>

```
$ rq -q "s @row, @line, @raw | f @1='b'" rand.txt
1       3       b 1.3
2       4       b 1221
```

-----------

#### @%
`@%` represent the number of fields in current row. It could be useful when the file has different field size in different rows. <br/>

**Example**<br/>

```
$ rq -q "s @line, @%" test.sh
1       6
2       3
3       1
4       1
```

-----------

#### @N or @(N-\<n\>)
`@N` represent the last field in current row, `@(N-<n>)` represent the last (N+1)th field in current row. For example, `@N-2` represent the third last field. It could be useful when the file has different field size in different rows. <br/>
**Note**: If `N-<N>` is out of range of the field size, it will represent the first field.<br/>

**Example**<br/>

```
$ rq -q "s @line, @1, @(N-1), @N" test.sh -m error
1       g++     -o      test
2       chmod   +x      test
3       ./test  ./test  ./test
4
```

-----------

#### @nodeid
`@nodeid` represent an unique sequence id of the node of the tree in the hierarchical query. It can only be used in a hierarchical query (when a `tree` is involved in). <br/>

**Example**<br/>

```
$ rq -n -q "s switch(comparenum(@level,0),1,'+','')+pad('-',@level-1)+@4+'('+@3+')', @nodeid | h k:@1;p:@2 " samples/tree.txt
/(Root) 1
+Sub1(Branch)   2
+-file1(Leaf)   3
+-file2(Leaf)   4
+-file3(Leaf)   5
+Sub2(Branch)   6
+-file4(Leaf)   7
+-file5(Leaf)   8
```

-----------

#### @isleaf
`@isleaf` whether the node of the tree in the hierarchical query is a leaf node or not. If it is a leaf node, it will return 1, otherwise it will return 0. It can only be used in a hierarchical query (when a `tree` is involved in). <br/>

**Example**<br/>

```
$ rq -n -q "s switch(comparenum(@level,0),1,'+','')+pad('-',@level-1)+@4+'('+@3+')', @isleaf | h k:@1;p:@2 " samples/tree.txt
/(Root) 0
+Sub1(Branch)   0
+-file1(Leaf)   1
+-file2(Leaf)   1
+-file3(Leaf)   1
+Sub2(Branch)   0
+-file4(Leaf)   1
+-file5(Leaf)   1
```

-----------

#### @level
`@level` represent the level of the node of the tree in the hierarchical query. The root node has a level 0, the following children nodes' leave will increase 1. It can only be used in a hierarchical query (when a `tree` is involved in). <br/>

**Example**<br/>

```
$ rq -n -q "s switch(comparenum(@level,0),1,'+','')+pad('-',@level-1)+@4+'('+@3+')', @level | h k:@1;p:@2 " samples/tree.txt
/(Root) 0
+Sub1(Branch)   1
+-file1(Leaf)   2
+-file2(Leaf)   2
+-file3(Leaf)   2
+Sub2(Branch)   1
+-file4(Leaf)   2
+-file5(Leaf)   2
```

-----------

#### @R
`@R` is the variable to be used to store the side work data set when doing `meanwhile` command or an array variable is set up. <br/>
**Note**: `@R` is actually a three dimension array. The first dimension is the side work data set, the second dimension is the array of a map, which mapping selected expression sequence number or alias to the calculated result of the expression. For example, '@R[1][2]' refer to the second selection of the first side work data set. <br/>
`@R` can be used in the `filter` using `in` or `noin` operator to check if the left expression result is equal to one of the array members. It can also be used to join the side work data set with the current main query using `<expression>=@R[<n>][label]`, then you can use `@R[<n>][label]` in the `select` command to displayed the joined data. <br/>

**Example**<br/>

```
$ rq -q "p d/ /\"\"[]/r |m @1 as aaa, @4 as bbb where @fileid=1 | s @1, @4 | f @fileid=2 and @1 in @r[1][aaa]" tz1.log timezone.log
192.168.1.2     [22/Jul/2022:01:10:41 -0700]
192.168.1.1     [22/Jul/2022:01:10:41 +1100]
192.168.1.1     [22/Jul/2022:01:10:41 -0800]
192.168.1.1     [22/Jul/2022:01:10:41 +0700]
192.168.1.1     [22/Jul/2022:01:10:41 +0700]
192.168.1.1     [22/Jul/2022:01:10:41 +1000]
192.168.1.2     [22/Jul/2022:01:10:41 -0800]
192.168.1.2     [22/Jul/2022:01:10:41 -0700]
```

### User defined Variables
User defined variables can be defined in `--variable` runtime option. More information about user defined variable can be found at [--variable](#--variable--v) chapter. <br/>

**Examples**<br/>

Pass a operating system variable as a static variable to rquery:<br/>
```
$ rq -v "h:$(hostname)" -q "s @file+'@'+@h, @raw" rand.txt
rand.txt@myhost       a qwq
rand.txt@myhost       a 1213
rand.txt@myhost       b 1.3
rand.txt@myhost       b 1221
rand.txt@myhost       a 1
rand.txt@myhost       c sf
```

Get the accumulated value of a field using a dynamic variable:<br/>
```
$ rq -n -v "s:0:@s+h3" -q "s h3, @s" samples/csvnum.csv
1       1
2       3
3       6
```

Eliminate the duplicated rows based on a specific key field using an array variable:<br/>
```
$ rq -v "r:@1" -q "s @raw | f rcount(1,1,@1)=2" rand.txt
a 1213
b 1221
```

-----------

## Functions
We defined more than 200 functions to accomplish specific tasks. There are five types of functions. **Normal Functions**, **Aggregation Functions**, **Analytic Functions**, **Macro Functions** and **Hierarchical function**.<br/>

**Quick Links**<br/>
* [Normal Functions](#normal-functions)
   * [String Functions](#string-functions)
      - [upper](#upper)
      - [lower](#lower)
      - [strlen](#strlen)
      - [isnull](#isnull)
      - [instr](#instr)
      - [substr](#substr)
      - [replace](#replace)
      - [regreplace](#regreplace)
      - [regmatch](#regmatch)
      - [regcount](#regcount)
      - [regget](#regget)
      - [comparestr](#comparestr)
      - [nocaseComparestr](#nocaseComparestr)
      - [countword](#countword)
      - [getword](#getword)
      - [getpart](#getpart)
      - [getparts](#getparts)
      - [countpart](#countpart)
      - [calparts](#calparts)
      - [reggetpart](#reggetpart)
      - [reggetparts](#reggetparts)
      - [regcountpart](#regcountpart)
      - [regcalparts](#regcalparts)
-----------

### Normal Functions
Most of the normal functions (except the hierarchical functions can only be used in the hierarchical query) can be used in any expressions. According to the object the functions operating on, we divide them into five categories: string functions, math functions, datetime functions, file functions, R array functions and miscellaneous functions.<br/>

-----------

#### String Functions
The functions listed below are the ones working on string(s).<br/> 

-----------

##### upper
**Syntax**: `upper(string str)`<br/>
`upper` returns the upper case of a string. <br/>

**Example**<br/>

```
$ rq -q "s upper(@raw)" "aBcDeFg"
ABCDEFG
```

-----------

##### lower
**Syntax**: `lower(string str)`<br/>
`lower` returns the lower case of a string. <br/>

**Example**<br/>

```
$ rq -q "s lower(@raw)" "aBcDeFg"
abcdefg
```

-----------

##### strlen
**Syntax**: `strlen(string str)`<br/>
`strlen` returns the length of a string. <br/>

**Example**<br/>

```
$ rq -q "s strlen(@raw)" "aBcDeFg"
7
```

-----------

##### isnull
**Syntax**: `isnull(string str)`<br/>
`isnull` returns 1 if the string is null(empty), otherwise, it returns 0. <br/>

**Example**<br/>

```
$ rq -q "s isnull(@raw), isnull('')" "aBcDeFg"
0       1
```

-----------

##### instr
**Syntax**: `instr(string str, string sub)`<br/>
`instr` returns the position of the substring in a string, the position is starting from 0. If it cannot find the substring in the string, it return -1. <br/>

**Example**<br/>

```
$ rq -q "s instr(@raw,'Bc')" "aBcDeFg"
1
```

-----------

##### substr
**Syntax**: `substr(string str, long startpos[, long length])`<br/>
`substr` returns a substring starting from the specific position in a string. If the length is not provided, it will return the rest of the string. <br/>

**Example**<br/>

```
$ rq -q "s substr(@raw,2,3)" "aBcDeFg"
cDe
```

-----------

##### replace
**Syntax**: `replace(string str, string replace1, string new1[, string replace2, string new2 ...])`<br/>
`replace` replace substrings with another string, and returned the new string. It can replace as many as substrings, the multiple replace strings and new strings should be paired. <br/>

**Example**<br/>

```
$ rq -q "s substr(@raw,'abc','123','fgh','678')" "abcdefgh"
123de678
```

-----------

##### regreplace
**Syntax**: `regreplace(string str, string pattern, string format)`<br/>
`replace` replace all matches of a regular pattern in a string with a new format string. <br/>
**Note**: The format string may include format specifiers and escape sequences that are replaced by the characters they represent. The possible specifiers are: <br/>
<html>
<body>
<!--StartFragment--><dd style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px 0px 10px 30px; padding: 0px; color: rgb(0, 0, 0); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

<table class="boxed" style="border: 0px; margin: 0px; padding: 0px; border-collapse: collapse;"><tbody style="border: 0px; margin: 0px; padding: 0px;"><tr style="border: 0px; margin: 0px; padding: 0px;"><th style="text-align: left; vertical-align: middle; background: rgb(224, 224, 224); border: 1px solid black;">characters</th><th style="text-align: left; vertical-align: middle; background: rgb(224, 224, 224); border: 1px solid black;">replacement</th></tr><tr style="border: 0px; margin: 0px; padding: 0px;"><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;"><tt style="font-family: Inconsolata, monospace;">$</tt><i style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px; padding: 0px;">n</i></td><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;"><i style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px; padding: 0px;">n</i>-th backreference (i.e., a copy of the<span> </span><i style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px; padding: 0px;">n</i>-th matched group specified with parentheses in the regex pattern).<br><i style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px; padding: 0px;">n</i><span> </span>must be an integer value designating a valid backreference, greater than 0, and of two digits at most.</td></tr><tr style="border: 0px; margin: 0px; padding: 0px;"><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;"><tt style="font-family: Inconsolata, monospace;">$&amp;</tt></td><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;">A copy of the entire match</td></tr><tr style="border: 0px; margin: 0px; padding: 0px;"><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;"><tt style="font-family: Inconsolata, monospace;">$`</tt></td><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;">The<span> </span><i style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px; padding: 0px;">prefix</i><span> </span>(i.e., the part of the target sequence that precedes the match).</td></tr><tr style="border: 0px; margin: 0px; padding: 0px;"><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;"><tt style="font-family: Inconsolata, monospace;">$´</tt></td><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;">The<span> </span><i style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px; padding: 0px;">suffix</i><span> </span>(i.e., the part of the target sequence that follows the match).</td></tr><tr style="border: 0px; margin: 0px; padding: 0px;"><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;"><tt style="font-family: Inconsolata, monospace;">$$</tt></td><td style="border: 1px solid black; margin: 0px; padding: 0px; text-align: left; vertical-align: middle;">A single<span> </span><tt style="font-family: Inconsolata, monospace;">$</tt><span> </span>character.</td></tr></tbody></table>
<html>
<body>
<!--StartFragment--><dd style="border: 0px; font-size: 16px; vertical-align: baseline; margin: 0px 0px 10px 30px; padding: 0px; color: rgb(0, 0, 0); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

</dd><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

**Example**<br/>

```
$ rq -q "s regreplace('Highlight the numbers 888 in this line.', '[\d]+', '**$&**')" " "
Highlight the numbers **888** in this line.
```

-----------

##### regmatch
**Syntax**: `regmatch(string str, string pattern, string format)`<br/>
`regmatch` return the formatted match of a regular pattern in a string. {N} stands for the Nth matched groups.<br/>

**Example**<br/>

```
$ rq -q "s regmatch(@raw,'[^1]*111([^2]*)222[^\n]*','I found \"{1}\" .')" "AAA,111,ccc,222,EEE"
I found ",ccc," .
```

-----------

##### regcount
**Syntax**: `regcount(string str, string pattern)`<br/>
`regcount` returns the number of matches of a regular pattern in a string.<br/>

**Example**<br/>

```
$ rq -q "s regcount('11.0.asf.12.12.12.12','\d+')" " "
6
```

-----------

##### regget
**Syntax**: `regget(string str, string pattern, long index[, long matchseq])`<br/>
`regget` returns the specific number of the matches of a regular pattern in a string. The position number starts from 1. If index is a negative number, it will count from the last match in a reversed order, the matchseq stands for the sequence number of the groups in a match. If it is not provided, the default value is 0, which stands for whole the match. <br/>

**Example**<br/>

```
$ rq -q "s regget('11.0.asf.12.12.18.12','(\d+)\.(\d+)',-1,2)" " "
12
```

-----------

##### comparestr
**Syntax**: `comparestr(string str1, string str2)`<br/>
`comparestr` compares two strings, case sensitive, returns a positive number if str1 is greater than st2, returns a negative number if str1 is less than str2, return 0 if they are equal. <br/>

**Example**<br/>

```
$ rq -q "s comparestr('aBc','abc')" " "
-8192
```

-----------

##### nocaseComparestr
**Syntax**: `nocaseComparestr(string str1, string str2)`<br/>
`nocaseComparestr` compares two strings, case insensitive, returns a positive number if str1 is greater than st2, returns a negative number if str1 is less than str2, return 0 if they are equal. <br/>

**Example**<br/>

```
$ rq -q "s nocaseComparestr('aBc','abc')" " "
0
```

-----------

##### comparestr
**Syntax**: `comparestr(string str1, string str2)`<br/>
`comparestr` compares two strings, case sensitive, returns a positive number if str1 is greater than st2, returns a negative number if str1 is less than str2, return 0 if they are equal. <br/>

**Example**<br/>

```
$ rq -q "s comparestr('aBc','abc')" " "
-8192
```

-----------

##### countword
**Syntax**: `countword(string sentence[, string quoters])`<br/>
`countword` counts the number of words in a sentence, if quoters (can be multiple pairs) are provided, the content between the quoters will be counted as one word. <br/>

**Example**<br/>

```
$ rq -q "s countword('Long long ago, a little girl (whose name is Lily) lived in a small village.', '()')" " "
12
```

-----------

##### getword
**Syntax**: `getword(string sentence, long wordseq[, string quoters])`<br/>
`getword` returns the specific sequence word in a sentence, if quoters (can be multiple pairs) are provided, the content between the quoters will be counted as one word. The sequence starts from 1.<br/>

**Example**<br/>

```
$ rq -q "s getword('Long long ago, a little girl (whose name is Lily) lived in a small village.', 7, '()')" " "
(whose name is Lily)
```

-----------

##### getpart
**Syntax**: `getpart(string str, string delimiter, long partseq[, string quoters])`<br/>
`getpart` returns the specific sequence part of a string split by a delimiter, if quoters (can be multiple pairs) are provided, the delimiters between the quoters will be skipped. The sequence starts from 1.<br/>

**Example**<br/>

```
$ rq -q "s getpart('11:22:33:44:55:66:77:88', ':', 6)" " "
66
```

-----------

##### getparts
**Syntax**: `getparts(string str, string delimiter, long startseq[, long endseq][, long step][, string quoters])`<br/>
`getparts` returns a serial of parts of a string split by a delimiter. The returned result will be concatenated by the delimiter. If quoters (can be multiple pairs) are provided, the delimiters between the quoters will be skipped. If no endseq is provided, it will return all parts until the last part. Negative numbers stand for the sequence number counting from the last part. The step indicates it will concatenate every N parts, the default value is 1. The first sequence is 1.<br/>

**Example**<br/>

```
$ rq -q "s getparts('11:22:33:44:55:66:77:88', ':', -1, 1, 2)" " "
88:66:44:22
```

-----------

##### countpart
**Syntax**: `countpart(string str, string delimiter,[, string quoters])`<br/>
`countpart` returns the number of parts in a string split by a delimiter. If quoters (can be multiple pairs) are provided, the delimiters between the quoters will be skipped.<br/>

**Example**<br/>

```
$ rq -q "s countpart('11:22:33:44:55:66:77:88', ':')" " "
8
```

-----------

##### calparts
**Syntax**: `calparts(string str, string delimiter, string aggregate_operator, long startseq[, long endseq][, long step][, string quoters])`<br/>
`calparts` calculates an aggregation operator on a serial of parts of a string split by a delimiter. If quoters (can be multiple pairs) are provided, the delimiters between the quoters will be skipped. If no endseq is provided, it will return all parts until the last part. Negative numbers stand for the sequence number counting from the last part. The step indicates it will calculate every N parts, the default value is 1. The first sequence is 1.<br/>
**Note**: The valid aggregation operators are `sum`, `count`, `uniquecount`, `average`, `max` and `min`.<br/>
**Note**: The non-number parts will be ignored when doing calculation.<br/>

**Example**<br/>

```
$ rq -q "s calparts('11:22:33:44:55:66:77:88', ':', 'average', 1, 6)" " "
38.5
```

-----------

##### reggetpart
**Syntax**: `reggetpart(string str, string pattern, long partseq)`<br/>
`reggetpart` returns the specific sequence group of a string parsed by a regular pattern. The sequence starts from 1.<br/>

**Example**<br/>

```
$ rq -q "s reggetpart('11:22:33:44:55:66:77:88', '\d+', 6)" " "
66
```

-----------

##### reggetparts
**Syntax**: `reggetparts(string str, string pattern, long startseq[, long endseq][, long step])`<br/>
`reggetparts` returns a serial of parts of a string parsed by a regular pattern. The returned result will be concatenated by `,`. If no endseq is provided, it will return all parts until the last part. Negative numbers stand for the sequence number counting from the last part. The step indicates it will concatenate every N parts, the default value is 1. The first sequence is 1.<br/>

**Example**<br/>

```
$ rq -q "s reggetparts('11:22:33:44:55:66:77:88', '\d+', -1, 1, 2)" " "
88,66,44,22
```

-----------

##### regcountpart
**Syntax**: `regcountpart(string str, string pattern,[, string quoters])`<br/>
`regcountpart` returns the number of parts in a string parsed by a regular pattern. <br/>

**Example**<br/>

```
$ rq -q "s regcountpart('11:22:33:44:55:66:77:88', '\d+')" " "
8
```

-----------

##### regcalparts
**Syntax**: `regcalparts(string str, string pattern, string aggregate_operator, long startseq[, long endseq][, long step])`<br/>
`regcalparts` calculates an aggregation operator on a serial of parts of a string parsed by a regular pattern. If no endseq is provided, it will return all parts until the last part. Negative numbers stand for the sequence number counting from the last part. The step indicates it will calculate every N parts, the default value is 1. The first sequence is 1.<br/>
**Note**: The valid aggregation operators are `sum`, `count`, `uniquecount`, `average`, `max` and `min`.<br/>
**Note**: The non-number parts will be ignored when doing calculation.<br/>

**Example**<br/>

```
$ rq -q "s regcalparts('11:22:33:44:55:66:77:88', '\d+', 'average', 1, 6)" " "
38.5
```

-----------


This document is not completed yet, we are adding more content.


