### Intro

We need as many transcript versions we can find to be able to resolve historical HGVS names that have old transcript versions.

We create this data and put it up on variantgrid.com for easier installation. To generate it from scratch see [[Generating Transcript Version Data]]

### Gene Annotation - install



### Gene Annotation Release - install

The gene symbol associated with a transcript can change over time. We need to be able to freeze this so that eg an analysis that filters to a gene list will return the same results, even if later the gene/transcript link changes.

So we need to create a *Gene Annotation Release* that contains the exact symbol/gene/transcript versions used in a VEP annotation version.

                        <li>Find the release and GTF for your VEP release (see <a href="https://m.ensembl.org/info/docs/tools/vep/script/vep_cache.html">VEP Cache</a>
                            or <a href="https://github.com/Ensembl/ensembl-vep/issues/833">Issue</a>)
                            If you just have a GFF the release number can be found via (zcat gff | head)
                        </li>
                        <li>Run import_gene_annotation with a "--release" parameter (ok to re-do a previous GFF you've already imported)
<code>{{ python_command }} manage.py import_gene_annotation  --json-file=(pyreference_file.json.gz) --release=XXX</code>
                        </li>
                        <li>
                            In Django Admin, open "variant_annotation_version" then set "gene_annotation_release" to what was uploaded in the previous step.
                        </li>



So - you will need to create a Gene Annotation Release for each VEP annotation version. You need to do this AFTER the normal annotations have been imported (eg the merged file that also contains the individual release)

To find the GTF used for your VEP release see [VEP Cache](https://m.ensembl.org/info/docs/tools/vep/script/vep_cache.html) or [Issue](https://github.com/Ensembl/ensembl-vep/issues/833). If you just have a GFF the release number can be found via ```zcat gff | head```

### See Also

[[Transcript Versions and Python HGVS library discussion]]