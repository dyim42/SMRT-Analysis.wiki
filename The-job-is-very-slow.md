### Step 1: Check resource requirements

We recommend that SMRT Analysis be installed on a compute cluster with at least the following hardware:
```
1 head node:
• Minimum 16 GB RAM. Larger references such as human may require 32 GB RAM.
• Minimum 250 GB of disk space

3 compute nodes:
• 8 cores per node, with 2 GB RAM per core
• Minimum 250 GB of disk space per node
```

#### You **do not** meet resource requirements, and are running on a single server.

If SMRT Analysis is only running on a single-server, the software makes no attempt to load-balance or queue any jobs on the single server. All jobs are submitted and executed, which simultaneously slows down all other processes running on the server. You must advise your users to submit SMRT Portal jobs with restraint, preferably one-at-a-time.

#### You **do** meet resource requirements, and are running on a distributed computing environment.

If SMRT Analysis is configured for distributed computing, but the jobs are still running slowly you need to edit the template file for your job management system (JMS):
```
$SEYMOUR_HOME/analysis/etc/cluster/<JMS>/start.tmpl
$SEYMOUR_HOME/analysis/etc/cluster/<JMS>/interactive.tmpl
$SEYMOUR_HOME/analysis/etc/cluster/<JMS>/kill.tmpl
```

Step 3 provides more specific suggestions on what options to edit.

### Step 2:  Make sure `TMP` is a local (not NFS) directory.
Temporary files are written to the `TMP` directory specified in `$SEYMOUR_HOME/etc/smrtpipe.rc`. Unlike `SHARED_DIR`, that must be cross-mounted on all nodes to share files, `TMP` should be set to a **local directory** to speed up I/O overheads. Edit `smrtpipe.rc`, restart tomcat and rerun the job.

### Step 3:  Examine the .tmpl files.

The default start.tmpl file for Sun Grid Engine (SGE) looks like this:
```
qsub -pe <your_parallel_environment> ${NPROC} -S /bin/bash -V -q <your new_queue> -N ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} ${EXTRAS} ${CMD}
```

It is highly configurable, and it is sometimes critical for performance to match the options such that they are specific to your hardware. Any option available to the qsub command can be added to both `start.tmpl` and `interactive.tmpl` files. You can also add additional scripts to the .tmpl file to prepare the job for submission. Any change you make to the `start.tmpl` file should also be repeated in the `interactive.tmpl` file, making sure to preserve the extra `-sync y` option in the interactive.tmpl file. Some typical settings to change are:
 
#### Step 3a: Decrease NPROC

The `NPROC` environment variable controls how many cores/processes/slots are reserved for each job. We use this option because SMRTpipe has a number of multi-threaded algorithms. This number is by default, one less the total number of cores on your head node, but may be different for your compute nodes. Change the `NPROC` environment variable by editing it in `$SEYMOUR_HOME/analysis/etc/smrtpipe.rc`. This is an iterative process where you:

1. Change NPROC to a smaller number so that it doesn't go over the CPU limit for the least CPU intensive node in your cluster.

2. Restart tomcat.

3. execute `$SEYMOUR_HOME/common/jobs/<id_prefix>/<id>/job.sh` and check how long it takes to complete the job.


#### Step 3b option 1 for memory:  Add `mem_free` and `h_vmem` to the `-l` option in SGE:
When submitting your job(s), if you did not specify any memory requirements, SGE would choose the cluster node(s) with the lowest CPU load **WITHOUT REGARD TO MEMORY AVAILABILITY**. For example, by adding the options `-l mem_free=4G,h_vmem=6G` to your qsub command, your job would go to a node with at least 4 GB of memory available at the time the job starts and the job would automatically be stopped if it exceeded 6 GB of memory usage at any time.

Restart tomcat.  Double check the memory usage of your job by executing `qstat -j <job_number> | grep vmem` while it is running.

#### Step 3b option 2 for memory:  Edit the `virtual_free` entry for each node if you have a heterogeneous cluster.

1. Call up the complex attribute modification editor:  `qconf -mc`
2. Edit the "slots" entry, so it looks like:
`slots               s          INT`         
3. Edit the "virtual_free" entry, so it looks like:
`virtual_free        vf         MEMORY`
4. For each host with the name/address "", type `$ qconf -me` and either add or edit the existing `complex_values` entry so that it looks like:
`complex_values        slots=8, virtual_free=16G`

Restart tomcat. Double check the memory usage of your job by executing `qstat -j <job_number> | grep vmem` while it is running.

#### Step 3c: Add the `-M` option in LSF:
```
bsub -q pacbio -g /pacbio/smrtanalysis -J ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} -M 33000000 -n 4 ${CMD}
```

#### Step 3d: Add the `-R` option in LSF:
If you have a heterogeneous cluster, you can also use the `-R` option to specify compute nodes that meet certain resource requirements:
```
bsub -q pacbio -g /pacbio/smrtanalysis -J ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} -M 33000000 -R 'select[type==LINUX64 && mem>=32000 && tmp>=300000] rusage[mem=32000, tmp=250000] span[hosts=1] -n 4 ${CMD} '
```

#### Step 3e: Add a script to override options.
You can add any arbitrary number of operations to the job submission by adding lines to the tmpl files.  In the following example, additional environment variables are being defined in a profile script, instead of being managed by the parallel environment (`-pe`) option:

```
. /path/to/profile
qsub  ${NPROC} -S /bin/bash -V -q <your new_queue> -N ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} ${EXTRAS} ${CMD}
```

### Step 4:  Troubleshoot the distributed computing environment

1.  Check which jobs are stuck in the queue. For example, you can use `qstat` if your Job Management system is SGE. The first column of the return will be the job id, and you can find out which node is running that job by executing `qstat -j <job_id>`.

2.  If `qstat -f` shows a node in `E` error status, disable the queue on the node `qmod -d <queue name>` and re-enable it `qmod -e <queue name>`.

A good summary for troubleshooting Grid Engine issues was published by [bioteam in 2009](http://www.bioteam.net/wp-content/uploads/2009/09/07-SGE-6-Admin-Troubleshooting.pdf). This document describes troubleshooting at the Job level and at the Cluster level.
