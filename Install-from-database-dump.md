VG master, 2022-11-21 GRCh37/GRCh38 VEP version 108

[Download dump](https://variantgrid.com/download/vg-dump-2022-12-09.sql.gz)

Data has been installed, migrations run and annotation performed (on ClinVar variants), which reduces the amount of work needed to install

```
wget https://variantgrid.com/download/vg-dump-2022-11-21.sql.gz
zcat vg-dump-2022-11-21.sql.gz | psql -d snpdb
```


