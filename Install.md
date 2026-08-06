The dependency installer is tested on Ubuntu 20, 22, 24 and 26 (see the header of
`scripts/install/ubuntu_install_dependencies.sh`). Instructions below assume a recent Ubuntu.

You need Git to download the repo

```
sudo apt-get install git
```

### Development

For local development, you probably just want to use your normal account:

```
# Wherever you want to install repo, eg cd ~/localwork
git clone https://github.com/SACGF/variantgrid
```

### Settings File

Variantgrid will have many of its settings in a file, typically looked for at
`/etc/variantgrid/settings_config.json`
This will include database passwords and other sensitive information that shouldn't be in source control.

`config/settings_config.json` in the repo is a template you can copy as a starting point (the "Code"
step below does this). Which values a fresh install needs to change, the file permissions to set, and
how to check it parses are in [[Settings]] — the database section in particular has to match the
database you create below.

### Server

For a server, create a "variantgrid" user to run the services:

```
# Server only
export SYSTEM_VARIANTGRID_USER=variantgrid
sudo id -u ${SYSTEM_VARIANTGRID_USER} &>/dev/null || sudo useradd ${SYSTEM_VARIANTGRID_USER} --create-home --shell /bin/bash
sudo mkdir -p /opt/variantgrid  # Or /mnt/variantgrid
sudo chown variantgrid /opt/variantgrid
sudo su variantgrid
cd /opt/
git clone https://github.com/SACGF/variantgrid variantgrid
```

### Code

```
# Installs system dependencies via apt-get (Python packages are installed separately, into a venv)
sudo variantgrid/scripts/install/ubuntu_install_dependencies.sh
# Copy secret settings file
sudo mkdir /etc/variantgrid
sudo cp variantgrid/config/settings_config.json /etc/variantgrid
# Server: the user running VG (web + Celery) reads this, and it holds the DB password
sudo chown variantgrid /etc/variantgrid/settings_config.json
sudo chmod 600 /etc/variantgrid/settings_config.json
```

Now edit `/etc/variantgrid/settings_config.json` — see [[Settings]] for what to fill in.

Now create the virtual environment and install the Python requirements — see [[Install Python venv]].
Every `python3 manage.py ...` command below assumes you have activated it, and is run from the
VariantGrid install dir — as your own user for development, or as the `variantgrid` user on a server.

If you are deploying to a server, create settings in "env" directory:

```
cd variantgrid
# Create settings file for this machine (lowercase hostname with dashes removed)
cp variantgrid/settings/env/_settings_template.py variantgrid/settings/env/$(hostname | tr '[:upper:]' '[:lower:]' | tr -d -).py
```

For developers, keep your config out of source control by putting it in "env_developers"

```
cd variantgrid
# Create settings file for this machine (lowercase hostname with dashes removed)
mkdir -p variantgrid/settings/env_developers
cp variantgrid/settings/env/_settings_template.py variantgrid/settings/env_developers/$(hostname | tr '[:upper:]' '[:lower:]' | tr -d -).py
```

### Database

```
# Create DB and users, add extensions
sudo su postgres -c "psql < variantgrid/scripts/dbscripts/pgsql_database_create.sql"
```

From a default Ubuntu install you will need to edit the Postgres config. Take a copy of each file
before you change it.

Modify file `/etc/postgresql/${postgres_version}/main/pg_hba.conf`

Postgres defaults to `peer` authentication for local connections, which authenticates you as the
system user of the same name. VariantGrid connects as the `snpdb` database user with a password, so
change the `local` line (around line 123) from `peer`:

```
# change local/all/all to be scram-sha-256 not 'peer' - so you can use passwords to login
local   all             all                                     scram-sha-256
```

`/etc/postgresql/${postgres_version}/main/postgresql.conf` only needs editing if something outside
this machine connects to the database — eg Celery workers on a separate box. A single-machine install
can leave it alone:

```
# Uncomment line below (and widen the address if you need remote connections)
listen_addresses = 'localhost'         # what IP address(es) to listen on;
```

Then for changes to take effect:

```
systemctl restart postgresql
```

To test - you should be able to connect to postgresql via the user/password in ```/etc/variantgrid/settings_config.json``` ie this (assuming using snpdb) should work:

```
psql --user snpdb -d snpdb -W
```

At this point, you can either restore a DB from a dump — do that now, see
[[Install from database dump]] — or start from the empty database you just created.

Either way, bring the schema up to date next:

```
python3 manage.py migrate
```

Migrations have to be applied before anything else touches the database — `createsuperuser` will fail
against a database with unapplied migrations.

```
python3 manage.py createsuperuser
```

Especially for production use, you'll need to adjust the [[Settings]]

For MacOS see [[Install on MacOS]]

### Required Components

Both of these write into `/data/annotation` (`settings.ANNOTATION_BASE_DIR`), which needs to exist and
be owned by the user you run VariantGrid as before you start — see [[Install Annotation]].

* [[Install VEP]] - variant annotation
* [[Install bcftools liftover]]

### Final Setup

* [[Install from database dump]] - Optionally restore a pre-built database dump to save setup time
* [[Install system services]] - On a server
* [[Run VariantGrid]] - Start the services and connect
* [[Install Annotation]] - Download / install annotation data

### Finishing the install with the upgrader

Once VEP and the annotation data are in place, run the upgrader — it applies the standard steps and
lists any one-off tasks this version needs:

```
./scripts/upgrade.sh
```

With no argument you get the interactive menu:

* **a** — the standard steps: `git pull`, `migrate`, `collectstatic_js_reverse`, `collectstatic`,
  `deployment_check`, `deployed`
* **am** — auto-run all outstanding `manage.py` steps that aren't waiting on a gate
* Numbered entries under **`****** SPECIAL STEPS ******`** — the one-off tasks for this version. Each
  runs on its own; when it finishes the menu is redrawn with the remaining tasks renumbered, so the
  next one to run is again **1**.

Run **a** first. The last standard step is `deployment_check --die-if-invalid`, which validates VEP,
annotation data files, cdot transcripts and tool versions — so it fails until [[Install VEP]] and
[[Install Annotation]] are done. If a standard step fails, fix the cause before moving on to the
special steps rather than working around it.

Then run the special steps, either one at a time from the menu, or all at once:

```
./scripts/upgrade.sh --auto-manage
```

See [[Upgrading]] for the full description of the upgrade tool.

### Configuring your installation

The defaults give you a single-genome-build (GRCh37) research install with every app visible. From
here:

* [[Settings]] — enable GRCh38, choose RefSeq vs Ensembl, point at your annotation dirs, secret settings
* [[URL / Menu configuration]] — hide apps/URLs you don't use
* [[Customising appearance]] — templates, CSS, logos
* [[Users]] and [[Users, permissions and groups]] — create users and share data between them
* [[User / Lab Assignment]] — labs/organisations, needed for [[Classification Import]]

### Optional Components

* [[Install pedigree dependencies (Madeline2)]] - Pedigree graph generation
* [[Install Postfix]] - Mail server (user password reset etc)

### See also

* [[Install Python venv]]
* [[Troubleshooting]]