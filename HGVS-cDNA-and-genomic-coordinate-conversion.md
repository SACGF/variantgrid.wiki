Ensembl transcripts completely match the reference genome they are annotated against. Where the underlying reference sequence changed in the move from GRCh37 to GRCh38, they incremented the transcript version.

RefSeq transcripts exists independently of a genome build, that is, it's just a sequence.

These sequences "may be created in part or entirely from genomic accessions" (as well as transcripts) see [FAQ: Why not transcript?](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.why_is_a_transcript_refseq_rec) and [FAQ: What sequence?](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.what_sequence_is_used_to_defin)

This means their sequence won't always match a build, (or all builds/patch versions)

### Transcript genome coordinates

RefSeq and Ensembl regularly release gene annotation GFF/GTFs which contain transcript exon/CDS etc coordinates for a particular genome build. These are made by aligning cDNA sequences to the genome using a mapping tool like "spline".

Some variant databases / curation systems align transcripts to genome builds themselves, so there are HGVSs out there using transcripts that have never appeared in official GTF/GFF releases.

### RefSeq Alignment gaps

Because refseq has sequence differences, the alignment may have gaps. 

In RefSeq GFF/GTFs, there are "cDNA_match" records with "gap_count" attributes. We can also detect them by comparing the transcript sequence length (from Fasta or API) and the sum of exons lengths in build coordinates. Comparing lengths won't be able to find alignment gaps with an equal number of insertions and deletions.

## Transcript versions and genome builds

Transcript versions are build independent sequences - VariantGrid stores these sequences (from Fasta or API) and length in the TranscriptVersionSequenceInfo record (genome build independent)

A VariantGrid TranscriptVersion is from a RefSeq/Ensembl GFF/GTF and thus is tied to a genome build (there may be a copy per build). We should probably rename TranscriptVersionSequenceInfo to TranscriptVersion and make the current TranscriptVersion TranscriptVersionCoordinate

## HGVS conversion in VariantGrid

Conversion is behind the `HGVSConverter` interface in `genes/hgvs/`, and a converter is built by
`HGVSConverterFactory.factory()`. Which implementation you get is set by
`settings.HGVS_DEFAULT_METHOD`:

* **`biocommons_hgvs`** — the default (`genes/hgvs/biocommons_hgvs/`). Wraps
  [biocommons hgvs](https://github.com/biocommons/hgvs) via our `hgvs-shim` package, fed transcript
  data from [cdot](https://github.com/SACGF/cdot) rather than UTA.
* **`pyhgvs`** — the legacy implementation (`genes/hgvs/pyhgvs/`), using our
  [fork of Counsyl PyHGVS](https://github.com/SACGF/hgvs).
* **`combo`** — `ComboCheckerHGVSConverter` runs both and compares the results, logging (or raising on)
  disagreement. Used for validating the two against each other.

> **Direction of travel:** biocommons is now the default and PyHGVS is on the way out — we plan to
> remove PyHGVS and the `combo` checker and run biocommons only. Don't add new features to the PyHGVS
> converter; if you're touching HGVS conversion, put it behind the `HGVSConverter` interface so the
> removal stays cheap.

Using cdot for the transcript data is what made biocommons viable for us — it removes the original
blockers (no Ensembl support, missing transcripts, and needing a reachable UTA Postgres instance,
which intranet installs firewall off). See [[Transcript Versions and Python HGVS library discussion]]
for the history.

Relevant settings:

* `HGVS_DEFAULT_METHOD` — `"biocommons_hgvs"` (default), `"pyhgvs"` or `"combo"`
* `HGVS_MAX_REF_ALLELE_LENGTH` — set to 0 for "del" instead of "delC" etc
* `HGVS_VALIDATE_REFSEQ_TRANSCRIPT_LENGTH`
* `HGVS_MAX_SEQUENCE_LENGTH` / `HGVS_MAX_SEQUENCE_LENGTH_REPRESENTATIVE_TRANSCRIPT`
* `HGVS_RETRIEVE_TRANSCRIPT_SEQUENCE` — biocommons only, attempt to retrieve transcript sequence (slower)

### Historical transcript versions

For local (ie Python library) HGVS conversion, we need the genome coordinates, which means we can only locally convert transcript versions that have appeared in RefSeq/Ensembl GTF/GFFs (unless we align them ourselves). We use previous releases to obtain historical transcript versions — see [[Gene and Transcript Version Data]].

### Web services

* Mutalyzer
* ClinGen Allele Registry — also available as a converter type
  (`HGVSConverterType.CLINGEN_ALLELE_REGISTRY`), though only implemented far enough for the HGVS tester
  tool

### Other conversion programs

VEP can convert genome coordinates to HGVS correctly locally (though only with transcript/versions in the VEP annotation release)
VEP can only perform HGVS to coordinates calculations online (ie via API) and that appears to have the [gap issue](https://github.com/Ensembl/ensembl-vep/issues/1053).
