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

 &nbsp;

**How long will it take to set up DIGS and run a screen?**

**Step 1**: in principle this step should be straightforward, but there is some uncertainty as it depends on your platform and operating system. All of the components of DIGS (PERL, BLAST, MySQL) and well-established, widely used software tools, and in theory should be easy to install. A typical bioinformatics server will already have all of these programs installed. If installations are required, they should only take a few minutes, especially for experienced bioinformaticians working on LINUX/UNIX operating systems. Away from LINUX, things are less predicable. On Macintosh computers one PERL library (DBD::MySQL) does not come as standard, and may not work 'out-of-the-box'). We have created a [wiki page dedicated to addressing this issue](https://github.com/giffordlabcvr/DIGS-tool/wiki/Installing-the-DIGS-tool-on-your-mac). So far, we have not attempted to install DIGS on a Windows computer, though this is in theory possible. If you have attempted this, we'd like to hear about your experience and support you if possible - send us an email!

**Step 2** 