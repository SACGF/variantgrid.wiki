### Users

It's fine to use your normal user for development, but for a server, we recommend creating a "variantgrid" user to run the services:

```
export SYSTEM_VARIANTGRID_USER=variantgrid
sudo id -u ${SYSTEM_VARIANTGRID_USER} &>/dev/null || sudo useradd ${SYSTEM_VARIANTGRID_USER} --create-home --shell /bin/bash
```

then su to this user when performing non-root actions below.

### Code

Tested on [Ubuntu 20.04 VM](https://www.linuxvmimages.com/images/ubuntu-2004/) and Ubuntu 21.10

```
sudo apt-get install git
# Run this as variantgrid user
git clone http://github.com/SACGF/variantgrid
# Installs dependencies via apt-get and PIP
sudo variantgrid/scripts/install/ubuntu_20_install_dependencies.sh
```

As user running variantgrid:

```
# As Variantgrid user
python3 -m nltk.downloader punkt
python3 -m nltk.downloader averaged_perceptron_tagger

# Create settings file for this machine (lowercase hostname with dashes removed)
cp variantgrid/settings/env/_settings_template.py variantgrid/settings/env/$(hostname | tr '[:upper:]' '[:lower:]' | tr -d -).py

sudo mkdir /etc/variantgrid
sudo cp config/settings_config.json /etc/variantgrid
```

Especially for production use, you'll need to adjust the [[settings]]

### Database

```
# Create database
su postgres -c "psql < variantgrid/scripts/dbscripts/pgsql_database_create.sql"
python3 manage.py migrate
python3 manage createsuperuser
```

### Required Components

* [[Install VEP]] - variant annotation
* [[Install VT]] - need a patched version

### Optional Components

* [[Install ped_parser and Madeline2]] - Pedigree graph generation
* [[Install Postfix]] - Mail server (user password reset etc)

### Final Setup

* [[Run VariantGrid]] - Start the services and connect
* [[Setup Annotation]] - Download / install annotation data

### See also

* [[Clone a VM]]