# Index

* [Home](Home)
* [Download & Install](Download-&-Install)
* [How to use?](How-to-use%3F)
* [Query Command Options](Query-Command-Options)
* [Runtime Options](Runtime-Options)
* [Variables](Variables)
* [Functions](Functions)

# Introduction
RQuery (A.K.A. rq) is a command line based text search tool to search text block/files/folders using regular/delimiter/wildcard expression pattern, and then filter, format, aggregate calculate, sort the matched result. One command can do what grep/xgrep/sort/uniq/awk/wc/sed/cut/tr can do and more. <br/>
It can find the specified content from the specified text content, such as log files of nginx/Apache, formatted text files such as csv/tsv, and even any other text file with disorganized structure. The content can be further formatted, grouped, analyzed, sorted, deduplicated, formatted, replaced, and even output in a tree structure using some simple query processing options.<br/>

A quick example -- list the files with size greater than 10000 Bytes under a folder :<br/>
`ls -l /tmp/ | rq -q "s @9, @5 | f @5>10000"`


