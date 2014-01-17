**Overview**

This package comprises a framework - implemented in PERL - for performing
so-called 'reciprocal' or 'bi-directional' similarity search-based
screening of biological sequence databases.

In a reciprocal similarity search-based screening, a set of 'probe'
sequences are used to search one or more 'target' sequence files (typically
large files, such as chromosome assemblies, or collections of whole genome
shotgun (WGS) contigs). Sequences in target files that disclose
above-threshold similarity to probes are extracted and 'genotyped' in a
second similarity search, wherein they are compared to a set of 'reference'
sequences representing genetic diversity among the sequences under
investigation.

The database-guided genome screening (DIGS) tool uses the BLAST+ program
suite to perform sequence similarity searches, and captures data in MySQL
database tables.

It requires PERL 5.8 or higher, with the PERL DBI (database interface)
module installed, and is designed for use with locally stored genome data.