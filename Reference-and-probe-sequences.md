**Creating a reference sequence library and probe set for bidirectional BLAST**

DIGS requires a library of FASTA-formatted sequences to provide (i) **probes** for the first BLAST step, and (ii) **reference sequences** for ‘genotyping’ sequences in the second BLAST step. 

[[images/FASTA-format.png]]

The DIGS tool uses a simple rule to capture data from the headers of FASTA-formatted reference (and probe) sequences; headers should be structured so as to define two hierarchical name elements; ‘name’ and ‘gene_name’, separated by an underscore. In the example shown above these are a virus name and a gene name. Other two-level hierarchical naming schemes (e.g. species-gene name, gene-subdomain) can also be used, providing the same scheme is used consistently throughout a given library and/or screening database. Reference sequences should be stored in a file, the path of which will be specified in the DIGS [control file](https://github.com/giffordlabcvr/DIGS-tool/wiki/Setting-up-a-control-file).

A subset of reference sequences should be selected as probes. The entire reference library can be used - in which case there is no need to create a separate file – but it is often sufficient to use only a subset of sequences from the reference sequence library, in which case, a separate file containing this subset should be created. 

**NOTE:** DIGS can utilize polypeptide or nucleotide sequences, but they should be kept in distinct files, and separate screens using distinct control file parameters should be performed for each. 
