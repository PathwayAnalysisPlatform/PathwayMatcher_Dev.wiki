The input can be:
* [Protein lists](#protein-lists), with or without post-translational modifications (PTMs).
* [Peptide lists](#peptide-lists), with or without post-translational modifications (PTMs).
* [List of Genetic variant identifiers](#genetic-variants-list).

# Protein lists
### Simple Protein list
File with a one Uniprot Accession [\[1\]](#references) in each line.
 
Command line argument:
~~~~
-t uniprotList
~~~~

Example:
~~~~
P00519
P31749
P11274
P22681
P22681
P16220
P46109
P27361
Q9UQC2
~~~~

### Protein list of Proteins with PTM sites
Each line of the file corresponds to a single protein and has two fields: Uniprot accession and a set of PTM sites. This is used in case the type of the modifications is not known. 

Command line argument:
~~~~
-t uniprotListAndSites
~~~~

Each line must follow any of these formats:
- A protein without modifications.
~~~~
P00519
~~~~
- A protein with an unkown PTM at a specific site. The two fields are separated by a ','.
~~~~
P11274,177
~~~~
- A protein with unkonwn type of PTMs at spefici sites separated by ';'. The sites can be ordered randomly.
~~~~
P31749,473;308;201;203
~~~~

Example: 
~~~~
P00519,245;412
P31749,473;308
P11274,177
P22681,774
P22681
P16220,133
P46109,207
P27361,202;204
Q9UQC2,452
Q15759,180;182
O15530,241
P62753,235;236;240
P12931,419
P40763,705;727
P42229,694
~~~~

### Protein list with PTM types and sites
Each line of the file corresponds to a single protein and a set of PTMs. Each PTM is specified using a modification identifier and a site, separated by ':'(semicolon). For example: "00046:133". The identifier is a 5 digit id from the Protein Modification Onthology [\[2\]](#references), which corresponds to [O-phospho-L-serine](https://www.ebi.ac.uk/ols/ontologies/mod/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FMOD_00046). The site is an integer number specifying the position of the modified amino acid in the canonical protein sequence defined in Uniprot. 

Command line argument:
~~~~
-t uniprotListAndModSites
~~~~
Each line must follow any of these formats:
- A single protein with no modifications
~~~~
P00519
~~~~
- A protein with one PTM. The two fields are separated by a ','
~~~~
P16220,00046:133
~~~~
- A protein and a set of PTMs separated by ';'. The PTMs can be ordered randomly
~~~~
P62753,00000:235;00000:236;00000:240
~~~~
In case the PTM type is not known, the modification id used is "00000". For example: "00000:245".

<br>Example:
~~~~
P00519,00000:245;00000:412
P31749,00000:473;00000:308
P11274,00000:177
P22681,00000:774
P22681
P16220,00046:133
P46109,00000:207
P27361,00047:202;00048:204
Q9UQC2,00000:452
Q15759,00048:182;00047:180
O15530,00000:241
P62753,00000:235;00000:236;00000:240
P12931,00048:419
P40763,00000:705;00000:727
P42229,00048:694
~~~~

# Peptide lists
### Simple list
File with a one peptide in each line. 

Command line argument:
~~~~
-t peptideList
~~~~

Example:
~~~~
VGENHLVKVA
MSDVAIVKEG
GSPGKARPGT
HHLSPHPPGT
HHLSPHPPGT
QNKTLIEELKALKDLYCHKSD
MSSARFDSSDRSAWYMGPVSRQEAQTRLQGQRHGMFLVRDSSTCPGDYVL
LTEYVATRWYRAPEIMLNSKGYTKSIDIWSVGCILAEMLSNRPIFPGKHYLDQLNHILGILGSPSQEDLNCIINMKARNYLQSLPSKTKVAWAKLFPKSD
LPKPSRHNTEFRDSTYDLPRSLASHGHTKG
EALAHAYFSQ
SQELRPEAKN
MKLNISFPATGCQKLIEVDD
MGSNKSKPKDASQRRRSLEPAENVHGAGGG
WDQVAEVLSWQFSSTTKRGLSIEQLTTLAEKLLGPGVNYSGCQITWAKFC
CVMEYHQATGTLSAHFRNMSLKRIKRADRRGAESVTEEKF
~~~~

### Peptide List with PTM sites
Each line of the file corresponds to a single peptide and has two fields: peptide sequence and a set of PTM sites. This is used in case we want to indicate a PTM in a specific position of the peptide, but don not know the type of modification.

Command line argument:
~~~~
-t peptideListAndSites
~~~~

Each line must follow any of these formats:
- A protein without modifications.
~~~~
KDGATMKTFC
~~~~
- A protein with an unknown PTM at a specific site. The two fields are separated by a ','.
~~~~
KDGATMKTFC,7
~~~~
- A protein with unknown type of PTMs at specific sites separated by ';'. The sites can be ordered randomly.
~~~~
LTEYVATRWY,1;3
~~~~
Example: 
~~~~
KDGATMKTFC
KDGATMKTFC,7
QFSYSASGTA,2
LTEYVATRWY,1;3
QCEGEEDTEYMTPSSRPLRPLDTSQSSRACDCDQQIDSCTYEAMYNIQSQAPSITESSTFGEGNLAAAHANTGPEESENEDDGYDVPKPPVPAVLARRTL,9;40;83
~~~~

The pathway search will find the candidate proteins containing each peptide. If various peptides are related to the same protein, then all the PTM sites for the different peptides are grouped. Then results will show the proteins in substates where they contain at least one of the PTM sites.

### Peptide List with PTM types and sites
Command line argument:
~~~~
-t peptideListAndModSites
~~~~


# Genetic variants list
### SNP rsId list:
The file contains one rsid identifier as defined in [dbSNP](https://www.ncbi.nlm.nih.gov/projects/SNP/)<sup>[\[3\]](#references)</sup> on each row. The list must be ordered by chromosome and base pair (bp). The list must not have duplicates. All rsids must appear in the build 37 of the genome.

Command line argument:
~~~~
-t rsidList
~~~~

Example:
~~~~
rs187174427
rs182321900
rs566371895
rs375798137
~~~~

# References
\[1\] [UniProt: the universal protein knowledgebase. Nucleic Acids Res. 45: D158-D169 (2017)](http://dx.doi.org/doi:10.1093/nar/gkw1099) <br>
\[2\] [The PSI-MOD community standard for representation of protein modification data. Nature Biotechnology 26, 864 - 866 (2008)](http://www.nature.com/nbt/journal/v26/n8/full/nbt0808-864.html) <br>
\[3\] [dbSNP](https://www.ncbi.nlm.nih.gov/projects/SNP/)

