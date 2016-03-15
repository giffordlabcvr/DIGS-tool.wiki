**2.1 Background**

Studying the structural and functional diversity of sequences in the context of their evolutionary relationships can often provide insights into biological phenomena. The basic local alignment search tool (BLAST) – a computer program that finds regions of local similarity between sequences - is a vital tool for this kind of research.

BLAST takes a sequence as query input, and efficiently searches target databases for similar sequences. Results are reported in the form of a ranked list of ‘hits’, each associated with a statistical significance. Dramatic advances in the capacity to read genomic DNA sequences mean that BLAST searches are an increasingly vital component of in silico research, because they enable researchers to survey the immense landscape of sequence diversity and selectively recover similar – thus potentially related – sequences.

One variation of the basic BLAST search strategy is ‘bidirectional BLAST’. In this approach, sequence hits from an initial BLAST search are extracted and compared to a reference sequence library. This second BLAST search serves to ‘genotype’ the hits identified by the first BLAST search. While such genotyping is fairly approximate, it can nevertheless provide useful additional information about sequence distribution and diversity.

Effectively implementing and managing a bidirectional BLAST-based ‘screen’ can be challenging. The database-integrated genome screening (DIGS) tool aims to provide a simple and adaptable framework for developing bioinformatic workflows that utilize bidirectional BLAST in combination with a relational database.

[[images/ExploringGenomicLandscape.png]]
