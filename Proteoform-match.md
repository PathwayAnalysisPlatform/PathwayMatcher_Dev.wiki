Proteoform matching
There will be two ways to accept that proteoforms match:
•	At least one PTM in common.
•	At least all the annotated PTMs in common.
ONE: At least one input ptms matches
-	Both have the same UniProt Accession
-	The Isoform is the same; either:
o	Both have an isoform specified. Ex: P31749-3 
o	Both refer to the default one. Ex: P31749
-	The subsequence range will not be taken into account in the regular use case. In case they are used, both Start and End coordinates must match. A pair of coordinates matches if:
o	Both are known (positive integer) coordinates and are the same.
o	Both are known (positive integer) coordinates and they are different, but the absolute difference between the two coordinates is less than or equal to a predefined margin.
o	One of the coordinates is unknown ("null", empty, "?", “-1”).
-	The PTMs:
o	The input matches at least ONE of the reference PTMs.
o	A PTM matches if:
	The types are either the same or one is super type of the other.
	Same rules as above to compare coordinates.

SUPERSET: Input has all reference PTMs or more ("Guilty until proven innocent")
-	Both have the same UniProt Accession
-	The Isoform is the same; either:
o	Both have an isoform specified. Ex: P31749-3 
o	Both refer to the default one. Ex: P31749
-	The subsequence range will not be taken into account in the regular use case. In case they are used, both Start and End coordinates must match. A pair of coordinates matches if:
o	Both are known (positive integer) coordinates and are the same.
o	Both are known (positive integer) coordinates and they are different, but the absolute difference between the two coordinates is less than or equal to a predefined margin.
o	One of the coordinates is unknown ("null", empty, "?", “-1”). 
-	The PTMs:
o	The input contains at least ALL the reference PTMs (Input is superset or equal).
o	A PTM matches if:
	The types are either the same or one is super type of the other.
	Same rules as above to compare coordinates.
SUBSET: All input PTMs match ("Innocent until proven guilty")
-	Both have the same UniProt Accession
-	The Isoform is the same; either:
o	Both have an isoform specified. Ex: P31749-3 
o	Both refer to the default one. Ex: P31749
-	The subsequence range will not be taken into account in the regular use case. In case they are used, both Start and End coordinates must match. A pair of coordinates matches if:
o	Both are known (positive integer) coordinates and are the same.
o	Both are known (positive integer) coordinates and they are different, but the absolute difference between the two coordinates is less than or equal to a predefined margin.
o	One of the coordinates is unknown ("null", empty, "?", “-1”). 
-	The PTMs:
o	The reference contains at least ALL the input PTMs (Input is subset).
o	A PTM matches if:
	The types are either the same or one is super type of the other.
	Same rules as above to compare coordinates.

Extra considerations:
•	Negative values, zero or floating-point numbers are invalid as sequence coordinates.
•	We accept only PSI-MOD ontology modification types.
•	The margin to compare the coordinates should be set as an unsigned integer parameter so that different values can be tested.
Tables 1 and 2 show examples to match the PTM types and coordinates respectively. The examples use the types depicted in figure 1, a subset of the PSI-MOD ontology.
