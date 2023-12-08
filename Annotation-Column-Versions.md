### Columns Version 1

### Columns Version 2

VG3 

### Columns Version 3

This added new fields: ```alphamissense_rankscore, gnomad_faf95, gnomad_faf99, gnomad_fafmax_faf95_max, gnomad_fafmax_faf99_max, gnomad_mid_af, gnomad_non_par, gnomad_xy_ac, gnomad_xy_af, gnomad_xy_an, gnomad_hemi_count, mavedb_score, mavedb_urn```

Upgrade steps:

* Pull / migrate
```./annotation/annotation_data/cdot_update.sh```

# Make a release to VEP 110

```
cd /tmp
wget https://github.com/SACGF/cdot/releases/download/data_v0.2.22/cdot-0.2.22.GCF_000001405.40_GRCh38.p14_genomic.110.gff.json.gz
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh38 --release refseq_110_grch38 --json-file /tmp/cdot-0.2.22.GCF_000001405.40_GRCh38.p14_genomic.110.gff.json.gz
```

New ontology

```
python3 manage.py ontology_import --hgnc_sync --mondo ${OD}/mondo.json --hpo ${OD}/hp.owl --biomart ${OD}/mart_export.txt --phenotype_to_genes ${OD}/phenotype_to_genes.txt --gencc ${OD}/gencc-submissions.csv
```

dbnsfp gene annotation



—---------
In settings files:

Change columns_version = 3
Edit the 
```
ANNOTATION[BUILD_GRCH37]["vep_config"].update({
```
