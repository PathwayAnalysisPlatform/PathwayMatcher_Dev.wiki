PathwayMatcher can be used in two ways:
* [Standalone application](#standalone-application)
* [Docker container](#docker-container)

# Standalone application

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
java -jar PathwayMatcher-1.3.jar -c ../conf.txt
~~~~

For the congfiguration options check the [Configuration page](https://github.com/LuisFranciscoHS/PathwayMatcher/wiki/Configuration).

### Uniprot list
~~~~
java -jar PathwayMatcher-1.3.jar -t uniprotList [options]
~~~~
Example:
~~~~
java -jar PathwayMatcher-1.3.jar -t uniprotList -i <path/file_name> -o <path/file_name> -u neo4j -p neo4j
~~~~

### Uniprot list with PTM sites
List of proteins identified by Uniprot Accession number with associated post-translational modifications indicating the sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.3.jar -t uniprotListAndSites [options]
~~~~

### Uniprot list with PTM types and sites
List of proteins identified by Uniprot Accession number with associated post-translational modifications indicating the the MOD onthology ids and sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.3.jar -t uniprotListAndModSites [options]
~~~~

### Peptide list
~~~~
java -jar PathwayMatcher-1.3.jar -t peptideList [options]
~~~~
Example:
~~~~
java -jar PathwayMatcher-1.3.jar -t peptideList -i <path/file_name> -o <path/file_name> -u neo4j -p neo4j
~~~~

### Peptide list with PTM sites
List of peptides with associated post-translational modifications indicating the sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.3.jar -t peptideListAndSites [options]
~~~~

### Peptide list with PTM types and sites
List of peptides with associated post-translational modifications indicating the the MOD onthology ids and sites in the protein sequence.
~~~~
java -jar PathwayMatcher-1.3.jar -t peptideListAndModSites [options]
~~~~

### SNPs
* Single rsId
~~~~
java -jar PathwayMatcher-1.3.jar -t rsid -i rs531692 -v ./vep_tables/ -o ./output.csv [options]
~~~~
* List of rsId
~~~~
java -jar PathwayMatcher-1.3.jar -t rsidList -i ./snpList.txt -v <path/> -o ./output.csv
~~~~

### MaxQuant expression matrix
~~~~
java -jar PathwayMatcher-1.3.jar -t maxQuantMatrix [options]
~~~~

# Docker container

* Extract [reactome.graphdb.tgz](http://reactome.org/pages/documentation/developer-guide/graph-database/) to a directory structure: `<some_path>/data/databases/`.
* Rename the folder `data/databases/reactome.graphdb.61` to `data/databases/graph.db`.
* Gather the input files in a directory `<input_directory>`. If the use case is for genetic variants, add also the vep/ directory.
* Choose any directory to get the log files from neo4j `<logs_directory>`.
* In the Docker Terminal, run the following command to start a new container called pathwaymatcher_container from the pathwaymatcher image:
~~~~
docker run \
    --volume /<some_path>/data/databases/:/data \
    --volume /<input_directory>:/home/data \
    --volume /<logs_directory>:/logs \
    --name pathwaymatcher_container \
lfhs/pathwaymatcher:v1.3
~~~~

* Note that `<some_path>/data/databases/`, `<input_directory>` and `<logs_directory>` are absolute paths. Normally they start: `/c/Users/Username/...`.

* When you see the message "Remote interface available at http://localhost:7474/", the Neo4j will be ready to process queries. 

* Open a new Docker terminal or press `Ctrl + C` to get out of that process, without killing it. 

* Execute a query using the container:
### Uniprot list
~~~~
docker exec pathwaymatcher_container \
     java -jar /var/lib/PathwayMatcher-1.3/PathwayMatcher-1.3.jar \
     -t uniprotList -i /home/data/uniprotList.txt \
     -o data/output.csv
~~~~
### Uniprot list with sites
~~~~
docker exec pathwaymatcher_container \
     java -jar /var/lib/PathwayMatcher-1.3/PathwayMatcher-1.3.jar \
     -t uniprotListAndSites -i data/inut/uniprotListAndSites.txt \
     -o data/output.csv
~~~~
### Uniprot list with PTM sites and types
~~~~
docker exec pathwaymatcher_container \
     java -jar /var/lib/PathwayMatcher-1.3/PathwayMatcher-1.3.jar \
     -t uniprotListAndModSites -i data/input/uniprotListAndModSites.txt \
     -o data/output.csv
~~~~
