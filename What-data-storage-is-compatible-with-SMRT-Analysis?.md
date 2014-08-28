This article describes data storage considerations when installing SMRT Analysis, especially after purchasing a PacBio RS II instrument. See the article on [operating system and computational infrastructure considerations] (https://github.com/PacificBiosciences/SMRT-Analysis/wiki/What-computing-infrastructure-is-compatible-with-SMRT-Analysis%3F) for additional considerations.


## Disk usage
We recommend 10 TB of storage for all PacBio related analyses.  Each SMRT Cell generates roughly 5-8 Gb of data, and the PacBio RS II can sequence roughly 8 SMRT Cells per day.  This means that disk space occupied by raw data alone can expand to ~7.3 Tb if continuously sequencing for 6 months.  Each SMRT Portal job may also add ~1Gb to disk space, and one SMRT Cell can be analyzed multiple times.  Looking forward, we do anticipate increases in instrument throughput, which also increases the disk usage overall.

##File system considerations
The **only** supported file system is NFS and we have only tested SMRT Analysis on NFS.  There are several known bugs associated with alternate or distributed file systems such as GlusterFS.  One workaround for these problems is to install the software on a local directory first.  Then move to the smrtanalysis install directory manually to a mounted directory on the file system.

##Directory structure considerations
By default, All PacBio Data will only occupy four directories on your file system:

**1. Install directory** The installation script runs only once on the head-node.  The script places all executables and files under an installation directory that must be cross-mounted on all compute nodes.  We recommend that you install SMRT Analysis under `/opt`.

**2. TMP directory** SMRT Analysis uses a temporary directory that is local to all nodes and not cross-mounted, which allows for fast I/O operations.  We recommend that you create a local directory on each compute node named `/tmp/smrtanalysis`.

**3. Userdata directory** SMRT Analysis stores all analysis data under a userdata directory that expands as more jobs are executed.  We recommend that you create a cross-mounted directory at `/data/pacbio/smrtanalysis_userdata`.

**4. PacBio raw data directory** SMRT Analysis can import raw data from the PacBio RS II from anywhere on the filesystem, however only one directory can be specified in RS_Remote when setting up a run on the PacBio RS II.  We recommend designate this directory to be a cross-mounted directory at `/data/pacbio/rawdata`.


##Network Connectivity considerations
See the network diagram provided in the "computer requirements" section of the PacBio RS II Site preparation document.  The PacBio RS II requires four IP addresses and data can be transferred to the SMRT Analysis Server via three methods.  Please open the port required for the data transfer method of your choice.   