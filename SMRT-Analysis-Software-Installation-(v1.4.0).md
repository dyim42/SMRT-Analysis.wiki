# Introduction #
* This document describes the basic requirements for installing SMRT Analysis® v1.4.0 on a customer system.
* This document is for use by Field Service and Support personnel, as well as Customer IT.

# System Requirements
## Operating Systems##
* SMRT Analysis is **only** supported on English-language Ubuntu 10.0.4 and later and English-language CentOS 5.6 and later.
* SMRT Analysis **cannot** be installed on the Mac OS or Windows.
* Users with alternate versions of Ubuntu or CentOS will likely encounter library errors when running an initial analysis job. The errors in the smrtpipe.log file indicate which libraries are needed. Install any missing libraries on your system for an analysis job to complete successfully.

## Running SMRT Analysis in the Cloud ##
Users who do not have access to a server with CentOS 5.6 or later or Ubuntu 10.0.4 or later can use the public Amazon Machine Image (AMI). For details, see the document Running SMRT Analysis on Amazon, 
available from the PacBio® Developer’s Network at http://www.pacbiodevnet.com.

## Software Requirement ##
* MySQL 5
* bash
* Perl (v5.8.8)
* liblapack.so.3gf

### Ubuntu:###
* ``aptitude install libxml-parser-perl`` (Perl XML parser)
* ``aptitude install mysql-server``
* ``aptitude install libssl0.9.8``
* ``aptitude install libgfortran3``
* ``aptitude install liblapack3gf``

### CentOS:###
* ``yum install perl-XML-Parser.x86_64`` (Perl XML parser)
* ``yum install libgfortran``
* ``yum install compat-libgfortran-41``
* ``yum install openssl``
* ``yum install openssl098e``

### Client web browser: ###
We recommend using Firefox® 15 or Google Chrome® 21 web browsers to run SMRT Portal for consistent functionality. We also support Apple’s Safari® and Internet Explorer® web browsers; however some features may not be optimized on these browsers.

### Client Java: ###
To run SMRT View, we recommend using Java 7 for Windows (Java 7 64 bit for users with 64 bit OS), and Java 6 for the Mac OS.

## Minimum Hardware Requirements##
### 1 head node:###
* Minimum 16 GB RAM. Larger references such as human may require 32 GB RAM.
* Minimum 250 GB of disk space

### 3 compute nodes:###
* 8 cores per node, with 2 GB RAM per core
* Minimum 250 GB of disk space per node
* To perform de novo assembly of large genomes using the Celera® Assembler, one of the nodes will need to have considerably more memory. See the Celera Assembler home page for recommendations: http://wgs-assembler.sourceforge.net/.

### Data storage:###
* 10 TB (Actual storage depends on usage.)

### Network File System Requirement###
* NFS mounts to the input locations (metadata.xml, bas.h5 files, and so on).
* NFS mounts to the output locations ``($SEYMOUR_HOME/common/userdata)``.
* ``$SEYMOUR_HOME`` should be viewable by all compute nodes.
* Compute nodes must be able to write back to the job directory.

# Installation and Upgrade Summary#
Following are the steps for installing SMRT Analysis v1.4.0. For further details, click on the individual steps.

| Step | Installation and Upgrade Summary - SMRT Analysis v1.4.0                                       |
| ---- | ----------------------------------------------------------------------------------------------|
|  1   | Select an installation directory to assign to the $SEYMOUR_HOME environmental variable. In    |   |      | this summary, we use /opt/smrtanalysis.                                                       |
| ---- | ----------------------------------------------------------------------------------------------|