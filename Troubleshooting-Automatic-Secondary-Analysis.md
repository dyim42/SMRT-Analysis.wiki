##Introduction##

This document describes a series of troubleshooting steps to ensure that automatic secondary analysis processing takes place.

When selecting a secondary analysis protocol in RS Remote, that protocol is automatically initiated upon completion of primary analysis.  After secondary analysis is finished, results can be viewed in SMRT® Portal.  Auto-secondary analysis is controlled by the Kodos service.

###Start the Kodos Service###
Often, the first thing to do is simply start the `kodosd` service:
```
$SMRT_ROOT/admin/bin/kodosd start
```
If `kodosd` was **not** already running, the message returned:
```
 * starting Kodos Secondary Auto-Analysis Daemon
```
If `kodosd` was already running, the message returned:
```
 * Kodos Secondary Auto-Analysis Daemon is already running
```
is returned.


###Stop the Kodos Service###

To stop the `kodosd` service,
```
$SMRT_ROOT/admin/bin/kodosd stop
```
If `kodosd` was already running, the message returned:
```
 * stopped Kodos Secondary Auto-Analysis Daemon
```
If `kodosd` was **not** already running, the message returned:
```
 * Kodos Secondary Auto-Analysis Daemon is not running
```

###Restart the Kodos Service###
```
$SMRT_ROOT/admin/bin/kodosd restart
```
If `kodosd` was already running, the message returned:
```
 * Restarting Kodos Secondary Auto-Analysis Daemon kodosd
 * stopped Kodos Secondary Auto-Analysis Daemon
 * starting Kodos Secondary Auto-Analysis Daemon
```
If `kodosd` was **not** already running, the message returned:
```
 * Restarting Kodos Secondary Auto-Analysis Daemon kodosd
 * Kodos Secondary Auto-Analysis Daemon is not running
 * starting Kodos Secondary Auto-Analysis Daemon
```


###Check for a Running Kodos autoDaemon###
After starting the Kodos autoDaemon,  check that `kodosd` continues to run on the server:
1. SSH into the SMRT Analysis server.
2. Check that the Kodos autoDaemon process is running:
```
ps –ef | grep kodos
```
should return output showing two `kodosd` services, similar to:
```
smrtanalysis@hostname:~$ ps -ef | grep kodos
71197    11141 11134  0 10:10 pts/7    00:00:00 grep kodos
71057    25491     1  0 Jun03 ?        00:00:00 jsvc.exec -Xms256m -Xmx256m -user smrtanalysis -pidfile /tmp/kodosd.pid -home /opt/smrtanalysis/current/redist/java
...
71057    25493 25491  0 Jun03 ?        00:00:40 jsvc.exec -Xms256m -Xmx256m -user smrtanalysis -pidfile /tmp/kodosd.pid -home /opt/smrtanalysis/current/redist/java
...
```
If there are more than two `kodosd` services running, all processes should be terminated by executing
```
kill <PID>
```
If Kodos is not running, start the service with

```
$SMRT_ROOT/admin/bin/kodosd start
```

Confirm the `kodosd` processes are running by returning to Step 2.

###Testing the URI Paths###
1. In RS Remote, choose View > Settings > Data Sources.
2. Check the In-Instrument, Windows and Unix Path URIs (Uniform Resource Identifiers) by clicking the respective Test buttons. All path URIs must pass the test. (For information on specifying the path URIs, see the document Installing and Setting Up RS Remote.)
3. Click Apply.
4. Exit and then restart RS Remote.


###Testing the Web Server Address###
1. In RS Remote, choose View -> Settings -> Secondary Analysis.
2. Copy the path in the Web Server Address field, paste it into a web browser, confirm settings are valid with the use of  testing functions provided in the configuration UI.
3. In RS Remote, click Apply.


###Specifying the Instrument IP Address###
1. Start SMRT Portal and log on as an administrator.
2. Choose Admin -> Change Settings.
3. Click Add, then replace <PRIMARY_HOST> with the IP address of the instrument.
4. Click Test.



###Checking the Instrument URI and PrimaryTimestamp###

Check that the instrumentURI and primaryTimestamp values in the smrtportal database are not set to NULL:
1. Stop Kodos.
```
$SMRT_ROOT/admin/bin/kodosd stop
```
2. Log into MySQL and check the Input table in the smrtportal database.
```
mysql -D smrtportal -u smrtportal –psmrtportal
mysql> SELECT instrumentUri, primaryTimestamp from smrtportal.Input;
```
3. If there are NULL entries, reset the `instrumentUri` and `primaryTimestamp` values:
```
mysql> UPDATE smrtportal.Input SET instrumentUri = ‘http://[IP_ADDRESS_OF_RS_INSTRUMENT]:[INSTRUMENT_WEB_SERVICES_PORT]’;
mysql> UPDATE smrtportal.Input SET primaryTimestamp = NOW();
```
4. Start Kodos.
```
$SMRT_ROOT/admin/bin/kodosd start
```


[Checklist: Troubleshooting Automatic Secondary Analysis] (https://na5.salesforce.com/sfc/p/#70000000IVif/a/70000000PfS1/_cPugXdSLcJTj1DiTLb39QFfRJrRFcfX8XXDr2fXW_8=)
