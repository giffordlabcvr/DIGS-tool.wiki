**2.3  The target genomes directory**

The DIGS tool is designed for use with locally stored, FASTA formatted sequence data. Target sequence data should be stored in a directory tree with five levels, as shown below. The path to this directory is set using the  ‘$genome_use_path’ variable in the pipeline.pl script. 

Target databases should comprise FASTA formatted sequence files. The top two directory levels can be named anything. However, the bottom three levels should contain directories with names pertaining to the organism name (Latin binomial with underscore – e.g. Homo_sapiens), data type and version of the sequence data files they contain*. 


[[images/TargetFileDirectory.png]]

The pipeline.pl script includes an option to automatically format unformatted target files for use with BLAST+ when executed (note that these files MUST be labeled with the appropriate file extensions (.fa, .fas, or .fasta). Users seeking more control over the process may choose to format files manually using the makeblastdb program that is distributed with the BLAST+ package.


**Table 1.  Some common FTP sources for genome sequence data**

| Name | URL |
|---|---|
|NCBI genomes |	ftp://bio-mirror.net/biomirror/ncbigenomes/ |
| Broad Institute genomes | http://www.broadinstitute.org/ftp/pub/assemblies/ |
| Ensembl genomes	| ftp://ftp.ensembl.org/pub/release-67/fasta/ |
| UCSC Goldenpath	| http://hgdownload.soe.ucsc.edu/goldenPath/ |
