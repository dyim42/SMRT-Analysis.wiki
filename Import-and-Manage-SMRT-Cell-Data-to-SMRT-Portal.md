###Primary Analysis Overview###

Once sequencing is initiated, the system’s computational blade center performs real-time signal processing, base calling and quality assessment. Primary analysis data, including read length, distribution, polymerase speed and quality measurement are streamed directly to the secondary analysis software. This data, as well as trace and pulse data, are also available through the RS Touch and RS Remote interfaces for quick assessment of a sequenced SMRT Cell.

###What files are transferred to secondary storage from primary analysis on the RSII blade server?###

Below is a typical directory hierarchy of files transferred from the primary analysis blade server to secondary storage server:

```
/path/to/secondary/storage/2420294/0011
├── Analysis_Results
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.1.bax.h5
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.1.log
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.1.subreads.fasta
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.1.subreads.fastq
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.2.bax.h5
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.2.log
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.2.subreads.fasta
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.2.subreads.fastq
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.3.bax.h5
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.3.log
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.3.subreads.fasta
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.3.subreads.fastq
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.bas.h5
│   ├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.sts.csv
│   └── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.sts.xml
├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.1.xfer.xml
├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.2.xfer.xml
├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.3.xfer.xml
├── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.mcd.h5
└── m140415_143853_42175_c100635972550000001823121909121417_s1_p0.metadata.xml

1 directory, 20 files
```


###What files are required for importing SMRT Cells into SMRT Portal?###

To import SMRT Cells into SMRT Portal, the above directory structure must be preserved.  The minimum requirement for SMRT Cells to be recognized by SMRT Portal is the ``*.metadata.xml`` file and all ``*.bax.h5`` and ``*.bas.h5`` files. The bax.h5 files contain base call information from the sequencing run, and the bas.h5 file is essentially a pointer to the three bax.h5 files. The ``*.metadata.xml`` contains top level information about the data, including what sequencing enzyme and chemistry were used, sample name, and other metadata. The ``*.mcd.h5`` file is not strictly required. 


###SMRT Pipe Job Directory Hierarchy###

```

jkaralius@mp-f055:/net/usmp-data3-10g/ifs/data/vol53/fas/secondary/opt/smrtanalysis/current/common/jobs/018$ tree -F -L 1 --dirsfirst ./018113
./018113
├── data/
├── log/
├── movie_metadata/
├── reference/
├── results/
├── workflow/
├── filtered_longreads.fasta
├── filtered_longreads.fasta.cutoff
├── index.html
├── input.fofn
├── input.xml
├── job.sh
├── metadata.rdf
├── seeds.m4
├── seeds.m4.fofn
├── settings.xml
├── smrtpipe.stderr
├── smrtpipe.stdout
├── toc.xml
└── vis.jnlp


```

```

jkaralius@mp-f055:/net/usmp-data3-10g/ifs/data/vol53/fas/secondary/opt/smrtanalysis/current/common/jobs/018$ tree -F -L 2 --dirsfirst ./018113
./018113
├── data/
│   ├── 0-mercounts/
│   ├── 0-mertrim/
│   ├── 0-overlaptrim/
│   ├── 0-overlaptrim-overlap/
│   ├── 1-overlapper/
│   ├── 3-overlapcorrection/
│   ├── 4-unitigger/
│   ├── celera-assembler.gkpStore/
│   ├── celera-assembler.ovlStore/
│   ├── celera-assembler.tigStore/
│   ├── filtered_regions/
│   ├── runCA-logs/
│   ├── aligned_reads.bam
│   ├── aligned_reads.bam.bai
│   ├── aligned_reads.cmp.h5
│   ├── aligned_reads.sam
│   ├── alignment_summary.gff
│   ├── ca_finished
│   ├── celera-assembler.gkpStore.err
│   ├── celera-assembler.gkpStore.errorLog
│   ├── celera-assembler.gkpStore.fastqUIDmap
│   ├── celera-assembler.gkpStore.info
│   ├── celera-assembler.ovlStore.err
│   ├── celera-assembler.ovlStore.list
│   ├── chemistry_mapping.xml
│   ├── corrected.fasta
│   ├── corrected.fastq
│   ├── corrected.frg
│   ├── corrections.gff
│   ├── coverage.bed
│   ├── data.items.json
│   ├── data.items.pickle
│   ├── draft_assembly.fasta
│   ├── filtered_regions.fofn
│   ├── filtered_subreads.fasta
│   ├── filtered_subreads.fastq
│   ├── filtered_subread_summary.csv
│   ├── filtered_summary.csv
│   ├── polished_assembly.fasta.gz
│   ├── polished_assembly.fastq.gz
│   ├── runCA.spec
│   ├── slots.pickle
│   ├── unitigs.lst
│   └── unmappedSubreads.fasta
├── log/
│   ├── P_AssembleUnitig/
│   ├── P_AssemblyPolishing/
│   ├── P_Fetch/
│   ├── P_Filter/
│   ├── P_FilterReports/
│   ├── P_Mapping/
│   ├── P_MappingReports/
│   ├── P_PreAssemblerDagcon/
│   ├── P_ReferenceUploader/
│   ├── master.log
│   └── smrtpipe.log
├── movie_metadata/
│   └── m130802_062611_ethan_c100542982550000001823084811241306_s1_p0.metadata.xml
├── reference/
│   ├── sequence/
│   └── reference.info.xml
├── results/
│   ├── adapter_observed_insert_length_distribution.png
│   ├── adapter_observed_insert_length_distribution_thumb.png
│   ├── corrections.html
│   ├── corrections.json
│   ├── coverage_histogram.png
│   ├── coverage_histogram_thumb.png
│   ├── coverage_plot_b9c24724c0f58d73b9ceadef52bdabd1.png
│   ├── coverage_plot_b9c24724c0f58d73b9ceadef52bdabd1_thumb.png
│   ├── filtered_subread_report.png
│   ├── filtered_subread_report_thmb.png
│   ├── filter_reports_adapters.html
│   ├── filter_reports_adapters.json
│   ├── filter_reports_filter_stats.html
│   ├── filter_reports_filter_stats.json
│   ├── filter_reports_filter_subread_stats.html
│   ├── filter_reports_filter_subread_stats.json
│   ├── filter_reports_loading.html
│   ├── filter_reports_loading.json
│   ├── mapped_readlength_histogram.png
│   ├── mapped_readlength_histogram_thumb.png
│   ├── mapped_subread_accuracy_histogram.png
│   ├── mapped_subread_accuracy_histogram_thumb.png
│   ├── mapped_subreadlength_histogram.png
│   ├── mapped_subreadlength_histogram_thumb.png
│   ├── mapping_coverage_report.html
│   ├── mapping_coverage_report.json
│   ├── mapping_stats_report.html
│   ├── mapping_stats_report.json
│   ├── overview.html
│   ├── overview.json
│   ├── polished_coverage_vs_quality.csv
│   ├── polished_coverage_vs_quality.png
│   ├── polished_coverage_vs_quality_thumb.png
│   ├── polished_report.html
│   ├── polished_report.json
│   ├── post_filter_readlength_histogram.png
│   ├── post_filter_readlength_histogram_thumb.png
│   ├── post_filterread_score_histogram.png
│   ├── post_filterread_score_histogram_thumb.png
│   ├── preassembler_report.html
│   ├── preassembler_report.json
│   ├── pre_filter_readlength_histogram.png
│   ├── pre_filter_readlength_histogram_thumb.png
│   ├── pre_filterread_score_histogram.png
│   ├── pre_filterread_score_histogram_thumb.png
│   ├── top_corrections_report.html
│   ├── top_corrections_report.json
│   ├── variants_plot_b9c24724c0f58d73b9ceadef52bdabd1.png
│   ├── variants_plot_b9c24724c0f58d73b9ceadef52bdabd1_thumb.png
│   └── variants_plot_legend.png
├── workflow/
│   ├── P_AssembleUnitig/
│   ├── P_AssemblyPolishing/
│   ├── P_Fetch/
│   ├── P_Filter/
│   ├── P_FilterReports/
│   ├── P_Mapping/
│   ├── P_MappingReports/
│   ├── P_PreAssemblerDagcon/
│   ├── P_ReferenceUploader/
│   ├── Workflow.details.dot
│   ├── Workflow.details.html
│   ├── Workflow.details.svg
│   ├── Workflow.profile.html
│   ├── Workflow.rdf
│   ├── Workflow.summary.dot
│   ├── Workflow.summary.html
│   └── Workflow.summary.svg
├── filtered_longreads.fasta
├── filtered_longreads.fasta.cutoff
├── index.html
├── input.fofn
├── input.xml
├── job.sh
├── metadata.rdf
├── seeds.m4
├── seeds.m4.fofn
├── settings.xml
├── smrtpipe.stderr
├── smrtpipe.stdout
├── toc.xml
└── vis.jnlp

37 directories, 108 files
jkaralius@mp-f055:/net/usmp-data3-10g/ifs/data/vol53/fas/secondary/opt/smrtanalysis/current/common/jobs/018$

```



```
./<JOB_ID>
├── data/
│   ├── filtered_regions/
│   │   ├── m131202_231109_42175_c100604982550000001823112706171427_s1_p0.1.rgn.h5*
│   │   ├── m131202_231109_42175_c100604982550000001823112706171427_s1_p0.2.rgn.h5*
│   │   └── m131202_231109_42175_c100604982550000001823112706171427_s1_p0.3.rgn.h5*
│   ├── aligned_reads.bam*
│   ├── aligned_reads.bam.bai*
│   ├── aligned_reads.cmp.h5*
│   ├── aligned_reads.sam*
│   ├── alignment_summary.gff*
│   ├── chemistry_mapping.xml*
│   ├── consensus.fasta.gz*
│   ├── consensus.fastq.gz*
│   ├── coverage.bed*
│   ├── data.items.json*
│   ├── data.items.pickle*
│   ├── filtered_regions.fofn*
│   ├── filtered_subreads.fasta*
│   ├── filtered_subreads.fastq*
│   ├── filtered_subread_summary.csv*
│   ├── filtered_summary.csv*
│   ├── modifications.csv.gz*
│   ├── modifications.gff.gz*
│   ├── motifs.gff.gz*
│   ├── motif_summary.csv*
│   ├── slots.pickle*
│   ├── temp_kinetics.h5*
│   ├── unmappedSubreads.fasta*
│   ├── variants.bed*
│   ├── variants.gff.gz*
│   └── variants.vcf*
├── log/
│   ├── P_ConsensusReports/
│   │   ├── topVariants.log*
│   │   └── variantsRpt.log*
│   ├── P_Fetch/
│   │   ├── adapterRpt.log*
│   │   ├── getChemistry.log*
│   │   ├── overviewRpt.log*
│   │   └── toFofn.log*
│   ├── P_Filter/
│   │   ├── filter_001of001.log*
│   │   ├── filter.plsFofn.Scatter.log*
│   │   ├── filter.rgnFofn.Gather.log*
│   │   ├── filter.summary.Gather.log*
│   │   ├── subreads_001of001.log*
│   │   ├── subreads.subreadFastq.Gather.log*
│   │   ├── subreads.subreads.Gather.log*
│   │   └── subreadSummary.log*
│   ├── P_FilterReports/
│   │   ├── loadingRpt.log*
│   │   ├── statsRpt.log*
│   │   └── subreadRpt.log*
│   ├── P_GenomicConsensus/
│   │   ├── callVariantsWithConsensus.log*
│   │   ├── enrichAlnSummary.log*
│   │   ├── makeBed.log*
│   │   ├── makeVcf.log*
│   │   └── zipVariants.log*
│   ├── P_Mapping/
│   │   ├── align_001of001.log*
│   │   ├── align.cmpH5.Gather.log*
│   │   ├── covGFF.log*
│   │   ├── gff2Bed.log*
│   │   ├── loadChemistry.log*
│   │   ├── repack.log*
│   │   ├── samBam.log*
│   │   ├── sort.log*
│   │   └── unmapped.log*
│   ├── P_MappingReports/
│   │   ├── covRpt.log*
│   │   └── statsRpt.log*
│   ├── P_ModificationDetection/
│   │   ├── addModificationsToAlignmentSummary.log*
│   │   ├── computeModifications.log*
│   │   ├── copyIpdSummary.log*
│   │   └── modificationReport.log*
│   ├── P_MotifFinder/
│   │   ├── findMotifs.log*
│   │   ├── makeMotifGff.log*
│   │   └── makeMotifPlot.log*
│   ├── master.log*
│   └── smrtpipe.log*
├── movie_metadata/
│   └── m131202_231109_42175_c100604982550000001823112706171427_s1_p0.metadata.xml*
├── results/
│   ├── accuracyHistogram.png*
│   ├── accuracyHistogram_thmb.png*
│   ├── adapter_observed_insert_length_distribution.png*
│   ├── adapter_observed_insert_length_distribution_thumb.png*
│   ├── coverageHistogram.png*
│   ├── coverageHistogram_thmb.png*
│   ├── coverage.html*
│   ├── coveragePlot_1b214c13119cdafaf674d1bf15f75048.png*
│   ├── coveragePlot_1b214c13119cdafaf674d1bf15f75048_thmb.png*
│   ├── coverage.xml*
│   ├── filtered_subread_report.png*
│   ├── filtered_subread_report_thmb.png*
│   ├── filter_reports_adapters.html*
│   ├── filter_reports_adapters.json*
│   ├── filter_reports_filter_stats.html*
│   ├── filter_reports_filter_stats.json*
│   ├── filter_reports_filter_subread_stats.html*
│   ├── filter_reports_filter_subread_stats.json*
│   ├── filter_reports_loading.html*
│   ├── filter_reports_loading.json*
│   ├── kineticDetections.png*
│   ├── kineticHistogram.png*
│   ├── kineticsReport.html*
│   ├── kineticsReport.xml*
│   ├── mappedRLHistogram.png*
│   ├── mappedRLHistogram_thmb.png*
│   ├── mappedSubreadRLHistogram.png*
│   ├── mappedSubreadRLHistogram_thmb.png*
│   ├── motifHistogram.png*
│   ├── motif_summary.html*
│   ├── motif_summary.xml*
│   ├── overview.html*
│   ├── overview.json*
│   ├── post_filter_readlength_histogram.png*
│   ├── post_filter_readlength_histogram_thumb.png*
│   ├── post_filterread_score_histogram.png*
│   ├── pre_filter_readlength_histogram.png*
│   ├── pre_filter_readlength_histogram_thumb.png*
│   ├── pre_filterread_score_histogram.png*
│   ├── quality.html*
│   ├── quality.xml*
│   ├── topVariants.html*
│   ├── topVariants.xml*
│   ├── variants.html*
│   ├── variants_legend.png*
│   ├── variantsPlot_1b214c13119cdafaf674d1bf15f75048.png*
│   ├── variantsPlot_1b214c13119cdafaf674d1bf15f75048_thmb.png*
│   └── variants.xml*
├── workflow/
│   ├── P_ConsensusReports/
│   │   ├── topVariants.sh*
│   │   └── variantsRpt.sh*
│   ├── P_Fetch/
│   │   ├── adapterRpt.sh*
│   │   ├── getChemistry.sh*
│   │   ├── overviewRpt.sh*
│   │   └── toFofn.sh*
│   ├── P_Filter/
│   │   ├── filter_001of001.sh*
│   │   ├── filter.plsFofn.Scatter.sh*
│   │   ├── filter.rgnFofn.Gather.sh*
│   │   ├── filter.summary.Gather.sh*
│   │   ├── subreads_001of001.sh*
│   │   ├── subreads.subreadFastq.Gather.sh*
│   │   ├── subreads.subreads.Gather.sh*
│   │   └── subreadSummary.sh*
│   ├── P_FilterReports/
│   │   ├── loadingRpt.sh*
│   │   ├── statsRpt.sh*
│   │   └── subreadRpt.sh*
│   ├── P_GenomicConsensus/
│   │   ├── callVariantsWithConsensus.sh*
│   │   ├── enrichAlnSummary.sh*
│   │   ├── makeBed.sh*
│   │   ├── makeVcf.sh*
│   │   └── zipVariants.sh*
│   ├── P_Mapping/
│   │   ├── align_001of001.sh*
│   │   ├── align.cmpH5.Gather.sh*
│   │   ├── covGFF.sh*
│   │   ├── gff2Bed.sh*
│   │   ├── loadChemistry.sh*
│   │   ├── repack.sh*
│   │   ├── samBam.sh*
│   │   ├── sort.sh*
│   │   └── unmapped.sh*
│   ├── P_MappingReports/
│   │   ├── covRpt.sh*
│   │   └── statsRpt.sh*
│   ├── P_ModificationDetection/
│   │   ├── addModificationsToAlignmentSummary.sh*
│   │   ├── computeModifications.sh*
│   │   ├── copyIpdSummary.sh*
│   │   └── modificationReport.sh*
│   ├── P_MotifFinder/
│   │   ├── findMotifs.sh*
│   │   ├── makeMotifGff.sh*
│   │   └── makeMotifPlot.sh*
│   ├── PostWorkflow.details.dot*
│   ├── PostWorkflow.details.html*
│   ├── PostWorkflow.details.svg*
│   ├── PostWorkflow.profile.html*
│   ├── PostWorkflow.rdf*
│   ├── PostWorkflow.summary.dot*
│   ├── PostWorkflow.summary.html*
│   ├── PostWorkflow.summary.svg*
│   ├── Workflow.details.dot*
│   ├── Workflow.details.html*
│   ├── Workflow.details.svg*
│   ├── Workflow.profile.html*
│   ├── Workflow.rdf*
│   ├── Workflow.summary.dot*
│   ├── Workflow.summary.html*
│   └── Workflow.summary.svg*
├── index.html*
├── input.fofn*
├── input.xml*
├── job.sh*
├── metadata.rdf*
├── settings.xml*
├── toc.xml*
└── vis.jnlp*

```

For more information on File Format Specifications,  visit [PacBio DevNet] (http://www.pacbiodevnet.com).
