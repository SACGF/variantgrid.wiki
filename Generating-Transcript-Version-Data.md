### Background

See [[Transcript Versions and Python HGVS library discussion]] - we use a [modified version of PyHGVS](https://github.com/SACGF/hgvs) for HGVS resolution and have a spin-off project https://github.com/SACGF/cdot/ which collects transcripts in a JSON.gz format, and has loaders for both Python HGVS libraries

### How to produce transcript files

The gene/transcript and gene/symbol or symbol for HGNC changes over time. When we merge data from historical files, we always keep the latest one. See [cdot instructions for creating transcript JSON.gz files](https://github.com/SACGF/cdot/wiki/Create-data-from-scratch)

This will produce a lot of data, you need the final files for each build/annotation consortium combination, then load them into VariantGrid:

```
python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.refseq.grch37.json.gz --annotation-consortium=RefSeq --genome-build=GRCh37 --clear-obsolete

python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.refseq.grch38.json.gz --annotation-consortium=RefSeq --genome-build=GRCh38 --clear-obsolete

python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.ensembl.grch37.json.gz --annotation-consortium=Ensembl --genome-build=GRCh37 --clear-obsolete

python3 manage.py import_gene_annotation --json-file ${DATA_DIR}/cdot-0.2.5.ensembl.grch38.json.gz --annotation-consortium=Ensembl --genome-build=GRCh38 --clear-obsolete
```

### Gene Annotation Release - creating data

In the step above, we keep the latest versions after merging many GTFs.

For consistent analyses, we need to keep a snapshot of a certain state, eg the gene/symbol mappings for Ensembl release 100 (the release used by GRCh38 Ensembl variant annotation) so a gene list filter always returns the same results.

To do this, we create a **GeneAnnotationRelease** which is loaded from a single RefSeq/Ensembl GTF for each Variant Annotation Version. You need to do this AFTER the normal annotations have been imported (eg the merged file that also contains the individual release)

To find the GTF used for your VEP release see [VEP Cache](https://m.ensembl.org/info/docs/tools/vep/script/vep_cache.html) or [Issue](https://github.com/Ensembl/ensembl-vep/issues/833). If you just have a GFF the release number can be found via ```zcat gff | head```

To get the single GTF into the right format, you need to run "cdot_json.py merge_historical" on a single file.

## VEP 100

These are the GTFs used in VEP v100

```
# RefSeq GRCh37
python3 ./hgvs/generate_transcript_data/pyreference_to_pyhgvs_json.py --pyreference-json GCF_000001405.25_GRCh37.p13_genomic.105.20190906.gff.gz.json.gz --output pyhgvs_transcripts_refseq_grch37_v105.20190906.json.gz

# RefSeq GRCh38
python3 ./hgvs/generate_transcript_data/pyreference_to_pyhgvs_json.py --pyreference-json GCF_000001405.39_GRCh38.p13_genomic.109.20190607.gff.gz.json.gz --output pyhgvs_transcripts_refseq_grch38_v109.20190607.json.gz

# Ensembl GRCh37 (VEP 100 uses latest GRCh37 release v87)
python3 ./hgvs/generate_transcript_data/pyreference_to_pyhgvs_json.py --pyreference-json Homo_sapiens.GRCh37.87.gff3.gz.json.gz --output pyhgvs_transcripts_ensembl_grch37_v87.json.gz
# Ensembl GRCh38 (VEP 100)
python3 ./hgvs/generate_transcript_data/pyreference_to_pyhgvs_json.py --pyreference-json Homo_sapiens.GRCh38.100.gff3.gz.json.gz --output pyhgvs_transcripts_ensembl_grch38_v100.json.gz
```


### See also

[SACGF fork of PyHGVS library](https://github.com/SACGF/hgvs) to handle alignment gaps (this is in VariantGrid requirements.txt)

[PyReference](https://bitbucket.org/sacgf/pyreference/) - Python lib to convert GFF3/GTF to JSON for easier processing.