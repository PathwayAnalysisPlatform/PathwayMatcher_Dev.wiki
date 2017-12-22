The output of PathwayMatcher is composed of two files, the Reaction and Pathway mapping and the statistical analysis of the relevant pathways.

# Reaction and Pathway mapping

A csv file with the list of reactions and pathways that contain as participants the proteins represented by the input.

The file has the following columns:

* __UniProtAcc__: The uniprot accession number of the protein associated to the input. Note that the proteins reported in this column are not explicitly given in the input, and can also be implied by the peptides the genetic variants affecting the protein after transcription and translation.
* __Proteoform__: The set of post-translational modifications with their PSI-MOD type and coordinate.
* __Reaction StId__: The Reactome stable unique identifier.
* __Reaction Name__: The name of the reaction in Reactome.
* __Pathway StId__: The Reactome stable unique identifier.
* __Pathway Name__: The name of the pathway in Reactome.
* __TopLevelPathway StId__: The Reactome stable unique identifier.
* __TopLevelPathway Name__: The name of the top level pathway in Reactome.

In case the command line argument "-tlp" is not set, then the last two columns about top level pathways are not shown.

# Pathway statistical analysis

A csv file with the statistical analysis results of each of the hit pathways. Each row entry of the file corresponds to a pathway containing at least one participant entity of the input. It contains the following columns: 

* __Pathway StId__: The Reactome stable unique identifier.
* __Pathway Name__: The name of the pathway in Reactome.
* __# Entities Found__: The number of entities (proteins or proteoforms) found as participants in the pathway.
* __# Entities Total__: The total number of entities participating in the pathway.
* __Entities Ratio__: The quotient of the number entities found divided by the total number of entities in the pathway.
* __Entities P-Value__: The probability of finding that number of entities given that the selection of entities in the input would be completely random and each protein was selected independently.
* __Significant__: If the p-Value is less than or equal to 0.05
* __Entities FDR__: The false discovery rate
* __# Reactions Found__: The number of reactions in the pathway with a participating entity of the input.
* __# Reactions Total__: The total number of reactions in the pathway.
* __Reactions Ratio__: The quotient of the number of reactions found divided by the total number of reactions in the pathway.
* __Entities Found__: The UniProt accession numbers of the entities found in the pathway.
* __Reactions Found__: The Reactome stable identifiers of the reactions with participating entities found in the pathway.


