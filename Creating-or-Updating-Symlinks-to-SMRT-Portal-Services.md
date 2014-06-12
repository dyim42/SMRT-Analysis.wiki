When installing or updating SMRT Analysis as a non-superuser, sometimes symlinks to Tomcat and Kodos services are not created or changed from the previous installation.  These symlinks will have to be created manually by a user with write permission to `/etc/init.d/`.

## Installation

**sudo user required for installation steps**

### Link to the script from `/etc/init.d/`
```
$ sudo rm /etc/init.d/tomcatd
$ sudo ln -sfn $SMRT_ROOT/admin/bin/smrtportald-initd /etc/init.d/smrtportald-initd
$ sudo ln -sfn $SMRT_ROOT/admin/bin/kodosd /etc/init.d/kodosd
```

## Manual operations

### Starting the daemon

```
$ /etc/init.d/smrtportald-initd start
$ /etc/init.d/kodosd start
```

### Stopping the daemon

```
$ /etc/init.d/smrtportald-initd stop
$ /etc/init.d/kodosd stop
```

### Restarting the daemon

```
$ /etc/init.d/smrtportald-initd restart
$ /etc/init.d/kodosd restart
```