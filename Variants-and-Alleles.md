### GenomeBuild and Locus

A GenomeBuild (eg GRCh37) has Contigs representing it's version of chromosome 1, 2, X etc). Some contigs are shared between multiple builds, eg HG19 is the same as GRCh37 except for MT and chrY. GRCh37 and GRCh38 share a MT contig.

Supported builds are **GRCh37**, **GRCh38** and **T2T-CHM13v2.0** (each enabled per deployment via
`settings.ANNOTATION[build]["enabled"]`). Shared contigs matter for [[Liftover]] — the
`SAME_CONTIG` conversion tool reuses an existing Variant rather than converting.

![Contig schema](https://user-images.githubusercontent.com/763201/95948848-f23d6780-0e38-11eb-8f57-0a45fdf19dd9.png)

### Variant 

Each Locus (contig/position/ref) and Variant (locus/alt) is unique in the database, so we can link records from different VCFs together.

![Variant / Allele schema](https://user-images.githubusercontent.com/763201/95948846-f073a400-0e38-11eb-9dd3-7f09a05ff174.png)

### Sequence

Postgres has a 1-2k size limit on fields used for constraints (ie less than a big indel) so base sequences (Locus.ref and Variant.alt) use foreign keys to the Sequence table which has a constraint on it's md5sum. We can also cache the length here.

A reference variant has an alt sequence of "=" (Variant.REFERENCE_ALT) as a sentinel is faster than checking ref/alt equality across tables, and you can't put a unique constraint on NULL

### Liftover

Allele is a change independent of a genome build - ie GRCh37 and GRCh38 Variants for same change point to same Allele.

An Allele usually has a ClinGenAllele (ID and JSON response from [ClinGen Allele Registry](http://reg.clinicalgenome.org/redmine/projects/registry/genboree_registry/landing)), but sometimes that can fail, so we need ClinGenAllele to be optional.

See [[Liftover]] for details on how variants from different builds are created and linked to the Allele.
