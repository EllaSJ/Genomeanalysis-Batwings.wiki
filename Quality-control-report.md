# FastQC data quality control report
## Quality control on trimmed wgs-data and raw RNA-seq data

FastQC were run on the rna-seq raw data files and the wgs-trimmed data files one by one directly in the terminal. The reason for running FastQC was to check that the sequence data was good enough to go on with, and to be able to compare the data before and after trimming. 
The following command lines were run before starting the analyses:

`module load bioinfo-tools`

`module load FastQC/0.11.1`

Thereafter soft links for all files with raw rna-seq data and wgs-trimmed data were made one by one and put in separate folders.
The following command was used for each file:

`ln -s /proj/g2021012/2_Eckalbar_2016/sel3/`

Followed by the folder and the name of the current file.

Then fastQC were run on all rna-seq files using the following commando on each file:
`fastqc -o /home/ellasj/genome_analysis/Genomeanalysis-Batwings/analyses/fastqc_raw_rna_data /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/raw_data/filename`
Where filename had the name of the current file.

Then fastQC were run on all wgd files using the following commando on each file:
`fastqc -o /home/ellasj/genome_analysis/Genomeanalysis-Batwings/analyses/fastqc_trimmed_wgs_data /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/trimmed_data/filename`
Where filename had the name of the current file.

## Quality control on trimmed RNA-seq data
After trimming the raw RNA-seq data with Trimmomatic, FastQC were run on the trimmed RNA-seq data to see if the quality of the data improved. The following commands were run on the four files that were produced by Trimmomatic (forward-paired, forward-unpaired, reverse-paired and reverse-unpaired):

`module load bioinfo-tools`

`module load FastQC/0.11.1`

`fastqc -o /home/ellasj/genome_analysis/Genomeanalysis-Batwings/analyses/fastqc_trimmed_rna_data /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/RNA_preprocessing_trimmomatic/filename`
Where filename had the name of the current file. 

## Running MultiQC
For all FastQC outputs, MultiQC were run providing a summarized report of the FastQC results, one for each of the three datasets. The following commands were run in each folder for running the MultiQC:

`module load bioinfo-tools`

`module load MultiQC`

`multiqc .`

## Results and interpretations
When running MultiQC for each one of the three FastQC outputs, several plots were provided. Below, several of these plots are presented for each of the three MultiQC outputs. 

### Trimmed DNA wgs data
This figure show the adapter content of the trimmed wgs data, one can see that the adapter content is really low along the whole genome which is good since it is trimmed data and should only contain the genome without adapters. 
![Adapter content DNA wgs data](https://user-images.githubusercontent.com/78213576/119314763-682e6a80-bc75-11eb-8860-c5176acc7df1.png)

This next figure shows the quality per base sequence. One can see that almost the whole sequence seems to be of very high quality after trimming. 
![Quality per base DNA wgs data](https://user-images.githubusercontent.com/78213576/119315727-716c0700-bc76-11eb-91b0-73b8fb585523.png)

In the next figure, a summary of how good the sequences were in the different categories measured by FastQC can bee seen. One can see that most of the categories scored good. 
![Status check wgs DNA data](https://user-images.githubusercontent.com/78213576/119317582-8ba6e480-bc78-11eb-9f17-a3fa9eb36686.png)

The only category that differs a lot between the sequences is the GC-content. The GC content varies quite a bit between the sequences, between 20% and 60%, see the figure below. But since this is wgs data the GC-content is expected to vary a bit. One can though see that most of the sequence lies around 30-40% GC-content.

![GC-content wgs DNA data](https://user-images.githubusercontent.com/78213576/119318396-8a29ec00-bc79-11eb-94fc-458b4e9d977f.png)

Several plots were provided with MultiQC, but these four are the most important ones to be able to conclude that the trimming was successful and to get a summary of the quality.

### RNA-seq data
This figure show the adapter content for the raw RNA-seq data, which already before trimming seems to be very low. Some percentage of adapters are found in the end of the sequence but otherwise the raw data seems surprisingly good.
![Raw RNA-seq data adapter content](https://user-images.githubusercontent.com/78213576/119316249-0a9b1d80-bc77-11eb-98ca-5cdfe46380c5.png)

The next plot shows the adapter content for the trimmed RNA-seq data. One can see that the adapter content seems to be higher along the whole sequence here compared with the adapter content of the raw RNA-seq data. This indicates that something probably went wrong with the trimming. Probably some of the parameters specified when running the trimming was wrong. Maybe the trimming tool looked for the wrong adapters, or the threshold was too low. 
![adapter content trimmed RNA-seq data](https://user-images.githubusercontent.com/78213576/119316702-8dbc7380-bc77-11eb-9e46-383ed5f3c569.png)

The summarised quality in the different categories also seems to have been worse after the trimming according to the two figures below, where the first one shows the summarised quality of the raw RNA-seq data and the second one the summarised quality of the trimmed RNA-seq data.

Raw RNA-data summary:
![Raw RNA-seq data status check](https://user-images.githubusercontent.com/78213576/119319065-497ea280-bc7a-11eb-80c4-7c577699a056.png)

Trimmed RNA-seq data summary:
![Trimmed RNA-seq data status check](https://user-images.githubusercontent.com/78213576/119317255-2d7a0180-bc78-11eb-8f96-8fc3eaee5313.png)

