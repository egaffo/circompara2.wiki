# Output files

After CirComPara2 successful run end, you will find the following new directories in your project directory:
- circular_expression
- dbs
- linear_expression
- read_statistics
- samples

## CircRNA expression
CircRNA backsplice junction read (BJR) counts per each sample analysed in the batch is collected as a tab-separated text table in the file `circular_expression/circrna_analyze/reliable_circexp.csv`.  
From the test data, you will obtain the following seven reliable circRNAs:

|circ_id|sample_A |sample_B |
|-------|--------:|--------:|
|CFLAR:16924-33731| 3 |  0|
|CFLAR:19867-29328|  2|  0|
|CFLAR:29273-33731|102| 62|
|CFLAR:29273-38303|  0|  3|
|CFLAR:44327-47980|  0|  3|
|HIPK3:29740-30839|151|135|
|HIPK3:29740-71961|  0|  3|

CircRNAs identifiers are composed as `chr:start-end`, that is by the chromosome and backsplice junction genomic positions, in 0-based coordinates as the BED format.  
Mind that the test example used two gene sequences (CFLAR and HIPK3) as they were two mock chromosomes. Therefore, the circRNA IDs in the test data show the gene name at the chromosome position.  

## CircRNA gene annotation 
TODO
## Linearly spliced reads on the backsplices 

`circular_expression/circrna_analyze/ccp_bks_linexp.csv`

## Gene expression and input files for tximport
TODO

## Summary of read processing statistics
TODO

## Under the hood
`circular_expression/circrna_analyze/circrnas.gtf.list.txt` gives the path of the file(s) collecting all circRNA detection methods' BJR counts