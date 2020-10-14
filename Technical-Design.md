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
* [Database](#database)
* [Front End](#front-end)
* [Maintenance](#maintenance)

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

* [[Patients]]
* [[Patient Phenotypes]]

## Annotation

* [[VEP]] - Ensembl Variant Effect Predictor (used for variant annotation)
* [[Variant Annotation]]
* [[Annotation Versions]]

## Genes

* [[Genes and transcripts]]
* [[View Gene]]
* [[Genes and Transcripts]] - How to work across RefSeq/Ensembl, multiple genome builds etc
* [[HGVS and historical transcript versions]]

## Analysis

Users can make custom variant filters graphically by constructing a directed acyclic graph of [[Analysis Nodes]] which represent sources or filters of variants. 

These filters work entirely in SQL (abstracted via [Django Q objects](https://docs.djangoproject.com/en/3.1/ref/models/querysets/#django.db.models.Q)) and so can be combined easily using logical operators and work in real time (see [ASMR Poster](https://variantgrid.com/static/pdf/VariantGrid_Australian_Bioinformatics_Conference_poster.pdf))

* [[Columns]]
* [[Analysis Nodes]]
* [[Node Editors]]

## Classification

See https://shariant.readthedocs.io

* [[Classification Import]]

Future work:

* [Issue #75: Somatic classification](https://github.com/SACGF/variantgrid/issues/75)

## Sequencing Data

Sequencing and QC is handled in the "seqauto" app.

Future work:

[Issue #76: SeqAuto API](https://github.com/SACGF/variantgrid/issues/76) - Code was written for a diagnostic intranet, runs jobs to crawl disks to load QC files and import VCFs. Move this code into scripts which call APIs.

## Authentication

* [[Users]] - adding / managing etc
* [[Users, permissions and groups]] - Per object permissions (via Django Guardian)
* [[Keycloak Setup]]
* [[Keycloak Integration]]

## Configuration

* [[Settings]]
* [[URL / Menu configuration]]

## Database

* [[Data partitioning]]

## Front End

* [[HTML/Template Style guide]]
* [[Web CSS Style Guide]]
* [[Customising appearance]] - how to change the appearance across different deployments

## Maintenance

* [[Upgrading]] - how to upgrade a server
* [[Database backup and restore]]
* [[Developer Setup and Tips]]
* [[Troubleshooting]]
