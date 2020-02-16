Expression used to search GEO's web interface:  
(inhibit OR reduce OR stimulat* or treat*) AND cancer AND brain AND 20:50[Number of Samples] AND expression profiling by high throughput sequencing[DataSet Type] AND human[organism]  

-use edgeR(recommended by Ruth) to filter out genes with low counts  

DOCKER  
-in order to make installing packages easier and to use the exact version of R which will be used by the course instructor to compile my code, I've decided to use Docker from now on for the assignments  

For example, I've installed GEOmetadb, so I will use the following command to make a new image:  

$ docker commit -m "GEOmetadb" 4a6a528b35da GEOmetadb  

The above command is in the following format:  

$ docker commit -m "message pertaining to packages installed" <CONTAINER ID> <NEW IMAGE NAME>  
