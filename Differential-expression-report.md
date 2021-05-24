A differential expression analysis is done to be able to compare the expression of several genes at the same time  by for example creating a heat map with up- and down-regulated genes. 

# Differential expression using htseq and DESeq2
The differential expression was done using first htseq and thereafter DESeq2 in R. Since BRAKER didn't work and couldn't provide the gff file needed for the differential expression, the provided gff file in additional data were used. But since this file contained the whole genome, the right files had to be extracted. This was done directly in the command line using the commando:

`grep NW_015504249 GCF_001595765.1_Mnat.v1_genomic.gff > extracted_scaff_3.gff`

This file was then used to run htseq.

## Htseq
Htseq was run using the script called "differential_expression_htseq" that can be found in the folder "Differential expression" in the code folder. For the htseq, the SAM files from the alignment using STAR was needed (see Alignment report). Four SAM files from the same embryonic state (C15), two from the hindlimb and two from the forelimb, were chosen and used in the script. Since a separate output file for each of the SAM files were needed for DESeq2, the script was run four times using one SAM file at a time. The following commands were used during the first run:

`module load bioinfo-tools`

`module load htseq`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_samfiles/sam_sel3_SRR1719014Aligned.out.sam \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/data/additional_annotation_data/extracted_scaff_3.gff`

The same commands were used for the rest of the runs, only replacing the SAM file.


Second run:

`module load bioinfo-tools`

`module load htseq`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_samfiles/sam_sel3_SRR1719015Aligned.out.sam \`


Third run:

`module load bioinfo-tools`

`module load htseq`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_samfiles/sam_sel3_SRR1719016Aligned.out.sam \`


Fourth run:

`module load bioinfo-tools`

`module load htseq`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene \
/home/ellasj/genome_analysis/Genomeanalysis-Batwings/code/alignment/new_samfiles/sam_sel3_SRR1719017Aligned.out.sam \`


The four output files can be found in the folder "Differential expression results" in the results folder. These files were then used to run DESeq2.

## DESeq2
DESeq2 was run in R using the script called "DESeq2.R" in the folder "Differential expression" in the code folder. From DESeq2, a table with the genes found, their p-value, up- and downregulated values (hindlimb vs forelimb) were provided. The genes with p-value below 0.05 were sorted out using the following commando in R:

`subset(res,p-value<0.05)`

Where "res" is the result file with all proteins. Twelve genes with a p-value below 0.05 were found, an extract of these can be seen in the image called "Up- and downregulated hindlimb vs forelimb results.png" in the folder "Differential expression results" in the results folder.

## Results and interpretations 
As mentioned in the "Functional annotation report" under "Results and interpretations", some of the genes found in the differential expression analysis with a p-value under the threshold 0.05 were also found in the functional annotation using eggNOGmapper, and also mentioned in the paper. This indicates that the analyses were successful. 

With the results from DESeq2, a heat map over the up- and down-regulation of the genes could be created. A regularised heat map with the genes with a p-value lower than 0.05 is showed in the figure below. 
![Heat map](https://user-images.githubusercontent.com/78213576/119331825-18a56a00-bc88-11eb-967b-b8a9b5cdc001.png)

Here the two genes mentioned in the article and found in both the functional annotation and differential expression (SMAD5 and PITX1) can be seen. The PITX1 gene seems to be up-regulated in the hindlimb and down-regulated in the forelimb which correlates with the results in the paper. The SMAD5 gene seems to be down-regulated in the hindlimb and from neutral to up-regulated in the forelimb. This also correlates with the results in the paper, that stated that the SMAD5 gene was highly expressed in the forelimb during the embryonic states CS15 and CS16. 