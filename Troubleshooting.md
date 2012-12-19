# SMRT Analysis Installs and Upgrades
## SMRT Analysis Install
### Issue: The configure_smrtanalysis.sh script fails - Joey
Make sure that all required libraries are installed.

**Ubuntu 10.04 +**

```
apt-get install mysql-server libssl0.9.8 libgfortran3 liblapack3gf libxml-parser-perl
```

**CentOS 5.6 +**

```
yum install mysql-server perl-XML-Parser.x86_64 libgfortran openssl openssl098e
```

**CentOS 6 +**
```
yum install mysql-server perl-XML-Parser.x86_64 libgfortran compat-libgfortran-41 openssl openssl098e
```

Make sure the system user executing the script is either the `smrtanalysis` user, or is superuser.

The user which SMRT Analysis will be running under will need to be created, as well as a MySQL user with elevated privileges for creating the smrtportal schema.

SEE ALSO: [SMRT Analysis Software Installation]

### Issue: I cannot create a mysql database - Joey
### Issue: Environment variables are not set correctly 
All environment variables used by SMRT Analysis are specified in `/opt/smrtanalysis/analysis/etc/smrtpipe.rc`.  A common error occurs when the **TMP** and **SHARED_DIR** variables are set to directories that do not exist on your file system.  To correct the error, create the directories in the local file system, and give the directories write permissions.

```
sudo mkdir /scratch/  
sudo chmod +x /scratch/  

sudo mkdir /opt/smrtanalysis/common/userdata/shared_dir/  
sudo chmod +x opt/smrtanalysis/common/userdata/shared_dir/  
```

Then assign those directories to the environment variables by editing smrtpipe.rc:
```
TMP=/scratch/
SHARED_DIR=/opt/smrtanalysis/common/userdata/shared_dir/
```

### Issue: I cannot create softlinks to services - Joey
## SMRT Analysis Upgrade
### Issue:  I do not have the correct permissions to upgrade 
SMRT Analysis upgrades are very sensitive to ownership and permission settings.  During upgrade, you need to make sure that you are the same user as the user who installed the previous version of SMRT Analysis.  You can check this by examining the ownership of the `$SEYMOUR_HOME` directory:

```
user1@server$ ls -l /opt
lrwxrwxr-x 1 smrtanalysis smrtanalysis 32 2012-12-17 08:02 smrtanalysis -> smrtanalysis-1.4.0
drwxrwxr-x 8 smrtanalysis smrtanalysis 142 2012-05-17 21:38 smrtanalysis-1.3.1
drwxrwxr-x 8 smrtanalysis smrtanalysis 142 2012-05-17 21:38 smrtanalysis-1.3.3
drwxrwxr-x 8 smrtanalysis smrtanalysis 142 2012-05-17 21:38 smrtanalysis-1.4.0
logout
```
```
smrtanalysis@server$ /opt/smrtanalysis/etc/scripts/postinstall/upgrade_and_configure_smrtanalysis.sh
```

In this example, the `$SEYMOUR_HOME` directory is set to `/opt/smrtanalysis/` and this directory is actually a softlink to smrtanalysis-1.4.0, which is owned by the user **smrtanalysis** belonging to the group **smrtanalysis**.  However, you are currently logged in as **user1**.  In order to proceed, you must log out and log back in as the user **smrtanalysis**. This user should now run upgrade_and_configure_smrtanalysis.sh




If you lost the credentials for the **smrtanalysis** user, you need a root user (with sudo permissions) to change the ownership of `$SEYMOUR_HOME`. say **user1**, and then run upgrade_and_configure_smrtanalysis.sh as the new user.

```
user1@server$ sudo chown -R user1:group1 /opt/smrtanalysis/
user1@server$ sudo chown -R user1:group1 /opt/smrtanalysis-1.4.0/
user1@server$ ls -l /opt
lrwxrwxr-x 1 user1 group1 32 2012-12-17 08:02 smrtanalysis -> smrtanalysis-1.4.0
drwxrwxr-x 8 smrtanalysis smrtanalysis 142 2012-05-17 21:38 smrtanalysis-1.3.1
drwxrwxr-x 8 smrtanalysis smrtanalysis 142 2012-05-17 21:38 smrtanalysis-1.3.3
drwxrwxr-x 8 user1 group1 142 2012-05-17 21:38 smrtanalysis-1.4.0
```


If you **DO NOT** have sudo and, you **ARE NOT** the same user who installed the previous version, ****you cannot upgrade smrtanalysis****.  You MUST either log in as the same user, or find an administrator with root privileges to reset the ownership and permissions in the `$SEYMOUR_HOME` directory.
### Issue:  Cannot access SMRT cells 
### Issue:  Cannot access references - Joey

***

# SMRT Portal
##Administration
### Issue: I cannot see the SMRT Portal page - Jane, Joey
### Issue: I cannot log into SMRT Portal - Joey

##Creating/Running Jobs
### Issue:  I cannot launch a job -Jane
### Issue:  The job is very slow - Joey,Jane

## Import and Manage Data
### Issue: I cannot scan for new SMRT Cells - Jane


***


#SMRT View
### Issue:  SMRT View does not launch - jane/joey
### Issue: SMRT View is slow - joey


***
#Staging, TBD - mj
### Issue: (only happened when users are not following the manual) jobs got submitted as root
```
smrtanalysis@server$ qstat -u \*
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID
-----------------------------------------------------------------------------------------------------------------        
4298052 0.47166 S52657     root         qw    12/09/2012 22:12:57                                    1
```
You should go back to change /etc/init.d/tomcatd and change from
```sh $CATALINA_HOME/bin/startup.sh```
to
```su -c "sh $CATALINA_HOME/bin/startup.sh" smrtanalysis```
(Don't forget to use root to do ```/etc/init.d/tomcatd stop```, ```qdel the jobs``` and ```/etc/init.d/tomcatd start``` as well.)