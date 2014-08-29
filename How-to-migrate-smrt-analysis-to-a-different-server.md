Migrating SMRT Portal to another server is a manual process.  You must migrate the mysql database that stores all the SMRT cell, job and user metadata. You must also update the hostname, and update the paths to the run directory if these have changed.  There are two ways to migrate SMRT Portal to a different server.  

## Option 1:  Install and import
Choose this option if you are less comfortable with troubleshooting on the command-line. You can also do this if you tried option 2 but it did not work or you encountered unexpected errors that you could not recover from.  The only downside to this option is that you have to import the old SMRT Portal jobs one at a time.

Note the following:
* Many of the steps below can be automated using the web services API which is documented for each release.
* If you install the new SMRT Analysis on the same server as the old, you will have to do the following:
  * shutdown the old SMRT Analysis installation before installing the new
  * if you intend to use both simultaneously you will also need to:
    * choose different ports for the new servers
    * choose different paths for the userdata
* There is no distinction between importing unarchived and archived jobs from the old server.
  * Archiving is nothing more than relocating to a different location specified in your config.xml
  * To have jobs archived in the new install, just import them and then archive them
* The jobids will change when imported to the new server

### Step 1: Make a list of all the old job IDs, references, and users that you wish to keep
### Step 2: Install the latest SMRT Analysis on the new server
Use the SMRT Analysis install procedure for the version you are installing.
### Step 3: Import SMRT Cells
Go to SMRT Portal --> Design Job --> Import and Manage --> Import SMRT Cells
Enter the path to the directory that contains all the SMRT Cells
click save --> select the new path --> click scan

Note that if you are moving the SMRT Cells to a new location, you should
do that before the import, but if you need to move them after this step,
just reimport them again from the new location (this will update the paths to
the cells).

### Step 4: Import SMRT Portal Jobs
Go to SMRT Portal --> Design Job --> Import and Manage --> Import SMRT Pipe Jobs
Copy or link the old job directories to the `$SMRT_ROOT/userdata/jobs_dropbox` directory
(you must define SMRT_ROOT to point to the root directory of your new installation
or replace it with the actual path)
select the jobs --> click scan

Note that the individual job directories must be copied or linked directly into
the jobs_dropbox directory.
For example: you can do something like this:
ln -s /opt/oldsmrtanalysis/current/common/jobs/016/016437 /opt/newsmrtanalysis/current/common/jobs_dropbox/016437
but NOT this:
ln -s /opt/oldsmrtanalysis/current/common/jobs/016 /opt/newsmrtanalysis/current/common/jobs_dropbox/016

### Step 5: Recreate References
Create the references you need on your new server in the same way that you did with your old one:
SMRT Portal --> Design Job --> Import and Manage --> Manage Reference Sequences
### Step 6: Recreate Users
Create the users you need on your new server in the saem way that you did with your old one.

## Option 2:  Move and re-configure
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
