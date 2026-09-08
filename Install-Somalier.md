Somalier gives us sample relatedness (duplicate / swapped sample detection, trio checks) and an
ancestry prediction, from a fixed set of ~18k common sites. See
[brentp/somalier](https://github.com/brentp/somalier).

It is off by default - `settings.SOMALIER["enabled"] = False`.

### Install the binary

Grab the latest release binary, make it executable and put it where
`SOMALIER["annotation_base_dir"]` expects it (the default `annotation` config looks for a file
literally named `somalier` in that directory):

```
export SOMALIER_VERSION=0.2.19  # See the version note below before moving this
export SOMALIER_DIR=/opt/annotation/somalier  # = settings.SOMALIER["annotation_base_dir"]

mkdir -p ${SOMALIER_DIR}
cd ${SOMALIER_DIR}
wget https://github.com/brentp/somalier/releases/download/v${SOMALIER_VERSION}/somalier
chmod +x somalier
```

### A note on the version

Somalier reads a record against its own alphabetically sorted site alleles rather than the record's
`REF`/`ALT`, so a site whose ALT sorts first is read inside out
([brentp/somalier#163](https://github.com/brentp/somalier/issues/163)). VariantGrid compensates by
writing the `AD` pair in the site's allele order
(`snpdb/variants_to_vcf.py:_somalier_alleles_flipped`), verified against 0.2.12 and 0.3.4.

If that issue is fixed, the compensation becomes the bug: relatedness will invert and every pair will
look unrelated. You don't have to remember this. `python3 manage.py deployment_check` genotypes hom-ref
calls of both allele orders through the installed binary and fails with the setting to change:

```
20 hom-ref calls came back as 10 hom-ref / 10 hom-alt on GRCh38 - this somalier and
SOMALIER["compensate_allele_order"] (True) disagree ... Set SOMALIER["compensate_allele_order"] = False
in this deployment's settings and re-run 'somalier_existing_vcfs --clear' to rebuild the extracts
```

So upgrading somalier is a settings change plus a backfill, not a code change.

### Annotation data

Under the same `${SOMALIER_DIR}`:

```
# Sites VCFs - one per genome build, from the somalier releases page.
# Keep the file names exactly as settings.SOMALIER["annotation"]["sites"] has them - the sites VCF is
# looked up in the database by file name (see below), so a rename breaks the lookup.
wget -O sites.GRCh37.vcf.gz https://github.com/brentp/somalier/files/3412456/sites.GRCh37.vcf.gz
wget -O sites.hg38.nochr.vcf.gz https://github.com/brentp/somalier/files/3412454/sites.hg38.nochr.vcf.gz

# Ancestry: the 1000 Genomes .somalier files and their labels
wget https://raw.githubusercontent.com/brentp/somalier/master/scripts/ancestry-labels-1kg.tsv
wget https://zenodo.org/record/3479773/files/1kg.somalier.tar.gz
tar xvzf 1kg.somalier.tar.gz  # -> 1kg-somalier/
```

Use the `nochr` builds - the VCFs we export use contig names without a `chr` prefix.

### Import the sites VCFs

Somalier only reports on sites it knows, so we export a VCF restricted to them - which means the sites
themselves have to exist as VariantGrid variants. Upload each `sites.*.vcf.gz` through the normal VCF
upload, **leaving the file name unchanged**: `SomalierConfig.get_sites_vcf` finds the VCF by
`name` = the sites file's base name.

### Turn it on

In your `variantgrid/settings/env/<deployment>.py`:

```python
SOMALIER["enabled"] = True
SOMALIER["annotation_base_dir"] = "/opt/annotation/somalier"
# SOMALIER["admin_only"] = True        # hide the Ancestry/Relatedness tab from non-superusers
# SOMALIER["ancestry_enabled"] = False # ancestry re-reads all 2,504 1kg files per VCF (~35s) - see #1147
# SOMALIER["all_samples_relate_hour"] = None  # disable the nightly all-vs-all relate
```

`python3 manage.py deployment_check` verifies the binary runs and that each build's sites VCF has been
imported under the right name.

### Backfill

New VCFs run somalier as the last step of their import. For everything already in the database:

```
python3 manage.py somalier_existing_vcfs           # VCFs with no extract yet
python3 manage.py somalier_existing_vcfs --clear   # throw away all existing extracts and redo everything
```

`--clear` deletes the extracts (and their `.somalier` files), the ancestry runs, the relates and the
stored pairs, then rebuilds the lot and runs the all-vs-all relate. It is what the `#183` manual
migration asks for after the exported-depths change.

### Running it

* Per VCF (extract, ancestry, cohort relate) - the last step of the VCF import pipeline. Each stage
  records its own status, so a failure shows on the VCF and sample pages rather than failing the import.
* All-vs-all relate across every sample - celery beat, `SOMALIER["all_samples_relate_hour"]` (2am by
  default), on the `scheduling_single_worker` queue so two runs can never overlap. It skips when no VCF
  extract has changed since the last successful run.

### Disk

`SOMALIER["vcf_base_dir"]` (per-VCF `.somalier` files, private) and `SOMALIER["report_base_dir"]`
(the HTML reports, served by nginx out of `MEDIA_ROOT`). Ancestry reads all 2,504 1kg `.somalier` files
on every run, so keep the annotation directory on local disk - on network storage it dominates the
import time.
