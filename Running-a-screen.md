Before running a screen, first create the screening database (a one-off procedure), as follows:

```
./pipeline –m=1 –i=[path to control file]
```
Once the screening database is successfully created, a screen can be executed as follows:

```
./pipeline –m=2 –i=[path to control file]
```


Exploratory screening is a dynamic discovery process, and it is likely that early screening databases will be superseded by later ones that incorporate more refined probe sets and reference sequence libraries. It may take several attempts to configure a pipeline to work to the intended purpose.  The pipeline.pl script contains utility functions for flushing and deleting databases. Execute pipeline.pl as follows to flush data in the screening database specified in a control file.

```
./pipeline –m=4 –i=[path to control file]
```

To delete a screening database, execute pipeline.pl as follows:

```
./pipeline –m=5 –i=[path to control file]
```


This will drop (delete) the screening database specified in the control file.

The DIGS tool incorporates a variety of features designed to expedite the interrogation of data derived from BLAST-based screening. Section 3 includes worked examples designed to illustrate each of these approaches.