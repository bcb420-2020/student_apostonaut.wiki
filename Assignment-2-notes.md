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
-I previously tried Bonferronni correction correction, but this proved to be too stringent. As 1/4 genes `c("VCAN", "CD58", "CD200",  "SIGIRR")` investigated by paper had a large p-value (0.02), this removed this gene from analysis, and I wanted to show in MA plot the results of paper from which data was taken\ 

**MA plot**: I did not use the plotMA function from limma for this. At Ruth's suggestion, I simply used the default plot() function, plotting AveExpr (average expression) versus logFC (log fold change) values from the limma fitting model.\
-This proved to be needed, since the plotMA function was giving strange errors and I could not find an intuitive documentation/example for the exact objects/function parameters needed for this function (no similar MWE could be found online).\
-I coloured the points based on my 0.05 p-value threshold, and included 4 genes which my paper looked at (they had roles in inflammation in diabetes, and were reported as having reduced expression in diabetic endothelial cells exposed to SAHA.\
-I found the same reduced expression in my analysis, and labelled them as such in the MA plot.\

**Heatmap**:\
-DMSO and SAHA treatments cluster separately. There is very strong separation of these two conditions\


**Pathway analysis**:\
-used `gprofiler2` R package, which has the most up to date data which corresponds to the current web interface of the gprofiler website.\
- I chose gprofiler since we gained familiarity with it in class, and also since it has an R interface which allows ease of integration into the R notebook. Using the web interface to explore the data proved tedious and time consuming, and was abandoned.\
-
-Wnt signalling pathway found to be a term that comes up in the GO:BP (biological pathways) category from gprofiler. \
- Found only in **upregulated** hits. Term "negative regulation of wnt signalling pathway" comes up twice, suggesting the hits for Wnt pathway-related genes that are being upregulated are actually inhibiting wnt pathway/function. SAHA is known to repress Wnt target genes in colorectal carcinoma cells (https://www.spandidos-publications.com/ijo/45/4/1715), so upregulation of genes which repress Wnt pathway makes sense.\
-in the above referenced paper, CCDN1, MYC, VEGF, MMP7, survivin and TCF7L2  genes are said to be downregulated in colorectal cancer cells when treated with SAHA. However, these genes do not seem to have substantial DE in the primary vascular endothelial cells treated with SAHA in the data's paper. It appears that other genes may be responsible for the Wnt pathway coming up in gprofiler upregulated hits. \

**TODO**:\
-Need to investigate TF over-representation in significant hits. Is there a greater representation of TFs? This might fit in wit hthe story relating to wnt-pathway\
-Investigate which genes might be responsible for Wnt gprofiler hits. It is likely the genes are different from the genes shown to be downregulated in colorectal carcinoma cells\

FEB 29 2020
-Added 2 genes to the "MA plot", which correspond to inflammatory genes overexpressed in dHAECs which are downregulated upon SAHA treatment\
-completed a substantial portion of the interpretation section. Conclusively showed that I was able to replicate the results from the original paper. ALso showed literature support for top up and down-regulated genes



