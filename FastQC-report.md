# FastQC data quality control report
## Quality control on trimmed wgs-data and raw RNA-seq data

FastQC were run on the rna-seq raw data files and the wgs-trimmed data files one by one directly in the terminal. 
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
For all FastQC output, MultiQC were run providing a summarized report of the FastQC results, one for each of the three datasets. The following commands were run in each folder for running the MultiQC:

`module load bioinfo-tools`

`module load MultiQC`

`multiqc .`

The MultiQC results for the three datasets can be found in the links below:

[MultiQC results raw RNA-seq data](file:///Users/Ella/Documents/Civilingenjo%CC%88r_molekyla%CC%88r_bioteknik/Ar_4/Genome_Analysis/Ladda%20upp%20i%20GitHub/FastQC%20results/multiqc_report_raw_rna_data.html)

[MultiQC results trimmed RNA-seq data](file:///Users/Ella/Documents/Civilingenjo%CC%88r_molekyla%CC%88r_bioteknik/Ar_4/Genome_Analysis/Ladda%20upp%20i%20GitHub/FastQC%20results/multiqc_report_trimmed_rna.html)

[MultiQC results trimmed WGS-data](file:///Users/Ella/Documents/Civilingenjo%CC%88r_molekyla%CC%88r_bioteknik/Ar_4/Genome_Analysis/Ladda%20upp%20i%20GitHub/FastQC%20results/multiqc_report_trimmed_wgs_data.html)

