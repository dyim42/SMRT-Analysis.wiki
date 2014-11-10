* [Circular Consensus Specification] (#CCS)
  * [Input Files] (#CCS_IN)
  * [Output Files] (#CCS_OUT)
  * [Command-Line Interface] (#CCS_CL)
  * [Algorithm Description]  (#CCS_ALG)
  * [A note on subreads and --minFullPasses] (#CCS_NOTE)
  * [SMRT Portal Interface] (#CCS_PORTAL)
  * [SMRT Pipe Interface] (#CCS_PIPE)
* [Amplicon Analysis] (#AA)
  * [Run Modes] (#AA_RUN)
  * [Input Files] (#AA_IN)
  * [Output Files] (#AA_OUT)
  * [Algorithm Description] (#AA_ALG)
* [Running from the Command-line] (#R_CL)
    * [Running Amplicon Analysis from SMRT Pipe] (#AA_RUN_PIPE)
    * [Amplicon Analysis Options in SMRT Pipe] (#AA_PIPE_OPT)
    * [Running Amplicon Analysis from ConsensusTools **(Not barcoded)**] (#AA_CT_No_Barcode)
    * [Running Amplicon Analysis from ConsensusTools **(Barcoded)**] (#AA_CT_Barcode)
    * [Arguments and Options] (#ARG_OPT)
      * [Barcoding Recommendations] (#ARG_BAR_REC)
      * [Analysis Recommendations] (#ARG_AN_REC)
* [Example Files] (#EX)

This document provides documentation for ``ConsensusTools.sh``, v2.3.0.

#<a name="CCS"></a> Circular Consensus Specification
Circular consensus sequencing (CCS, also known as "Reads of Insert") calculates consensus sequences from multiple “passes” around a circularized single DNA molecule (SMRTbell™ template). CCS uses the Quiver framework to achieve optimal consensus results given the number of passes available.

###<a name="CCS_IN"></a>Input Files###
The Circular Consensus module reads basecall data directly from ``bax.h5`` files (formerly, ``bas.h5`` files) supplied on the command-line or using SMRT Portal. Adapter annotations in the ``bax.h5`` file are used to find the subread intervals of the raw read.

###<a name="CCS_OUT"></a>Output Files###
The Circular Consensus module outputs standard FASTA/Q files and a ``ccs.h5`` file (similar to a ``bax.h5`` file) containing a sequence for each ZMW whose consensus sequence meets the quality filters. The filters ensure that the read made a minimum number of complete passes over the insert sequence (Default: Minimum of one full pass), and that the expected accuracy of the consensus sequence exceeds some value (Default: 90% accuracy).

If the user provides a file named ``m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.bax.h5``
as input to the ``P_CCS`` module, the workflow outputs files named:

```
• m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.fasta
• m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.fastq
• m130524_055855_sherri_c100525322550000001823081109281363_s1_p0.1.ccs.h5
```
in the job output data directory.

###<a name="CCS_CL"></a>Command-Line Interface###
The command-line interface to invoke CCS within a SMRT Analysis installation is:

```
ConsensusTools CircularConsensus
   -q <outFastq>          # default <outFastq> = <file>.fastq
   -f <outFasta>          # default <outFasta> = <file>.fasta
   --h5 <outH5>           # default <outH5> = <file>.ccs.h5
   -n <numWorkers>        # Number of threads to use when processing ZMWs
   -c <chemistryMapping>  # Chemistry mapping xml file
   --minPredictedAccuracy # Requested accuracy threshold
   --minFullPasses        # Requested minimum number of passes
   <file>.bax.h5          # Input bax.h5 file
```

Instead of a single ``bax.h5`` file, you can also provide a file of file names (“FOFN”) of individual ``bax.h5`` files by using the ``--fofn`` flag.

In the example above, the ``bax.h5`` file listed will be used as input, and FASTA, FASTQ, and ``ccs.h5`` output files will be produced.

The ``chemistry_mapping.xml`` file produced by SMRT Pipe contains information about the sequencing
chemistry used to generate the data. The tool will automatically select the appropriate Quiver parameters based on this information.

###<a name="CCS_ALG"></a>Algorithm Description###
The PacBio RS II produces sequencing data by reading a circular SMRTbell™ molecule containing the insert DNA of
insert, flanked by hairpin adapters. During primary analysis, the raw read (“polymerase read”) is segmented by
identifying the locations of adapter sequences. The segments between adapter hits, corresponding to the insert DNA
sequence, are excised as “subreads” and are used as the starting point for CCS analysis.

A subread is sometimes termed a **pass**, as well, because it represents the sequence read from a single pass of the polymerase across the insert sequence. 

A subread is called a **full pass** if it is flanked on both ends by adapter sequence. Otherwise it is called a **partial pass.**

The subreads intervals of the raw read are determined using the adapter annotations stored in the ``bax.h5`` file. The subreads are loaded into the Quiver consensus calling framework, which iteratively refines the consensus sequence using a PacBio-specific error model, and rich per-base QVs (InsertionQV, DeletionQV, MergeQV) contained in the ``bax.h5`` file. 

For more details on the Quiver method, see our HGAP publication: http://www.nature.com/nmeth/journal/v10/n6/full/nmeth.2474.html

###<a name="CCS_NOTE"></a>A note on subreads and --minFullPasses###
The ``--minFullPasses`` flag allows control over how many (full pass) subreads are required for a consensus read to be output.

* ``--minFullPasses=0`` allows consensus to be produced for molecules with as little as one partial subread.
* ``--minFullPasses=1`` allows consensus to be produced for molecules with as little as one full subread.
* ``--minFullPasses=2`` requires at least two full subreads... and so on.

Consensus for a single subread is the subread itself, just as the mean of a list containing one item is just the item itself.

**Note:** ``--minFullPasses`` is just one among many filters available. Using ``--minFullPasses={0,1}`` may
not result in any single subread consensus reads if the ``--minPredictedAccuracy`` filter is set higher than the
average single pass accuracy of the sequencing chemistry.

###<a name="CCS_PORTAL"></a>SMRT Portal Interface###
Users of SMRT Portal can interface with CCS using the ``RS_ReadsOfInsert.1.xml`` protocol. Additionally, SMRT Portal provides an ``RS_ReadsOfInsert_Mapping.1.xml`` protocol, which performs a subsequent mapping step.

####SMRT Portal Parameters####
The following parameters are exposed in SMRT Portal:
* ``minFullPasses``:  Specifies the minimum complete subreads required to produce an output consensus read.
* `` minPredictedAccuracy``: Specifies a minimum percentage estimated accuracy for a consensus read to be output.
* ``minLength`` and ``maxLength``: Specifies the maximum/minimum length of output CCS reads.

####SMRT Portal Reports####
Reports generated in SMRT Portal for a CCS analysis include:
* A summary table of mean insert length, mean number of passes, and mean estimated consensus accuracy, for
each movie.
* A histogram of read lengths.
* A histogram of estimated consensus accuracy (“read quality”).
* A histogram of the number of passes (subreads) per CCS read.

###<a name="CCS_PIPE"></a>SMRT Pipe Interface###
Users of SMRT Pipe can interface with CCS using the ``P_CCS`` module.

# <a name="AA"></a> Amplicon Analysis
The ``AmpliconAnalysis`` module of ``ConsensusTools`` finds phased consensus sequences from a pooled set of (possibly poly-ploid) amplicons sequenced with PacBio’s Single-Molecule Real-Time technology. This software tool, officially known as **Long Amplicon Analysis (LAA**), is a computational and memory-intensive tool that relies on the Quiver framework to generate high quality consensus sequences. As such, it is generally preferable to run LAA through the SMRT Portal interface. However, it is occasionally useful to be able to run LAA from the command line to identify optimal parameter settings, or to diagnose a problem. For such cases, this document can be a useful guide.

###<a name="AA_RUN"></a>Run Modes###
AmpliconAnalysis is intended as a general solution for the analysis of PCR products generated with Single-Molecular Real-Time (SMRT) Sequencing. As such, it can be run in multiple configurations depending on the design of the experiment.

* **Pooled Polyploid Amplicons**: The default mode for AmpliconAnalysis assumes that the data contains a complex mixture of amplicons, which may come from different genes and may have multiple alleles.
* **Barcoded Polyploid Amplicons**: If passed a file of barcoding results, ``AmpliconAnalysis`` will separate
the data by barcode and run the above process on each subset.
* **Barcoded Simple Amplicons**: Another common use case is to generate consensus sequences for a large number
of simple amplicons, such as for synthetic construct validation or high-throughput screening.

###<a name="AA_IN"></a>Input Files###
Different methods of calling ``AmpliconAnalysis`` require input files in different formats. To minimize confusion, this document only assumes that you have two files: 
* A FOFN (a "File Of File Names") of the SMRT Cell data to be analyzed.
* (Optionally) A FASTA file of barcode sequences if a barcoding strategy was used.

###<a name="AA_OUT"></a>Output Files###
The ``AmpliconAnalysis`` module outputs standard FASTA/Q files containing a sequence for each phased template sequence in each coarse cluster. The tool outputs two sets of FASTA/Q files:
* ``amplicon_analysis.fasta/q`` containing the high-quality non-chimeric sequences found. 
* ``amplicon_analysis_chimeras_noise.fasta/q`` containing chimeric or low-quality sequences found.

``AmpliconAnalysis`` outputs ``amplicon_analysis_summary.csv``, containing summary information about each read. The file includes the following fields:

* ``BarcodeName`` - Name of the barcode that the reads came from. (Set to “0” for non-barcode runs.)
* ``FastaName`` - FASTA header string of the sequence.
* ``CoarseCluster`` - Number of the coarse cluster the sequence came from.
* ``Phase`` - Number of the phase of the sequence in the coarse cluster.
* ``TotalCoverage`` - Total number of reads mapped to this sequence. This may be capped using the ``numPhasingRead`` argument.
* ``SequenceLength`` - Length of the sequence.
* ``ConsensusConverged`` - ``True`` if a final consensus was reached within the allotted iterations, ``False`` otherwise.
* ``DuplicateOf`` - If there is another sequence with the exact same sequence, the name of that sequence.
* ``PredictedAccuracy`` - Predicted accuracy of the consensus sequence, derived from Quiver quality values.
* ``NoiseSequence`` - ``True`` if sequence has a low-quality consensus, corresponding to a predicted accuracy less
than 95%; ``False`` otherwise.
* ``IsChimera`` - ``True`` if the sequence is tagged as a chimeric by chimera finder, ``False`` otherwise.
* ``ChimeraScore`` - UCHIME chimera score for chimeric sequences.
* ``ParentSequenceA`` - Left parent of the chimeric sequence.
* ``ParentSequenceB`` - Right parent of the chimeric sequence.
* ``CrossoverPosition`` - Position in the chimeric sequence where the junction between the parent sequences meet.

``AmpliconAnalysis`` also outputs ``amplicon_analysis.csv``, containing coverage and quality value information at the per-base level. The file includes the following fields:

* ``BarcodeName`` - Name of the barcode that the reads came from. (Set to “0” for non-barcode runs.)
* ``FastaName`` - FASTA header string of the sequence.
* ``CoarseCluster`` - Number of the coarse cluster the sequence came from.
* ``Phase`` - Number of the phase of the sequence in the coarse cluster.
* ``TotalCoverage`` - Total number of reads mapped to this sequence. This may be capped using the ``numPhasingRead`` argument.
* ``SequenceLength`` - Length of the sequence.
* ``Position`` - Position in the sequence this read refers to.
* ``Base`` - DNA base at this position.
* ``QV`` - Quality value of the called base at this position, determined by Quiver.
* ``Coverage`` - Read coverage at this position of the sequence.

In addition, ``AmpliconAnalysis`` now also outputs ``amplicon_analysis_subreads.csv`` and ``amplicon_analysis_zmws.csv``, which contain mapping probabilities for each subread or ZMW used for all of the consensus sequences generated. The files includes the following fields:

* ``SubreadId/ZmwId`` - The name of a particular subread or ZMW used in the current run.
* ``<A Consensus Sequence Name>`` - The mapping probability for this subread or ZMW to this particular consensus.

The sequence headers in the ``amplicon_analysis.fasta/q`` files are formated as follows:
```
Barcode<BarcodeName>_Cluster<CoarseCluster>_Phase<Phase>_NumReads<TotalCoverage>
```
where field in brackets are substituted with the corresponding field string.

###<a name="AA_ALG"></a>Algorithm Description###
The ``AmpliconAnalysis`` module proceeds in four main phases: coarse clustering, fine phasing, consensus, and postprocessing.

Coarse clustering finds groups of reads coming from different amplicons. The reads from each coarse cluster proceed to the phasing step which recursively separates full-length haplotypes using a Quiver-derived phasing algorithm. The haplotypes are then polished using the Quiver algorithm to achieve a high-quality consensus sequence. Finally, a post-processing step attempts to identify and remove spurious consensus sequences and sequences representing PCR artifacts.

####Coarse Clustering####
The coarse clustering step groups reads from different amplicons into different clusters. It works by detecting
read-read overlaps, constructing an overlap graph, then clustering the overlap graph using Markov Clustering
(http://micans.org/mcl/) to break the graph into the final clusters. The final clustering step is necessary to remove false overlaps caused by chimeric reads that can arise from PCR errors or doubly-loaded ZMWs.

At the end of coarse clustering, reads in each cluster are then sorted for downstream analysis via the PageRank
algorithm (Page, Lawrence, et al. “The PageRank citation ranking: Bringing order to the web.” (1999)). This ensures that the most representative reads of the cluster are used first in the generation of consensus sequences.

####Phasing/Consensus####
The reads assigned to each cluster are loaded into the Quiver consensus calling framework, and an initial consensus of all reads is found. The per-read Quiver ‘mutation scores’ are tested for the presence of SNPs that segregate the reads into multiple haplotypes. If sufficient evidence of a second haplotype is found, the template sequence is ‘split’ into two copies and the initial set of SNPs is applied to the new copy. Then a ‘multi-template’ consensus is determined by iteratively refining the template sequences using per-read mapping posteriors and re-computing the mapping posterior of each read given the updated consensus sequences. For more details on the Quiver method, see our HGAP publication here:

http://www.nature.com/nmeth/journal/v10/n6/full/nmeth.2474.html

####Consensus Filtering####
``AmpliconAnalysis`` implements a post-processing step to flag likely PCR artifacts in the set of phased output sequences.

First, we flag consensus sequences with unusually low predicted accuracy as being probable sequencing artifacts and remove them. Next we implement a filter specific to PCR cross-over chimeras, which on average make up ~5-20% of products generated by PCR amplifications >3 kb in length.

For chimera detection, we implement the UCHIME algorithm (Edgar, Robert C., et al. “UCHIME improves sensitivity
and speed of chimera detection.” Bioinformatics 27.16(2011): 2194-2200) to detect chimeric sequences. The called
sequences are sorted in order of decreasing read coverage. The first two sequences are accepted as non-chimeric. The remaining sequences are evaluated in order. The test sequence is aligned to non-chimeric sequences found so far. Crossovers between all pairs of non-chimeric sequences are checked to see if they would yield a sequence very close to the test sequence. If one is found, the test sequence is marked as chimeric. If not, the test sequence is added to the list of non-chimeric sequences.

# <a name="R_CL"></a> Running from the Command-line
There are two ways to call Long Amplicon Analysis from the command-line. The first is to call it with SMRT Pipe, the PacBio data analysis workflow engine. This enables the process to generate a number of useful diagnostic summaries and reports, and allows such jobs to be integrated into and visualized with an existing installation of SMRT Portal.

The second method of calling LAA is **directly**, by calling ``ConsensusTools.sh``. Using this approach is generally faster and more flexible than using a SMRT Pipe protocol, at the expense of not generating many diagnostics nor being integratable into SMRT Portal.

###Run Modes###
``AmpliconAnalysis`` can be run in multiple configurations, as described earlier. The requirements for those configurations are as follows:

*  **Pooled Polyploid Amplicons**: Default. Requires input data as a FOFN or *.Bas.h5 file.
* **Barcoded Polyploid Amplicons**: Default. Requires input data as a FOFN or *.Bas.h5 and a FOFN of barcoding
results.
* **Barcoded Simple Amplicons**: Optional. Run either of the above methods with the ``–noClustering`` and ``–
noPhasing`` flags.

###Technical Note###
Most local systems will **not** have enough processors or memory to run LAA in a timely fashion, so LAA needs to be submitted as a shell script to a local computer cluster with SMRT Analysis installed. For simplicity, commands are shown as they would be invoked from the terminal, even though it is assumed that they will be run as part of a shell script. (Sample shell scripts and XML files are provided [here] (#EX).)

##<a name="AA_RUN_PIPE"></a>Running Amplicon Analysis from SMRT Pipe##

**1)** First, start by declaring as variables the three items needed to run a job using SMRT Pipe: 1) The FOFN
of input data, 2) The desired output directory, and 3) The path to the local installation of SMRT Analysis:
```
~$ export INPUT=/path/to/input/data/fofn
~$ export OUTPUT=/path/to/desired/output/directory
~$ export SMRT=/path/to/SMRT/Analysis/install/directory
```
**2)** We use a tool named ``SMRTwrap`` and SMRT Pipe to run commands within the SMRT Analysis environment,
which is located in the ``/smrtcmds/bin`` directory. Create aliases for easy access:
```
~$ alias smrtwrap=’$SMRT/smrtcmds/bin/smrtwrap’
~$ alias smrtpipe=’$SMRT/smrtcmds/bin/smrtpipe’
```
**3)** Next the input data must be converted into an XML format that can be read by SMRT Pipe. Fortunately,
Pacific Biosciences provides a convenient python tool for doing just that:
```
~$ smrtwrap fofnToSmrtpipeInput.py $INPUT > input.xml
```
**4)** Write or customize an existing ``params.xml`` file so that it contains the desired modules and settings for the current run of ``AmpliconAnalysis``. Two examples, one with barcoding and one without, are available
in ``sample_barcode_params.xml`` and ``sample_nobarcode_params.xml``.

**Note:** The ``P_Fetch`` and ``P_Filter`` modules are **required** to do the background loading of the data. ``P_Barcode`` is required **only** if your data is barcoded.

**5)** SMRT Pipe expects the output directory to already exist, so create the output directory manually: ``~$ mkdir $OUTPUT``

**6)** Call the master SMRT Pipe script with the ``samples.xml`` file, ``params.xml`` file, and output directory passed as named parameters:
```
~$ smrtpipe --output=$OUTPUT --params=params.xml xml:sample.xml
```
Sample ``params.xml`` files, both with and without Barcoding, are provided [here] (#EX).)

###<a name="AA_PIPE_OPT"></a>Amplicon Analysis Options in SMRT Pipe###
Only a subset of the most relevant options available through SMRT Pipe are listed here. Descriptions and defaults for these options can be found in the appendix.

Barcoding Options (``P_Barcode`` module)
* ``adapterSidePad``
* ``insertSidePad``
* ``scoreMode``
* ``scoreFirst``
* ``minBarcodeScore`` (as “score”)

Analysis Options (``P_AmpliconAnalysis`` module)
* ``minLength``
* ``minReadScore``
* ``minSnr``
* ``maxReads``
* ``maxPhasingReads``
* ``ignoreEnds``
* ``trimEnds``
* ``takeN``
* ``noClustering``
* ``noPhasing``

##<a name="AA_CT_No_Barcode"></a>Running Amplicon Analysis from ConsensusTools **(Not barcoded)**##

**1)** First, start by declaring as variables the three items needed to run a job using SMRT Pipe: 1) The FOFN
of input data, 2) The desired output directory, and 3) The path to the local installation of SMRT Analysis:
```
~$ export INPUT=/path/to/input/data/fofn
~$ export OUTPUT=/path/to/desired/output/directory
~$ export SMRT=/path/to/SMRT/Analysis/install/directory
```
**2)** We use a tool named ``SMRTwrap`` to run commands within the SMRT Analysis environment,
which is located in the ``/smrtcmds/bin`` directory. Create an alias for easy access:
```
~$ alias smrtwrap=’$SMRT/smrtcmds/bin/smrtwrap’
```
**3)** Next we can invoke Amplicon Analysis through it’s wrapper in ``ConsensusTools``. NOTE: The internal name for Long Amplicon Analysis is simply ``AmpliconAnalysis``:
```
~$ smrtwrap ConsensusTools.sh AmpliconAnalysis <Options and Arguments>
```
**4)** A sample invocation for analyzing a mixture of the 3 HLA Class I genes, HLA-A, HLA-B, and HLA-C, might
look as follows:
```
~$ smrtwrap ConsensusTools.sh AmpliconAnalysis --maxReads 2000
--minLength 3000 --minSnr 4.0 --ignoreEnds 30 --output $OUTPUT 
--numThreads 15 --fofn $INPUT
```
**Note**: The only required input to ``AmpliconAnalysis`` is a raw data file. This can be passed in directly as positional arguments, or as a text file of file names (a "FOFN") using the ``–fofn`` option.

##<a name="AA_CT_Barcode"></a>Running Amplicon Analysis from ConsensusTools **(Barcoded)**##

**1)** In addition to the inputs required for a non-barcoded invocation of ``AmpliconAnalysis``, analysis of a barcoded sample **also** requires a FASTA file with the sequences of the barcodes used and the desired output locations for the barcode analysis:
```
~$ export SMRT=/path/to/SMRT/Analysis/install/directory
~$ export INPUT=/path/to/input/data/fofn
~$ export OUTPUT=/path/to/desired/output/directory
~$ export BARCODES=/path/to/barcode/fasta
~$ export BARCODE_OUTPUT=/path/to/desired/barcode/output/directory
~$ export BARCODE_FOFN=/path/to/desired/barcode/fofn
```
**2)** We use a tool named ``SMRTwrap`` to run commands within the SMRT Analysis environment,
which is located in the ``/smrtcmds/bin`` directory. Create an alias for easy access:
```
~$ alias smrtwrap=’$SMRT/smrtcmds/bin/smrtwrap’
```
**3)** The PacBio barcoding utility, ``pbbarcode``, much like SMRT Pipe, also expects the output directory to already exist, so you must create the output directory manually: ``~$ mkdir $BARCODE_OUTPUT``

**4)** Next, we call the barcoding utility to label the individual wells (ZMWs) from the input data with their barcode, if possible. Note that the settings for ``adapterSidePad``, ``insertSidePad``, and ``scoreMode`` are determined by the design of the barcoded PCR primers - here we assume the design was the PacBio’s recommended design:
```
~$ smrtwrap pbbarcode labelZmws $BARCODES $INPUT
--nProcs 15 --adapterSidePad 5 --insertSidePad 0
--scoreMode paired --outDir  $BARCODE_OUTPUT
--outFofn $BARCODE_FOFN
```
**5)** Finally, we invoke Amplicon Analysis through its wrapper in ``ConsensusTools``, exactly as we would do in
the non-barcoded case - except that we must also invoke the ``–barcode option`` and point it to the barcode FOFN
generated above:
```
~$ smrtwrap ConsensusTools.sh AmpliconAnalysis --maxReads 2000
--minLength 3000 --ignoreEnds 50 --barcode $BARCODE_FOFN
--output $OUTPUT --numThreads 15 --fofn $INPUT
```
**Note**: The only required input to ``AmpliconAnalysis`` is a raw data file. This can be passed in directly as positional arguments, or as a text file of file names (a "FOFN") using the ``–fofn`` option.

## <a name="ARG_OPT"></a> Arguments and Options
There are more options available for Long Amplicon Analysis than are described in this document, and the available
options change with each released version of LAA. To see a **full** set of the available command-line options, invoke the following command from within a SMRT Analysis environment: 
```
~$ ConsensusTools.sh AmpliconAnalysis --help
```
Barcoding is handled by its own module, but options relevant to ``AmpliconAnalysis`` are described here for convenience. View a full list of barcode-related options by invoking:
```
~$ pbbarcode --help
```
###Barcoding Options###
* ``adapterSidePad``: Number of padded bases to expect between the SMRTbell™ adapter and the barcode. (Default=``4``)
* ``insertSidePad``: Number of padded bases to expect between the barcode and the primer. (Default=``4``)
* ``scoreMode (symmetric, paired)``: The mode in which barcodes should be scored. (Default=``symmetric``)
* ``scoreFirst``: Whether to attempt to score the left-most barcode in a ZMW. (Default=``False``)

###AmpliconAnalysis Options (Multiplexing/Barcoding)###
* ``barcodes``: File of file names containing *.bc.h5 files of barcoding data to use.
* ``doBc``: Specify a subset of all barcode pairs to process. (Default=``All``)
* ``minBarcodeScore``: Minimum average barcode score to require of barcoded subreads. (Default=``0``)
* ``whiteList``: A list of subreads to use in TXT or FASTA format. **Note: This option is incompatible with barcoding.**

###AmpliconAnalysis Options (General)###
* ``fofn``: File of file names containing *.bas.h5 files of sequencing data to use.
* ``minLength``: Minimum length to require from all subreads used. (Default=``3000``)
* ``minReadScore``: Minimum ReadScore to require from all subreads used. (Default=``0.75``)
* ``minSnr``: Minimum signal-to-noise ratio to require from all subreads used. (Default=``3.0``)
* ``maxReads``: Maximum number of subreads to use per barcoded sample. (Default=``2000``)
* ``maxPhasingReads``: Maximum number of subreads to use for allelic phasing. (Default=``500``)
* ``ignoreEnds``: Number of bases to ignore for phasing purposes from each end. (Default=``0``)
* ``trimEnds``: Number of bases to trim from the ends of each consensus sequence. (Default=``0``)
* ``numThreads``: Maximum number of processors to use during Amplicon Analysis. (Default=``1``)
* ``noClustering``: Disable the coarse clustering step and skip to the fine phasing step. (Default=``False``)
* ``noPhasing``: Disable the fine phasing step and skip to the consensus step. (Default=``False``)
* ``takeN``: Report only the top N consensus sequences from each barcoded sample. (Default=``0``)
* ``fastxByBarcode``: Separate consensus sequences into different files by barcode. (Default=``False``)

Most options share the same name when called from the command-line or with SMRT Pipe. Options where the names
differ, or where the options are made available through SMRT Portal as well, are listed below:

![roi_explained](https://s3.amazonaws.com/files.pacb.com/FR_Github/FR_ConsensusTools_Table.png)

**(1)** These options are **reversed** in SMRT Portal, i.e. uncheck the Phase Alleles check-box to add the associated ``–noPhasing`` flag to the command-line.

**(2)** This option must be added to the ``P_Barcode`` module of the SMRT Pipe protocol instead of the
``P_AmpliconAnalysis`` module.

**(3)** This option is displayed under the **Barcode** tab of the Long Amplicon Analysis protocol.

##<a name="ARG_BAR_REC"></a>Barcoding Recommendations##

1. ``adapterSidePad``, ``insertSidePad``, ``scoreMode``: These options must reflect the experimental design of the sample. If you do no know the correct settings for these options, please ask the person who ran your sample.
2. ``scoreFirst``: The left-most scored barcode tends to be lower-scoring and less trustworthy, but may be used in
conjunction with ``minBarcodeScore`` (see below). In low-multiplexed samples where coverage is high, this
option should be left off; however it may be useful for increasing yield in highly-multiplexed samples.
3. ``nProcs``: The number of processors to use. Usually set to one less than the number of available processors on the cluster node to be used.

##<a name="ARG_AN_REC"></a>Analysis Recommendations##

1. ``minLength``:  The most important setting for ``AmpliconAnalysis`` is the minimum subread length filter. For the algorithm to work efficiently, most subreads must cover most of the length of the target amplicons. In general, the minimum length should be between 75-95% the length of the smallest target amplicon. A cutoff that is
too short leads to truncated products and problems with clustering, while a cutoff that is too high can lead to
missing or reduced coverage of some alleles.
2. ``ignoreEnds``: This is the other key setting for reducing the occurence of spurious or duplicate sequence clusters, and thus overall output sequence quality. Errors introduced by primers during PCR, particularly due to degenerate bases, show up as allelic differences during Amplicon Analysis. Careful setting of this option will prevent this without sacrificing sensitivity. ``IgnoreEnds`` should be set to the length of the longest primer (including barcode) used, usually 30-50 bp.
3. ``minBarcodeScore``:  If data from a multiplexed, barcoded run of amplicons is still generating spurious amplicons after setting the ``ignoreEnds`` options, the cause may be crosstalk between barcodes. The ``minBarcodeScore`` option from the command-line can reduce this cross-talk at the expense of some yield. ``MinBarcodeScore`` should be set to approximately the length of the full barcode sequence used (including any padding), or ~14-18 for the recommended 16mer barcodes.
4. ``minSnr``: This option is the best available over-all quality filter for Amplicon Analysis. Higher values will
reduce the number of spurious consensus sequences and homopolymer indel errors at the expense of sample
yield. These improvements are noticeable up to an SNR cut-off of ~4.0, with diminishing returns past that up to
a minimum SNR of ~6.0.
5. ``minReadScore``: This option is generally **not** useful as a filter, and should be avoided in favor of using ``minSnr`` whenever possible.
6. ``maxPhasingReads``: Unless working with samples with highly skewed mixtures of alleles, the default setting
should work for almost all samples.
7. ``maxReads``: To ensure the highest quality consensus sequences, this should be set high enough to allow
for all gene clusters to get the full 500 reads used for phasing. Since no mixture of PCR products is perfectly
equal, slightly more reads must be used to ensure sufficient coverage of the rarest product. In general, we
recommend a setting of ~700 reads per expected locus. So ~2000 reads for a mixture of 3 gene products, and
~3500 reads for a mixture of 5 gene products.
8. ``numThreads``: The number of processors to use. Usually set to one less than the number of available processors on the cluster node to be used.

## <a name="EX"></a> Example Files

###Sample SMRT Pipe parameter file (No barcoding)
```
<?xml version="1.0"?>
<smrtpipeSettings>
   <module name="P_Fetch"/>
   <module name="P_Filter"/>
   <module name="P_AmpliconAssembly">
     <param name="maxReads">
       <value>2000</value>
     </param>
     <param name="maxPhasingReads">
       <value>500</value>
     </param>
     <param name="minLength">
       <value>3300</value>
     </param>
     <param name="minSnr">
       <value>4.0</value>
     </param>
   </module>
</smrtpipeSettings>
```

###Sample SMRT Pipe parameter file (Barcoded)
```
<?xml version="1.0"?>
<smrtpipeSettings>
   <module name="P_Fetch"/>
   <module name="P_Filter"/>
   <module name="P_Barcode">
     <param name="barcode.fasta">
       <value>/path/to/barcode/fasta</value>
     </param>
     <param name="mode">
       <value>paired</value>
     </param>
     <param name="adapterSidePad">
       <value>5</value>
     </param>
     <param name="insertSidePad">
       <value>0</value>
     </param>
   </module>
   <module name="P_AmpliconAssembly">
     <param name="maxReads">
       <value>2000</value>
     </param>
     <param name="maxPhasingReads">
       <value>500</value>
     </param>
     <param name="minLength">
       <value>3000</value>
     </param>
     <param name="minSnr">
       <value>4.0</value>
     </param>
   </module>
</smrtpipeSettings>
```

###Sample SMRT Analysis Shell script (No barcoding)

**WARNING**: This script assumes you are working from a computing cluster with 16-processors and at least 4 GB of
RAM.

```
export   SMRT=~/builds/smrtanalysis-2.2.0
export   INPUT=non_barcoded_input.fofn
export   OUTPUT=non_barcoded_output
source   $SMRT/etc/setup.sh
ConsensusTools.sh AmpliconAssembly --maxReads 2000  \
                                   --minLength 3000 \
                                   --minSnr 4.0     \
                                   --output $OUTPUT \
                                   --numThreads 15  \
                                   --fofn $INPUT    \
```

###Sample SMRT Analysis Shell script (Barcoded)

**WARNING**: This script assumes you are working from a computing cluster with 16-processors and at least 4 GB of
RAM.
```
export   SMRT=~/builds/smrtanalysis-2.2.0
export   INPUT=barcoded_input.fofn
export   OUTPUT=barcoded_output
export   BARCODES=barcodes.fasta
export   BARCODE_OUTPUT=barcoded_input_barcoding
export   BARCODE_FOFN=barcoded_input_barcoding.fofn
source   $SMRT/etc/setup.sh
mkdir    $BARCODE_OUTPUT
pbbarcode labelZmws $BARCODES                               \
                    $INPUT                                  \
                    --nProcs 15                             \
                    --adapterSidePad 5                      \
                    --insertSidePad 0                       \
                    --scoreMode paired                      \
                    --outDir $BARCODE_OUTPUT                \
                    --outFofn $BARCODE_FOFN
ConsensusTools.sh AmpliconAssembly --maxReads 2000          \
                                   --minLength 3000         \
                                   --barcodes $BARCODE_FOFN \
                                   --output $OUTPUT         \
                                   --numThreads 15          \
                                   --fofn $INPUT            \
```
***

For Research Use Only. Not for use in diagnostic procedures. © Copyright 2010 - 2014, Pacific Biosciences of California, Inc. All rights reserved. Information in this document is subject to change without notice. Pacific Biosciences assumes no responsibility for any errors or omissions in this document. Certain notices, terms, conditions and/or use restrictions may pertain to your use of Pacific Biosciences products and/or third party products. Please refer to the applicable Pacific Biosciences Terms and Conditions of Sale and to the applicable license terms at http://www.pacificbiosciences.com/licenses.html.   **P/N 100-405-100**