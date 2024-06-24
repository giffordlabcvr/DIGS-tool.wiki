## Breakdown of Installation Steps:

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

