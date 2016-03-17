The DIGS tool incorporates a variety of features designed to expedite the interrogation of data derived from BLAST-based screening.

```
SELECT DISTINCT Organism, Assigned_name, Assigned_gene, COUNT(*) AS Number 
FROM Extracted 
GROUP BY Organism, Assigned_name, Assigned_gene
ORDER BY Assigned_name, Number DESC;
SELECT Record_ID, Sequence FROM Extracted
```

**Analyzing DIGS output in external applications**

The extracted sequences can be obtained from the Extracted table using an SQL query.
```
SELECT Record_ID, Sequence FROM Extracted
```
To convert from a two column text tab-delimited file (ID and sequence) to a fasta file, you can use the following command:

```
awk -vOFS='' '{print ">",$1,"\n",$2,"\n";}' two_column_sample_tab.txt > sample1.fa
```