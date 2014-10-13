**SECTION 1. INSTALLATION AND SETUP**

**1.1 Downloading the DIGS tool**

The DIGS tool can be downloaded from (http://paleovirology.org.uk/) and is available as an open source repository on GitHub (https://github.com/robjgiff/DIGS-tool).

**1.2 Prerequisites: Perl, BLAST and MySQL**

The DIGS tool makes use of three preexisting technologies: the Perl programming language, the basic local alignment search tool (BLAST), and the MySQL relational database management system. DIGS can in theory be implemented on any system that runs these programs. However, this DIGS distribution and manual refer to installation on a LINUX platform, using the command line interface. 

Please note, however, that the analytical framework implemented in DIGS can be made available to users on all commonly used platform, via an SSH or MySQL client connected to a networked LINUX computer on which the DIGS tool is installed. On Macintosh systems, for example, the ‘Terminal’ and ‘SequelPro’ applications can be used to interact with the DIGS framework. 

An ideal computing environment for installing the DIGS framework is a shared LINUX server that has BLAST, PERL and MySQL installed. Some consideration should be given to disk space and processing capacity in relation to the size of the intended screen (i.e. in terms of the anticipated number of BLAST searches and the size of the target sequence databases). We advise testing with relatively small amounts of data in the initial stages of deployment (e.g. by following the worked examples in this guide).
