# DIGS Tool

Welcome to the GitHub repository for the DIGS tool - a software framework for implementing database-integrated genome-screening (DIGS).

## Overview

DIGS is an approach for performing comparative genomic research in silico. It entails using sequence similarity search tools (e.g., BLAST) to recover sets of related nucleotide sequences from molecular sequence databases. These data are then further investigated using a relational database in combination with other analysis tools.



## Quick Start

Follow these steps to install the DIGS tool and use it for genome screening:

### Step 1: Install and Configure DIGS

1. **Download the DIGS tool**:
   ```
   sh
   git clone https://github.com/username/DIGS.git
   cd DIGS
   ```
   
2. **Install required software**:

    - PERL
    - BLAST
    - MySQL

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

*Note: Step 1 is a one-time setup for the DIGS tool*


### Step 2: Create Reference Sequence Library and Set Up Target Sequence Databases

Prepare your reference sequences and target sequence databases.


### Step 3: Create a Control File for a DIGS Project

Use the provided template (`template.ctl`) to create a control file for your DIGS project. This step also needs to be repeated for each new project.

### Step 4: Run the DIGS Screen Based on the Control File

Execute the DIGS screen:

   ```
   perl run_digs.pl -c /path/to/control_file.ctl
   ```

### Step 5: Interrogate the Output of DIGS

Analyze the results using SQL queries within the screening database or external analysis tools (e.g., phylogeny packages, statistical analysis programs).

## Estimated Time for Setup and Screening

### Step 1: Installing the Required Components for DIGS

This step is typically straightforward but may vary depending on your platform:

- **Linux/UNIX**: Installation should take a few minutes, especially on a bioinformatics server.
- **Mac**: May require additional steps to install the `DBD::MySQL` Perl library. Refer to our wiki page for detailed instructions.
- **Windows**: Not officially tested. Installation is theoretically possible as all required components (BLAST, MySQL, PERL) are available for Windows. Please contact us with your experience.

Before setting up your pipeline, consider test-running DIGS using the included examples.


### Step 2: Setting Up Your DIGS Screen

Take time to choose your probes, references, and targets. Consider the question you hope to answer through screening and anticipate any cross-matching to irrelevant sequences.

### Step 3: Creating a Control File

This step should only take a few minutes using the provided template.

### Step 4: Running the Screen

Screening is computationally intensive and may take hours to days. Progress can be monitored in the DIGS output, but duration will depend on target file size and sequence match frequency.


## Contributing

We welcome contributions from the EVE research community! If you're interested in contributing to DIGS-for-EVEs, please review our [Contribution Guidelines](./md/CONTRIBUTING.md).

[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](./md/code_of_conduct.md) 

## License

The project is licensed under the [GNU Affero General Public License v. 3.0](https://www.gnu.org/licenses/agpl-3.0.en.html)

## Contact

For questions, issues, or feedback, please open an issue on the [GitHub repository](https://github.com/giffordlabcvr/DIGS-for-EVEs/issues).
