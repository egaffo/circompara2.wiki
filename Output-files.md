# Output files

After CirComPara2 successful run end, you will find the following new directories in your project directory:
- circular_expression/
- dbs/
- linear_expression/
- read_statistics/
- samples/

## CircRNA expression
CircRNA backsplice junction read (BJR) counts per each sample analysed in the batch is collected as a tab-separated text table in the file `circular_expression/circrna_analyze/reliable_circexp.csv`.  
The first column from the left reports the circRNA identifiers; then, the table report one column per sample in the analysis batch containing the BJR counts.  
From the test data, you will obtain the following seven reliable circRNAs:

|circ_id|sample_A|sample_B|
|-------|-------:|-------:|
|CFLAR:16924-33731| 3 |  0|
|CFLAR:19867-29328|  2|  0|
|CFLAR:29273-33731|102| 62|
|CFLAR:29273-38303|  0|  3|
|CFLAR:44327-47980|  0|  3|
|HIPK3:29740-30839|151|135|
|HIPK3:29740-71961|  0|  3|

CircRNAs identifiers are composed as `chr:start-end`, that is by the chromosome and backsplice junction genomic positions, in 0-based coordinates as the [BED](https://www.ensembl.org/info/website/upload/bed.html) format.  
Mind that the test example used two gene sequences (CFLAR and HIPK3) as they were two mock chromosomes. Therefore, the circRNA IDs in the test data show the gene name at the chromosome position.  

## Linearly spliced reads on the backsplice junctions
The count of the linearly spliced reads on the backsplice junction (LSRBJ) gives a measure of the circRNA parent-gene expression that is comparable to the circRNA expression measured as BJR counts.  
The file `circular_expression/circrna_analyze/ccp_bks_linexp.csv` collects the count of the LSRBJ of each circRNA.  
It is formatted as a comma-separated table in 'long' format and has three columns: _sample_id_, _circ_id_, and _lin.reads_.   
Few lines of the table resulting from the test data:  

|sample_id|circ_id|lin.reads|
|---------|-------|--------:|
|sample_B |CFLAR:16924-33731|323|
|sample_A |CFLAR:16924-33731|427|
|sample_A |CFLAR:19867-29328|547|
|   ...   |   ...   |   ...   |

You can use this file to compute the circular-to-linear expression ratio (CLR) and the circular-to-linear expression proportion (CLP) for each circRNA.  
CLR = BJR / LSRBJ  
CLP = BJR / (LSRBJ + BJR)  
You may either reshape the LSRBJ table into a rectangular format and then compare it with the BJR matrix, or reshape the BJR matrix into a long table format. The [R programming language](https://www.r-project.org/) is your friend to accomplish such transformations. Also, you may find useful the [tidyr](https://tidyr.tidyverse.org/) and the [data.table](http://rdatatable.gitlab.io/data.table/) R packages.  

## CircRNA annotation 
TODO

## Gene expression and input files for tximport
TODO

## Summary of read processing statistics
TODO

## Under the hood
`circular_expression/circrna_analyze/circrnas.gtf.list.txt` gives the path of the file(s) collecting all circRNA detection methods' BJR counts  
`circular_expression/circrna_analyze/counts`