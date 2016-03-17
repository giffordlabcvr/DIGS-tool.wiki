**Database-Integrated Genome Screening**

Similarity searches enable researchers to survey the immense landscape of sequence diversity and selectively recover similar – thus potentially related – sequences. In database-integrated genome-screening (DIGS), the output of similarity search-based genome 'screens' is captured in a relational database. This facilitates the implementation of automated screens that can be performed on a large scale, and allows for the interrogation and manipulation of output data using structured query language (SQL).

The DIGS tool uses the *basic local alignment search tool* ([BLAST](http://blast.ncbi.nlm.nih.gov/Blast.cgi)) to perform sequence similarity searches. BLAST takes a nucleotide or polypeptide sequence as query input and efficiently searches target databases for similar sequences. Results are reported in the form of a ranked list of ‘hits’, each associated with a statistical significance. 

[[images/DIGS-screen.png]]

**Screening based on 'paired BLAST'**. The DIGS tool utilizes a screening approach based on two rounds of BLAST, a strategy we refer to here as 'paired BLAST'. In the first round, query sequences selected from the reference sequence library (the 'probes') are used to search target databases. In the second, sequence ‘hits’ identified by screening are extracted from genomes and assigned a genotype by BLAST comparison to the reference sequence set. This second step is included because probe sequences may cross-match to a wide range of homologous sequences in the initial BLAST screen. For example, consider a gene that has two paralogs, ‘X’ and ‘Y’.  Screening with a probe of type X may yield hits to both X and Y. Comparing each of these ‘hits’ to a library of representative reference sequences in the second BLAST step allows users to discriminate between which hits are more like X’s and which are more like Y’s.

**DIGS workflows**
	
The DIGS tool is designed to support exploratory, comparative analyses of genomes. These projects have a fundamentally heuristic nature, and consequently will commonly require iteration. An iterative DIGS workflow can be conceptually divided into two stages. In the first stage, paired BLAST screening is performed are performed. In the second, information recovered via screening  is examined, either via the screening database (i.e. using structured query language (SQL)), or using external applications (e.g. phylogenetic packages). After further characterization in line with the objectives of the investigation, new information can  be incorporated into reference libraries and/or screening databases, and used to perform more powerful screens. 

In the [endogenous viral element (EVE)](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001191)-based example shown below, characterization entails inferring the evolutionary relationships of newly identified EVEs to exogenous viruses and to previously characterized EVEs. Once novel EVEs have been characterized in this way, they are incorporated into the reference library. In the next iteration, the project will be updated to reflect these changes, with newly characterized sequences included as references and (optionally) as probes. 

[[images/EVE-example.png]]

The overall procedure can henceforth be reconfigured and reiterated as required, and can also be be elaborated, both by incorporating additional information into ancillary database tables (e.g. describing characteristics of the species whose genomes are being screened, or of the reference sequences being used in screening), and by developing project specific analysis modules.


