If you see the following errors:
```
Unable to initialize environment because of error: cannot register event client. 
Only 99 event clients are allowed in the system Exiting.

Unable to initialize environment because of error: range_list contains no elements [sic]
```
The problem is that ``MAX_DYN_EC`` (the number of dynamic event clients) in ``qmaster_params`` defaults to 99. Each qsub using ``sync -y`` is a dynamic event client. To fix this, increase the ``MAX_DYN_EC`` value, for example, to 1000. If this does **not** fix the issue, use the ``qsw.py`` script instead.