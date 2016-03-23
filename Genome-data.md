**Genome data for DIGS**

The DIGS tool is designed for use with locally stored, FASTA formatted sequence data. Genome data should be stored in a directory tree with a specific structure. The path to this directory should be specified using the ‘$DIGS_GENOMES’ environment variable.  

[[images/TargetFileDirectory.png]]

In the above example, the file 'ChrX.fa' would be under the path:
```
$DIGS_GENOMES/Mammals/Homo_sapiens/Complete/ncbi_37.3_june_11/ChrX.fa
```

The 'target genomes directory' should have five levels, as illustrated above. The top two directory levels can be named anything. However, the bottom three levels should contain directories with names pertaining to the organism name (Latin binomial with underscore – e.g. Homo_sapiens), data type and version of the sequence data files they contain*.

BLAST requires that FASTA files are indexed for similarity searches using the 'makeblastdb' program that is distributed with the BLAST+ package. Because this can be time-consuming when screening many separate files, the pipeline.pl script includes an option to automatically format target FASTA files. Note that for this to work properly, FASTA files MUST be labeled with the appropriate file extensions (.fa, .fas, or .fasta).

To run the DIGS tool's genome formatting utility, execute the pipeline.pl script as follows:

```
./pipeline –m=7
```


