### Intro

This describes how to load historical transcript versions into VariantGrid, for instance to load HGVS coordinates using obsolete transcript versions. This was critical functionality for [Shariant](https://shariant.org.au) which needs to recieve classifications from many different curation systems and historical lab data.

### Background

Both Ensembl and RefSeq transcripts are versioned - this is the dot after the transcript ID, eg "NM_000124.2"

An example is the transcript NM_000124 (ERCC6) changed from NM_000124.2 in GRCh37.p9 to NM_000124.3 in GRCh37.p10.

Using versions is critical for resolving HGVS back to variant coordinates, as the exon boundaries may have changed with versions. 

### Problem

While it's critical to keep track of transcript versions, it's challenging to get all transcript versions for a genome build - for instance to be able to resolve historical HGVS coordinates.

There's no way to download all historical transcript versions from NCBI (I have requested this from them) though you can get them via the API in gene coordinates. But this requires realigning to a genome to get the coordinates (eg using splign) 

So, we'll download all historical versions available on the internet, and insert them one after another.

### RefSeq

Run the following (picking appropriate genome builds for your system)

```
cd /tmp/
${VARIANTGRID_DIR}/genes/scripts/refseq/download_refseq_gene_annotation_grch37.sh
${VARIANTGRID_DIR}/genes/scripts/refseq/download_refseq_gene_annotation_grch38.sh
${VARIANTGRID_DIR}/genes/scripts/refseq/create_refseq_genepred.sh
${VARIANTGRID_DIR}/genes/scripts/refseq/vg_insert_refseq_grch37.sh
${VARIANTGRID_DIR}/genes/scripts/refseq/vg_insert_refseq_grch38.sh
```


