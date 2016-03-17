**Control file parameters for the DIGS tool**

| Parameter | Definition |
|---|---|
| SCREENDB BLOCK |  |
| db_name | Name of the a screening database for this screening run |
| mysql_server: | MySQL server to use (e.g. 'localhost' if using local database) |
| mysql_username | Name of user with CREATE, DROP, SELECT, ALTER, DELETE privileges |
| mysql_password: | Password of the above user |
| SCREENSETS BLOCK |  |
| query_aa_fasta* | Path to file with amino acid probe sequences |
| query_na_fasta* | Path to file with nucleic acid probe sequences |
| reference_aa_fasta ** | Path to file with amino acid reference sequences |
| reference_na_fasta ** | Path to file with nucleic acid reference sequences |
| bit_score_min_tblastn* | Minimum bit score of tBLASTn hit to extract |
| bit_score_min_blastn** | Minimum bit score of BLASTn hit to extract |
| seq_length_minimum | Minimum length of sequence to extract |
| redundancy mode | A flag for setting how overlapping sequence hits are handled |
| threadhit_max_gap | Maximum gap between two hits that will be considered for consolidation |
| threadhit_gap_buffer |  |
| threadhit_probe_buffer |  |


Footnote: * Only required for screens utilizing protein sequences. ** Only required for screens utilizing nucleotide sequences.


**Some common FTP sources for genome sequence data**

| Name | URL |
|---|---|
|NCBI genomes |	ftp://bio-mirror.net/biomirror/ncbigenomes/ |
| Broad Institute genomes | http://www.broadinstitute.org/ftp/pub/assemblies/ |
| Ensembl genomes	| ftp://ftp.ensembl.org/pub/release-67/fasta/ |
| UCSC Goldenpath	| http://hgdownload.soe.ucsc.edu/goldenPath/ |

















