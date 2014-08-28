##Introduction##

This document describes a series of troubleshooting steps to ensure that secondary auto-analysis processing takes place.

When selecting a secondary analysis protocol in RS Remote, that protocol is automatically initiated upon completion of primary analysis.  After secondary analysis is finished, results can be viewed in SMRT® Portal.  Kodos Secondary Auto-Analysis Daemon is controlled by `kodosd` service.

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


###Check for Running `kodosd` autoDaemon Processes###
After starting the Kodos autoDaemon,  check that `kodosd` continues to run on the server:

1. SSH into the SMRT Analysis server.
2. Check that the Kodos autoDaemon process is running:

```
sudo ps –ef | grep kodos
```
should return output showing two `kodosd` services, similar to:
```
smrtanalysis      23681     1  0 12:52 ?        00:00:00 jsvc.exec -Xms256m -Xmx256m -user fas -pidfile /tmp/kodosd.pid -home /net/usmp-data3-10g/ifs/data/vol53/fas/secondary/opt/smrtanalysis/current/redist/java
...
smrtanalysis      23682 23681  0 12:52 ?        00:00:07 jsvc.exec -Xms256m -Xmx256m -user fas -pidfile /tmp/kodosd.pid -home /net/usmp-data3-10g/ifs/data/vol53/fas/secondary/opt/smrtanalysis/current/redist/java
...
root     29597 15158  0 13:37 pts/23   00:00:00 grep kodosd
```

If there are more than two `kodosd` services running, or services running under different or multiple users, all processes should be terminated by executing
```
kill <PID>
```
for each process, then start `kodosd` with
```
$SMRT_ROOT/admin/bin/kodosd start
```

Confirm the `kodosd` processes are running by repeating Step 2.

An additional confirmation can be to check for the lock file and timestamps for the autoDaemon logs.  :

```
$ ls -l $SMRT_ROOT/current/common/log/autoDaemon
total 434
-rw-r--r-- 1 smrtanalysis smrtanalysis 139475 2014-06-04 12:47 autoDaemon.0.log
-rw-r--r-- 1 smrtanalysis smrtanalysis      0 2014-06-04 12:06 autoDaemon.0.log.lck
```


###Testing the URI Paths###
1. In RS Remote, choose View -> Settings -> Data Sources.
2. Check the In-Instrument, Windows and Unix Path URIs (Uniform Resource Identifiers) by clicking the respective Test buttons. All path URIs must pass the test. (For information on specifying the path URIs, see the document Installing and Setting Up RS Remote.)
3. Click Apply.
4. Exit and then restart RS Remote.


###Testing the Web Server Address###
1. In RS Remote, choose View -> Settings -> Secondary Analysis.
2. Copy the path in the Web Server Address field, paste it into a web browser, confirm settings are valid with the use of  testing functions provided in the configuration UI.
3. In RS Remote, click Apply.


###Configuring Instrument Web Service URIs###

Kodos must be configured to communicate with the PacBio RS II Blade Center.  Failure to do so may result in messages in `$SMRT_ROOT/current/common/log/autoDaemon/autoDaemon.0.log`, similar to:
```
Jun 09, 2014 2:46:15 PM com.pacbio.secondary.analysis.daemon.rest.DataProviderImpl getThenRead
INFO: GET-ing from uri > http://100.10.0.1:8080/smrtportal/api/settings/instrument-uris
Jun 09, 2014 2:46:15 PM com.pacbio.secondary.analysis.daemon.rest.DataProviderImpl getThenRead
INFO: Returned <  [ "http://PRIMARY_HOST:8081" ]
```
To specify the Instrument Web Service URI:

1. Log in to SMRT Portal as a user with the administrator role.
2. Click *Admin* -> *Change Settings*.
3. Under the section Instrument Web Service URIs, Click *Add*, then enter the IP address or host name of the instrument, and port number, which is `8081`.  URIs will typically be in the form of `http://pap01-12345:8081`, where '`12345`' is the Instrument number of the PacBio RS II.
4. Click *Test* to confirm the communication is successful.
5. If the entry for `http://PRIMARY_HOST:8081` exists, select the entry and click *Remove*.


###Check the autoDaemon Logs###

####Check the timestamps on the autoDaemon log files####
```
ls -l $SMRT_ROOT/current/common/log/autoDaemon
total 434
-rw-r--r-- 1 smrtanalysis smrtanalysis 139475 2014-06-04 12:47 autoDaemon.0.log
-rw-r--r-- 1 smrtanalysis smrtanalysis      0 2014-06-04 12:06 autoDaemon.0.log.lck
```
* The timestamp for `autoDaemon.0.log.lck` should coincide with when `kodosd` was started.
* The timestamp for `autoDaemon.0.log` should coincide with the end of the last work loop completed, and should be within the last 5 minutes for a running `kodosd`.

####Look for error messages in the log####

Many errors in `autoDaemon.0.log` can be found in and immediately following lines starting with `SEVERE`.

An example:

```
SEVERE: Failed to get instrument output
com.sun.jersey.api.client.ClientHandlerException: java.net.UnknownHostException: null
        at com.sun.jersey.client.urlconnection.URLConnectionClientHandler.handle(URLConnectionClientHandler.java:128)
        at com.sun.jersey.api.client.filter.HTTPBasicAuthFilter.handle(HTTPBasicAuthFilter.java:78)
        at com.sun.jersey.api.client.Client.handle(Client.java:569)
        at com.sun.jersey.api.client.WebResource.handle(WebResource.java:556)
        at com.sun.jersey.api.client.WebResource.get(WebResource.java:179)
        at com.pacbio.secondary.analysis.daemon.rest.DataProviderImpl.getThenRead(DataProviderImpl.java:75)
        at com.pacbio.secondary.analysis.daemon.rest.DataProviderImpl.getInstrumentOutputJson(DataProviderImpl.java:53)
        at com.pacbio.secondary.analysis.daemon.rest.DataProvider.getInstrumentOutput(DataProvider.java:86)
        at com.pacbio.secondary.analysis.daemon.AutoJob.getInstrumentOutput(AutoJob.java:129)
        at com.pacbio.secondary.analysis.daemon.AutoJob.execute(AutoJob.java:88)
        at org.quartz.core.JobRunShell.run(JobRunShell.java:216)
        at org.quartz.simpl.SimpleThreadPool$WorkerThread.run(SimpleThreadPool.java:549)
Caused by: java.net.UnknownHostException: null
        at java.net.AbstractPlainSocketImpl.connect(AbstractPlainSocketImpl.java:178)
        at java.net.SocksSocketImpl.connect(SocksSocketImpl.java:391)
        at java.net.Socket.connect(Socket.java:579)
        at sun.net.NetworkClient.doConnect(NetworkClient.java:175)
        at sun.net.www.http.HttpClient.openServer(HttpClient.java:388)
        at sun.net.www.http.HttpClient.openServer(HttpClient.java:483)
        at sun.net.www.http.HttpClient.<init>(HttpClient.java:213)
        at sun.net.www.http.HttpClient.New(HttpClient.java:300)
        at sun.net.www.http.HttpClient.New(HttpClient.java:316)
        at sun.net.www.protocol.http.HttpURLConnection.getNewHttpClient(HttpURLConnection.java:992)
        at sun.net.www.protocol.http.HttpURLConnection.plainConnect(HttpURLConnection.java:928)
        at sun.net.www.protocol.http.HttpURLConnection.connect(HttpURLConnection.java:846)
        at sun.net.www.protocol.http.HttpURLConnection.getInputStream(HttpURLConnection.java:1296)
        at java.net.HttpURLConnection.getResponseCode(HttpURLConnection.java:468)
        at com.sun.jersey.client.urlconnection.URLConnectionClientHandler._invoke(URLConnectionClientHandler.java:215)
        at com.sun.jersey.client.urlconnection.URLConnectionClientHandler.handle(URLConnectionClientHandler.java:126)
        ... 11 more

Jun 04, 2014 12:05:55 PM com.pacbio.secondary.analysis.daemon.AutoJob execute
INFO: No instrument outputs to submit...
```
