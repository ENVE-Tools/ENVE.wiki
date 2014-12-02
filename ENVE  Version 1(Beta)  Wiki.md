## Introduction
ENVE is a tool which first models inherent noise in WES data using non-tumor diploid samples, and utilizes the learned model parameters to estimate sCNAs in tumors in an unbiased way. 

##
In this guide we provide easy to follow instructions for installing the ENVE module and running the results from prENVE. which usually takes the Bam files and do pair wise comparison to find the log ratios in the form of *.out.called files. 
<br><br>

 The pipeline is explained in the following block diagram 

![](https://github.com/sxs1528/ENVE-1.0-Beta/blob/master/support_files/ENVE%20PIPELINE.png)


The key features of ENVE include <br>
      * Empirical quantification inherent noise in WES data using random normal-normal combinations of diploid samples.<br>
      * Use of three independent measures to differentiate between segmental LogRatio variations associated with inherent noise versus germline CNVs within these normal-normal comparisons.<br>
      * Modeling extreme deviations of chromosome-specific LogRatios associated with inherent noise within the diploid normal-normal comparisons by using a generalized extreme value distribution.<br>
      * By use of these learned model parameters, to evaluate somatic copy-number alterations in tumor samples.
<br><br>
This page describes the steps required to setup the ENVE module on the local machine. The script had been written for the UNIX environment. For further documentation or technical support while installing or using the package, kindly mail to sxs1528@case.edu
<br>
## Table of Contents
* [System Requirements](https://github.com/sxs1528/ENVE-1.0-Beta/wiki/System-Requirements)
* [Installation And Running Tool](https://github.com/sxs1528/ENVE-1.0-Beta/wiki/Installation-And-Running-Tool)
* [Contact Us](https://github.com/sxs1528/ENVE-1.0-Beta/wiki/Contact-Us)
* [Authors](https://github.com/sxs1528/ENVE-1.0-Beta/wiki/Authors-&-Developers)