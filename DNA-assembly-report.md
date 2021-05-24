## DNA assembly using SOAPdenovo

A DNA assembly is done to try to recreate the original sequence from several contigs. A good assembly will therefore contain a low number of contigs and have a high N50 value.

The DNA assembly was made using the script called "sbatch_DNA_assembly_script2.sh" and the config file called "soap_config_file" both in the folder "DNA assembly" in the code folder.

The trimmed DNA files were provided and listed in the "soap_config_file", paired reads followed by unpaired reads for all of the reads. For each read several parameters were stated; maximum read length, average insert size, if the sequence needed to be reversed, in which parts the reads were used, read length cutoff value, in which order the reads were used while scaffolding, cutoff for pair number and minimum aligned length to contigs.

The following commands were run in the batch script to do the assembly, using the "soap_config_file":

`module load bioinfo-tools`

`module load soapdenovo`

`/sw/apps/bioinfo/SOAPdenovo/2.04-r240/rackham/bin/SOAPdenovo-63mer all -s soap_config_file -K 49 -R -o graph_prefix 1>ass.log 2>ass.er`

Several outputfiles were produced, but the .scafSeq file was used to do the assembly evaluation using Quast and also the Annotation using BRAKER (see page Annotation report).

## Assembly evaluation using Quast
The .scafSeq file was used to do the assembly evaluation using the online tool of [Quast](http://cab.cc.spbu.ru/quast/). The corresponding file produced in the paper were also run in Quast to be able to compare the quality of the new assembly. The two Quast reports can be found in the links below.

[Quast report my assembly](http://cab.cc.spbu.ru/quast/reports/29_Apr_2021_12:04:58_356020/report.html)

[Quast report paper assembly](http://cab.cc.spbu.ru/quast/reports/04_May_2021_11:48:07_748541/report.html)

## Results and interpretations
In the Quast report called "Quast report my assembly", the quality of the assembly run with STAR in this project can be seen. Generally, you would want to have as few contigs as possible, in the assembly with data from the paper there is only one contig, while in the assembly run in this project there is almost 30000 contigs. So, just by comparing the number of contigs one can understand that the assembly created in this project is much worse than the assembly from the paper. 

The value of the N50 parameter is also really low for the assembly created in this project. This value should be as high as possible for a good assembly, so that is also a sign that the assembly isn't so good, since the value of N50 is much lower than the total length of the assembly. 

The GC-content, on the other hand, is quite similar in both of the assemblies, around 40%, which indicates that it at least is the same sequence assembled. In the figures below the GC-content is plotted.

GC-content of my assembly:
![GC-content my assembly](https://user-images.githubusercontent.com/78213576/119322131-a465c900-bc7d-11eb-8215-6cc5835118a2.png)

GC-content of paper assembly:
![GC-content paper assembly](https://user-images.githubusercontent.com/78213576/119322354-daa34880-bc7d-11eb-96ff-57d8d5e6d4f3.png)