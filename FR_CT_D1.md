* [Circular Consensus Specification] (#CCS)
* [Amplicon Analysis] (#AA)
  * [Running from the Command-line] (#R_CL)
  * [Arguments and Options] (#ARG_OPT)
  * [Example Files] (#EX)

## <a name="CCS"></a> Circular Consensus Specification

Circular consensus sequencing (CCS, also known as "Reads of Insert") calculates consensus sequences from multiple “passes” around a circularized single DNA molecule (SMRTbell™). CCS uses the Quiver framework to achieve optimal consensus results given the number of passes available.

###Inputs###
The Circular Consensus module reads basecall data directly from ``bax.h5`` files (formerly, ``bas.h5`` files) supplied on the command-line or via SMRT Portal. Adapter annotations in the ``bax.h5`` file are used to find the subread intervals of the raw read

###Outputs###

The Circular Consensus module emits standard FASTA/Q files and a ccs.h5 file (similar to a bax.h5 file) containing
a sequence for each ZMW whose consensus sequence meets the quality filters. The filters ensure that the read
made a minimum number of complete passes over the insert sequence (default is a minimum of one full pass), and that the expected accuracy of the consensus sequence exceeds some value (default is 90% accuracy).

If the user provides a file named ``m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.bax.h5``
as input to the ``P_CCS`` module, the workflow will output files named:

```
• m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.fasta
• m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.fastq
• m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.ccs.h5
```
in the job output data directory.

## <a name="AA"></a> Amplicon Analysis


### <a name="R_CL"></a> Running from the Command-line

### <a name="ARG_OPT"></a> Arguments and Options

### <a name="EX"></a> Example Files

###SMRT Analysis###

* **Quiver** is trained for the new P6 Polymerase with C4 Sequencing Chemistry.

* **Long-Amplicon Analysis**:
     * HLA class II support
     * Support for amplicons with greater range of lengths (3-9 kb) and mixed amplicon sizes
     * Barcoding - new options: 
        * Generate separate FASTA/FASTQ files per barcode.
        * Filter reads based on minimal barcode score.



###Installation/Upgrade###
* Implemented a new way to invoke an isolated and controlled SMRT Analysis environment for running SMRT Portal and SMRT Pipe commands. This alleviates some of the problems related to version dependencies for various software packages and permission restrictions for non-privileged users. We **no longer** pass through most environment variables from the user environment, except:
  * ``USER``, ``LOGNAME``, ``PWD``, ``TERM``, ``TERMCAP``, ``HOME``, ``WORKSPACE``, ``MPLCONFIGDIR``, and all ``SMRT_*`` variables.

* Added a ``smrtwrap`` script as the main entry point for using SMRT Analysis scripts.
* Added a ``smrtshell`` script that mimics ``setup.sh`` and creates a subshell for execution of the SMRT pipe analysis.
* Force the "C" (aka "POSIX") locale for all SMRT Analysis tools in ``setup.sh``.
* Unset (almost) all user environment variables in ``setup.sh``.

For additional information, see [SMRT Pipe Reference Guide](https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Pipe-Reference-Guide-v2.3.0).

## <a name="Changes_Protocols"></a> Changes to Protocols in v2.3.0

* New ``BAM_Resequencing_Beta`` protocol: This is an **experimental** version of the ``RS_Resequencing`` protocol which uses ``BAM`` rather than ``cmp.h5`` as the output file format. The protocol is **faster** than the ``RS_Resequencing`` protocol for large jobs, but is **not yet** guaranteed to produce identical results as the ``RS_Resequencing`` protocol.
* The ``RS_CeleraAssembler`` protocol is no longer included.

## <a name="Fixed"></a> Fixed Issues in v2.3.0

###SMRT Analysis##
* The environmental variable ``MPLCONFIGDIR`` pointed to ``~/.matplotlib``. (16052)
* The bundled version of ``mysql`` did **not** override the user-level configuration file `` ~/.my.cnf``. (25104)
* The build version number in ``config.xml``, ``patchnum.txt``, ``patchhistory.txt`` and``prerun.patchnum.txt`` was incorrect. (25350)
* Fixed SMRT Pipe's error detection. (24536)
* ``pbtranscript`` cluster spawns too many threads at the same time. (24969)

###SMRT Portal##
* Users logged in as **Technicians** can now delete their own jobs. (25670)
* Clicking the **Log** button now displays the ``master.log`` file, which is useful for troubleshooting. (25419) 
* Clicking the **H5** button in the **Data Panel** of the **View Data** page now downloads a gzipped directory containing the ``metadata.xml``, ``bax.h5`` and ``bax.h5`` files. (25417)
* Queued jobs are no longer marked as "FAILED" on clusters with high usage loads. (25465)
* Group names are now correctly exported when clicking **Export Table Data**. (22567)
* When copying an existing job, the **Copy** button is now active **only** if the selected job was created by the running version of SMRT Portal. (22876)
* The **Download** and **Download All** links were removed from the Reports page. (23740)
* Clarified the error message displayed when you create a new job using an invalid group name. (24980)
* The group **all** is now selected by default for new Administrative users. (25144)
* **Cannot** save a job if a job directory with the same name already exists. (25212)

###SMRT Portal Reports##
* The **Modifications - Motifs** report includes a meaningful title in the table, and a percentage in the "% Motifs Detected" field. (25530)
* Removed several set-related fields from the **Site Acceptance Test** report. (25541)
* Added a new **Amplicon - Input Metrics** report. Amplicon reports now do **not** display noise and chimeric reads. (25525, 25614)
* Incorrect amplicon lengths were displayed. (24893)
* "Polished Contigs" were not displaying on the **Report Overview** page for ``RS_HGAP_Assembly.2`` and ``RS_HGAP_Assemby.3`` jobs. (23675)

###Web Services API###
* **All** web services API calls require authentication for reading or downloading data. (25497)
* The ``Save User`` API function correctly evaluates passwords. (23465)

###SMRT Pipe###
* SMRT Pipe creates ``TMP`` directories on cluster nodes as needed. (24881)
* Tasks core dumps are written to the task log directory. (24947)
* SMRT Cell paths containing white space were reported as not found by ``pbalign.py``. (25075)
* Removed the ``--recover`` option from ``smrtpipe.py``. (25234)
* SMRT Pipe splits by contig at the merge step rather than waiting for the Quiver step. (25356)
* Changed the default ``EXIT_ON_FAILURE`` value to True so SMRT Pipe exits more quickly after a task failure. (25344)

###SMRT Pipe - Barcoding##
*  The default barcoding mode is ``symmetric``. (25309)

###SMRT Pipe - Long-Amplicon Analysis###
* Rare alleles were not being consistently detected. (24412)
* Added a maximum subread length filter to help with filtering out concatemer sequences. (24698)
* Added barcode score filtering. (25345)
* The white list option accepted white lists **only** in the form of Subread Ids, but not as ZMWs. (25678)

###SMRT Pipe - Mapping (BLASR)###
* Setting the ``-concordant`` option caused a memory leak. (25618)
* BLASR reported incorrect MapQVs. (24363, 25290)
* BLASR's SAM output conforms to the SAM specification:  
   * The ``NM`` tag now represents the edit distance. (23264)
   * Added ``YS``, ``YE``, and ``ZM`` tags to SAM output; changed the SAM header; used specification QV names and tags. (25447)

###SMRT Pipe - Reads of Insert###
* Quality scores were not being reversed in the CCS SAM output file. (24006)
* Quality values for CCS Reads were too high. (25113)

###SMRT Pipe - Iso-Seq™ cDNA Analysis ###
* Iterative clustering was using too much memory in multiprocessing mode. (25580)
* The ``IcePostQuiver.py`` script expects SGE Job Management System output when running under the LSF Job Management System. (25577)
* Added human-readable annotations to unpolished and polished isoform IDs. (25513)
* Added a command-line-only ``--detect_chimera_nfl`` option to detect chimeric reads among non-full-length reads in ``pbtranscript classify``. (25210)
* Added  ``ice_fa2fq.py`` (available from the command-line) to convert an ICE FASTA file containing CCS reads to a FASTQ file. This allows use of input/output FASTQ format with ``pbtranscript.py classify``. (25125)
* The polishing step failed, but all jobs actually finished. (25077)
* ``pls2fasta`` failed with input file paths containing white space. (25204)

###SMRT Pipe - Assembly##
* ``RS_HGAP_Assembly.2`` and ``RS_HGAP_Assemby.3`` jobs failed when the "Use only unambiguously mapped reads" was unchecked. (25070) 
* Copying HGAP protocols from an older job added an extra character to the protocol name. (25024)

###Installation/Upgrade###
* Improved the help information for ``smrtupdater`` and its subprograms. (24794)
* The SMRT Portal ``TMP`` directory might be missing after head node reboot. (25597)
* Log files from patch activity were not generated in ``common/log/install``. (25221)
* Improved how ``SEYMOUR_HOME`` is set and how ``setup.sh`` is sourced. (22610)
* The "Upgrade and configure" script now checks to see  if the execution nodes are the submit nodes. (21962) 
* Ensure that any user setting of ``JAVA_HOME`` is overridden so that the correct version of Java is used. (24657)
* The smrtupdater's ``--skip-userquery`` option was ignored during upgrades. (24751)
* Fixed the handling of multi-line and comma separated ``qconf`` lists for SGE settings. (24818) 

## <a name="Known"></a> Known Issues in v2.3.0

###SMRT Analysis###

* The bundled MySQL server's root account is unprotected. (25172)

###SMRT Portal###

* Clicking the **Save** button more than once changes some job parameters. (25812)
* Administrator users should able to select and delete multiple jobs on the **View Data** page. (24912)
* The ``RS_Subreads`` protocol with barcoding does **not** filter barcoded FASTQ files by quality. (25179)
* The ``RS_ReadsOfInsert`` protocol with barcoding should include an option to trim barcodes. (24510)
* The ``RS_ReadsOfInsert_Mapping`` protocol should include barcode support. (25699)
* Every ``RS_`` protocol should include a spike-in control module. (24163)

###SMRT Portal Reports###

* In the **Diagnostic - Loading Report**, overloaded cells should be flagged more clearly and accurately. (23856)
* The **Diagnostic - Adapters Report** underestimates the Adapter Dimers by a large margin. (20357)

###SMRT Pipe###

* The pre-filter reads should be High Quality only. (22980)

###SMRT Pipe - Long-Amplicon Analysis###

* Too many reads are required to generate a reasonable consensus for more than 3 PCR products. (25717)
* Similar settings with sufficient coverage produce inconsistent results for dinucleotide regions, depending on minor differences in selection of input reads. (25683)
* In a mixed population of 3 to 5 kb products, the software occasionally truncates a few hundred bases from the 5 kb products. (25688)
* For some specific cases (a large indel, a single base difference, or misalignment), some alleles are missing. (25439, 25078, 25347)

###SMRT Pipe - Base Modification###

* The Motif Finder software does **not** work well with high-GC genome base modifications. (24315)

***

For Research Use Only. Not for use in diagnostic procedures. © Copyright 2010 - 2014, Pacific Biosciences of California, Inc. All rights reserved. Information in this document is subject to change without notice. Pacific Biosciences assumes no responsibility for any errors or omissions in this document. Certain notices, terms, conditions and/or use restrictions may pertain to your use of Pacific Biosciences products and/or third party products. Please refer to the applicable Pacific Biosciences Terms and Conditions of Sale and to the applicable license terms at http://www.pacificbiosciences.com/licenses.html.
**P/N 100-382-300**