The installation assumes that the MySQL instance is **local**. If the instance is **remote**, the following schema **must** be executed on the remote server; the file is located in ``$SEYMOUR_HOME/etc/scripts``.
```
mysql -u someUser [-pSomePasswd] < SMRTPortalSchema.sql
```