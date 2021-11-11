### Previously Required Steps

* [[Install]]
* [[Run VariantGrid]]

### Download VEP data

You need ~200Gb per genome build (ie 400Gb for both 37/38)

```
mkdir -p /data/annotation
# If on server - sudo chown variantgrid /data/annotation
cd /data/annotation
```


### Manually download data

These require registration

[COSMIC (somatic mutations)](https://cancer.sanger.ac.uk/cosmic/download)

This is behind a registration link so cannot be automated - VCFs for your build (and put in the ```${annotation}/annotation_data/<genome_build>``` directory)

[Mastermind](https://www.genomenon.com/cvr/ ) 

[SpliceAI](https://basespace.illumina.com/s/otSPW8hnhaZR)

### Annotation install steps

View the "annotation" page, this will be "/annotation" from the server path, eg for a local connection https://localhost:8000/annotation