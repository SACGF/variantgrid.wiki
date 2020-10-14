


![Variant / Allele schema](https://user-images.githubusercontent.com/763201/95948846-f073a400-0e38-11eb-9dd3-7f09a05ff174.png)

A Locus represents a position on a Contig (see below)

Variants represent the different alts at a Locus.

Allele is a change independent of a genome build - ie GRCh37 and GRCh38 Variants for same change point to same Allele.

An Allele usually has a ClinGenAllele (ID and JSON response from [ClinGen Allele Registry](http://reg.clinicalgenome.org/redmine/projects/registry/genboree_registry/landing)), but sometimes that can fail, so we need ClinGenAllele to be optional.

See [[Liftover]] for details on how variants from different builds are created and linked to the Allele.

### GenomeBuild and Locus

A GenomeBuild (eg GRCh37) has multiple Contigs representing it's version of chromosome 1, 2, X etc). Some contigs are shared between multiple builds, eg HG19 is the same as GRCh37 except for MT and chrY. GRCh37 and GRCh38 share a MT contig.

There is only 1 Locus for a contig + reference base.

![Contig schema](https://user-images.githubusercontent.com/763201/95948848-f23d6780-0e38-11eb-8f57-0a45fdf19dd9.png)

### Variant

Usually 2+ per line in a VCF file (reference + >= 1 alts pointing to the same locus for the row). A reference variant has ```alt=None```

There is only Variant for a given Locus/alt per database (handled DB constraint and [VCF Import])

### See Also

* [[Liftover]]
