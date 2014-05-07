Primary Analysis Data
The Primary directory includes directories for each run; each run directory include subdirectories for each cell. Each cell directory includes a Results directory. <Get an example of a directory>
Primary
        ---Run 1
                 ----Cell 1
                            ---Results
For information on the main files of interest, see 
•	bas.h5 Reference Guide: Describes the following files in the Results directory: 
o	[ProjectID]bas.h5
o	[ProjectID].1.bax.h5
o	[ProjectID].2.bax.h5
o	[ProjectID].3.bax.h5
•	Metadata Output Guide: Describes the file [ProjectID]Metadata.xml in the Results directory.
•	Statistics Output Guide: Describes the file stats.xml
•	cmp.h5 Reference Guide
2.	Secondary Analysis Data
All files for a specific job reside in one directory, which includes the job name. Within the job directory are included several types of output  files, depending on the analysis  type:
•	H5: Hierarchical Data Format; a file-system-like data format. (Click here for further details.)
•	SAM: Sequence Alignment Map is a generic nucleotide alignment format that describes the alignment of query sequences or sequencing reads to a reference sequence or assembly. (Click here for further details.)
•	BAM: Binary version of the Sequence Alignment Map (SAM) format. (Click here for further details.)
•	BAI: The index file for a file generated in the BAM format. (This is a non-standard file type.)
•	FASTA: FASTA-formatted sequence files contains either nucleic acid sequence (such as DNA) or protein sequence information. FASTA files store multiple sequences in a single file. (Click here for further details.)
•	GFF: General Feature Format, used for describing genes and other features associated with DNA, RNA and Protein sequences. (Click here for further details.)
•	VCF: Variant Call Format, for use with the molecular visualization and analysis program VMD. (Click here for further details.)
•	BED: Format that defines the data lines displayed in an annotation track. (Click here for further details.)
•	CSV: Comma-Separated Values file. Can be viewed using Microsoft Excel or a text editor.
•	GML: An XML representation of the scaffold graph that results from scaffolding contigs using the AHA hybrid assembly algorithm.
SMRT Portal Reports
•	Your service provider included reports generated from the secondary analysis processing. For an explanation of the report fields, click here.  <PDF file of SMRT Portal report terminology>
