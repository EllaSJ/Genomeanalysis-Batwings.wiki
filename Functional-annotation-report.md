A functional annotation is done to find the functions of the genes found in the alignment and structural annotation. 

# Functional annotation using eggNOG-Mapper
The functional annotation was done using the online tool [eggNOG-Mapper](http://eggnog-mapper.embl.de/). Before the tool could be used, the extracted gff file had to be converted to a fasta file. This was done using the script called "gff_to_fasta" in the folder "Functional annotation" in the code folder. The following commands were run:

`module load bioinfo-tools`

`module load cufflinks`

`gffread -w scaff_3.fa -g /home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_dna_assemble_data/sel3_NW_015504249.fna \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_annotation_data/extracted_scaff_3.gff`

The fasta file containing a nucleotide sequence, also had to be converted into a protein sequence before using eggNOG-Mapper. This was done using [emboss](https://www.ebi.ac.uk/Tools/st/emboss_transeq/) and uploading the fasta file there. The standard codon table were chosen.

After this, eggNOG-Mapper could be run. The results from this can be found [here](http://eggnog-mapper.embl.de/job_status?jobname=MM_l3j6g4p3). The results can also be found in the file called "functional_annotation_results.tsv" in the folder "Functional annotation results" in the results folder.

Several genes that were found with DESeq2 in the differential expression analysis (See Differential expression report) could also be found with eggNOG-Mapper.

## Results and interpretations
The results can be found in the linked link above. Several genes that was mentioned in the paper and that was found with the differential expression analysis was found with eggNOGmapper too, which indicates that the analyses was successful. Two genes were mentioned in the article, found with eggNOGmapper and in the differential expression analysis. One of these genes is the SMAD5 gene. According to eggNOGmapper the SMAD5 gene is a gene in the MH2 domain which in the article is mentioned among the highly expressed genes, as an activator in the forelimb during the embryonal stages CS15 and CS16. According to [https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/mh2-domain](Science Direct), SMAD5 is a growth factor in the MH2 domain, which seems to correlate both with the eggNOGmapper result and the paper.

The other gene that was found both by eggNOGmapper, in the differential expression analysis and mentioned in the paper is the PITX1 gene. According to eggNOGmapper, the PITX1 gene is in the homeodomain 1. In the artice the PITX1 gene is explained to be a part of the DNA binding and transcriptional regulation. According to [UniProt](https://www.uniprot.org/uniprot/P78337) the gene exists in human too, and is working as a transcription factor, so the results from eggNOGmapper seems to correlate with the paper. 
