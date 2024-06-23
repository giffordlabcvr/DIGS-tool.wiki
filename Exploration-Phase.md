DIGS is a **project-based framework** in which investigations are centered around a **genome feature** of interest. Any genome feature can be investigated in principle, so long as it contains sufficient sequence conservation to be reliably detected in a similarity search.

The '**reference sequence library**' is a curated set of sequences relevant to the genome feature under investigation. Usually, this will consist of:

- A set of conserved DNA or polypeptide sequences derived from the genome feature of interest.

However, depending on the kind of investigation being performed, it may also contain:

- Sequences that do not derive from the genome feature under investigation, but can provide useful information about the locus in which it occurs.
- Sequences representing genome features that are not relevant to the investigation, but are sufficiently similar to them to generate 'false positive' matches.

Screening entails selecting particular sequences from the reference library for use as '**probes**' in a BLAST search of a specific '**target database**'.

Sequences that match to the query ('**hits**') can then be extracted and **classified**. A convenient way of rapidly classifying or 'genotyping' hits is via BLAST-based comparison to the reference library, as indicated in the illustration below.

[[images/exploration-phase.jpg]]

> **Schematic representation of the <u>exploration</u> phase of a DIGS-based investigation**.
> 
> Here, the genome features being investigated are a set of related genes. In **step (1)** a sequence from the reference library is selected and used as a 'probe' or 'query' in a BLAST-based search of a chosen target database. In **step (2)**, sequences identified in this search are extracted and classified via BLAST-based comparison to the reference library. These searches provide a way to effectively 'delve in' to genomic databanks and recover related sequences and as such, they provide a means to survey unmapped regions of the genomic 'landscape'.

