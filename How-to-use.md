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
* The result ".sif" file will be in the same location as the ".jar" file by default, or in the folder specified in the configuration file. 