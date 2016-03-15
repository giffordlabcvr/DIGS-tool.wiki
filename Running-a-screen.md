Before running a screen, first create the screening database (a one-off procedure), as follows:

```
./pipeline –m=1 –i=[path to control file]
```
Once the screening database is successfully created, a screen can be executed as follows:

```
./pipeline –m=2 –i=[path to control file]
```
Progress is written to the terminal, and can also be monitored by issuing SQL queries against the relevant screening database. A screen can be stopped at any time. The next time the tool is restarted, it will initiate screening at the point it left off.

Exploratory screening is a dynamic discovery process, and it is likely that early screening databases will be superseded by later ones that incorporate more refined probe sets and reference sequence libraries. It may take several attempts to configure a pipeline to work to the intended purpose.

For example, a screen may lead to the creation of a more refined reference sequence library, that incorporates a finer-grained classification of reference sequences, or includes novel references identified through the first round of screening. To update the contents of the Extracted table to reflect updates in the reference library, execute the pipeline.pl script as follows.

```
./pipeline –m=3 –i=[path to control file]
```

The pipeline.pl script can also be used to 'flush' (empty/reset) and delete databases. Execute pipeline.pl as follows to flush data a screening database.

```
./pipeline –m=4 –i=[path to control file]
```

To delete a screening database, execute pipeline.pl as follows:

```
./pipeline –m=5 –i=[path to control file]
```


This will drop (delete) the screening database specified in the control file.
