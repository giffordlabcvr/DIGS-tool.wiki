**Sequence similarity search-based strategies for exploring genomic 'dark matter'**

DNA sequencing has advanced dramatically over recent years, leading to exponential increases in the volume of sequence data available for analysis. There are consequently unprecedented opportunities to generate new discoveries by mining these data *in silico*. One way that genome data can be mined is by using 'sequence similarity search' tools in combination with strategically chosen reference datasets. Comparative, bioinformatic analysis of sequences recovered using these approaches can drive discovery and provide far-reaching insights into biological phenomena.

Similarity searches - such as those implemented in the Basic Local Alignment Search Tool ([BLAST](http://blast.ncbi.nlm.nih.gov/Blast.cgi)) enable researchers to survey the immense landscape of sequence diversity and selectively recover similar – thus potentially related – sequences.

**Using sequence similarity searches and strategically chosen reference datasets to explore the genomic landscape.**

[[images/ExploringGenomicLandscape.png]]

The figure above illustrates the general principles of screening-based approaches to exploring genomic 'dark matter', drawing a comparison with approaches used in the past to characterize biological diversity. 

**Why use the DIGS tool?**

Effectively implementing and managing a bidirectional BLAST-based ‘screen’ can be challenging. The database-integrated genome screening (DIGS) tool aims to provide a simple and adaptable framework for developing bioinformatic workflows that utilize bidirectional BLAST in combination with a relational database.