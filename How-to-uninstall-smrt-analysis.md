### Step 1:  Turn off services and remove softlinks
```
sudo /etc/init.d/tomcatd stop
sudo /etc/init.d/kodosd stop
rm /etc/init.d/tomcatd
rm /etc/init.d/kodosd
```

### Step 2: Delete the mysql database
```
mysql -u smrtportal -psmrtportal --execute "drop database smrtportal"
```

### Step 3: Delete the smrtanalysis files
```
rm -rf <$EYMOUR_HOME>
```
<$SEYMOUR_HOME> is the install location of SMRT Analysis, and is `/opt/smrtanalysis` by default.

