### Step 1:  Check smrtpipe.log
When any SMRT Portal job fails, you can troubleshoot the errors by looking at the `$SEYMOUR_HOME/common/jobs/<job_id_prefix>/<job_id>/log/smrtpipe.log` file.  For more verbose logging, look at `$SEYMOUR_HOME/common/jobs/<job_id_prefix>/<job_id>/log/master.log`. Some common errors related to HGAP are:

#### Problem 1a:  Not enough long reads.
```
Exiting smrtpipe last error: SmrtExit Seed read filter failed, check cutoffs
```

There are no reads longer than the minimum seed read length filter. Look at the distribution of subread lengths plotted in SMRT portal, and lower your `Minimum Seed Read Length` parameter. A good rule of thumb is to sets this equal to the mean subread length.

#### Problem 1b:  Something failed when trying to write the SPEC file for Celera Assembler.
```
TaskExecutionError: task://017112/P_CeleraAssembler/writeRunCASpec returned non-zero exit status (1)
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > #!/bin/bash
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] >
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > ########### TASK metadata #############
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > # Task        : writeRunCASpec
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > # Module      : P_CeleraAssembler
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > # TaskType    : None
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > # URL         : task://017112/P_CeleraAssembler/writeRunCASpec
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > # createdAt   : 2013-06-10 09:04:51.505276
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > # ncmds       : 1
```

If you do not have SGE, please see Step 5. The log outputs the contents of the `writeRunCASpec.sh` script with the `>` prefix, and you can generally find the error within these lines. The script relies heavily on `qstat` and other SGE q-commands to configure Celera assembler, and assumes standard outputs for these commands. If you have aliased or changed these q-commands on your system, the defaults must be restored.  If you do **not** have q-commands in your path, you can add them by following directions in [this article](https://github.com/PacificBiosciences/SMRT-Analysis/wiki/qsub%3A-command-not-found).

##### Example 1:  qstat is not defined.
```
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > raise Exception, res[2]
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > Exception: /bin/sh: qstat: command not found
```

##### Example 2:  qstat has been changed.
```
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > 2013-06-10 19:25:47,420 [INFO] QSTAT :
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > ['queuename      
qtype resv/used/tot. load_avg arch          states', '-------------------------
--------------------------------------------------------', 'smrtanalysis.q@hostname.com BIP   0/27/170       ---      lx-amd64      ', '\thl:arch=lx-amd64', '\thl:num_proc=192', '\t?v:mem_
total=0.000', '\t?v:swap_total=0.000', '\t?v:virtual_total=0.000', '\thl:m_topology=SCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSC
CCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCCSCCCCCC', '\thl:m_socket=32', '\thl:m_core=192', '\thl:m_thread=192', '\t?v:load_
avg=0.000000', '\t?v:load_short=0.000000', '\t?v:load_
```


#### Problem 1c:  Something failed at the Celera Assembler step.

```
[ERROR][pbpy.smrtpipe.engine.SmrtPipeTasks __run_task 806] task://017227/P_CeleraAssembler/runCaHgap returned non-zero exit status (1)
```

This is a pure Celera Assembler problem. Find the `runCaHgap.sh` script in `workflow/P_CeleraAssembler/runCaHgap.sh` and execute it on the command-line:

```
source /opt/smrtanalysis/etc/setup.sh
runCA -d /opt/smrtanalysis/common/jobs/017/017227/data -p celera-assembler -s /opt/smrtanalysis/common/jobs/017/017227/data/runCA.spec /opt/smrtanalysis/common/jobs/017/017227/data/corrected.frg
```

Look into the Celera Assembler logs to find the error - these are located in the `<job_id>/data` directory.

#### Problem 1d: Cannot find runCA due to path issue
Celera Assembler will fail the runCA script is not in the $PATH:  
```
Cannot find /opt/smrtanalysis-2.0.1/analysis/bin/sgs-7.0/$syst-$arch/bin/runCA
```
This will happen if the SMRT Analysis install directory resolves to different paths in the head- and child- nodes.  To fix the problem, make sure the SMRT Analysis install directory (in this case /opt/smrtanalysis) appears to be in the same path on all nodes by doing the following on all nodes:
```
ls /opt/smrtanalysis/
```
If this is not possible, you can edit the runCA script itself.  The way CA figures out what the binary path is by using $FindBin::RealBin from runCA (or from pacBioToCA, depending on which you ran). Whatever that returns is what it will try to use. It does this on your head node so it assumes that your head node on the grid has the same file structure that your nodes do. If this is not the case, there is a pathMap option to runCA which takes a file name with a hostname to path translation. In this file you could say something
like:
```
node1 /node1/ca/bin
```
and it would try to runCA and other binaries from /node1/ca/bin rather than whatever $FindBin::RealBin had returned on the head node.


#### Problem 1e: Celera Assembler step deadlocks
If you have a lot of CA jobs that are running but not consuming any CPU, that is often a sign of deadlock. 
Technically it is caused by a queue being filled with jobs that all depend on a job that is waiting to execute on that same queue. Running many large Celera Assembler jobs at once can cause deadlock.  One solution is to specify a different/dedicated queue for the Celera Assembler step itself.  To do this, edit the following file:
```
/path/to/smrtanalysis/current/analysis/etc/celeraAssembler/template.spec
```
The other parts of SMRT Analysis will still use the settings defined in `/path/to/smrtanalysis/current/analysis/etc/cluster/SGE/interactive.tmpl`

#### Problem 1f: Resubmitting `job.sh` on the command-line does not work.
```
[ERROR] [pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > ERROR: Bank path already exists
```
You **cannot** rerun HGAP jobs using `job.sh`. You **must** rerun the jobs using the GUI. 


### Step 2.  Check the run parameters for your data set.
The assembly algorithms does not check that your data matches the parameters that are set. The most critical parameters are `Estimated Genome size` and `Minimum Seed Read Length`.  Look in the `smrtpipe.log` file and find the following lines:
```
            p_preassembler.minLongReadLength = 6000   
            p_celeraassembler.genomeSize = 5000000 
```
Make sure you have at least 15X of data that exceed the `Minimum Seed Read Length`, and that your estimated genome size is correct for your organism.

### Step 3. Run HGAP on lambda to establish a baseline.
Run `RS_HGAP_Assembly` using the SMRT Cell in `$SEYMOUR_HOME/common/test/primary/lambda`, and the pre-packaged lambda reference in `$SEYMOUR_HOME/common/userdata/references/lambda`. Make sure you set the `Estimated Genome size` to 40,000 bp and `Minimum Seed Read Length` to 3500 bp. Set these parameters by clicking the box with three dots "..." next to the protocol drop-down menu:
``` 
            p_preassembler.minLongReadLength = 3500
            p_celeraassembler.genomeSize = 40000  
```


If the lambda job also fails, then there is a problem with the software configuration that must be investigated.  

### Step 4.  Check the run parameters for your hardware infrastructure.
This is the hardest part of the entire process. It requires knowing the hardware architecture of your system and the fix requires iterative and laborious fine-tuning.
 
#### Step 4a. Check that your compute nodes can also submit jobs.
Celera Assembler requires that your compute hosts are also submit hosts because it submits array jobs. You can list all your compute hosts using `qconf -sc -q <queue_name>`, and list all your submit hosts by using`qconf -ss -q <queue_name>`.  If these lists are **not** the same, you can add submit hosts by using `qconf -as <hostname>`.


#### Step 4b. Downtune `NPROC` in `$SEYMOUR_HOME/analysis/etc/smrtpipe.rc`.

Look at the `.tmpl` template files in `$SEYMOUR_HOME/analysis/etc/cluster/sge/` and you will notice that there are certain environment variables that are used in the qsub command. These environment variables are set in `$SEYMOUR_HOME/analysis/etc/smrtpipe.rc`; and the most important variable is `NPROC`. NPROC stands for number of processes and dictates the number of slots to request when running Celera Assembler. The default value is set to one less than the number of cores on the head-node. If is set too high, your cluster may run out of resources and the jobs may hang. Do the following a few times until you find an optimal value for NPROC:

1. Edit `$SEYMOUR_HOME/analysis/etc/smrtpipe.rc` such that `NPROC` is a low number (around 5).
2. Restart tomcat.
3. Rerun the RS_HGAP_Assembly job using lambda.
 
#### Step 4c. Fine tune the `runCA.spec` file.
The parameters set in the `.tmpl` and `smrtpipe.rc` files are interpreted and written to a `runCA.spec` file found in `$SEYMOUR_HOME/common/jobs/<id_prefix>/<id>/data/runCA.spec`. If none of the NPROC values result in a successful run, you need to examine other parameters listed at the [Celera Assembler website](http://sourceforge.net/apps/mediawiki/wgs-assembler/index.php?title=RunCA#Sun_Grid_Engine_Options). Pay particular attention to the `Overlap` parameters. Do the following a few times until you find an optimal spec file:

1. Edit the `runCA.spec` file.
2. Rerun the RS_HGAP_Assembly job using the using new SPEC file by specifying the full path in the assembly parameters dialog box. (To do this, click the box with three dots "..." next to the protocol drop-down menu.)
3. Repeat.

### Step 5.  Work around the problem.
If none of the above steps solve your problem, and you generally only have a small (<10Mb) genome to assemble, then you may want to consider running HGAP in single-node mode. To do this, download the `runCA.spec` file from a failed RS_HGAP_Assembly job. You can find it in the "Data" panel on the bottom-left corner of the SMRT Portal Job view.  

Edit the file to turn off distributed computing (Default in v2.0.1):
```
useGrid=0
scriptOnGrid=0
```

Now designate the new SPEC file by specifying the full path in the assembly parameters dialog box. (To do this, click the box with three dots "..." next to the protocol drop-down menu.)