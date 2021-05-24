## Trimming of raw RNA-seq data

The raw RNA-seq data was pre-processed with Trimmomatic, using the script "trimmomatic_RNA_raw_data" in the folder "Trimming" in the code folder. The reason for trimming the reads is to remove adapters and reads that are not good enough.

The following commands were used:

`module load bioinfo-tools`

`module load trimmomatic`

`java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/raw_data/sel3_SRR1719266.1.fastq.gz /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/raw_data/sel3_SRR1719266.2.fastq.gz lane1_forward_paired.fq.gz lane1_forward_unpaired.fq.gz lane1_reverse_paired.fq.gz lane1_reverse_unpaired.fq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

Four output files were created:
* Forward paired 
* Reverse paired
* Forward unpaired
* Reverse unpaired

The quality of these files were later checked using FastQC (see page FastQC report). After the quality check they were used for alignment (see page Alignment report).

## Results and interpretations
The results of the trimming is showed and discussed in "Quality control report", where plots from FastQC from both before and after the trimming can be found.