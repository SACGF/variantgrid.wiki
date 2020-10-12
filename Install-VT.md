We use [vt](https://genome.sph.umich.edu/wiki/Vt) for pre-processing VCFs before import.

We need the case insensitive reference fasta check [pull request](https://github.com/atks/vt/pull/104) which has not been merged as of 12 October 2020. 

Please change to simpler steps once this pull request has been merged.

```
git clone https://github.com/atks/vt
cd vt
git fetch origin pull/104/head:fix-ref
git checkout fix-ref
make
make test
# sudo cp vt /usr/bin or /usr/local/bin
```
