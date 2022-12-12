
### Step 1

We will start by creating a directory (`data/downloads`) to store downloaded data. 

```
mkdir data
mkdir data/downloads
```

### Step 2

Download hg38 human reference genome data - fasta file, chromosome sizes file and blacklisted bed regions.

```
# download reference data
wget https://www.encodeproject.org/files/GRCh38_no_alt_analysis_set_GCA_000001405.15/@@download/GRCh38_no_alt_analysis_set_GCA_000001405.15.fasta.gz -O data/downloads/hg38.fa.gz
yes n | gunzip data/downloads/hg38.fa.gz

# download reference chromosome sizes
wget https://www.encodeproject.org/files/GRCh38_EBV.chrom.sizes/@@download/GRCh38_EBV.chrom.sizes.tsv -O data/downloads/hg38.chrom.sizes

# download reference blacklist regions 
wget https://www.encodeproject.org/files/ENCFF356LFX/@@download/ENCFF356LFX.bed.gz -O data/downloads/blacklist.bed.gz

```

### Step 3

We then download and merge  [ENCSR868FGK](https://www.encodeproject.org/experiments/ENCSR868FGK) ATAC-seq reads in bam format using the commands below. 

```
# download bam files

wget https://www.encodeproject.org/files/ENCFF077FBI/@@download/ENCFF077FBI.bam -O data/downloads/rep1.bam
wget https://www.encodeproject.org/files/ENCFF128WZG/@@download/ENCFF128WZG.bam -O data/downloads/rep2.bam
wget https://www.encodeproject.org/files/ENCFF534DCE/@@download/ENCFF534DCE.bam -O data/downloads/rep3.bam

# merge and index bam files

samtools merge -f data/downloads/merged_unsorted.bam data/downloads/rep1.bam  data/downloads/rep2.bam  data/downloads/rep3.bam
samtools sort -@4 data/downloads/merged_unsorted.bam -o data/downloads/merged.bam
samtools index data/downloads/merged.bam

```
