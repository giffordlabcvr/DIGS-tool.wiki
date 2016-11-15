Screening database dump files can be generated using the 'mysqldump program (part of MySQL distribution). For example to backup a single database:

```
mysqldump -u username -p [password] [database_name] > dumpfilename.sql
```

To restore a database from a dumpfile, first create the empty database with the desired name.

This can be done on the MySQL command line, via a MySQL client, or by running the digs_tool.pl script using the m=1 option and an appropriate control file.

Once the database has been created, execute the following command:

```
mysql -u username -p [password] [database_name] < dumpfilename.sql
```

**Note**: you must create the database before you perform the above command.