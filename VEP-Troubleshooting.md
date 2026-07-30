## Checking your install

The quickest check that VEP itself is installed and reachable:

```bash
python3 manage.py vep_version --genome-build=GRCh37
```

Then check every configured annotation data file is actually on disk:

```bash
python3 manage.py vep_data_check
```

## Running the real pipeline by hand

Don't hand-write a VEP command line — VariantGrid builds it from your settings
(`annotation.vep_annotation.get_vep_command`) plus the column definitions in
`annotation/vep_columns.py`, so a copy/pasted command drifts out of date immediately and won't match
what the importer expects.

Instead run the configured pipeline over the checked-in test VCFs:

```bash
python3 manage.py vep_run --test --genome-build=GRCh37
python3 manage.py vep_run --test --genome-build=GRCh38

# Structural variant pipeline
python3 manage.py vep_run --test --sv --genome-build=GRCh38
```

Input comes from `annotation/tests/test_data/test_<build>.vcf`, and output is written back to the same
directory as `test_columns_version${N}_<build>.vep_annotated.vcf`. **Note this overwrites the unit test
input files** — that's how you regenerate them after adding a column, but check `git diff` before
committing.

To see the exact command line without running it:

```bash
python3 manage.py shell
```
```python
from annotation.models import VariantAnnotationPipelineType
from annotation.vep_annotation import get_vep_command
from snpdb.models import GenomeBuild

genome_build = GenomeBuild.get_name_or_alias("GRCh37")
cmd = get_vep_command("in.vcf", "out.vcf", genome_build,
                      genome_build.annotation_consortium,
                      VariantAnnotationPipelineType.STANDARD)
print(" ".join(cmd))
```

That's the command to paste into a shell when you want to bisect a VEP/plugin problem outside Django.

## Common problems

### Missing / mismatched annotation data

`vep_data_check` reports files configured in `settings.ANNOTATION[build]["vep_config"]` that aren't
present. A `vep_config` key set to `None` means "this build doesn't have this plugin" and is skipped
deliberately — columns needing it are dropped by `has_data_files()`, so a `None` isn't an error.

Where a checksum manifest exists for your columns version, verify contents too — see
[[Annotation Column Versions]].

### `Bio::HTS::Tabix` errors

This can be due to conflicting libraries. Uninstall

```
cpanm --uninstall Bio::Perl
cpanm --uninstall Bio::HTS
```

as well as/alternatively ensembl-vep will install its own htslib — make sure that one is installed.

After running the VEP installer:

```
cd ${VEP_VERSION_BASE_DIR}/ensembl-vep/htslib
sudo make install

# now re-run the installer
perl INSTALL.pl --AUTO ap --PLUGINS all --CACHEDIR ${VEP_CACHE} --PLUGINSDIR ${PLUGINS_DIR}
```

### Wrong VEP version picked up

VEP paths are versioned — `ANNOTATION_VEP_VERSION` drives `ANNOTATION_VEP_VERSION_DIR`,
`ANNOTATION_VEP_CODE_DIR` and `ANNOTATION_VEP_PLUGINS_DIR`. If you pin `columns_version` back you must
pin `ANNOTATION_VEP_VERSION` too, or you'll run a mismatched VEP against older data. See
[[Annotation Column Versions]].

If you use Perlbrew, remember `settings.ANNOTATION_VEP_PERLBREW_RUNNER_SCRIPT` must point at your
runner script (default is `None`) or VEP will run under system Perl.

### Annotated VCF rejected on import

When importing an annotated VCF, the `##VEP=` header is checked against the VEP invocation this
deployment would have run. This is deliberate — it's what makes [[External Annotation]] safe. A mismatch
means the VCF was produced with different VEP version/plugins/paths than the target expects.

## See also

* [[Install VEP]]
* [[VEP]]
* [[Annotation Column Versions]]
* [[External Annotation]]
