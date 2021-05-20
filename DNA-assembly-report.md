## DNA assembly using SOAPdenovo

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