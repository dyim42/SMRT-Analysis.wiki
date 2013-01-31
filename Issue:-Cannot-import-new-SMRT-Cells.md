The assumed file structure needed to import SMRT Cells is a top-level-directory that contains the `metadata.xml` file and an "Analysis_Results" directory that contains the `bas.h5` file.

```
top-level-directory
    *.metadata.xml
    Analysis_Results
        *.bas.h5
```

Make sure the directory is in this file structure, and execute `ls -l` to make sure that the smrtanalysis user has read permissions to the files and execute permissions to the directories.
