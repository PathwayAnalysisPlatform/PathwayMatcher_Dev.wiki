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

Assuming that Docker is installed, you can follow these steps to run a query in PathwayMatcher using a docker container:

* Start the "Docker Quickstart Terminal".
* Run the PathwayMatcher image:
~~~~
docker run \
    --volume /c/Users/Username/<path_to_shared_directory>:/data/ \
    --name pathwaymatcher_container \
    lfhs/pathwaymatcher:v1.3
~~~~
This will start a new container called pathwaymatcher_container with the necessary processes to receive queries. The directory specified for the volume will contain the input files to perform queries to Reactome and also get the result files.

The first time you try to run PathwayMatcher, Docker will download the image and create an executable container for you. If you use PathwayMatcher again, Docker will use the image downloaded to your computer.

* When you see the message "Remote interface available at http://localhost:7474/", press `Ctrl + C` to get out of that process, without killing it. Then, the terminal prompt will be ready to receive a new command.

* Execute a query using the container:
### Uniprot list
~~~~
docker exec pathwaymatcher_container \
     java -jar /var/lib/PathwayMatcher-1.3/PathwayMatcher-1.3.jar \
     -t uniprotList -i data/input/uniprotList.txt \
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
