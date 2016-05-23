
**Which organisms have been screened?**

```
# Which organisms have been screened?
SELECT DISTINCT Organism
FROM Status
ORDER BY Organism;
```

**Summarise DIGS results for each organism**

```
# Summarise DIGS results for each organism
SELECT Organism, Assigned_name, Assigned_gene, COUNT(*) AS Number 
FROM   Extracted 
GROUP BY Organism, Assigned_name, Assigned_gene
ORDER BY Organism, Number DESC;
```


