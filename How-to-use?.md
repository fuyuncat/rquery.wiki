## Index
-----------
1. [Introduction](https://github.com/fuyuncat/rquery/wiki/How-to-use%3F#introduction)
2. [Execution Mode](https://github.com/fuyuncat/rquery/wiki/How-to-use%3F#execution-mode)
3. [Query Command Options](https://github.com/fuyuncat/rquery/wiki/How-to-use%3F#query-command-options)

## Introduction
-----------

RQuery (A.K.A. rq) is a command line based text search tool.
<p>
It can find the specified content from the specified text content, such as log files of nginx/Apache, formatted text files such as csv/tsv, and even any other text file with disorganized structure. The content can be further grouped, analyzed, sorted, deduplicated, formatted, replaced, and even output in a tree structure using some simple query processing options.<br/>
The following is the detailed function introduction of rquery.
</p>

-----------
## Execution Mode

rquery supports two execution modes: command line mode and console mode

***

In command line mode, rquery can receive text content input in several ways: <br/>
 * A single filename is entered as a parameter<br/>
   For example: `rq [options] myfile`<br/>
 * Multiple file names are entered as parameters<br/>
   For example: `rq [options] myfile1 myfile2 ...`<br/>
 * A single folder is entered as a parameter<br/>
   For example: `rq [options] folder/`<br/>
 * Multiple folders are entered as parameters<br/>
   For example: `rq [options] folder1/ folder2/ ...`<br/>
 * File or folder fuzzy match input as parameter<br/>
   For example: `rq [options] /var/log/*/access_*.log`<br/>
 * The text content is entered directly as a parameter<br/>
   For example: `rq [options] "The text to te processed"`<br/>
 * Receive output from other commands as input via pipe<br/>
   For example: `echo "${var}" | rq [options]`<br/>


***

Adding the `--console` option puts rquery into console mode. Then execute commands in the console to set the input content, search method, output format, etc.<br/>
For example: `rq [options] --console`<br/>
```
rquery >load access.log
File is loaded.
```

-----------

## Query Command Options
Query commands for rquery are given with the `-q "<query commands>"` or `--query "<query commands>"` options, which are the only mandatory options in rquery.<br/>
Multiple query commands are separated by `|`, and there is no sequence requirement between query commands. For example, select can be before or after filter.<br/>
But if there are multiple identical commands appearing, the content of the latter command will replace the content of the former.<br/>
For example: `rq -q "s @1, @2 | s @1" myfile`, will only output @2 content.<br/>
The following are all query command options available in the current version:<br/>

### select (Abbr. s)
Syntax: `select expression1[, expression2 ...]`<br/>
Note: If the select command is not provided, the entire line of output will be selected by default, which is equivalent to `select @raw`, where `@raw` is a system variable that refers to the entire record.<br/>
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
