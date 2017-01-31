**How many rows in the digs_results table?**

```
# How many hits in the extracted table?
SELECT COUNT(*) AS number_of_hits FROM digs_results;
```

**Which organisms have been screened?**

```
SELECT DISTINCT organism
FROM searches_performed
ORDER BY organism;
```

**Summarise DIGS results for each organism**

```
SELECT DISTINCT organism, assigned_name, assigned_gene, COUNT(*) AS Number 
FROM digs_results 
GROUP BY organism, assigned_name, assigned_gene
ORDER BY assigned_name, number DESC;
```

**Create GTF format from Extracted table**

```
# Create GTF format from Extracted table
SELECT 
Scaffold, 
Assigned_gene, 
Extract_start, 
Extract_end,  
'.' as placeholder1, 
Orientation,  
'.' as placeholder2,
CONCAT('gene_id "',Assigned_name,'";') AS gene_id, 
CONCAT('gene_name "',Assigned_name,'";') AS gene_name,
CONCAT('transcript_id "',Assigned_name,'";') AS transcript_id,
CONCAT('tss_id "',Assigned_name,'";') AS tss_id
FROM Extracted
ORDER BY Scaffold, Extract_start;
```

**Create basic BED format from Extracted table**

```
#Create basic BED format from Extracted table
SELECT Scaffold, Extract_start, Extract_end, Assigned_gene, '.' as placeholder1, Orientation
FROM Extracted
ORDER BY Scaffold, Extract_start
```

