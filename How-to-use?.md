### Index
-----------
1. [Introduction](https://github.com/fuyuncat/rquery/wiki/How-to-use%3F#introduction)
2. [Execution Mode](https://github.com/fuyuncat/rquery/wiki/How-to-use%3F#execution-mode)

### Introduction
-----------

RQuery (A.K.A. rq) is a command line based text search tool.
<p>
It can find the specified content from the specified text content, such as log files of nginx/Apache, formatted text files such as csv/tsv, and even any other text file with disorganized structure. The content can be further grouped, analyzed, sorted, deduplicated, formatted, replaced, and even output in a tree structure using some simple query processing options.<br/>
The following is the detailed function introduction of rquery.
</p>

-----------
### Execution Mode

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
