* [What's New?] (#whats-new)
  * [Bundled with SMRT Analysis] (#bundled-with-smrt-analysis)
  * [Release Notes] (#release-notes)
* [Quick Start Guide] (#quick-start-guide)
  * [Downloading Files] (#downloading-files)
  * [Installation Summary] (#installation-summary)
  * [Upgrade Summary] (#upgrade-summary)
* [Installation Guide] (#installation-guide)
  * [System Requirements] (#system-requirements)
    * [Hardware] (#Hardware_Requirements)
  * [Operating System] (#operating-systems)
  * [Running SMRT® Analysis in the Cloud] (#Cloud)
  * [Software Requirement] (#SoftReq)
  * [Minimum Hardware Requirements] (#HardReq)
* [Installation and Upgrade Summary] (#Summary)
  * [Step 1: Decide on a user and an installation directory] (#Bookmark_DecideInstallDir)
  * [Step 2: Create and set the installation directory $SMRT_ROOT] (#Bookmark_CreateInstallDir)
* [Installation and Upgrade Detail] (#Details)
  * [Step 3 Option 1: Run the install script] (#Bookmark_InstallDetail)
  * [Step 3 Option 2: Run the upgrade script] (#Bookmark_UpgradeDetail)
  * [Step 4: Set up distributed computing] (#Bookmark_DistributedDetail)
  * [Step 5: Set up SMRT Portal] (#Bookmark_SMRTPortalDetail)
  * [Step 6: Verify install or upgrade] (#Bookmark_VerifyDetail)
* [Optional Configurations] (#Optional)
  * [Set up userdata directory] (#Bookmark_UserdataDetail)
* [Bundled with SMRT® Analysis] (#Bundled)
* [Changes from SMRT® Analysis v2.1.1] (#Release_Notes)


#What's New?#

Beginning with SMRT Analysis v2.1.0, a new directory structure is being used. Instead of ``$SEYMOUR_HOME``, we are now using ``$SMRT_ROOT``, and it will **not** need to specify it explicitly in any setup.sh files or elsewhere, such as in user ``.bash*`` files.  We still recommend that ``$SMRT_ROOT`` be set to `/opt/smrtanalysis/`, but the underlying folders will be as follows (arrows indicate softlinks):

```
/opt/smrtanalysis/
              admin/
                   bin/
                   log/
              current --> softlink to ../install/smrtanalysis-2.2.0
              install/
                 smrtanalysis-<other versions>/
                 smrtanalysis-2.2.0/
              userdata/  --> softlink to offline storage location
              
```

##Bundled with SMRT Analysis##
The following are bundled within the application and should **not** depend on what is already deployed on the system.
* Java® 1.7
* Python® 2.7
* Tomcat™ 7.0.23
* MySQL 5

##Release Notes##
See [SMRT Analysis Release Notes v2.2.0](https://github.com/PacificBiosciences/SMRT-Analysis/wiki/SMRT-Analysis-Release-Notes-v2.2.0) for changes and known issues. The latest version of this document resides on the Pacific Biosciences DevNet site; you can also link to it from the main SMRT Analysis web page.


#<a name="Quick_Start_Guide"></a>Quick Start Guide

##<a name="Downloading_Files"></a>Downloading Files

Download SMRT Analysis from PacBio DevNet (http://www.pacbiodevnet.com)
 
##<a name="Quick_Install"></a>Installation

  ```
  SMRT_ROOT=/opt/smrtanalysis
  sudo mkdir $SMRT_ROOT
  sudo chown smrtanalysis:smrtanalysis $SMRT_ROOT

  bash smrtanalysis-2.2.0.Current_Ubuntu-8.04.run --rootdir $SMRT_ROOT
  $SMRT_ROOT/admin/bin/smrtportald-initd start
  $SMRT_ROOT/admin/bin/kodosd start
  ```


##<a name="Quick_Upgrade"></a>Upgrade

  ```
  SMRT_ROOT=/opt/smrtanalysis
  bash $SMRT_ROOT/admin/bin/smrtupdater /path/to/smrtanalysis-2.2.0.xxxxxx.run
  $SMRT_ROOT/admin/bin/smrtportald-initd start
  $SMRT_ROOT/admin/bin/kodosd start
  ```

#Installation Guide#
##<a name="System_Requirements"></a>System Requirements##

###<a name="Hardware_Requirements"></a>Hardware###

####Submit Host####
* Minimum 8 cores, with 2 GB RAM per core.
* Minimum 250 GB of disk space.

####Execution Hosts####
* Minimum 3 nodes. We recommend 5 nodes for high utilization focused on _de novo_ assemblies.
* Minimum 8 cores per node, with 2 GB RAM per core. We recommend 16 cores per node with 4 GB RAM per core.
* Minimum 250 GB of disk space per node.
* To perform _de novo_ assembly of large genomes using the Celera® Assembler, **one** of the nodes will need to have considerably more memory. See the Celera® Assembler home page for recommendations: http://wgs-assembler.sourceforge.net/.

#### Data storage####
* 10 TB (Actual storage depends on usage.)


For more information, see [What computing infrastructure is compatible with SMRT Analysis?](What-computing-infrastructure-is-compatible-with-SMRT-Analysis%3F)

**Notes:** 
* It is possible, but **not** advisable, to install SMRT Analysis on a single-node machine (see the distributed computing section). You will likely be able to submit jobs one SMRT® Cell at a time, but the time to completion may be long as the software may not have sufficient resources to complete the job.  

* The ``RS_ReadsOfInsert`` protocol can be **compute-intensive**. If you plan to run it on every SMRT® Cell, we recommend adding 3 additional 8-core compute nodes with at least 4 GB of RAM per core.



###<a name="Software_Requirements"></a>Software

####<a name="Operating_Systems"></a>Operating Systems

* SMRT® Analysis is supported on:
    * English-language **Ubuntu: versions 12.04, 10.04, 8.04** 
    * English-language **RedHat/CentOS: versions 6.3, 5.6, 5.3**

* SMRT Analysis **cannot** be installed on Mac OS or Windows.



#### <a name="Software_Dependencies"></a>Software Dependencies

* Bash
* Linux Standard Base (LSB)

These are probably installed by default on most systems. If necessary, use the following commands to ensure that these packages are installed.

**CentOS:**

  * ```sudo yum groupinstall "Development Tools"```
  * ```sudo yum install redhat-lsb```

**Ubuntu:**

  * ```sudo apt-get install build-essential lsb-release```


####Client Web Browser
We recommend using Google Chrome® 21 web browsers to run SMRT Portal for consistent functionality. We also support Apple’s Safari® and Internet Explorer® web browsers; however some features may not be optimized on these browsers.

####Client Java
To run SMRT View, we recommend using Java 7 for Windows (Java 7 64 bit for users with 64 bit OS), and Java 6 for the Mac OS.










###<a name="Network_Configuration"></a>Network Configuration

Please refer to the **IT Site Prep** guide provided with your instrument purchase for more details.

See also [What data storage is compatible with SMRT Analysis?](What-data-storage-is-compatible-with-SMRT-Analysis%3F)

1. The **SMRT Analysis software directory** (we recommend `$SMRT_ROOT=/opt/smrtanalysis`) **must** have the same path and be **readable** by the smrtanalysis user across **all** compute nodes via **NFS**.  

2. The **SMRT Cell input directory**  (we recommend `$SMRT_ROOT/pacbio_instrument_data/`) **must** have the same path and be **readable** by the smrtanalysis user across **all** compute nodes via **NFS**.  This directory contains data from the instrument and can either be a directory configured by RS Remote during instrument installation, or a directory you created when you received data from a core lab. 

3. The **SMRT Analysis output directory** (we recommend `$SMRT_ROOT/userdata`) **must** have the same path and be **writable** by the smrtanalysis user across **all** compute nodes via **NFS**. This directory is usually soft-linked to a large storage volume.

4. The **SMRT Analysis temporary directory** is used for fast I/O operations during runtime.  The software accesses this directory from `$SMRT_ROOT/tmpdir` and you can softlink this directory manually or using the install script.  This directory should be a local directory (**not** NFS-mounted) and be writable by the `smrtanalysis` user and exist as independent directories on all compute nodes. 



###<a name="Cluster_Configuration"></a>Cluster Configuration

Pacific Biosciences has explicitly validated Sun **Grid Engine (SGE)**, and provides job submission templates for **LSF** and **PBS**. You only need to configure the software **once** during initial install. 


##<a name="Downloading_Files"></a>Downloading Files
##<a name="Installing"></a>Installation


###<a name="Install_DecideInstallDir"></a>Step 1: Decide on a User and Installation Directory for SMRT Analysis.

The SMRT Analysis install directory, `$SMRT_ROOT`, can be **any** directory as long as the smrtanalysis user has read, write, and execute permissions in that directory.  Historically we have referred to `$SMRT_ROOT` as `/opt/smrtanalysis`.  

We recommend that a system administrator create a special user called `smrtanalysis`, who belongs to the `smrtanalysis` group. This user will own all SMRT Analysis files, daemon processes, and smrtpipe jobs.   


###<a name="Install_CreateInstallDir"></a>Step 2: Create and Set the Installation Directory $SMRT_ROOT.

If the parent directory `$SMRT_ROOT` is not writable by the SMRT Analysis user, the `$SMRT_ROOT` directory must be pre-created with read/write/execute permissions for the SMRT Analysis user.  

* **Option 1:** The SMRT Analysis user has sudo privileges.
For example, if `$SMRT_ROOT` is `/opt/smrtanalysis`, `/opt` is only writable by root, and the SMRT Analysis user is `smrtanalysis` belonging to the group `smrtanalysis`.  

  ```
  SMRT_ROOT=/opt/smrtanalysis
  sudo mkdir $SMRT_ROOT
  sudo chown smrtanalysis:smrtanalysis $SMRT_ROOT
  ```

* **Option 2:** The SMRT Analysis user does **not** have sudo privileges.
For example, if you do not have sudo privileges, you can install SMRT Analysis as yourself in your home directory.

  ```
  SMRT_ROOT=/home/<your_username>/smrtanalysis
  mkdir $SMRT_ROOT
  chown smrtanalysis:smrtanalysis $SMRT_ROOT
  ```

###<a name="Install_RunInstaller"></a>Step 3: Run the Installer.  

The installation script attempts to discover inputs when possible, and performs the following: 

* Looks for valid hostnames (DNS) and IP Addresses. You must choose one from the list.   
* Assumes that the user running the script is the designated smrtanalysis user.
* Installs the Tomcat web server. You will be prompted for:
  * The **port number** that the tomcat service will run under. (Default: ``8080``)
  * The **port number** that the tomcat service will use to shutdown. (Default: ``8005``)
* Creates the smrtportal database in mysql. You will be prompted for:
  * The mysql administrative user name. (Default: ``root``)
  * The mysql password. (Default:  no password)
  * The mysql port number. (Default: ``3306``)
* Attempts to configure the Job Management System (``SGE``, ``LSF``, ``PBS``, or ``NONE``)
  * The ``$SGE_ROOT`` directory
  * The ``$SGE_CELL`` directory name
  * The ``$SGE_BINDIR`` directory that contains all the q-commands
  * The queue name
  * The parallel environment
* Creates and configures special directories:
  * The ``$TMP`` directory
  * The ``$USERDATA`` directory 



  ```
  bash smrtanalysis-2.2.0.xxxxxx.run --rootdir $SMRT_ROOT
  ```
  
  If you cancelled out of the install prompt and want to rerun the script without extracting again, you can rerun using the `--no-extract` option:

  ```
  bash smrtanalysis-2.2.0.xxxxxx.run --rootdir $SMRT_ROOT --no-extract
  ```

  If you are installing after a patch has been released for the software, you can install both the software and the patch in one command using the -p option:

  ```
  bash /path/to/smrtanalysis-2.2.0.131971.run -p /path/to/patch/smrtanalysis-2.2.0.131971-patch-0.2.run --rootdir $SMRT_ROOT
  ```


### Step 4: Set up Distributed Computing.

Decide on a job management system (JMS). See [Cluster Configuration] (#Cluster_Configuration) for more details. 

#### Configuring Job Submission Templates 

Skip this section if you are using SGE.   Configuration files are automatically edited based on the questions you answered in the interactive prompts during installation.  

If you are using a non-SGE job managment system, you **must** create or edit the **Job Management Template files**, which provide a flexible format for specifying how SMRT Analysis communicates with the resident Job Management System (JMS). You **must** create or edit the following files:

```
/opt/smrtanalysis/analysis/etc/cluster/<JMS>/start.tmpl
/opt/smrtanalysis/analysis/etc/cluster/<JMS>/interactive.tmpl
/opt/smrtanalysis/analysis/etc/cluster/<JMS>/kill.tmpl
```

##### Specifying the PBS Job Management System

PBS does **not** have a ``–sync`` option, and the ``interactive.tmpl`` file runs a script named ``qsw.py`` to simulate the functionality. You must edit **both** ``interactive.tmpl`` and ``start.tmpl``. 

1. Change the queue name to one that exists on your system. (This is the ``–q`` option.) 
2. Change the parallel environment to one that exists on your system. (This is the ``-pe`` option.) 
3. Make sure that ``interactive.tmpl`` calls the ``–PBS`` option.

##### Specifying the LSF Job Management System

The equivalent SGE `-sync` option in LSF is `-K` and this should be provided with the `bsub` command in the `interactive.tmpl` file.

1. Change the queue name to one that exists on your system. (This is the `–q` option.) 
2. Change the parallel environment to one that exists on your system. (This is the `-pe` option.) 
3. Make sure that ``interactive.tmpl`` calls the `–K` option.


##### Specifying other Job Management Systems

1. Create a new directory `smrtanalysis/current/analysis/etc/cluster/NEW_JMS`.
2. Edit `smrtanalysis/current/analysis/etcsmrtpipe.rc`, and change the `CLUSTER_MANAGER` variable to `NEW_JMS`
3. Once you have a new JMS directory specified, create and edit the `interactive.tmpl`, `start.tmpl`, and `kill.tmpl` files for your particular setup.


###<a name="Install_StartServices"></a>Step 4: Start SMRT Analysis Services.  

####Start MySQL and Tomcat Daemons
```
$SMRT_ROOT/admin/bin/smrtportald-initd start
```
####Start Kodos Daemon
```
$SMRT_ROOT/admin/bin/kodosd start
```

###<a name="Install_SMRT_Portal_Setup"></a>Step 5: Set up SMRT Portal

Register the administrative user and set up the SMRT Portal GUI. [See below for more details.](#Bookmark_SMRTPortalDetail)

### <a name="Bookmark_SMRTPortalDetail"></a> Step 5 Details: (New Installations Only) Set Up SMRT® Portal

1. Use your web browser to start SMRT Portal: `http://hostname:port/smrtportal`
2. Click **Register** at the top right.
3. Create a user named ``administrator`` (all lowercase). This user is special, as it is the only user that does not require activation on creation.
4. Enter the user name ``administrator``.
5. Enter an email address. All administrative emails, such as new user registrations, will be sent to this address.
6. Enter the password and confirm the password.
7. Select **Click Here** to access **Change Settings**.
8. To set up the mail server, enter the SMTP server information and click **Apply**. For email authentication, enter a user name and password. You can also enable Transport Layer Security.
9. To enable automated submission from a PacBio® RS instrument, click **Add** under the Instrument Web
Services URI field. Then, enter the following into the dialog box and click **OK**:
   ```
   http://INSTRUMENT_PAP01:8081
   ```
   * ``INSTRUMENT_PAP01`` is the IP address or name (pap01) of the instrument.
   * ``8081`` is the port for the instrument web service.

10. Select the new URI, then click **Test** to check if SMRT Portal can communicate with the instrument service.
11. (Optional) You can delete the pre-existing instrument entry by clicking **Remove**.


### Step 6. Verify the installation. 

Create a test job in SMRT Portal using the provided lambda sequence data. This is data from a single SMRT cell that has been down-sampled to reduce overall tarball size. If you are upgrading, this cell will already have been imported into your system, and you can skip to step 10 below.

Open your web browser and clear the browser cache:

* **Google Chrome**: Choose **Tools > Clear browsing data**. Choose **the beginning of time** from the droplist, then check **Empty the cache** and click **Clear browsing data**.
* **Internet Explorer**: Choose **Tools > Internet Options > General**, then under Browsing history, click **Delete**. Check **Temporary Internet files**, then click **Delete**.
* **Firefox**: Choose **Tools > Options > Advanced**, then click the **Network** tab. In the Cached Web Content section, click **Clear Now**.

1. Refresh the current page by pressing **F5**.
2. Log into SMRT Portal by navigating to ``http://HOST:PORT/smrtportal``.
3. Click **Design Job**.
4. Click **Import and Manage**.
5. Click **Import SMRT Cells**.
6. Click **Add**.
7. Enter ``/opt/smrtanalysis/common/test/primary``, then click **OK**.
8. Select the new path and click **Scan**. You should get a dialog saying “One input was scanned." 
9. Click **Design Job**.
10. Click **Create New**.
11. Enter a job name and comment.
12. Select the protocol ``RS_Resequencing.1``.
13. Under **SMRT Cells Available**, select a lambda cell and click the right-arrow button.
14. Click **Save** on the bottom right, then click **Start**. The job should complete successfully.
15. Click the **SMRT View** button. SMRT View should open with tracks displayed, and the reads displayed in the Details panel.

## <a name="Optional"></a> Optional Configurations ##
### Set up Userdata folders ###

The userdata folder, `$SMRT_ROOT/userdata`, expands rapidly because it contains all jobs, references, and drop boxes.  We recommend softlinking this folder to an **external** directory with more storage: 


```
mv /opt/smrtanalysis/userdata /path/to/NFS/mounted/offline_storage
ln -s /path/to/NFS/mounted/offline_storage /opt/smrtanalysis/common/userdata
```












# <a name="Details"></a> Installation and Upgrade Details
### <a name="Bookmark_InstallDetail"></a> Step 3, Option 1 Details: Run the Installation script and turn on services





##<a name="Upgrading"></a>Upgrading

###Upgrading from SMRT Analysis v2.0.1 or earlier:
SMRT Analysis does **not** support upgrades from SMRT Analysis v2.0.1 or earlier. The recommended upgrade path is to incrementally upgrade to each version, that is:

``1.4 -> 2.0.0 -> 2.0.1 -> 2.1.1 -> 2.2.0``

Alternately, you may opt for a fresh installation of SMRT Analysis v2.2.0 and manually import old SMRT® Cells and jobs to preserve analysis history.

See [[Official Documentation]] for upgrading from earlier versions of SMRT Analysis:
* [[SMRT Analysis Software Installation v2.0.1]]
* [[SMRT Analysis Software Installation v2.1]]


* If you are performing an **upgrade**, Run the script called ``smrtupdater`` from the old v2.1.1 smrtanalysis directory, which takes the path to the new v2.2.0 installer as an argument. [See below for more details.] (#Bookmark_UpgradeDetail)

###<a name="Upgrade_RunInstaller"></a>Step 1: Run the Installer.  

The upgrade script performs the following:
* Checks that the same user is running the upgrade script
* Checks for running services
* Checks that the OS and hardware requirements are still met
* Transfers computing configurations from a previous installation
* Upgrades any references as necessary
* Preserves SMRT Cells, jobs, and users from a previous installation by updating smrtportal database schema changes as necessary
* Preserves special directories settings
  * Updates the `$SMRT_ROOT/tmpdir` softlink 
  * Updates the `$SMRT_ROOT/userdata` softlink
* The upgrade script does **not** port over protocols that were defined in previous versions of SMRT Analysis. This is because protocol files can vary a great deal between versions due to rapid code development and change. Please **recreate** any custom protocols you may have.



  ```
  bash $SMRT_ROOT/admin/bin/smrtupdater /path/to/smrtanalysis-2.2.0.xxxxxx.run
  ```


###<a name="Upgrade_StartServices"></a>Step 2: Start SMRT Analysis Services.  
  
####Start MySQL and Tomcat Daemons
```
$SMRT_ROOT/admin/bin/smrtportald-initd start
```
####Start Kodos Daemon
```
$SMRT_ROOT/admin/bin/kodosd start
```

##<a name="Upgrade_Patching"></a>Applying Patches

If you are upgrading after a patch has been released for the software, you can upgrade both the software and the patch in one command using the ``-p`` option:

 ```
 bash $SMRT_ROOT/admin/bin/smrtupdater -p /path/to/patch/smrtanalysis-2.2.0.131971-patch-0.2.run /path/to/smrtanalysis-2.2.0.131971.run
 ```




## <a name="Alternate_Installation"></a>Alternate Installations##
### <a name="SMRT_Analysis_AWS"></a>Running SMRT® Analysis in the Cloud ##

Users wishing to run SMRT Analysis in the cloud can use an Amazon Machine Image (AMI) with SMRT Analysis pre-installed. For details, click [here] (https://github.com/PacificBiosciences/Bioinformatics-Training/wiki/%22Installing%22-SMRT-Portal-the-easy-way---Launching-A-SMRT-Portal-AMI).







***
For Research Use Only. Not for use in diagnostic procedures. © Copyright 2010 - 2014, Pacific Biosciences of California, Inc. All rights reserved. Information in this document is subject to change without notice. Pacific Biosciences assumes no responsibility for any errors or omissions in this document. Certain notices, terms, conditions and/or use restrictions may pertain to your use of Pacific Biosciences products and/or third party products. Please refer to the applicable Pacific Biosciences Terms and Conditions of Sale and the applicable license terms at http://www.pacificbiosciences.com/licenses.html.
**P/N 100-321-100**