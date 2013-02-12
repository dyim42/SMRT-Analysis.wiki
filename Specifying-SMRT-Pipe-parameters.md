The ``--params`` option is the most important SMRT Pipe option, and is required for any sophisticated use. The option specifies an XML file that controls:

* The analysis modules to run.
* The **order** of execution.
* The **parameters** used by the modules.

The general structure of the settings XML file is as follows:
```
<?xml version="1.0"?>
<smrtpipeSettings>

<protocol>
...global parameters...
</protocol>

<module id="module_1">
...parameters...
</module>

<module id="module_2">
...parameters...
</module>

</smrtpipeSettings>
```

* The ``protocol`` element allows setting global parameters that could possibly be used by all modules.
* Each ``module`` element defines an analysis module to run. 
* The order of the ``module`` elements defines the order in which the modules execute.

SMRT Portal protocol templates are located in: ```$SEYMOUR_HOME/common/protocols/```.

SMRT Pipe modules are located in: 
``$SEYMOUR_HOME/analysis/lib/pythonx.x/pbpy-0.1-py2.7.egg/pbpy/smrtpipe/modules/``.

You specify parameters by entering a key-value pair in a ``param`` element. 
* The name of the key is in the name attribute of the ``param`` element.
* The value of the key is contained in a nested value element. 

For example, to set the parameter named ``reference``, you specify:
```
<param name="reference">
  <value>/share/references/repository/celegans</value>
</param>
```

