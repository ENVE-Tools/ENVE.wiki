## Important Files 

### preENVE
1. combined_Script : It is the set of bash commands needed to get the GC corrected log ratio for a particular pair of samples, this script includes command to create mpileup using samtools and copynumber information using VarScan.

If not using preENVE module to create GC corrected log ratio, one need to provide a file which includes chromosome Information with start position and end with the log ratio for the pairs.

================================================================

###ENVE
  1. Tiff Files
     * location : analysis/temp/NorNor/LogRatio_CNA/NormalNormal/Tiff_output
     * these files shows the Absolute LogRatio Thresholds for each chromosome and the segments which are above the threshold. 
  2. EVD_cutoff 
      * location : analysis/temp/NorNor/LogRatio_CNA/NormalNormal/EVD_cutoff/
      *  this file includes the Absolute LogRatio Thresholds for each chromosome

  3. Results.txt
      * location : analysis/Results/
      * This file contains the final ENVE p values of all the segments after removing the noise by the use of Normal Diploid comparisons.


 
