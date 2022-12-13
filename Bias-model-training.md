We will train a bias model on non-peak regions by running the `train_bias_model.sh` command as shown below on the dataset prepared for https://github.com/kundajelab/chrombpnet/wiki/Preprocessing

```
train_bias_model.sh \
  -i /path/to/input.bam \
  -t "bam" \
  -d "ATAC" \
  -g /path/to/hg38.fa \
  -c /path/to/hg38.chrom.sizes \ 
  -p /path/to/peaks.bed \
  -n /path/to/nonpeaks.bed \
  -f /path/to/fold_0.json \
  -o bias_models/ \
```

