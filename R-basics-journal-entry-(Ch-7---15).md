# Notes on the remainder of the R basics tutorial  

NOTE: although I have submitted these notes on Feb 16 2020, these were made leading up to the test between Jan 16-20 2020 (It takes away from my flow to have to format the notes as I work through modules, so I decided to format and submit them afterwards).  

JAN 16 2020  

Chapter 7 R scalars and vectors  
-parentheses return the value of whatever they enclose:  
`> ( a <- -(1:4) )`  
`[1] -1 -2 -3 -4`

-Filtering  
`> myVec[myVec > 4];`  

`(1:20)[c(TRUE, FALSE)]`  # odd numbers, but how and why?  
`[1]  1  3  5  7  9 11 13 15 17 19`  
-Odd numbers because the vector c(TRUE, FALSE) is recycled (i.e. T,F pattern is applied continually until all of 1:20 are processed, so we will omit every other number in the 1:20 vector  

( a <- 1:12 )  
`[1]  1  2  3  4  5  6  7  8  9 10 11 12`  
`dim(a) <- c(2,6)`  

It is important to note that it is (rows, columns), and that the matrix gets filled column by column down the rows:  

```##      [,1] [,2] [,3] [,4] [,5] [,6]
## [1,]    1    3    5    7    9   11
## [2,]    2    4    6    8   10   12
```
Data frames:  
read.table function creates a data frame in R  
-stringsAsFactors = FALSE, otherwise if TRUE will have strings as factors, cause problems, best to get in habit of turning this off  

plasmidData["Ori"] versus plasmidData[,"Ori"]:  
-plasmidData["Ori"] returns a data frame with only one column, "Ori"  
-plasmidData[,"Ori"] returns a vector containing the values from the "Ori" column, but is NOT a df  

SO: generally, when subsetting a df without the "," R assumes you are treating the df as an array of columns, so it operates on the column and returns a df. To specify "row", you must put in the ","  
-plasmidData[,"Ori"], plasmidData$Ori and plasmidData[["Ori"]] all do the same thing!  

LISTS:  
-ordered collections of components, don't have to be of the same type like matrices and columns of data frames do  

`pUC19 <- list(size=2686, marker="ampicillin", ori="ColE1", accession="L01397", BanI=c(235, 408, 550, 1647) )`  

`pUC19[[1]]` versus `pUC19[1]`  
-`pUC19[1]` returns a LIST containing only the first element of pUC19  
-`pUC19[[1]]` returns the VALUE of the element at position "1" of pUC19  
-basically, df and list works the same in this way. `object[1]` retunrns 1st item/column, but retains object type of list/df, respectively. Double square brackets returns the *contents* of that item/column in a vector  

Difference between lists and dfs:  
-in dfs, each item in a given column must be a *single* element (i.e. basic type str, int, etc). E.g. if you have a list of items , you must store it as a string in a df, and use strsplit() to split it manually when accessing the subelements  
-lists, on the other hand, can store vectors as their elements  

lapply():  
-does an action on each element of a list  
e.g. `lapply(plasmidDB, function(x) { return(x$ori) })`  
-This uses generic function "`function(x) { return(x$ori) }`" and applies it to each element of the list plasmidDB  

Question 1: Execute: `x <- strsplit(plasmidData$Sites, “,”)` and analyze the result.  
What is `plasmidData$Sites`?  
What is x?  
Why does strsplit() have a list as return value, not a vector or a data frame?  
ANSWER:  
-since strplit is a vectorized operation, it is performing the split on each element of plasmidData$Sites, each of which is a string. Each element returns a vector of strings generated from the original string  
-a vector cannot be returned because vector elements must be atomic items (i.e. you cannot have a vector of vectors)  
-a data frame cannot be returned because the vectors returned from the elements of plasmidData$Sites are of different lengths,   

Chapter 10 Subsetting and filtering R objects  
--------------------------------------------  

`order()` : function to order elements  
-e.g. `order(plasmidData$Size)` : returns a vector of row numbers ordered by Size  
`> plasmidData$Name[order(plasmidData$Size)]`  
... will return names ordered by size  

grep:
`>grep("Tet", plasmidData$Marker)`  
-returns all strings in `plasmidData$Marker` which contain "Tet"  
-to find all plasmids which have more than one marker:  
`> plasmidData[grep(",", plasmidData$Marker), ]`  
-  note that the "," is important within the square brackets to specify we are selecting rows  

apply()  
-e.g. using max with apply on data frame subset  
`> apply(dat[ , 4:8], 1, max)`  
- The "1" means apply "max" to rows  
- "2" would mean apply max to columns   
-so the above expression looks at col 4-8 of data frame dat, and applies the "max" function to each row (i.e. finds the max of each row)  

any()/all()  
-returns whether any/all, elements meet a certain condition (i.e. either T or F)  
e.g.  
`> any(x > 5)`  
... retunrs TRUE if any elements of vector x meet that condition   

`>apply(dat[ , 5:7], 1, function(x){any(x >0.5)})`    
... returns boolean vector of which rows (1) of dat[, 5:7] have any element which is greater than 0.5  
`> dat[ ,apply(dat[ , 5:7], 1, function(x){any(x >0.5)}) ]`  
... returns those rows for which the boolean vector is TRUE  

string matching:  

grep(), and the `%in%` operator  
`> grep("r", dat[ ,3])`  
-column 3 of dat is a list of strings. The above expression returns the row numbers of which strings contain "r"  
`> dat[grep("r", dat[,3]),]`  
-returns those rows which meet the above condition  
`> grep("^c", dat[ ,3])`  
-returns those row numbers which begin with c. the "^" indicates beginning of the line  

%in%  
`> dat[ , 3] %in% c("spider", "centipede")`  
- returns boolean vector of rows which have their column 3 value present in the vector c("spider", "centipede")  
`> which(dat[ , 3] %in% c("spider", "centipede"))`  
- returns row numbers instead of a boolean value  
-BOTH can be used to subset "dat"  
- %in% operator requires TWO VECTORS  

which, unique, duplicated  

sample()  
-takes a vector and randomizes it  

nchar()  
-returns the number of characters in a string  

Chapter 11 Control structures of R  
----------------------------------  

Bottom line: always use || and && in control structures.  
-use | and & for comparing vectors  

-Pre-allocating variables and filling them after is more efficient than expanding them as they are filled, can make a huge  performance difference  
-using vectorized operations is even better!  

seq_along(v)  
-builds a list of ascending indicies of "v" (i.e. if "v" has 5 elements, will return a vector "1 2 3 4 5"  

A rocket ship has to sequence a countdown for the rocket to launch. You are starting the countdown from 3. You want to print the value of variable named txt that outputs:  

`[1] “3” “2” “1” “0” “Lift Off!”` Using what you learned above, write a while loop that gives the output above.  

```
start <- 3
current <- start
txt <- as.character(current)
while ( current > 0){
    current <- current - 1
    txt <- c(txt, as.character(current))

}
txt <- c(txt, "Lift Off!")
print(txt)
```

Chapter 12 R Functions  
----------------------  

parameter names can be used to specify function arguments. If they are, order of specification does not matter:  
`> complex(imaginary = pi, real = 0)`  
The shortest string prefix possible can be used instead of writing out the whole parameter name, but DON"T DO THIS. It is poor practice and can cause problems if you make a mistake with the "shortest string", since if there are many parameters it might be difficult to deterine this  
`> complex(r = 0, i = pi)`  

missing(paramenter)  
-can use this to catch a parameter that is missing in a function call. Can also specify a default value of parameters.  However, if we use the missing() function, we can then assign that parameter a value from inside the function, perhaps performing a complex computation based on other parameters to compute its value. This cannot be done if a default value is specified (since missing(parameter) will see that the parameter has been specified)  

```
countDown <- function(start){
  current <- start
  txt <- as.character(current)
  while (current > 0 ){
    current <- current - 1
    txt <- c(txt, as.character(current))
  }
  txt <- c(txt, "Lift Off!")
  print(txt)
}

countDown(5)
```

