**The Database-Integrated Genome Screening (DIGS) Tool**
------------------------------------------------------

The database-integrated genome screening (DIGS) tool is a framework for performing automated in silico screening of whole genome sequence data. A PERL program is used to coordinate screening. Bidirectional BLAST similarity searches of target genome databases are performed, and output is captured in a MySQL database. 

**CONTENTS**

| ~ * ~ * ~ * ~ Section Number ~ * ~ * ~ * ~ | * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~  Section Name  ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * |
|---|---|
|||	
|   **1.** | <b> [[Installation and Setup]] </b> |
| 1.1 |	[Downloading the DIGS tool](https://github.com/robjgiff/DIGS-tool/wiki/Installation-and-Setup) |
| 1.2 | [Prerequisites: PERL, BLAST and MySQL](https://github.com/robjgiff/DIGS-tool/wiki/Installation-and-Setup) |
| *1.2.1* | <i> [PERL](https://github.com/robjgiff/DIGS-tool/wiki/Installation-and-Setup) </i> |
| *1.2.2* | <i> [BLAST](https://github.com/robjgiff/DIGS-tool/wiki/Installation-and-Setup) </i> |
| *1.2.3* | <i> [MySQL server](https://github.com/robjgiff/DIGS-tool/wiki/Installation-and-Setup) </i> |
| 1.2.4 | <i> [MySQL GUI client](https://github.com/robjgiff/DIGS-tool/wiki/Installation-and-Setup) </i> |
| 1.3 | [Quick start overview](https://github.com/robjgiff/DIGS-tool/wiki/Installation-and-Setup) |
|||
| **2.** | <b> [[Database-integrated genome screening (DIGS)]] </b> |
| 2.1 | [Background](https://github.com/robjgiff/DIGS-tool/wiki/Database-integrated-genome-screening-%28DIGS%29) |
| 2.2 | [Database-integrated genome screening - overview](https://github.com/robjgiff/DIGS-tool/wiki/Database-integrated-genome-screening-%28DIGS%29) |
| 2.3 | [[Creating a target genome directory]] |
| 2.4 | [[Creating a reference sequence library & selecting probes]] |
| 2.5 | [[Setting up a control file and executing BLAST screening]] |
| *2.5.1* | <i> [SCREENDB block](https://github.com/robjgiff/DIGS-tool/wiki/Setting-up-a-control-file-and-executing-BLAST-screening) </i> |
| *2.5.2* | <i> [SCREENSET block](https://github.com/robjgiff/DIGS-tool/wiki/Setting-up-a-control-file-and-executing-BLAST-screening) </i> |
| *2.5.3* | <i> [TARGETS block](https://github.com/robjgiff/DIGS-tool/wiki/Setting-up-a-control-file-and-executing-BLAST-screening) </i> |
| *2.5.4* | <i> [SCREENSQL block](https://github.com/robjgiff/DIGS-tool/wiki/Setting-up-a-control-file-and-executing-BLAST-screening) </i> |
| *2.5.5* | <i> [Running a screen](https://github.com/robjgiff/DIGS-tool/wiki/Setting-up-a-control-file-and-executing-BLAST-screening) </i> |
| 2.6 |   [[Analyzing DIGS output and creating workflows]] |
| *2.6.1* | [The DIGS screening database](https://github.com/robjgiff/DIGS-tool/wiki/Analyzing-DIGS-output-and-creating-workflows) |
| *2.6.2* | [Interrogation of the screening database](https://github.com/robjgiff/DIGS-tool/wiki/Analyzing-DIGS-output-and-creating-workflows) |
| *2.6.3* | [Linking to external applications](https://github.com/robjgiff/DIGS-tool/wiki/Analyzing-DIGS-output-and-creating-workflows) |
|||
| **3** | <b> [[Worked examples]] </b> |
| 3.1 | 1.  [[Screening for remote homologs using protein probes]] |
| 3.2 | 2.  [[Screening using nucleotide probes]] |
| 3.3 | 3.  [[Incorporating external data into a BLAST screen]] |
| 3.4 | 4.  [[Screening using a GLUE-formatted library]] |	

