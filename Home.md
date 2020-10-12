# VariantGrid

VariantGrid is a database and web application for storing, analysing and classifying variants.

Upload VCFs to:

* See all samples that share a variant
* Analyse and filter samples, including real time drag & drop interactive analyses
* Classify variants using customisable ACMG form
* Manage and curate data, including patient phenotypes

Research use is free, while commercial use requires a [licence](https://github.com/SACGF/variantgrid/blob/master/LICENCE.md), before code becomes fully free/open source in 4 years. This is our attempt to obtain sustainable funding to for future development. See [[Licence discussion]]

## Use cases

VariantGrid has been used for private servers:

* VariantGrid is in clinical/diagnostic use by [SA Pathology](https://www.sapathology.sa.gov.au), the South Australian public pathology service. 
* Research server used by labs at the [Centre for Cancer Biology](https://www.centreforcancerbiology.org.au)

The technology is also used on public data sharing sites:

* https://shariant.org.au - Australian Genomics variant classification sharing server
* https://runx1db.runx1-fpd.org - Rare blood disease data sharing

## Other resources

This wiki is for a technical audience looking to install/modify VariantGrid code. For users of the software, please see:

* [User guide at read the docs](https://variantgrid.readthedocs.io/en/latest/)
* [VariantGrid.com](https://variantgrid.com) main site, and research cloud server

# Table of Contents

* [Installation](#installation)
* [Technical Overview](#overview)
* [VCF and data](#vcf-data)
* [Annotation](#annotation)
* [Genes and Variants](#genes-and-variants)
* [Analysis](#analysis)
* [Classification](#classification)
* [Development](#development)

## Installation

* Contact us and we can setup and manage a cloud instance for you
* [Install from source](install_source)
* [Clone a VM](install_clone_vm) (AWS, VirtualBox, NECTAR, NCBI instances)

## Overview

VariantGrid is written in Python3 using Django and PostgreSQL. 

The project aims to sit between existing mapping & variant calling pipelines, Laboratory information management (LIMS) and patient record systems. That is, we are keen to integrate with them, but the border between these tools seems like a natural limit to our scope.

We make a number of technical tradeoffs:

* System designed for 10-100k samples, mostly exomes
* Multi-sample analysis is done on samples from same VCF (ie we do not store bams or gVCFs)
* Optimise for bioinformatician productivity vs raw performance

## VCF data



## Annotation

## Genes and variants

## Analysis

## Classification

https://shariant.readthedocs.io

## Development

