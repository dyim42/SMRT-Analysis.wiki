Run the installation script:
```
cd $SEYMOUR_HOME/etc/scripts/postinstall
./configure_smrtanalysis.sh
```

The installation script requires the following input:
* The system name. (Default: hostname -a)
* The port number that the services will run under. (Default: 8080)
* The Tomcat shutdown port. (Default: 8005)
* The user/group to run the services and set permissions for the files. 
(Default: smrtanalysis:smrtanalysis)
* The mysql user name and password to install the database. (Default: root:no password)