**Sequence similarity search-based strategies for exploring genomic 'dark matter'**

DNA sequencing has advanced dramatically over recent years, leading to exponential increases in the volume of sequence data available for analysis. There are consequently unprecedented opportunities to mine and extract value from these data to generate new discoveries. One way in which sequence data can be mined is by using sequence similarity searches in combination with strategically chosen reference datasets. Similarity searches - such as those implemented in the Basic Local Alignment Search Tool ([BLAST](http://blast.ncbi.nlm.nih.gov/Blast.cgi)) - enable investigators to screen databases for similar (and thus potentially related) sequences, and are thus a more-or-less essential component of many comparative studies of genes and genome, particularly when investigating genomic elements that are not extensively annotated in public sequence databases. 

BLAST takes a sequence as query input, and efficiently searches target databases for similar sequences. Results are reported in the form of a ranked list of ‘hits’, each associated with a statistical significance. Dramatic advances in the capacity to read genomic DNA sequences mean that BLAST searches are an increasingly vital component of in silico research, because they enable researchers to survey the immense landscape of sequence diversity and selectively recover similar – thus potentially related – sequences.

**Using sequence similarity searches and strategically chosen reference datasets to explore the genomic landscape.**

[[images/ExploringGenomicLandscape.png]]

The figure above illustrates the general principles of screening-based approaches to exploring genomic 'dark matter', drawing a comparison with approaches used in the past to characterize biological diversity. 

**Why use the DIGS tool?**

Effectively implementing and managing a bidirectional BLAST-based ‘screen’ can be challenging. The database-integrated genome screening (DIGS) tool aims to provide a simple and adaptable framework for developing bioinformatic workflows that utilize bidirectional BLAST in combination with a relational database.