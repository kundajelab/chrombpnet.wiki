Here we discuss different preprocessing steps using the example source data downloaded in the [previous step](https://github.com/kundajelab/chrombpnet/wiki/Download-test-data). 

## Mapping

Merge isogenic replicates of an experiments together to yield consolidated reads. To merge bam files we use `samtools merge`. 

```
# merge and index bam files

samtools merge -f data/downloads/merged_unsorted.bam data/downloads/rep1.bam  data/downloads/rep2.bam  data/downloads/rep3.bam
samtools sort -@4 data/downloads/merged_unsorted.bam -o data/downloads/merged.bam
samtools index data/downloads/merged.bam
```

- Fragment files obtained from Chromap, cellranger and similar tools are suitable with ChromBPNets pipeline. For single-cell analyses, you may wish to aggregate fragments by cluster instead of a sample to train cluster-specific ChromBPNet models.
- TagAlign files are also suitable with ChromBPNets pipeline.

## Filtering

- Filter the input files for quality metrics  and remove duplicates appropriately. When considering paired-end data, duplicates can be marked correctly because we have paired-end reads and hence we can remove them. This is not possible when considering single-end reads and hence we do not recommend removing duplicates for single-end data (here if we attempt to do this we might be throwing away actual signal information)
- The input files downloaded for [ENCSR868FGK](https://github.com/kundajelab/chrombpnet/wiki/Download-test-data) ATAC-seq paired-end data in the tutorial were appropriately filtered and duplicated using the [ENCODE ATAC-seq protocol](https://github.com/ENCODE-DCC/atac-seq-pipeline), so do nothing for the tutorial.
- If you are downloading the data from [ENCODE portal](https://www.encodeproject.org/), download the filtered bams for paired-end data and  unfiltered bams for single-end data. For filtered bams no further filtering or deduplications is required. For the unfiltered bam files filter for quality metrics using (`samtools view -b -@50 -F780 -q30`)
 
## Peak-Calling

- We recommend using relaxed peak-calls (MACS2 with p-value parameter threshold set to 0.01) similar to the overlap peaks specifications in [ENCODE ATAC-seq protocol](https://github.com/ENCODE-DCC/atac-seq-pipeline).
- For the tutorial experiment ENCSR868FGK relaxed peak call are already provided on ENCODE portal and be downloaded as follows - 

```
# download overlap peaks (default peaks on ENCODE)
wget https://www.encodeproject.org/files/ENCFF333TAT/@@download/ENCFF333TAT.bed.gz -O $data_dir/overlap.bed.gz
```

- If you are downloading the data from the [ENCODE portal](https://www.encodeproject.org/) you can download the peaks flagged default for ATAC-seq datasets. For DNASE-seq datasets you might have to use MACS2 and follow the ENCODE ATAC-seq protocol for peak-calling.

## Generate Non-peaks (background regions)


## Define train, validation and test chromosome splits
