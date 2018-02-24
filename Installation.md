PathwayMatcher is a java standalone application that interacts with the Reactome graph database<sup>[\[1\]](#references)</sup>. PathwayMatcher can be used on a locally installed Neo4j<sup>[\[3\]](#references)</sup> Reactome database or as an executable Docker container<sup>[\[2\]](#references)</sup> with the Reactome database embedded.

# Docker Container

* [Install Docker](https://docs.docker.com/engine/installation/).
* Download the PathwayMatcher docker image:
~~~~
docker pull lfhs/pathwaymatcher
~~~~
* Download Reactome from [here](http://reactome.org/pages/documentation/developer-guide/graph-database/).

The Docker image of PathwayMatcher contains the latest version PathwayMatcher and Neo4j 3.2.1. Continue to [execute PathwayMatcher](https://github.com/LuisFranciscoHS/PathwayMatcher/wiki/How-to-use#docker-container). 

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