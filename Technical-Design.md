## Table of Contents

* [Scope](#scope)
* [Variants](#variants)
* [Patients](#patients)
* [Annotation](#annotation)
* [Genes](#genes)
* [Analysis](#analysis)
* [Classification](#classification)
* [Sequencing Data](#sequencing-data)
* [Authentication](#authentication)
* [Configuration](#configuration)
* [Maintenance](#maintenance)
* [Database](#database)
* [Front End](#front-end)

## Scope

VariantGrid aims to allow biologists and medical scientists to perform filtering, visualisation and curation of variant (ie VCF derived) data themselves via a graphical interface.

We aim to integrate with existing mapping & variant calling pipelines, LIMS and patient record systems in labs and avoid re-implementing the wheel in those areas.

## Variants

Variants from different VCFs are decomposed and [normalised with VT](https://genome.sph.umich.edu/wiki/Vt#Normalization), then linked to a single database record (only 1 Variant per Locus/alt per database). 

VCF genotypes are stored in the ```snpdb.CohortGenotype``` model, with the table partitioned by VCF. We pack multiple samples together in the same row, similar to [Gemini](https://github.com/arq5x/gemini), to avoid joins when performing multi-sample queries. We extend their technique to use [Postgres arrays](https://www.postgresql.org/docs/13/arrays.html), which allows us to perform all queries in SQL and eliminate the post processing step.

* [[Variants and Alleles]] - database design, how we liftover between builds
* [[VCF import]]
* [[Liftover]]

## Patients

## Annotation

* [[VEP]]
* [[Annotation Versions]]

## Genes

* [[Genes and transcripts]]
* [[View Gene]]
* [[Genes and Transcripts]] - How to work across RefSeq/Ensembl, multiple genome builds etc
* [[HGVS and historical transcript versions]]

## Analysis

* [[Columns]]

## Classification

See https://shariant.readthedocs.io

* [[Classification Import]]

## Sequencing Data


## Authentication

* [[Users]] - adding / managing etc
* [[Keycloak Integration]]
* [[Keycloak Setup]]


## Configuration

* [[Settings]]
* [[URL / Menu configuration]]

## Maintenance

* [[Upgrading]] - how to upgrade a server
* [[Troubleshooting]]

## Database

* [[Database backup and restore]]

## Front End

* [[Web CSS Style Guide]]
* [[Customising appearance]] - how to change the appearance across different deployments


