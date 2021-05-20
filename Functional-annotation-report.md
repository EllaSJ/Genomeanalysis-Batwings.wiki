# Functional annotation using eggNOG-Mapper
The functional annotation was done using the online tool [eggNOG-Mapper](http://eggnog-mapper.embl.de/). Before the tool could be used, the extracted gff file had to be converted to a fasta file. This was done using the script called "gff_to_fasta" in the folder "Functional annotation" in the code folder. The following commands were run:

`module load bioinfo-tools`

`module load cufflinks`

`gffread -w scaff_3.fa -g /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_dna_assemble_data/sel3_NW_015504249.fna \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_annotation_data/extracted_scaff_3.gff`

The fasta file containing a nucleotide sequence, also had to be converted into a protein sequence before using eggNOG-Mapper. This was done using [emboss](https://www.ebi.ac.uk/Tools/st/emboss_transeq/) and uploading the fasta file there. The standard codon table were chosen.

After this, eggNOG-Mapper could be run. The results from this can be found [here](http://eggnog-mapper.embl.de/job_status?jobname=MM_l3j6g4p3). The results can also be found in the file called "functional_annotation_results.tsv" in the folder "Functional annotation results" in the results folder.

Several genes that were found with DESeq2 in the differential expression analysis (See Differential expression report) could also be found with eggNOG-Mapper.