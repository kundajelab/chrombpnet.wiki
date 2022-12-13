Here we discuss different preprocessing steps using the example source data downloaded in the [previous step](https://github.com/kundajelab/chrombpnet/wiki/Download-test-data). 

## Mapping

Merge isogenic replicates of an experiments together to yield consolidated reads. To merge bam files we use `samtools merge`. 

```
# merge and index bam files

samtools merge -f ~/data/downloads/merged_unsorted.bam ~/data/downloads/rep1.bam  ~/data/downloads/rep2.bam  ~/data/downloads/rep3.bam
samtools sort -@4 ~/data/downloads/merged_unsorted.bam -o ~/data/downloads/merged.bam
samtools index ~/data/downloads/merged.bam
```

- Fragment files obtained from Chromap, cellranger and similar tools are suitable with ChromBPNets pipeline. For single-cell analyses, you may wish to aggregate fragments by cluster instead of a sample to train cluster-specific ChromBPNet models.
- TagAlign files are also suitable with ChromBPNets pipeline.

## Filtering

- Filter the input files for quality metrics  and remove duplicates appropriately. When considering paired-end data, duplicates can be marked correctly because we have paired-end reads and hence we can remove them. This is not possible when considering single-end reads and hence we do not recommend removing duplicates for single-end data (here if we attempt to do this we might be throwing away actual signal information)
- The input files downloaded for [ENCSR868FGK](https://github.com/kundajelab/chrombpnet/wiki/Download-test-data) ATAC-seq paired-end data in the tutorial were appropriately filtered and duplicated using the [ENCODE ATAC-seq protocol](https://github.com/ENCODE-DCC/atac-seq-pipeline), so do nothing for the tutorial.
- If you are downloading the data from [ENCODE portal](https://www.encodeproject.org/), download the filtered bams for paired-end data and  unfiltered bams for single-end data. For filtered bams no further filtering or deduplications is required. For the unfiltered bam files filter for quality metrics using (`samtools view -b -@50 -F780 -q30`)
 
## Peak-calling

- We recommend using relaxed peak-calls (MACS2 with p-value parameter threshold set to 0.01) similar to the overlap peaks specifications in [ENCODE ATAC-seq protocol](https://github.com/ENCODE-DCC/atac-seq-pipeline).
- For the tutorial experiment ENCSR868FGK relaxed peak call are already provided on ENCODE portal and be downloaded as follows - 

```
# download overlap peaks (default peaks on ENCODE)
wget https://www.encodeproject.org/files/ENCFF333TAT/@@download/ENCFF333TAT.bed.gz -O $data_dir/overlap.bed.gz
```

- If you are downloading the data from the [ENCODE portal](https://www.encodeproject.org/) you can download the peaks flagged default for ATAC-seq datasets. For DNASE-seq datasets you might have to use MACS2 and follow the ENCODE ATAC-seq protocol for peak-calling.


- Ensure that the peak regions do not intersect with the blacklist regions (extended by 1057 bp on both sides).

```
bedtools slop -i ~/data/downloads/blacklist.bed.gz -g ~/data/downloads/hg38.chrom.sizes -b 1057 > ~/data/downloads/temp.bed
bedtools intersect -v -a ~/data/downloads/overlap.bed.gz -b ~/data/downloads/temp.bed  > ~/data/peaks_no_blacklist.bed
```

## Define train, validation and test chromosome splits

For chrombpnet model training we split the dataset by chromosomes for training, validation and testing. Run the commands below to generate  the  `json` formatted files containing the splits. The script is programmed to generate five json files each with a different fold (split) information for hg38 human reference genome. You can choose any fold for model training. For the purpose of this tutorial we will use `~/data/splits/fold_0.json`

```
mkdir ~/data/splits
chrombpnet_make_splits -o ~/data/splits/
```

Note: this script is a wrapper for the python file: `chrombpnet/helpers/make_chr_splits/splits.py`
If you want to mention custom splits please edit the `splits.py` file directly and make sure that the output json formatting is consistent with the current formatting in `splits.py` (the formatting is important for all the scripts being used in this tutorial).

## Generate non-peaks (background regions)

Here we will generate non-peak background regions that GC-match with the peak regions. We will use the non-peaks regions to train and evaluate a bias model. We will also use these regions in chrombpnet model training and as background regions to get marginal footprints. There are two key steps to this process -

### Step 1

Firstly, we will start by dividing the entire genome into overlapping bins of inputlen regions. ChromBpnet models are trained on inputlen of 2114, so we will divide the entire genome into overlapping bins of length of 2114 input length and calculate their gc-fraction value.

For convenience the genome wide buckets we created on human genome (hg38) reference can be downloaded as follows -

```
wget http://mitra.stanford.edu/kundaje/anusri/chrombpnet_downloads/genomewide_gc_hg38_stride_1000_inputlen_2114.bed -O ~/data/downloads/genomewide_gc_hg38_stride_1000_inputlen_2114.bed
```

To generate this file directly from the scripts run the command below -

```
chrombpnet_genomewide_gc -g ~/data/downloads/hg38.fa -o ~/data/downloads/genomewide_gc_hg38_stride_1000_inputlen_2114 -f 2114 -s 1000
```

### Step 2

Secondly, we will filter the regions from the genome-wide buckets created from the above step such that they do not fall in peak regions or blacklist regions but have similar GC-distribution as the peaks.

```
mkdir ~/data/negatives_data
step3_get_background_regions.sh ~/data/downloads/hg38.fa ~/data/downloads/hg38.chrom.sizes ~/data/downloads/blacklist.bed.gz ~/data/downloads/overlap.bed.gz 2114 ~/data/downloads/genomewide_gc_hg38_stride_1000_inputlen_2114.bed ~/data/negatives_data ~/data/splits/fold_0.json
```


Following are some things to keep in mind when using custom datasets 

- `~/data/negatives_data/negatives_with_summit.bed` is the non-peaks file we will be using for further analysis next.
- To understand all the outputs generated by these scripts refer to the documentation at `chrombpnet/helpers/make_gc_matched_negatives`. 
- The scripts  `chrombpnet/helpers/make_gc_matched_negatives` filter out peaks for which  `inputlen` (here 2114) region cannot be constructed (this can happen if the summit/center of the peak is on the edge). For custom datasets if the reference genome is very small, using `inputlen` of 2114 can filter out a lot of peaks - in which case users are encouraged to use smaller `inputlen`.
- If this script does not converge to a output in a long time, it is likely that you ran out of candidate negatives because your reference genome is very small. Try reducing the `-s` to 500 and 250 in `chrombpnet_genomewide_gc` to generate more candidate negatives and retry both the steps.


