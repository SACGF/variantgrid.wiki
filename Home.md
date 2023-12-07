## Wiki

The wiki is for technical documentation. See also [user guide](https://variantgrid.readthedocs.io/en/latest/)

## Table of Contents

* [Scope](#scope)
* [System Overview](#system-overview)
* [Variants](#variants)
* [Patients](#patients)
* [Annotation](#annotation)
* [Genes](#genes)
* [Analysis](#analysis)
* [Classification](#classification)
* [ClinVar Export](#clinvar-export)
* [Sequencing Data](#sequencing-data)
* [Authentication](#authentication)
* [Database](#database)
* [Front End](#front-end)
* [Install](#install)
* [Configuration](#configuration)
* [Maintenance](#maintenance)
* [[Coding Style]]
* [[Testing]]

## Scope

VariantGrid aims to allow biologists and medical scientists to perform filtering, visualisation and curation of variant (ie VCF derived) data themselves via a graphical interface.

We aim to integrate with existing mapping & variant calling pipelines, LIMS and patient record systems in labs.

## System Overview

* Django
* Postgres
* Celery - for async worker jobs
* Redis - cache and distributed key/value store

We make a number of technical trade-offs:

* System designed for 10-100k samples, mostly exomes
* Multi-sample analysis is done on samples from same VCF (ie we do not store bams or gVCFs)
* Optimise for bioinformatician productivity vs raw performance

See also:

* [[System Overview]]

## Variants

Variants from different VCFs are linked to a single database record. VCF sample data (zygosity/allele depth etc) are stored in partitioned tables, and packed into a single row (to reduce joins on multi-sample queries)

* [[Variants and Alleles]] - database design
* [[Genotype Queries]]
* [[VCF import]]
* [[Liftover]] - converting between genome builds

## Patients

* [[Patients]]
* [[Patient Phenotypes]]

## Annotation

* [[VEP]] - Ensembl Variant Effect Predictor (used for variant annotation)
* [[Variant Annotation]]
* [[Annotation Column Versions]]

## Genes

* [[Genes and Transcripts]] - How to work across RefSeq/Ensembl, multiple genome builds etc
* [[Gene and Transcript version data]]

## Analysis

Users can make custom variant filters graphically by constructing a directed acyclic graph of [[Analysis Nodes]] which represent sources or filters of variants. 

These filters work entirely in SQL (abstracted via [Django Q objects](https://docs.djangoproject.com/en/3.1/ref/models/querysets/#django.db.models.Q)) and so can be combined easily using logical operators and work in real time.

* [[Analysis Grid Columns]]
* [[Analysis Nodes]]
* [[Node Editors]]

## Classification

See https://shariant.readthedocs.io

* [[Classification Import]]

Future work:

* [Issue #75: Somatic classification](https://github.com/SACGF/variantgrid/issues/75)

## ClinVar-Export

* [[ClinVar Export]]

## Sequencing Data

Sequencing and QC is handled in the "seqauto" app.

Future work:

[Issue #76: SeqAuto API](https://github.com/SACGF/variantgrid/issues/76) - Code was written for a diagnostic intranet, runs jobs to crawl disks to load QC files and import VCFs. Move this code into scripts which call APIs.

## Misc

* [[Lab Maps]]

## Authentication

* [[Users]] - adding / managing etc
* [[Users, permissions and groups]] - Per object permissions (via Django Guardian)
* [[LDAP Setup]] - Use Windows Active Directory logins on an intranet
* [[Keycloak Setup]]
* [[Keycloak Integration]]

## Database

* [[Data partitioning]]

## Front End

* [[HTML/Template Style guide]]
* [[Web CSS Style Guide]]
* [[Customising appearance]] - how to change the appearance across different deployments


## Install

* [[Install]] from source/scratch
* [[Clone a VM]] (AWS, VirtualBox, NECTAR, NCBI instances)

## Configuration

* [[Settings]]
* [[URL / Menu configuration]]

## Maintenance

* [[Upgrading]] - how to upgrade a server
* [[Database backup and restore]]
* [[Developer Setup and Tips]]
* [[Troubleshooting]]
