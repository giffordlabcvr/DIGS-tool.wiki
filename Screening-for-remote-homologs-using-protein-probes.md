**3.1  Example 1: endogenous viral elements (EVEs)**

This simple example illustrates the use of the DIGS pipeline to identify endogenous bornavirus-like elements in mammalian genomes. It aims to provide a quick introduction to the fundamental DIGS workflow – first running a screen, then updating reference libraries based on screening results, such that a new iteration of screening may be performed.

The control file ‘example_1_EBLN3.ctl’ is in the ‘example/ctl/’ directory and contains paths to bornavirus reference and probe protein sequence libraries. The target in this example is human chromosome 17. To create the database for this screen, then run the screen, execute the following commands:

./pipeline.pl -m=1 -i=example/ctl/example_1_EBLN4.ctl
./pipeline.pl -m=2 -i= -i=example/ctl/example_1_EBLN4.ctl

When the screen finishes, you can summarize the DB as follows.

./pipeline.pl -m=5 -i= -i=example/ctl/example_1_EBLN4.ctl

You should see something similar to the following:

	 ### Summarizing 'EBLN_example' screening database

	 # The extracted table contains a total of '1' rows
	 #  ---
	 #  1 matches to:   Avian-bornavirus, nucleoprotein(p40) in Homo_sapiens 	

To retrieve sequences from the Extracted table of a given screening database, use the –m=4 option. This will obtain sequences based on the SQL statement specified in the SCREENSQL block of the control file. Since in this case we are (i) screening using protein sequences and (ii) expect to identify pseudogenes (the decayed remnants of genes) which may not have intact open reading frames,  the sequence matches obtained by screening should be examined using an alignment programs to derive the best possible estimate of the ancestral reading frame. This putative sequence could then be added to the reference library, or potentially used as a probe.  

For the purposes of this worked example, however, an updated reference library that contains this sequence (and several related pseudogenes) has been included. To use the updated library to reassign hits in the screening database, edit the control file so as to use the reference library ‘bornavirus_refseq_library_update.fa’, and update the screening database by running the reassign function.

./pipeline.pl -m=5 -i=example/ctl/bornavirus_screen.ctl

Now summarize the database a second time, using the same command as above. You should see something similar to the following:

	 ### Summarizing 'EBLN_example' screening database

	 # The extracted table contains a total of '1' rows
	 #  ---
	 #  1 matches to:   Haplorhini-EBLN4, p40-consensus in Homo_sapiens 	

Note that the hit has now been reassigned from ‘Avian-bornavirus, nucleoprotein’, to ‘EBLN4’. Incorporating EBLN3 as a probe in subsequent genome screens may increase their sensitivity to EBLN elements
 

