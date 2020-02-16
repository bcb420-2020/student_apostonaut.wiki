Chapter 3 Storing Data
----------------------
JAN 20 2020

JOURNAL ENTRY FOR CREDIT  

-RefSeq or UniProt entry: protein identifiers  

`philDB["person"]` vs `philDB[["person"]]`  
- SINGLE brackets returns a LIST CONTAINING the object  
- DOUBLE brackets returns the OBJECT (in this case, a data frame) (`philDB$person` does the same thing)  
- both $ and `[[""]]` can be used to ACCESS and ASSIGN values to the list ( they are equivalent operators)  



 Write and submit code that adds another philosopher to the datamodel:
       Immanuel Kant, (1724 - 1804), Enlightenment Philosophy.  
       Works: Critique of Pure Reason (1781), Critique of Judgement (1790)  
    Write and submit code that lists the books in alphabetical order, followed by the author and the year of publishing. Format your output like:
-    "Analects" - Kongzi (220 BCE)
-    Show the result.

- MY CODE
```
kant <- data.frame(id=autoincrement(philDB$person),
                   name="Immanuel Kant",
                   born="1724",
                   died="1804",
                   school="Enlightenment Philosophy",
                   stringsAsFactors = F)
(philDB$person <- rbind(philDB$person, kant))

reason <- data.frame(id=autoincrement(philDB$books),
                     title="Critique of Pure Reason",
                     published="1781",
                     stringsAsFactors=F)
philDB$books <- rbind(philDB$books, reason)
judgement <- data.frame(id=autoincrement(philDB$books),
                        title="Critique of Judgement",
                        published="1790",
                        stringsAsFactors=F)
(philDB$books <- rbind(philDB$books, judgement))

reason_work <- data.frame(id=autoincrement(philDB$works),
                          personID=5,
                          bookID=6,
                          stringsAsFactors = F)
(philDB$works <- rbind(philDB$works, reason_work))

judgement_work <- data.frame(id=autoincrement(philDB$works),
                          personID=5,
                          bookID=7,
                          stringsAsFactors = F)
(philDB$works <- rbind(philDB$works, judgement_work))
```

Write and submit code that lists the books in alphabetical order, followed by the author and the year of publishing. Format your output like: "Analects" - Kongzi (220 BCE)  
- MY CODE
```
idxs <- order(philDB$books$title)
for (idx in idxs){
  cat(sprintf("\"%s\" - ", philDB$books$title[idx]))
  (authorID <- philDB$works[philDB$works$bookID == philDB$books$id[idx],]$personID)
  (authorName <- philDB$person[philDB$person$id == authorID,]$name)
  cat(sprintf("%s ", authorName))
  pub <- philDB$books$published[idx]
  cat(sprintf("(%s)", pub))
  cat("\n")
}
```

# MYSPE Assignment (BIN-Storing_data.R)  

MBP1_GIALA.json
---------------
```
[
  { "name" : "MBP1_GIALA",
    "RefSeqID" : "XM_001710216.1",
    "UniProtID" : "A8B3N5",
    "taxonomyID" : 5741,
    "sequence" : [
"1 mqtasdwfka ikdrshnavs knmktfqgtk naqgetalml avrsrdiqmv kllaplesgi",
"       61 fnndgetalm iaskidfadg akhlhalegh lhnkdgqtal miaamndcss virrlmpetr",
"      121 ydvdslgrta lalaaeanav eamralttht nmiydmdsqs aliyatirdn pealsylsef",
"      181 ikesgeslrl sttkaptyss kipsavsqqg pqspgispdt lkqvldqeid nklailerri",
"      241 meardcapgn iaqkkaledq idtlnndivl mnqhrdklea qmakgssanr rkssvsqmks",
"      301 apqrsgstvs saragstkrp ptgfagheqe afsprgvgkg stsrsgrrqe epspwkplgg",
"      361 rggktfdeia aetqkqhypt nngsnirypt pksgragsts gnalrssvsg atprmagtpg",
"      421 anlrgsmmds qsglhrsrip qpdfsptggy kssnresdsg ahllmsastr sklaeiyqrk",
"      481 ltdkiqaihq tlienrpgll rlnkktdnlv ramrelqtii nddeelrkln vnweraidar",
"      541 ierltdelrv lsssttsvis qnsyfsevgd igqsveelie yisrtddgdd ghlidgedee",
"      601 rfkrivstpv asshidrnvs pepspsimee ppysialqna maknkrlsma vqsnpslgrl",
"      661 lsdnenllea llssdklfda lvgnpelvsa ltmnpellrk tclypdvvav lsqddsvlke",
"      721 ivadpmlvdq vaadpsvvev ickdkktaek lmnalprlpt ateqevqdgt llyevivenl",
"      781 npsapcsptl deelckaatr vqdsstceds tdstatslrs rysyangpff aegerikasg",
"      841 gylhhvyvsk gdptiqgesm celaaqlidk adealetada vsmtmtplmk aaknndvklv",
"      901 kdllkeyakq qtangdtalm yaarngnvki tkelllmenk mtmkngetal isavrygqgk",
"      961 alklllphea kmqskdghta lmhavlnnrp alvkllakae caiqtpdtqa salmyaaesg",
"     1021 qiplakplvk leaglknidn ktammmaaeq gnlplvkalm kveggmqdnd gytammyaam",
"     1081 nghksicall nkiegnitdt ngrtaqdwas tagheecavt mtpkttysri nnnsksgtfs",
     "1141 fsfsksmksp rsfskt"
       ]
  }
]
```
GIALAtaxonomy.json
-----------------
```
[
  { "ID" : 5741,
    "species" : "Giardia lamblia ATCC 50803"}
]
```

```
library(jsonlite)
source("./scripts/ABC-createRefDB.R")
myDB <- dbAddProtein(    myDB, fromJSON("data/MBP1_GIALA.json"))
myDB <- dbAddTaxonomy(   myDB, fromJSON("data/GIALAtaxonomy.json"))

MYSPE <- "Giardia lamblia ATCC 50803"
sel <- myDB$taxonomy$species == MYSPE
myDB$taxonomy[sel, ]
sel <- myDB$protein$name == paste0("MBP1_", biCode(MYSPE))
myDB$protein$RefSeqID[sel]
Evalue <- 0.90
biCode(myDB$taxonomy$species) %in% biCode(MYSPE)
myDB$protein$taxonomyID %in% myDB$taxonomy$ID[(myDB$taxonomy$species == MYSPE)]
```

Chapter 5 The NCBI Database and Services  
-----------------------

searching "mbp1" on NCBI is not a good way to search, since mbp can stand for many things, so is non-specific  

Wildcards : NC_0000*[Accession] AND Human[Organism]  

Note down the RefSeq ID and the UniProt (SwissProt) ID of Mbp1 in your journal.  
UNIPROT: P39678  
ACCESSION   CAA98618  
Under “Analyze this Sequence”: Identify Conserved Domains:  
-shows a list of conserved domains in Mbp1 ( KilA-N, ANKYR,     SbcC super family)  
Under “Protein 3D Structure”: See all 3 structures…  
-shows 3 images:  
i) Mbp1 From Saccharomyces Cerevisiae[Transcription Regulation]  
ii)DNA-BINDING DOMAIN OF MBP1[CELL CYCLE]  
iii)NMR Structure of the DNA-binding Domain of Cell Cycle Protein, Mbp1(2-124) from Saccharomyces cerevisiae[CELL CYCLE]  

Under “Pathways for the MBP1 gene”: Cell cycle - yeast  
-description of the yeast cell cycle, and a diagram of it  

Under “Related information”: Homologs of the MBP1 gene:  
-HomoloGene:34457. Gene conserved in Ascomycota  
-info about homologs  


Search field descriptions and tags in the PubMed help document, (in particular [DP], [AU], [TI], and [TA])  
https://www.ncbi.nlm.nih.gov/books/NBK3827/  
DP:Publication Date  
AU: Author   
TI: Title  
TA: Journal  

"Understand how you can restrict a search to reviews only, and what the link to Related citations… is useful for1."  
-IT IS NOT CLEAR TO ME HOW TO DO THIS  