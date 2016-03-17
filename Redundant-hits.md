**Rules governing the way overlapping and redundant hits are handled in DIGS**

[[images/Extract-rules.png]]

(a) A schematic view of a BLAST hit. The extracted sequence corresponds to the BLAST hit flanking buffer sequences (x). The start and end coordinates of the extracted sequence are shown as (a1) and (b1) for the probe, and (A1) and (B2) for the subject (the target scaffold). 

(b) Illustrates the rules for dealing with contiguous or overlapping BLAST hits on a target sequence. The threadhit_max_gap variable determines the maximum gap between any two hits to be consolidated into one. Overlapping or adjacent hits within this range, will be consolidated into one larger hit if the query end coordinate of the previous match is less than n nucleotides upstream of the query start coordinate of the next.
