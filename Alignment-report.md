An alignment is done to align RNA reads with DNA reads, to be able to know where on the DNA sequence the genes are located. The output files produced by the alignment can later be used for structural and functional annotation and differential expression analysis.

## Alignment using STAR - First try
The alignment was done using the script called "STAR_alignment" in the folder "Alignment" in the code folder. Both the .scafSeq file produced in the DNA assembly (see page DNA assembly report) and the four trimmed RNA-seq files (see page Trimmomatic RNA raw data report) were used. The following commands were run first to create an output SAM file to use later for the differential expression (see Differential expression report):

`module load bioinfo-tools`

`module load gcc star`

`STAR --runThreadN 2 --runMode genomeGenerate --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --genomeFastaFiles /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/DNA_assembly/DNA_assembly_try_3/graph_prefix.scafSeq.fa --genomeChrBinNbits 11 --genomeSAindexNbases 13`

`STAR --runThreadN 2 --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --readFilesCommand gunzip -c --readFilesIn /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_unpaired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_unpaired.fq.gz`

Then the following command was run to create a BAM output file to use for the structural annotation (see Structural annotation report), just adding the flag 
`-- outSAMtype BAM SortedByCoordinate` to the previous command:

`STAR --runThreadN 2 --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --readFilesCommand gunzip -c --readFilesIn /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_forward_unpaired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_paired.fq.gz,/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/RNA_preprocessing_trimmomatic/lane1_reverse_unpaired.fq.gz --outSAMtype BAM SortedByCoordinate`

Since the structural annotation using the genome data I produced using SOAPdenovo (see DNA assembly report) was of too low quality, another try using the provided additional genome data was made with the structural annotation. Therefore, a new alignment using the same data had to be made.

## Alignment using STAR - Second try
For this alignment the same commands as in the first alignment were used, only replacing the genome data in the first STAR command above:

`STAR --runThreadN 2 --runMode genomeGenerate --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome --genomeFastaFiles /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_dna_assemble_data/sel3_NW_015504249.fna --genomeChrBinNbits 11 --genomeSAindexNbases 13`

And then running the commands for the SAM and BAM files. Since only one SAM and one BAM file were produced, I noticed that something wasn't right, since for the structural annotation using BRAKER, several BAM files were needed. Therefore, another try for the alignment was made, using the provided additional trimmed RNA-seq data instead of the trimmed data that I produced using Trimmomatic.

## Alignment using STAR - Third try
For this third try, soft links to the provided additional trimmed RNA-seq data were first made. Then STAR was run using the following commands, first producing SAM files for the differential expression:

`STAR --runThreadN 2 --runMode genomeGenerate --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome_additional_rna_data --genomeFastaFiles /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_dna_assemble_data/sel3_NW_015504249.fna --genomeChrBinNbits 11 --genomeSAindexNbases 13``

`for file in /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_trimmed_rna_data/1P_files/*;`
`do file_prefix_1=${file%%.trim*}`
`file_prefix_2=${file_prefix_1#*1P_files/}`
 `STAR  --runThreadN 2 --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome_additional_rna_data \
 --readFilesCommand gunzip -c --readFilesIn /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_trimmed_rna_data/1P_files/$file_prefix_2.trim_1P.fastq.gz /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_trimmed_rna_data/2P_files/$file_prefix_2.trim_2P.fastq.gz \
--outFileNamePrefix /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_$file_prefix_2`
`done`

Then the second command was run again to produce the BAM files for the structural annotation (see the heading "Last tries" in "Structural annotation report"):
`for file in /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_trimmed_rna_data/1P_files/*;`
`do file_prefix_1=${file%%.trim*}`
`file_prefix_2=${file_prefix_1#*1P_files/}`
 `STAR  --runThreadN 2 --genomeDir /home/ellasj/genome_analysis/Genomeanalysis-Batwings/results/alignment_results_reference_genome_additional_rna_data \
 --readFilesCommand gunzip -c --readFilesIn /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_trimmed_rna_data/1P_files/$file_prefix_2.trim_1P.fastq.gz /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_trimmed_rna_data/2P_files/$file_prefix_2.trim_2P.fastq.gz \
--outFileNamePrefix /home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_$file_prefix_2 --outSAMtype BAM SortedByCoordinate`
`done`

For these runs, one SAM and one BAM file for each read of the RNA-seq data were produced, so a total of 17 SAM and BAM files respectively. The SAM and BAM files were put in separate folders to keep track of them.

## Results and interpretations
For the alignment, assembled DNA data and RNA-seq data was needed. Since the quality of the DNA assembly created in this project were really low according to the assembly evaluation using Quast (see DNA assembly report), the provided assembled data were used instead in the second try. 

The third try was run since too few trimmed RNA-seq files were provided which ended up in only one BAM and one SAM file which wasn't enough for the structural annotation and differential expression analysis to work. One BAM and SAM file for each data file were needed. Therefore the alignment was run a third time, now using the provided trimmed RNA-seq data. Then 17 SAM and BAM files respectively were created.
