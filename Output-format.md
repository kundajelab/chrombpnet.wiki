Here is a detailed description of all the files generated as a part of [ChromBPNet model training](https://github.com/kundajelab/chrombpnet/wiki/ChromBPNet-training) 

```
models\

	bias_model_scaled.h5 
               This is the final bias model in use for bias correction and is different from the input bias model by a scaling 
               factor on the counts head. The scaling factor accounts for the difference in read-depths of the bias model training dataset and 
               the current observed dataset
	chrombpnet.h5
               This is the bias factorized chromBPNet model that trains on the observed accessibility. This model is the combination of 
               bias_model_scaled.h5 and chrombpnet_nobias.h5
        chrombpnet_nobias.h5 
               TF-Model i.e model to predict bias corrected accessibility profile

logs\

	chrombpnet.log
               Train and validation loss per epoch
	chrombpnet.log.batch 
               Train loss per batch per epoch
        chrombpnet.args.json
               Arguments used in training the chromBPNet model
        chrombpnet_data_params.tsv 
               Stats on training data regions
        chrombpnet_model_params.tsv 
               Model parameters used in training

auxiliary\

	filtered.peaks.bed
               Final peak regions used in training in bed format
	filtered.nonpeaks.bed
               Final non peak regions used in training in bed format
        data_unstranded.bw
               Bigwigs with observed accessibility profiles used as ground truth in training
        motif_to_pwm.tsv
               Bias motifs used in getting marginal footprints
        chrombpnet_nobias_footprints.h5
               Marginal footprints on bias motifs
        30K_subsample_peaks.bed
               30K peaks subsampled for interpretation and TFModisco. See [FAQ](https://github.com/kundajelab/chrombpnet/wiki/FAQ) on why we 
               subsample peaks
        interpret_subsample/chrombpnet_nobias.interpreted_regions.bed
               30K peaks subsampled for interpretation and TFModisco. This is same as 30K_subsample_peaks.bed
       interpret_subsample/chrombpnet_nobias.profile_scores.h5
               Contribution scores on each of the 30K subsampled peak regions
        interpret_subsample/modisco_results_profile_scores.h5               
               TFModisco lite object output generated from interpret_subsample/chrombpnet_nobias.profile_scores.h5
        interpret_subsample/chrombpnet_nobias.interpret.args.json
               Arguments used in running the interpretation script


evaluation\
	overall_report.pdf
	overall_report.html
	bw_shift_qc.png 
	bias_metrics.json 
	chrombpnet_metrics.json
	chrombpnet_only_peaks.counts_pearsonr.png
	chrombpnet_only_peaks.profile_jsd.png
	chrombpnet_nobias_profile_motifs.pdf
	chrombpnet_nobias_counts_motifs.pdf
	chrombpnet_nobias_max_bias_response.txt
	chrombpnet_nobias.....footprint.png
	...
```
Here is a detailed description of all the files generated as a part of [bias model training](https://github.com/kundajelab/chrombpnet/wiki/Bias-model-training) 
```
models\
	bias.h5
logs\
	bias.log (loss per epoch)
	bias.log.batch (loss per batch per epoch)
	(..other hyperparameters used in training)
	
intermediates\
	...

evaluation\
        overall_report.html
        overall_report.pdf
	pwm_from_input.png
        k562_epoch_loss.png 
	bias_metrics.json
	bias_only_peaks.counts_pearsonr.png
	bias_only_peaks.profile_jsd.png
	bias_only_nonpeaks.counts_pearsonr.png
	bias_only_nonpeaks.profile_jsd.png
        bias_predictions.h5
	bias_profile.pdf
	bias_counts.pdf
	...
```