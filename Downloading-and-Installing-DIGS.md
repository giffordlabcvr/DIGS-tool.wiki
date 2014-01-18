**STEP 1: set essential paths and variables**

These instructions assume that PERL is installed locally, and that the
user's intention is to screen a set of FASTA files containing genome contigs
or assembled chromosomes. 

These instructions also assume that the user is reasonably familiar with a
linux/unix programming environment.

The PIPELINE screening framework is controlled using the 'pipeline.pl' script
You must initially set a small number of paths and variables in the header
section of 'pipeline.pl' before it can be used.

These variables are specific to your local BLAST and MySQL setup, as follows:

$mysql_server:   MySQL server to use (e.g. 'localhost' if using local database) 
$mysql_username: Name of user with CREATE, DROP, SELECT, ALTER, DELETE privileges
$mysql_password: Password of the above user

If the BLAST+ executables are installed in your local path you do not need
to set a path for BLAST.

If you want to run blast executables from another directory (e.g. a subdirectory
of this directory, set the path to that directory under '$blast_bin_path'.

# NOTE The BLAST+ executables can be obtained from the following URL:
# blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download
# ...as of 10th December 2013.

Finally, the path to the top level of a genome data directory structured as 
described below should be set under the environment variable $GENOMES:

(i.e. open ~/.bash_profile and add the following line :

export GENOMES=full path to your genomes directory here;



