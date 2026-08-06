Normally you don't need this page — `python3 manage.py download_annotation_data` fetches the file
versions your settings ask for from variantgrid.com (see [[Install Annotation]]).

You need to download by hand when you want a **different release** to the one in the packaged settings.
These sources require registration, so there's no direct link to script:

[COSMIC (somatic mutations)](https://cancer.sanger.ac.uk/cosmic/download)

[Mastermind](https://www.genomenon.com/cvr/)

[SpliceAI](https://basespace.illumina.com/s/otSPW8hnhaZR)

Download the VCFs for your build, then either name the file to match your settings, or point the
settings at what you have — the entries are in
`settings.ANNOTATION[build]["vep_config"]` in `variantgrid/settings/components/annotation_settings.py`,
relative to `ANNOTATION_VEP_BASE_DIR`, eg:

```
"cosmic": "annotation_data/GRCh37/Cosmic_GenomeScreensMutant_v99_GRCh37.vcf.gz",
```

so that file goes in `${ANNOTATION_VEP_BASE_DIR}/annotation_data/GRCh37/`. Override the entry in your
env settings file if you're using a different release. Each VCF needs a tabix index (`.tbi`) alongside
it.

```
python3 manage.py vep_data_check
```

prints the full path of anything it can't find, which is the quickest way to see exactly what name and
location is expected.
