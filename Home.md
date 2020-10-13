# VariantGrid

VariantGrid is a database and web application for storing, analysing and classifying variants.

Upload VCFs to:

* See all samples that share a variant
* Analyse and filter samples, including real time drag & drop interactive analyses
* Classify variants using customisable ACMG form
* Manage and curate data, including patient phenotypes

Research use is free, while commercial use requires a [licence](https://github.com/SACGF/variantgrid/blob/master/LICENCE.md), before code becomes fully free/open source in 4 years. This is our attempt to obtain sustainable funding to for future development. See [[Licence discussion]]

![VG screenshots](https://user-images.githubusercontent.com/763201/95926363-a0c6b580-0e03-11eb-9a5b-1d48e0e46722.png)

## Use cases

Private servers:

* Clinical/diagnostic use by [SA Pathology](https://www.sapathology.sa.gov.au), the South Australian public pathology service. 
* Research exomes by labs at the [Centre for Cancer Biology](https://www.centreforcancerbiology.org.au)

Public data sharing sites:

* https://shariant.org.au - Australian Genomics variant classification sharing server
* https://runx1db.runx1-fpd.org - Rare blood disease data sharing

## Other resources

This wiki is for a technical audience looking to install/modify VariantGrid code. For users of the software, please see:

* [User guide at read the docs](https://variantgrid.readthedocs.io/en/latest/)
* [VariantGrid.com](https://variantgrid.com) main site, and research cloud server

## Installation

* Contact us and we can setup and manage a cloud instance for you
* [[Install]] from source/scratch
* [Clone a VM](install_clone_vm) (AWS, VirtualBox, NECTAR, NCBI instances)

## System design

VariantGrid is written in Python3 using Django and PostgreSQL. See [[Technical Design]] for a full list of technical topics.

We make a number of technical trade-offs:

* System designed for 10-100k samples, mostly exomes
* Multi-sample analysis is done on samples from same VCF (ie we do not store bams or gVCFs)
* Optimise for bioinformatician productivity vs raw performance

![Technical design](https://user-images.githubusercontent.com/763201/95711116-a60fed00-0ca9-11eb-84d7-8a9a397d69a3.png)