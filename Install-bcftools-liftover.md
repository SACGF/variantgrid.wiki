# Install Binary

```
sudo mkdir -p /usr/share/bcftools/plugins
cd /usr/share/bcftools/plugins
sudo wget https://software.broadinstitute.org/software/score/score_1.19-dev.zip
sudo unzip score_1.19-dev.zip 

export BCFTOOLS_PLUGINS=/usr/share/bcftools/plugins
bcftools +liftover # Should now work
```

# Downloading data

```
export LIFTOVER_DATA_DIR=/data/annotation/liftover
mkdir -p ${LIFTOVER_DATA_DIR}
mkdir -p ${LIFTOVER_DATA_DIR}/GRCh37


wget -O- ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz | \
  gzip -d > $LIFTOVER_DATA_DIR/GRCh37/human_g1k_v37.fasta
samtools faidx $LIFTOVER_DATA_DIR/GRCh37/human_g1k_v37.fasta
bwa index $LIFTOVER_DATA_DIR/GRCh37/human_g1k_v37.fasta
wget -P $LIFTOVER_DATA_DIR/GRCh37 http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/cytoBand.txt.gz
wget -P $LIFTOVER_DATA_DIR/GRCh37 http://hgdownload.cse.ucsc.edu/goldenpath/hg18/liftOver/hg18ToHg19.over.chain.gz
ref="$LIFTOVER_DATA_DIR/GRCh37/human_g1k_v37.fasta"



mkdir -p ${LIFTOVER_DATA_DIR}/GRCh38

wget -O- ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz | \
  gzip -d > $LIFTOVER_DATA_DIR/GRCh38/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna
samtools faidx $LIFTOVER_DATA_DIR/GRCh38/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna
bwa index $LIFTOVER_DATA_DIR/GRCh38/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna
wget -P $LIFTOVER_DATA_DIR/GRCh38 http://hgdownload.cse.ucsc.edu/goldenPath/hg38/database/cytoBand.txt.gz
wget -P $LIFTOVER_DATA_DIR/GRCh38 http://hgdownload.cse.ucsc.edu/goldenpath/hg18/liftOver/hg18ToHg38.over.chain.gz
wget -P $LIFTOVER_DATA_DIR/GRCh38 http://hgdownload.cse.ucsc.edu/goldenpath/hg19/liftOver/hg19ToHg38.over.chain.gz
ref="$LIFTOVER_DATA_DIR/GRCh38/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna"
```