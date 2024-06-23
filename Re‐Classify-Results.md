Inspecting screening results often reveals the deficiencies of the reference
sequence library that was used to classify screening results. 

In particular, screening can make it clear that there are certain variants of	  
the genome feature being investigated that are not represented in the reference
sequence library.

When this happens it is useful to reclassify sequences identified via 
screening using an updated reference sequence library that includes representatives of 
the missing variant(s).

To do this, simply add the new sequences to your project-specific reference library 
and run the digs_tool.pl script using your project control file and the -m=3 option,
as shown here: