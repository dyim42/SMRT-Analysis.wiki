# Introduction #
* This document describes the basic requirements for installing SMRT Analysis® v1.4.0 on a customer system.
* This document is for use by Field Service and Support personnel, as well as Customer IT.

# System Requirements
## Operating System##
* SMRT Analysis is **only** supported on English-language Ubuntu 10.0.4 and later and English-language CentOS 5.6 and later.
* SMRT Analysis **cannot** be installed on the Mac OS or Windows.
* Users with alternate versions of Ubuntu or CentOS will likely encounter library errors when running an initial analysis job. The errors in the ``smrtpipe.log`` file indicate which libraries are needed. Install any missing libraries on your system for an analysis job to complete successfully.

## Running SMRT Analysis in the Cloud ##
Users who do **not** have access to a server with CentOS 5.6 or later or Ubuntu 10.0.4 or later can use the public Amazon Machine Image (AMI). For details, see the document **Running SMRT Analysis on Amazon**, 
available from the PacBio® Developer’s Network at http://www.pacbiodevnet.com.

## Software Requirement ##
* MySQL 5
* bash
* Perl (v5.8.8)

### Ubuntu:###
* ``- aptitude install mysql-server libxml-parser-perl liblapack3gf libssl0.9.8``

### CentOS 5:###
* ``- yum install mysql-server perl-XML-Parser libgfortran libgfortran44 openssl redhat-lsb``

### CentOS 6:###
* ``- yum install mysql-server perl-XML-Parser compat-libgfortran-41 openssl098e redhat-lsb``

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
* To perform _de novo_ assembly of large genomes using the Celera® Assembler, one of the nodes will need to have considerably more memory. See the Celera Assembler home page for recommendations: http://wgs-assembler.sourceforge.net/.

### Data storage:###
* 10 TB (Actual storage depends on usage.)

### Network File System Requirement###
* NFS mounts to the input locations (metadata.xml, bas.h5 files, and so on).
* NFS mounts to the output locations ``($SEYMOUR_HOME/common/userdata)``.
* ``$SEYMOUR_HOME`` should be viewable by **all** compute nodes.
* Compute nodes must be able to write back to the job directory.

# [Installation and Upgrade Summary](https://github.com/PacificBiosciences/SMRT-Analysis/wiki/Installation-and-Upgrade-Summary)

## Bundled with SMRT® Analysis ##
The following are bundled within the application and should **not** depend on what is already deployed on the system.
* Java® 1.6
* Python® 2.5.2
* Tomcat™ 7.0.23

## Changes from SMRT® Analysis v1.3.3 ##
See **SMRT Analysis Release Notes (v1.4.0**) for changes and known issues. The latest version of the document resides on the Pacific Biosciences DevNet site; you can link to it from the main SMRT Analysis web page.


***
For Research Use Only. Not for use in diagnostic procedures. © Copyright 2010 - 2013, Pacific Biosciences of California, Inc. All rights reserved. Information in this document is subject to change without notice. Pacific Biosciences assumes no responsibility for any errors or omissions in this document. Certain notices, terms, conditions and/or use restrictions may pertain to your use of Pacific Biosciences products and/or third party products. Please refer to the applicable Pacific Biosciences Terms and Conditions of Sale and the applicable license terms at http://www.pacificbiosciences.com/licenses.html.

Pacific Biosciences, the Pacific Biosciences logo, PacBio, SMRT and SMRTbell are trademarks of Pacific Biosciences in the United States and/or certain other countries. All other trademarks are the sole property of their respective owners.