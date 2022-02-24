For a quick overview of how the node filters work, see [ASMR Poster](https://variantgrid.com/static/pdf/VariantGrid_Australian_Bioinformatics_Conference_poster.pdf)

### node Q objects

Nodes perform filtering by returning a [Django Q object](https://docs.djangoproject.com/en/4.0/topics/db/queries/#complex-lookups-with-q) - these represent SQL operations, and can be combined easily via AND and OR operations.

Chains of filters to a reverse foreign key relationship causes [multiple joins](https://docs.djangoproject.com/en/2/topics/db/queries/#spanning-multi-valued-relationships), so use Q objects which are combined at the end

```
qs = qs.filter(table_1__val=1)
qs = qs.filter(table_2__val=2)
```

is not necessarily equal to:

```
qs.filter(table_1__val=1, table_2__val=2)
```
 

