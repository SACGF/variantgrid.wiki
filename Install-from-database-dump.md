A database dump with migrations, annotations and ClinVar is available so you don't have to install from scratch

(I will upload a new one with VEP 106 soon)

```
wget http://test.variantgrid.com/static/download/vg_clinvar_annotated_vep_100_db.sql.gz
zcat vg_clinvar_annotated_vep_100_db.sql.gz | psql -d snpdb
```


