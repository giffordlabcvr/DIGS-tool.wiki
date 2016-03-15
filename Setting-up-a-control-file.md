**2.5  Creating a control file and executing screening**


The DIGS control file contains parameters for executing bidirectional BLAST and for retrieving sequence data from screening databases. 

Control files are structured as NEXUS style blocks (defined below) delineated by BEGIN and ENDBLOCK tokens. An annotated example of a DIGS control file is shown in Figure 5.  Not all parameters will need to be defined for every screen. 

```
Begin SCREENDB;
    db_name=[your screening database name];
    mysql_server=[localhost];
    mysql_username=[your username];
    mysql_password=[your password];
ENDBLOCK;

BEGIN SCREENSETS;
    query_aa_fasta=[path to file with amino acid probes];
    reference_aa_fasta=[path to file with amino acid references];
    output_path=[path to output folder];
    bit_score_min_tblastn=100;
    seq_length_minimum=100;
    redundancy_mode=2;
    threadhit_probe_buffer=100;
    threadhit_gap_buffer=100;
    threadhit_max_gap=100;
ENDBLOCK;

BEGIN TARGETS;
Mammals/Mus_musculus/complete/goldenpath_mm10  # Example path to a target genome
ENDBLOCK;
```

*2.5.1  SCREENDB block*

Block used to define the DB connection details. These include the name of the screening database, and three parameters for connecting to MySQL; (i) server, (ii) user and (iii) password. The user should have CREATE, DROP, SELECT, ALTER, and DELETE privileges


<i> 2.5.2  SCREENSETS block </i>

This bock is used to set parameters for bidirectional BLAST. These include the paths to probe and reference libraries, thresholds for BLAST significance, and settings for consolidating multiple BLAST hits into single hits (see below). 

BLAST emphasizes local sequence similarity, and will often fragment a matching region of sequence into several contiguous hits. In addition, searches using similar probes will often result in redundant BLAST hits.  The DIGS tool can be configured to deal with these contingencies using settings in the ‘SCREENSETS’ block that determine how DIGS deals with overlapping and contiguous hits.

The most straightforward option is to ignore redundancy and capture every hit (redundancy_mode = 1). This will suffice when there is no similarity between distinct probe sequences. Under this setting no other hit processing parameters need be specified. 

In cases where one or more probe sequences share sequence similarity, set the redundancy_mode variable to 2 or 3. 

•	Mode 2: hits to probes that have the same gene name considered equivalent. 
•	Mode 3, only hits arising from the same probe will be considered equivalent 

These redundancy modes allow hits to be improved by subsequent overlapping matches to the same region, contiguous hits to be consolidated into larger, more representative matches (see Figure 4). If using either one of these redundancy modes, it is also necessary to define rules/limits for how DIGS determines if a pair of adjacent/overlapping hits indicate one larger match, or two separate, but adjacent matches (e.g. a tandem repeat - see Figure 4.

**2.4.3.  TARGETS block**

The targets block should contains the paths to the target files in a directory hierarchy as shown on [this page](https://github.com/giffordlabcvr/DIGS-tool/wiki/Creating-a-target-genome-directory). The DIGS tools will include every FASTA file below the specified path as a target.

For example, if only the top two levels are specified, as follows:

```
BEGIN TARGETS;
Mammals/Mus_musculus/Homo_sapiens
ENDBLOCK;
```

All versions of the Homo sapiens genome stored under that path would be included. To screen an individual file, write the complete path to the file.

