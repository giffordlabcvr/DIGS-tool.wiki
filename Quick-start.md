**Quick start**

The list below breaks down the steps involved in moving from program set-up to active screening. 

```
  1. Install and configure DIGS 

     - Download the DIGS tool
     - Install PERL, BLAST, and MySQL
     - Set $DIGS_HOME and $DIGS_GENOMES environment variables
     - Install Perl DBI.pm if not installed
     - Create a MySQL user for DIGS

  2. Create reference sequence library and set up target sequence databases

  3. Create control file and screening database

  4. Run bidirectional BLAST

  5. Examine results of bidirectional BLAST

  6. Update reference libraries and repeat steps 4+5 using updated information 

```


Step 1 and its sub-components are one-offs associated with initial set-up of the DIGS framework. 

Steps 2-3 refer to the set-up of an individual DIGS screen, and will need to be repeated for each distinct screen.

Steps 4-6 encapsulate the actual DIGS process. Step 6 is optional, but since many DIGS projects are heuristic in nature, they commonly require iteration.