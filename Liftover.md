Liftover is the conversion of a variant from one genome build's coordinates to another.

Variants can be linked to an Allele (a change independent of genome build), variants representing the same change in different builds link to the same Allele. See [[Variants and Alleles]]

## Conversion tools

`snpdb.models.models_enums.AlleleConversionTool` lists every method, and
`snpdb/liftover.py` tries them in order of preference:

1. **Identical Contig/Version** (`SAME_CONTIG`) - no conversion needed. Some contigs are shared
   between builds (eg MT is the same in GRCh37 and GRCh38) so the existing Variant is simply linked to
   the Allele for the other build as well.
2. **ClinGen Allele Registry** (`CLINGEN_ALLELE_REGISTRY`) - if the Allele has a ClinGen Allele ID, ask
   it for the g.HGVS in the destination build, then resolve that to a coordinate.
3. **dbSNP API** (`DBSNP`) - off by default (`settings.LIFTOVER_DBSNP_ENABLED = False`) as dbSNP IDs
   are per-locus, not per-allele, so it converts poorly.
4. **BCFtools/liftover** (`BCFTOOLS_LIFTOVER`) - the local fallback, on by default
   (`settings.LIFTOVER_BCFTOOLS_ENABLED = True`). Takes the source build coordinate and runs it
   through a chain file.

`NCBI Remap` (`NCBI_REMAP`) and `Picard`/`CrossMap` remain in the enum so historical `AlleleLiftover`
records still describe how they were made. **NCBI Remap was retired by NCBI in November 2023** and is
no longer used.

Failures are recorded per (allele, build, tool) as `AlleleLiftover` rows, and
`AlleleLiftover.has_existing_failure()` stops us retrying a tool that has already failed for that
allele/build.

## ClinGen Allele Registry

The [ClinGen Allele Registry](http://reg.clinicalgenome.org/redmine/projects/registry/genboree_registry/landing) is a web API that provides unique identifiers (eg "CA113827") for variants, across genome builds.

We send the g.HGVS (as the c.HGVS only handles GRCh38) and if successful, the Allele stores the ClinGen Allele ID and API response (which contains coordinates for different genome builds).

Sometimes a variant can't be given an identifier, or coordinates are not available for our desired build.

## BCFtools/liftover

Install instructions: [[Install bcftools liftover]] — note we need the dev version of the plugin that
supports `--write-reject`, which `variantgrid/deployment_validation/tool_version_checks.py` verifies
on startup.

Chain files are configured per build pair in `settings.ANNOTATION[build]["liftover"]`, eg GRCh37 has
entries for both GRCh38 and T2T-CHM13v2.0.

Relevant settings (`variantgrid/settings/components/default_settings.py`):

* `LIFTOVER_BCFTOOLS_ENABLED` - default True
* `LIFTOVER_BCFTOOLS_PLUGIN_DIR` - default `/usr/share/bcftools/plugins`
* `LIFTOVER_BCFTOOLS_MAX_LENGTH` - skip variants longer than this (default 1000)
* `LIFTOVER_BCFTOOLS_SYMBOLIC` - symbolic variants currently produce a warning, so default False
* `LIFTOVER_BCFTOOLS_ALLOW_SWAP` - whether to accept records where bcftools swapped REF/ALT
* `LIFTOVER_TO_CHROMOSOMES_ONLY` - default True (False = also liftover to alts/patches)
* `LIFTOVER_CLASSIFICATIONS` - whether classification imports trigger liftover

Before running, `bcftools_pre_liftover_error_check()` rejects coordinates that would make bcftools fail
(eg positions outside the contig, which produce "Unable to fetch sequence").

## Liftover process

The VariantGrid liftover process is handled via a UploadPipeline of type LIFTOVER. Steps involve:

1. Create an Allele for a source variant
1. Write a VCF record with new coordinate + Allele ID (as VCF ID field)
1. Normalize and create this new variant if it doesn't exist
1. Link the new variant to the Allele ID (from VCF ID field)

The final job of `ClassificationImportProcessVariantsTask` is to call ```create_liftover_pipelines```
which creates a UploadPipeline of type ```LIFTOVER``` for each genome build other than its own (those
variants already exist and have linked Alleles from previous steps).

Step 2 depends on whether the tool produces destination-build coordinates directly —
`AlleleConversionTool.vcf_tuples_in_destination_build()` decides this:

**ClinGen / dbSNP** - we already have the destination build coordinate, so write the desired genome
build VCF record directly.

**BCFtools/liftover** - write a VCF in the *source* genome build, then run `bcftools +liftover` with
the chain file to produce the destination build VCF (leaving the ID column intact).

Steps 3 and 4 are performed by ```BulkAlleleLinkingVCFProcessor``` which does the standard
normalization/insert etc as other [[VCF import]], but also creates a ```VariantAllele``` linking to the
Allele (from VCF ID) for each Variant created.

## Bulk liftover

`liftover_alleles(allele_qs, user)` runs liftover over an arbitrary queryset of Alleles, and
`allele_can_attempt_liftover(allele, genome_build)` reports whether any tool is likely to work
(useful for pre-flight counts / admin display).
