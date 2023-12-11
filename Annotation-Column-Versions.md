# Background

We need to change how annotation works, to be able to upgrade it on different systems.

This is driven by:

```
settings.ANNOTATION["GRCh37"][""columns_version"] = 3
```

This affects how the VEP command line is built via ```ColumnVEPField.min_vep_columns_version``` and ```ColumnVEPField.max_vep_columns_version```(and a few if statements)

### Columns Version 1

This is for legacy versions before columns_version 2, ie what VG3 is using

### Columns Version 2

May 2022, for new pathogenicity prediction tools.

# Columns Version 3

December 2023

[[Install VEP]] version 110

In plugins dir, 

```
# Replace with bugfixed version
rm MaveDB.pm
wget https://raw.githubusercontent.com/Ensembl/VEP_plugins/main/MaveDB.pm
```

This added new fields: ```alphamissense_rankscore, gnomad_faf95, gnomad_faf99, gnomad_fafmax_faf95_max, gnomad_fafmax_faf99_max, gnomad_mid_af, gnomad_non_par, gnomad_xy_ac, gnomad_xy_af, gnomad_xy_an, gnomad_hemi_count, mavedb_score, mavedb_urn```

### Data


```
# GRCh37
e7c4555d21b4971ae767e84edd5b3be8  GRCh37/Cosmic_GenomeScreensMutant_v99_GRCh37.vcf.gz
f41bbe6f200564c53f0cdc1f11320224  GRCh37/Cosmic_GenomeScreensMutant_v99_GRCh37.vcf.gz.tbi
21c3481086f8cacd8907a29f6940a3cc  GRCh37/dbNSFP4.5a.grch37.stripped.gz
d0f95d5d536d3e9ec32510ca72492f5f  GRCh37/dbNSFP4.5a.grch37.stripped.gz.tbi
c821664bf84e3ff8933e930cc112c84a  GRCh37/gnomad2.1.1_GRCh37_combined_af.vcf.bgz
5f48d932c627424a7435521e0e02debf  GRCh37/gnomad2.1.1_GRCh37_combined_af.vcf.bgz.tbi
c6aca5ad95b4995c3a453ec938b4a1c1  GRCh37/gnomad_v2.1_sv.sites.grch37.converted.vcf.gz
568d43406d0d8d6135f7f0ab1768766e  GRCh37/gnomad_v2.1_sv.sites.grch37.converted.vcf.gz.tbi
cb3a8892e29774e470eef114fa633554  GRCh37/mastermind_cited_variants_reference-2023.10.02-grch37.vcf.gz
39205251dedbf9b320a9b6baedfee787  GRCh37/mastermind_cited_variants_reference-2023.10.02-grch37.vcf.gz.tbi
# GRCh38
5ef133c77046ac1c997c452a94f0ec4c  GRCh38/Cosmic_GenomeScreensMutant_v99_GRCh38.vcf.gz
4b22a65eda9df55d372608a5cc3f3dc2  GRCh38/Cosmic_GenomeScreensMutant_v99_GRCh38.vcf.gz.tbi
ef438f139f872ab00fa9cb171441cb6a  GRCh38/dbNSFP4.5a.grch38.stripped.gz
bfdfd76bde3b6406b550343403a32e2f  GRCh38/gnomad4.0_GRCh38_combined_af.vcf.bgz
1c898d79d887b348e46a6a19a321af86  GRCh38/gnomad4.0_GRCh38_combined_af.vcf.bgz.tbi
2d9d8bbeea25aa6e09f265bc001048db  GRCh38/gnomad.v4.0.sv.merged.vcf.gz
969db4f6f3a4e4fea52ef537536514a0  GRCh38/gnomad.v4.0.sv.merged.vcf.gz.tbi
b87a08289db89f68ed71b169a3f19666  GRCh38/mastermind_cited_variants_reference-2023.10.02-grch38.vcf.gz
d038091241be86ca1404eacfba0c434b  GRCh38/mastermind_cited_variants_reference-2023.10.02-grch38.vcf.gz.tbi
```


Upgrade steps:

* Pull / migrate
```./annotation/annotation_data/cdot_update.sh```

# Gene Annotation Release to match VEP 110

### RefSeq

```
cd /tmp
wget https://github.com/SACGF/cdot/releases/download/data_v0.2.22/cdot-0.2.22.GCF_000001405.40_GRCh38.p14_genomic.110.gff.json.gz
python3 manage.py import_gene_annotation --annotation-consortium=RefSeq --genome-build=GRCh38 --release refseq_110_grch38 --json-file /tmp/cdot-0.2.22.GCF_000001405.40_GRCh38.p14_genomic.110.gff.json.gz
```

### Ensembl

```

python3 manage.py import_gene_annotation --annotation-consortium=Ensembl --genome-build=GRCh38 --release ensembl_110_grch38 --json-file /tmp/cdot-0.2.22.ensembl.Homo_sapiens.GRCh38.110.gff3.json.gz
```

New ontology

```
python3 manage.py ontology_import --hgnc_sync --mondo ${OD}/mondo.json --hpo ${OD}/hp.owl --biomart ${OD}/mart_export.txt --phenotype_to_genes ${OD}/phenotype_to_genes.txt --gencc ${OD}/gencc-submissions.csv
```

Gene Annotation

```
python3 manage.py import_dbnsfp_gene_annotation --dbnsfp-version=4.5 /data/annotation/incoming/dbNSFP4.5_gene.complete.gz
```

In Admin, create a new gene annotation version using latest stuff for 37/38 (remember to match gene annotation release)

Then in admin go and double check the latest annotation version - it should have been auto linked with gene annotation version

—---------
In settings files:

Change columns_version = 3
Edit the 
```
ANNOTATION[BUILD_GRCH37]["vep_config"].update({
```

Kick off new annotation, via django management shell:

```
from annotation.tasks.annotation_scheduler_task import annotation_scheduler
annotation_scheduler()
```
