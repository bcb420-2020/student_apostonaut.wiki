A3 notes will be uploaded via git concurrent with A3 progress. The final formatting will take place at the end. Proof of ongoing engagement can be verified by the commit history here: [A3 notes](https://github.com/bcb420-2020/student_apostonaut/blob/master/assignment3/notes.txt)

MARCH 22 2020<br>

-ran GSEA on ranked gene list, with p-value 0.05. Used file from bader lab website that was recommended in class:
http://download.baderlab.org/EM_Genesets/February_01_2020/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_February_01_2020_symbol.gmt<br>
-saw interesting top hit for upregulated genes: "	NEGATIVE REGULATION OF CANONICAL WNT SIGNALING PATHWAY%GOBP%GO:0090090"<br>
-in A2, this gene set came up as significant, but was not at the very top. It is interesting now that "non-significant" genes (i.e. genes with less upregulated expression ) are factoring in and we are seeing this gene set as being the most significant.<br>
-this gene set is a good candidate for investigation into a pathway in more detail<br>

`$ docker run -v /Users/andreeduquette/BCB420/student_apostonaut/assignment3:/home/username -e USER=username -e PASSWORD=password -p 8787:8787 geometadb_edger_rnotebooks_heatmap_gprofiler_kable:latest`  

MARCH 24 2020 <br>
* used GeneMANIA to look at the gene sets relating to "Wnt pathway/negative regulation of Wnt pathway", but the image looked way too difficult to read. 

![Image of GeneMANIA results](https://github.com/bcb420-2020/student_apostonaut/blob/master/assignment3/GeneMANIA-neg-regulation-wnt-pathway-2020-03-24.png)

* need to find a better way to view significant genes relating to Wnt pthway .
* perhaps there is a way to look at only a subset of genes, i.e. maybe the "leading edge" of genes for the GO term?

; GO term GO:0090090 leading edge
* selected only those on leading edge of "negative regulation of canonical Wnt signaling pathway"
![GO:0090090 leading edge](https://github.com/bcb420-2020/student_apostonaut/blob/master/assignment3/neg.regulation.wnt.signalling.leading.edge.GO:0090090.png)

- for GSEA, used following parameters: -nperm 1000 -set_max 200 -set_min 15 -rnk $rnk -collapse false<br>
-I have downloaded the Enrichment Map app for Cytoscape and generated an enrichment map using the GSEA results.  <br>
-haven't yet figured out how to run GSEA from within the R notebook. I also encountered a problem when trying to read the .xls na_pos/na_neg files. The quote character " ' " was causing issues with reading files and delimiters. I found a solution: <br>
`> read.table(file=pos.file, header = F, stringsAsFactors = F, sep="\t", quote = "\"")`<br>
adding the quote = "\"" excapes the quote and prevents this error