A structural annotation is done from assembled DNA and BAM files from an alignment to try to figure out the structure of the genome. The output files from the structural annotation can be used for functional annotation and differential expression. 

## Annotation using BRAKER
The annotation was made using BRAKER and the script called "annotation_braker" in the folder "Annotation" in the code folder. Several modules had to be loaded to run the software, these can be seen in the script. Also a key had to be downloaded by using the following commands:

`source $AUGUSTUS_CONFIG_COPY`

`chmod a+w -R /home/ellasj/genome_analysis/Genomeanalysis-Batwings/augustus_config/species/`

`cp -vf /sw/bioinfo/GeneMark/4.33-es/snowy/gm_key $HOME/.gm_key`

Several tries were made, first using the .scafSeq file provided by the DNA assembly using SOAPdenovo (see page DNA assembly report) together with the BAM file produced in the alignment using STAR (see page Alignment report), but since the quality of it was too low the additional data for the genome was used later on. 

### First tries - Using the .scafSeq file provided by SOAPdenovo
The following commands were run for the first tries of the annotation, changing some parameters between the runs to see if it could work:

`export GENEMARK_PATH=/sw/bioinfo/GeneMark/4.62-es/snowy`

`braker.pl --species=M.Natalensis --genome=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/DNA_assembly/DNA_assembly_try_3/graph_prefix.scafSeq.fa --bam=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/Aligned.sortedByCoord.out.bam --AUGUSTUS_CONFIG_PATH=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/augustus_config --AUGUSTUS_BIN_PATH=/sw/bioinfo/augustus/3.4.0/snowy/bin --AUGUSTUS_SCRIPTS_PATH=/sw/bioinfo/augustus/3.4.0/snowy/scripts --GENEMARK_PATH=/sw/bioinfo/GeneMark/4.62-es/snowy`

### Next tries - Using the genome from the provided additional data
Since the genome we had produced with SOAPdenovo didn't work with BRAKER, we used the provided additional data, using the same commands, just replacing the path to the genome file. Several things were changed between the runs but this was the final commands.

`export GENEMARK_PATH=/sw/bioinfo/GeneMark/4.62-es/snowy`

`braker.pl --species=M.Natalensis --genome=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_dna_assemble_data/sel3_NW_015504249.fna --bam=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/Aligned.sortedByCoord.out.bam --AUGUSTUS_CONFIG_PATH=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/augustus_config --AUGUSTUS_BIN_PATH=/sw/bioinfo/augustus/3.4.0/snowy/bin --AUGUSTUS_SCRIPTS_PATH=/sw/bioinfo/augustus/3.4.0/snowy/scripts --GENEMARK_PATH=/sw/bioinfo/GeneMark/4.62-es/snowy`

## Last tries - Using the genome from the provided additional data plus the new 17 BAM files, one for each of the reads. 
Since one BAM file for each read were needed, the alignment using STAR had to be rerun with the provided additional trimmed RNA-seq data (see Alignment report) to get all of the 17 BAM files needed for BRAKER. The same commands as before were used, just replacing the old BAM file with the 17 new ones. Also some more packages had to be added to be able to run BRAKER. See the script "annotation_braker_2" in the folder called "Structural annotation" in the code folder. The following commands were used:

`module load bioinfo-tools`
`module load braker/2.1.1_Perl5.24.1`
`module load augustus/3.2.3_Perl5.24.1`
`module load bamtools/2.5.1`
`module load blast/2.9.0+`
`module load GenomeThreader/1.7.0`
`module load samtools/1.8`
`module load GeneMark/4.62-es`

`module load cdbfasta`
`module load diamond`
`module load perl_modules`
`module load biopython``

`braker.pl --species=M_natalensis --genome=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_dna_assemble_data/sel3_NW_015504249.fna \
--bam=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719013Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719014Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719015Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719016Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719017Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719018Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719204Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719206Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719207Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719208Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719209Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719211Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719212Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719213Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719214Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719241Aligned.sortedByCoord.out.bam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_bamfiles/sam_sel3_SRR1719242Aligned.sortedByCoord.out.bam \
--AUGUSTUS_CONFIG_PATH=/home/ellasj/genome_analysis/Genomeanalysis-Batwings/augustus_config --AUGUSTUS_BIN_PATH=/sw/bioinfo/augustus/3.4.0/snowy/bin --AUGUSTUS_SCRIPTS_PATH=/sw/bioinfo/augustus/3.4.0/snowy/scripts --GENEMARK_PATH=/sw/bioinfo/GeneMark/4.62-es/snowy`

Since BRAKER didn't work even though all BAM files were provided, the provided additional data for the structural annotation were later used for the differential expression (see Differential expression report).

## Results and interpretations
The structural annotation was not successful in any of the tries, even though several things were tried to make it work. Firstly a new key for GeneMark was downloaded from internet, since an old or wrong key could have made it not working. But the new key made no difference, only gave another error message. 

Several different versions of the different modules were tried, but didn't make any difference. Several additional modules were also added to the script.

First the assembled genome from this project were used, but since that was of too low quality, the provided assembled genome were later used. This change also only gave another error message. The alignment also had to be repeated then, using the provided assembled genome to be consistent in all of the analyses.

It was then noticed that the amount of BAM files provided in the script was too low since a low number of trimmed RNA-seq data files had been used in the alignment. So, the alignment had to be repeated again, this time with the provided trimmed RNA-seq data too, creating as many BAM files that was needed for the structural annotation.

After all of these changes and many more small fixes, BRAKER still didn't work. The reason for this is still unknown, but because of time restrictions, the provided data from the structural annotation had to be used. 


