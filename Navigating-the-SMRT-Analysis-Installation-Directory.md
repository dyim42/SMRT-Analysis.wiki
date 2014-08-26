###Reorganized Directory Structure###
Starting with SMRT Analysis v2.1.0, the directory structure has changed.  Instead of the environment variable ```SEYMOUR_HOME```, ```SMRT_ROOT``` is defined as the top-level directory of the SMRT Analysis installation.  Please ensure that these variables are not defined explicitly in any ``setup.sh`` files or elsewhere, such as in user ``.bash*`` files, ``/etc/profile``, or scripts in ``/etc/profile.d/``.  Although not a strict requirement, we recommend ``SMRT_ROOT=/opt/smrtanalysis/``.

Below is what a ``SMRT_ROOT`` directory hierarchy might look like for v2.3.0 following a series of upgrades/patches ("`->`" = symbolic link):

```
$SMRT_ROOT
├── admin -> current/admin
│   ├── bin
│   └── log
├── current -> install/smrtanalysis-2.3.0.139491
├── install
│   ├── smrtanalysis-2.1.0.128013
│   ├── smrtanalysis-2.1.1.128514
│   ├── smrtanalysis-2.1.1.128514-patch-0.1
│   ├── smrtanalysis-2.2.0.133377
│   ├── smrtanalysis-2.2.0.133377-patch-1.134216
│   ├── smrtanalysis-2.2.0.133377-patch-2.134913
│   ├── smrtanalysis-2.2.0.133377-patch-3.137015
│   ├── smrtanalysis-2.3.0.139491
│   ├── smrtanalysis_2.3.0.139491
│   │   ├── admin
│   │   ├── analysis
│   │   ├── bin
│   │   ├── common
│   │   │   ├── etc
│   │   │   ├── inputs_dropbox -> userdata/inputs_dropbox
│   │   │   ├── jobs -> userdata/jobs
│   │   │   ├── jobs_archive -> userdata/jobs_archive
│   │   │   ├── jobs_dropbox -> userdata/jobs_dropbox
│   │   │   ├── lib
│   │   │   ├── log
│   │   │   ├── protocols
│   │   │   ├── references -> userdata/references
│   │   │   ├── references_dropbox -> userdata/references_dropbox
│   │   │   ├── test
│   │   │   ├── userdata -> ../../../userdata
│   │   │   ├── userdata.d
│   │   │   └── www
│   │   ├── doc
│   │   ├── etc
│   │   ├── installerdeps
│   │   ├── licenses
│   │   ├── miscdeps
│   │   ├── misclibs
│   │   ├── postinstall -> etc/scripts/postinstall
│   │   ├── redist
│   │   ├── smrtcmds
│   │   └── support
│   ├── smrtanalysis-2.3.0.139491-patch-0.1.123456
│   └── smrtanalysis-addon-internal_2.3.0.139491
│       ├── admin
│       ├── etc
│       └── prerun_files
├── smrtcmds -> current/smrtcmds
├── tmpdir -> /tmp
└── userdata -> /path/to/NFS/mounted/offline_storage
    ├── database
    │   ├── current -> mysql
    │   └── mysql
    ├── inputs_dropbox
    ├── jobs
    │   └── 016
    │       └── 016437
    │           ├── data
    │           ├── log
    │           ├── movie_metadata
    │           ├── results
    │           └── workflow
    ├── jobs_archive
    ├── jobs_dropbox
    ├── log
    │   ├── log
    │   └── mysql
    ├── references
    │   ├── 2kb_Control
    │   ├── 4kb_Control
    │   ├── 600bp_Control
    │   ├── ecoli
    │   ├── lambda
    │   ├── pacbio_barcodes_384
    │   ├── pacbio_barcodes_paired
    │   ├── s_cerevisiae
    │   ├── Standard_v1
    │   └── Strobe_v1
    ├── references_dropbox
    ├── runtime
    │   ├── run
    │   └── tmp
    └── shared_dir
        └── tmpWY2aRJ
```