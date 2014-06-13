SMRT View is a client-server application.  Underlying problems can generally be traced to issues with the server, client (your laptop), or the network connecting the two.  

### Check the client

**Windows:** SMRT View needs Java 7 to execute the .jnlp file. Check your Java version by running `java -version` on a terminal or command-line prompt.  

**Mac OS:** SMRT View has problems with Java 7 on the Mac OS, but works with Java 6. If you are running Java 7, please follow the instructions on [this apple support page](http://support.apple.com/kb/HT5559) to revert Java Webstart back to 6.
  

####Read the Stacktrace

Example 1: Permissions problem
```
Caused by: net.sourceforge.jnlp.LaunchException: Fatal: Application Error: Cannot grant permissions to unsigned jars. Application requested security permissions, but jars are not signed. 
```

To fix this:

1. Open **Control Panel > Java > Security > Manage Certificates**.

2. Delete the certificates associated with SMRT Analysis. 

3. Double-click on the .jnlp file to reopen SMRT View.


### Check the network

Open your .jnlp file in a text editor, such as Notepad, and check to make sure the hostname is defined correctly. The first line of your jnlp file should look like this:

```
<jnlp spec="6.0+" version="1.3.3" codebase="http://localhost:8080/smrtview/axis2-web/app/bin" > 
```

In the above example, the hostname is incorrectly set to `localhost`, which means that only the server can see and open the jnlp file. For the client to also open the jnlp file and run SMRT View, it must be an externally facing name or ip address. You can reset the hostname by rerunning `$SEYMOUR_HOME/etc/scripts/postinstall/configure_smrtanalysis.sh` and typing it in when prompted.



### Check the server

Go to the SMRT View homepage in `http://<hostname>:8080/smrtview/`, and click the `Web Services Validation` link to check that all web services are on and that all library dependencies are installed.  Note any errors you see and correct them. Look for errors in the `$SEYMOUR_HOME/common/log/smrtview/` directory.  

Go to the SMRT View homepage in `http://<hostname>:8080/smrtview/`, and click the `SMRT View Test Page` link and launch the example provided. If this example does **not** launch, you may have to re-evaluate what you used as the "hostname" during initial installation. The `configure_smrtnalysis.sh` script uses the return from `hostname -a` as the default hostname. If you did not change this, or if you have dual DNS, or other more esoteric configurations, you must choose, or configure a hostname that can be recognized **both** by the client machines you wish to serve, as well as all the nodes that are internal to your compute cluster. After you chose the appropriate hostname, rerun `configure_smrtanalysis.sh` and manually type in this hostname when prompted. Skip the mysql creation portion of the script as you already have a mysql database instance.