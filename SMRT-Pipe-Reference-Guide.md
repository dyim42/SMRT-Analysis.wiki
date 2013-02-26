* [Introduction](#Intro)
* [Installation] (#Install)
* [Using the Command Line] (#CommandLine)
 * [Command-Line Options] (#CommandLineOptions)
 * [Specifying SMRT Pipe Inputs] (#PipeInputs)
 * [[Specifying SMRT Pipe Parameters]]
* [[SMRT Portal Protocols]]
* [[SMRT Pipe Modules and Their Parameters ]]
* [[SMRT Pipe Tools]]
* [[SMRT Pipe File Structure]]
* [[The Reference Repository]]

## <a name="Intro"></a> Introduction

This document describes the underlying command-line interface to SMRT Pipe, and is for use by bioinformaticians working with secondary analysis results.

**SMRT Pipe** is Pacific Biosciences’ underlying analysis framework for secondary analysis functions. SMRT Pipe is a python-based general-purpose workflow engine. It is easily extensible, and supports logging, distributed computation, error handling, analysis parameters, and temporary files.

In a typical installation of the SMRT Analysis Software, the SMRT Portal web application calls SMRT Pipe when a job is started. SMRT Portal provides a convenient and user-friendly way to analyze Pacific Biosciences’ sequencing data through SMRT Pipe. Power users will find that there is more flexibility and customization available by instead running SMRT Pipe analyses from the command line.

* The latest version of SMRT Pipe is available **here**.

* SMRT Pipe can also be accessed using the Secondary Analysis Web Services API. For details, see **Secondary Analysis Web Services API**.

**Note:**
Throughout this documentation, the path ``/opt/smrtanalysis`` is used to refer to the installation directory for SMRT Analysis (also known as ``$SEYMOUR_HOME``). Replace this path with the path appropriate to your installation when using this document.

## <a name="Install"></a> Installation

SMRT Pipe is installed as part of the SMRT Analysis software installation.

For details, see [SMRT Analysis Software Installation](https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Analysis-Software-Installation-%28v1.4.0%29).

## <a name="CommandLine"></a> Using the Command Line

In a typical SMRT Analysis installation, SMRT Pipe is in your path after sourcing the ``setup.sh file``. To do so, enter the following:
```
. /opt/smrtanalysis/etc/setup.sh
```

**Note**: Make sure to replace ``/opt/smrtanalysis`` with the path to your SMRT Analysis installation.

To check that SMRT Pipe is available, enter the following:
```
smrtpipe.py --help
```

This displays a help message describing how to run smrtpipe.py and all of the available command-line options.

You invoke SMRT Pipe with the following command:
```
smrtpipe.py [--help] [options] --params=settings.xml xml:inputFile
```

Logging messages are printed to stderr as well as a log file (``log/smrtpipe.log``). It is standard practice to pipe the stderr messages to a file using redirection in your shell, for example appending 
``&> smrtpipe.err`` to the command line if running under bash.

### <a name="CommandLineOptions"></a> Command Line Options

Following are some of the available options for invoking ``smrtpipe.py``:

```
-D key=value
```

* Overrides a configuration variable. Configuration variables are key-value pairs that are read from the global file ``smrtpipe.rc`` before starting an analysis. An example is the ``NPROC`` variable which controls the number of simultaneous processors to use during the analysis. To restrict SMRT Pipe to 4 processors, use ``-D NPROC=4``.

```
--debug
```
* Activates debugging output in the stderr and log outputs. To set this flag as a default, specify ``DEBUG=True`` in the ``smrtpipe.rc`` file.

```
--distribute
```
* Distributes the computation across a compute cluster. For information on onfiguring SMRT Pipe for a distributed computation environment, see SMRT Analysis Software Installation. (Add link)

```
--help
```
* Displays information about command-line usage and options, and then exits.

```
--noreports
```
* Turns off the production of XML/HTML/PNG reports.

```
--nohtml
```
* Turns off the conversion of XML reports into HTML. (This conversion **requires** that Java be installed.)

```
--output=outputDir
```

* Specifies a root directory to use for all SMRT Pipe outputs for this analysis. SMRT Pipe places outputs in this directory, as well as in data, results, and log subdirectories.

```
params=params.xml
```
* Specifies a settings XML file for running the pipeline analysis. If this option is **not** specified, SMRT Pipe prints a message and then exits.

```
--totalCells
```
* Specifies that if the number of cells in the job is less than ``totalCells``, the job is **not** marked complete when it finishes. Data from additional cells will be appended to the outputs, until the number of cells reaches ``totalCells``. 

```
--recover
```
* Attempts to rerun a SMRT Pipe analysis starting from the last successful stage. The same initial arguments should be specified in this case.

```
--version
```
* Displays the version number of SMRT Pipe and then exits.

```
--kill
```
* Kills a SMRT Pipe job running in the current directory. This works with ``output``.

### <a name="PipeInputs"></a> Specifying SMRT Pipe Inputs

The input file is an XML file specifying the sequencing data to process. Generally, you specify the inputs as URIs (Universal Resource Identifiers) which are resolved by code internal to SMRT Pipe. In practice, this is most useful to large enterprise users that have a data management scheme and are able to modify the SMRT Pipe code to include their own resolver.

The simpler way to specify inputs is to fully resolve the path to each input file, which is almost always a bas.h5 file. The script ``fofnToSmrtpipeInput.py`` is provided to convert a file of bas.h5 file names (a "file of file names" file) to the input format expected by SMRT Pipe. If ``my_inputs.fofn`` looks like
```
/share/data/run_1/m100923_005722_00122_c15301919401091173_s0_p0.bas.h5
/share/data/run_2/m100820_063008_00118_c04442556811011070_s0_p0.bas.h5
```
then it can be converted to a SMRT Pipe input XML file by entering:
```
fofnToSmrtpipeInput.py my_inputs.fofn > my_inputs.xml
```
Following is the resulting XML file:
```
<?xml version="1.0"?>
<pacbioAnalysisInputs>
 <dataReferences>
    <url ref="run:0000000-0000"><location>/share/data/
    run_1 m100923_005722_00122_c15301919401091173_s0_
    <url ref="run:0000000-0001"><location>/share/data/
    run_2/m100820_063008_00118_c04442556811011070_s0_
 </dataReferences>
</pacbioAnalysisInputs>
```

To run an analysis using these two bas.h5 files as input, enter the following command:
```
smrtpipe.py --params=settings.xml xml:my_inputs.xml
```

The SMRT Pipe input format lets you specify annotations, such as job IDs, job names, and job comments, in a job-management environment. The ``fofnToSmrtpipeInput.py`` application has command-line options for setting these optional attributes.

**Note**: To get help for a script, execute the script with the ``--help`` option and no additional arguments. For example:
```
fofnToSmrtpipeInput.py --help
```


