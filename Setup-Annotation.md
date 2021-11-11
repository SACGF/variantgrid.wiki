### Previously Required Steps

* [[Install]]
* [[Run VariantGrid]]

### Download VEP data

```
mkdir -p /data/annotation
# If on server - sudo chown variantgrid /data/annotation
cd /data/annotation
```


### Optional data

This is behind a registration link - Download COSMIC VCFs (and put in the ```${annotation}/annotation_data/<genome_build>``` directory)

https://cancer.sanger.ac.uk/cosmic/download


### Annotation install steps

View the "annotation" page, this will be "/annotation" from the server path, eg for a local connection https://localhost:8000/annotation