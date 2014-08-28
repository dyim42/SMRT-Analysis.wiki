The installation assumes that the MySQL instance is **local**. If you need to configure SMRT Analysis to use a **remote** mysql server, do the following:

1. Execute `$SEYMOUR_HOME/etc/scripts/SMRTPortalSchema.sql` on the remote server to create the smrtportal database:
```
mysql -u someUser [-pSomePasswd] < SMRTPortalSchema.sql
```
2.  Execute `dbdata.sh` on the remote server to initialize the smrtportal database with data:
```
source /opt/smrtanalysis/etc/setup.sh
/opt/smrtanalysis/etc/scripts/dbdata.sh
```

3.  Edit ` $SEYMOUR_HOME/redist/apache-tomcat-7.0.23/webapps/smrtportal/WEB-INF/classes/META-INF/persistence.xml` and change `localhost` and `port` in the `javax.persistence.jdbc.url` value from `mysql://localhost:port/smrtportal` to the hostname of the remote host.

4. Restart tomcat
```
$SEYMOUR_HOME/etc/scripts/tomcatd stop
$SEYMOUR_HOME/etc/scripts/tomcatd start
``` 