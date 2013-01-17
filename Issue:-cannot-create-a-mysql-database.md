In order to install SMRT Portal, you must know the credentials to log into your mysql server as root.  The configure_smrtanalysis.sh script will prompt you for the username (default root) and the password (default no password).  

You can test different passwords to see if you can log by typing the following:

mysql -u <root> -p <mysql>

If you do not know your password or your system administrator has forgotten it, you may want to try resetting it like so:
http://dev.mysql.com/doc/refman/5.0/en/resetting-permissions.html