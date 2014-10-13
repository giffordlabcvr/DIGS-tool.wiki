**2.6  Analyzing DIGS output and creating workflows**

*2.6.1  The DIGS screening database*

The DIGS framework uses a MySQL screening database to capture data from bidirectional BLAST. The standard database schema used for screening databases is summarized in Figure 6 and Table 3. Exploratory screening is a dynamic discovery process, and it is likely that early screening databases will be superseded by later ones that incorporate more refined probe sets and reference sequence libraries. It may take several attempts to configure a pipeline to work to the intended purpose.  The pipeline.pl script contains utility functions for flushing and deleting databases. Execute pipeline.pl as follows to flush data in the screening database specified in a control file.

./pipeline –m=6 –i=[path to control file]

To delete a screening database, execute pipeline.pl with the ‘-m=7’ option. This will drop (delete) the screening database specified in the control file.

The DIGS tool incorporates a variety of features designed to expedite the interrogation of data derived from BLAST-based screening. Section 3 includes worked examples designed to illustrate each of these approaches.
