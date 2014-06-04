##Introduction##

When selecting a secondary analysis protocol in RS Remote, that protocol is automatically initiated upon completion of primary analysis.  After secondary analysis is finished, results can be viewed in SMRT® Portal.  Auto-secondary analysis is controlled by the Kodos service.

This document describes a series of troubleshooting steps to ensure that automatic secondary analysis processing takes place.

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


###Checking the Kodos Daemon###
1. SSH into the SMRT Analysis server.
2. Check that the Kodos autoDaemon process is running:
```
ps –ef | grep kodos
```
should return output similar to:
```
smrtanalysis@hostname:~$ ps -ef | grep kodos
71197    11141 11134  0 10:10 pts/7    00:00:00 grep kodos
71057    25491     1  0 Jun03 ?        00:00:00 jsvc.exec -Xms256m -Xmx256m -user smrtanalysis -pidfile /tmp/kodosd.pid -home /opt/smrtanalysis/current/redist/java -cp /opt/smrtanalysis/current/analysis/lib/java/daemon-2.3.0-SNAPSHOT.jar::/opt/smrtanalysis/current/common/lib/java/jersey-core-1.3.jar:/opt/smrtanalysis/current/common/lib/java/quartz-1.8.4.jar:/opt/smrtanalysis/current/common/lib/java/commons-lang-2.6.jar:/opt/smrtanalysis/current/common/lib/java/aws-java-sdk-1.1.7.1.jar:/opt/smrtanalysis/current/common/lib/java/jersey-multipart-1.3.jar:/opt/smrtanalysis/current/common/lib/java/secondary-common-aws-2.3.0-SNAPSHOT.jar:/opt/smrtanalysis/current/common/lib/java/secondary-common-util-2.3.0-SNAPSHOT.jar:/opt/smrtanalysis/current/common/lib/java/commons-cli-1.2.jar:/opt/smrtanalysis/current/common/lib/java/jersey-client-1.3.jar:/opt/smrtanalysis/current/common/lib/java/jaxb-impl-2.1.12.jar:/opt/smrtanalysis/current/common/lib/java/jackson-xc-1.5.4.jar:/opt/smrtanalysis/current/common/lib/java/jackson-mapper-asl-1.5.4.jar:/opt/smrtanalysis/current/common/lib/java/jsr311-api-

...
1.1.jar:/opt/smrtanalysis/current/common/lib/java/secondary-common-rest-2.3.0-SNAPSHOT.jar com.pacbio.secondary.analysis.daemon.AutoDaemon
71057    25493 25491  0 Jun03 ?        00:00:40 jsvc.exec -Xms256m -Xmx256m -user smrtanalysis -pidfile /tmp/kodosd.pid -home /opt/smrtanalysis/current/redist/java -cp /opt/smrtanalysis/current/analysis/lib/java/daemon-2.3.0-SNAPSHOT.jar::/opt/smrtanalysis/current/common/lib/java/jersey-core-1.3.jar:/opt/smrtanalysis/current/common/lib/java/quartz-1.8.4.jar:/opt/smrtanalysis/current/common/lib/java/commons-lang-2.6.jar:/opt/smrtanalysis/current/common/lib/java/aws-java-sdk-

...

1.1.jar:/opt/smrtanalysis/current/common/lib/java/secondary-common-rest-2.3.0-SNAPSHOT.jar com.pacbio.secondary.analysis.daemon.AutoDaemon
```

If the above output is not returned, The autoDaemon is not running. Proceed to Step 3.

If there are more than two Kodos services running, all processes should be terminated by executing
```
kill <PID>
```
Then proceed to Step 3.

3. Start Kodos with

```
$SMRT_ROOT/admin/bin/kodosd start
```

Confirm the service is running by returning to Step 2.

###Checking the Instrument URI and PrimaryTimestamp###

Check that the instrumentURI and primaryTimestamp values in the smrtportal database are not set to NULL:

1. Stop Kodos.
```
$ sudo $SMRT_ROOT/admin/bin/kodosd stop
```

2. Log into MySQL and check the Input table in the smrtportal database.
```
$ mysql -D smrtportal -u smrtportal –psmrtportal
mysql> SELECT instrumentUri, primaryTimestamp from smrtportal.Input;
```

3. If there are NULL entries, reset the `instrumentUri` and `primaryTimestamp` values:
```
mysql> UPDATE smrtportal.Input SET instrumentUri = ‘http://[IP_ADDRESS_OF_RS_INSTRUMENT]:[INSTRUMENT_WEB_SERVICES_PORT]’;
mysql> UPDATE smrtportal.Input SET primaryTimestamp = NOW();
```

4. Start Kodos.
```
$ $SMRT_ROOT/admin/bin/kodosd start
```


[Checklist: Troubleshooting Automatic Secondary Analysis] (https://na5.salesforce.com/sfc/p/#70000000IVif/a/70000000PfS1/_cPugXdSLcJTj1DiTLb39QFfRJrRFcfX8XXDr2fXW_8=)
