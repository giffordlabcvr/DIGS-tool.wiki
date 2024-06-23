## DIGS

```
modules/DIGS/Pipeline.pm:# Subroutine:  new
modules/DIGS/Pipeline.pm:# Subroutine:  run_digs_function
modules/DIGS/Pipeline.pm:# Subroutine:  create_screening_db
modules/DIGS/Pipeline.pm:# Subroutine:  initialise 
modules/DIGS/Pipeline.pm:# Subroutine:  run_screen
modules/DIGS/Pipeline.pm:# Subroutine:  do pipeline screen 
modules/DIGS/Pipeline.pm:# Subroutine:  search
modules/DIGS/Pipeline.pm:# Subroutine:  extract
modules/DIGS/Pipeline.pm:# Subroutine:  assign
modules/DIGS/Pipeline.pm:# Subroutine:  index previously extracted loci
modules/DIGS/Pipeline.pm:# Subroutine:  check if locus previously extracted
modules/DIGS/Pipeline.pm:# Subroutine:  reassign
modules/DIGS/Pipeline.pm:# Subroutine:  initialise_reassign 
modules/DIGS/Pipeline.pm:# Subroutine:  retrieve 
modules/DIGS/Pipeline.pm:# Subroutine:  check_process_dir_status
modules/DIGS/Pipeline.pm:# Subroutine:  show_title

modules/DIGS/GenomeControl.pm:# Subroutine:  new
modules/DIGS/GenomeControl.pm:# Subroutine:  summarise_genomes
modules/DIGS/GenomeControl.pm:# Subroutine:  refresh_genomes
modules/DIGS/GenomeControl.pm:# Subroutine:  read_genome_directory
modules/DIGS/GenomeControl.pm:# Subroutine:  check_genome_formatting
modules/DIGS/GenomeControl.pm:# Subroutine:  format_genome
modules/DIGS/GenomeControl.pm:# Subroutine:  get_genome_chunk_stats
modules/DIGS/GenomeControl.pm:# Subroutine:  split_genome_chunk
modules/DIGS/GenomeControl.pm:# Subroutine:  split_longline_contig
modules/DIGS/GenomeControl.pm:# Subroutine:  by number

modules/DIGS/ScreenBuild.pm:# Subroutine:  new
modules/DIGS/ScreenBuild.pm:# Subroutine:  set_up_screen
modules/DIGS/ScreenBuild.pm:# Subroutine:  set_screening_db
modules/DIGS/ScreenBuild.pm:# Subroutine:  load_aa_fasta_reference_library
modules/DIGS/ScreenBuild.pm:# Subroutine:  load_nt_fasta_reference_library
modules/DIGS/ScreenBuild.pm:# Subroutine:  create_blast_aa_lib
modules/DIGS/ScreenBuild.pm:# Subroutine:  create_blast_nt_lib
modules/DIGS/ScreenBuild.pm:# Subroutine:  set_targets
modules/DIGS/ScreenBuild.pm:# Subroutine:  read genome files
modules/DIGS/ScreenBuild.pm:# Subroutine:  get_path_elements
modules/DIGS/ScreenBuild.pm:# Subroutine:  load_aa_fasta_probes
modules/DIGS/ScreenBuild.pm:# Subroutine:  load_nt_fasta_probes
modules/DIGS/ScreenBuild.pm:# Subroutine:  parse_fasta_header_data
modules/DIGS/ScreenBuild.pm:# Subroutine:  add_aa_probe
modules/DIGS/ScreenBuild.pm:# Subroutine:  add_na_probe
modules/DIGS/ScreenBuild.pm:# Subroutine:  set_queries
modules/DIGS/ScreenBuild.pm:# Subroutine:  create output directories
modules/DIGS/ScreenBuild.pm:# Subroutine:  parse control file

modules/DIGS/DB.pm:# Subroutine:  new
modules/DIGS/DB.pm:# Subroutine:  load_screening_db 
modules/DIGS/DB.pm:# Subroutine:  load_blast_results_table
modules/DIGS/DB.pm:# Subroutine:  load_extracted_table
modules/DIGS/DB.pm:# Subroutine:  load_status_table
modules/DIGS/DB.pm:# Subroutine:  create_screening_db
modules/DIGS/DB.pm:# Subroutine:  create_blast_results_table
modules/DIGS/DB.pm:# Subroutine:  create_extracted_table
modules/DIGS/DB.pm:# Subroutine:  create_status_table
modules/DIGS/DB.pm:# Subroutine:  index_previously_executed_queries 
modules/DIGS/DB.pm:# Subroutine:  summarise_db
modules/DIGS/DB.pm:# Subroutine:  summarise_status_table
modules/DIGS/DB.pm:# Subroutine:  summarise BLAST_results table
modules/DIGS/DB.pm:# Subroutine:  summarise Extracted table
modules/DIGS/DB.pm:# Subroutine:  retrieve_sequences
modules/DIGS/DB.pm:# Subroutine:  drop_screening_db
modules/DIGS/DB.pm:# Subroutine:  flush_screening_db 

```

## Interface

```
modules/Interface/BLAST.pm:# Subroutine:  new
modules/Interface/BLAST.pm:# Subroutine:  BLAST - used with PIPELINE screens
modules/Interface/BLAST.pm:# Subroutine:  parse_tab_format_results
modules/Interface/BLAST.pm:# Subroutine:  sort_hits_into_fwd_and_rev 
modules/Interface/BLAST.pm:# Subroutine:  convert_evalue


modules/Interface/MySQLtable.pm:# Subroutine:  new
modules/Interface/MySQLtable.pm:# Subroutine:  insert_row
modules/Interface/MySQLtable.pm:# Subroutine:  select rows
modules/Interface/MySQLtable.pm:# Subroutine:  select distinct
modules/Interface/MySQLtable.pm:# Subroutine:  update
modules/Interface/MySQLtable.pm:# Subroutine:  delete_rows
modules/Interface/MySQLtable.pm:# Subroutine:  flush
modules/Interface/MySQLtable.pm:# Subroutine:  reset_primary_key
```

## Base

```
modules/Base/Console.pm:# Subroutine:  new
modules/Base/Console.pm:# Subroutine:  refresh_console
modules/Base/Console.pm:# Subroutine:  show_about_box 
modules/Base/Console.pm:# Subroutine:  ask_yes_no_question
modules/Base/Console.pm:# Subroutine:  enclose_box_text


modules/Base/DevTools.pm:# Subroutine:  new
modules/Base/DevTools.pm:# Subroutine:  print_hash
modules/Base/DevTools.pm:# Subroutine:  print_array


modules/Base/SeqIO.pm:# Subroutine:  new
modules/Base/SeqIO.pm:# Subroutine:  read_fasta


modules/Base/FileIO.pm:# Subroutine:  new
modules/Base/FileIO.pm:# Subroutine:  check_directory_exists
modules/Base/FileIO.pm:# Subroutine:  check_file_exists
modules/Base/FileIO.pm:# Subroutine:  get infile type
modules/Base/FileIO.pm:# Subroutine:  read_directory_to_array
modules/Base/FileIO.pm:# Subroutine:  read_directory_tree_leaves
modules/Base/FileIO.pm:# Subroutine:  recursive_read
modules/Base/FileIO.pm:# Subroutine:  read_directory_tree_leaves_simple
modules/Base/FileIO.pm:# Subroutine:  recursive_read2
modules/Base/FileIO.pm:# Subroutine:  read_file
modules/Base/FileIO.pm:# Subroutine:  write_file
modules/Base/FileIO.pm:# Subroutine:  write_text_to_file
modules/Base/FileIO.pm:# Subroutine:  append_text_to_file
modules/Base/FileIO.pm:# Subroutine:  read_sql_block
modules/Base/FileIO.pm:# Subroutine:  read_standard_field_value_block
modules/Base/FileIO.pm:# Subroutine:  extract_text_blocks
modules/Base/FileIO.pm:# Subroutine:  extract_text_block
modules/Base/FileIO.pm:# Subroutine:  create_unique_directory 


modules/Base/Sequence.pm:# Subroutine:  new
modules/Base/Sequence.pm:# Subroutine:  translate
modules/Base/Sequence.pm:# Subroutine:  reverse and complement
modules/Base/Sequence.pm:# Subroutine:  extract_subsequence
modules/Base/Sequence.pm:# Subroutine:  get_translations 
modules/Base/Sequence.pm:# Subroutine:  get_codon_list
modules/Base/Sequence.pm:# Subroutine:  codon2aa
```



Console.pm:
This module provides basic console functions for handling user input and displaying information on the console.
It defines functions for refreshing the console screen, displaying an "about" box, and getting user input via the console.
The show_about_box function displays a formatted title box with program information.
There are functions for asking questions, including yes/no questions, questions with a list of choices, integer input, and more.
The module also includes functions for reading tab-delimited files and capturing column headers as field names.

DevTools.pm:
This module provides functions for viewing the contents of Perl data structures when debugging.
It defines functions for printing the contents of hashes and arrays, including nested structures.
These tools are helpful for debugging and inspecting data structures during development.

FileIO.pm:
This module provides functions for working with ASCII text files, including reading, writing, and manipulating files.
It defines functions for reading and writing files, checking directory existence, and reading directory contents.
There are also functions specific to handling FASTA format files, extracting text blocks from input, and creating unique directories.

BLAST.pm

This module serves as a Perl interface to the BLAST (Basic Local Alignment Search Tool) executables.

It includes functions and subroutines for executing BLAST searches, extracting sequences from BLAST results, and parsing BLAST results in tab-delimited format.

Key functions and subroutines in this module:

new: Constructor for creating a new BLAST object with specified parameters.
blast: Executes a BLAST search with various configurable options.
extract_sequence: Interface to BLAST+ sequence extraction functions.
parse_tab_format_results: Parses BLAST results in tab-delimited format.
convert_evalue: Splits the e-value string into a number and exponential part.

MySQLtable.pm

This module serves as a Perl interface to interact with a MySQL database table.

It includes functions for inserting rows, selecting rows, updating rows, deleting rows, and performing other operations on a MySQL table.

Key functions and subroutines in this module:

new: Constructor for creating a new MySQLtable object.
  insert_row: Inserts a new row into the MySQL table with specified data.
  select_row: Selects a single row from the table and stores the data in a hash.
  select_rows: Selects one or more rows from the table and stores the data in an array of hashes.
  select_distinct: Performs a distinct select query and stores the results in an array of hashes.
  update: Updates rows in the table based on specified conditions.
  delete_rows: Deletes rows from the table based on specified conditions.
  flush: Deletes all data from the table.
  reset_primary_keys: Resets the primary key of the table to start counting at 1.

DIGS.pm

Package Definition: The code defines a Perl package named DIGS, which encapsulates the functionality related to the DIGS program.

Import Statements: The code includes several import statements for external and internal packages, which provide various functionalities such as file I/O, database operations, and more.

Global Variables: It declares several global variables and initializes some objects like $fileio, $console, and $devtools.

Constructor (new): There is a constructor new that creates a new DIGS object with specific parameters. It initializes various settings and objects needed for running DIGS.

Main Loop (run_digs_process): This loop takes a control file and an option as input and then initializes, processes, and wraps up the DIGS operation based on the specified option(s).

The initialise subroutine checks the input and control file for validity and initializes the DIGS process. The hand_off_to_digs_fxns subroutine delegates the work to different functions based on the specified option.

Main DIGS Functions (search_target_file_using_blast, do_digs, run_digs_search_phase, run_digs_classify_phase, reassign, and others): These subroutines perform the core functionalities of DIGS, including running BLAST searches, classifying sequences, reassigning sequences, and handling various phases of the process.

Internal Functions for Search, Classify, Defragment, and Database Updates: These subroutines are responsible for executing BLAST searches, classifying sequences, defragmenting results, and updating the screening database with the results.

Console Output Functions (show_title, show_help_page, show_digs_progress, wrap_up): These functions are used for displaying information on the console, including program titles, help pages, progress updates, and final messages.
    
    
