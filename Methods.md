## HISAT2

The following section discusses the steps used for creating the required files before running hisat2, running hisat2 with the required parameters and testing them with the given dataset. \

### Create an index file:

Create a HISAT2 index with the provided Human Genome(reference version 38) in a file called _Homo_sapiens.GRCh38.dna.alt.fa_. Before you can run hisat2 you need to create an index file from the sequence. The following code can be written as:

```
hisat2-build Homo_sapiens.GRCh38.dna.alt.fa human_index
```
The first _.fa_ file explains the reference genome that we provide as input and the second option for index. This is the same name that we actually apply for running hisat2 and the files with .ht2 will be displayed in the directory.

### Extracting splice sites from a GTF annotation file:

