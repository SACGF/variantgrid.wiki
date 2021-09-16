Genomic coordinates for transcript exons/CDS etc are made by aligning cDNA sequences to the genome. These sequences are not identical and the alignment may have gaps. These are detected by the GFF/GTF containing a "gap_count" attribute, or the cDNA transcript length from Fasta or retrieved from API having a different length than the sum of exons lengths in the alignment.

### HGVS / genomic coordinate libraries

Python has 2 HGVS libraries, [pyhgvs](https://github.com/counsyl/hgvs) and [biocommons HGVS](https://github.com/biocommons/hgvs)

### Web services

* Mutalyzer
* ClinGen Allele Registry

### Other conversion programs

VEP can also do HGVS conversion.
