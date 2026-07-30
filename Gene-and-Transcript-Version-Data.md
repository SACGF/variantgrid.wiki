### Background

See [[Transcript Versions and Python HGVS library discussion]] - HGVS resolution defaults to
[biocommons hgvs](https://github.com/biocommons/hgvs) (with our [PyHGVS fork](https://github.com/SACGF/hgvs)
as the legacy alternative, being retired), and both are fed by our spin-off project
https://github.com/SACGF/cdot/ which collects transcripts in a JSON.gz format.

### Obtaining annotation files

Running `import_cdot_latest` (below) downloads pre-generated cdot files, which is what you want
almost always. [[Generating Transcript Version Data]] covers generating them from public data yourself.

### Gene Annotation - install

The gene/transcript and gene/symbol or symbol for HGNC changes over time. When we merge data from historical files, we always keep the latest one. See [cdot instructions for creating transcript JSON.gz files](https://github.com/SACGF/cdot/wiki/Create-data-from-scratch)

Run the following to download the latest cdot data and insert into the database:

```
python3 manage.py import_cdot_latest
```


# Gene Annotation Release

In the step above, we keep the latest versions after merging many GTFs, eg the final transcript/gene/symbol relationship will be from the most recent file containing the transcript.

For consistent analyses, we need to keep a snapshot of a certain state, eg the gene/symbol mappings for Ensembl release 100 (the release used by a GRCh38 Ensembl variant annotation) so a gene list filter always returns the same results.

To do this, we create a **GeneAnnotationRelease** which is loaded from a single RefSeq/Ensembl GTF for each Variant Annotation Version. You need to do this AFTER the normal annotations have been imported (eg the merged file that also contains the individual release)

### Gene Annotation Release - find version

In VariantGrid, go to the annotation page, then version. In the grid at the bottom, the 2nd column "VEP" will be eg 100, 103 etc and 3rd column "Annotation Consortium" will be Ensembl or RefSeq. You only need to do the following for each VEP annotation version you use (if you are using both 37/38 you will need to do 2 gene annotation releases)

ENSEMBL:

* GRCh37 will probably remain frozen at v87 - eg see [GRCh37 GFF3 releases](http://ftp.ensembl.org/pub/grch37/)
* GRCh38, the release equals the VEP version - eg see [GRCh38 GFF3 releases](http://ftp.ensembl.org/pub/)

RefSeq:

* In "Annotation Version" page, expand version and look for "Refseq" entry, eg: ```105.20220307 - GCF_000001405.25_GRCh37.p13_genomic.gff```

### Gene Annotation Release - install

Unlike `import_cdot_latest`, this needs a **single-release** cdot file, so you pick the file matching
the VEP version you found above. Browse [cdot data releases](https://github.com/SACGF/cdot/releases)
for the current `data_v*` tag and the exact filenames - the pattern is:

```
https://github.com/SACGF/cdot/releases/download/data_v${CDOT_DATA}/cdot-${CDOT_DATA}.<source-gff-name>.json.gz
```

Set `CDOT_DATA` to the latest cdot data release (the `cdot` library version in `requirements.txt` is a
reasonable floor), then for each build/consortium you use:

```
export CDOT_DATA=0.2.30  # Check https://github.com/SACGF/cdot/releases for latest
cd /tmp

# RefSeq GRCh37 - use the RefSeq release named on your Annotation Version page
wget https://github.com/SACGF/cdot/releases/download/data_v${CDOT_DATA}/cdot-${CDOT_DATA}.GCF_000001405.25_GRCh37.p13_genomic.105.20220307.gff.json.gz
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh37 --json-file /tmp/cdot-${CDOT_DATA}.GCF_000001405.25_GRCh37.p13_genomic.105.20220307.gff.json.gz --release=GRCh37_refseq_105_20220307

# RefSeq GRCh38
wget https://github.com/SACGF/cdot/releases/download/data_v${CDOT_DATA}/cdot-${CDOT_DATA}.GCF_000001405.40_GRCh38.p14_genomic.RS_2023_10.gff.json.gz
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh38 --json-file /tmp/cdot-${CDOT_DATA}.GCF_000001405.40_GRCh38.p14_genomic.RS_2023_10.gff.json.gz --release=GRCh38_refseq_40_RS_2023_10

# Ensembl GRCh37 - 37 has been staying on release 87
wget https://github.com/SACGF/cdot/releases/download/data_v${CDOT_DATA}/cdot-${CDOT_DATA}.ensembl.Homo_sapiens.GRCh37.87.gff3.json.gz
python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh37 --json-file /tmp/cdot-${CDOT_DATA}.ensembl.Homo_sapiens.GRCh37.87.gff3.json.gz --release=GRCh37_ensembl_87

# Ensembl GRCh38 - 38 updates with each Ensembl Release, so match your VEP version
wget https://github.com/SACGF/cdot/releases/download/data_v${CDOT_DATA}/cdot-${CDOT_DATA}.ensembl.Homo_sapiens.GRCh38.116.gff3.json.gz
python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh38 --json-file /tmp/cdot-${CDOT_DATA}.ensembl.Homo_sapiens.GRCh38.116.gff3.json.gz --release=GRCh38_ensembl_116
```

`--clear-obsolete` is also available to clear old transcripts.

**Django Admin**

In Django Admin, open "variant_annotation_version" then set "gene_annotation_release" to what was uploaded in the previous step, then save.

## See also

* [[Annotation Column Versions]] - a VEP/columns upgrade usually needs a matching gene annotation release
* [[Generating Transcript Version Data]]
