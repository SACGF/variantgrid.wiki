**NOTE:** These are notes, and is not yet implemented.

### Overview

A [Locus Reference Genomic](http://www.lrg-sequence.org) (LRG) is a manually curated record that contains stable and thus, un-versioned reference sequences designed specifically for reporting sequence variants with clinical implications.

Any change LRGs do not have version numbers, the whole ID changes.

----------

LRG contains a stable “fixed” section and a regularly updated “updatable” section. The fixed section contains stable genomic DNA sequence for the region of interest, transcripts and proteins deemed essential for reporting variants, and an LRG-specific exon numbering system. The updatable section contains mapping information, annotation of all transcripts and overlapping genes in the regions, and other relevant information submitted by the community (e.g legacy exon numbering).

LRG loosely maps to a “gene” - ie can contain multiple transcripts. Thus 
t1, t2 - transcript 1, 2. P1,p2 => protein 1,2 etc

In HGVS, using c. LRGs need to include transcript ie: 'LRG_199**t1**:c.11T>G'

Example is here:  [web view](http://ftp.ebi.ac.uk/pub/databases/lrgex/LRG_377.xml) [raw XML](ftp://ftp.ebi.ac.uk/pub/databases/lrgex/LRG_377.xml)

-----------------

### Mapping / Conversion

These LRG annotation files contain mappings to other systems:

```
      <mapping coord_system="NM_001377273.1" other_name="NM_001377273.1" other_id="NM_001377273.1" other_start="1" other_end="8728" type="transcript">
        <mapping_span lrg_start="269" lrg_end="495" other_start="1" other_end="227" strand="1" />
        <mapping_span lrg_start="870" lrg_end="985" other_start="228" other_end="343" strand="1" />
        <mapping_span lrg_start="3618" lrg_end="3677" other_start="344" other_end="403" strand="1" />
        <mapping_span lrg_start="5001" lrg_end="5162" other_start="404" other_end="565" strand="1" />
        <mapping_span lrg_start="7772" lrg_end="7913" other_start="566" other_end="707" strand="1" />
        <mapping_span lrg_start="15632" lrg_end="15753" other_start="708" other_end="829" strand="1" />
        <mapping_span lrg_start="24592" lrg_end="24758" other_start="830" other_end="996" strand="1" />
        <mapping_span lrg_start="25785" lrg_end="26027" other_start="997" other_end="1239" strand="1" />
        <mapping_span lrg_start="28629" lrg_end="28823" other_start="1240" other_end="1434" strand="1" />
        <mapping_span lrg_start="30717" lrg_end="30869" other_start="1435" other_end="1587" strand="1" />
        <mapping_span lrg_start="31383" lrg_end="31538" other_start="1588" other_end="1743" strand="1">
          <diff type="mismatch" lrg_start="31514" lrg_end="31514" other_start="1719" other_end="1719" lrg_sequence="T" other_sequence="C" />
        </mapping_span>
```

I don't like the idea of having to do conversions across different exons and handling mismatches etc so perhaps it’s better to use a web service (eg NCBI liftover etc)

### Web services

VEP supports LRG input formats, though it only works online (ie needs to send over the internet and can't use local cache like we normally do)

NCBI ReMap (which we already use for liftover) has some info on [LRG](https://www.ncbi.nlm.nih.gov/refseq/rsg/lrg/)

I did a test run of LRGs from [HGVS page](https://varnomen.hgvs.org/bg-material/refseq/):

LRG_199t1:c.11T>G lifted over to NC_000023.10:g.33229419_33229419A>C
LRG_199t1:c.357+1G>A lifted over to NC_000023.10:g.32841412_32841412-1C>T

Notice they both have the same position doubled. This fails with our current HGVS parser. If I change it to just the 1 position (not sure if this is right??) eg NC_000023.10:g.33229419A>C this can resolve, but uses our reference base of C and thus is a ref variant