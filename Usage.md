PathwayMatcher can be used in two ways:
* [Executable JAR](#executable-jar) - using the java command line program.
* [Docker container](#docker-container) - using our container with embedded database.

# Executable JAR

* Open a command prompt located in the folder that contains the "PathwayQuery.jar" file.
* Create a file with the input.
* Execute the _jar_ file.

## Examples:

### Protein list
~~~~
java -jar PathwayMatcher.jar -t uniprot [options]
~~~~
Example:
~~~~
java -jar PathwayMatcher.jar -t ensembl -i <path/file_name> -o <path/file_name>
~~~~

### Proteoforms
List of proteins identified by Uniprot Accession number with associated post-translational modifications indicating the the MOD onthology ids and sites in the protein sequence.
~~~~
java -jar PathwayMatcher.jar -t proteoforms -m <match_type> [options]
~~~~

### Peptide list
~~~~
java -jar PathwayMatcher.jar -t peptideList -f <path/fasta_file.fasta> [options]
~~~~
Example:
~~~~
java -jar PathwayMatcher.jar -t peptideList -i <path/file_name> -f <path/fasta_file.fasta> -o <path/file_name>
~~~~

### Peptide list with PTMs
List of peptides with associated post-translational modifications indicating the the MOD onthology ids and sites in the protein sequence.
~~~~
java -jar PathwayMatcher.jar -t peptideListAndModSites -f <path/fasta_file.fasta> -m <match_type> [options]
~~~~

### SNPs
* List of rsId
~~~~
java -jar PathwayMatcher.jar -t rsid -i ./snpList.txt -o ./output.csv [options]
~~~~
* List of chromosome and base pairs
~~~~
java -jar PathwayMatcher.jar --t chrbp -i ./variantList.txt -o ./output.csv [options]
~~~~

# Docker Container

In the Docker Terminal, run the command to start a new container _myContainer_ from the PathwayMatcher image:
~~~~
docker run \
    --v /<local_input_path>/:/<container_path/ \
    --v /<local_output_path>/:/<container_path>/ \
    --name myContainer \
    lfhs/pathwaymatcher:v1.7 <arguments>
~~~~

* Note that `<local_input_path>` and `<local_output_path>` are absolute paths starting from "/".

The docker image is publicly available [here](https://hub.docker.com/r/lfhs/pathwaymatcher/). It gets downloaded at the moment of running in the Docker Terminal.

## Example:

~~~~
docker run \
    -v /c/Users/MyUser/input/:/home/input/ \
    -v /c/Users/MyUser/output/:/home/output/ \
 --name myContainer pathwaymatcher \
 -t uniprot \
 -i /home/input/inputFile.txt \
 -o /home/output/ \
 -tlp - g 
~~~~
