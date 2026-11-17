# Installing AnnotSV

[AnnotSV](https://github.com/lgmgeo/AnnotSV) annotates and ranks structural variants. In VariantGrid
it runs as its own annotation pipeline type (#720), separate from VEP: it re-annotates the SVs of each
range after the structural variant VEP run has written their `VariantAnnotation` rows. It is strictly
**opt-in** — a deployment that never imports SVs doesn't need it, and with
`ANNOTATION_ANNOTSV_ENABLED = False` (the default) the scheduler creates no AnnotSV runs at all.

### Which version to install

Unlike VEP, the AnnotSV version is not pinned in settings or baked into the install path. VariantGrid
reads the binary version live (`AnnotSV -version`) and registers it, together with the annotations
bundle version you declare in `settings.ANNOTATION_ANNOTSV_BUNDLE_VERSION`, as an
`AnnotationPipelineVersion`. Install it from **our fork** (below), at the tag for the latest upstream release
the fork carries. Version-driven things to know:

* **CHM13 / T2T** support arrived in AnnotSV 3.5 (Annotations_Human 3.5 bundle). On an older AnnotSV,
  drop the `CHM13` entry from `ANNOTATION_ANNOTSV_GENOME_BUILD` in your env settings file.
* The annotations bundle has no version stamp file, which is why you record the bundle release string
  you installed in `ANNOTATION_ANNOTSV_BUNDLE_VERSION` (eg `"3.5"` for `Annotations_Human_3.5.tar.gz`).
  It becomes `AnnotationPipelineVersion.data_version`, so rolling the bundle is registered and promoted
  the same way as rolling the binary — see [Upgrading AnnotSV](#upgrading-annotsv) below.

### Why our fork

Stock AnnotSV's regulatory elements step holds every SV / regulatory element intersection in memory before
throwing most of it away. A range with many large SVs (hundreds over 10 Mb, as CNV callers produce) needs many GB
and is killed for memory on every retry. [SACGF/variantgrid#2841](https://github.com/SACGF/variantgrid/issues/2841)
has the detail; it is reported upstream as [lgmgeo/AnnotSV#358](https://github.com/lgmgeo/AnnotSV/issues/358).

[davmlaw/AnnotSV](https://github.com/davmlaw/AnnotSV) is upstream plus a rewrite of that one step. Its output is
byte-identical to stock (tested across GRCh37, GRCh38 and CHM13, RefSeq and Ensembl), and on dense SV ranges peak
memory drops from about 7 GB to under 2 GB. Each tag is `v<upstream version>-vg<N>` and reports upstream's version
from `AnnotSV -version`:

| Upstream | Fork tag |
|---|---|
| 3.5.8 | `v3.5.8-vg1` |
| 3.5.10 | `v3.5.10-vg1` |

We will go back to upstream AnnotSV once a release fixes the step. `manage.py deployment_check` warns while the
installed AnnotSV is not the fork.

### Requirements

AnnotSV is a Tcl program that shells out to bedtools and bcftools:

```bash
sudo apt-get install -y tcl tcllib bedtools bcftools default-jre
```

* Tcl ≥ 8.5
* bedtools ≥ 2.25
* bcftools ≥ 1.15 — required, VariantGrid always feeds AnnotSV VCF input
* Java is only used by the optional Exomiser integration (the installer downloads its resources; the
  VariantGrid pipeline doesn't invoke it)

### AnnotSV

The packaged settings expect the install under `/data/annotation` (see [[Install Annotation]] for
creating that and giving it to the user you run VariantGrid as):

* `ANNOTATION_ANNOTSV_BIN = "/data/annotation/AnnotSV/bin/AnnotSV"`
* `ANNOTATION_ANNOTSV_ANNOTATIONS_DIR = "/data/annotation/AnnotSV/share/AnnotSV"`

`make install` lays files out under `PREFIX` exactly like that (`bin/AnnotSV`, `share/AnnotSV/...`),
so install with `PREFIX=/data/annotation/AnnotSV`:

```bash
su variantgrid  # or whatever user you run VG as
cd /data/annotation
git clone --branch v3.5.10-vg1 https://github.com/davmlaw/AnnotSV.git AnnotSV_src_v3.5.10-vg1  # see "Why our fork"
cd AnnotSV_src_v3.5.10-vg1
make PREFIX=/data/annotation/AnnotSV install
```

### Annotations bundle

```bash
make PREFIX=/data/annotation/AnnotSV install-human-annotation
```

This downloads `Annotations_Human_<version>.tar.gz` (a multi-gigabyte download that unpacks to
considerably more — make sure the disk has room) and extracts it into
`share/AnnotSV/Annotations_Human`, plus the Exomiser phenotype resources. The `-annotationsDir`
VariantGrid passes is the directory *containing* `Annotations_Human`, ie `share/AnnotSV` — not
`Annotations_Human` itself.

The bundle contains **both** RefSeq and Ensembl transcript annotations; there is no
consortium-specific download to choose (unlike the VEP cache). VariantGrid passes `-tx` matching
`settings.ANNOTATION[build]["annotation_consortium"]`, and the one bundle covers GRCh37, GRCh38 and
CHM13.

### Test the install

Run the bundled example, then check the version string VariantGrid will register:

```bash
cd /data/annotation/AnnotSV/share/doc/AnnotSV/Example
/data/annotation/AnnotSV/bin/AnnotSV -SVinputFile test.bed -outputFile ./test.annotated.tsv -svtBEDcol 4
/data/annotation/AnnotSV/bin/AnnotSV -version
```

If AnnotSV can't find its Tcl sources, `export ANNOTSV=/data/annotation/AnnotSV` — though a
`make install` into the PREFIX above normally makes the `bin/AnnotSV` wrapper self-locating.

### Enabling in VariantGrid

In your per-host settings file (`variantgrid/settings/env/<hostname>.py`):

```python
ANNOTATION_ANNOTSV_ENABLED = True
# Only if they differ from the defaults in annotation_settings.py:
# ANNOTATION_ANNOTSV_BIN / ANNOTATION_ANNOTSV_ANNOTATIONS_DIR / ANNOTATION_ANNOTSV_BUNDLE_VERSION
```

Then register the installed binary + bundle:

```bash
python3 manage.py create_new_annotation_pipeline_version --pipeline-type=A
```

The first version registered for a build is ACTIVE immediately — there is no earlier one for it to
supersede. From there the scheduler backfills: it creates an AnnotSV run for every existing range lock
on the active variant annotation version, each dependent on that lock's structural variant VEP run.
The count lane finishes the (majority) SV-free ranges on `db_workers` without ever dispatching them,
so the backfill only does real work where SVs exist.

Other settings worth knowing: `ANNOTATION_ANNOTSV_EXTRA_ARGS` (appended to the command line),
`ANNOTATION_ANNOTSV_TIMEOUT_SECONDS` (default 1 hour per run), and
`ANNOTATION_ANNOTSV_GENOME_BUILD` (maps VariantGrid build names to `-genomeBuild` values — a build
absent from the map is one this AnnotSV can't annotate, so the scheduler skips it).

### Upgrading AnnotSV

Install the new binary and/or bundle (over the top, or into a fresh PREFIX and point
`ANNOTATION_ANNOTSV_BIN` / `ANNOTATION_ANNOTSV_ANNOTATIONS_DIR` at it), update
`ANNOTATION_ANNOTSV_BUNDLE_VERSION` if the bundle changed, then run
`create_new_annotation_pipeline_version --pipeline-type=A` again. The new
`AnnotationPipelineVersion` is registered as NEW; promote it on the annotation runs page
(`/annotation/variant_annotation_runs`), which is what makes the scheduler re-annotate every range
with it. VEP's annotation version is untouched — rolling AnnotSV never triggers a VEP re-annotation.

While we carry the fork, a new upstream release means a new fork tag for it (see "Why our fork"); install that
tag rather than the upstream release.

### Switching an existing install to the fork

A deployment already running stock AnnotSV gets a manual step in the upgrade ("Install AnnotSV from our fork
(#2841)"), whose note has the commands filled in for that server. **Only AnnotSV's code is replaced:** `make install`
leaves the annotations bundle (`share/AnnotSV/Annotations_Human`, Exomiser) alone, so nothing is downloaded again
apart from AnnotSV's small `variantconvert` helper.

On the machine that runs AnnotSV (the annotation workers), as the owner of the install:

```bash
/data/annotation/AnnotSV/bin/AnnotSV -version   # eg "AnnotSV 3.5.8" -> tag v3.5.8-vg1 (table above)
git clone --branch v3.5.8-vg1 https://github.com/davmlaw/AnnotSV.git /data/annotation/AnnotSV_src_v3.5.8-vg1
cd /data/annotation/AnnotSV_src_v3.5.8-vg1
make PREFIX=/data/annotation/AnnotSV install
```

The clone gets its own directory, so it doesn't collide with an `AnnotSV_src` cloned from upstream.

* **Same version:** `-version` is unchanged, so there is no pipeline version to register and no restart (each run
  starts a new AnnotSV process).
* **A version with no fork tag** (eg 3.5.9): install the latest tag instead, then register and promote it as for any
  upgrade (`create_new_annotation_pipeline_version --pipeline-type=A`, [Upgrading AnnotSV](#upgrading-annotsv)).

Check that `python3 manage.py deployment_check` no longer warns about the AnnotSV fork, mark the manual step done,
then retry the AnnotSV runs that failed for memory (exit -9, no stderr) on the annotation runs page. A retry removes
everything earlier attempts left in that run's `annotation_dump/annotsv_<run>` directory, often several GB.

### See also

* [[Install VEP]] - the structural variant VEP run that AnnotSV runs depend on
* [[Install Annotation]] - the `/data/annotation` layout
* [[System Overview]]
