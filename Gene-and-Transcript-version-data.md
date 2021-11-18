### Intro

We need as many transcript versions we can find to be able to resolve historical HGVS names that have old transcript versions.

### Background

Both Ensembl and RefSeq transcripts are versioned - this is the dot after the transcript ID, eg "NM_000124.2"

An example is the transcript NM_000124 (ERCC6) changed from NM_000124.2 in GRCh37.p9 to NM_000124.3 in GRCh37.p10.

Using versions is critical for resolving HGVS back to variant coordinates, as the exon boundaries may have changed with versions. 

### Alignment gaps

Genomic coordinates for transcript exons/CDS etc are made by aligning cDNA sequences to the genome.

Ensembl transcripts always match the reference sequence, but some RefSeq transcript sequences differ from the reference genome, so the alignment can have gaps.

We can adjust for these gaps if we have "cDNA_match" alignment information, but cannot currently handle partial alignments.

### How to produce these data files

Ensembl and RefSeq GFFs only contain the latest transcript versions - to be able to resolve historical HGVSs, we need copies of every transcript version we can find. We thus download all the GFFs, then keep the most recent copy of each transcript version, and store the URL it was produced with.

PyHGVS contains a script that will download all known GFF files, then create PyHGVS data for all of the latest transcript versions.

```
python3 -m pip install pyreference
git clone https://github.com/SACGF/pyhgvs
./hgvs/generate_transcript_data/ensembl_gene_annotation_grch37.sh
./hgvs/generate_transcript_data/ensembl_gene_annotation_grch38.sh
./hgvs/generate_transcript_data/refseq_gene_annotation_grch37.sh
./hgvs/generate_transcript_data/refseq_gene_annotation_grch38.sh
```

The merged multi GTF/GFF files look like: "pyhgvs_transcripts_refseq_grch38.json.gz"

### Gene Annotation Release

The gene symbol associated with a transcript can change over time. We need to be able to freeze this so that eg an analysis that filters to a gene list will return the same results, even if later the gene/transcript link changes.

So - you will need to create a Gene Annotation Release for each VEP annotation version.



### See also

[SACGF fork of PyHGVS library](https://github.com/SACGF/hgvs) to handle alignment gaps (this is in VariantGrid requirements.txt)

[PyReference](https://bitbucket.org/sacgf/pyreference/) - Python lib to convert GFF3/GTF to JSON for easier processing.
