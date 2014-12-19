This article describes computing infrastructure considerations when installing SMRT Analysis. (See the article on [data storage considerations] (https://github.com/PacificBiosciences/SMRT-Analysis/wiki/What-data-storage-is-compatible-with-SMRT-Analysis%3F) for additional considerations.) SMRT Analysis can generally be deployed on four different computing infrastructure types. We recommend and support deployment on a multi-node cluster computing environment, though it is possible, but unsupported to install SMRT Analysis on other computing environments as well.  Considerations for typical deployment scenarios are described below:

## 1. Multi-node clusters
For production-level processing of multiple SMRT Cells and analyses per day, a multi-node cluster is **necessary**. SMRT Analysis can be configured to use SGE, PBS, or LSF job-management systems. 

* SGE is preferred and most extensively tested. 
* UGE is similar enough to SGE such that it can be configured exactly the same way as SGE, though we do not do any testing on UGE.  
* If you are interested in large genome (> 200 Mb) assemblies, you **must** use SGE and provide a custom `.spec` file to to use with Celera Assembler.

**Example Applications:**
 * All SMRT Analysis protocols for genomes up to 100 Mb including:
    - ``RS_HGAP_Assembly`` - _De novo_ Assembly with PacBio data only
    - ``RS_AHA_`` - Hybrid Scaffolding and gap filling of an existing assembly using PacBio long reads
    - ``RS_CeleraAssembler`` - Hybrid assembly using a short read fasta file with PacBio long reads.
 * Multiple SMRT Analysis jobs running concurrently
 * Experimental large genome assemblies >200Mb

## 2. High-powered single-node computer
It is possible to install SMRT analysis on a single high-powered computer if it meets or exceeds the sum of the [minimum CPU and memory requirements for a multi-node cluster] (https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Analysis-Software-Installation-v2.3.0#-minimum-hardware-requirements). There is a risk in having multiple jobs fail at the same time when resources are exhausted.  This is because jobs are not managed by any queuing system such as SGE, PBS, or LSF. Therefore, if users initiate many jobs at once, the computer will try to allocate all CPU and memory resources at once, causing failures on all jobs when these resources are exhausted.  

**Example Applications:**
  * All SMRT Analysis protocols for genomes up to 100 Mb including:
    - ``RS_HGAP_Assembly`` - _De novo_ Assembly with PacBio data only
    - ``RS_AHA_`` - Hybrid Scaffolding and gap filling of an existing assembly using PacBio long reads
    - ``RS_CeleraAssembler`` - Hybrid assembly using a short read fasta file with PacBio long reads.
  * Only a few SMRT Analysis jobs running concurrently

## 3. Commodity laptop or desktop computer
It is possible, but **not recommended**, to install SMRT Analysis on a commodity laptop or desktop computer as these systems typically do not meet [minimum hardware requirements] (https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Analysis-Software-Installation-v2.1#-minimum-hardware-requirements). SMRT analysis must be installed on Ubuntu or CentOS Linux operating systems and **cannot** be installed directly on Windows or Mac OS.  However, you may use ``VMware Player``, ``VirtualBox``, or ``Vagrant`` to host a Linux virtual machine image on top of Windows or Mac.  The experimental instructions are provided [here](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/SMRT-Analysis-Virtual-Machine-Install). The risk is exactly the same as that described scenario 2, however, the computing resources are even more limited, and you might only be able to run one analysis job at a time. Some jobs may not have sufficient resources to complete.

**Example Applications:**
  * Certain SMRT Analysis protocols for genomes up to 10 Mb including:
    - ``RS_HGAP_Assembly`` - _De novo_ Assembly with PacBio data only (E. coli)
  * Only one SMRT Analysis job running at a time.

## 4. Amazon Machine Instance
If you do not have any computing resources available, consider running SMRT Analysis on the Amazon Elastic Compute Cloud (EC2) infrastructure. We provide a publically accessible and SMRT-Analysis-specific Amazon Machine Image (AMI) for every SMRT Analysis release.  Detailed install instructions are provided [here] (https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/%22Installing%22-SMRT-Portal-the-easy-way---Launching-A-SMRT-Portal-AMI).

**Example Applications:**
  * Certain SMRT Analysis protocols for genomes up to 10 Mb including:
    - ``RS_HGAP_Assembly`` - _De novo_ Assembly with PacBio data only (E. coli)
  * Only one SMRT Analysis job running at a time