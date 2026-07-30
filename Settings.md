Django uses a [settings file](https://docs.djangoproject.com/en/stable/topics/settings/) for configuration, which is plain Python code. VariantGrid uses this to configure optional features, eg:

```
USE_FEATURE_ONE = True
```

then in code:

```
from django.conf import settings

if settings.USE_FEATURE_ONE:
    # feature_one(data)
```

### Host specific config

`DJANGO_SETTINGS_MODULE` defaults to `variantgrid.settings`, which detects the hostname and loads the
matching module. The hostname is **lowercased with dashes removed**, and two locations are tried in
order:

1. `variantgrid/settings/env_developers/<hostname>.py`
2. `variantgrid/settings/env/<hostname>.py`

You can also set `DJANGO_SETTINGS_MODULE` explicitly (eg `variantgrid.settings.env.vgtest`) to bypass
detection.

The top of your settings file imports the component defaults:

```
from variantgrid.settings.components.annotation_settings import *
from variantgrid.settings.components.celery_settings import *
from variantgrid.settings.components.default_settings import *
from variantgrid.settings.components.seqauto_settings import *
```

The components are:

* `default_settings.py` — all base Django settings
* `celery_settings.py` — RabbitMQ/Celery queues and task routing
* `annotation_settings.py` — VEP paths and annotation config (see [[Annotation Column Versions]])
* `seqauto_settings.py` — sequencing automation

Further lines can be used to add or alter any settings you need. Start from
`variantgrid/settings/env/_settings_template.py`, which has commented examples for the common
customisations (VEP version, genome builds, RefSeq vs Ensembl).

### Developer settings

Only use settings "env" dir for server deployments

For developer settings - you can keep these out of source control by putting them in ```variantgrid/settings/env_developers``` rather than ```env``` (this is hidden via Git ignore)

## Secret settings

Keep secret settings (users/passwords/API keys) out of source control, and load them via
```get_secret()```. It checks **environment variables first**, then falls back to
```/etc/variantgrid/settings_config.json```, using dotted paths for nested keys:

```python
# get_secret / get_secrets come from default_settings' wildcard import, so no extra import needed
OIDC_RP_CLIENT_SECRET = get_secret('OIDC.client_secret')
```

There's also `get_secrets(prefix, leafs)` for pulling several keys under one prefix at once. Both take
`mandatory=False` if a missing value is acceptable.

```config/settings_config.json``` in the repo is a template with all the sections stubbed out — copy it
to ```/etc/variantgrid``` and fill in what you use. Sections currently include:

* `DB` — host / name / user / password
* `CELERY` — `broker_url`
* `CLINGEN_ALLELE_REGISTRY` — login / password (used for [[Liftover]] and allele registration)
* `ENTREZ` — `api_key` / `email`
* `ROLLBAR` — error reporting tokens
* `RECAPTCHA` — public / private key (self-registration)
* `MME` — Matchmaker Exchange tokens
* `SECURITY` — eg `maintenance_mode`
* `SLACK` — notifications
* `SYNC` — Shariant / variantgrid.com sync credentials, and AWS S3 keys
* `SAPATH` — SA Pathology specific integrations

Values you don't use can stay `null`. Note this is **JSON**, so it's `null` / `true` / `false`, not
Python's `None` / `True` / `False`.

Don't paste real tokens into this wiki or anywhere else public — read them from
`settings_config.json`.

See `variantgrid/settings/components/secret_settings.py` for further options.

## See also

* [[URL / Menu configuration]] - disabling apps/URLs per deployment
* [[Customising appearance]]
