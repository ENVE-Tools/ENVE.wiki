* Download the ENVE-1.0 repository

## prENVE
* In the subdirectory scripts one need to edit two files 
      * prENVE_config.txt :  This text file have pointers to the required external software and environment packages. 
      * preENVE_PROJ_Config : This text file have pointers for input folders. and sample sheet. 

* To Run the prENVE Module 

$ cd _directory/to/prENVE_ <br>
$ R CMD BATCH prENVE.R

## ENVE
* In subdirectory scripts one need to edit two files
     * ENVE_CONF.txt : this file contains a field which points to the intersectBed tool present in the bedtools/bin/intersectBed, and needed to be updated.
     * ENVE_RUN_CONF.TXT : This file consist of information required for running the batch. Paths to the Normal Normal Paired data (*.GC_CORR_ADJ_LOGRATIO) files needed to be provided, The text file also asks user if one is running Whole exome data and If wants to run both Normal-Normal ENVE module and Tumor-Normal module together.  




* To Run the ENVE Module 

$ cd _directory/to/ENVE_ <br>
$ R CMD BATCH ENVE.R

The results file be stored in analysis folder with the analysis name with timestamp. all the required and intermediate files can be found in temp folder.