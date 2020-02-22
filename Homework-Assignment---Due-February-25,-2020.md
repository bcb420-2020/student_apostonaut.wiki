Data sources : Reactome, Go biologoical process, and Wiki pathways  
Multiple hypothesis testing - Benjamini hochberg  

Answer the questions below:  

* What is the top term returned in each data source?  
1) Go biologoical process: GO:0006955 (immune response)
2) Reactome: REAC:R-HSA-168256 (Immune System)
3) Wiki pathways: WP:WP3945 (TYROBP Causal Network)

* How many genes are in each of the above genesets returned?  
1) T = 2286
2) T = 2146
3) T = 61
* How many genes from our query are found in the above genesets?  
1) T∩Q = 280
2) T∩Q = 217
3) T∩Q = 27

Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?  
ANS: Yes it does:

1) Go biologoical process: GO:0034341 (response to interferon-gamma)  
T = 196  
T∩Q = 48  
2) Reactome: REAC:R-HSA-198933  (Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell)
T = 181  
T∩Q = 47  
3) Wiki pathways: Wiki pathways: WP:WP3945 (TYROBP Causal Network)
T = 61  
T∩Q = 27  

* Which of the 4 ovarian cancer expression subtypes do you think this list represents?  
* Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?  
Don't forget to update your journal with your results.  