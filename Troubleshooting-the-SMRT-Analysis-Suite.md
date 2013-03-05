# Troubleshooting

This page provides general strategies for troubleshooting common SMRT<sup>&reg;</sup> Analysis issues and offers solutions to previously encountered problems.


## SMRT Analysis Installs and Upgrades

* SMRT Analysis Install
   * [[Issue: The configure smrtanalysis.sh script fails]]
   * [[Issue: Cannot create a mysql database ]]
   * [[Issue: Installation assumes local MySQL instance ]]
   * [[Issue: Environment variables are not set correctly ]]
   * [[Issue: Cannot create softlinks to services ]]
   * [[Issue: qsub command not found ]]
* SMRT Analysis Upgrade
   * [[Issue:  User does not have the correct permissions to upgrade ]]
* SMRT Analysis [Log Files](https://github.com/PacificBiosciences/SMRT-Analysis/wiki/Log-File-Locations)

## SMRT Portal

* Administration
  * [[ Issue: Cannot see the SMRT Portal page ]]
  * [[ Issue: You can start SMRT Portal, but cannot log in ]]
* Creating/Running Jobs
   * [[ Issue: SMRT Portal Job fails immediately ]]
   * [[ smrtpipe.log Error: java.lang.OutOfMemoryError: Java heap space]]
   * [[Issue: SMRT Portal has dificulty connecting to the smrtportal mysql database ]]
   * [[Issue: SMRT Portal freezes]]
   * [[Issue:  SMRT Portal job status does not update]]
* Distributed Computing
   * [[ Issue: The job is very slow ]]
   * [[ Issue: SMRT Portal jobs are being submitted as root ]] - mj
   * [[ Issue: A job fails at exactly 12 hour ]] - mj
   * [[ Issue: SMRT Portal Job stays at "submitted" forever ]] - mj
   * [[ Issue: When using the sync option in SGE, you may see errors]]
   * [[ Issue: The head node is very slow when more than 20 jobs are running ]]
   * [[ Issue: Head node may run out of resources ]]
* Import and Manage Data
   * [[ Issue: Cannot import new SMRT cells ]]
   * [[ Issue: Reference upgrades fail]]
   * [[ Issue: Automatic secondary analysis processing does not work]]

## SMRT View
  * [[ Issue: SMRT View does not launch ]]
  * [[ Issue: SMRT View is slow ]]
  * [[ Issue: SMRT View is downloaded from the server every time you access it ]]
  * [[ Issue: SMRT View does not show reads in the details panel]]

## Celera Assembler
  * [[ Issue: Stopping Celera Assembler jobs ]]
  * [[ Issue: Job fails if a soft link resolves to 2 different paths ]]
  * [[ Issue: Timing problem with jobs ]]
  * [[ Issue: Celera Assembler deadlocks in distributed mode ]]
  * [[ Issue: Customizing a spec file using a setting not exposed in the UI ]]
  * [[ Issue: Default parameters are set conservatively ]]