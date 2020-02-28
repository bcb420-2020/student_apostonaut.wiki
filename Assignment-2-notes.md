FEB 16 2020

For the first assignment, I made HGNC symbols the rownames for the final data frame, since this was as instructed. However, I had to remove rows for which the ENSG symbol did not return an HGNC symbol, since duplicate rownames (i.e. "" the empty string) are not allowed. For this reason, in A2 , I've decided to use ENSG IDs as rownames instead to preserve all rows.  
-Added table of contents for various sections. Decided to set `echo=FALSE` for code present in  assignment 1. No need to display it again.

FEB 27 2020
-removal of old docker images on my machine since they were taking up lots of space  
`$docker rm <image name>`

What I've done so far:\
**TMM normalization**:\
- I had to set `final.df[final.df== -Inf] <- 0`\
- The -Inf values were causing problems downstream with inputs to some of the plots, so they needed to be set to 0\
-I also modified my final.df from a1 to retain genes which did not have an hgnc_symbol\

**Fitting**: using lmFit and eBayes from Limma package\

**MA plot**: I did not use the plotMA function from limma for this. At Ruth's suggestion, I simply used the default plot() function, plotting AveExpr (average expression) versus logFC (log fold change) values from the limma fitting model.\
-This proved to be needed, since the plotMA function was giving strange errors and I could not find an intuitive documentation/example for the exact objects/function parameters needed for this function (no similar MWE could be found online).\
-I coloured the points based on my 0.05 p-value threshold, and included 4 genes which my paper looked at (they had roles in inflammation in diabetes, and were reported as having reduced expression in diabetic endothelial cells exposed to SAHA.\
-I found the same reduced expression in my analysis, and labelled them as such in the MA plot.\




