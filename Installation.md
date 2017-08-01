PathwayMatcher is a java standalone application that interacts with the Reactome graph database <sup>[\[1\]](#references)</sup> set up in Neo4j <sup>[\[3\]](#references)</sup>. It can be used on a locally as any other java program or as an executable Docker container <sup>[\[2\]](#references)</sup> containing it.

# Docker Container

The only requirement is to [install Docker](https://docs.docker.com/engine/installation/) and then the environment is ready to [execute PathwayMatcher](https://github.com/LuisFranciscoHS/PathwayMatcher/wiki/How-to-use#docker-container). 

The Docker image of PathwayMatcher contains the latest version PathwayMatcher and the Reactome graph database set up in Neo4j. They are latest versions at the moment of creation of the Docker image.

# Local installation
Pathwaymatcher can be executed as a standalone Java application as a command line program. In order to set up follow these steps:
* Make sure java is installed as stated [here](https://www.java.com/en/download/help/version_manual.xml). Java 64 bits is recommended.
* Download and install [Neo4j](https://neo4j.com/download/).
* Download and set up Reactome in Neo4j as described [here](http://reactome.org/pages/documentation/developer-guide/graph-database/).
* Download the latest [release](https://github.com/LuisFranciscoHS/PathwayMatcher/releases) of PathwayMatcher. Once downloaded, simply unzip the folder.

# References
\[1\] [Fabregat et al., _BMC Bioinformatics_, 2017](https://www.ncbi.nlm.nih.gov/pubmed/28249561)<br>
\[2\] [Docker](https://www.docker.com/what-docker)<br>
\[3\] [Neo4j](https://neo4j.com/)