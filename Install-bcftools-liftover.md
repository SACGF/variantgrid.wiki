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

We need a build that has ``` --write-reject ``` (see [issue](https://github.com/freeseek/score/issues/10)).

The zip is named for the bcftools version and a build date, and older ones are removed as new builds go
up — get the current URL from the [score page](https://software.broadinstitute.org/software/score/),
and match the `score_<bcftools version>-` prefix to the bcftools you installed above:

```
sudo apt install unzip
sudo bash

mkdir -p /usr/share/bcftools/plugins
cd /usr/share/bcftools/plugins
export SCORE_ZIP=score_1.22-20250819.zip  # Check the page above for the current file
wget https://software.broadinstitute.org/software/score/${SCORE_ZIP}
unzip ${SCORE_ZIP}
```

The plugin dir must match `settings.LIFTOVER_BCFTOOLS_PLUGIN_DIR` (default
`/usr/share/bcftools/plugins`).

### Verifying

`variantgrid/deployment_validation/tool_version_checks.py` checks that
`bcftools +liftover` supports `--write-reject` on startup, so a wrong/too-old plugin shows up as a
deployment validation failure rather than a mysterious liftover error.

See [[Liftover]] for the settings that control how it's used.