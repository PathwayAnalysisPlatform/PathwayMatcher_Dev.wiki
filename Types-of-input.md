1. Max Quant matrix file.
1. Peptide list
    * Simple list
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
    * List with PTM sites
Each line of the file corresponds to a single protein and has two fields: Uniprot accession and a set of PTM sites. This is used in case the type of the modifications is not known. Each line must follow any of these formats:
- A row with a single uniprot accession
~~~~
P00519
~~~~
- A row with a uniprot accession and a PTM site. The two fields are separated by a ','.
~~~~
P11274,177
~~~~
- A row with a uniprot accession and a set of PTM sites separated by ';'.
~~~~
P31749,473;308
~~~~
Example file: 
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
    * List with PTM types and sites
Each line of the file corresponds to a single protein and has two fields: Uniprot accession and a set of PTMs. The PTMs are specified using the 
~~~~
P00519,00000:245;00000:412
P31749,00000:473;00000:308
P11274,00000:177
P22681,00000:774
P22681
P16220,00000:133
P46109,00000:207
P27361,00000:202;00000:204
Q9UQC2,00000:452
Q15759,00000:180;00000:182
O15530,00000:241
P62753,00000:235;00000:236;00000:240
P12931,00000:419
P40763,00000:705;00000:727
P42229,00000:694
~~~~

1. Gene/Protein list
    * Simple list
    * List with PTM sites
    * List with PTM types and sites
1. SNPs
    * single SNP rsId
    * SNP rsId list:
The list must be ordered by chromosome and position. The list must not have duplicates. All rsids must appear in the build 37 of the genome.