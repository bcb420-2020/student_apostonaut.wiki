
Expression used to search GEO's web interface:  
(inhibit OR reduce OR stimulat* or treat*) AND cancer AND brain AND 20:50[Number of Samples] AND expression profiling by high throughput sequencing[DataSet Type] AND human[organism]  

-use edgeR(recommended by Ruth) to filter out genes with low counts  

DOCKER  
-in order to make installing packages easier and to use the exact version of R which will be used by the course instructor to compile my code, I've decided to use Docker from now on for the assignments  

For example, I've installed GEOmetadb, so I will use the following command to make a new image:  

`$ docker commit -m "GEOmetadb" 4a6a528b35da GEOmetadb` 

The above command is in the following format:  

`$ docker commit -m "message pertaining to packages installed" <CONTAINER ID> <NEW IMAGE NAME>`   

To run the docker container(geometadb package installed), use the following command:  
`$ docker run -v /Users/andreeduquette/BCB420/student_apostonaut/assignment1:/home/username -e USER=username -e PASSWORD=password -p 8787:8787 geometadb_edger_rnotebooks:latest`  

I've installed edgeR so will create a new container image:  

`$ docker commit -m "geometadb_edger" 2ae7c66df985  geometadb_edger`  

