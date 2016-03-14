[[images/Probe+ReferenceFormat.png]]

**2.4  Creating a reference sequence library and probe set for bidirectional BLAST**


Bidirectional BLAST requires a library of sequences to provide (i) probes for the first BLAST step, and (ii) the basis for ‘genotyping’ sequences in the second BLAST step. 

DIGS uses a simple rule to capture data from the headers of FASTA-formatted reference (and probe) sequences; headers should be structured so as to define two hierarchical name elements; ‘name’ and ‘gene_name’, separated by an underscore. In the example shown in Figure 4 these are a virus name and a gene name. Other two-level hierarchical naming schemes (e.g. species-gene name, gene-subdomain) can also be used, providing the same scheme is used consistently throughout a given library and/or screening database.

After ensuring that all sequences have suitable headers, save the reference sequence file in an appropriate location.

Select a subset of reference sequences to use as probes. The entire reference library can be used - in which case there is no need to create a separate file – but it is often sufficient to use only a subset of sequences from the reference sequence library, in which case, a separate file containing this subset should be created. 

The worked examples (see section 3) distributed with the DIGS program include sample reference sequence and probe sequence files.

NOTE: DIGS can utilize protein or nucleotide sequences, but they should be kept in distinct files, and separate screens using distinct control file parameters should be performed for each. 
