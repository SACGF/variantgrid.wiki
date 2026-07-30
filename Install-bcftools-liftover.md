### Install latest bcftools

The distro package is usually too old. Check
[bcftools releases](https://github.com/samtools/bcftools/releases) for the current version and build it:

```
sudo apt-get remove bcftools  # In case older version done this way - ok if this fails as you don't have it
export BCFTOOLS_VERSION=1.22  # Check releases page for latest
cd /tmp # Or wherever
wget https://github.com/samtools/bcftools/releases/download/${BCFTOOLS_VERSION}/bcftools-${BCFTOOLS_VERSION}.tar.bz2
tar xvjf bcftools-${BCFTOOLS_VERSION}.tar.bz2
cd bcftools-${BCFTOOLS_VERSION}/
./configure
make
sudo make install
```

Note sudo make install can sometimes just list out the instructions you need to run rather than running them (you will need to run them).

### Install liftover plugin

We need the dev version that has ``` --write-reject ``` (TODO: update this once it's a full release see [issue](https://github.com/freeseek/score/issues/10) )

```
sudo apt install unzip
sudo bash

mkdir -p /usr/share/bcftools/plugins
cd /usr/share/bcftools/plugins
wget https://software.broadinstitute.org/software/score/score_1.22-20250819.zip
unzip score_1.22-20250819.zip
```

The plugin dir must match `settings.LIFTOVER_BCFTOOLS_PLUGIN_DIR` (default
`/usr/share/bcftools/plugins`).

### Verifying

`variantgrid/deployment_validation/tool_version_checks.py` checks that
`bcftools +liftover` supports `--write-reject` on startup, so a wrong/too-old plugin shows up as a
deployment validation failure rather than a mysterious liftover error.

See [[Liftover]] for the settings that control how it's used.