AlphaMissense ([paper](https://www.nature.com/articles/s41576-023-00668-9)) is an artificial intelligence-based approach to predict the pathogenicity of missense variants adapted from the protein structure prediction tool AlphaFold. Its [plugin](https://useast.ensembl.org/info/docs/tools/vep/script/vep_plugins.html#alphamissense) for the Ensembl Variant Effect Predictor (VEP) annotates missense variants with the pre-computed AlphaMissense pathogenicity scores.

# Install the gcloud CLI
Follow the [instructions](https://cloud.google.com/sdk/docs/install#linux) to download gcloud CLI on Hoffman2.

# Download the AlphaMissense reference file
Locate the [reference file](https://console.cloud.google.com/storage/browser/dm_alphamissense;tab=objects?prefix=&forceOnObjectsSortingFiltering=false) you want to download. Enter the following onto Hoffman2:
```
gcloud storage cp gs://dm_alphamissense/AlphaMissense_hg38.tsv.gz /u/project/arboleda/DATA/software/vep/plugin_references
```
Replace the file following "dm_alphamissense/" with the file that you want to download. If needed, replace the filepath following that with the filepath for the directory where you will be storing your VEP plugin references.

Finish initializing the reference file by creating an index:
```
module load htslib
tabix -s 1 -b 2 -e 2 -f -S 1 AlphaMissense_hg38.tsv.gz
```
Refer to the Ensembl documentation for the correct tabix code to enter for the reference file you downloaded.

# Run AlphaMissense
Please refer to ["Using VEP with Apptainer on Hoffman2"](https://github.com/samanthaleejensen/VEP/wiki/Using-VEP-with-Apptainer-on-Hoffman2) for instructions on how to run VEP. The AlphaMissense plugin can be added onto a command with the following:
```
--plugin AlphaMissense,file=/u/project/arboleda/DATA/software/vep/plugin_references/AlphaMissense_hg38.tsv.gz
```
Replace the the filepath following "file=" with the directory and reference file you would like to use.