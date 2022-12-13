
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

# System Variables
The system variables are those pre-defined or automatically generated variables, you can use most of them in any expressions. A few of them might be restricted to be used under specific conditions.

-----------

## @raw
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

## @field\<N\> or @\<N\>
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

## @file
`@file` is the name of the current being processed file. <br/>
**Note**: `@file` will be empty if the being processed content is a text block instead of a file.<br/>

**Example**<br/>

```
$ rq -q "s @file, count(1) | g @file" rand.txt numbers.csv
numbers.csv     14
rand.txt        6
```

-----------

## @fileid
`@fileid` is the id of the current being processed file, it's a automatically generated sequence number, starting from 1. It's convenient to use `@fileid` to identify the content of the files. For example, you can separate the content of each file to be stored in different `@R` data set by `@fileid` when using `meanwhile` command. <br/>

**Example**<br/>

```
$ rq -q "s @file, @fileid, count(1) | g @file" rand.txt numbers.csv
numbers.csv     2       14
rand.txt        1       6
```

-----------

## @line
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

## @fileline
`@fileline` is the id of the current being processed line of current file, it's a automatically generated sequence number, starting from 1. <br/>
**Note**: If it is querying on multiple files, the `@fileline` is always starting from 1 for each file.<br/> 

**Example**<br/>

```
$ rq -q "s @file, @raw | f @fileline=1" rand.txt numbers.csv
rand.txt        a qwq
numbers.csv     220802,2249,3
```

-----------

## @row
`@row` is a automatically generated sequence number of the output lines, starting from 1. <br/>
**Note**: Since the `@row` number will be generated after the matched row has been filtered, we don't recommend to use `@row` in the `filter`, instead, you can use `extrafilter` to filter `@raw`. If you want to page the output, you can use `limit` command.<br/> 

**Example**<br/>

```
$ rq -q "s @row, @line, @raw | f @1='b'" rand.txt
1       3       b 1.3
2       4       b 1221
```

-----------

## @%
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

## @N or @(N-\<n\>)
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

## @nodeid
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

## @isleaf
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

## @level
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

## @R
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

# User defined Variables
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

