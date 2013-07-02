### Step 1:  Show memory usage
Go to Tools --> Preferences --> Global, and check "Always show memory usage in status bar".  Observe the memory usage to see if it has reached the maximum on either the client computer (your laptop) or the server (smrtanalysis host)

### Step 2:  Edit vis.jnlp
Go to `$SEYMOUR_HOME/common/etc/` and edit the vis.jnlp.  Find the line that says:

```

```

And edit to -Xms and -Xmx paramters to allocate more memory to the process.