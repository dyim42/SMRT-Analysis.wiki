# Common ERRORS in v2.1.1

# Common data-related ERRORS in all versions

## Corrupted SMRT Cells
SMRT Portal only checks that a metadata.xml, bas.h5, and bax.h5 exist.  It does not check that these files are valid and in the correct format.  If they are in fact corrupted, the smrtpipe job will fail immediately with this error in the first module after P_Fetch, which is usually P_Filter:

```
[ERROR] 2013-11-14 09:27:28,952 [pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > ERROR:root:I/O Error in accessing pls.h5 files. (/opt/smrtanalysis/common/jobs/016/016615/input.chunk002of006.fofn)
[ERROR] 2013-11-14 09:27:28,953 [pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > ERROR:root:[Errno None] Unable to process H5 file: /path/to/smrtcell/directory/A02_2/Analysis_Results/m131112_224710_42196_c100580172550000001823090204021445_s1_p0.3.bax.h5
[ERROR] 2013-11-14 09:27:28,953 [pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > None
[ERROR] 2013-11-14 09:27:28,953 [pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > Your job 8240 ("Ffil016615") has been submitted
[ERROR] 2013-11-14 09:27:28,953 [pbpy.smrtpipe.engine.SmrtPipeTasks run 660] > Job 8240 exited with exit code 1.
[ERROR] 2013-11-14 09:27:31,033 [pbpy.smrtpipe.engine.SmrtPipeTasks __run_task 806] task://016615/P_Filter/filter_003of006 returned non-zero exit status (1)
```

You can verify the validity of your bax.h5 file by doing the following:

1. Verify that the fie is the correct size by comparing the size with other bax.h5 files using `ls -l`.

2. Check that the h5 file is valid using any linux h5 commands such as `h5ls`.  The output should look like this if it is valid:
```
Analysis_Results$ h5ls m130929_174907_42175_c100588662550000001823089804281484_s1_p0.1.bax.h5
PulseData                Group
ScanData                 Group
```
The output will look like this if it is invalid:
```
/Analysis_Results$ h5ls m130929_174907_42175_c100588662550000001823089804281484_s1_p0.1.bax.h5
m130929_174907_42175_c100588662550000001823089804281484_s1_p0.1.log: unable to open file
```
3.  Check that there is data in the h5 file using "h5dump".  The output should look something like this:
```
Analysis_Results$ h5dump m130929_174907_42175_c100588662550000001823089804281484_s1_p0.bas.h5 |head
HDF5 "m130929_174907_42175_c100588662550000001823089804281484_s1_p0.bas.h5" {
GROUP "/" {
   GROUP "MultiPart" {
      DATASET "HoleLookup" {
         DATATYPE  H5T_STD_U32LE
         DATASPACE  SIMPLE { ( 163482, 2 ) / ( 163482, 2 ) }
         DATA {
         (0,0): 0, 1,
         (1,0): 1, 1,
         (2,0): 2, 1,
```

Unfortunately, if the data is in fact corrupted, SMRT Portal will not be able to use it for any analysis.