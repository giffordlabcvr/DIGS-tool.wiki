*2.6.1  The DIGS screening database*

The DIGS framework uses a MySQL screening database to capture data from bidirectional BLAST. The screening database schema is summarized below.

[[images/ScreeningDBschema.png]]


| *Field* | *Type* | *Description* |
|---|---|---|
| Status table |  | Documents which BLAST searches have been performed |
| Record_ID | INT | Automatically incremented primary key |
| Probe_ID | VARCHAR | Unique identifier for probe used in the BLAST search |
| Probe_name | VARCHAR | Name of probe sequence used in the BLAST search |
| Probe_gene | VARCHAR | Name of probe gene used in the BLAST search |
| Genome_ID | VARCHAR | Unique identifier for a set of target sequence files |
| Organism | VARCHAR | Name of the organism (Latin binomial) BLAST searched |
| Data_type | VARCHAR | Data type of the genome file that was BLAST searched |
| Version | VARCHAR | Version details of the genome file that was BLAST searched |
| Target_name | VARCHAR | Name of genome file that was BLAST searched |
| Timestamp | | TIMESTAMP | Timestamp of the table entry |


Exploratory screening is a dynamic discovery process, and it is likely that early screening databases will be superseded by later ones that incorporate more refined probe sets and reference sequence libraries. It may take several attempts to configure a pipeline to work to the intended purpose.  The pipeline.pl script contains utility functions for flushing and deleting databases. Execute pipeline.pl as follows to flush data in the screening database specified in a control file.

```
./pipeline –m=4 –i=[path to control file]
```

To delete a screening database, execute pipeline.pl as follows:

```
./pipeline –m=5 –i=[path to control file]
```


This will drop (delete) the screening database specified in the control file.

The DIGS tool incorporates a variety of features designed to expedite the interrogation of data derived from BLAST-based screening. Section 3 includes worked examples designed to illustrate each of these approaches.
