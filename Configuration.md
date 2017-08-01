It is possible to customize the functions of PathwayMatcher editing configuration variables present in a configuration file.

The configuration file is called "config.txt" and it must be located in the same folder as the executable "PathwayQuery-X.X.jar". 

It is possible to specify the value of none, some or all variables. PathwayMatcher has internal default values for each of the configuration variables. If a new value is specified in the configuration file, then the default value is replaced. If a variable is not specified in the configuration file, then the default value is preserved.



The available configuration variables are the following.
### General configuration
| Variable | Values | Type | Description |
| --- | --- | --- | --- |
| `verboseConsole` | `true` \| `false`| Boolean | Output messages during the execution of the program. |
| `inputListFile` | ./path/to/input/file.type | String | Path to the input file.  |
| `ignoreMisformatedRows` | `true` \| `false` | Boolean | When the input file has a row with wrong format: If `true` the row is skiped and the program continues with the execution. If `false` the execution stops at the first misformatted row. |
| `maxNumberOfProteins` | 0-21000 | Integer | Tells the PathwayMatcher to use the first `n` proteins specified in the input list. |

### Neo4j database access
| Variable | Values | Type | Description |
| --- | --- | --- | --- |
| `host` | bolt://localhost | String| The url where Neo4j is accessible with Reactome knowledgebase loaded. |
| `username` | username | String | The username to access the database.  |
| `password` | password | String | The password associated to the username specified.  |

* Notes:If the new value specified to a variable does not match the expected type (integer, boolean or string) then the value is ignored and the default value is used in the execution.

### Command line options 

|        Parameter names     | Type | Required | Description |
| ------- | --- | --- |--- |
| `-i,--input` | String | Yes | Input file path and name relative to the location of the jar file. |
| `-o,--output` | String | Yes | Output file path and name (relative) |
| `-c,--conf` | String | No|  config.txt file path and name (relative) |
| `-host` | String | No|  Url of the Neo4j database with Reactome |
| `-username` | String | No|  Username to access the database with Reactome |
| `-password` | String | No|  Password related to the username provided to access the database with Reactome |
| `-t,--type` | String | No | The type of input: "maxQuantMatrix", "snpList", "peptideList"...|
| `-v,--vepTablesPath` | String | Depends | The path of the folder containing the vep mapping tables. If the type of input is "snpList" then the parameter is required. It is not required otherwise. |
| `-f,--fastaFile` | String | Depends | Path and name of the FASTA file with the possible protein sequences to search the peptides. |
* Note: If no user and password are specified, either in the config file or the command line, then it tries to connect to Neo4j without authentication.
* If the type of input is related to peptide files, then it is necessary to specify a fasta file containing the reference sequences where to search the peptides. Here is an [example](https://github.com/LuisFranciscoHS/PathwayMatcher/wiki/Create-a-FASTA-file-for-Human-proteins) on how to create a fasta file for human proteins.
* If the type of input is genetic variants ("snpList") then it is necessary to specify the path to the folder with the VEP tables.

### Java configuration

In order to execute bigger queries in PathwayMatcher, it is recommended to use the following flags when executing the jar file.

| Argument | Description |
| --- | --- |
| `-d64` | use a 64-bit data model if available |
| `-Xmx<size>` | set maximum Java heap size |

For example: 
~~~~
java -d64 -Xmx10g -jar PathwayMatcher-1.2.jar -t uniprotList -i data/uniprotList.txt -o data/output.csv
~~~~
This will make sure that you use the 64-bit data model instead of the 32-bit model if possible. And will set the maximum Java heap size memory to 10 GB so that the program does not run out of memory during the execution. 