Requires ```settings.LIFTOVER_NCBI_REMAP_ENABLED = True```

[NCBI Remap](https://www.ncbi.nlm.nih.gov/genome/tools/remap/docs/whatis) provides Assembly-Assembly conversion. We run a [Perl script](https://ftp.ncbi.nlm.nih.gov/pub/remap/remap_api.pl) passing a VCF file, and it handles the API calls and writes a lifted over VCF. We have a copy of this script in our "scripts" directory.

### Installation using PerlBrew (recommended):

Set setting: ```LIFTOVER_NCBI_REMAP_PERLBREW_RUNNER_SCRIPT``` to your script location

```
# Switch to "variantgrid" or appropriate user
perlbrew switch 5.30.2  # whatever your version is if using PerlBrew (recommended)
cpanm XML::XPath LWP::Protocol::https JSON
# Test
./scripts/perlbrew_runner.sh perl scripts/remap_api.pl
```

### Installation using system Perl:

Set setting: ```LIFTOVER_NCBI_REMAP_PERLBREW_RUNNER_SCRIPT = None```

```
# Switch to root
cpanm XML::XPath LWP::Protocol::https JSON
# Test
perl scripts/remap_api.pl
```

