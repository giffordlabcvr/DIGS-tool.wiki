**2.2.  Database-integrated genome screening - overview**
	
The components of DIGS are summarized in Figure 1a. The DIGS workflow can be conceptually divided into two stages (Figure 1b). In the first stage, one or more bidirectional BLAST searches are performed, with results being captured in a relational database (the ‘screening database’). In the second stage, information recovered via bidirectional BLAST is examined, either via the screening database (i.e. using structured query language (SQL)), or using external applications (e.g. phylogenetic packages). 

The DIGS framework is designed to support an iterative workflow, wherein information recovered in stage two is incorporated into reference libraries and/or screening databases, and used to refine search results in the next iteration. Section 3 contains several worked examples designed to illustrate this principle.

The DIGS process is controlled via a PERL script, in the top-level of the DIGS directory, called ‘pipeline.pl’.

Sections 2.3 and 2.4 describe how to set up (i) target sequence databases, and (ii) a reference sequence library for use within the DIGS framework.

A short text file called a ‘control file‘ is used to coordinate DIGS screening. Section 2.5 describes how to create a DIGS control file and execute a bidirectional BLAST screen.

Section 2.6 describes approaches that can be used to examine the output of a DIGS process, and to develop iterative workflows.