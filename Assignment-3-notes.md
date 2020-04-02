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
adding the `quote = "\"" ` excapes the quote and prevents this error

Command to get all genes in leading edge:<br>
`$ cat "NEGATIVE REGULATION OF CANONICAL WNT SIGNALING PATHWAY%GOBP%GO:0090090.xls" | awk '$NF=="Yes"' | awk '{print $2}' | sort | uniq` <br>

Genes in leading dge of above term:<br>
-ANKRD6 APOE AXIN2 BMP2 DACT3 DKK1 DKK2 DRAXIN GLI1 IGFBP2 KREMEN1 KREMEN2 LRP4 MAPK8IP1 MAPK8IP2 MLLT3 NOTUM PTPRU SFRP1 SLC9A3R1 TMEM170B<br>
Genes in canonical Wnt pathway, which are present in gene sets in Cytoscape:<br>
-APC AXIN1 AXIN2 CTNNB1 CTNND1 CTNND2 DVL1 DVL2 DVL3 FZD6 FZD7 FZD9 GSK3A GSK3B LRP4 LRP6 TCF7L2 WNT11 WNT3A WNT5A<br>

MARCH 28 2020<br>
SAHA Drugbank entry:<br>
Vorinostat%DrugBank%DB02546	Vorinostat	HDAC6	HDAC2	HDAC1	HDAC3	HDAC8<br>

In GSEA results, we have "na_pos" and "na_neg" files. "na_pos" refers to gene sets which are upregulated in SAHA-treated dHAECs. I will looke at top 15 results for each file and give a summary of top results<br>

"na_pos"<br>
 COGNITION%GOBP%GO:0050890<br>
 LEARNING OR MEMORY%GOBP%GO:0007611<br>
 REGULATION OF PLASMA LIPOPROTEIN PARTICLE LEVELS%GOBP%GO:0097006<br>
 MODULATION OF CHEMICAL SYNAPTIC TRANSMISSION%GOBP%GO:0050804<br>
 REGULATION OF TRANS-SYNAPTIC SIGNALING%GOBP%GO:0099177<br>
 BEHAVIOR%GOBP%GO:0007610<br>
 NERVOUS SYSTEM PROCESS%GOBP%GO:0050877<br>
PROTEIN LOCALIZATION TO CILIUM%GOBP%GO:0061512<br>
 PLASMA LIPOPROTEIN PARTICLE ORGANIZATION%GOBP%GO:0071827<br>
 LEARNING%GOBP%GO:0007612<br>
ODONTOGENESIS OF DENTIN-CONTAINING TOOTH%GOBP%GO:0042475<br>
 POTASSIUM CHANNELS%REACTOME DATABASE ID RELEASE 71%1296071<br>
 MONOVALENT INORGANIC CATION TRANSPORT%GOBP%GO:0015672<br>
 REGULATION OF SYNAPTIC PLASTICITY%GOBP%GO:0048167<br>
 PROTEIN-LIPID COMPLEX SUBUNIT ORGANIZATION%GOBP%GO:0071825<br>

-main themes in top 15: "cognition/learning/memory", "Synaptic signalling", "ion transport/channels", "lipid/lipoprotein"<br>

"na_neg"<br>
 HALLMARK_E2F_TARGETS%MSIGDB_C2%HALLMARK_E2F_TARGETS<br>
 DNA REPLICATION%GOBP%GO:0006260<br>
 HALLMARK_G2M_CHECKPOINT%MSIGDB_C2%HALLMARK_G2M_CHECKPOINT<br>
 ATR SIGNALING PATHWAY%PATHWAY INTERACTION DATABASE NCI-NATURE CURATED DATA%ATR SIGNALING PATHWAY<br>
 ACTIVATION OF ATR IN RESPONSE TO REPLICATION STRESS%REACTOME DATABASE ID RELEASE 71%176187<br>
 DNA-DEPENDENT DNA REPLICATION%GOBP%GO:0006261<br>
 HDR THROUGH HOMOLOGOUS RECOMBINATION (HRR)%REACTOME DATABASE ID RELEASE 71%5685942<br>
 PID_ATR_PATHWAY%MSIGDB_C2%PID_ATR_PATHWAY<br>
 DNA REPLICATION%WIKIPATHWAYS_20200110%WP466%HOMO SAPIENS<br>
 RESOLUTION OF SISTER CHROMATID COHESION%REACTOME%R-HSA-2500257.1<br>
 DNA STRAND ELONGATION%REACTOME DATABASE ID RELEASE 71%69190<br>
 HOMOLOGOUS DNA PAIRING AND STRAND EXCHANGE%REACTOME%R-HSA-5693579.1<br>
 PRESYNAPTIC PHASE OF HOMOLOGOUS DNA PAIRING AND STRAND EXCHANGE%REACTOME%R-HSA-5693616.1<br>
CELL CYCLE DNA REPLICATION%GOBP%GO:0044786<br>
 NUCLEAR DNA REPLICATION%GOBP%GO:0033260<br>

-main themes: "E2F", "DNA replicatoin", "ATR signaling/replication stress", "cell cycle checkpoints"<br>