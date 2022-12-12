To do motif discovery run [tfmodisco-lite](https://github.com/jmschrei/tfmodisco-lite/) using the command line tool `modisco` which comes with the ChromBPNet [installation](https://github.com/kundajelab/chrombpnet/wiki/Installation). This tool will (1) consolidate predictive motifs from a set of sequences and their corresponding [contribution scores](https://github.com/kundajelab/chrombpnet/wiki/Contribution-score-bigwigs), and (2) generates a report.

## Usage

### Step 1
To consolidate motifs from contribution scores ('.h5' output from [Contribution score bigwigs](https://github.com/kundajelab/chrombpnet/wiki/Contribution-score-bigwigs)) run 

```
modisco motifs -i data.counts_scores.h5 -n 200000 -o modisco_counts_output.h5 -w 500 
modisco motifs -i data.profile_scores.h5 -n 200000 -o modisco_profile_output.h5 -w 500  
 
```

### Step 2

To generate html report of consolidated motifs and to match them to an existing database run 

```
modisco report -i modisco_counts_output.h5 -o report/ -s report/ -m motifs.txt  
modisco report -i modisco_profile_output.h5 -o report/ -s report/ -m motifs.txt  

```

This command will take the results from the Step 1 run, as well as a reference database of motifs (such as `link to meme.txt` provided with `-m` argument) to compare the extracted patterns to, and generate a HTML report. Each pattern that is extracted by tfmodisco-lite is compared against the database of motifs using [TOMTOM](https://meme-suite.org/meme/tools/tomtom) to match them with prior knowledge.





