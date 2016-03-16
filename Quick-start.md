**Quick start**

Steps involved in installing the DIGS tool and using it to perform DIGS:

```
  1. Install and configure DIGS 

     - Download the DIGS tool
     - Install PERL, BLAST, and MySQL
     - Set $DIGS_HOME and $DIGS_GENOMES environment variables
     - Install Perl DBI.pm if not installed
     - Create a MySQL user for DIGS

  2. Create reference sequence library and set up target sequence databases

  3. Create control file for a DIGS project

  4. Run the DIGS screen based on the control file

  5. Interrogate the output of DIGS 

  6. Update reference libraries and repeat steps 4+5 using updated information 

```


**Step 1** and its sub-components are one-offs associated with initial set-up of the DIGS tool. 

**Steps 2-3** refer to the set-up of individual DIGS projects, and will need to be repeated for each distinct screen.

**Steps 4-6** encapsulate the actual DIGS process. **Step 5** can entail analysis within the screening database (i.e. using SQL), but may also entail the analysis of DIGS output in external programs (e.g. phylogeny packages, statistical analysis programs). Iterating on a DIGS project (**Step 6**) is optional. However, it is anticipated that many DIGS projects will be heuristic in nature, and these will commonly require iteration.