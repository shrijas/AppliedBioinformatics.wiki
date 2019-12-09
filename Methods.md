## HISAT2

The following section discusses the steps used for creating the required files before running hisat2, running hisat2 with the required parameters and testing them with the given dataset. \

### Create an index file:

Create a HISAT2 index with the provided Human Genome(reference version 38) in a file called _Homo_sapiens.GRCh38.dna.alt.fa_. Before you can run hisat2 you need to create an index file from the sequence. The following code can be written as:

```
hisat2-build Homo_sapiens.GRCh38.dna.alt.fa human_index
```
The first _.fa_ file explains the reference genome that we provide as input and the second option for index. This is the same name that we apply for running hisat2 and the files with .ht2 will be displayed in the directory.

### Alignment with paired-end sample
To align the paired-end, we try to stay in the same directory and run. The sam files were directly converted to bam to reduce the size conversion of sam to 1/10th of its size.

```
hisat2 -q -x /proj/uppstore2017220/applied_bioinformatics/2_run_programs/hisat2/grch38_snp/genome_snp -1 /proj/uppstore2017220/applied_bioinformatics/1_data/adams_data/NA10860_nano_R1.fastq.gz -2 /proj/uppstore2017220/applied_bioinformatics/1_data/adams_data/NA10860_nano_R2.fastq.gz | \

tee >(samtools flagstat -> hisat2_output.flagstat) | \
samtools sort -O BAM | \
tee hisat2_output1.bam | \


```
It took around two days to run only one individual sample's alignment. It was noticed that there was a significant percentage of alignment, of up to 88.98%.
 
### Extracting splice sites from a GTF annotation file:

## BWA-MEM
### Sarek
I have tried using Sarek. I do not get it to work and I think a part of the problem is that I do not understand how pipelines are built and how singularity work. I might try to email them and ask for help.

### BWA-MEM
When I try to use BWA-MEM as it is, it cannot find the index-files, even though I have made them. As I understand, bwa-index only creates five of the six index-files needed. The last file you have to download?...  

Another problem using BWA-MEM is that most follow the GATK Best Practices workflows, but the site which entails this workflow is under construction. It is therefore a bit difficult to get information about this workflow.

### Bwa.kit
This is the collection of scripts to use for human read-mapping. I will try to use this. 