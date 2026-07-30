Notes on running VariantGrid from a cloned VM / image, rather than installing from scratch.

We don't currently publish prebuilt images for AWS, Nectar or NCI. To get going quickly instead:

* [[Install]] from source, then
* [[Install from database dump]] to skip migrations and initial annotation

## Cloning your own VM

The main thing to be aware of is that VariantGrid settings are **hostname based** — settings are loaded
from `variantgrid/settings/env/<hostname>.py` (lowercased, dashes removed). A clone with a new hostname
won't find its settings until you either rename the host or add a settings file for the new name. See
[[Settings]].

Also check:

* `/etc/variantgrid/settings_config.json` — DB credentials, and any secrets that should differ between
  the clone and the original
* `/etc/variantgrid/variantgrid.env` — `VG_INSTALL_DIR` if the install path differs
  (see [[Install system services]])
* `ALLOWED_HOSTS` / `WEB_HOSTNAME` / `WEB_IP` in the settings file
* nginx `server_name` (see [[Install system services]])
* Any sync credentials — you don't want a test clone syncing to production
  (`SYNC` in settings_config.json)

## Reusing annotation between a VM and its clone

A clone starts with identical `Variant` primary keys, which means annotated VCFs produced on one can be
imported into the other for the same annotation version — so you don't run VEP twice. This is the main
reason to clone rather than reinstall.

See [[External Annotation]].
