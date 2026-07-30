### Rare / Common variants

Most rare disease analyses typically filter to low population frequency (SA Path filters below 1% in population nodes 86% of the time). 

In an individual - most variants are common, ie a gnomAD AF < 5% filter will remove close to 90% of a typical sample.

But out of all variants - there are only so many common variants, but lots of different rare ones. For instance only 1.3% of gnomAD variants have AF>5%

### VariantGrid database schema + population

VariantGrid saves space by only annotating each variant once (per annotation version). The annotation table is very big, over 100 columns wide with possibly 10s of millions of variants.

So, to perform a population filter on a VCF, you must join all of those variants to the large annotation table to then discard 90% of them. I  tried separating the population frequency into a smaller table, but this made not difference.

We can get a 30% performance improvement in a typical analysis by splitting VCF variants into 2 partitions, a "common" one, ie >5% gnomAD frequency and everything else. We join to both partitions when we want all variants, or just the "uncommon" one when a population frequency of <= 5% is applied.

### Important common variants

There are a small number of common variants for recessive disorders like Cystic Fibrosis, Sickle cell etc that we want to be aware of. We can flag these by classifying them as (Likely) Pathogenic, and the population node has an option to always allow through these variants.

These are extremely rare, ie only a handful in >20k classifications on our systems

### (Likely) Pathogenic Classified variants are uncommon

We can handle these rare cases by shifting variants classified as pathogenic out of "common" into the "uncommon" partition.

This is easily done as you perform the import, but is slightly difficult when you classify a variant afterwards. In that case, you have to move the genotype info for that variant from the "common" partition to the "uncommon" one for each VCF that contains it.

We don't have to worry about moving a variant from "uncommon" back to common if the classification is withdrawn, as the population filters are still applied, and the overhead will be tiny.

### Implementation

The threshold and data files are configured per build in `settings.VCF_IMPORT_COMMON_FILTERS`
(`gnomad_af_min` is 0.05 for GRCh37, GRCh38 and T2T-CHM13v2.0), and the gnomAD AF is attached during
import as the `VCF_IMPORT_COMMON_FILTER_INFO` INFO field.

`snpdb.CohortGenotypeCommonFilterVersion` records the filter actually used to build a partition:

* `gnomad_version` and `additional_gnomad_versions` — this is **provenance of the data on disk**, fixed
  when the partition was built, not config. A variant only lives in the "common" partition if it is
  AF > `gnomad_af_min` in **all** of those versions (ie the intersection), so a common partition stays
  valid across a gnomAD upgrade.
* `gnomad_af_min` — the threshold used
* `clinical_significance_max` — the classification level that pulls a variant back out of "common"

Utilities are in `snpdb/common_variants.py`. See also [[Data partitioning]] and [[Genotype Queries]].