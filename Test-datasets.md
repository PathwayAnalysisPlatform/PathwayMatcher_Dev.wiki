## Proteins
The [Human protein set](http://www.uniprot.org/uniprot/?query=*&fil=organism%3A%22Homo+sapiens+%28Human%29+%5B9606%5D%22+AND+reviewed%3Ayes) from Uniprot/Swiss-Prot which are manually annotated and reviewed (release 2017_10).
## Proteoforms
The list of all annotated proteoforms in Reactome Graph database version 62. 
The query to obtain the in the Neo4j console is:
~~~~
MATCH (re:ReferenceEntity)<-[:referenceEntity]-(ewas:EntityWithAccessionedSequence)
WHERE re.databaseName = 'UniProt' AND ewas.speciesName = 'Homo sapiens'
WITH re, ewas
OPTIONAL MATCH (ewas)-[:hasModifiedResidue]->(mr)
WITH re, ewas, collect(mr.coordinate) as ptmSet
OPTIONAL MATCH (p:Pathway)-[:hasEvent*]->(r:Reaction)-[:input|output|catalystActivity|physicalEntity|regulatedBy|regulator|hasComponent|hasMember|hasCandidate*]->(ewas)
WHERE p.speciesName = 'Homo sapiens' AND r.speciesName = 'Homo sapiens'
WITH DISTINCT re.identifier as protein, collect(DISTINCT ewas.stId) as equivalentEwas, ptmSet, size(collect(DISTINCT r.stId)) as reactionCount
RETURN min(reactionCount) as minReactionCount, avg(reactionCount) as avgReactionCount, max(reactionCount) as maxReactionCount
~~~~
## Gene variants
## Peptides

* Proteotypic Peptide Set from [ProteomeTools](http://www.proteometools.org/index.php?id=49) available available from the ProteomeXchange Consortium via the PRIDE repository [PXD004732, release date 01/23/2017](http://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD004732).  It includes 139,797 non-redundant peptides.

* 'Missing Gene' Set, collection of 141,601 non-redundant peptides. Which includes all unique tryptic peptides between 7 and 30 amino acids in length for canonical gene products lacking confident protein level identification in [ProteomicsDB.org](ProteomicsDB.org). The set comprises all the files designated as “TUM_second_pool” and with ".zip" type.
* 'SRMAtlas' Set, which is the SRMAtlas collection of 81497 non-redundant peptides. The set comprises all the files designated as “SRMAtlas” and with ".zip" type.

Each compressed file contains a text file _peptides.txt_ with a list of peptides. 
The utility class used to gather the peptides from all the files is _no.uib.pathwaymatcher.tools.ProteomeTools_PTPListExtractor_. You need to download all the files locally and specify the location in the class.

In total there are 333,784 non-redundant peptides in the reference list used for sampling.