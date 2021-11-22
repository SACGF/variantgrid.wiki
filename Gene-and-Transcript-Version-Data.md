### Intro

We create this data and put it up on variantgrid.com for easier installation. To generate the files used below from scratch see [[Generating Transcript Version Data]]

### Gene Annotation - install

Used to resolve HGVS to genomic coordinates - contains as many transcript versions as we can find.

```
# GRCh37
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_ensembl_grch37.json.gz
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_refseq_grch37.json.gz

python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh37 --json-file ${gene_annotation_dir}/pyhgvs_transcripts_ensembl_grch37.json.gz

python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh37 --json-file ${gene_annotation_dir}/pyhgvs_transcripts_refseq_grch37.json.gz
```

```
# GRCh38
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_ensembl_grch38.json.gz
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_refseq_grch38.json.gz

python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh38 --json-file ${gene_annotation_dir}/pyhgvs_transcripts_ensembl_grch38.json.gz

python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh38 --json-file ${gene_annotation_dir}/pyhgvs_transcripts_refseq_grch38.json.gz
```

### Gene Annotation Release - install

The gene symbol associated with a transcript can change over time. We need to be able to freeze this so that eg an analysis that filters to a gene list will return the same results, even if later the gene/transcript link changes.

So we need to create a *Gene Annotation Release* that contains the exact symbol/gene/transcript versions used in a VEP annotation version.

**Step 1: Find the number of your VEP release (eg 100, 103)**

Go to the Annotation -> Version page.

At the bottom, there is a grid, the 2nd column "VEP" will be eg 100, 103 etc and 3rd column "Annotation Consortium" will be Ensembl or RefSeq. You only need to do the following for each VEP annotation version you use (if you are using both 37/38 you will need to do 2 gene annotation releases)

ENSEMBL:

* GRCh37 will probably remain frozen at v87 - eg see [GRCh37 release 104](http://ftp.ensembl.org/pub/grch37/release-104/gff3/homo_sapiens/)
* GRCh38, the release equals the VEP version [GRCh38 release 104](http://ftp.ensembl.org/pub/release-104/gff3/homo_sapiens/)

RefSeq:

* See [VEP Cache](https://m.ensembl.org/info/docs/tools/vep/script/vep_cache.html) CTR+F for "Data in the cache" for latest version 

**Step 2: Download the release data**

```
# Ensembl GRCh37 - v87
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_ensembl_grch37_v87.json.gz
# Ensembl GRCh38 - v100
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_ensembl_grch38_v100.json.gz
```

```
# RefSeq GRCh37 - v105
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_refseq_grch37_v105.20190906.json.gz
# RefSeq GRCh38 - v109
wget https://variantgrid.com/static/gene_annotation/pyhgvs_transcripts_refseq_grch38_v109.20190607.json.gz
```

**Step 3: Run management command **

You need to do this AFTER the gene annotation install (ie the transcript versions should already be in the DB)

```
# Ensembl
python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh37 --json-file=pyhgvs_transcripts_ensembl_grch37_v87.json.gz --release=ensembl_grch37_v87
python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh38 --json-file=pyhgvs_transcripts_ensembl_grch38_v100.json.gz --release=ensembl_grch38_v100
```

```
# RefSeq
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh37 --json-file=pyhgvs_transcripts_refseq_grch37_v105.20190906.json.gz --release=refseq_grch37_v105.20190906
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh38 --json-file=pyhgvs_transcripts_refseq_grch38_v109.20190607.json.gz --release=refseq_grch38_v109.20190607
```

**Step 4: Django Admin:**

In Django Admin, open "variant_annotation_version" then set "gene_annotation_release" to what was uploaded in the previous step.

### See Also

[[Transcript Versions and Python HGVS library discussion]]