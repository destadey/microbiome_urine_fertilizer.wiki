Welcome to the microbiome_urine_fertilizer wiki!

# Workflow for metagenomic analysis
## Quality check of the reads was done using fastqc tool

`module load fastqc/0.11.3`
`for i in ./*.fastq.gz; do fastqc $i; done`


The output .html files of each read can be downloaded and all information about the quality of each read is viewed 

It sounds like a few sequences at the beginning and at the end should be removed to get cleaner reads and have less Kmer repeats.

trimming was done with sickle tool with the paired end setting (sickle pe)

first unzip the fastq files


`gunzip ./*.fastq.gz`


then use sickle pe


`module load sickle/1.0`


`for i in ./*_1.fastq; do prefix=$(basename $i_1.fastq)\
  sickle pe -f ${prefix}_1.fastq -r ${prefix}_2.fastq -t sanger -o ${prefix}out_1.fastq -p ${prefix}out_2.fastq \
  -s ${prefix}singles.fastq -q 25 ; done`






