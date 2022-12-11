
We will start by creating a directory (`data/downloads`) to download the bams and peaks files for ENCSR868FGK ENCODE dataset using the commands in the bash script below. 

```
mkdir data
mkdir data/downloads
step1_download_bams_and_peaks.sh data/downloads
```

Following are some things to keep in mind when using custom datasets/downloads -
- For bulk ATAC-seq/DNASE-seq datasets we use the latest <a href="https://github.com/ENCODE-DCC/atac-seq-pipeline">ENCODE ATAC-seq protocol</a>  for peak-calling. 
- If you are downloading the data from the ENCODE portal you can download the peaks flagged default for ATAC-seq datasets. For DNASE-seq datasets you might have to use MACS2 and follow the ENCODE ATAC-seq protocol for peak-calling.  (TODO - provide scripts to call peaks on filtered bams).
- For paired end data we download the filtered bams and for single-end data we download the unfiltered bams from the pipeline/ENCODE portal. Please refer to the documentation below to understand the reason for this difference `chrombpnet/helpers/preprocessing/`
