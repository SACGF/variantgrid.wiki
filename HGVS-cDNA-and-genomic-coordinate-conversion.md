Ensembl transcripts completely match the reference genome they are annotated against. Where the underlying reference sequence changed in the move from GRCh37 to GRCh38, they incremented the transcript version.

RefSeq transcripts exists independently of a genome build, that is, it's just a sequence.

These sequences "may be created in part or entirely from genomic accessions" (as well as transcripts) see [FAQ: Why not transcript?](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.why_is_a_transcript_refseq_rec) and [FAQ: What sequence?](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.what_sequence_is_used_to_defin)

This means their sequence won't always match a build, (or all builds/patch versions)

### Transcript genome coordinates

RefSeq and Ensembl regularly release gene annotation GFF/GTFs which contain transcript exon/CDS etc coordinates for a particular genome build. These are made by aligning cDNA sequences to the genome using a mapping tool like "spline".

Some variant databases / curation systems align transcripts to genome builds themselves, so there are HGVSs out there using transcripts that have never appeared in official GTF/GFF releases.

### RefSeq Alignment gaps

Because refseq has sequence differences, the alignment may have gaps. 

In RefSeq GFF/GTFs, there are "cDNA_match" records with "gap_count" attributes. We can also detect them by comparing the transcript sequence length (from Fasta or API) and the sum of exons lengths in build coordinates. Comparing lengths won't be able to find alignment gaps with an equal number of insertions and deletions.

## Transcript versions and genome builds

Transcript versions are build independent sequences - VariantGrid stores these sequences (from Fasta or API) and length in the TranscriptVersionSequenceInfo record (genome build independent)

A VariantGrid TranscriptVersion is from a RefSeq/Ensembl GFF/GTF and thus is tied to a genome build (there may be a copy per build). We should probably rename TranscriptVersionSequenceInfo to TranscriptVersion and make the current TranscriptVersion TranscriptVersionCoordinate

### Python HGVS libraries

For local (ie Python library) HGVS conversion, we need the genome coordinates, which means we can only locally convert transcript versions that have appeared in RefSeq/Ensembl GTF/GFFs (unless we align them ourselves). We use previous releases to obtain [historical transcript versions](https://github.com/SACGF/variantgrid/wiki/HGVS-and-historical-transcript-versions)
 
Python has 2 HGVS libraries, [pyhgvs](https://github.com/counsyl/hgvs) and [biocommons HGVS](https://github.com/biocommons/hgvs)

BioCommons HGVS explains the gapped problem:

https://hgvs.readthedocs.io/en/stable/examples/using-hgvs.html?highlight=gap#projecting-in-the-presence-of-a-genome-transcript-gap

PyHGVS doesn't handle gaps, I can't get UTA to load due to Docker issues and firewalls preventing direct SQL access.

BioCommons UTA has a slightly different issue with unaligned regions (slightly different than gaps) [See issue](https://github.com/biocommons/uta/issues/198)

### Web services

* Mutalyzer
* ClinGen Allele Registry

### Other conversion programs

VEP can convert genome coordinates to HGVS correctly locally (though only with transcript/versions in the VEP annotation release)
VEP can only perform HGVS to coordinates calculations online (ie via API) and that appears to have the [gap issue](https://github.com/Ensembl/ensembl-vep/issues/1053).
