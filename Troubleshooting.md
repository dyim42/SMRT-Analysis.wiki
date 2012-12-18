# SMRT Analysis Installs and Upgrades
## SMRT Analysis Install
### Issue: The configure_smrtanalysis.sh script fails - Joey
Make sure that all required libraries are installed.  See installation documentation for specifics for your OS.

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

Make sure the system user executing the script is either the smrtanalysis user, or is superuser.
The user which SMRT Analysis will be running under will need to be created, as well as a MySQL user with elevated privileges for creating the smrtportal schema.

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
### Issue:  I do not have the correct permissions to upgrade - Joey, Jane
### Issue:  Cannot acdess SMRT cells - Jane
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