GSEA ( Gene Set Enrichment Analysis) is a computational tool which, according to the GSEA website, "...determines whether an a priori defined set of genes shows statistically significant, concordant differences between two biological states (e.g. phenotypes)."[1]
 GSEA uses the MSigDB (Molecular Signatures Database), "a collection of annotated gene sets for use with GSEA software."[2]

MSigDB is a sort of meta-database, since it includes gene sets from KEGG, GO, Reactome, as well as others such as miRNA targets, canonical pathways, oncogenic and immunologic signatures, among others.

This database seems useful for when we have a set of genes we are working with, and want to see the (many) ways that this set are related to one another. 

**When was it published? Was it published?**
The following is the full citation for the paper from the first release:  
Aravind Subramanian, Pablo Tamayo, Vamsi K. Mootha, Sayan Mukherjee, Benjamin L. Ebert, Michael A. Gillette, Amanda Paulovich, Scott L. Pomeroy, Todd R. Golub, Eric S. Lander, Jill P. Mesirov. **Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles**. Proceedings of the National Academy of Sciences Oct 2005, 102 (43) 15545-15550; DOI: 10.1073/pnas.0506580102  

**How is it released? What identifiers does it use?**  
It is released as an online database called MSigDB, with corresponding desktop software GSEA. It uses two different identifiers: "standard" (e.g. GO_NOTCH_SIGNALING_PATHWAY), and "systematic" (e.g. M13643). It seems like the "standard name" could change, but the "systematic name" is a stable identifier that will never change. [3]

**What sort of information does it offer us?**    
Given a list of input genes of our choice, we can see which "gene sets" on MSigDB best overlap with this input list. We will get a list of top "gene set" hits, as well as a "Gene/geneset overlap matrix", which shows us a clickable matrix of exactly which of our query genes are in which gene sets.  

For example, try the following set: DARS DDX18 DDX47 DHX15 EED EIF3D ELAC2 EXOSC8 FBL HDAC1 HNRNPA3  
Go to the following page and check all boxes under the "Compute Overlaps" section: https://www.gsea-msigdb.org/gsea/msigdb/annotate.jsp  
Now click the "compute overlaps" button at the bottom. Pretty cool!!


For example 
**References**  
[1] https://www.gsea-msigdb.org/gsea/index.jsp  
[2] https://www.gsea-msigdb.org/gsea/msigdb  
[3]https://software.broadinstitute.org/cancer/software/gsea/wiki/index.php/Gene_Set_Pages  