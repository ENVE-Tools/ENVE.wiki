## Introduction 

This page describes the various system and software required to run the ENVE 1.0

## Platforms and System Requirements

The module performance was tested on two platforms 
  * 2.8 GHz Intel Core i7 processor with 8 GB of RAM iMac machine
  * 32-core  2.10 GHz Intel(R) Xeon(R) CPU E5-2450 with 64 GB linux machine

The performance of the script depends on the available memory and number of cores used. on iMac machine 30 samples( 435 Normal Normal pairs) were processed in around 10 hrs. The performance on the multiple core high RAM machine it was less than couple of hours. 

Hard Disk Space : The module needs around 30 MB of Hard Disk space

## Software Architecture

The script was developed on the R platform with version 3.1, and it is assumed that the user also use the same for running the script. 

## Software Requirements

 * [**R**](http://www.r-project.org/) : Free software environment for statistical computing and graphics. It compiles and runs on a wide variety of UNIX platforms.
<br> preferred Version : >= 3.1 

### preENVE

If one is using preENVE tool to get GC corrected log ratio. One needs to have two external software packages 

1. [**VarScan**](http://varscan.sourceforge.net/) : (Version 2.3.6 or Up) 
2. [**SAMtools**](http://samtools.sourceforge.net/)
<br><br>

The individual download and Installation guide is available on their websites. 

### ENVE

        
 * [**Bedtools**](http://bedtools.readthedocs.org/en/latest/) : It is a set of tools which can be used for intersect, merge, count, complement, and shuffle genomic intervals from multiple files in widely-used genomic file formats such as BAM, BED, GFF/GTF, VCF.
        <br> preferred Version : >= V.2.21.0

    The following commands will install bedtools in a local directory on an UNIX or OS X machine. Note that the “<version>” refers to the latest posted version number on 

    * $ curl http://bedtools.googlecode.com/files/BEDTools.<version>.tar.gz > BEDTools.tar.gz
    * $ tar -zxvf BEDTools.tar.gz
    * $ cd BEDTools-<version>
    * $ make

For more information : http://bedtools.readthedocs.org/en/latest/content/installation.html


 