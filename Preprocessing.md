Here we discuss different preprocessing steps using the example source data previously [downloaded](https://github.com/kundajelab/chrombpnet/wiki/Download-test-data). 

## Mapping

Merge isogenic replicates of experiments together to yield consolidated reads. To merge bam files we use `samtools merge`. 

```
# merge and index bam files

samtools merge -f ~/data/downloads/merged_unsorted.bam ~/data/downloads/rep1.bam  ~/data/downloads/rep2.bam  ~/data/downloads/rep3.bam
samtools sort -@4 ~/data/downloads/merged_unsorted.bam -o ~/data/downloads/merged.bam
samtools index ~/data/downloads/merged.bam
```

- Fragment files obtained from Chromap, Cellranger and similar tools are suitable with ChromBPNets pipeline. For single-cell analyses, you may wish to aggregate fragments by cluster instead of a sample to train cluster-specific ChromBPNet models.
- TagAlign files are also suitable with ChromBPNets pipeline.
- To run training with the ChromBPNet pipelines you do not have to worry about pre-shifting the fragments, bams or tagAligns. The training tools are currently programmed to find the shift in your files (for ATAC and DNase) and correcting them to the appropriate shift. 

## Filtering

- Filter the input files for quality metrics  and remove duplicates appropriately. When considering paired-end data, duplicates can be marked correctly because we have paired-end reads and hence we can remove them. This is not possible when considering single-end reads and hence we do not recommend removing duplicates for single-end data (here if we attempt to do this we might be throwing away actual signal information)
- The input files downloaded for [ENCSR868FGK](https://github.com/kundajelab/chrombpnet/wiki/Download-test-data) ATAC-seq paired-end data in the tutorial were appropriately filtered and duplicated using the [ENCODE ATAC-seq protocol](https://github.com/ENCODE-DCC/atac-seq-pipeline), so do nothing for the tutorial.
- If you are downloading the data from [ENCODE portal](https://www.encodeproject.org/), download the filtered bams for paired-end data and  unfiltered bams for single-end data. For filtered bams no further filtering or de-duplication is required. For the unfiltered bams filter for quality metrics using (`samtools view -b -@50 -F780 -q30`).
 
## Peak-calling

- We recommend using relaxed peak-calls (MACS2 with p-value parameter threshold set to 0.01) similar to the overlap peaks specifications in [ENCODE ATAC-seq protocol](https://github.com/ENCODE-DCC/atac-seq-pipeline).
- For the tutorial experiment ENCSR868FGK relaxed peak call are already provided on ENCODE portal and can  be downloaded as follows - 

```
# download overlap peaks (default peaks on ENCODE)
wget https://www.encodeproject.org/files/ENCFF333TAT/@@download/ENCFF333TAT.bed.gz -O $data_dir/overlap.bed.gz
```

- If you are downloading the data from the [ENCODE portal](https://www.encodeproject.org/) you can download the peaks flagged default for ATAC-seq datasets. For DNASE-seq datasets you might have to use MACS2 and follow the ENCODE ATAC-seq protocol for peak-calling.


- Ensure that the peak regions do not intersect with the blacklist regions (extended by 1057 bp on both sides) by running the command below. 

```
bedtools slop -i ~/data/downloads/blacklist.bed.gz -g ~/data/downloads/hg38.chrom.sizes -b 1057 > ~/data/downloads/temp.bed
bedtools intersect -v -a ~/data/downloads/overlap.bed.gz -b ~/data/downloads/temp.bed  > ~/data/peaks_no_blacklist.bed
```

## Define train, validation and test chromosome splits

For ChromBPNet model training we split the dataset by chromosomes for training, validation and testing. Run the commands below to generate  the  `json` formatted files containing the splits (`~/data/splits/fold_0.json`). We follow the standard ENCODE cross-validation folds for human chromosomes in our work. For the purpose of this tutorial we will only show you fold generation and training on the fold 0. You can find all the folds for human chromosomes [here]([fold_0](https://zenodo.org/record/7445373/files/fold_0.json?download=1), [fold_1](https://zenodo.org/record/7445373/files/fold_1.json?download=1), [fold_2](https://zenodo.org/record/7445373/files/fold_2.json?download=1), [fold_3](https://zenodo.org/record/7445373/files/fold_3.json?download=1), [fold_4](https://zenodo.org/record/7445373/files/fold_4.json?download=1)).

```
mkdir ~/data/splits
chrombpnet prep splits -c ~/data/downloads/hg38.chrom.sizes -tcr chr1 chr3 chr6 -vcr chr8 chr20 -op ~/data/splits/fold_0
```

For general usage of this command you can run `chrombpnet prep splits -h` or refer to the documentation below. Make sure that you only have chromosomes of interest (i.e chromosomes you want to include for training, validation and testing) in the `-c CHROM_SIZES` file.

### Usage 

```
chrombpnet prep splits [-h] -op OUTPUT_PREFIX -c CHROM_SIZES -tcr [TEST_CHROMS [TEST_CHROMS ...]] -vcr
                              [VALID_CHROMS [VALID_CHROMS ...]]
```

### Input Format

```
required arguments:
  -op OUTPUT_PREFIX, --output_prefix OUTPUT_PREFIX
                        Path prefix to store the fold information (appended with .json)
  -c CHROM_SIZES, --chrom-sizes CHROM_SIZES
                        TSV file with chromosome sizes. All chromosomes from the first column of chrom sizes file are used
  -tcr [TEST_CHROMS [TEST_CHROMS ...]], --test-chroms [TEST_CHROMS [TEST_CHROMS ...]]
                        Chromosomes to use for test
  -vcr [VALID_CHROMS [VALID_CHROMS ...]], --valid-chroms [VALID_CHROMS [VALID_CHROMS ...]]
                        Chromosomes to use for validation
```

### Output Format

- `output_prefix`.json: The scripts outputs a json file with the prefix `output_prefix`. 

>**Note:** 
>Note that prefix can include a directory path and prefix for the output file. Make sure that the directory in output_prefix exists.

## Generate non-peaks (background regions)

Here we will generate non-peak background regions that GC-match with the peak regions. We will use these regions in [ChromBPNet model training](https://github.com/kundajelab/chrombpnet/wiki/ChromBPNet-training), [bias model training](https://github.com/kundajelab/chrombpnet/wiki/Bias-model-training) and as background regions to get [marginal footprints](https://github.com/kundajelab/chrombpnet/wiki/Marginal-footprinting) in the upcoming sections of this tutorial. 

```
chrombpnet prep nonpeaks -g -o -p -c -fl -br 
```

For general usage of this command you can run `chrombpnet prep nonpeaks -h` or refer to the documentation below. 

### Usage

```
chrombpnet prep nonpeaks [-h] -g GENOME -o OUTPUT_PREFIX -p PEAKS -c CHROM_SIZES -fl CHR_FOLD_PATH [-il INPUTLEN] [-s STRIDE]
                                [-npr NEG_TO_POS_RATIO_TRAIN] [-br BLACKLIST_REGIONS]
```

### Input Format

```
quired arguments:
  -g GENOME, --genome GENOME
                        reference genome file
  -o OUTPUT_PREFIX, --output-prefix OUTPUT_PREFIX
                        output BED file prefix to store the gc content of binned genome. suffix .bed will be appended by the code. If
                        the prefix contains a directory path make sure it exists.
  -p PEAKS, --peaks PEAKS
                        10 column bed file of peaks. Sequences and labels will be extracted centered at start (2nd col) + summit (10th
                        col).
  -c CHROM_SIZES, --chrom-sizes CHROM_SIZES
                        Chrom sizes file
  -fl CHR_FOLD_PATH, --chr-fold-path CHR_FOLD_PATH
                        Fold information - dictionary with test,valid and train keys and values with corresponding chromosomes

optional arguments:
  -il INPUTLEN, --inputlen INPUTLEN
                        inputlen to use to make bins and find gc content
  -s STRIDE, --stride STRIDE
                        stride to use for shifting the bins
  -npr NEG_TO_POS_RATIO_TRAIN, --neg-to-pos-ratio-train NEG_TO_POS_RATIO_TRAIN
                        Ratio of negatives to positives to sample in training set (test set always has 1:1 positive to negatives ratio
  -br BLACKLIST_REGIONS, --blacklist-regions BLACKLIST_REGIONS
                        TSV file with 3 columns - chr, start, end
```
Following are some things to keep in mind when using custom datasets 

- `~/data/negatives_data/negatives_with_summit.bed` is the non-peaks file we will be using for further analysis next.
- To understand all the outputs generated by these scripts refer to the documentation [here](https://github.com/kundajelab/chrombpnet/tree/master/chrombpnet/helpers/make_gc_matched_negatives). 
- If this script does not converge to a output in a long time, it is likely that you ran out of candidate negatives because your reference genome is very small. Try reducing the `-s` to 500 and 250 in `chrombpnet_genomewide_gc` to generate more candidate negatives and retry both the steps.

>**Note:** 
>Note that prefix can include a directory path and prefix for the output file. Make sure that the directory in output_prefix exists.



