
We provide more than 200 functions to accomplish specific tasks. There are five types of functions. **Normal Functions**, **Aggregation Functions**, **Analytic Functions**, **Macro Functions** and **Hierarchical function**.<br/>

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

# Normal Functions
Most of the normal functions (except the hierarchical functions can only be used in the hierarchical query) can be used in any expressions. According to the object the functions operating on, we divide them into five categories: string functions, math functions, datetime functions, file functions, R array functions and miscellaneous functions.<br/>

-----------

## String Functions
The functions listed below are the ones working on string(s).<br/> 

-----------

### upper
**Syntax**: `upper(string str)`<br/>
`upper` returns the upper case of a string. <br/>

**Example**<br/>

```
$ rq -q "s upper(@raw)" "aBcDeFg"
ABCDEFG
```

-----------

### lower
**Syntax**: `lower(string str)`<br/>
`lower` returns the lower case of a string. <br/>

**Example**<br/>

```
$ rq -q "s lower(@raw)" "aBcDeFg"
abcdefg
```

-----------

### strlen
**Syntax**: `strlen(string str)`<br/>
`strlen` returns the length of a string. <br/>

**Example**<br/>

```
$ rq -q "s strlen(@raw)" "aBcDeFg"
7
```

-----------

### isnull
**Syntax**: `isnull(string str)`<br/>
`isnull` returns 1 if the string is null(empty), otherwise, it returns 0. <br/>

**Example**<br/>

```
$ rq -q "s isnull(@raw), isnull('')" "aBcDeFg"
0       1
```

-----------

### instr
**Syntax**: `instr(string str, string sub)`<br/>
`instr` returns the position of the substring in a string, the position is starting from 0. If it cannot find the substring in the string, it return -1. <br/>

**Example**<br/>

```
$ rq -q "s instr(@raw,'Bc')" "aBcDeFg"
1
```

-----------

### substr
**Syntax**: `substr(string str, long startpos[, long length])`<br/>
`substr` returns a substring starting from the specific position in a string. If the length is not provided, it will return the rest of the string. <br/>

**Example**<br/>

```
$ rq -q "s substr(@raw,2,3)" "aBcDeFg"
cDe
```

-----------

### replace
**Syntax**: `replace(string str, string replace1, string new1[, string replace2, string new2 ...])`<br/>
`replace` replace substrings with another string, and returned the new string. It can replace as many as substrings, the multiple replace strings and new strings should be paired. <br/>

**Example**<br/>

```
$ rq -q "s substr(@raw,'abc','123','fgh','678')" "abcdefgh"
123de678
```

-----------

### regreplace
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

### regmatch
**Syntax**: `regmatch(string str, string pattern, string format)`<br/>
`regmatch` return the formatted match of a regular pattern in a string. {N} stands for the Nth matched groups.<br/>

**Example**<br/>

```
$ rq -q "s regmatch(@raw,'[^1]*111([^2]*)222[^\n]*','I found \"{1}\" .')" "AAA,111,ccc,222,EEE"
I found ",ccc," .
```

-----------

### regcount
**Syntax**: `regcount(string str, string pattern)`<br/>
`regcount` returns the number of matches of a regular pattern in a string.<br/>

**Example**<br/>

```
$ rq -q "s regcount('11.0.asf.12.12.12.12','\d+')" " "
6
```

-----------

### regget
**Syntax**: `regget(string str, string pattern, long index[, long matchseq])`<br/>
`regget` returns the specific number of the matches of a regular pattern in a string. The position number starts from 1. If index is a negative number, it will count from the last match in a reversed order, the matchseq stands for the sequence number of the groups in a match. If it is not provided, the default value is 0, which stands for whole the match. <br/>

**Example**<br/>

```
$ rq -q "s regget('11.0.asf.12.12.18.12','(\d+)\.(\d+)',-1,2)" " "
12
```

-----------

### comparestr
**Syntax**: `comparestr(string str1, string str2)`<br/>
`comparestr` compares two strings, case sensitive, returns a positive number if str1 is greater than st2, returns a negative number if str1 is less than str2, return 0 if they are equal. <br/>

**Example**<br/>

```
$ rq -q "s comparestr('aBc','abc')" " "
-8192
```

-----------

### nocaseComparestr
**Syntax**: `nocaseComparestr(string str1, string str2)`<br/>
`nocaseComparestr` compares two strings, case insensitive, returns a positive number if str1 is greater than st2, returns a negative number if str1 is less than str2, return 0 if they are equal. <br/>

**Example**<br/>

```
$ rq -q "s nocaseComparestr('aBc','abc')" " "
0
```

-----------

### comparestr
**Syntax**: `comparestr(string str1, string str2)`<br/>
`comparestr` compares two strings, case sensitive, returns a positive number if str1 is greater than st2, returns a negative number if str1 is less than str2, return 0 if they are equal. <br/>

**Example**<br/>

```
$ rq -q "s comparestr('aBc','abc')" " "
-8192
```

-----------

### countword
**Syntax**: `countword(string sentence[, string quoters])`<br/>
`countword` counts the number of words in a sentence, if quoters (can be multiple pairs) are provided, the content between the quoters will be counted as one word. <br/>

**Example**<br/>

```
$ rq -q "s countword('Long long ago, a little girl (whose name is Lily) lived in a small village.', '()')" " "
12
```

-----------

### getword
**Syntax**: `getword(string sentence, long wordseq[, string quoters])`<br/>
`getword` returns the specific sequence word in a sentence, if quoters (can be multiple pairs) are provided, the content between the quoters will be counted as one word. The sequence starts from 1.<br/>

**Example**<br/>

```
$ rq -q "s getword('Long long ago, a little girl (whose name is Lily) lived in a small village.', 7, '()')" " "
(whose name is Lily)
```

-----------

### getpart
**Syntax**: `getpart(string str, string delimiter, long partseq[, string quoters])`<br/>
`getpart` returns the specific sequence part of a string split by a delimiter, if quoters (can be multiple pairs) are provided, the delimiters between the quoters will be skipped. The sequence starts from 1.<br/>

**Example**<br/>

```
$ rq -q "s getpart('11:22:33:44:55:66:77:88', ':', 6)" " "
66
```

-----------

### getparts
**Syntax**: `getparts(string str, string delimiter, long startseq[, long endseq][, long step][, string quoters])`<br/>
`getparts` returns a serial of parts of a string split by a delimiter. The returned result will be concatenated by the delimiter. If quoters (can be multiple pairs) are provided, the delimiters between the quoters will be skipped. If no endseq is provided, it will return all parts until the last part. Negative numbers stand for the sequence number counting from the last part. The step indicates it will concatenate every N parts, the default value is 1. The first sequence is 1.<br/>

**Example**<br/>

```
$ rq -q "s getparts('11:22:33:44:55:66:77:88', ':', -1, 1, 2)" " "
88:66:44:22
```

-----------

### countpart
**Syntax**: `countpart(string str, string delimiter,[, string quoters])`<br/>
`countpart` returns the number of parts in a string split by a delimiter. If quoters (can be multiple pairs) are provided, the delimiters between the quoters will be skipped.<br/>

**Example**<br/>

```
$ rq -q "s countpart('11:22:33:44:55:66:77:88', ':')" " "
8
```

-----------

### calparts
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

### reggetpart
**Syntax**: `reggetpart(string str, string pattern, long partseq)`<br/>
`reggetpart` returns the specific sequence group of a string parsed by a regular pattern. The sequence starts from 1.<br/>

**Example**<br/>

```
$ rq -q "s reggetpart('11:22:33:44:55:66:77:88', '\d+', 6)" " "
66
```

-----------

### reggetparts
**Syntax**: `reggetparts(string str, string pattern, long startseq[, long endseq][, long step])`<br/>
`reggetparts` returns a serial of parts of a string parsed by a regular pattern. The returned result will be concatenated by `,`. If no endseq is provided, it will return all parts until the last part. Negative numbers stand for the sequence number counting from the last part. The step indicates it will concatenate every N parts, the default value is 1. The first sequence is 1.<br/>

**Example**<br/>

```
$ rq -q "s reggetparts('11:22:33:44:55:66:77:88', '\d+', -1, 1, 2)" " "
88,66,44,22
```

-----------

### regcountpart
**Syntax**: `regcountpart(string str, string pattern,[, string quoters])`<br/>
`regcountpart` returns the number of parts in a string parsed by a regular pattern. <br/>

**Example**<br/>

```
$ rq -q "s regcountpart('11:22:33:44:55:66:77:88', '\d+')" " "
8
```

-----------

### regcalparts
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


