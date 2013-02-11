The "java.lang.outofmemoryerror: java heap space" error is a common java error that occurs when the SW does not allocate sufficient memory prior to running. (http://stackoverflow.com/questions/1596009/java-lang-outofmemoryerror-java-heap-space). Memory requirements for some java programs are hard-coded in some of the SMRT Analysis scripts, for example, $SEYMOUR_HOME/analysis/bin/motifMaker.sh:

`java -Xmx4000m -jar ${SEYMOUR_HOME}/analysis/lib/java/motif-maker-0.1.one-jar.jar $@ || exit $? `


The hard-coded memory limit is 4Gb, and depending on how much memory you have on each node, you can increase and re-run the program.  The java `-Xms` variable stands for initial heap size  and the `-Xmx` stands for maximum heap size.  By default, the values are 32m and 128m. 

