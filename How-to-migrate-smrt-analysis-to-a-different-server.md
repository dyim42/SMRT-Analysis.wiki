Migrating SMRT Portal to another server is a manual process.  You must migrate the mysql database that stores all the SMRT cell, job and user metadata. You must also update the hostname, and update the paths to the run directory if these have changed.  There are two ways to migrate SMRT Portal to a different server.  

## Option 1:  Fresh install on a new server  
Choose this option if you are less comfortable with troubleshooting on the command-line. You can also do this if you tried option 2 but it did not work or you encountered unexpected errors that you could not recover from.  The only downside to this option is that you have to import the old SMRT Portal jobs one at a time.

### Step 1: Make a list of all the old job IDs that you wish to keep
### Step 2: Install the latest SMRT Analysis on the new server
### Step 3: Import SMRT Cells 
Go to SMRT Portal --> Design Job --> Import and Manage --> Import SMRT Cells 
Enter the path to the directory that contains all the SMRT Cells
click save --> select the new path --> click scan
### Step 4: Import SMRT Portal Jobs
Go to SMRT Portal --> Design Job --> Import and Manage --> Import Jobs
Copy old jobs to the `/opt/smrtanalysis/userdata/jobs_dropbox` directory
select the jobs --> click scan



## Option 2:  Manually move the entire `$SMRT_ROOT` directory and reconfigure the hostname.
Choose this option if you are comfortable with troubleshooting on the command-line.  Please read these instructions and any prompts very carefully.  If this migration does not work, you can always do option 1, which is more robust.

### Step 1. Turn off web services
```
$SMRT_ROOT=/opt/smrtanalysis
$SMRT_ROOT/admin/bin/smrtportald-initd stop
```

### Step 2.  Move the $SMRT_ROOT directory to the new server
Perform a file system move or copy of the `$SMRT_ROOT` directory and all of its subdirectories from the old host to the new host, and make sure the `smrtanalysis` user has read, write and execute permissions.
```
mv $SMRT_ROOT /path/on/new/server
chmod -R 755 $SMRT_ROOT
```

Manually check that the following softlinks are valid in the new location:

1. `$SMRT_ROOT/userdata` and subdirectories should contain data from original host

2. `$SMRT_ROOT/tmpdir` should be a softlink pointing to a local directory that exists on the new host and all its child nodes.  

3. `$SMRT_ROOT/shared_dir` should be a softlink pointing to a NFS-mounted directory that exists on the new host and all its child nodes


### Step 3.  Reconfigure the hostname
Run `$SMRT_ROOT/etc/postinstall/scripts/configure_smrtanalysis.sh` and enter the hostname of the new server to configure smrtanalysis on your new server. Skip the database and distributed computing configuration steps.

### Step 4: Refresh paths to SMRT Cells on the new server
Go to SMRT Portal --> Design Job --> Import and Manage --> Import SMRT Cells 
Enter the path to the directory that contains all the SMRT Cells
click save --> select the new path --> click scan

### Step 5. Turn on web services
```
$SMRT_ROOT=/opt/smrtanalysis
$SMRT_ROOT/admin/bin/smrtportald-initd start
```
