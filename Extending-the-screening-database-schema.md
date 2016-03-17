The addition of new tables to the screening database allows additional data to be leveraged in SQL queries. Examples of the kinds of tables that might be added include include extra information about reference sequences, genomes, and chromosomes. In the example below, we upload a table that includes detailed taxonomy of sequences included in the reference library.

```
rob$ ./pipeline.pl -i=ctl/eves.ctl -m=6

	######################################################################
	#                                                                    #
	#                              DIGS 1.1                              #
	#                Database-Integrated Genome Screening                #
	#                         Robert J. Gifford                          #
	#                   <robert.gifford@glasgow.ac.uk>                   #
	#                                                                    #
	######################################################################

	  Connecting to DB:  EVEs

	 #### WARNING: This function expects a tab-delimited data table with column headers!

	 Please enter the path to the file with the table data and column headings

	 : 
```

