A3 notes will be uploaded via git concurrent with A3 progress. The final formatting will take place at the end. Proof of ongoing engagement can be verified by the commit history here: [A3 notes](https://github.com/bcb420-2020/student_apostonaut/blob/master/assignment3/notes.txt)

`$ docker run -v /Users/andreeduquette/BCB420/student_apostonaut/assignment3:/home/username -e USER=username -e PASSWORD=password -p 8787:8787 geometadb_edger_rnotebooks_heatmap_gprofiler_kable:latest`  

MARCH 24 2020 <br>
* used GeneMANIA to look at the gene sets relating to "Wnt pathway/negative regulation of Wnt pathway", but the image looked way too difficult to read. 

![Image of GeneMANIA results](https://github.com/bcb420-2020/student_apostonaut/blob/master/assignment3/GeneMANIA-neg-regulation-wnt-pathway-2020-03-24.png)

* need to find a better way to view significant genes relating to Wnt pthway .
* perhaps there is a way to look at only a subset of genes, i.e. maybe the "leading edge" of genes for the GO term?

; GO term GO:0090090 leading edge
* selected only those on leading edge of "negative regulation of canonical Wnt signaling pathway"
![GO:0090090 leading edge](https://github.com/bcb420-2020/student_apostonaut/blob/master/assignment3/neg.regulation.wnt.signalling.leading.edge.GO:0090090.png)