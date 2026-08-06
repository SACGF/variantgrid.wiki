### Previously Required Steps

* [[Install]]
* [[Run VariantGrid]]

### Download VEP cache

Download your choice of [refseq or ensembl vep cache](https://asia.ensembl.org/info/docs/tools/vep/script/vep_cache.html#cache),
matching the VEP version in `settings.ANNOTATION_VEP_VERSION` and the consortium in
`settings.ANNOTATION[build]["annotation_consortium"]`.

Extract to `settings.ANNOTATION_VEP_CACHE_DIR` — by default `/data/annotation/VEP/vep_cache` (should
make a `homo_sapiens` or `homo_sapiens_refseq` dir)

### Download VEP annotation data

This is the reference genomes, liftover chains, and the extra data for the plugins/custom annotations.

```
python3 manage.py download_annotation_data
```

It works out what's missing from your settings (every `vep_config` entry for each enabled build, plus
the fastas and chains), and downloads it from variantgrid.com. Because the list comes from settings, it
always fetches the file versions your `columns_version` wants — you don't have to keep a download list
in sync by hand.

Useful options:

```
python3 manage.py download_annotation_data --dry-run       # list what's missing, download nothing
python3 manage.py download_annotation_data --force         # re-download even if present
python3 manage.py download_annotation_data --bash-script downloads.sh  # write the wgets out to run elsewhere
```

Verify with:

```
python3 manage.py vep_data_check
```

A `vep_config` entry of `None` means "not applicable for this build" and is skipped, so it isn't an
error. If you want a different release of a data file to the packaged one, see
[[VEP annotation data manual download]].

The shell scripts under `annotation/annotation_data/` (`vep_download_37_and_38.sh` and the per-build
scripts it calls) are a record of where the public data — conservation bigwigs, TOPMED, UK10K,
MaxEntScan, reference fastas — comes from originally. `download_annotation_data` is what you run to
install it.

### Reference genomes

Each build has **two** fastas, and they aren't interchangeable:

* `ANNOTATION[build]["reference_fasta"]` — an NCBI fasta whose sequences are named by contig accession
  (eg `GCF_000001405.25_GRCh37.p13_genomic.fna.gz`). This is what VEP and cdot use.
* `ANNOTATION[build]["liftover"]["fasta"]` — sequences named by chromosome (eg
  `Homo_sapiens.GRCh37.75.dna.primary_assembly.fa.gz`), to match the contig names in the liftover chain
  files. Only needed when `LIFTOVER_BCFTOOLS_ENABLED` — `bcftools +liftover` has no `--rename-chrs`
  equivalent, so using the accession-named fasta here would mean rewriting the chains instead.

`download_annotation_data` gets the `reference_fasta` for every enabled build, and the liftover fasta
and chains as well when `LIFTOVER_BCFTOOLS_ENABLED`. The public sources are NCBI
(`ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/all_assembly_versions/`) and
Ensembl (`ftp.ensembl.org/pub/`) — if you fetch them by hand they must be **bgzipped** (not gzipped)
and indexed with `samtools faidx`, as
[VEP requires](https://asia.ensembl.org/info/docs/tools/vep/script/vep_cache.html#fasta).

### Genes / Transcripts

Run the following to get the latest version of cdot transcripts. The command works out the latest cdot
data release itself, and skips the work if you already have it (`--force` to override):

```
python3 manage.py import_cdot_latest
```

You can restrict it with `--genome-build` / `--annotation-consortium`.

For consistent analyses you also want a **GeneAnnotationRelease** snapshot matching your VEP version —
see [[Gene and Transcript Version Data]].

### Annotation install steps

View the "annotation" page, this will be "/annotation" from the server path, eg for a local connection https://localhost:8000/annotation