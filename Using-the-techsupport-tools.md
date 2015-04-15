The techsupport tools are provided to gather information about your installation or collect job data and package it up as a single compressed file.  Normally, you will be asked to execute a specific command and send the output.  All of the tools are accessible through one script (from the root of the installation): admin/bin/techsupport.  

To see what options are available, run:

```
SMRT_ROOT=<your smrtanalysis installation root dir>
$SMRT_ROOT/admin/bin/techsupport --help
```

##Specific Commands##

The common commands are described below.  Unless otherwise noted, these can be run at any time as they are just collecting data and will not interfere with the running SMRT Analysis installation.

###Show Tech Support###
The most common command that you will be asked to run gathers configuration and log data as well as cluster environment data (if you are using one):

```
SMRT_ROOT=<your smrtanalysis installation root dir>
$SMRT_ROOT/admin/bin/techsupport --action get_techsupport_update
$SMRT_ROOT/admin/bin/techsupport --action show_tech_support
```