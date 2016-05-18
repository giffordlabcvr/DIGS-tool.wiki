Because BLAST emphasises local similarity, it will often fragment a matching region of sequence into several contiguous hits. The DIGS tool can be configured to deal with fragmented, overlapping and redundant hits using settings in the control file.

In the DIGS tool, there are three main 'modes':

* mode 1: all BLAST hits are treated as distinct, regardless of whether they overlap at all, are within close range of one another, or are entirely redundant. This mode is only suitable when the aim of using the DIGS tool is simply to establish the presence or absence of specific, relatively rare (i.e. non-repetitive) sequence.

* mode 2: hits will be merged if they are in the same orientation, have the same value for 'assigned_gene' and are within a specified range of one another.

* mode 3: hits will be merged if they are in the same orientation, have the same value for 'assigned_gene' and 'assigned_name' and are within a specified range of one another.