A transcript version exists independently of a genome build, that is, it's just a sequence.

These sequences "may be created in part or entirely from genomic accessions" (as well as transcripts) see [FAQ: Why not transcript?](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.why_is_a_transcript_refseq_rec) and [FAQ: What sequence?](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.what_sequence_is_used_to_defin)

This means their sequence won't always match a build, (or all builds/patch versions)

RefSeq and Ensembl regularly release gene annotation GFF/GTFs which contain transcript exon/CDS etc coordinates for a particular genome build. These are made by aligning cDNA sequences to the genome using a mapping tool like "spline".

### Alignment gaps

Because of sequence differences, the alignment may have gaps. 

In RefSeq GFF/GTFs, there are "cDNA_match" records with "gap_count" attributes. We can also detect them by comparing the transcript sequence length (from Fasta or API) and the sum of exons lengths in build coordinates. Comparing lengths won't be able to find alignment gaps with an equal number of insertions and deletions.

## Transcript versions and genome builds



RefSeq and Ensembl 


### HGVS / genomic coordinate libraries

Python has 2 HGVS libraries, [pyhgvs](https://github.com/counsyl/hgvs) and [biocommons HGVS](https://github.com/biocommons/hgvs)

### Web services

* Mutalyzer
* ClinGen Allele Registry

### Other conversion programs

VEP can also do HGVS conversion.

