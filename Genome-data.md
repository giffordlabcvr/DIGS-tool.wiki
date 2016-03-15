**The target genomes directory**

The DIGS tool is designed for use with locally stored, FASTA formatted sequence data. Target sequence data should be stored in a directory tree with five levels, as shown below. The path to this directory is set using the ‘$DIGS_GENOMES’ environment variable. 

The top two directory levels can be named anything. However, the bottom three levels should contain directories with names pertaining to the organism name (Latin binomial with underscore – e.g. Homo_sapiens), data type and version of the sequence data files they contain*.

BLAST requires that FASTA files are indexed for similarity searches using the 'makeblastdb' program that is distributed with the BLAST+ package. This can be time-consuming when screening many separate files. The pipeline.pl script includes an option to automatically format target FASTA files for use with BLAST+ (note that for this to work, these files MUST be labeled with the appropriate file extensions (.fa, .fas, or .fasta). To run this utility, execute the pipeline.pl script as follows:

```
./pipeline –m=7
```

Users seeking more control over the process may prefer to format files manually using the 'makeblastdb' program.

**Structure of the target genomes directory**

&nbsp;

[[images/TargetFileDirectory.png]]
