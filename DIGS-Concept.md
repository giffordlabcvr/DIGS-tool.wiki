In database-integrated genome-screening (DIGS), the output of similarity search-based genome 'screens' is captured in a relational database. This facilitates the implementation of automated screens that can be performed on a large scale, and allows for the interrogation and manipulation of output data using structured query language (SQL).



The Database-Integrated Genome-Screening (DIGS) tool aims to provide a robust and extensible framework for systematic, BLAST-based in silico screens of molecular sequence databases and for interrogating the resulting data. The DIGS tool uses the *basic local alignment search tool* ([BLAST](http://blast.ncbi.nlm.nih.gov/Blast.cgi)) to perform sequence similarity searches. 



[[images/DIGS-screen.png]]

The DIGS tool utilizes a screening approach based on two rounds of BLAST, a strategy we refer to as 'paired BLAST'. In the first round, query sequences selected from the reference sequence library (the 'probes') are used to search target databases. In the second, sequence ‘hits’ identified by screening are extracted from genomes and assigned a genotype by BLAST comparison to the reference sequence set.

The second BLAST step is included because probe sequences can often cross-match to a wide range of homologous sequences in the initial BLAST screen. For example, consider a gene that has two paralogs, ‘X’ and ‘Y’.  Screening with a probe of type X may yield hits to both X and Y. Comparing hits to a library of representative reference sequences in the second BLAST step provides an efficient means for users to discriminate which hits are more like X’s and which are more like Y’s.


[[images/DIGS-screen-generic.png]]

### Input Data Components

1. **Target Database (TDb):** A collection of whole genome sequence or transcriptome assemblies serving as the target for similarity searches.
2. **Query Sequences (Probes):** Input sequences for similarity searches of the Target Database.
3. **Reference Sequence Library (RSL):** Represents the genetic diversity associated with the genome feature(s) under investigation.


