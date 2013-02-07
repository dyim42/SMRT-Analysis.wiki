Following are the steps for installing SMRT Analysis v1.4.0. For further details, click on the individual steps.

1. Select an installation directory to assign to the $SEYMOUR_HOME environmental variable. In this summary, we use ``/opt/smrtanalysis``. 

2. Decide on a sudo user who will perform the installation. In this summary, we use ``<thisuser>``, who belongs to ``<thisgroup>``. **Note**: The user installing SMRT Analysis **must** have sudo access.

3. Extract the tarball and softlink the directories:
```
tar -C /opt -xvvzf <tarball_name>.tgz
ln -s /opt/smrtanalysis-1.4.0 /opt/smrtanalysis
sudo chown -R <thisuser>:<thisgroup> smrtanalysis-1.4.0
```
4. Edit the setup script``/opt/smrtanalysis-1.4.0/etc/setup.sh`` to match your installation location:
```
SEYMOUR_HOME=/opt/smrtanalysis
```