*2.6.1  The DIGS screening database*

The DIGS framework uses a MySQL screening database to capture data from bidirectional BLAST. The screening database schema is summarized in the figure and table below.

Screening databases can be 'archived' as a single file using the 'mysqldump program (part of MySQL distribution). For example to backup a single database:

```
mysqldump -u root -p[root_password] [database_name] > dumpfilename.sql
```

Databases can be restored as follows:

```
mysql -u root -p[root_password] [database_name] < dumpfilename.sql
```

[[images/ScreeningDBschema.png]]

| **Field** | **Type** | **Description** |
|---|---|---|
| **Status table** |  | Documents which BLAST searches have been performed |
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
| **BLAST results table** |  | Captures results of 1st BLAST search | 
| Record_ID | INT | Automatically incremented primary key |
| Organism | VARCHAR | Organism name (Latin binomial) |
| Data_type | VARCHAR | Genome data type |
| Version | VARCHAR | Genome build version details |
| Target_name | VARCHAR | Name of genome data file containing the BLAST hit |
| Probe_name | VARCHAR | Name of probe sequence |
| Probe_gene | VARCHAR | Name of probe gene |
| Probe_type | VARCHAR | Type of probe sequence (amino acid or nucleotide) |
| Scaffold | VARCHAR | Name of scaffold/contig/chromosome containing the BLAST hit |
| Hit_length | INT | Len Length of the BLAST hit alignment |
| Orientation | ENUM | Orientation of the BLAST hit relative to the probe |
| Subject_start | INT | 5’ (start) position of BLAST hit within the scaffold |
| Subject_end | INT | 3’ (end) position of BLAST hit within the scaffold |
| Query_start | INT | 5’ (start) position of the BLAST hit within the probe sequence |
| Query_end | INT | 3’ (end) position of the BLAST hit within the probe sequence |
| Timestamp | TIMESTAMP | Timestamp of the table entry |
| **Extracted table** |  | Contains extracted sequences from 1st BLAST, and results of 2nd BLAST |
| Record_ID | INT | Automatically incremented primary key |
| BLAST_ID | INT | Record_ID of this hit in the BLAST_results table |
| Organism | VARCHAR | Organism name (Latin binomial) |
| Data_type | VARCHAR | Genome data type |
| Version | VARCHAR | Genome build version details |
| Target_name | VARCHAR | Name of genome data file containing BLAST hit |
| Scaffold | VARCHAR | Name of scaffold/contig/chromosome containing BLAST hit |
| Extract_start | INT | Start position of extracted sequence |
| Extract_end | INT | End position of extracted sequence |
| Sequence length | INT | Length of the extracted sequence |
| Sequence | TEXT | Text string of the extracted sequence | 
| Assigned_name | VARCHAR | Name of the best matching reference sequence from 2nd BLAST |
| Assigned_gene | VARCHAR | Gene annotation of the best matching reference sequence from 2nd BLAST |
| Bit_score | FLOAT | Bit score of the BLAST hit |
| Identity | FLOAT | Percentage identity of BLAST hit | 
| Coeff_e_value | FLOAT | Coefficient of the expect (e) value for the BLAST hit |
| Exp_e_value | INT | Exponent (base e) of the expect (e) value for the BLAST hit |
| Align_len | INT | Length of the BLAST hit alignment |
| Mismatches | INT | Number of mismatches in the BLAST hit alignment |
| Gap_openings | INT | Number of gap openings in the BLAST hit alignment |
| Orientation | ENUM | Orientation of the BLAST hit relative to the probe |
| Subject_start | INT | 5’ (start) position of BLAST hit within the reference sequence |
| Subject_end | INT | 3’ (end) position of BLAST hit within the reference sequence |
| Query_start | INT | 5’ (start) position of the BLAST hit within the probe sequence |
| Query_end | INT | 3’ (end) position of the BLAST hit within the probe sequence |
| Timestamp | TIMESTAMP | Timestamp of the table entry |


