To run the DIGS tool requires [PERL](https://www.perl.org/), [BLAST](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/) and [MySQL](https://dev.mysql.com/downloads/mysql/) (or a supported fork of MySQL such as MariaDB).

Steps involved in installing the DIGS tool and using it to perform DIGS are as follows:

1. **Install and configure DIGS**

1. **Create reference sequence library (RSL) and set up target database**

1. **Create a control file for a DIGS project**

1. **Run the DIGS screen based on the control file**

1. **Interrogate the output of DIGS**

1. **Update reference libraries and repeat steps 4+5 using updated information**

**Step 1** and its sub-components are one-offs associated with initial set-up of the DIGS tool. 

**Steps 2-3** refer to the set-up of individual DIGS projects, and will need to be repeated for each distinct screen.

**Steps 4-6** encapsulate the actual DIGS process. **Step 5** can entail analysis within the screening database (i.e. using [SQL](https://github.com/giffordlabcvr/DIGS-tool/blob/master/md/useful-sql.md), but may also entail the analysis of DIGS output in external programs (e.g. phylogeny packages, statistical analysis programs). Iterating on a DIGS project (**Step 6**) is optional. However, it is anticipated that many DIGS projects will be heuristic in nature, and these will commonly require iteration.

## Breakdown of set-up steps:

### Step 1: Install and Configure DIGS

1. **[Download](https://github.com/giffordlabcvr/DIGS-tool/zipball/master) the DIGS tool**


2. **Install required software**:

    - [PERL](https://www.perl.org/)
    - [BLAST](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)
    - [MySQL](https://dev.mysql.com/downloads/mysql/)

3. **Set environment variables**:

   ```
   export DIGS_HOME=/path/to/digs
   export DIGS_GENOMES=/path/to/genomes
   ```
4. **Install Perl DBI.pm module** (if not already installed):

   ```
   cpan install DBI
   ```

5. **Create a MySQL user for DIGS:**:

   ```
   CREATE USER 'digs_user'@'localhost' IDENTIFIED BY 'password';
   GRANT ALL PRIVILEGES ON *.* TO 'digs_user'@'localhost';
   ```

