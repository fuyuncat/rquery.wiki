
`rquery` supports two execution modes: command line mode and console mode.<br/>

***

In command line mode, `rquery` can receive text content input in several ways: <br/>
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
