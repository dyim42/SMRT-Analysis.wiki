Following is an overview of some of the common modules included in SMRT Pipe and their parameters. Not all modules or parameters are listed here. 

Developers interested in even finer control should look inside the ``validateSettings`` method for each python analysis module. By convention, **all** of the settings known to the analysis module are referenced in this method.

## Global Parameters ##

Global parameters are potentially used in multiple modules. In the SMRT Pipe internals, they are accessed in the “global” namespace.  Following are some common global parameters:

```
reference
```
* Specifies the name of a reference repository entry or FASTA file for mapping reads. **Required** for resequencing workflows.
* Default value: ``None``

```
control
```
* Specifies the name of a reference repository entry or FASTA file for mapping spike-in control reads. **Optional**
* Default value: ``None``

```
use_subreads
```
* Specifies whether to divide reads into subreads using the adapter region boundaries found by the primary analysis software. **Optional**
* Default value: ``True``

```
num_stats_regions
```
* Specifies how many regions to use when reporting region statistics such as depth of coverage and variant density. **Optional**
* Default value: ``500``

## Modules ##
* [[ P_Fetch Module ]]
* [[ P_Filter Module ]]
* [[ P_PreAssembler Module ]]
* [[ P_Mapping (BLASR) Module ]]
* [[ P_GenomicConsensus (Quiver) Module ]]
* [[ P_AnalysisHook Module ]]
* [[ Assembly (Allora Assembly) Module ]]
* [[ HybridAssembly (AHA Scaffolding) Module ]]
* [[ P_GATKVC (GATK Unified Genotyper) Module ]]
* [[ P_Modification Detection Module ]]
* [[ RS_CeleraAssembler Workflow ]]
* [[ P_CorrelatedVariants (Minor and Compound Variants) Module ]]
* [[ P_MotifFinder (Motif Analysis) Module ]]
* [[ P_GMAP Module ]]
* [[ P_Barcode Module ]]