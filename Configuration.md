It is possible to customize the functions of PathwayMatcher using command line arguments or editing configuration variables in a configuration file. The configuration file is optional, with the purpose to avoid tipping very long commands.

It is possible to specify the value of none, some or all variables. PathwayMatcher has internal default values for each of the configuration variables. If a new value is specified in the configuration file, then the default value is replaced. If a variable is not specified in the configuration file, then the default value is preserved.

### Command line arguments

| Argument | Description |
| --- | --- |
| `-i,--input <file>`| Input file path and name relative to the location of the jar file. |
| `-o,--output <file>` | Output file path and name |
| `-c,--conf <file>` | config.txt file path and name |
| `-h,--host <url>` | Url of the Neo4j database |
| `-u,--username <user>` | Username to access Neo4j with Reactome |
| `-p,--password <pass>` | Password to access Neo4j with Reactome |
| `-t,--type <type>` | The type of input: uniprotList, snpList, peptideList...|
| `-vep,--vepTablesPath <path>` | The path of the folder containing the vep mapping tables.  |
| `-f,--fastaFile <file>` | Path and name of the FASTA file with the possible protein sequences to search the peptides. |
| `-r,--siteRange <int>` | Plus minus positions for the same PTM site |
| `-pf, --pathwaysFile <file>` | If set, create the file with pathways |
| `-rf, --reactionsFile <file>` | If set, create the file with reactions |
| `-tlp, --showTopLevelPathways` | Show the top level pathway column in result |
|`--ignoreMisformatedRows` | Ignore input lines with wrong format |
| `-pg,--peptideGrouping` | Group PTM of peptides mapped to same protein |
* Note: If no user and password are specified, either in the config file or the command line, then it tries to connect to Neo4j without authentication.
* If the type of input is related to peptide files, then it is necessary to specify a fasta file containing the reference sequences where to search the peptides. Here is an [example](https://github.com/LuisFranciscoHS/PathwayMatcher/wiki/Create-a-FASTA-file-for-Human-proteins) on how to create a fasta file for human proteins.
* If the type of input is genetic variants ("snpList") then it is necessary to specify the path to the folder with the VEP tables.
* The path to the files can be relative or absolute.
~~~~
--input ./resources/.input.txt
--input C:/Users/User/WorkingFolder/resources/input.txt
~~~~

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

### Configuration file arguments

In case you decide a configuration file, it will be called "config.txt" and must be located in the same folder as the executable "PathwayQuery-X.X.jar". All the command line arguments can be specified in the configuration file using the long name, with the exception of the arguments that do not have value such as: "tlp" or "ignoreMisformatedRows".

The file will contain only one configuration option each line in the following format: 
~~~~
<arg_name>=<value>
~~~~

For example: 
~~~~
input=./resources/.input.txt
output=./output.txt
siteRange=5
~~~~

# Default values

If the configuration arguments for the PathwayMatcher are not specified neither in the command line nor in the configuration file, then they will have the default values.

| Argument | Value |
| --- | --- |
| `-i,--input` | ./input.txt |
| `-o,--output` | ./output.txt |
| `-c,--conf` | ./Config.txt |
| `-host` | bolt://localhost |
| `-username` |  |
| `-password` |  |
| `-t,--type` | unknown |
| `-v,--vepTablesPath` | ./vep/ |
| `-f,--fastaFile` | ./uniprot-all.fasta |
| `-r,--siteRange` | 0 |
| `-tlp,--showTopLevelPathways` | False |
|`-imr,--ignoreMisformatedRows` | False |
