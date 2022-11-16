### Background

See [[Transcript Versions and Python HGVS library discussion]] - we use a [modified version of PyHGVS](https://github.com/SACGF/hgvs) for HGVS resolution and have a spin-off project https://github.com/SACGF/cdot/ which collects transcripts in a JSON.gz format, and has loaders for both Python HGVS libraries

### Obtaining annotation files

[[Download Transcript Version Data]] - quicker install from pre-generated files
[[Generating Transcript Version Data]] - generate from public data

### Gene Annotation - install


The gene/transcript and gene/symbol or symbol for HGNC changes over time. When we merge data from historical files, we always keep the latest one. See [cdot instructions for creating transcript JSON.gz files](https://github.com/SACGF/cdot/wiki/Create-data-from-scratch)

This will produce a lot of data, you need the final files for each build/annotation consortium combination, then load them into VariantGrid:

```
python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.refseq.grch37.json.gz --annotation-consortium=RefSeq --genome-build=GRCh37 --clear-obsolete

python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.refseq.grch38.json.gz --annotation-consortium=RefSeq --genome-build=GRCh38 --clear-obsolete

python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.ensembl.grch37.json.gz --annotation-consortium=Ensembl --genome-build=GRCh37 --clear-obsolete

python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.ensembl.grch38.json.gz --annotation-consortium=Ensembl --genome-build=GRCh38 --clear-obsolete
```

# Gene Annotation Release

In the step above, we keep the latest versions after merging many GTFs, eg the final transcript/gene/symbol relationship will be from the most recent file containing the transcript.

For consistent analyses, we need to keep a snapshot of a certain state, eg the gene/symbol mappings for Ensembl release 100 (the release used by a GRCh38 Ensembl variant annotation) so a gene list filter always returns the same results.

To do this, we create a **GeneAnnotationRelease** which is loaded from a single RefSeq/Ensembl GTF for each Variant Annotation Version. You need to do this AFTER the normal annotations have been imported (eg the merged file that also contains the individual release)

### Gene Annotation Release - find version

In VariantGrid, go to the annotation page, then version. In the grid at the bottom, the 2nd column "VEP" will be eg 100, 103 etc and 3rd column "Annotation Consortium" will be Ensembl or RefSeq. You only need to do the following for each VEP annotation version you use (if you are using both 37/38 you will need to do 2 gene annotation releases)

ENSEMBL:

* GRCh37 will probably remain frozen at v87 - eg see [GRCh37 release 108](http://ftp.ensembl.org/pub/grch37/release-108/gff3/homo_sapiens/)
* GRCh38, the release equals the VEP version [GRCh38 release 108](http://ftp.ensembl.org/pub/release-108/gff3/homo_sapiens/)

RefSeq:

* See [VEP Cache](https://m.ensembl.org/info/docs/tools/vep/script/vep_cache.html) CTR+F for "Data in the cache" for latest version, or  [Issue](https://github.com/Ensembl/ensembl-vep/issues/833). If you just have a GFF the release number can be found via ```zcat gff | head```

### Gene Annotation Release - install for VEP 100

```
# RefSeq GRCh37
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh37 --json-file cdot-0.2.5.refseq.grch37.release_105.20190906.json.gz

# RefSeq GRCh38
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh38 --json-file cdot-0.2.5.refseq.grch38.109.20190607.json.gz

# Ensembl GRCh37 - 37 has been staying on release 87
python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh37 --json-file cdot-0.2.5.ensembl.grch37.release_87.json.gz

# Ensembl GRCh38 - 38 updates with each Ensembl Release
python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh38 --json-file 
cdot-0.2.5.ensembl.grch38.release_100.json.gz
```

### VEP 106

```
# Can just re-use GRCh37 above

# Ensembl GRCh38 - 38 updates with each Ensembl Release
python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh38 --json-file /data/annotation/variantgrid_setup_data/gene_annotation/ensembl/GRCh38/cdot-0.2.5.ensembl.grch38.release_106.json.gz --release=ensembl_grch38_106
```

**Django Admin**

In Django Admin, open "variant_annotation_version" then set "gene_annotation_release" to what was uploaded in the previous step, then save.
