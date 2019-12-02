## HISAT2

The following section discusses the steps used for creating the required files before running hisat2, running hisat2 with the required parameters and testing them with the given dataset. \

### Create an index file:

Create a HISAT2 index with the provided Human Genome(reference version 38) in a file called _Homo_sapiens.GRCh38.dna.alt.fa_. Before you can run hisat2 you need to create an index file from the sequence. The following code can be written as:

```
hisat2-build Homo_sapiens.GRCh38.dna.alt.fa human_index
```
The first _.fa_ file explains the reference genome that we provide as input and the second option for index. This is the same name that we actually apply for running hisat2 and the files with .ht2 will be displayed in the directory.

### Extracting splice sites from a GTF annotation file:

## BWA-MEM
### Sarek
I have tried using Sarek. I do not get it to work and I think a part of the problem is that I do not really understand how pipelines are builed and how singularity work. I might try to email them and ask for help.

### BWA-MEM
When I try to use BWA-MEM as it is, it cannot find the index-files, even though I have made them. As I understand, bwa-index only creates five of the six index-files needed. The last file you have to download?...

### Bwa.kit
This is collection of scripts to use for human read-mapping. I will try to use this. 