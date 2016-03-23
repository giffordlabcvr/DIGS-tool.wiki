**How DIGS handles BLAST hits from the first round of paired BLAST (the ['search'](https://github.com/giffordlabcvr/DIGS-tool/wiki/Overview-of-DIGS) step)**

Because BLAST emphasizes local similarity, it will often fragment a matching region of sequence into several contiguous hits. In the framework implemented in the DIGS tool, matches to an individual ‘probe’ that arise in first round of BLAST, and occur within a specified range of one another (the range can be configured in the DIGS control file) will be consolidated into a single contiguous sequence. This sequence will then be extracted and compared to the reference library in the second round of BLAST.

[[images/ExtractRulesFinal1.png]]

The figure above shows a schematic view of a BLAST hit. The extracted sequence corresponds to the BLAST hit, plus flanking buffer sequences (x). The start and end coordinates of the extracted sequence are shown as (a1) and (b1) for the probe, and (A1) and (B2) for the subject (the target scaffold).

BLAST emphasizes local sequence similarity, and will often fragment a matching region of sequence into several contiguous hits.

**BLAST-based screens may generate many redundant or overlapping hits**

Genome screens performed using the DIGS tool may also generate redundant or overlapping BLAST hits, especially when two or more probes are closely related to one another. The DIGS tool can be configured to deal with these contingencies using settings in the ‘SCREENSETS’ block that determine how DIGS deals with overlapping and contiguous hits. The most straightforward option is to ignore redundancy and capture every hit (redundancy_mode = 1). This will suffice when there is no similarity between distinct probe sequences. Under this setting no other hit processing parameters need be specified. 

In cases where one or more probe sequences share sequence similarity, set the redundancy_mode variable to 2 or 3. 

- Mode 2: hits to probes that have the same gene name considered equivalent. 
- Mode 3, only hits arising from the same probe will be considered equivalent 

These redundancy modes allow hits to be improved by subsequent overlapping matches to the same region, contiguous hits to be consolidated into larger, more representative matches. If using either one of these redundancy modes, it is also necessary to define rules/limits for how DIGS determines if a pair of adjacent/overlapping hits indicate one larger match, or two separate, but adjacent matches.

**Rules governing how overlapping and redundant hits are handled in DIGS**

[[images/ExtractRulesFinal2.png]]

Illustrates the rules for dealing with contiguous or overlapping BLAST hits on a target sequence. The threadhit_max_gap variable determines the maximum gap between any two hits to be consolidated into one. Overlapping or adjacent hits within this range, will be consolidated into one larger hit if the query end coordinate of the previous match is less than n nucleotides upstream of the query start coordinate of the next.
