* [Introduction](#Intro)
* [Installation] (#Install)
* [Using the Command Line] (#CommandLine)
 * [[Command-Line Options]]
 * [[Specifying SMRT Pipe Inputs]]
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
