

DIGS project databases have a core schema consisting of five tables. Of these, only three core tables are relevant to the typical DIGS user, the remaining two (indicated in grey) are used internally by the DIGS tool and can be ignored under ordinary circumstances.

DIGS project DB schema

Screening entails performing multiple similarity searches, each involving a different probe-target pair. The ’searches performed’ table is used to keep track of progress in screening.

The ‘digs_results’ table contains a non-redundant set of all hits obtained in the screen.

The DIGS tool can be used to execute a ‘consolidation’ process that generates a ‘loci’ table that comprises non-overlapping sets of contiguous matches from the ‘digs_results’ table, based on predefined rules.

DIGS screening databases can be extended with additional tables linked to the core schema via specific fields. This allows SQL queries to draw on a potentially unlimited range of linked ‘ side-data ’.

