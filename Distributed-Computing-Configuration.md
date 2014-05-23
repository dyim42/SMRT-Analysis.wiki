##Background##

SMRT Analysis provides support for grid computing and is compatible with several common batch-queuing systems, or job management schedulers. Pacific Biosciences has explicitly validated Sun Grid Engine (SGE), LSF and PBS.

This section describes setup for SGE and gives guidance for extensions to other Job Management Systems.

**Note**: Celera Assembler 7.0 will **only** work correctly with the SGE job management system. If you are **not** using SGE, you will need to **deactivate** the Celera Assembler protocols so that they do **not** display in SMRT Portal. To do so, rename the following files, located in ``common/protocols``:
```
RS_CeleraAssembler.1.xml to RS_CeleraAssembler.1.bak
filtering/CeleraAssemblerSFilter.1.xml to CeleraAssemblerSFilter.1.bak
assembly/CeleraAssembler.1.xml to CeleraAssembler.1.bak
```


##Cluster JMS Configuration##

###Global JMS Settings###

Job submission parameters are specified globally in ``$SMRT_ROOT/current/analysis/etc/smrtpipe.rc``

Additional parameters specific to the JMS are configured in the template files for the JMS

###Configuring Templates###

The central components for configuring job submission in SMRT Analysis are the **Job Management Templates**.  These files provide a flexible format for specifying how SMRT Analysis communicates with the resident job scheduler.

In most case, the template files will be 
There are **two** templates which must be modified for your system:

* ``$SMRT_ROOT/current/analysis/etc/cluster/<JMS>/start.tmpl`` is the legacy template used for assembly algorithms.
* ``$SMRT_ROOT/current/analysis/etc/cluster/<JMS>/interactive.tmpl`` is the new template used for resequencing algorithms. The difference between the two is the additional requirement of a sync option in ``interactive.tmpl``. (``kill.tmpl`` is not used.)

**Note**: We are in the process of converting **all** protocols to use only interactive.tmpl.

To customize a JMS for a particular environment, edit or create ``$SMRT_ROOT/current/analysis/etc/cluster/<JMS>/start.tmpl`` and ``$SMRT_ROOT/current/analysis/etc/cluster/<JMS>/interactive.tmpl``.  For example, the installation includes the following sample ``start.tmpl`` and ``interactive.tmpl`` (respectively) for SGE:

```
qsub -pe smp ${NPROC} -S /bin/bash -V -q secondary -N ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} ${EXTRAS} ${CMD}
qsub -S /bin/bash -sync y -V -q secondary -N ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} -pe smp ${NPROC} ${CMD}
```

### To support a new JMS:

1. Create a new directory in ``$SMRT_ROOT/current/analysis/etc/cluster/`` under ``NEW_NAME``.
2. In ``$SMRT_ROOT/current/analysis/etc/smrtpipe.rc``, change the ``CLUSTER_MANAGER`` variable to ``NEW_NAME``, as described in “[Global JMS Settings](#global-jms-settings)”.
3. Once you have a new JMS directory specified, edit the ``interactive.tmpl`` and ``start.tmpl`` files for your particular setup.

Sample SGE, LSF and PBS templates are included with the installation in ``$SEYMOUR_HOME/analysis/etc/cluste``r.

## Specifying the SGE Job Management System:

For this version (v1.4.0), you must still edit **both** ``interactive.tmpl`` and ``start.tmpl`` as follows:

1. Change ``secondary`` to the queue name on your system. (This is the ``–q`` option.) 
2. Change ``smp`` to the parallel environment on your system. (This is the ``-pe`` option.) 

## Specifying the PBS Job Management System

PBS does **not** have a ``–sync`` option, so the interactive.tmpl file runs a script named qsw.py to simulate the functionality. You must edit **both** interactive.tmpl and start.tmpl. 

1. Change the queue name to one that exists on your system. (This is the ``–q`` option.) 
2. Change the parallel environment to one that exists on your system. (This is the ``-pe`` option.) 
3. Make sure that ``interactive.tmpl`` calls the ``–PBS`` option.

## Specifying the LSF Job Management System

Create an ``interactive.tmpl`` file by copying the ``start.tmpl`` file and adding the ``–K`` functionality in the ``bsub`` call. Or, you can also edit the sample LSF templates.

## Specifying other Job Management Systems

We have **not** tested the ``–sync`` functionally on other systems. Find the equivalent to the ``–sync`` option for your JMS and create an ``interactive.tmpl`` file. If there is **no** ``-sync`` option available, you may need to edit the ``qsw.py`` script in ``$SEYMOUR_HOME/analysis/lib/python2.7/pbpy-0.1-py2.7.egg/EGG-INFO/scripts/qsw.py`` to add additional options for wrapping jobs on your system. 

The code for PBS and SGE looks like the following: 
```
if '-PBS' in args:
            args.remove('-PBS')
            self.jobIdDecoder   = PBS_JOB_ID_DECODER
            self.noJobFoundCode = PBS_NO_JOB_FOUND_CODE
            self.successCode    = PBS_SUCCESS_CODE
            self.qstatCmd       = "qstat"
        else:
            self.jobIdDecoder   = SGE_JOB_ID_DECODER
            self.noJobFoundCode = SGE_NO_JOB_FOUND_CODE
            self.successCode    = SGE_SUCCESS_CODE
            self.qstatCmd       = "qstat -j"
```


##Controlling Job Distribution in SMRT Portal##

Job distribution is enabled/disabled with the `jobsAreDistributed` parameter in ``$SMRT_ROOT/current/redist/tomcat/webapps/smrtportal/WEB-INF/web.xml``

###Enabling Distributed Processing in SMRT Portal###

To **enable** distributed processing, set `jobsAreDistributed` to `true`:
```
<context-param>
     <param-name>jobsAreDistributed</param-name>
     <param-value>true</param-value>
</context-param>
```

Restart the smrtportald-initd daemon:
```
$SMRT_ROOT/admin/bin/smrtportald-initd restart
```

###Disabling Distributed Processing in SMRT Portal###

To **disable** distributed processing set `jobsAreDistributed` to `false`:
```
<context-param>
     <param-name>jobsAreDistributed</param-name>
     <param-value>false</param-value>
</context-param>
```

Restart the smrtportald-initd daemon:
```
$SMRT_ROOT/admin/bin/smrtportald-initd restart
```