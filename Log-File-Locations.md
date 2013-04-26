**SMRT Analysis Installation/Upgrade**

Log of SMRT Analysis installation and upgrade events

`$SEYMOUR_HOME/common/log/install/conf_main.log`

**SMRT Portal**

Contains SMRT Portal web GUI events and issues.

`$SEYMOUR_HOME/common/log/smrtportal/smrtportal.0.log`

**SMRT Pipe Jobs**

Records all analysis events and issues when running a SMRT Pipe job.

`$SEYMOUR_HOME/common/jobs/<jobid_prefix>/<jobid>/log/smrtpipe.log`

For troubleshooting distributed SMRT Pipe jobs and analysis events and issues that happen when the job is spawned off to a child node, look for "tmp" directory in smrtpipe.log.  It should look something like /tmp/tmp6w8WPk/tmpdvRNDh/<job>_err
