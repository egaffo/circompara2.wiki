# The CirComPara2 output files

After CirComPara2 successful run end, you will find the following new directories in your project directory:
- `circular_expression/`
- `dbs/`
- `linear_expression/`
- `read_statistics/`
- `samples/`

The `dbs` directory contains genome indexes and gene annotation files automatically computed by CirComPara2 when they are not given as input.  
The `samples` directory contains all files from the pipeline processing, with one separated directory per sample in the batch run.  
Relevant output files are reported and described in the following sections.  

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
The gene annotation for the circRNAs is saved in two files in the `circular_expression/circrna_collection/circrna_gene_annotation/` directory:
1. `circ_to_genes.tsv`
2. `gene_to_circ.tsv`  

Mind that also the not-reliable circRNAs are reported in the gene annotation tables!

### 1. `circ_to_genes.tsv`: one line per circRNA
The `circ_to_genes.tsv` table file report one line per circRNA and if multiple genes are overlapped, they are reported as a vertical-bar-separated string.  
The table has eight columns with easibly understandable names: 

|circ_id|circ_strand|gene_ids|gene_names|gene_biotypes|gene_region|simple_gene_region|gene_strand|
|-------|-----------|--------|----------|-------------|-----------|------------------|-----------|
|CFLAR:13624-24335|+|CFLAR_ENSG00000003402\|CFLAR_ENSG00000226312|CFLAR\|CFLAR-AS1|antisense\|protein_coding|exon\|intron|exon|+\|-|

The gene annotation is retrieved from the GTF annotation file given as input when running CirComPara2.  
The _gene_region_ column report whether the backsplice junctions overlap an _exon_, an _intron_ or an _intergenic_ region; if the _start_ and _end_ junction positions overlap different features, they are concatenated with a bar, as shown in the example line above where the _start_ position overlaps an exon and the _end_ position overlaps an intron.  
The _simple_gene_region_ is a simplified version of the previous column that gives priority to exon, then intron, and lastly intergenic.  
Intergenic circRNAs are grouped in clusters if they are within 5000 bp far from each other. In such cases, the _gene_names_ column reports a name composed as `CircClust_chr:start-end`, where start and end are the extreme positions of the clustered circRNAs.  

### 2. `gene_to_circ.tsv`: one line per circRNA parent-gene
Each line of the `gene_to_circ.tsv` file reports one circRNA parent-gene and one of its circular transcripts. If multiple circular isoforms are expressed from the same gene, the gene is repeated in multiple lines, one per hosted circRNA.  
For instance, 18 circular isoforms are detected for the _CFLAR_ENSG00000003402_ gene in the test data; below an example showing three of them:  

|gene_id|gene_name|circ_id|circ_strand|simple_gene_region|gene_biotypes|gene_strand|gene_region|
|-------|---------|-------|-----------|------------------|-------------|-----------|-----------|
|CFLAR_ENSG00000003402|CFLAR|CFLAR:13624-14042|+|exon|protein_coding|+|exon|
|CFLAR_ENSG00000003402|CFLAR|CFLAR:13624-17030|+|exon|protein_coding|+|exon|
|CFLAR_ENSG00000003402|CFLAR|CFLAR:13624-24335|+|exon|protein_coding|+|exon|

## Gene expression
The gene expression tables are generated by processing the StringTie output and are located in the `linear_expression/linear_quantexp_stringtie/geneexp/` directory. There you will find separated table files for FPKM, TPM and read count expression estimates.  
However, I recommend to use the [`tximport`](https://bioconductor.org/packages/release/bioc/html/tximport.html) Bioconductor package to obtain the read count gene expression matrix. The `t_data.ctab` input file paths (required by the [`tximport` functions](https://bioconductor.org/packages/release/bioc/vignettes/tximport/inst/doc/tximport.html#StringTie)) can be retrieved with a simple Bash command  
```bash
find samples/ | grep "t_data.ctab"   
```
or within the R environment
```r
ctab_files <- dir(path = "samples", pattern = "t_data.ctab", full.names = T, recursive = T)
```

## Read processing statistics
You can find summary read counts of the read pre-processing steps in the `read_statistics/read_stats_collect/processing_and_mapped_read_counts.csv` file.
