### Background

Both Ensembl and RefSeq transcripts are versioned - this is the dot after the transcript ID, eg "NM_000124.2"

An example is the transcript NM_000124 (ERCC6) changed from NM_000124.2 in GRCh37.p9 to NM_000124.3 in GRCh37.p10.

Using versions is critical for resolving HGVS back to variant coordinates, as the exon boundaries may have changed with versions. 

We need to obtain as many 

### Alignment gaps

Genomic coordinates for transcript exons/CDS etc are made by aligning cDNA sequences to the genome.

Ensembl transcripts always match the reference sequence, but some RefSeq transcript sequences differ from the reference genome, so the alignment can have gaps.

We can adjust for these gaps if we have "cDNA_match" alignment information, but cannot currently handle partial alignments.

## Python HGVS library comparison

### BioCommons HGVS

https://github.com/biocommons/hgvs/

[Universal Transcript Archive](https://github.com/biocommons/uta/)

### Counsyl PyHGVS

https://github.com/counsyl/hgvs/
