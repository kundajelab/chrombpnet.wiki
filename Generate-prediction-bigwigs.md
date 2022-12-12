The script `chrombpnet_predict_to_bigwig` can be invoked to generate bigwigs containing predictions on a set of input regions. Please provide absolute paths to this script. 

## Usage

```
chrombpnet_predict_to_bigwig [-h] -bm BIAS_MODEL -cm CHROMBPNET_MODEL -cmb CHROMBPNET_MODEL_NB -r REGIONS -g GENOME -c CHROM_SIZES -o OUT_PREFIX [-b BATCH_SIZE] [-t TQDM]  [-d DEBUG_CHR [DEBUG_CHR ...]]
```

## Example Usage

```
chrombpnet_predict_to_bigwig [-h] -bm BIAS_MODEL -cm CHROMBPNET_MODEL -cmb CHROMBPNET_MODEL_NB -r REGIONS -g GENOME -c CHROM_SIZES -o OUT_PREFIX [-b BATCH_SIZE] [-t TQDM]  [-d DEBUG_CHR [DEBUG_CHR ...]]
```

### Input Format

```
-bm BIAS_MODEL, --bias-model BIAS_MODEL, 
                        Path to bias model h5
-cm CHROMBPNET_MODEL, --chrombpnet-model CHROMBPNET_MODEL
                        Path to chrombpnet model h5
-cmb CHROMBPNET_MODEL_NB, --chrombpnet-model-nb CHROMBPNET_MODEL_NB
                        Path to chrombpnet no bias model h5
-r REGIONS, --regions REGIONS
                        Must be a narrowPeak file, and must have 10 columns, with values minimally for chr, start, end and summit (10th 
                        column). Every region is centered at start + summit internally, across all regions.
-g GENOME, --genome GENOME
                        Genome fasta
-c CHROM_SIZES, --chrom-sizes CHROM_SIZES
                        Chromosome sizes 2 column tab-separated file
-o OUT_PREFIX, --out-prefix OUT_PREFIX
                        Output bigwig file
-b BATCH_SIZE, --batch-size BATCH_SIZE
                        Batch size for model predictions
-t TQDM, --tqdm TQDM 
                        Use tqdm to get progress bar.
-d DEBUG_CHR [DEBUG_CHR ...], --debug-chr DEBUG_CHR [DEBUG_CHR ...]
                        Run for specific chromosomes only (e.g. chr1 chr2) for
                        debugging
```
### Output Format

The following siz files are created using the `output_prefix` as prefix for the output. Note that prefix can include a directory path and name for the output file.

- `output_prefix`bias.bw: Predictions from `bias.h5` model in the input regions
- `output_prefix`_w_bias.bw: Predictions from `chrombpnet.h5` model in the input regions
- `output_prefix`_wo_bias.bw: Predictions from `chrombpnet_nobias.h5` model in the input regions
- `output_prefix`bias.stats.txt : Min, Max and Quantiles of predictions from `bias.h5` model in the input regions
- `output_prefix`_w_bias.stats.txt : Min, Max and Quantiles of predictions from `chrombpnet.h5` model in the input regions
- `output_prefix`_wo_bias.stats.txt : Min, Max and Quantiles of predictions from `chrombpnet_nobias.h5` model in the input regions

