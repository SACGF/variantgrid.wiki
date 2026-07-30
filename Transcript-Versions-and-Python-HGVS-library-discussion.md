### Background

Both Ensembl and RefSeq transcripts are versioned - this is the dot after the transcript ID, eg "NM_000124.2"

An example is the transcript NM_000124 (ERCC6) changed from NM_000124.2 in GRCh37.p9 to NM_000124.3 in GRCh37.p10.

Using versions is critical for resolving HGVS back to variant coordinates, as the exon boundaries may have changed with versions. 

### Transcript version coordinates

Transcript versions are a sequence (and annotations marking coding start/end) - and they are aligned to reference genomes (eg using Splign) to produce exons coordinates for that build (in GTF/GFF)

Not all transcript versions have been officially released by RefSeq/Ensembl for all genome builds

### Alignment gaps

Ensembl transcripts always match the reference sequence, but some RefSeq transcript sequences differ from the reference genome, so the alignment can have gaps.

We can adjust for these gaps if we have "cDNA_match" alignment information, but cannot currently handle partial alignments.

## Python HGVS library comparison

### BioCommons HGVS

https://github.com/biocommons/hgvs/

Traditionally makes use of [Universal Transcript Archive](https://github.com/biocommons/uta/) - a collection of transcript versions aligned to different genomes.

Pros:

* Handles alignment gaps
* UTA does its own alignments, meaning there are many transcript versions aligned to genome builds not in the "official" releases

Cons (as of the original evaluation, all UTA-related):

* Doesn't support Ensembl (very old data pre-versions), [See issue](https://github.com/biocommons/uta/issues/233)
* UTA is missing many transcripts including the latest ones
* Local install didn't work on my machine [Issue](https://github.com/biocommons/hgvs/issues/537) and hosted database uses Postgres so is firewalled in many of our intranet installations
* UTA is complicated and thus it seems difficult to generate the annotation data ourselves

### Counsyl PyHGVS

https://github.com/counsyl/hgvs/

Pros:

* Simpler - annotations use simple dictionary structure so we can easily generate from latest GTFs

Cons:

* Doesn't support alignment gaps
* Doesn't support a few HGVS features (n./m.)

### Original decision

Critically, we needed Ensembl transcripts, so we started with PyHGVS.

We fixed a number of bugs, added features and generated as many transcripts as we could.

### cdot changed the answer

We then created a way to distribute transcripts as gzipped JSON, with loader programs for both
libraries - see the https://github.com/SACGF/cdot/ project.

Every "con" above for biocommons was really a con of **UTA**, not of the library. Feeding biocommons
from cdot instead removes all of them at once: we get Ensembl transcripts, the latest transcripts, and
no dependency on a reachable Postgres UTA instance — while keeping biocommons' alignment-gap handling
and fuller HGVS support, which is exactly where PyHGVS is weakest.

### Current state

`settings.HGVS_DEFAULT_METHOD = "biocommons_hgvs"` — biocommons (via our `hgvs-shim` package, fed by
cdot) is the default converter. PyHGVS is still present as the `pyhgvs` converter, and a `combo`
converter runs both and compares results.

**PyHGVS is being retired.** The plan is to remove the PyHGVS converter and the `combo` checker and run
biocommons only, so treat the PyHGVS path as legacy — see
[[HGVS cDNA and genomic coordinate conversion]] for the interface new work should go through.
