**Example 3.3: incorporating external data into a BLAST screen**

This worked example (i) illustrates the use of the DIGS pipeline to identify reverse transcriptase (RT) genes derived from endogenous retroviruses (ERVs) in the human genome, and (ii) shows how extra tables can be incorporated into screening databases to facilitate more sophisticated querying of screening results.

The reference library contains RT sequences from representative retroviruses and human endogenous retroviruses (HERVs). A subset of these sequences have been selected as probes in the file ‘ ‘. The target in this example is human chromosome 17. Start by running the pipeline.pl script with option –m=1 to create the screening database, then again with the –m=2 option to initiate the screen. When the screen finishes, you can summarize the DB. You should see something similar to the following:

	 ### Summarizing 'ERV_example' screening database

	 #  21 matches to:	HERV.L, RT  	 in Homo_sapiens
	 #  10 matches to:	HERV.H, RT  	 in Homo_sapiens
	 #  7 matches to: 	HERV.W, RT  	 in Homo_sapiens
	 #  6 matches to: 	ERV-9, RT   	 in Homo_sapiens
	 #  5 matches to: 	HERV.K.HML9, RT	 in Homo_sapiens
	 #  3 matches to: 	HERV.K.HML2, RT	 in Homo_sapiens
	 #  2 matches to: 	HERV.E, RT  	 in Homo_sapiens
	 #  2 matches to: 	HERV.K.HML4, RT	 in Homo_sapiens
	 #  1 matches to: 	HERV.Fb, RT 	 in Homo_sapiens
	 #  1 matches to: 	HERV.K.HML6, RT 	 in Homo_sapiens
	 #  1 matches to: 	HERV.S, RT  	 in Homo_sapiens

Now add the reference sequence table by running the ‘add_rv_taxonomy_table.pl’ script as follows (settings are shown on different lines for clarity):

./example/scripts/rv_taxonomy_table.pl -m=1 
                                       -d=example/scripts/RV-data.txt 
                                       -i=example/ctl/example_3_HERV_RT_protein.ctl

This will create and populate a table with data describing the taxonomic relationships of reference sequences in the library. Now that a table has been created with the reference sequence information, SQL queries can be constructed that use information in this table to limit or order results. For example, the following query will produce a breakdown of the retroviral RTs in the screening database by genus, using the taxonomic groups specified in the table, as shown in the following screengrab from  Sequel Pro.
