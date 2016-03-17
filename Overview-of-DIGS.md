**Genome screening *in silico* **

The Basic Local Alignment Search Tool ([BLAST](http://blast.ncbi.nlm.nih.gov/Blast.cgi))takes a sequence as query input and efficiently searches target databases for similar sequences. Results are reported in the form of a ranked list of ‘hits’, each associated with a statistical significance. Dramatic advances in the capacity to read genomic DNA sequences mean that BLAST searches are an increasingly vital component of in silico research, because they 



**Database-integrated genome screening**
	
The DIGS workflow can be conceptually divided into two stages. In the first stage, one or more bidirectional BLAST searches are performed, with results being captured in a relational database (the ‘screening database’). In the second stage, information recovered via bidirectional BLAST is examined, either via the screening database (i.e. using structured query language (SQL)), or using external applications (e.g. phylogenetic packages). 

The DIGS framework is designed to support an iterative workflow, wherein information recovered in stage two is incorporated into reference libraries and/or screening databases, and used to refine search results in the next iteration. Section 3 contains several worked examples designed to illustrate this principle.

The DIGS process is controlled via a PERL script, in the top-level of the DIGS directory, called ‘pipeline.pl’.

A short text file called a ‘control file‘ is used to coordinate DIGS screening. 