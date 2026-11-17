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

Stock AnnotSV holds every SV / regulatory element intersection in memory before throwing most of it away, and
holds every split (per-gene) line until the output is written, even with `-annotationMode full`. A range with many
large SVs (hundreds over 10 Mb, as CNV callers produce) needs many GB and is killed for memory on every retry.
[SACGF/variantgrid#2841](https://github.com/SACGF/variantgrid/issues/2841) has the detail; they are reported upstream
as [lgmgeo/AnnotSV#358](https://github.com/lgmgeo/AnnotSV/issues/358) and
[lgmgeo/AnnotSV#359](https://github.com/lgmgeo/AnnotSV/issues/359).

It also never applies ACMG criteria 4O (loss) and 2C/2F (gain) from partially overlapping benign SVs, so a deletion or
duplication with the genes of a common benign CNV is classed 3 (VUS) rather than 1 (benign)
([lgmgeo/AnnotSV#360](https://github.com/lgmgeo/AnnotSV/issues/360)).

[davmlaw/AnnotSV](https://github.com/davmlaw/AnnotSV) is upstream plus a fix for each. The memory fixes give
byte-identical output (tested across GRCh37, GRCh38 and CHM13, 3.5.8 and 3.5.10); the ranking fix is a correctness fix that
changes the ACMG class of those SVs, so the fork reports its own version from `AnnotSV -version` (eg `3.5.8-vg4`), and
installing it is a new pipeline version whose promotion re-annotates every range. The `-vg<N>` suffix changes only
when the output does: a performance-only fork tag keeps it and needs no re-annotation. On 6,878 SVs with 1,674 over 10 Mb (GRCh38), peak
memory is 3.4 GB; stock AnnotSV passed 36 GB on the same VCF (CHM13) before it was killed. VariantGrid runs it with `-annotationMode full`, as it imports only the full
lines. Each tag is `v<upstream version>-vg<N>`:

| Upstream | Fork tag | `AnnotSV -version` |
|---|---|---|
| 3.5.8 | `v3.5.8-vg4` | 3.5.8-vg4 |
| 3.5.10 | `v3.5.10-vg4` | 3.5.10-vg4 |

We will go back to upstream AnnotSV once a release fixes both. `manage.py deployment_check` warns while the
installed AnnotSV is not the current fork.

AnnotSV runs on the `heavy_workers` celery queue (`ANNOTATION_ANNOTSV_WORKER_QUEUE`), so its `--concurrency` (2)
caps how many run at once. Run `celeryd_heavy_workers` on the machine that has AnnotSV installed
(`sudo systemctl enable --now celeryd_heavy_workers`): without it no AnnotSV run is dispatched, and
`deployment_check` warns.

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
git clone --branch v3.5.10-vg4 https://github.com/davmlaw/AnnotSV.git AnnotSV_src_v3.5.10-vg4  # see "Why our fork"
cd AnnotSV_src_v3.5.10-vg4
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

A deployment running stock AnnotSV, or an older fork tag, gets a manual step in the upgrade ("Install AnnotSV from
our fork (#2841)" or "Install the AnnotSV fork's vg4 tag ..."). Its note has the commands filled in for that server,
and `manage.py deployment_check` prints the same. **Only AnnotSV's code is replaced:** `make install` leaves the
annotations bundle (`share/AnnotSV/Annotations_Human`, Exomiser) alone, so nothing is downloaded again apart from
AnnotSV's small `variantconvert` helper.

Run it on the machine that runs AnnotSV, as the owner of the install. That is often not the VariantGrid user, so use
`sudo -u <owner>`. It backs up the code it replaces inside the install, clones the tag into a temporary directory and
installs from there (`make install` copies files and leaves no link to the clone):

```bash
/data/annotation/AnnotSV/bin/AnnotSV -version   # eg "AnnotSV 3.5.8" -> tag v3.5.8-vg4 (table above)
sudo -u <owner> bash -c 'set -e; cd /data/annotation/AnnotSV
  tar czf code_backup_before_v3.5.8-vg4.tgz $(ls -d bin etc Makefile share/bash share/doc share/python3 share/tcl* 2>/dev/null)
  src=$(mktemp -d); git clone --quiet --branch v3.5.8-vg4 https://github.com/davmlaw/AnnotSV.git $src
  make -C $src PREFIX=/data/annotation/AnnotSV install; rm -rf $src'
# roll back: sudo -u <owner> tar xzf /data/annotation/AnnotSV/code_backup_before_v3.5.8-vg4.tgz -C /data/annotation/AnnotSV
```

`make install` prints "variantconvert not installed" (pip refusing the system Python) and "Annotations need to be
installed". Both are harmless: VariantGrid reads AnnotSV's TSV, and the bundle is already there.

The fork's `-version` differs from what was installed, so AnnotSV runs are refused until you register and promote it
as for any upgrade (`create_new_annotation_pipeline_version --pipeline-type=A`, then promote on the annotation runs
page, [Upgrading AnnotSV](#upgrading-annotsv)). Promoting re-runs AnnotSV on every range, which re-scores every SV
with the fixed ranking. There is no restart (each run starts a new AnnotSV process). A version with no fork tag
(eg 3.5.9) installs the latest tag instead, the same way.

Check that `python3 manage.py deployment_check` no longer warns about the AnnotSV fork or its worker queue, mark the
manual step done, then register and promote the new pipeline version. The runs that failed for memory belong to the
old version; promoting creates fresh runs for every range. Their old scratch in `annotation_dump/annotsv_<run>`
(often several GB) goes when those runs are retried or deleted.

### See also

* [[Install VEP]] - the structural variant VEP run that AnnotSV runs depend on
* [[Install Annotation]] - the `/data/annotation` layout
* [[System Overview]]
