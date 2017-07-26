* Start Neo4j with the Reactome database loaded.
* Open a command prompt located in the folder that contains the "PathwayQuery-X.X.jar" file.
* (optionally) Create a file called "config.txt" in the same folder, and set the desired values for the configuration parameters. If the configuration file is not found, then the default values of the configuration will be used.
* Create a file with the input in the same folder as the executable ".jar" file. Or specify the path to the input file configuration file: 
~~~~
inputListFile=./path/to/input/file.txt
~~~~
* Execute the following instruction in the command prompt: 
~~~~
java -jar PathwayQuery-X.X.jar
~~~~

Example 2:
~~~~
java -jar PathwayMatcher-1.0.jar -c ../conf.txt
~~~~

For more congfiguration options check the [Configuration page](https://github.com/LuisFranciscoHS/PathwayMatcher/wiki/Configuration).

### Command line options 

|        Parameter names     | Type | Required | Description |
| ------- | --- | --- |--- |
| `-i,--input` | String | Yes | Input file path and name relative to the location of the jar file. |
| `-o,--output` | String | Yes | Output file path and name (relative) |
| `-c,--conf` | String | No|  config.txt file path and name (relative) |
| `-host` | String | No|  Url of the Neo4j database with Reactome |
| `-username` | String | No|  Username to access the database with Reactome |
| `-password` | String | No|  Password related to the username provided to access the database with Reactome |
| `-t,--type` | String | No | The type of input: "maxQuantMatrix", "snpList", "peptideLis"...
| `-v,--vepTablesPath` | String | Depends | The path of the folder containing the vep mapping tables. If the type of input is "snpList" then the parameter is required. It is not required otherwise.
* Note: If no user and password are specified, either in the config file or the command line, then it tries to connect to Neo4j without authentication.

# Use cases

### Uniprot list
~~~~
java -jar PathwayMatcher-1.0.jar -t uniprotList [options]
~~~~
Example:
~~~~
java -jar PathwayMatcher-1.0.jar -t uniprotList -i <path/file_name> -o <path/file_name> -u neo4j -p neo4j
~~~~

### Uniprot list with PTM sites
List of proteins identified by Uniprot Accession number with associated post-translational modifications indicating the sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.0.jar -t uniprotListAndSites [options]
~~~~

### Uniprot list with PTM types and sites
List of proteins identified by Uniprot Accession number with associated post-translational modifications indicating the the MOD onthology ids and sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.0.jar -t uniprotListAndModSites [options]
~~~~

### Peptide list
~~~~
java -jar PathwayMatcher-1.0.jar -t peptideList [options]
~~~~
Example:
~~~~
java -jar PathwayMatcher-1.0.jar -t peptideList -i <path/file_name> -o <path/file_name> -u neo4j -p neo4j
~~~~

### Peptide list with PTM sites
List of peptides with associated post-translational modifications indicating the sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.0.jar -t peptideListAndSites [options]
~~~~

### Peptide list with PTM types and sites
List of peptides with associated post-translational modifications indicating the the MOD onthology ids and sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.0.jar -t peptideListAndModSites [options]
~~~~

### SNPs
* Single rsId
~~~~
java -jar PathwayMatcher-1.0.jar -t rsid -i rs531692 -v ./vep_tables/ -o ./output.csv [options]
~~~~
* List of rsId
~~~~
java -jar PathwayMatcher-1.0.jar -t rsidList -i ./snpList.txt -v <path/> -o ./output.csv
~~~~

### MaxQuant expression matrix
~~~~
java -jar PathwayMatcher-1.0.jar -t maxQuantMatrix [options]
~~~~