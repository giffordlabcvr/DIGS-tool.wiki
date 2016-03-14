**User Guide for the Database-Integrated Genome Screening (DIGS) Tool, Version 1.0**
------------------------------------------------------------------------------------

**Robert J. Gifford**

<i> **MRC-University of Glasgow Centre for Virus Research** </i>

**BACKGROUND**

### **Database-integrated genome-screening (DIGS)**

Much of the content of genomes consists of poorly characterised '**dark matter**', such as [transposons](https://www.broadinstitute.org/education/glossary/transposable-elements), [pseudogenes](http://pseudogene.org/background.php), [endogenous viral elements (EVEs)](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001191) and obscure [non-coding DNA elements](http://www.pbs.org/newshour/rundown/junk-dna/). These sequences, even when non-functional, contain a wealth of **useful biological information** that can be explored by using [sequence similarity searches](http://www.ebi.ac.uk/Tools/sss/) in combination with strategically chosen reference sequence datasets.

In **database-integrated genome-screening (DIGS)**, the output of sequence similarity search-based genome 'screens' is captured in a [relational database](https://docs.oracle.com/javase/tutorial/jdbc/overview/database.html). This facilitates the implementation of automated screens that can be performed on a large scale. In addition, it allows for the interrogation and manipulation of output data using [structured query language (SQL)](http://www.w3schools.com/sql/sql_intro.asp), and provides all the benefits of a relational database management system (RDBMS) with respect to features such as data recoverability, multi-user support and network access.

### **The DIGS tool**

The DIGS tool provides a computational framework for implementing DIGS. The tool is written in [PERL](https://www.perl.org/). It uses the [Basic Local Alignment Search Tool (BLAST)](http://blast.ncbi.nlm.nih.gov/Blast.cgi) to perform sequence similarity searches, and the [MySQL](https://www.mysql.com/) RDBMS to capture results and track progress.

I originally created the DIGS tool for my own research in the area of ‘[paleovirology](http://bioinformatics.cvr.ac.uk/paleovirology/site/html/posts/2013-04-15_what_is_paleovirology.html)’, and I have primarily used it to screen genome sequence databases for sequences derived from viruses. However, I expect it may have broader utility, and it has been developed with aim of saving others the effort of creating a similar system. 


**How to use this guide**

This guide presumes some basic familiarity with BLAST and command line programs. I suggest reading the introduction and installation pages first, and installing programs as necessary. At least a skim reading of section 2 is recommendable before attempting one of the worked examples in section 3.  The worked examples should provide a level of familiarity that allows the user to set up their own screening procedure - in parallel with a more careful reading of section 2. 

**DISCLAIMER**

This program probably contains bugs, both apparent and less apparent ones. I do not accept responsibility for any problems that arise from use of this software. Use entirely at your own risk.  

