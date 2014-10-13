**3.2  Example 2: screening with nucleotide probes**

Overview
This example illustrates the use of a set of nucleotide probes to identify complete endogenous retroviruses (ERVs) genomes using the DIGS pipeline, and the use of a simple script to recover specific information from the screening database.

The control file ‘example_2_HERV.K-HML2.nucleotide.ctl’ contains paths to the relevant reference and probe protein sequence libraries. To create the database for this screen, then run the screen, execute following commands:

./pipeline.pl -m=1 -i=example/ctl/example_2_HERV.K-HML2.NA.ctl
./pipeline.pl -m=2 -i= -i=example/ctl/example_2_HERV.K-HML2.NA.ctl

ERV genomes are comprised of an internal coding flanked by a pair of ‘long terminal’ repeat (LTR) sequences.  The control file in this example will instruct DIGS to screen human chromosome ten using a representative HERV.K LTR and internal coding region. 

When screening has completed, run the ‘scaffold_profiler.pl’ script using the example control file as input:

./examples/scripts/scaffold_profiler.pl -i=example/ctl/example_2_HERV.K-HML2.NA.ctl

This will write out the contents of the extracted table as sequential hits in the chromosome (for low coverage assemblies where target files contain multiple scaffolds, they will be written separately for each individual scaffold. Note the ‘array hit’ – a series of contiguous hits that were not consolidated due to the settings specified in the SCREENSETS block of control file (see section 3.5.1).

[scaffold_profiler output]