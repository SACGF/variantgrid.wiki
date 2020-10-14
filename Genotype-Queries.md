### VCF sample data

Storing VCF sample data (zygosity/allele depth/phred etc) in a different row per sample would require a large amount of joins when performing multiple sample queries like Trio and Cohort analyses.

We use the technique from [Gemini](https://gemini.readthedocs.io/en/latest/content/database_schema.html#genotype-information) of packing all of the genotype information for multiple samples into a single row in the ```snpdb.CohortGenotype``` model, though use [Postgres arrays](https://www.postgresql.org/docs/13/arrays.html) instead of binary blobs, which allows us to perform all queries in SQL.

Zygosity is stored in a string which we can filter using Postgres regex extensions. We benchmarked storing zygosity as a bit field (2 bits to store ref/het/hom/unknown) but the gain was negligable. 

### Paritions

[[Data Partitioning]]
