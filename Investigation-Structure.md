### Input Data Components

1. **Target Database (TDb):** A collection of whole genome sequence or transcriptome assemblies serving as the target for similarity searches.
2. **Query Sequences (Probes):** Input sequences for similarity searches of the Target Database.
3. **Reference Sequence Library (RSL):** Represents the genetic diversity associated with the genome feature(s) under investigation.

### Structure of a Screening-based Investigation

Comparative studies using database-integrated genome screening (DIGS) entail separate 'exploration' and 'analysis' phases, with each of these phases being split into two component parts as follows:

- **Exploration**: (1) Setting up and (2) running a similarity search-based screen.
- **Analysis**: (3) Inspecting screening output via a relational database, and (4) performing comparative analysis of exported sequence data.

[[images/overview-phases.jpg]]

As shown above, this process is usually iterative - at least to some degree - since analysis of screening results often reveals new information that can be used to design more informative or comprehensive screens.

