###Reorganized Directory Structure###
Starting with SMRT Analysis v2.1.0, the directory structure has changed.  Instead of the environment variable ``$SEYMOUR_HOME``, ``$SMRT_ROOT`` is defined as the top-level directory of the SMRT Analysis installation.  Please ensure that these variables are not defined explicitly in any ``setup.sh`` files or elsewhere, such as in user ``.bash*`` files, ``/etc/profile``, or scripts in ``/etc/profile.d/``.  Although not a strict requirement, we recommend ``SMRT_ROOT=/opt/smrtanalysis/``.

Below is a typical directory hierarchy of ``$SMRT_ROOT`` ("`->`" = symbolic link):

```
/opt/smrtanalysis
├── admin -> current/admin
│   ├── bin
│   └── log
├── current -> install/smrtanalysis-2.2.0.133377
├── install
│   ├── smrtanalysis-2.1.0.128013
│   ├── smrtanalysis-2.1.1.128514
│   ├── smrtanalysis-2.1.1.128514-patch-0.1
│   ├── smrtanalysis-2.2.0.133377
│   ├── smrtanalysis-2.2.0.133377-patch-1.134216
│   └── smrtanalysis-2.2.0.133377-patch-2.134913
├── README
├── scripts
├── tmpdir -> /tmp
└── userdata -> /path/to/NFS/mounted/offline_storage
    ├── database
    ├── inputs_dropbox
    ├── jobs
    ├── jobs_archive
    ├── jobs_dropbox
    ├── log
    ├── references
    ├── references_dropbox
    ├── runtime
    └── shared_dir
```
