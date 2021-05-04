## Alignment using STAR - First try
The alignment was done using the script called "STAR_alignment" in the folder "Alignment" in the code folder. Both the .scafSeq file produced in the DNA assembly (see page DNA assembly report) and the four trimmed RNA-seq files (see page Trimmomatic RNA raw data report) were used. The following commands were run first to create an output SAM file to use later for the differential expression (see Differential expression report):

`module load bioinfo-tools`

`module load gcc star`

`STAR --runThreadN 2 --runMode genomeGenerate --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --genomeFastaFiles /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/DNA_assembly/DNA_assembly_try_3/graph_prefix.scafSeq.fa --genomeChrBinNbits 11 --genomeSAindexNbases 13`

`STAR --runThreadN 2 --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --readFilesCommand gunzip -c --readFilesIn /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_unpaired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_unpaired.fq.gz`

Then the following command was run to create a BAM output file to use for the annotation (see Annotation report), just adding the flag 
`-- outSAMtype BAM SortedByCoordinate` to the previous command:

`STAR --runThreadN 2 --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --readFilesCommand gunzip -c --readFilesIn /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_unpaired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_unpaired.fq.gz --outSAMtype BAM SortedByCoordinate`

Since the annotation using the genome data I produced using SOAPdenovo (see DNA assembly report) was of too low quality, another try using the provided additional genome data was made with the annotation. Therefore, a new alignment using the same data had to be made.

## Alignment using STAR - Second try
For this alignment the same commands as in the first alignment were used, only replacing the genome data in the first STAR command above:

`STAR --runThreadN 2 --runMode genomeGenerate --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --genomeFastaFiles /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_dna_assemble_data/sel3_NW_015504249.fna --genomeChrBinNbits 11 --genomeSAindexNbases 13`