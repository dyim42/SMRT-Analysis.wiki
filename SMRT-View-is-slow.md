###  1. Reduce Max Bases
Set the **Details Panel Max Bases** preference to a smaller number. This option specifies the maximum number of bases to display in the Details panel. The **higher** the number, the **slower** SMRT View may be to load files, especially files with high coverage.  

To change the setting: 
Choose **Tools > Preferences**, click **Details Panel**, select **Fixed Range** or **Dynamic Range**, enter a smaller number into the field, then click **OK**.

### 2. Increase Java memory 
Change the `JAVA_OPTS` variable (`-Xmx` option) to a larger number in `$SMRT_ROOT/admin/bin/tomcatd-initd`

```
export JAVA_OPTS="-d64 -server -Xmx8g
```

### 3.  Change to a faster file system (flash, or local).
This may not be possible, but SMRT View will perform better if it can read the cmp.h5 files quicker.  This can be achieved by changing the installation directory to a faster file system, such as flash, or running jobs on a local file system.

### 4.  Split your reference genome
Split your reference into smaller pieces (e.x. one file per chromosome) and re-run in several jobs.  This would decrease the burden on SMRT View and improve performance.