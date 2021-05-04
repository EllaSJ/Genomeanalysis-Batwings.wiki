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