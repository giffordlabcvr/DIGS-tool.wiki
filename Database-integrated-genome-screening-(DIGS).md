**SECTION  2.  DATABASE INTEGRATED GENOME SCREENING**

**2.1 Background**

Studying the structural and functional diversity of sequences in the context of their evolutionary relationships can often provide insights into biological phenomena. The basic local alignment search tool (BLAST) – a computer program that finds regions of local similarity between sequences - is a vital tool for this kind of research.

BLAST takes a sequence as query input, and efficiently searches target databases for similar sequences. Results are reported in the form of a ranked list of ‘hits’, each associated with a statistical significance. Dramatic advances in the capacity to read genomic DNA sequences mean that BLAST searches are an increasingly vital component of in silico research, because they enable researchers to survey the immense landscape of sequence diversity and selectively recover similar – thus potentially related – sequences.

One variation of the basic BLAST search strategy is ‘bidirectional BLAST’. In this approach, sequence hits from an initial BLAST search are extracted and compared to a reference sequence library. This second BLAST search serves to ‘genotype’ the hits identified by the first BLAST search. While such genotyping is fairly approximate, it can nevertheless provide useful additional information about sequence distribution and diversity.

Effectively implementing and managing a bidirectional BLAST-based ‘screen’ can be challenging. The database-integrated genome screening (DIGS) tool aims to provide a simple and adaptable framework for developing bioinformatic workflows that utilize bidirectional BLAST in combination with a relational database.


**2.2.  Database-integrated genome screening - overview**
	
The components of DIGS are summarized in Figure 1a. The DIGS workflow can be conceptually divided into two stages (Figure 1b). In the first stage, one or more bidirectional BLAST searches are performed, with results being captured in a relational database (the ‘screening database’). In the second stage, information recovered via bidirectional BLAST is examined, either via the screening database (i.e. using structured query language (SQL)), or using external applications (e.g. phylogenetic packages). 

The DIGS framework is designed to support an iterative workflow, wherein information recovered in stage two is incorporated into reference libraries and/or screening databases, and used to refine search results in the next iteration. Section 3 contains several worked examples designed to illustrate this principle.

The DIGS process is controlled via a PERL script, in the top-level of the DIGS directory, called ‘pipeline.pl’.

Sections 2.3 and 2.4 describe how to set up (i) target sequence databases, and (ii) a reference sequence library for use within the DIGS framework.

A short text file called a ‘control file‘ is used to coordinate DIGS screening. Section 2.5 describes how to create a DIGS control file and execute a bidirectional BLAST screen.

Section 2.6 describes approaches that can be used to examine the output of a DIGS process, and to develop iterative workflows.
