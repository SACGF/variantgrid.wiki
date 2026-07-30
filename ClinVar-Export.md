ClinVar export operations are triggered manually (via management command or admin action), and the
state of the data is cached on the export records.

Models are in `classification/models/clinvar_export_models.py`; the logic that decides what to export
is in `classification/models/clinvar_export_prepare.py`.

## ClinVar Settings
Settings per VariantGrid environment.
* mode - 'test' or 'prod' (test will send data to ClinVar in test mode, where ClinVar will just validate it's well formatted but not do anything with the data).
* api_key - not actually used as we use lab's clinvar api keys
* org_id - records submitted will be "behalfOrgID" this org-id. Despite the name the behalf of org is just given "additional submitter" status, and the classification is assigned to the submitting lab.

## ClinVar Key
One or more labs can be assigned a ClinVar Key - this will represent an org within ClinVar.
* api_key - required, the API key we'll submit records using.
* org_id - not actually used but nice to have, the org-id in ClinVar of the submitting lab.

## ClinVar Allele
Glue to tie an allele and a ClinVar key together, can effectively be ignored.

## ClinVarExport
A combination of an allele, ClinVar key, allele origin bucket and condition.

* `clinvar_allele` - FK to the ClinVarAllele (ie the allele + ClinVar key pair)
* `allele_origin_bucket` - `AlleleOriginBucket` (Germline / Somatic / Unknown). Germline and somatic
  classifications for the same allele+key+condition are exported as **separate** records, so this is
  part of the record's identity.
* `condition` - the resolved condition for this export, stored as JSON.

  The condition acts as an *umbrella*: the first classification found for an allele/key sets it, and
  later classifications with a more precise condition falling under that umbrella join the same
  ClinVarExport rather than creating a new one. e.g. if the first classification has
  `MONDO:0019171 familial long QT syndrome`, that becomes the umbrella, and a later
  `MONDO:0013367 long QT syndrome 2` (for the same key/allele) falls under it. The umbrella is
  calculated in MONDO wherever possible, so `OMIM:613688 LONG QT SYNDROME 2; LQT` resolves to
  `long QT syndrome 2`. See `clinvar_export_prepare.py` for the matching logic.
* `classification_based_on` - FK to the published `ClassificationModification` that informs this
  export's data. If there are several classifications for the same key/allele, the most recent,
  non-withdrawn record is picked. It changes if the classification is updated, or if a new
  classification arrives with a more recent curation date — so if a lab re-classifies the same variant
  as a new classification, that is sent to ClinVar as an *update* of the old record, not a new one.
* `scv` - the ClinVar identifier for this record. Assigned automatically upon submission to ClinVar, but
  can also be assigned pre-emptively if the allele/condition combination had previously been submitted
  to ClinVar manually or through some other means.
* `last_evaluated` - when the export was last re-evaluated against its classification/flags.
* `submission_grouping_validated` / `submission_body_validated` - the cached validated JSON.
* `status` - `ClinVarExportStatus`, describing this record versus what ClinVar has:

  * **New Submission** - not yet in a (not rejected) ClinVarExportBatch
  * **Changes Pending** - the JSON produced by this ClinVarExport has changed since it was last put into
    a (not rejected) ClinVarExportBatch
  * **Up To Date** - no changes since it was last sent
  * **Error** - the JSON we produced is not valid for ClinVar. This can include data that's perfectly
    fine (a record with multiple conditions uncertain) but just not valid for ClinVar. Most flags will
    also cause a record to be marked as an error.
  * **Exclude** - the specific "Exclude from ClinVar" flag has been raised against the candidate record.

It's important to note that these statuses are in reference to the last (not rejected)
ClinVarExportBatch. So if a record is put into an ExportBatch it has gone from New Submission to Up To
Date, even though ClinVar has not received this data yet. This is so we can produce multiple pending
ExportBatches without risk of redundantly sending the same data twice.

## ClinVarExportSubmission
This is a snapshot of a ClinVarExport, specifically focused around the ClinVar formatted JSON. Every
time we intend to send a ClinVarExport to ClinVar, a Submission is versioned off. So records that have
been sent to ClinVar, then sent again as an update will have multiple Submissions linked off them.

`ClinVarExportSubmissionStatus` tracks the individual record: Waiting, then Success or Error once
ClinVar responds.

## ClinVarExportBatch
A combination of ClinVarExportSubmissions (though only from ClinVarExport's that share the same
ClinVarKey, e.g. you can't submit to multiple keys in the one batch). The batch generates the one large
blob of JSON that will be sent to ClinVar.

* `release_status` - defaults to `"public"`
* `status` - `ClinVarExportBatchStatus`:
  * **Awaiting Upload** (`W`) - built, not yet sent
  * **Processing** (`P`) - uploading / polling ClinVar for the result
  * **Submitted** (`S`) - ClinVar accepted it
  * **Rejected** (`R`) - rejected; rejected batches are ignored when working out ClinVarExport statuses

## Functions

* Command Line:
There's a command line function `clinvar_export --prepare` which will create new ClinVarExport records and update old ones for all labs that are configured with a ClinVarKey.

* Admin page - Allele:
The same as above but only applies to one allele at a time.

* Admin page - ClinVarExport:
update(), leaving the same classification candidate in place, update the status (based on a change to any flags, or admin level data that's changed, e.g. default affected status)
