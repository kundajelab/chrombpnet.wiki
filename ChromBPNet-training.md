Lets get started with training a ChromBPNet model with a pre-trained bias model on the [downloaded](https://github.com/kundajelab/chrombpnet/wiki/Download-test-data) and [preprocessed](https://github.com/kundajelab/chrombpnet/wiki/Preprocessing) tutorial data.

## Step 1

We will first start by downloading a pre-trained bias model provided with this github repo [here](https://mitra.stanford.edu/kundaje/oak/akundaje/anusri/chrombpnet_data/input_files/bias_models/). 

```
mkdir ~/bias_model
wget https://mitra.stanford.edu/kundaje/oak/akundaje/anusri/chrombpnet_data/input_files/bias_models/ATAC/ENCSR868FGK_bias_fold_0.h5 -O ~/bias_model/ENCSR868FGK_bias_fold_0.h5
```

- TODO: Add notes on how to pick a bias model

## Step 2

Use the pre-trained bias model to train a bias-factorized ChromBPNet model on ENCSR868FGK using the command below

```
chombpnet pipeline \
  -ibam ~/data/downloads/merged.bam \
  -d "ATAC" \
  -g ~/data/downloads/hg38.fa \
  -c ~/data/downloads/hg38.chrom.sizes \ 
  -p ~/data/peaks_no_blacklist.bed \
  -n ~/data/negatives_data/negatives_with_summit.bed \
  -f ~/data/splits/fold_0.json \
  -b ~/bias_model/ENCSR868FGK_bias_fold_0.h5 \ 
  -o ~/chrombpnet_model/ \
```

The output directory  `~/chrombpnet_model/` will be populated as follows link. 

- For preprocessing, trainign and testing report refer to the output in `~/chrombpnet_model/evaluation/overall_report.pdf`.
- This pipeline can also be executed in two steps - using `chrombpnet train` and `chrombpnet qc`. 
- For detailed information on other files generated with this tool refer to 
- Fragment files can be input using (`-ifrag`) and TagAligns using ('-itag')
-  If `~/chrombpnet_model/evaluation/footprints/corrected_footprints_score.txt` has values greater than 0.003, the chrombpnet models are not fully corrected for the bias. This is possible if the bias model transfer has failed. In this case you will see `Tn5` like motifs in `~/chrombpnet_model/evaluation/profile_motifs.pdf`
- If the bias model transfer has failed try a different bias model or train a custom bias model following the instructions in [here](https://github.com/kundajelab/chrombpnet/wiki/Bias-model-training).


