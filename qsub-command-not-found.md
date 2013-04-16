If you see a `qsub: command not found` or `qconf: not found` error in your smrtpipe.log file, this indicates that your Job Managment system (In this case SGE) is not configured properly, and the smrtanalysis user does not have the `qsub` or any `q-`commands defined in its path.

To fix this problem for the smrtanalysis user, you must define the `SGE_ROOT` and `SGE_CELL` variables in the user's .bashrc file.  Append the following lines to the `~smrtanalysis/.bashrc` file by typing:

```
echo "export SGE_ROOT=<sge_root>
export SGE_CELL=<cell_name>
source $SGE_ROOT/$SGE_CELL/common/settings.sh" >> ~smrtanalysis/.bashrc
```
Where `<sge_root>` is usually `/usr/share/gridengine` in CentOS, or `/var/lib/gridengine` in Ubuntu, and `<cell_name>` is usually `default` if you installed SGE using yum or apt.

To fix this problem for other users, ask your IT department to define the same variables in the system profile for all users.