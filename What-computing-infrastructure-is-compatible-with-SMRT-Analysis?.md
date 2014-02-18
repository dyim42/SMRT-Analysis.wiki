SMRT Analysis can generally be deployed on four different computing infrastructure types.  We recommend and support deployment on a multi-node cluster computing environment, though it is possible, but unsupported to install SMRT Analysis on other computing environments as well.  Considerations for typical deployment scenarios are described below:

## 1. Multi-node clusters
For production-level processing of multiple SMRT Cells and analyses per day, a multi-node cluster is necessary.  SMRT Analysis can be configured to use SGE, PBS, or LSF job-management systems. SGE is preferred and most extensively tested.  UGE is similar enough to SGE such that it can be configured exactly the same way as SGE, though we do not do any testing on UGE.  If you are interested in large genome (> 200 Mb) assemblies, you must use SGE and provide a custom `.spec` file to to use with Celera Assembler.

###Data storage considerations
By default, All PacBio Data will only occupy four directories on your file system:

**1. Install directory** The installation script runs only once on the head-node.  The script places all executables and files under an installation directory that must be cross-mounted on all compute nodes.  We recommend that you install SMRT Analysis under `/opt`.

**2. TMP directory** SMRT Analysis uses a temporary directory that is local to all nodes and not cross-mounted, which allows for fast I/O operations.  We recommend that you create a local directory on each compute node named `/tmp/smrtanalysis`.

**3. Userdata directory** SMRT Analysis stores all analysis data under a userdata directory that expands as more jobs are executed.  We recommend that you create a cross-mounted directory at `/data/pacbio/smrtanalysis_userdata`.

**4. PacBio raw data directory** SMRT Analysis can import raw data from the PacBio RS from anywhere on the filesystem, however only one directory can be specified in RS_Remote when setting up a run on the PacBio RS.  We recommend designate this directory to be a cross-mounted directory at `/data/pacbio/rawdata`.


###Hardware considerations
CPU and memory requirements are detailed in the [SMRT Analysis installation guide](https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Analysis-Software-Installation-v2.1#-minimum-hardware-requirements).

## 2. High-powered single-node computer
It is possible to install SMRT analysis on a single high-powered computer if it meets or exceeds the sum of the [minimum CPU and memory requirements for a multi-node cluster] (https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Analysis-Software-Installation-v2.1#-minimum-hardware-requirements). There is a risk in having multiple jobs fail at the same time when resources are exhausted.  This is because jobs are not manged by any queuing system such as SGE, PBS, or LSF.  Therefore, if users initiate many jobs at once, the computer will try to allocate all CPU and memory resources at once, causing failures on all jobs when these resources are exhausted.  

## 3. Commodity Laptop or Desktop computer
It is possible but not recommended to install SMRT Analysis on a commodity Laptop or Desktop computer as these systems typically do not meet [minimum hardware requirements] (https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Analysis-Software-Installation-v2.1#-minimum-hardware-requirements).  SMRT analysis must be installed on Ubuntu or CentOS Linux operating systems and cannot be installed directly on Windows or Mac OS.  However, you may use VMware Player, VirtualBox, or Vagrant to host a linux virtual machine image on top of Windows or Mac.  The experimental instructions are provided [here](https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/SMRT-Analysis-2.0.1-Virtual-Machine-Install-(Experimental)).  The risk is exactly the same as that described scenario 2, however, the computing resources are even more limited, and you might only be able to run one analysis job at a time.  Some jobs may not have sufficient resources to complete.

### 4. Amazon Machine Instance
If you do not have any computing resources available, you may consider running SMRT Analysis on the Amazon Elastic Compute Cloud (EC2) infrastructure.  We provide a publically accessible and SMRT-Analysis-specific Amazon Machine Image (AMI)for every SMRT Analysis release.  Detailed install instructions are provided [here] (https://s3.amazonaws.com/files.pacb.com/software/smrtanalysis/2.1.0/Doc/Running%20SMRT%20Analysis%20on%20Amazon.pdf)

