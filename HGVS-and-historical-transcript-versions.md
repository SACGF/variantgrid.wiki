### Intro

This describes how to load historical transcript versions into VariantGrid, for instance to load HGVS coordinates using obsolete transcript versions. This was critical functionality for [Shariant](https://shariant.org.au) which needs to recieve classifications from many different curation systems and historical lab data.

### Background

Both Ensembl and RefSeq transcripts are versioned - this is the dot after the transcript ID, eg "NM_000124.2"

An example is the transcript NM_000124 (ERCC6) changed from NM_000124.2 in GRCh37.p9 to NM_000124.3 in GRCh37.p10.

Using versions is critical for resolving HGVS back to variant coordinates, as the exon boundaries may have changed with versions. 

### Problem

While it's critical to keep track of transcript versions, it's challenging to get all transcript versions for a genome build - for instance to be able to resolve historical HGVS coordinates.

There's no way to download all historical transcript versions from NCBI (I have requested this from them) though you can get them via the API in gene coordinates. But this requires realigning to a genome to get the coordinates (eg using splign) 

### Historical sources

* NCBI store archives of the GFF3s produced for their genome patch releases [here](https://ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/all_assembly_versions/)
* You can take a snapshot of the current values in UCSC
* The project [Universal Transcript Archive](https://github.com/biocommons/uta) has taken regular snapshots of transcript versions

I have taken some UCSC snapshots over time. Each of these sources contain transcript versions not found in the others.

### INSTALL

```
wget hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/gff3ToGenePred
chmod a+x gff3ToGenePred
```

Here's how to get a huge list of historical transcripts:

### GRCh37

After re-arrangement, new data is here:

ftp://ftp.ncbi.nlm.nih.gov/genomes/archive/old_refseq/Homo_sapiens/ARCHIVE/


```
# NCBI have recently rearranged their FTP site and I don't know where this is anymore
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/Homo_sapiens/ARCHIVE/BUILD.37.3/GFF/ref_GRCh37.p5_top_level.gff3.gz \
    ftp://ftp.ncbi.nlm.nih.gov/genomes/Homo_sapiens/ARCHIVE/ANNOTATION_RELEASE.103/GFF/ref_GRCh37.p9_top_level.gff3.gz \
    ftp://ftp.ncbi.nlm.nih.gov/genomes/Homo_sapiens/ARCHIVE/ANNOTATION_RELEASE.104/GFF/ref_GRCh37.p10_top_level.gff3.gz \
    ftp://ftp.ncbi.nlm.nih.gov/genomes/Homo_sapiens/ARCHIVE/ANNOTATION_RELEASE.105/GFF/ref_GRCh37.p13_top_level.gff3.gz


wget ftp://ftp.ncbi.nlm.nih.gov/refseq/H_sapiens/annotation/GRCh37_latest/refseq_identifiers/GRCh37_latest_genomic.gff.gz
# "zcat GRCh37_latest_genomic.gff.gz | less" to check annotation number to rename to below
mv GRCh37_latest_genomic.gff.gz ncbi_105_GRCh37.p13_top_level.gff3.gz

for gff3 in *GRCh37*.gff3.gz
do
    GENEPRED="$(basename ${gff3} .gff3.gz).genePred"
    gff3ToGenePred -processAllGeneChildren -geneNameAttr=Name -rnaNameAttr=transcript_id ${gff3} ${GENEPRED}
done

# Listed newest -> oldest
python3 manage.py import_gene_annotation --genome-build=GRCh37 --annotation-consortium=RefSeq \
--gff \
    ${GENEPRED_DATA_DIR}/ncbi_105_GRCh37.p13_top_level.gff3.gz \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p13_top_level.gff3.gz \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p10_top_level.gff3.gz \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p9_top_level.gff3.gz \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p5_top_level.gff3.gz \
--genePred \
    ${GENEPRED_DATA_DIR}/ncbi_105_GRCh37.p13_top_level.genePred \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p13_top_level.genePred \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p10_top_level.genePred \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p9_top_level.genePred \
    ${GENEPRED_DATA_DIR}/ref_GRCh37.p5_top_level.genePred

# Load genePred only (won't always use correct gene names or provide descriptions/biotype etc)
python3 manage.py import_gene_annotation --genome-build=GRCh37 --annotation-consortium=RefSeq \
--gff None None None None \
--genePred \
    ${GENEPRED_DATA_DIR}/uta_20180821_transcripts_GRCh37.genePred \
    ${GENEPRED_DATA_DIR}/ucsc_hg19.20190821.genePred \
    ${GENEPRED_DATA_DIR}/ucsc_hg19.20181211.genePred \
    ${GENEPRED_DATA_DIR}/ucsc_hg19.2014.genePred
```

### GRCh38

```
# NCBI have recently rearranged their FTP site and I don't know where this is anymore
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/Homo_sapiens/ARCHIVE/ANNOTATION_RELEASE.106/GFF/ref_GRCh38_top_level.gff3.gz \
    ftp://ftp.ncbi.nlm.nih.gov/genomes/Homo_sapiens/ARCHIVE/ANNOTATION_RELEASE.108/GFF/ref_GRCh38.p7_top_level.gff3.gz \
    ftp://ftp.ncbi.nlm.nih.gov/genomes/Homo_sapiens/GFF/ref_GRCh38.p12_top_level.gff3.gz

wget ftp://ftp.ncbi.nlm.nih.gov/refseq/H_sapiens/annotation/GRCh38_latest/refseq_identifiers/GRCh38_latest_genomic.gff.gz
# "zcat GRCh38_latest_genomic.gff.gz | less" to check annotation number to rename to below
mv GRCh38_latest_genomic.gff.gz ncbi_109_GRCh38.p13_top_level.gff3.gz


for gff3 in *GRCh38*.gff3.gz
do
    GENEPRED="$(basename ${gff3} .gff3.gz).genePred"
    gff3ToGenePred -processAllGeneChildren -geneNameAttr=Name -rnaNameAttr=transcript_id ${gff3} ${GENEPRED}
done

# Listed newest -> oldest
python3 manage.py import_gene_annotation --genome-build=GRCh38 --annotation-consortium=RefSeq \
--gff \
    ${GENEPRED_DATA_DIR}/ncbi_109_GRCh38.p13_top_level.gff3.gz \
    ${GENEPRED_DATA_DIR}/ncbi_106_GRCh38.p13.gff3.gz \
    ${GENEPRED_DATA_DIR}/ref_GRCh38.p12_top_level.gff3.gz \
    ${GENEPRED_DATA_DIR}/ref_GRCh38.p7_top_level.gff3.gz \
--genePred \
    ${GENEPRED_DATA_DIR}/ncbi_109_GRCh38.p13_top_level.genePred \
    ${GENEPRED_DATA_DIR}/ncbi_106_GRCh38.p13.genePred \
    ${GENEPRED_DATA_DIR}/ref_GRCh38.p12_top_level.genePred \
    ${GENEPRED_DATA_DIR}/ref_GRCh38.p7_top_level.genePred

# Load genePred only (won't always use correct gene names or provide descriptions/biotype etc)
python3 manage.py import_gene_annotation --genome-build=GRCh38 --annotation-consortium=RefSeq \
--gff None None None \
--genePred \
    ${GENEPRED_DATA_DIR}/uta_20180821_transcripts_GRCh38.genePred \
    ${GENEPRED_DATA_DIR}/ucsc_hg38.20190821.genePred \
    ${GENEPRED_DATA_DIR}/ucsc_hg38.20181211.genePred
```

