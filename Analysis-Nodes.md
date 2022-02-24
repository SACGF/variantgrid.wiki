For a quick overview of how the node filters work, see [ASMR Poster](https://variantgrid.com/static/pdf/VariantGrid_Australian_Bioinformatics_Conference_poster.pdf)

### node Q objects

Nodes perform filtering by returning a [Django Q object](https://docs.djangoproject.com/en/4.0/topics/db/queries/#complex-lookups-with-q) - these represent SQL operations, and can be combined easily via AND and OR operations.

