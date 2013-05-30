The following error messages in smrtpipe.log:

```
/bin/sh: qsub: command not found

/bin/sh: qstat: command not found

/bin/sh: qconf: command not found
```

These messages in smrtpipe.log indicate that the SMRT Analysis user does not have the correct environment defined for the job management scheduler installed on the cluster (in this case, SGE).  More specifically, the user cannot find the `qsub`, `qstat`, or `qconf` commands in `$PATH`.

To fix this problem for the `smrtanalysis` user, the environment variables `SGE_ROOT` and `SGE_CELL` must be defined for the that user's .bashrc file.
Execute the following lines (including quotations) to add the relevant lines in the `~smrtanalysis/.bashrc` file:

```
echo "export SGE_ROOT=<root_name>
export SGE_CELL=<cell_name>
source $SGE_ROOT/$SGE_CELL/common/settings.sh" >> ~smrtanalysis/.bashrc
```
Where `<root_name>` is usually `/usr/share/gridengine` in CentOS, or `/var/lib/gridengine` in Ubuntu, and `<cell_name>` is usually `default` if you installed SGE using yum or apt (recommended).

To fix this problem more universally and for all users, including SMRT Pipe command-line users, add the following lines to `$SEYMOUR_HOME/etc/setup.sh`:

```
export SGE_ROOT=<root_name>
export SGE_CELL=<cell_name>
```

```
CONFIG_FILES=(
  ${SEYMOUR_HOME}/analysis/etc/setup.sh
  ${SEYMOUR_HOME}/common/etc/setup.sh
  "${SGE_ROOT}/${SGE_CELL}/common/settings.sh"  <-- add this line without the quotes to the CONFIG_FILES definition
)
```
