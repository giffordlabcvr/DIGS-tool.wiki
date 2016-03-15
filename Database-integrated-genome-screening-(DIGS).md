**Background**

Studying the structural and functional diversity of sequences in the context of their evolutionary relationships can often provide insights into biological phenomena. The basic local alignment search tool (BLAST) – a computer program that finds regions of local similarity between sequences - is a vital tool for this kind of research.

BLAST takes a sequence as query input, and efficiently searches target databases for similar sequences. Results are reported in the form of a ranked list of ‘hits’, each associated with a statistical significance. Dramatic advances in the capacity to read genomic DNA sequences mean that BLAST searches are an increasingly vital component of in silico research, because they enable researchers to survey the immense landscape of sequence diversity and selectively recover similar – thus potentially related – sequences.

**Using sequence similarity searches and strategically chosen reference datasets to explore the genomic landscape.**

[[images/ExploringGenomicLandscape.png]]

The figure above illustrates the general principles of screening-based approaches to exploring genomic 'dark matter', drawing a comparison between the approaches by contemporary scientists to explore genomic diversity, and those used by explorers and naturalists to characterize biological diversity in unfamiliar lands. 

**Why use the DIGS tool?**

Effectively implementing and managing a bidirectional BLAST-based ‘screen’ can be challenging. The database-integrated genome screening (DIGS) tool aims to provide a simple and adaptable framework for developing bioinformatic workflows that utilize bidirectional BLAST in combination with a relational database.