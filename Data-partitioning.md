Partitioning is a database scaling technique, that divides tables based on a constraint (Eg all of the genotype calls for a VCF go into a separate partition)

This makes queries much faster (the optimiser jumpst to the partition instead of checking every row in a billion row table) and delete (by dropping the whole partition in a single operation)

### Postgres implementation

Two partitioning approaches coexist in the codebase.

**1. Inheritance (`RelatedModelsPartitionModel`)** — the original approach, still used for the big
genotype/annotation tables. See
[PostgreSQL partitioning via inheritance](https://www.postgresql.org/docs/current/ddl-partitioning.html#DDL-PARTITIONING-IMPLEMENTATION-INHERITANCE).
This means we have to explicitly manage creating and inserting data into partitions
(`library/django_utils/django_partition.py` issues `CREATE TABLE ... INHERITS (...)`).

Declarative Partitioning manages data insertion according to constraints, but when we started it didn't
support foreign keys (which we need). Postgres 12 added FK support, so new code can use it.

**2. Declarative (`psqlextra`)** — via
[django-postgres-extra](https://django-postgres-extra.readthedocs.io/)'s `PostgresPartitionedModel` /
`PostgresPartitioningMethod`, with `psqlextra.backend` as the DB engine. Used in
`ontology/models/models_ontology.py` and `annotation/models/models.py`.

Prefer declarative partitioning for new models. The inheritance machinery below still applies to
anything using `RelatedModelsPartitionModel`.

### Data insertion

As we have to explicitly specify the partition name during data insertion, don't create data via create() or bulk_create() but instead write the data to a CSV and then insert it (explicitly using partition name) via psql command line tool.

### Django

The model that the partition is constrained by (not the model in the partition) should subclass ```RelatedModelsPartitionModel```

To get the performance benefits, the SQL query planner / optimiser must know the data is only in a partition (otherwise it looks in the whole table)

The cleanest way to do this is via Django's [FilteredRelation](https://docs.djangoproject.com/en/stable/ref/models/querysets/#filteredrelation-objects) which allows you to modify the ```JOIN ON``` with another constraint (ie the same one as the partition). When adding filters, you need to refer to the annotation instead of the normal relation to use this partition, otherwise it will add another join to the whole table.

Unfortunately, you can't use a FilteredRelation to span relations (join across multiple tables) and thus it can't be used eg for some analysis queries which join with anything other than Variant (eg ```EnsemblGeneAnnotation``` which joins via ```variantannotation__gene```)

In that case, implement ```RelatedModelsPartitionModel.sql_partition_transformer``` which does a find/replace on SQL generated on Django QuerySets to explicitly reference the partition instead of the table. Warning: You can only ever join to 1 partition per query - be very careful with joining querysets, eg MergeNode.