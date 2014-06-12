### Step 1:  Show memory usage
Go to **Tools > Options > Global**, and check `Always show memory usage in status bar`. Observe the memory usage to see if it has reached the maximum on either the client computer (your laptop) or the server (smrtanalysis host).

### Step 2:  Edit vis.jnlp
Go to `$SEYMOUR_HOME/common/etc/` and edit the `vis.jnlp` file. Find the line that says:

```
 <resources>
        <j2se version="1.6+" java-vm-args="-Xms256m -Xmx1024m" href="http://java.sun.com/products/autodl/j2se"/>

```

Edit the `-Xms` and `-Xmx` parameters to allocate more memory to the process. The java `-Xms` variable stands for initial heap size and the `-Xmx` stands for maximum heap size.