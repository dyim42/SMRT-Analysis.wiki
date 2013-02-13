Following are the secondary analysis protocols included in SMRT Analysis v1.4.0, with the SMRT Pipe module(s) called by each protocol. Many of these modules are described later in this document.

```
RS_AHA_Scaffolding
```
* P_Filter
* HybridAssembly

```
RS_ALLORA_Assembly
```
* AlloraSFilter
* Assembly

```
RS_ALLORA_Assembly_EC
```
* AlloraSFIlter
* Assembly

```
RS_CeleraAssembler
```
* P_PacBioToCA
* P_CeleraAssembler

```
RS_Filter_Only
```
* P_Filter

```
RS_Minor_and_Compound_Variants
```
* P_Filter
* BLASR_Minor_and_Compound_Variants
* P_CorrelatedVariants

```
RS_Modification_Detection
```
* P_Filter
* P_Mapping
* P_GenomicConsensus
* P_Modification Detection

```
RS_Modification_and_Motif_Analysis
```
* P_Filter
* P_Mapping
* P_GenomicConsensus
* P_MotifFinder